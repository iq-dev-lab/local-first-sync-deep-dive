# 전송 계층 — 배치·델타·실시간

---

## 🎯 핵심 질문

- 변경을 **개별 전송 vs 배치** 로 보낼 때의 trade-off 는? 적정 batch size 는 어떻게 정하나?
- **JSON Patch / binary diff** 등 델타 압축은 언제 의미가 있고 언제 오버킬인가?
- **WebSocket / SSE / Long-polling / 일반 폴링** 각각 sync 엔진에 어떻게 맞는가?
- 백오프·재시도·재연결 정책의 기본 공식은?
- 셀룰러 vs WiFi 등 **네트워크 제약** 이 sync 동작에 어떻게 영향을 주는가?

---

## 🔍 왜 이게 존재하는가

앞 장들에서 "무엇을 (어떤 변경)", "어떻게 (멱등, 인과)" 를 다뤘다. 이 장은 "어떤 파이프로 흘려보낼 것인가" — 전송 계층이다.

같은 변경 데이터라도 어떻게 전송하느냐에 따라:
- **지연시간** : 100ms vs 5초
- **데이터 사용량** : 1KB vs 100KB
- **배터리** : 셀룰러 라디오 wake-up 횟수
- **서버 비용** : connection 유지 비용 vs 요청 비용

이 4축의 최적점은 앱마다 다르다. Figma 같은 협업 도구는 latency 가 압도적으로 중요(<50ms). 노트 앱은 지연 1초 허용되지만 데이터 절약이 중요. 게임은 패킷 손실 감내 + 빈번한 작은 메시지.

또한 모바일은 데스크톱과 다른 제약이 있다:
- 라디오 wake-up 이 배터리의 큰 부분
- 백그라운드에서 OS 가 임의로 socket 끊음
- 셀룰러는 latency 가 들쭉날쭉(50ms ~ 2000ms)
- 사용자가 비행기 모드를 자주 켰다 끔

`realtime-client-networking-deep-dive` 에서 WebSocket / SSE 자체의 디테일을 다룬다. 여기서는 sync 엔진 관점에서 골라 쓰는 법.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "WebSocket 이 무조건 빠르고 좋다."**
WebSocket 은 연결 유지 비용이 있다. 한 서버당 수만 ~ 수십만 connection. 또 백그라운드에서 OS 가 socket 을 죽이므로 모바일에서는 reconnect 정책이 핵심. 가벼운 sync (분당 한두 번)면 polling 이 더 단순하고 비용도 비슷할 수 있다.

**오해 2: "delta 압축이 항상 좋다."**
작은 변경(타이핑 1글자)에는 좋다. 큰 변경(긴 글 통째 갱신)이나 binary 데이터(이미지)에는 의미 없고 CPU 만 쓴다. gzip 으로 충분한 경우가 많다.

**오해 3: "재시도 = setTimeout(..., 1000) 반복."**
이러면 jitter 없는 동시 재시도가 thundering herd 를 만든다. exponential backoff + jitter 가 표준.

**오해 4: "셀룰러나 WiFi 나 비슷한 네트워크."**
RTT, jitter, throughput 모두 다르다. 셀룰러는 라디오 wake-up 자체에 1~2초 걸리기도 한다. 자주 작은 요청을 보내면 라디오가 계속 awake 상태가 되어 배터리 소모.

**오해 5: "batch 가 크면 무조건 효율."**
batch 가 크면 latency 증가. 한 mutation 이 실패하면 전체가 rollback. 메모리 사용량도 증가. 적정값은 보통 50~500개 또는 64KB~256KB.

---

## ✨ 올바른 이해와 사용

**Transport 선택 매트릭스** :

| Transport | Latency | 양방향 | 서버 비용 | 모바일 친화 | 적합 사용처 |
|-----------|---------|------|---------|----------|----------|
| Polling | 폴링 간격 | No (single dir) | 요청당 | 좋음 (라디오 sleep 가능) | 가벼운 sync |
| Long-polling | 거의 즉시 | 1방향 push | 연결 유지 | 중간 | SSE 대체 |
| SSE | 거의 즉시 | server→client | 연결 유지 | 좋음 (HTTP) | 알림/이벤트 |
| WebSocket | 즉시 | 양방향 | 연결 유지 | 보통 (reconnect 필요) | 협업, 게임 |
| HTTP/2 push | 즉시 | server-led | 중간 | 좋음 | 정적 자원 + 일부 sync |
| HTTP/3 (QUIC) | 즉시 | 양방향 | 중간 | 매우 좋음 | 차세대 sync |

**Hybrid 권장 패턴 (대부분의 sync 엔진)**:
- 데이터 보낼 때: HTTP POST 배치 (push)
- 데이터 받을 때: HTTP GET pull + WebSocket "new data" 알림
- WebSocket 이 끊기면 polling fallback

**배치 크기 결정** :

```
batch_size = min(
  max_count: 500,
  max_bytes: 256 * 1024,
  max_wait: 200ms (debounce since last mutation)
)

flush 트리거:
- size limit 도달
- max_wait 경과
- 명시적 flush (앱 background 진입 직전)
- 네트워크 상태 변경 (offline→online)
```

**Backoff 공식** :

```kotlin
fun backoffMs(attempt: Int, base: Long = 200, cap: Long = 30_000): Long {
    val exp = (base.toDouble() * 2.0.pow(attempt)).toLong()
    val capped = exp.coerceAtMost(cap)
    val jitter = Random.nextLong(0, capped / 2)
    return capped / 2 + jitter   // "full jitter" 변형
}
```

`200ms, 400ms, 800ms, ... up to 30s` 와 jitter. AWS Architecture Blog 의 "Exponential Backoff And Jitter" 가 표준 참고.

---

## 🔬 내부 동작 원리

**Delta 압축 종류** :

```
원본 JSON: {"title":"Hello","body":"...10KB..."}
변경: title 만 "World" 로

A. 통째 보내기:        10KB
B. JSON Merge Patch:   {"title":"World"}   →  30B
C. JSON Patch (6902):  [{"op":"replace","path":"/title","value":"World"}]  → 50B
D. Binary diff (rsync/bsdiff):  ~20B
E. Text CRDT op:       {pos: 0..5, insert: "World", del: 5}  → ~40B
```

**Text 편집의 특수성** : Yjs/Automerge 같은 CRDT 는 글자 단위 ops 가 매우 작아 binary 인코딩 시 4-10B 수준. 100 키 입력 = 600B 정도. WebSocket 으로 보내면 초당 수십 ops 도 부담 적음.

**Sync 메시지 예시 (WebSocket 프레임)** :

```yaml
# server -> client (new changes notification)
{
  "type": "changes",
  "from_lsn": 12345,
  "to_lsn": 12351,
  "count": 6,
  "compressed": true,
  "payload": "<gzip(json)>"
}

# client -> server (push batch)
{
  "type": "push",
  "batch_id": "uuid",
  "mutations": [
    { "op_id": "u1", "table": "todos", ... },
    { "op_id": "u2", ... }
  ]
}

# server -> client (ack)
{
  "type": "ack",
  "batch_id": "uuid",
  "results": [
    { "op_id": "u1", "status": "ok", "lsn": 12352 },
    { "op_id": "u2", "status": "conflict", "lsn": null }
  ]
}
```

**재연결 sequence** :

```
연결 끊김 감지
  ↓
local backoff (jitter)
  ↓
WebSocket reconnect
  ↓
hello { last_lsn: 12345, last_pushed_op: u53 }
  ↓
server replays: pull 12346..now + ack u53
  ↓
정상 운영
```

`last_lsn` 과 `last_pushed_op` 를 hello 메시지에 함께 보내면 서버가 정확히 빠진 부분만 따라잡게 해줄 수 있다.

---

## 💻 실전 실험

WebSocket + fallback polling (Kotlin):

```kotlin
class SyncTransport(
    private val wsUrl: String,
    private val httpClient: OkHttpClient,
    private val onChanges: suspend (Changes) -> Unit
) {
    private var ws: WebSocket? = null
    private var pollingJob: Job? = null
    private var reconnectAttempt = 0

    fun start(scope: CoroutineScope) {
        scope.launch { connectLoop() }
    }

    private suspend fun connectLoop() = coroutineScope {
        while (isActive) {
            try {
                val req = Request.Builder().url(wsUrl).build()
                ws = httpClient.newWebSocket(req, object : WebSocketListener() {
                    override fun onOpen(ws: WebSocket, r: Response) {
                        reconnectAttempt = 0
                        pollingJob?.cancel()
                        ws.send(helloMessage())
                    }
                    override fun onMessage(ws: WebSocket, text: String) {
                        scope.launch { handleFrame(text) }
                    }
                    override fun onFailure(ws: WebSocket, t: Throwable, r: Response?) {
                        startPollingFallback(scope)
                    }
                    override fun onClosed(ws: WebSocket, code: Int, reason: String) {
                        startPollingFallback(scope)
                    }
                })
                // wait until disconnect
                awaitDisconnect()
            } catch (e: Exception) {
                // ignore, retry
            }
            reconnectAttempt++
            delay(backoffMs(reconnectAttempt))
        }
    }

    private fun startPollingFallback(scope: CoroutineScope) {
        pollingJob?.cancel()
        pollingJob = scope.launch {
            while (isActive) {
                try {
                    val changes = pullViaHttp()
                    if (changes.isNotEmpty()) onChanges(changes)
                } catch (_: Exception) { }
                delay(if (changes.isEmpty()) 10_000 else 1_000)
            }
        }
    }
}
```

**적응형 배치 (TypeScript 서버측)** :

```typescript
class AdaptiveBatcher {
  private buf: Mutation[] = [];
  private bytes = 0;
  private timer: NodeJS.Timeout | null = null;

  add(m: Mutation) {
    this.buf.push(m);
    this.bytes += estimateSize(m);
    if (this.buf.length >= 500 || this.bytes >= 256 * 1024) {
      this.flush();
    } else if (!this.timer) {
      this.timer = setTimeout(() => this.flush(), 200);
    }
  }

  private async flush() {
    if (this.timer) { clearTimeout(this.timer); this.timer = null; }
    const batch = this.buf; this.buf = []; this.bytes = 0;
    if (batch.length === 0) return;
    await this.send(batch);
  }
}
```

**압축 측정** :

```bash
# 원본
$ wc -c changes.json
20480 changes.json
# gzip
$ gzip -k -9 changes.json && wc -c changes.json.gz
3120 changes.json.gz
# brotli
$ brotli -k -q 11 changes.json && wc -c changes.json.br
2710 changes.json.br
```

JSON 같은 반복 많은 텍스트는 gzip 만 켜도 5~8x 압축. ElectricSQL 도 기본 gzip.

---

## 📊 비교와 측정

| 시나리오 | 권장 transport | 권장 batch | 권장 압축 |
|---------|--------------|----------|---------|
| 협업 텍스트 에디터 | WebSocket | 즉시 (no batch) | binary CRDT op |
| 노트 앱 | HTTP polling + WS hint | 200ms debounce, 100개 | gzip |
| Todo 앱 | HTTP polling | 500ms debounce | gzip |
| 채팅 | WebSocket | 즉시 | gzip optional |
| 백그라운드 sync (모바일) | HTTP polling 큰 간격 | 큰 배치 | gzip + delta |

측정 :
- **RTT p50/p95/p99** : 변경 발생 → 다른 기기 적용
- **bytes per active hour** : 활성 사용자 시간당 데이터 사용
- **reconnect frequency** : 시간당 WebSocket 재연결 횟수
- **battery delta** : sync 끄고/켜고 동일 사용 시 배터리 차이

---

## 🤔 트레이드오프

**Latency ↔ Battery** : push 즉시성을 줄이면 라디오 wake-up 빈도가 줄어 배터리 절약. 모바일 백그라운드에선 적극적으로 trade off.

**Server connection ↔ Stateless** : WebSocket 은 connection 비용. Stateless polling 은 stateful 정보가 없어 단순. 큰 규모면 connection broker (Kafka, Redis pubsub) 가 필요.

**Compression CPU ↔ Bytes** : gzip level 9 는 압축 잘 되지만 CPU 많이 씀. 일반적으로 level 6 이 합리적. Brotli 가 더 좋지만 CPU 더 씀.

**Foreground ↔ Background sync** : 포그라운드에선 실시간, 백그라운드에선 OS 정책 따라(iOS BGAppRefresh, Android WorkManager) 큰 간격 배치. 같은 코드 경로지만 정책 분기.

---

## 📌 핵심 정리

- 전송 계층 선택은 latency, 데이터, 배터리, 서버 비용의 4축 trade-off. 단일 정답 없음.
- **Hybrid** (HTTP 데이터 + WebSocket/SSE 알림) 가 대부분의 sync 엔진의 기본.
- 배치는 count + bytes + max_wait 의 셋 중 첫 도달 기준으로 flush. 일반적으로 100~500 항목, 64~256KB.
- 재시도는 **exponential backoff + jitter** 가 표준 — 동기 재시도 thundering herd 방지.
- 모바일은 데스크톱과 네트워크 특성이 달라 라디오 wake-up 비용을 항상 고려 — 셀룰러에서는 sync 빈도를 늘리는 대가가 크다.

---

## 🤔 생각해볼 문제

**Q1.** 사용자 노트 앱을 만드는데, 사용자가 "글자 한 자 타이핑 → 즉시 sync" 와 "5초마다 sync" 둘 중 선택할 수 있게 한다. 각각의 transport / batch 설정을 어떻게 잡을 것인가?

> 💡 **해설**
> 즉시 모드: WebSocket 또는 짧은 polling(예: 300ms debounce + 즉시 push). 글자 단위는 binary CRDT op 권장(4-10B). 모든 기기가 거의 실시간으로 본다. 단, 배터리/데이터 사용량 경고가 필요.
> 5초 모드: HTTP polling 5초 간격, push 는 사용자가 잠시 멈춘 후(idle 300ms) 또는 5초마다 큰 배치로. delta는 5초간의 누적 텍스트 변경을 압축해서 보냄(gzip 으로 충분). 라디오 wake-up 빈도가 1/10 수준으로 줄어 배터리 절약. 충돌 가능성은 약간 높아지나 노트앱 단일 사용자 시나리오에선 미미.
> 공통: 둘 다 동일한 mutation 모델과 dedup 사용, transport 만 다르게. 모드 전환 시 큐 비우고 새 모드 적용.

**Q2.** 30,000 명이 동시에 같은 라이브 이벤트 페이지를 보고 있다. 서버가 5초마다 새 댓글 알림을 모두에게 보내야 한다. WebSocket 으로 직접 30k connection? 다른 방법?

> 💡 **해설**
> 30k WebSocket 은 가능하지만 서버 수직 확장과 connection 관리 부담. 대안:
> (a) **SSE fan-out**: SSE 는 단방향이므로 server-led 알림에 적합. nginx/CDN 일부가 SSE 를 잘 fan-out 함.
> (b) **Pubsub broker (Redis/Kafka)**: 백엔드에서 댓글 발생 → 채널에 발행 → connection server 들(여러 인스턴스)이 구독 → 각자 소유한 client 에 push. 수평 확장 가능. (kafka-deep-dive 의 broadcast 패턴)
> (c) **WebSocket gateway service** (Pusher, Ably, Soketi, Centrifugo) 이용 — 30k 정도는 무난.
> (d) **클라이언트 polling**: 5초 알림 = 5초 간격 polling 이면 충분, WebSocket 불필요. CDN 캐싱으로 부담 감소.
> 결정 요인: 실제 latency 요구. "정확히 5초 이내" 면 polling, "1초 이내" 면 SSE/WebSocket, "100ms 이내" 면 gateway.

**Q3.** 모바일 앱이 백그라운드에 있을 때 OS 가 WebSocket 을 자주 끊는다. 사용자는 포그라운드 복귀 시 즉시 최신 상태를 보고 싶다. 어떻게 설계할까?

> 💡 **해설**
> 백그라운드에서는 WebSocket 유지 시도 자체를 포기하고 OS native push (FCM/APNs) 로 wake-up 신호만 받는다 — payload 는 작게(예: "new_data": true) 또는 silent push. 앱이 깨면 짧은 백그라운드 시간에 마지막 cursor 부터 pull 한 뒤 SQLite 에 반영. 포그라운드 복귀 시 (1) 이미 백그라운드에서 한 번 따라잡았고 (2) 추가로 WebSocket 즉시 재연결 + hello with last_lsn → 미세하게 빠진 변경만 catch-up. 포그라운드 진입의 RTT 가 짧아 사용자가 거의 즉시 최신을 본다. iOS 는 background refresh + silent notification 조합, Android 는 WorkManager + FCM 데이터 메시지가 정석. 이때도 멱등성과 cursor 가 핵심 — 같은 push 가 여러 번 와도 sync 가 깨지지 않음.

---

<div align="center">

**[⬅️ 이전: 순서와 인과](./04-order-and-causality.md)** | **[다음: 부분 동기화 ➡️](./06-partial-sync-and-scope.md)**

</div>
