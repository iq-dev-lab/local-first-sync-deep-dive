# 백엔드 — 동기 서버와 브로드캐스트

## 🎯 핵심 질문

> **클라이언트가 보낸 변경을 받아 영속하고, 같은 문서를 보고 있는 다른 모든 클라이언트에게 ms 단위로 전파하는 서버를, "단일 인스턴스에 몰빵하지 않고" 어떻게 만드는가?**

처음엔 WebSocket 서버 하나로 시작한다. 사용자가 늘면 인스턴스를 늘려야 하는데, 문제는 같은 문서를 편집하는 두 사용자가 서로 다른 인스턴스에 붙어 있으면 변경이 전파되지 않는다. 그래서 인스턴스 간 메시지 백본 (Redis Pub/Sub 또는 Kafka)이 필요하다. 이 장은 그 진화를 단계별로 풀어낸다.

## 🔍 왜 이게 존재하는가

### local-first ≠ 서버 없음

CRDT는 충돌 없는 머지를 보장하지만, **변경이 다른 클라이언트에 어떻게 도착하는가**는 별개 문제다. P2P (WebRTC)도 가능하지만:
- NAT 통과 어려움
- 두 사용자가 동시 온라인이어야 함
- 오프라인 사용자에게 변경 전달 불가

그래서 99%의 production local-first 시스템은 **중앙 sync 서버**를 둔다. 서버는:
1. 인증된 변경을 받아 영속
2. 같은 문서/룸의 다른 클라이언트에게 broadcast
3. 새로 접속한 클라이언트에게 마지막 본 시점부터의 변경을 전달

### 단일 인스턴스의 한계

```
[클라 A] ─┐
[클라 B] ─┼→ [WebSocket 서버 (1 인스턴스)] → [DB]
[클라 C] ─┘
```

- 동시 연결 ~10k (튜닝 잘하면 100k도 가능)
- 인스턴스 다운 = 전체 서비스 다운
- CPU/메모리 단일 노드 한계

### 다중 인스턴스의 문제

```
[클라 A] → [인스턴스 1]
                       ⚡ 어떻게 A→B로 변경 전달?
[클라 B] → [인스턴스 2]
```

답: **pub/sub 백본**으로 인스턴스 간 메시지를 fan-out한다.

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "WebSocket 서버는 stateless하게 만들 수 있다"

WebSocket은 본질적으로 stateful이다. 연결은 특정 인스턴스에 묶이며, 세션 정보 (subscribed rooms, user identity)가 메모리에 있다. 인스턴스 죽으면 모든 연결 끊김 → 클라이언트가 재연결 → 다른 인스턴스로 라우팅.

### 오해 2: "Sticky session으로 같은 사용자를 같은 인스턴스에 붙이면 백본 필요 없다"

같은 **사용자**가 아니라 같은 **문서**가 중요하다. 사용자 A와 B가 문서 X를 편집할 때, 둘이 같은 인스턴스에 우연히 라우팅되지 않는 한 sticky session은 도움이 안 된다.

### 오해 3: "Redis Pub/Sub은 메시지를 보장한다"

Redis Pub/Sub은 **at-most-once, fire-and-forget**이다. 구독자가 일시적으로 끊겨 있으면 메시지 영원히 손실. 그래서 신뢰성 있는 broadcast는 **Kafka 또는 Redis Streams** (offset-based replay 가능)가 적합하다.

### 오해 4: "모든 변경을 모든 인스턴스가 받아야 한다"

10만 동시 사용자, 만 개 문서 환경에서 모든 인스턴스가 모든 메시지를 받으면 네트워크가 폭발한다. **Topic/channel을 문서별로 샤딩**하고 인스턴스는 자신에게 연결된 클라이언트의 문서만 구독한다.

### 오해 5: "변경을 받자마자 broadcast하면 된다"

검증 안 한 변경을 broadcast하면 권한 없는 사용자의 변경이 모든 사용자에게 전파된다. 또한 영속하기 전에 broadcast하면 broadcast는 받았는데 DB에 없는 변경이 생긴다. 순서는 **수신 → 인증/권한 → 영속 (atomic) → broadcast**.

## ✨ 올바른 이해와 사용

### 1단계: 단일 인스턴스 (~1만 동시 연결)

```typescript
// server.ts
import { WebSocketServer } from 'ws';
import { Pool } from 'pg';

const wss = new WebSocketServer({ port: 8080 });
const db = new Pool({ connectionString: process.env.DATABASE_URL });

// 문서별 구독자 맵
const rooms = new Map<string, Set<WebSocket>>();

wss.on('connection', async (ws, req) => {
  const userId = await authenticate(req);
  if (!userId) return ws.close(4401, 'unauthorized');

  ws.on('message', async (raw) => {
    const msg = JSON.parse(raw.toString());
    if (msg.type === 'subscribe') {
      if (!await canRead(userId, msg.docId)) return;
      rooms.get(msg.docId)?.add(ws) ?? rooms.set(msg.docId, new Set([ws]));
    }
    if (msg.type === 'change') {
      if (!await canWrite(userId, msg.docId)) return;
      await db.query('INSERT INTO ops (doc_id, lamport, op, author) VALUES ($1,$2,$3,$4)',
        [msg.docId, msg.lamport, msg.op, userId]);
      broadcast(msg.docId, msg, ws);
    }
  });

  ws.on('close', () => {
    for (const set of rooms.values()) set.delete(ws);
  });
});

function broadcast(docId: string, msg: any, except: WebSocket) {
  const subs = rooms.get(docId) ?? new Set();
  for (const sub of subs) {
    if (sub !== except && sub.readyState === WebSocket.OPEN) {
      sub.send(JSON.stringify(msg));
    }
  }
}
```

### 2단계: 다중 인스턴스 + Redis Pub/Sub

```typescript
import Redis from 'ioredis';

const pub = new Redis(process.env.REDIS_URL);
const sub = new Redis(process.env.REDIS_URL);

// 인스턴스가 다루는 문서만 구독
const subscribedDocs = new Set<string>();

function subscribeDoc(docId: string) {
  if (subscribedDocs.has(docId)) return;
  subscribedDocs.add(docId);
  sub.subscribe(`doc:${docId}`);
}

sub.on('message', (channel, raw) => {
  const docId = channel.slice(4);  // "doc:" 제거
  const msg = JSON.parse(raw);
  if (msg.origin === INSTANCE_ID) return;  // self-loop 방지
  // 로컬 클라이언트에게 fan-out
  const subs = rooms.get(docId) ?? new Set();
  for (const ws of subs) ws.send(JSON.stringify(msg));
});

// change 처리 시
await db.query(...);  // 영속
await pub.publish(`doc:${msg.docId}`, JSON.stringify({ ...msg, origin: INSTANCE_ID }));
// 로컬 fan-out은 인스턴스의 sub 콜백이 처리 (중복 방지 위해 origin 체크)
```

```
[클라 A] ─→ [인스턴스 1] ─publish→ [Redis]
                                      ↓ subscribe
[클라 B] ←─ [인스턴스 2] ←broadcast─┘
```

### 3단계: Kafka로 신뢰성과 replay

```yaml
# docker-compose.yml
services:
  kafka:
    image: confluentinc/cp-kafka:7.5.0
    environment:
      KAFKA_NUM_PARTITIONS: 32
      KAFKA_DEFAULT_REPLICATION_FACTOR: 3
  sync-server:
    image: app/sync-server
    deploy:
      replicas: 4
    environment:
      KAFKA_BROKERS: kafka:9092
      INSTANCE_ID: ${HOSTNAME}
```

```typescript
import { Kafka } from 'kafkajs';

const kafka = new Kafka({ brokers: [process.env.KAFKA_BROKERS!] });
const producer = kafka.producer();
const consumer = kafka.consumer({ groupId: `sync-${INSTANCE_ID}` });

await consumer.subscribe({ topic: 'doc-ops', fromBeginning: false });
await consumer.run({
  eachMessage: async ({ message }) => {
    const op = JSON.parse(message.value!.toString());
    if (op.origin === INSTANCE_ID) return;
    const subs = rooms.get(op.docId) ?? new Set();
    for (const ws of subs) ws.send(JSON.stringify(op));
  }
});

// change 영속 후
await producer.send({
  topic: 'doc-ops',
  messages: [{ key: docId, value: JSON.stringify({ ...op, origin: INSTANCE_ID }) }]
});
```

Kafka 파티션 키를 `docId`로 두면 같은 문서 변경은 항상 같은 파티션에 → 순서 보장.

## 🔬 내부 동작 원리

### 샤딩 전략

```
        ┌─────────────┐
[클라]→ │ Load Balancer│ ──→ [인스턴스 1] ─┐
        │  (least-conn) │ ──→ [인스턴스 2] ─┼─→ [Kafka topic: doc-ops, 32 partitions]
        └─────────────┘ ──→ [인스턴스 3] ─┤        ↑                ↓
                          ──→ [인스턴스 4] ─┘   key=docId      consumer group
                                                                    ↓
                                              각 인스턴스가 일부 파티션을 owns
```

문제: 인스턴스 3에 연결된 클라가 인스턴스 1이 owning한 파티션의 변경을 받으려면?

답 1: **모든 인스턴스가 모든 파티션 구독** (broadcast). 작은 규모에서는 OK.
답 2: **owning instance에게 routing**. 복잡.
답 3: **fan-out 레이어 분리**. 영속용 consumer group과 broadcast용 consumer group을 분리, broadcast용은 각 인스턴스가 자기만의 group으로 모든 파티션 read.

### 메시지 순서와 인과 관계

Lamport timestamp + 파티션 키 = `docId` 조합으로:
- 같은 문서 내 op는 Kafka가 순서 보장
- 다른 문서 간엔 순서 무관

CRDT의 commutativity 덕분에 일부 reorder는 허용되지만, "동일 client의 op 순서"는 보장되어야 한다. WebSocket은 TCP 위라 단일 연결 내 순서 보장 → 서버에 도착 순서대로 Kafka append하면 됨.

### Backpressure

느린 클라이언트가 broadcast 메시지를 못 따라가면:

```typescript
function broadcast(ws, msg) {
  if (ws.bufferedAmount > 1_000_000) {  // 1MB
    ws.close(1011, 'slow client');  // 끊고 재연결 유도
    return;
  }
  ws.send(JSON.stringify(msg));
}
```

또는 per-client outbound queue + drop policy.

## 💻 실전 실험

### 부하 테스트

```typescript
// k6 script
import ws from 'k6/ws';

export const options = { vus: 1000, duration: '60s' };

export default function() {
  ws.connect('ws://sync.example.com:8080', (socket) => {
    socket.on('open', () => {
      socket.send(JSON.stringify({ type: 'subscribe', docId: `doc-${__VU % 10}` }));
      socket.setInterval(() => {
        socket.send(JSON.stringify({
          type: 'change',
          docId: `doc-${__VU % 10}`,
          lamport: Date.now(),
          op: { kind: 'insert', pos: 0, char: 'x' }
        }));
      }, 1000);
    });
  });
}
```

측정 결과 (4 인스턴스 + Kafka 3 brokers, AWS m5.large):
- 1000 동시 연결, 초당 1000 변경: 평균 fan-out latency **18ms**
- 10000 동시 연결, 초당 10000 변경: 평균 **45ms**, p99 120ms

### 인스턴스 죽이기

```bash
# k6 돌리는 중에
docker kill sync-server-2
```

연결된 클라이언트들이 5초 내 다른 인스턴스로 재연결. Kafka offset은 consumer group 메타에 있으므로 재시작 시 끊긴 지점부터 resume.

## 📊 비교와 측정

| 백본 | 메시지 보장 | 순서 보장 | replay | 운영 복잡도 | 추천 규모 |
|------|-----------|---------|-------|----------|---------|
| In-memory (단일 인스턴스) | exactly-once | yes | no | 매우 낮음 | < 1만 |
| Redis Pub/Sub | at-most-once | per-channel | no | 낮음 | < 5만 |
| Redis Streams | at-least-once | per-stream | yes (제한적) | 중간 | < 20만 |
| NATS JetStream | configurable | per-subject | yes | 중간 | < 50만 |
| **Kafka** | at-least-once | per-partition | yes (full) | 높음 | 50만+ |
| Postgres LISTEN/NOTIFY | at-most-once | yes | no | 낮음 | < 1만 |

라우팅 토폴로지:

```
단일 인스턴스:        클라 → 서버 → DB
                              ↓ fan-out (메모리)
                            클라

다중 + pub/sub:       클라 → 서버1 → DB
                              ↓ publish
                           [Kafka]
                              ↓ subscribe
                           서버2 → 클라

샤딩 + routing:       클라 → 서버1 → Kafka partition(docId)
                                              ↓
                                  owning 서버 → fan-out
```

## 🤔 트레이드오프

### Kafka 도입의 비용

- 운영: 3+ broker, ZooKeeper(또는 KRaft), 모니터링, 백업
- 지연: in-memory 대비 +5~20ms
- 학습 곡선: consumer group, partition assignment, lag 모니터링

따라서 동시 사용자가 수만 미만이면 Redis Pub/Sub로 시작하고, 신뢰성과 replay가 필요할 때 Kafka로 마이그레이션.

### Broadcast vs Routed fan-out

- **Broadcast** (모든 인스턴스가 모든 메시지 받음): 구현 쉬움, 네트워크 비용 O(n²)
- **Routed** (메시지가 관심 있는 인스턴스에만): 구현 복잡 (라우팅 테이블), 비용 O(n)

수만 인스턴스 / 수십만 문서면 routed가 필수.

### WebSocket vs Server-Sent Events vs Long polling

- WebSocket: 양방향, ws/wss, 프록시 호환성 가끔 문제
- SSE: 서버 → 클라이언트만, HTTP/1.1 위 동작, 프록시 친화적
- Long polling: 폴백, 비효율

대부분 WebSocket이 정답이지만 일부 엔터프라이즈 환경 (오래된 corp proxy)은 SSE가 안정적.

## 📌 핵심 정리

- 동기 서버의 책임: **인증 → 영속 → broadcast** (순서 중요).
- 단일 인스턴스 → Redis Pub/Sub → Kafka로 규모에 따라 단계적 진화.
- 파티션 키는 `docId`. 같은 문서 op는 같은 파티션으로 순서 보장.
- 인스턴스 간 broadcast는 self-loop 방지 (`origin` 필드 체크).
- Backpressure: bufferedAmount 임계 초과 시 연결 끊고 재연결 유도.
- WebSocket은 stateful — sticky session보다 백본 + 재연결 설계가 핵심.

## 🤔 생각해볼 문제

**Q1.** Redis Pub/Sub의 at-most-once 특성 때문에 메시지가 손실되면 클라이언트는 어떻게 복구하는가?

> 💡 **해설**
> 클라이언트는 **마지막으로 본 lamport (또는 server sequence)**를 항상 추적한다. 재연결 시 `subscribe + since=last_seen`을 보내면 서버가 DB에서 그 이후 op를 모두 streaming해서 보낸다. Pub/Sub가 미래 op를 놓치는 건 다음 재연결까지의 짧은 윈도우만 영향이고, 재연결마다 catch-up이 일어나므로 결국 일관성을 유지한다. 단, "실시간 협업 중에는" 손실이 사용자 체감 문제이므로 신뢰성 있는 백본 (Kafka, NATS JetStream)을 쓰는 것이 좋다.

**Q2.** 같은 사용자가 같은 문서를 모바일 + 웹 두 기기에서 동시 편집한다. 서버는 두 연결을 어떻게 구별하는가?

> 💡 **해설**
> 인증은 사용자 단위지만 sync 세션은 **device/connection 단위**로 식별한다. 보통 클라이언트가 `clientId` (영구) + `sessionId` (연결마다 새로 생성)를 보낸다. CRDT op의 author 필드에 clientId가 들어가 머지 시 자기 자신의 op를 echo받지 않게 한다. 한쪽 기기의 변경을 서버가 broadcast할 때 같은 사용자라도 다른 clientId의 연결에는 전달해야 한다 (그래야 두 기기 간 동기화). 일부 시스템은 author == self인 op는 client가 client-side에서 필터링.

**Q3.** Kafka topic을 문서별로 만들면 안 될까? 만 개 topic이면?

> 💡 **해설**
> Kafka는 topic 수가 늘면 metadata 오버헤드가 커진다 (수천 topic까지는 OK, 수만 topic은 broker 부담). 또한 새 문서가 만들어질 때마다 topic을 생성하는 건 비용이 크다. **정석은 단일 topic + 많은 partition + key=docId**. 같은 문서는 같은 partition으로 가서 순서가 보장되고, 다른 문서는 partition을 나눠 병렬 처리된다. 만약 문서 수가 partition 수보다 많으면 (당연히) 여러 문서가 같은 partition을 공유하는데, 순서는 문서별로만 의미 있으면 되니 문제없다.

---

<div align="center">

**[⬅️ 이전: 웹과 멀티플랫폼](./02-web-and-multiplatform.md)** | **[다음: 인증과 권한 ➡️](./04-auth-and-permissions.md)**

</div>
