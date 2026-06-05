# 동기화 모델 — push vs pull, 변경 로그

---

## 🎯 핵심 질문

- 클라이언트가 서버와 데이터를 맞추는 방식에는 **push, pull, hybrid** 가 있다. 각각 언제 쓰이는가?
- 매번 전체 데이터를 받지 않으려면 어떤 **cursor / lastSyncedAt** 메커니즘이 필요한가?
- **change log** 테이블은 어떤 구조여야 하고, 왜 단조 증가하는 sequence number 가 필요한가?
- **delta sync** 와 **full sync** 의 선택 기준은?
- 서버 측 sequence number 와 클라이언트 측 local sequence 는 어떻게 분리되는가?

---

## 🔍 왜 이게 존재하는가

전통적인 클라이언트-서버 모델에서는 매 요청마다 서버가 진실의 원천(source of truth)이다. 클라이언트는 `GET /todos` 로 전체 목록을 받고, `POST /todos` 로 새 항목을 만들고, 응답이 와야 화면이 갱신된다. 네트워크가 끊기면? 앱은 멈춘다.

로컬-우선(local-first) 앱은 다르다. 로컬 DB가 1차 진실이고 서버는 **백업 + 다른 기기와의 회합 장소** 다. 그러면 두 진실(local truth, server truth)을 어떻게 합칠 것인가? 이를 다루는 것이 **동기화 모델** 이다.

가장 단순한 무식한 방식은 "주기적으로 모든 데이터를 다 받기" 다. 100개 항목이든 100만 개 항목이든 통째로. 100만 개에서는 죽는다. 그래서 **변경분만** 주고받는 방식이 필요하고, "어디까지 받았는지" 를 기록해야 하며(cursor), 변경 자체를 별도 테이블로 남겨두어야 한다(change log).

ElectricSQL, Replicache, PowerSync, Linear sync engine 같은 현대 sync 엔진들이 공통으로 풀고 있는 첫 번째 문제가 바로 이것이다. CRDT 충돌 해소(Ch4-5)는 그다음 이야기다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "WebSocket 만 있으면 sync 가 된다."**
WebSocket 은 전송(transport)일 뿐이다. 어떤 변경을, 어떤 순서로, 누구에게, 얼마만큼 보낼지를 결정하는 **모델** 이 없으면 WebSocket 은 단지 빠른 RPC 일 뿐이다. 연결이 끊겼다 다시 붙으면 "그 사이에 놓친 메시지" 를 재전송할 수 있어야 진짜 sync 엔진이다.

**오해 2: `updated_at` 컬럼만 있으면 incremental sync 가 된다.**
"마지막 동기 이후 `updated_at > lastSyncedAt` 인 행만 가져오자" 는 매력적이지만 함정이 많다. (1) 서버 시계가 정확하지 않다, (2) 트랜잭션 커밋 시점과 `updated_at` 갱신 시점이 다르다, (3) 두 행이 같은 ms 에 update 되면 cursor 가 그중 하나를 놓친다. 그래서 production sync 엔진은 별도의 **단조 증가 sequence number** 를 쓴다.

**오해 3: "push 와 pull 둘 중 하나만 쓰면 된다."**
순수 push (변경 즉시 서버 호출)만 쓰면 오프라인 후 복귀 시 "그동안 다른 기기가 한 변경" 을 받을 길이 없다. 순수 pull (30초마다 폴링)은 실시간성이 떨어진다. 현대 sync 엔진은 거의 모두 **hybrid** 다 — 평소엔 push 로 즉시 올리고, WebSocket 또는 폴링으로 받고, 재연결 시 cursor 기반으로 따라잡는다.

**오해 4: "DELETE 는 그냥 행을 지우면 된다."**
지우면 cursor 에 잡히지 않으므로 다른 기기는 영원히 그 행을 들고 있다. → tombstone 이 필요하다(다음 장).

---

## ✨ 올바른 이해와 사용

**Push** : 로컬에서 변경이 발생하는 즉시 서버로 보낸다. 응답을 기다리지 않고 UI 는 이미 갱신된 상태(optimistic). 실패하면 큐에 쌓아두고 재시도.

**Pull** : 서버에서 "내가 모르는 변경" 을 가져온다. cursor 를 보내고 그보다 큰 변경을 받는다.

**Hybrid** :
- 로컬 변경 → push 큐 → 서버 (write path)
- 서버 변경 → WebSocket 푸시 또는 polling → 로컬 적용 (read path)
- 재연결 시 마지막 cursor 부터 pull (catch-up)

핵심 구조:

```
┌──────────────┐       push (mutations)        ┌──────────────┐
│  Local DB    │ ─────────────────────────────▶│  Server DB   │
│              │                                │              │
│  + push      │ ◀────────────────────────────  │  + change    │
│    queue     │   pull (cursor > lsn)          │    log       │
│  + last_lsn  │                                │  + lsn seq   │
└──────────────┘                                └──────────────┘
        ▲                                              │
        └────────── WebSocket: new lsn=N ──────────────┘
```

서버 sequence (LSN, log sequence number) 는 단조 증가하는 정수다. PostgreSQL 의 WAL LSN, MySQL 의 binlog position, 또는 단순한 `BIGSERIAL` 컬럼이다. 클라이언트는 "내가 본 마지막 lsn = 12345" 만 기억하면 `WHERE lsn > 12345 ORDER BY lsn` 으로 정확히 그다음을 받을 수 있다.

---

## 🔬 내부 동작 원리

서버 측 change log 테이블 (Postgres):

```sql
CREATE TABLE change_log (
  lsn         BIGSERIAL PRIMARY KEY,         -- 단조 증가, 절대 재사용 X
  txid        BIGINT NOT NULL,               -- 같은 트랜잭션 내 변경 묶기
  table_name  TEXT NOT NULL,
  row_id      UUID NOT NULL,
  op          TEXT NOT NULL,                 -- 'insert' | 'update' | 'delete'
  payload     JSONB NOT NULL,                -- 행의 새 값(또는 delta)
  actor_id    UUID NOT NULL,                 -- 누가 변경했는가
  committed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX ON change_log (lsn);
CREATE INDEX ON change_log (table_name, row_id, lsn DESC);
```

pull 쿼리:

```sql
SELECT * FROM change_log
WHERE lsn > $client_cursor
  AND visible_to($actor_id, table_name, row_id)
ORDER BY lsn
LIMIT 500;
```

`visible_to(...)` 는 권한 필터다. 모든 변경을 모든 사용자에게 주면 안 된다(6장에서 부분 동기 다룸).

**Sequence monotonicity 의 함정** : `BIGSERIAL` 이 단조 증가한다고 해서 **커밋 순서** 도 단조라는 보장은 없다. 트랜잭션 A 가 lsn=100 을 할당받은 뒤 트랜잭션 B 가 lsn=101 을 받고, B 가 먼저 커밋되면 — pull 이 lsn=101 까지 읽고 cursor 를 101 로 올리는 순간 A 가 커밋된다. A 는 영원히 누락된다.

해결책:
1. **`pg_current_snapshot()`** 또는 `xmin` 을 함께 보내 "보이는 가장 작은 진행 중 트랜잭션 미만" 까지만 cursor 진행
2. 또는 lsn 할당과 커밋을 lock 으로 직렬화 (성능 손해)
3. ElectricSQL 은 logical replication 의 LSN 을 그대로 사용해 이 문제를 회피

클라이언트 측 push 큐:

```kotlin
@Entity(tableName = "mutation_queue")
data class Mutation(
    @PrimaryKey val id: String,              // UUID (멱등 키)
    val tableName: String,
    val rowId: String,
    val op: String,                          // insert/update/delete
    val payload: String,                     // JSON
    val localSeq: Long,                      // 클라이언트 단조 카운터
    val createdAt: Long,
    val attempts: Int = 0,
    val state: String                        // pending/in_flight/acked
)
```

`localSeq` 가 있어야 같은 행에 빠르게 두 번 update 한 게 순서 뒤집히지 않는다.

---

## 💻 실전 실험

간단한 hybrid sync 루프 (Kotlin, Android):

```kotlin
class SyncEngine(
    private val api: SyncApi,
    private val db: LocalDatabase,
    private val realtime: RealtimeChannel
) {
    suspend fun run() = coroutineScope {
        launch { pushLoop() }
        launch { pullLoop() }
        launch { realtimeLoop() }
    }

    private suspend fun pushLoop() {
        while (true) {
            val batch = db.mutationDao().nextPending(limit = 50)
            if (batch.isEmpty()) {
                delay(200)
                continue
            }
            try {
                val res = api.push(batch)
                db.mutationDao().markAcked(batch.map { it.id })
            } catch (e: IOException) {
                db.mutationDao().bumpAttempts(batch.map { it.id })
                delay(backoff(batch.first().attempts))
            }
        }
    }

    private suspend fun pullLoop() {
        while (true) {
            val cursor = db.metaDao().get("server_cursor")?.toLong() ?: 0L
            val res = api.pull(cursor, limit = 500)
            db.applyChanges(res.changes)
            db.metaDao().set("server_cursor", res.nextCursor.toString())
            if (res.changes.isEmpty()) delay(5_000) else delay(50)
        }
    }

    private suspend fun realtimeLoop() {
        realtime.events.collect { evt ->
            // hint: "new changes available, pull soon"
            // 실제 데이터는 pull 로 가져와 ordering 보존
        }
    }
}
```

WebSocket 이벤트는 **데이터** 가 아니라 **힌트(wake-up)** 로 쓰는 게 안전하다. 데이터를 직접 보내면 retry/dedup/ordering 을 또 짜야 한다. Linear, Figma 등이 이 패턴을 쓴다.

---

## 📊 비교와 측정

| 모델 | 실시간성 | 오프라인 복구 | 서버 부하 | 구현 난이도 |
|------|---------|-------------|----------|-----------|
| 순수 pull (폴링) | 낮음 (간격만큼) | 자연스러움 | 일정 (idle 도 호출) | 쉬움 |
| 순수 push | 즉시 (online 시) | 한 방향만 | 발생량만큼 | 중간 |
| Long polling | 거의 즉시 | 좋음 | 중간 | 중간 |
| WebSocket hybrid | 즉시 | 매우 좋음 | 효율적 | 어려움 |
| SSE + push | 즉시 (1방향) | 좋음 | 효율적 | 중간 |

측정 지표:
- **catch-up latency** : 30분 오프라인 후 재연결 → 모든 변경 적용까지 시간
- **steady-state RTT** : 한 기기에서 변경 → 다른 기기 화면에 보이기까지
- **bytes per change** : delta 압축이 잘 되는가
- **queue depth p99** : push 큐가 비정상적으로 쌓이지 않는가

---

## 🤔 트레이드오프

**push 즉시성 ↔ 배터리/네트워크** : 변경마다 즉시 push 하면 셀룰러에서 radio 가 깨어난다. 200ms~1s 짧은 debounce 가 일반적이다.

**full sync ↔ delta sync** : 작은 데이터셋(<1MB)이면 매번 full 이 단순하고 안전하다. 큰 데이터셋은 delta 필수, 단 cursor 손실/skew 시 fallback 으로 full 재동기화 경로가 있어야 한다.

**서버 LSN ↔ 분산 LSN** : 단일 PG 인스턴스면 BIGSERIAL 로 충분하다. 샤딩하면 LSN 단조성이 깨지므로 vector clock 또는 HLC 가 필요(4장).

---

## 📌 핵심 정리

- Sync 모델은 **push (write path) + pull (read path) + hybrid notification** 의 조합이다.
- 매번 전체를 받지 않으려면 **change log + cursor** 가 필요하고, cursor 의 단위는 단조 증가 sequence (LSN) 다.
- `updated_at` 만 믿으면 동시 커밋, 시계 스큐, 트랜잭션 가시성 문제로 변경을 잃는다.
- WebSocket 은 **데이터 전송** 보다는 **wake-up hint** 로 쓰면 ordering/retry 책임이 단순해진다.
- Sequence 단조성과 트랜잭션 커밋 순서는 다르다 — `xmin` / snapshot 으로 보정해야 안전하다.

---

## 🤔 생각해볼 문제

**Q1.** 모바일 앱에서 push 큐에 10,000개의 mutation 이 쌓였다. 한 번에 다 보내려 하니 서버가 413(Payload Too Large)을 반환한다. 어떻게 배치 전략을 짤 것인가?

> 💡 **해설**
> 동적 배치 크기 조절(adaptive batching)이 답이다. 시작값(예: 100개)에서 보내고 성공하면 1.5배 증가, 413/429 받으면 절반으로 감소. 또한 payload 바이트 수 기준(예: 256KB)으로도 자르고, 단일 mutation 이 그 한계를 넘으면 별도 청크 업로드 경로로 보낸다. 큐가 비정상적으로 큰 경우 사용자에게 "동기화 중…" 진행률을 보여주고, FIFO 순서는 반드시 유지해야 같은 행의 update 순서가 뒤집히지 않는다.

**Q2.** 서버에서 `BIGSERIAL` lsn 을 쓰는데 한 클라이언트가 cursor=12345 로 pull 했더니 lsn=12346 이 안 보이고 12347 만 받았다. 다음 pull 에서 12346 이 나타나면 클라이언트는 이를 받을 수 있는가?

> 💡 **해설**
> 받을 수 없다. cursor 를 12347 로 올린 순간 12346 은 영구 누락된다. 이것이 "커밋 순서 ≠ lsn 순서" 문제다. 해결책: pull 의 cursor 는 "보이는 가장 작은 진행 중 트랜잭션의 lsn 미만" 까지만 진행해야 한다. Postgres 라면 `pg_snapshot_xmin(pg_current_snapshot())` 를 함께 응답에 담아, 클라이언트가 그 미만의 lsn 만 confirmed 로 표시. ElectricSQL/Debezium 은 logical replication slot 의 confirmed_flush_lsn 으로 이 보장을 자연스럽게 얻는다.

**Q3.** Push only 모델 (서버→클라이언트 알림 없음) 로 시작했다. 한 사용자가 폰과 노트북을 함께 쓴다. 폰에서 만든 메모가 노트북에 안 보인다는 컴플레인이 온다. 가장 작은 변경으로 양방향 sync 를 추가하려면?

> 💡 **해설**
> 즉시 WebSocket 을 도입할 필요는 없다. 가장 작은 변경은 (1) 서버에 change_log 테이블이 이미 있다는 가정하에 (2) 클라이언트에 polling pull 루프(예: 10초 간격, foreground only)와 lastCursor 메타 컬럼을 추가하는 것이다. 효율성은 낮지만 즉시 양방향이 작동한다. 트래픽이 문제가 되면 (3) SSE 또는 WebSocket 으로 "새 변경 있음" hint 만 받고 실제 데이터는 같은 pull endpoint 로 가져오게 발전시킨다. 핵심은 데이터 경로(pull)와 알림 경로(notify)를 분리해서 알림 채널을 나중에 갈아끼울 수 있게 두는 것이다.

---

<div align="center">

**[홈으로 🏠](../README.md)** | **[다음: 변경 추적과 tombstone ➡️](./02-change-tracking-and-tombstones.md)**

</div>
