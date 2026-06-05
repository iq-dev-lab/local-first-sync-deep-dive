# 트랜잭션과 동시성 — ACID, WAL, 코루틴

---

## 🎯 핵심 질문

- ACID는 추상 개념이 아니라 **SQLite 안에서 구체적으로 어떻게 구현되는가**?
- WAL 모드는 왜 "다중 reader + 1 writer"가 가능한가? 그 단일 writer는 어떻게 직렬화되는가?
- 메인 스레드에서 DB를 호출하면 왜 ANR이 나는가? 코루틴 + `withTransaction`은 이 문제를 어떻게 해결하는가?
- `SQLITE_BUSY` / `SQLITE_LOCKED`는 어떤 상황에서 발생하며, 어떻게 회피·재시도해야 하는가?
- 트랜잭션 경계를 **어디서** 잡아야 하는가 — DAO? UseCase? Repository?

---

## 🔍 왜 이게 존재하는가

데이터베이스의 가장 큰 가치는 **부분적으로 실패해도 일관성을 유지**하는 것이다. 송금 트랜잭션의 고전적 예시처럼, "내 계좌에서 차감" → "상대 계좌에 입금" 둘 사이에서 앱이 죽으면 한쪽만 적용되어선 안 된다.

로컬-퍼스트 앱에서는 이 패턴이 더 자주 나타난다.

- 노트 작성 → 노트 row insert + 동기화 큐 row insert → **둘이 같이** 성공해야 함.
- CRDT 머지 → 여러 row 동시 업데이트 + 버전 메타 업데이트.
- 마이그레이션 → 수십 개 ALTER가 **모두** 성공하거나 **모두** 롤백.

ACID 없이 이를 직접 구현하려면 매번 "수동 롤백 코드"를 짜야 한다. 그리고 그건 거의 항상 버그난다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1.** "Room은 알아서 트랜잭션 처리한다."
단일 메서드 호출(`upsert`, `update`)은 SQLite의 암묵 트랜잭션으로 한 statement씩 commit된다. **여러 DAO 호출을 한 단위로 묶고 싶으면 명시적으로 `withTransaction`** 으로 감싸야 한다.

**오해 2.** "WAL 모드면 writer도 동시 실행된다."
아니다. **writer는 여전히 1개**. WAL이 가능하게 한 것은 reader가 writer와 같이 동작하는 것뿐이다. writer 둘은 여전히 SQLITE_BUSY로 충돌한다.

**오해 3.** "메인 스레드에서 빠른 DB 호출은 괜찮다."
Room은 `allowMainThreadQueries()`를 명시적으로 호출하지 않으면 메인 스레드 호출에서 예외를 던진다. 이유는 빠른 쿼리도 락 경합·체크포인트로 갑자기 100ms+ 걸릴 수 있고, 그게 ANR을 만들기 때문.

**오해 4.** "`@Transaction` 어노테이션을 모든 곳에 붙이는 게 안전하다."
트랜잭션을 길게 잡을수록 writer 락을 오래 쥐고, 다른 writer를 기다리게 만든다. 또 트랜잭션 안에서 네트워크 호출·`Thread.sleep`을 하는 건 **금기**.

**오해 5.** "코루틴이면 자동으로 IO 디스패처에서 실행된다."
Room 2.6+의 `suspend` DAO 메서드는 내부적으로 `RoomDatabase`가 잡은 디스패처(기본은 Architecture Components Executor)에서 돈다. 명시적으로 `Dispatchers.IO`로 옮길 필요는 없지만, 트랜잭션 안에서 `withContext`로 다른 디스패처로 점프하면 **트랜잭션이 깨질 수 있다**.

---

## ✨ 올바른 이해와 사용

### ACID, 구체적으로

- **A (Atomicity):** 트랜잭션 안의 모든 statement가 다 commit 되거나 다 롤백. SQLite는 rollback journal 또는 WAL을 이용해 이를 구현.
- **C (Consistency):** CHECK, FOREIGN KEY, UNIQUE 같은 제약을 위반하면 commit 거부. Room의 `foreignKeys`로 선언.
- **I (Isolation):** 동시 트랜잭션이 서로의 미완 상태를 보지 못함. SQLite는 **serializable** 격리(WAL에서는 snapshot)로 가장 강한 보장.
- **D (Durability):** commit이 성공하면 전원 끊겨도 살아남음. `fsync` + `synchronous` PRAGMA가 좌우(1장).

### Connection pool 구조 (Room)

WAL 모드에서 Room은 connection pool을 유지한다(기본: reader N개 + writer 1개; 정확한 N은 기기 코어 수 기반).

```
              Coroutine / Thread
                     |
                     v
            +-----------------+
            |   Room façade   |
            +-----------------+
              |          |
       readers|          | writer (exclusive)
              v          v
   +--------+ +--------+ +--------+
   | conn 1 | | conn 2 | | conn W |
   | reader | | reader | | writer |
   +--------+ +--------+ +--------+
         \    |    /         |
          \   |   /          |
           v  v  v           v
         SHM/WAL coordination
                |
                v
         my.db / my.db-wal
```

- 모든 reader는 자기 시작 시점의 snapshot을 본다.
- writer는 풀에서 단 하나만 동시에 쥘 수 있다(다른 writer는 BUSY 또는 대기).

### `withTransaction` — suspend로 안전한 묶음

```kotlin
import androidx.room.withTransaction

suspend fun moveNote(noteId: Long, toFolder: Long) {
    db.withTransaction {
        val n = noteDao.findById(noteId) ?: return@withTransaction
        noteDao.update(n.copy(folderId = toFolder, updatedAt = now()))
        folderDao.incCount(toFolder)
        folderDao.decCount(n.folderId)
    }
}
```

`withTransaction`은 내부적으로 같은 connection을 유지하며, 코루틴이 어떤 스레드로 옮겨가도 그 connection에서 BEGIN/COMMIT을 한다. **트랜잭션 내부에서 다른 디스패처로 `withContext` 하면 안 된다** — connection이 다른 스레드로 이동하면 SQLite의 thread-affinity 가정을 깰 수 있다.

### `@Transaction` 어노테이션

DAO 메서드 위에 붙이면 그 메서드 전체가 트랜잭션. `@Relation` 사용 메서드에는 사실상 필수(2-쿼리 일관성).

```kotlin
@Dao interface NoteDao {
    @Transaction
    @Query("SELECT * FROM notes WHERE id = :id")
    suspend fun findWithComments(id: Long): NoteWithComments?

    @Transaction
    suspend fun moveAtomic(noteId: Long, toFolder: Long) {
        // 여러 DAO 메서드 호출 가능
    }
}
```

---

## 🔬 내부 동작 원리

### WAL의 reader-writer 협력

```
시간 ──────────────────────────────────────────>

Writer  : ----BEGIN--wal append--wal append--COMMIT--->
                                                 ^ fsync(wal)
Reader1 : --BEGIN(snapshot @ t1)--read--read--END--->
Reader2 :         --BEGIN(snapshot @ t2)--read--END--->
                                                 (writer commit 후)
Reader3 :                                  --BEGIN(snapshot @ t3, 새 데이터)-->
```

- Reader1, Reader2는 writer COMMIT 이전 snapshot을 본다.
- Reader3는 새 snapshot을 본다.
- Writer는 reader를 기다리지 않고 append.

### Lock 상태 머신 (rollback journal 모드)

```
UNLOCKED
   |
   v  (SELECT 시작)
SHARED ──── 여러 reader 가능
   |
   v  (INSERT/UPDATE 시작)
RESERVED ── reader는 계속 가능, 다른 writer는 못 들어옴
   |
   v  (commit 직전)
PENDING ─── 새 reader 차단, 기존 reader 끝나기 기다림
   |
   v
EXCLUSIVE ─ 혼자, 디스크 쓰기
```

WAL 모드는 이 머신을 거의 우회한다. WAL의 단일 writer 제약은 **WAL 파일의 append를 직렬화**해야 하기 때문에 존재한다.

### SQLITE_BUSY가 나오는 경로

```
[Coroutine A]                    [Coroutine B]
  withTransaction { ... }          withTransaction { ... }
     ↓                                ↓
  writer conn 획득                  writer conn 대기
     ↓                                |
  BEGIN ... commit                    | (busy_timeout 동안 대기)
     ↓                                ↓
  writer conn 해제                  writer conn 획득
                                      ↓
                                     BEGIN ... commit
```

Room은 기본적으로 `busy_timeout`(보통 30초)을 두어 두 번째 writer가 잠시 기다리게 한다. 그래도 못 잡으면 `SQLiteException: SQLITE_BUSY`가 던져진다.

### 메인 스레드와 ANR

Android는 메인 스레드가 5초 이상 응답이 없으면 ANR 다이얼로그를 띄운다. DB 호출이 다음 셋 중 하나면 메인을 막을 수 있다.

1. 락 경합으로 다른 writer 기다림.
2. 큰 트랜잭션의 commit fsync.
3. WAL 체크포인트(보통 1000 페이지 단위 자동).

따라서 Room은 메인 스레드 호출을 기본 차단한다. 우회는 `Room.databaseBuilder(...).allowMainThreadQueries()` — **테스트 외엔 쓰지 말 것**.

---

## 💻 실전 실험

### 1) BUSY 재현

```kotlin
suspend fun stress(db: AppDatabase) = coroutineScope {
    repeat(20) { i ->
        launch(Dispatchers.IO) {
            try {
                db.withTransaction {
                    db.noteDao().upsert(Note(title = "t$i", body = "b", authorId = 1))
                    delay(50)  // 일부러 길게 잡기
                }
            } catch (e: SQLiteException) {
                println("BUSY @ $i: ${e.message}")
            }
        }
    }
}
```

`delay(50)` 같은 suspend를 트랜잭션 안에 두면 writer 락을 50ms씩 쥐고, 다른 코루틴은 차례로 대기한다. busy_timeout 안에 들어오면 OK, 넘으면 BUSY.

### 2) 트랜잭션 묶음의 효과 측정

```kotlin
suspend fun benchInsert(db: AppDatabase) {
    val dao = db.noteDao()
    // (a) 트랜잭션 없이
    val t1 = measureTimeMillis {
        repeat(1000) { dao.upsert(Note(title = "a", body = "", authorId = 1)) }
    }
    // (b) 트랜잭션 안에서
    val t2 = measureTimeMillis {
        db.withTransaction {
            repeat(1000) { dao.upsert(Note(title = "b", body = "", authorId = 1)) }
        }
    }
    println("noTx=$t1ms, tx=$t2ms")  // 일반적으로 50~100배 차
}
```

### 3) `@Transaction`으로 2-쿼리 일관성 보장

```kotlin
@Dao interface NoteDao {
    @Transaction
    @Query("SELECT * FROM notes WHERE id = :id")
    suspend fun withComments(id: Long): NoteWithComments?
}
```

`@Transaction`이 없으면 부모 쿼리와 자식 쿼리 사이에 다른 writer가 끼어들어 **부모는 t1 snapshot, 자식은 t2 snapshot**을 볼 수 있다.

### 4) 안전한 재시도

```kotlin
suspend fun <T> retryOnBusy(times: Int = 3, block: suspend () -> T): T {
    var last: Throwable? = null
    repeat(times) {
        try { return block() } catch (e: SQLiteException) {
            if (e.message?.contains("BUSY") == true) {
                last = e; delay(50L * (it + 1))
            } else throw e
        }
    }
    throw last ?: IllegalStateException()
}
```

---

## 📊 비교와 측정

### 트랜잭션 경계 패턴별 비교

| 패턴 | 트랜잭션 위치 | 장점 | 단점 |
|------|--------------|------|------|
| DAO 단일 메서드 | DAO `@Transaction` | 캡슐화 좋음 | 여러 DAO 묶기 어려움 |
| Repository 메서드 | `db.withTransaction { ... }` | 도메인 단위 일관성 | DAO 간 결합 |
| UseCase 레벨 | UseCase에서 withTransaction 호출 | 비즈니스 트랜잭션 표현 | 트랜잭션 길어질 위험 |
| Saga (네트워크 포함) | 트랜잭션 없음, 보상 트랜잭션 | 네트워크 가능 | 부분 실패 처리 복잡 |

**규칙:** 트랜잭션 안에서 **네트워크·외부 IO·`withContext`·`delay` 절대 금지**. 트랜잭션은 짧고 빠르게.

### 격리 수준 비교

| DB | 기본 격리 | SQLite WAL |
|----|---------|-----------|
| PostgreSQL | Read Committed | (없음) |
| MySQL InnoDB | Repeatable Read | (없음) |
| SQL Server | Read Committed | (없음) |
| **SQLite WAL** | **Snapshot (사실상 Serializable)** | - |

SQLite는 다른 DBMS보다 격리가 **강한 편**이다. 트레이드오프는 writer 동시성이 낮은 것.

---

## 🤔 트레이드오프

- **긴 트랜잭션 vs 짧은 트랜잭션:** 길수록 일관성 범위는 넓지만 다른 writer를 막는다. ETL 같은 케이스는 chunk(예: 500 row씩) commit이 표준.
- **`@Transaction` 남용:** 한 DAO 호출 = 한 statement는 굳이 감쌀 필요 없다. 이미 SQLite가 암묵 트랜잭션으로 처리.
- **재시도 vs 직렬화:** 코루틴 mutex로 writer 호출을 직렬화하면 BUSY가 안 나지만 throughput이 떨어진다. 보통은 짧은 트랜잭션 + 재시도가 더 낫다.
- **메인 스레드 차단의 진짜 비용:** Compose에서 `LaunchedEffect`로 호출하면 알아서 코루틴 컨텍스트로 가지만, click handler 같은 곳에서 무심코 호출하면 잡힌다. lint/detekt 규칙 추가가 좋다.
- **격리 강도:** SQLite의 강한 격리는 일반적으론 축복이지만, "이전 값과 새 값을 동시에 비교하면서 쓰기"는 어렵다. CRDT 머지(Ch4)에서 의식적으로 다뤄야 한다.

---

## 📌 핵심 정리

1. SQLite의 ACID는 추상이 아니라 **rollback journal/WAL + fsync + 락 머신**의 구체적 구현.
2. WAL은 **다중 reader + 1 writer** 동시성을 제공. writer 둘이 부딪히면 BUSY/LOCKED.
3. Room의 `withTransaction { ... }`은 suspend-safe하며 connection affinity를 보장한다. **트랜잭션 안에서 `withContext`·네트워크 호출 금지**.
4. 메인 스레드에서 DB 호출은 Room이 차단. ANR 위험 때문이며, 우회(`allowMainThreadQueries`)는 테스트 한정.
5. 트랜잭션 경계는 **DAO 단일 메서드보다는 Repository나 UseCase에서 비즈니스 단위**로 잡는 게 일반적. 단 짧게.
6. BUSY는 정상 신호일 수 있다. 짧은 backoff + 재시도가 표준 패턴.

> 다음 장에서는 트랜잭션이 commit된 직후 **어떻게 UI까지 변경이 전파되는가** — InvalidationTracker와 Flow의 결합을 본다.

---

## 🤔 생각해볼 문제

**Q1.** `withTransaction` 내부에서 `Dispatchers.IO.withContext { ... }`로 컨텍스트를 바꾸면 왜 위험한가? 그래도 트랜잭션 안에서 다른 suspend 함수를 호출해야 한다면?

> 💡 **해설**
> Room의 트랜잭션은 **특정 connection**에 고정되어 있고, 그 connection은 `withTransaction`이 잡은 thread-local에 묶여 있다. 다른 디스패처로 점프하면 같은 connection이 다른 스레드에서 쓰이게 되어 SQLite의 thread-affinity와 트랜잭션 추적이 깨질 수 있다(Room이 명시적으로 막거나 미정의 동작). 안전한 패턴은 **트랜잭션 안에서 호출하는 suspend는 모두 같은 trasaction context를 통과하는 Room DAO 호출로 한정**하는 것. 굳이 외부 suspend가 필요하면 트랜잭션 전후로 빼서 입력/출력을 미리 준비해서 트랜잭션 안에는 DB 호출만 들어가게 한다.

**Q2.** WAL 모드에서 reader가 항상 자신의 시작 시점 snapshot을 본다면, "방금 내가 commit한 데이터를 같은 코루틴에서 바로 SELECT"하면 보이는가?

> 💡 **해설**
> 보인다. snapshot은 **새 reader transaction이 시작될 때** 결정된다. `withTransaction` 안에서 INSERT 후 SELECT를 하면 같은 트랜잭션 안이므로 당연히 보이고, 트랜잭션 밖에서 INSERT 후 별도 SELECT를 호출해도 그 SELECT는 새 트랜잭션을 시작하므로 최신 snapshot(이미 commit된 데이터 포함)을 본다. 다른 코루틴/connection이 같은 시각에 시작한 reader transaction이 있다면 그쪽은 옛 snapshot을 보지만, 자기 호출은 최신을 본다.

**Q3.** 동기화 큐(`pending_ops` 테이블)에 작업을 넣은 뒤 즉시 백그라운드 워커가 그걸 읽어 서버에 보내는 시나리오에서, "큐 insert + 노트 변경"을 같은 트랜잭션에 묶는 것이 왜 중요한가?

> 💡 **해설**
> 두 가지 시나리오가 갈라진다. (a) **노트는 변경되었는데 큐에는 안 들어감** → 서버는 영원히 그 변경을 모름(영구 divergence). (b) **큐에 들어갔는데 노트는 롤백됨** → 워커가 존재하지 않는 변경을 서버에 보내려다 실패(잘못된 동기화). 한 트랜잭션에 묶으면 둘 다 성공하거나 둘 다 롤백되어 이 두 시나리오가 모두 사라진다. 이게 **outbox 패턴**의 기본이며 Ch3에서 동기화 레이어를 만들 때 다시 만난다. 추가로, 트랜잭션 commit 후 워커를 깨우려면 `InvalidationTracker`의 변경 알림을 사용하면 잘 맞물린다(다음 장).

---

<div align="center">

**[⬅️ 이전: Room](./02-room-overview.md)** | **[다음: Flow로 반응형 쿼리 ➡️](./04-reactive-queries-with-flow.md)**

</div>
