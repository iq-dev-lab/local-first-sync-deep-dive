# 멱등성 — 두 번 적용해도 안전하게

---

## 🎯 핵심 질문

- 네트워크에서 같은 요청이 두 번 도착할 수 있는 이유는? 왜 sync 엔진에서 특히 자주 발생하는가?
- **operation_id (UUID)** 를 클라이언트에서 발급하는 게 왜 핵심인가?
- **dedup table** 과 **UPSERT** 는 각각 어떤 종류의 중복을 막는가?
- HTTP **Idempotency-Key** 헤더의 의미와 한계는?
- "at-least-once + 멱등성 = exactly-once 효과" 가 정확히 무슨 뜻인가? (distributed 이론 연결)

---

## 🔍 왜 이게 존재하는가

분산 시스템의 첫 번째 진리는 "메시지는 잃거나 중복된다, 둘 중 하나는 반드시 일어난다" 다. 둘 다 일어나지 않게 하려면 메시지를 보내지 않으면 된다(농담이지만 진실이다).

Sync 엔진은 특히 중복에 노출된다.
- 클라이언트가 push 를 보낸다 → 서버가 처리한다 → 응답이 네트워크에서 사라진다 → 클라이언트는 timeout → **재시도**.
- WebSocket 으로 ACK 받았는데 onAck 핸들러가 실행되기 전에 앱이 죽었다 → 재시작 후 큐에 그대로 남아있음 → **재전송**.
- 모바일 OS 가 백그라운드 워크를 두 번 실행했다 → 같은 큐를 두 번 비웠다.

서버가 같은 mutation 을 두 번 적용하면? "1000원 송금" 이 두 번이면 2000원 빠져나간다. "todo 만들기" 가 두 번이면 같은 todo 가 두 개. 자동 +1 같은 연산이면 +2 가 된다.

해결의 핵심은 **멱등성 (idempotency)** — *같은 연산을 N 번 적용해도 결과가 1번 적용한 것과 같음*. f(f(x)) = f(x). 이론적으로는 단순하지만 실무에선 여러 층의 메커니즘이 필요하다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "HTTP POST 는 멱등이 아니니 PUT 으로 바꾸면 된다."**
HTTP 메소드의 정의된 멱등성과 **애플리케이션 레벨 멱등성** 은 다르다. PUT 으로 만들어도 서버가 같은 PUT 을 두 번 받아 매번 `INSERT` 하면 중복이 생긴다. 멱등은 서버 구현 책임이지 메소드 선택의 문제가 아니다.

**오해 2: "서버에서 자동 증가 ID 를 발급하면 된다."**
이러면 클라이언트가 재시도할 때마다 다른 ID 가 생긴다. 한 번에 5개의 todo 가 만들어진다. 멱등성을 원하면 **ID 는 클라이언트가 발급** 해야 한다 (UUIDv4 또는 UUIDv7).

**오해 3: "UPSERT 만 쓰면 다 멱등이다."**
UPSERT 는 "행의 최종 상태" 가 멱등인 경우(state-based)만 안전하다. "balance += 100" 같은 **연산(delta)** 은 두 번 적용하면 200이 추가된다. Delta 연산은 별도의 dedup 메커니즘 필요.

**오해 4: "Idempotency-Key 헤더만 보내면 Stripe 처럼 안전하다."**
Stripe 가 안전한 건 헤더 + 서버가 키-응답을 24h 캐싱 + 결정적 처리이기 때문이다. 헤더만 보내고 서버가 캐싱 안 하면 의미 없다. 또 캐시 TTL 이 지나면 같은 키도 재처리될 수 있다.

**오해 5: "dedup table 만 있으면 충분, mutation 본문 검증은 불필요."**
같은 키로 다른 본문이 오면? Stripe 는 conflict 에러를 반환한다. 본문 hash 도 dedup table 에 같이 저장해야 진짜 안전하다.

---

## ✨ 올바른 이해와 사용

3 단계 방어선:

**1단계: 클라이언트 발급 ID** — 모든 entity 와 mutation 에 UUID 를 클라이언트가 생성.

```kotlin
data class CreateTodoMutation(
    val id: String = UUID.randomUUID().toString(),      // entity id
    val opId: String = UUID.randomUUID().toString(),    // mutation id (idempotency key)
    val title: String,
    val createdAt: Long = System.currentTimeMillis()
)
```

**2단계: 서버 dedup table** — 처리한 opId 를 일정 기간 기억.

```sql
CREATE TABLE mutation_log (
  op_id           UUID PRIMARY KEY,
  actor_id        UUID NOT NULL,
  payload_hash    BYTEA NOT NULL,                       -- body fingerprint
  result_json     JSONB,                                -- 캐시된 응답
  applied_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX ON mutation_log (applied_at);
```

**3단계: 도메인 레벨 멱등** — UPSERT 와 conditional update.

```sql
INSERT INTO todos (id, title, created_at)
VALUES ($1, $2, $3)
ON CONFLICT (id) DO NOTHING;     -- 또는 DO UPDATE SET ... WHERE 조건
```

처리 흐름:

```
1. opId 로 mutation_log 조회
   ├─ 있고 hash 일치 → 캐시된 result_json 반환 (재처리 X)
   ├─ 있고 hash 불일치 → 409 Conflict (같은 키, 다른 본문)
   └─ 없음 → 진행
2. 트랜잭션 시작
3. 도메인 변경 적용 (UPSERT, conditional update)
4. mutation_log 에 INSERT (op_id, hash, result)
5. 커밋
6. result 반환
```

핵심: 3 ~ 4 가 같은 트랜잭션 안에 있어야 한다. 그래야 "도메인은 변경됐는데 mutation_log 기록 실패" 같은 경계 상태가 없다.

---

## 🔬 내부 동작 원리

**at-least-once + idempotent = exactly-once effect** :

분산 시스템에서 진짜 exactly-once delivery 는 거의 불가능하다(FLP, Kafka EOS 도 일정 조건 하에서만). 그러나:
- **at-least-once delivery** : 메시지를 최소 한 번 전달 (필요시 재전송). 구현 쉬움.
- **idempotent processing** : 두 번 처리해도 결과 같음.

이 둘을 합치면 **effect 가 exactly-once 와 동일** 하다. Kafka EOS, Stripe Idempotency-Key, AWS SQS FIFO dedup 모두 이 패턴이다.

**Concurrent retry 의 위험** : 클라이언트가 timeout 으로 재시도하는데, 첫 요청이 아직 서버에서 처리 중이라면? mutation_log INSERT 가 PK 충돌하면 두 번째 요청은 "기다리거나 fail-fast" 해야 한다.

```sql
-- pessimistic: 첫 요청이 끝날 때까지 대기
SELECT * FROM mutation_log WHERE op_id = $1 FOR UPDATE;
```

또는 PK 충돌 시 unique violation 을 잡아 200ms 후 재조회하는 방식. Stripe 는 처리 중인 키에 대해 409 + Retry-After 응답.

**dedup table TTL** : 영원히 두면 무한 증가한다. 일반적으로 24h ~ 7d. 클라이언트의 재시도 윈도우보다 길어야 한다. 모바일 앱에서 백그라운드 큐가 일주일 살아있을 수 있다면 TTL = 8일.

**Delta 연산의 멱등화** :

```sql
-- 비멱등 (counter += 1)
UPDATE counters SET value = value + 1 WHERE id = ?;

-- 멱등화: op_id 기록과 함께
INSERT INTO counter_ops (op_id, counter_id, delta) VALUES (?, ?, 1)
ON CONFLICT (op_id) DO NOTHING;

-- 실제 카운터는 별도 view 또는 materialize
SELECT counter_id, SUM(delta) AS value
FROM counter_ops GROUP BY counter_id;
```

CRDT G-Counter 가 정확히 이 아이디어를 일반화한 것이다 (5장).

---

## 💻 실전 실험

서버 멱등 mutation handler (TypeScript / Express + Postgres):

```typescript
import { createHash } from 'crypto';

async function handleMutation(req: Request, res: Response) {
  const opId = req.headers['idempotency-key'] as string ?? req.body.opId;
  if (!opId) return res.status(400).json({ error: 'missing op_id' });

  const bodyHash = createHash('sha256').update(JSON.stringify(req.body)).digest();

  const result = await pool.transaction(async (tx) => {
    // 1. dedup 확인
    const existing = await tx.query(
      'SELECT payload_hash, result_json FROM mutation_log WHERE op_id = $1 FOR UPDATE',
      [opId]
    );
    if (existing.rows.length > 0) {
      const row = existing.rows[0];
      if (!row.payload_hash.equals(bodyHash)) {
        throw new ConflictError('same op_id, different payload');
      }
      return { cached: true, ...row.result_json };
    }

    // 2. 도메인 적용 (예: todo 생성)
    const todoRes = await tx.query(`
      INSERT INTO todos (id, title, owner_id, created_at)
      VALUES ($1, $2, $3, NOW())
      ON CONFLICT (id) DO NOTHING
      RETURNING *`,
      [req.body.id, req.body.title, req.user.id]
    );
    const todo = todoRes.rows[0] ?? await tx.query('SELECT * FROM todos WHERE id = $1', [req.body.id]).then(r => r.rows[0]);

    const result = { todo, server_lsn: todo.server_lsn };

    // 3. mutation_log 기록
    await tx.query(`
      INSERT INTO mutation_log (op_id, actor_id, payload_hash, result_json)
      VALUES ($1, $2, $3, $4)`,
      [opId, req.user.id, bodyHash, result]
    );

    return result;
  });

  res.json(result);
}
```

클라이언트 측 재시도 (Kotlin + OkHttp):

```kotlin
suspend fun pushWithRetry(mutation: Mutation): PushResult {
    var attempt = 0
    while (true) {
        try {
            val req = Request.Builder()
                .url("$base/mutations")
                .header("Idempotency-Key", mutation.opId)
                .post(json(mutation).toRequestBody())
                .build()
            val res = client.newCall(req).execute()
            if (res.code == 409) throw NonRetriableConflict(res.body!!.string())
            if (res.isSuccessful) return res.body!!.parseJson()
            if (res.code in 500..599) {
                attempt++
                delay(min(30_000L, (1L shl attempt) * 200 + Random.nextLong(0, 200)))
                continue
            }
            throw NonRetriable(res.code)
        } catch (e: IOException) {
            attempt++
            delay(min(30_000L, (1L shl attempt) * 200 + Random.nextLong(0, 200)))
        }
    }
}
```

같은 opId 가 핵심이다. 재시도마다 같은 키, 같은 본문.

---

## 📊 비교와 측정

| 방어선 | 막는 중복 | 비용 |
|--------|---------|------|
| 클라이언트 ID (UUID) | "서버 ID 발급 race" | 거의 0 |
| HTTP Idempotency-Key | "네트워크 재시도" | dedup table 행 |
| UPSERT (ON CONFLICT) | "동일 행 race insert" | unique index cost |
| Conditional UPDATE (WHERE lsn < ?) | "out-of-order 적용" | 추가 컬럼 비교 |
| Domain dedup (e.g. unique txid) | 비즈니스 의미적 중복 | 인덱스 + 검증 |

측정:
- **duplicate mutation rate** : `mutation_log` 에서 cached hit 비율. 0.1~1% 정상.
- **conflict rate (409)** : 비정상적으로 높으면 클라이언트가 같은 키 재사용 버그.
- **dedup table size** : TTL 정책 검증.

---

## 🤔 트레이드오프

**dedup TTL 길이 ↔ DB 크기** : 길수록 늦은 재시도도 안전, 짧으면 storage 절약. 절충점: 클라이언트 최대 큐 보존 기간 + 안전 마진.

**Strong consistency dedup ↔ 처리량** : `FOR UPDATE` 락은 동일 op_id 의 동시 요청을 직렬화하지만, 같은 user 의 다른 op 들을 막진 않는다. 만약 mutation_log 가 핫스팟이 되면 partitioned table 또는 별도 KV (Redis) 로 분리.

**Server-side ID ↔ Client-side ID** : 서버 ID 의 매력(짧은 정수, sequential)을 포기해야 한다. UUID 는 인덱스 비용이 크지만 (16B), UUIDv7 (timestamp-prefix) 가 클러스터링을 개선한다.

---

## 📌 핵심 정리

- 분산/모바일 환경에서 같은 mutation 이 두 번 도착하는 건 **예외가 아니라 평범한 경우** 다.
- **클라이언트 발급 UUID + 서버 dedup table + UPSERT** 의 3단계 방어선으로 멱등성을 확보.
- **at-least-once delivery + idempotent processing = exactly-once effect** — 진짜 EOS 가 어려운 분산 환경에서 실용적인 답.
- HTTP Idempotency-Key 는 도구일 뿐 — 서버가 키-결과 캐싱과 hash 검증을 해야 안전.
- Delta 연산(counter += 1)은 본질적으로 비멱등이므로 op_id 별로 누적하거나 CRDT 로 모델링.

---

## 🤔 생각해볼 문제

**Q1.** "좋아요 +1" 기능을 만든다. 멱등을 위해 op_id 를 도입하려는데, 동시에 사용자는 좋아요를 누르고/취소를 반복할 수 있다. 데이터 모델을 어떻게 잡아야 하는가?

> 💡 **해설**
> "좋아요" 는 (post_id, user_id) 의 set membership 으로 모델링하는 게 본질적으로 멱등이다. 같은 사용자가 같은 글에 두 번 좋아요 = 한 번 좋아요. `INSERT INTO likes (post_id, user_id) ON CONFLICT DO NOTHING`. 좋아요 취소도 `DELETE WHERE post_id=? AND user_id=?` — 두 번 실행 = 한 번 실행. 개수는 `COUNT(*)` 또는 materialized view 로 derive. 이러면 op_id dedup 없이도 자연 멱등. "+1, -1" 카운터로 모델링하면 멱등화에 op_id 가 필수가 되지만, set membership 모델은 도메인 자체가 멱등이라 단순해진다. 이것이 CRDT 의 2P-Set (또는 OR-Set) 의 핵심 아이디어다.

**Q2.** 클라이언트가 push 요청을 보내고 timeout 되어 재시도했다. 사실 첫 요청은 처리되었고, 두 번째 요청은 dedup hit 으로 캐시된 응답을 받았다. 그런데 캐시된 응답에 적힌 `server_lsn=100` 이 이미 다른 후속 mutation 들 때문에 outdated 다. 클라이언트는 이걸 어떻게 다뤄야 하나?

> 💡 **해설**
> dedup hit 시 캐시된 응답은 **그 mutation 의 결과** 만 신뢰 가능하다. 그 이후 서버 상태는 별도 pull 로 가져와야 한다. 따라서 클라이언트는 push 응답을 받은 후 항상 (또는 일정 조건에서) pull 을 트리거해야 한다. server_lsn 자체는 "그 mutation 이 받은 lsn" 으로 정확하지만, "현재 서버의 최신 lsn" 과는 다르다. 두 가지를 응답에 분리해서 담는 게 좋다: `{ mutation_lsn: 100, latest_lsn: 250 }`. 클라이언트는 latest_lsn 까지 catch-up 이 필요하다는 신호로 활용한다.

**Q3.** mutation_log 가 무한히 커진다. TTL 7일로 GC 하기 시작했다. 그런데 한 클라이언트가 정확히 7일 + 1시간 뒤에 push 재시도를 보냈다. 무슨 일이 일어나는가? 어떻게 보호할 수 있나?

> 💡 **해설**
> dedup table 에 op_id 가 없으므로 서버는 "새 요청" 으로 인식해 다시 처리한다. UPSERT 가 있으면 entity 중복은 막히지만, INSERT 의 경우 `ON CONFLICT DO NOTHING` 이라도 자식 행이나 부수 효과(이벤트 발행, 알림 발송)는 두 번 일어날 수 있다. 보호책: (1) TTL 을 클라이언트 최대 큐 수명보다 충분히 길게(예: 30일), (2) 클라이언트는 큐 항목에 작성 시점을 기록하고 TTL 보다 오래된 mutation 은 push 전에 사용자에게 "오래된 변경, 적용하시겠습니까?" 묻거나 폐기, (3) 서버 측에서 mutation 자체에 `created_at` 을 받아 너무 오래된 경우 거부(예: 410 Gone). 가장 견고한 건 (1)+(3) 조합이다.

---

<div align="center">

**[⬅️ 이전: 변경 추적과 tombstone](./02-change-tracking-and-tombstones.md)** | **[다음: 순서와 인과 ➡️](./04-order-and-causality.md)**

</div>
