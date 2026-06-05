# 3층 아키텍처 개요 — 로컬 DB · 동기화 엔진 · 충돌 해결

---

## 🎯 핵심 질문

- Local-first 시스템은 왜 자연스럽게 3층 구조로 분리되는가?
- 1층(로컬 DB)이 보장해야 하는 것은 무엇인가? "반응형 쿼리"는 왜 필수인가?
- 2층(동기화 엔진)의 책임 경계는 어디까지인가? 충돌 해결도 여기서 하는가?
- 3층(충돌 해결)이 별도 층인 이유는? CRDT, LWW, 수동 병합의 위치는?
- 각 층의 인터페이스 계약은 어떻게 정의되어야 다음 챕터들과 연결되는가?
- 이 3층 분리를 어기면 어떤 코드 부패가 생기는가?

---

## 🔍 왜 이게 존재하는가

지금까지 본 모든 결정 (즉각 반응, 권위 이동, CRDT 도입)을 한 코드베이스에 우겨넣으면 빠르게 카오스가 된다.

```kotlin
// ❌ 책임 혼재 — 흔한 안티패턴
class TodoRepository(
    private val db: Room,
    private val ws: WebSocket,
    private val crypto: Crypto
) {
    suspend fun add(text: String) {
        val todo = Todo(UUID.randomUUID().toString(), text)
        db.insert(todo)
        // 동기화 로직이 여기에...
        val encrypted = crypto.encrypt(todo)
        ws.send(SyncMessage("INSERT", encrypted))
        // 충돌 해결도 여기에...
        ws.onMessage { msg ->
            val incoming = crypto.decrypt(msg)
            val existing = db.get(incoming.id)
            if (existing != null && existing.updatedAt > incoming.updatedAt) {
                // 기존 게 더 최신이면 무시
            } else {
                db.upsert(incoming)
            }
        }
        // 재시도, 백오프, 토큰 갱신, 네트워크 감지...
    }
}
```

이 코드는 6개월 뒤 유지보수가 불가능해진다. 데이터 모델 변경, 동기화 프로토콜 변경, 충돌 정책 변경이 모두 같은 클래스를 건드리기 때문이다.

해결책은 **명확한 3층 분리**다.

```
+---------------------------------------------------------+
|  UI Layer (Compose / React / SwiftUI)                   |
|  - 사용자 입력 받음                                       |
|  - 반응형 쿼리 구독                                       |
+----------------------+----------------------------------+
                       | observe(): Flow<List<T>>
                       | write(op): Unit
                       v
+---------------------------------------------------------+
|  ★ 1층: Local Database                                  |
|  - 영속 저장 (SQLite / Room / IndexedDB)                 |
|  - 반응형 쿼리 (트리거 → Flow emit)                       |
|  - 트랜잭션 보장                                          |
|  - Operation Log (outbox)                                |
+----------------------+----------------------------------+
                       | onLocalChange(): Stream<Op>
                       | applyRemote(op): Unit
                       v
+---------------------------------------------------------+
|  ★ 2층: Sync Engine                                     |
|  - outbox에서 op pull                                     |
|  - 네트워크로 push (재시도, 백오프)                       |
|  - 서버에서 remote op pull                                |
|  - 충돌 후보 → 3층에 위임                                  |
|  - 인증 토큰, 압축, 암호화                                 |
+----------------------+----------------------------------+
                       | merge(local, remote): Resolved
                       v
+---------------------------------------------------------+
|  ★ 3층: Conflict Resolution                             |
|  - CRDT (Y.Doc, Automerge)                               |
|  - LWW (timestamp 기반)                                  |
|  - 수동 병합 (사용자 UI)                                   |
|  - 비즈니스 규칙 (e.g. "삭제는 편집보다 약함")              |
+---------------------------------------------------------+
```

각 층은 독립적으로 교체 가능해야 한다. 1층을 Room → SQLDelight로 바꿔도 2층·3층은 그대로. 3층을 LWW → Yjs로 바꿔도 1층·2층은 그대로.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "Repository 패턴이면 충분하다"

Android의 Repository 패턴은 보통 "DB + Network"를 묶는다. 그건 2층 구조이지 3층이 아니다.

```kotlin
// ❌ 2층 Repository — 충돌 해결이 어디에도 없음
class TodoRepository(db: Dao, api: Api) {
    suspend fun add(t: Todo) { db.insert(t); api.send(t) }
    fun observe() = db.observe()
}

// 다른 기기에서 같은 todo가 변경되었을 때 어떻게 처리?
// → 코드 어디에도 명시되지 않음 → 사라지는 변경 발생
```

3층 분리는 충돌 해결을 **명시적 책임**으로 끌어올린다.

### 오해 2: "동기화 엔진이 충돌도 해결한다"

```kotlin
// ❌ 2층과 3층의 혼재
class SyncEngine {
    suspend fun handleRemote(op: RemoteOp) {
        val local = db.get(op.id)
        if (local != null) {
            // 충돌 해결 로직이 동기화 엔진에 있음
            if (op.timestamp > local.timestamp) db.upsert(op.toEntity())
            else { /* 무시 */ }
        } else {
            db.insert(op.toEntity())
        }
    }
}
```

문제: 충돌 정책을 바꾸고 싶을 때 (LWW → CRDT) 동기화 엔진을 뜯어야 한다. 또 같은 정책이 여러 엔티티에 다르게 적용될 때 if-else 지옥이 생긴다.

해결: 3층을 별도 인터페이스로 분리.

```kotlin
// ✅ 충돌 해결을 별도 층으로
interface ConflictResolver<T> {
    fun resolve(local: T?, remote: T): Resolution<T>
}

class LwwResolver<T : HasTimestamp> : ConflictResolver<T> {
    override fun resolve(local: T?, remote: T) = when {
        local == null -> Resolution.UseRemote(remote)
        local.timestamp >= remote.timestamp -> Resolution.UseLocal
        else -> Resolution.UseRemote(remote)
    }
}

class CrdtResolver<T>(private val crdt: Crdt<T>) : ConflictResolver<T> {
    override fun resolve(local: T?, remote: T) = 
        Resolution.UseMerged(crdt.merge(local, remote))
}

class SyncEngine(private val resolvers: Map<EntityType, ConflictResolver<*>>) {
    suspend fun handleRemote(op: RemoteOp) {
        val local = db.get(op.id)
        val resolver = resolvers[op.entityType]!!
        when (val result = resolver.resolve(local, op.payload)) {
            is Resolution.UseRemote -> db.upsert(result.value)
            is Resolution.UseMerged -> db.upsert(result.value)
            Resolution.UseLocal -> { /* nothing */ }
        }
    }
}
```

---

## ✨ 올바른 이해와 사용

### 1층: Local Database의 책임

**가져야 할 것**:
- 영속성(persistence) 보장 — fsync, WAL
- 반응형 쿼리 — INSERT/UPDATE/DELETE 시 구독자에 Flow emit
- 트랜잭션 — atomic batch
- Operation Log 테이블 (outbox) — 보낼 변경을 추적

**가지면 안 되는 것**:
- 네트워크 코드
- 충돌 해결 로직
- 인증/암호화

```kotlin
// 1층 인터페이스 (Ch3에서 자세히)
interface LocalStore<T> {
    fun observe(query: Query<T>): Flow<List<T>>
    suspend fun apply(op: Operation<T>)        // 단일 진입점
    suspend fun pendingOps(): List<Operation<T>>  // outbox
    suspend fun markSynced(opIds: List<String>)
}
```

핵심 통찰: **모든 쓰기는 Operation으로 표현**된다. 직접 INSERT/UPDATE/DELETE를 노출하지 않고, "이런 변경이 일어났다"는 Operation을 받아 처리한다. 이게 event-sourcing의 1층 적용이다.

`database-internals` 레포의 SQLite 챕터를 보면 WAL·fsync가 어떻게 영속성을 보장하는지 자세히 다룬다. `web-apis-deep-dive`의 IndexedDB 챕터는 브라우저 환경의 1층을 설명한다.

### 2층: Sync Engine의 책임

**가져야 할 것**:
- outbox에서 op를 pull해 서버로 push
- 서버에서 remote op를 pull해 1층에 apply
- 네트워크 실패 시 재시도·백오프
- 인증 토큰 갱신
- 네트워크 상태 감지 (online/offline)
- 압축/암호화 (선택)

**가지면 안 되는 것**:
- 직접 SQL
- 충돌 해결 로직 (3층에 위임)
- UI 코드

```kotlin
// 2층 인터페이스 (Ch4에서 자세히)
interface SyncEngine {
    fun start()
    fun stop()
    val state: StateFlow<SyncState>  // CONNECTED, SYNCING, OFFLINE, ERROR
    suspend fun forcePush()
    suspend fun forcePull()
}

class WebSocketSyncEngine(
    private val store: LocalStore<*>,
    private val resolver: ConflictResolver<*>,
    private val transport: SyncTransport
) : SyncEngine {
    
    private suspend fun pushLoop() {
        store.pendingOps().forEach { op ->
            try {
                transport.send(op)
                store.markSynced(listOf(op.id))
            } catch (e: IOException) {
                delay(backoff.next())
            }
        }
    }
    
    private suspend fun pullLoop() {
        transport.incoming().collect { remoteOp ->
            val local = store.get(remoteOp.entityId)
            val resolved = resolver.resolve(local, remoteOp.payload)
            store.apply(Operation.fromResolved(resolved))
        }
    }
}
```

### 3층: Conflict Resolution의 책임

**가져야 할 것**:
- 두 상태(local, remote)를 받아 하나로 합침
- 비즈니스 규칙 적용 (e.g. "차단된 사용자의 op는 거부")
- 정책별 전략 (CRDT, LWW, 수동 병합 등)

**가지면 안 되는 것**:
- DB 직접 접근
- 네트워크
- 부수효과 (pure function이 이상적)

```kotlin
// 3층 인터페이스 (Ch7~Ch9에서 자세히)
sealed class Resolution<out T> {
    object UseLocal : Resolution<Nothing>()
    data class UseRemote<T>(val value: T) : Resolution<T>()
    data class UseMerged<T>(val value: T) : Resolution<T>()
    data class NeedsUserInput<T>(val candidates: List<T>) : Resolution<T>()
}

interface ConflictResolver<T> {
    fun resolve(local: T?, remote: T): Resolution<T>
}
```

### 데이터 흐름 예시

```
시나리오: 사용자가 todo "운동" 추가

1. UI: TodoScreen.onAddClick("운동")
       ↓
2. UseCase: AddTodoUseCase.invoke("운동")
       ↓ Op.Insert(Todo(id=uuid, text="운동", lamport=42))
3. 1층: LocalStore.apply(op)
       - SQLite INSERT
       - outbox 테이블에 op 기록
       - observers에 Flow emit → UI 자동 갱신 (~3ms)
       ↓
4. 2층: SyncEngine.pushLoop()이 outbox 감지
       - transport.send(op)
       - 서버 → 다른 기기들로 fan-out
       - store.markSynced([op.id])
       
[다른 기기에서]
       ↓
5. 2층: SyncEngine.pullLoop()이 remote op 수신
       - 같은 id 로컬에 없으면 → Resolution.UseRemote
       - 있으면 → 3층에 위임
       ↓
6. 3층: ConflictResolver.resolve(local, remote)
       - LWW: lamport 비교
       - CRDT: merge()
       ↓ Resolution
7. 1층: LocalStore.apply(resolved op)
       - SQLite UPSERT
       - observers에 emit → UI 자동 갱신
```

각 화살표는 명확한 인터페이스 경계를 통과한다. 이게 3층 분리의 가치다.

---

## 🔬 내부 동작 원리

3층 사이의 경계를 어디에 두느냐가 시스템 설계의 핵심이다. 다음은 표준화된 경계 정의다.

### 경계 1: UI ↔ 1층

```
UI는 1층에 두 가지만 요청한다:
  observe(query): Flow<T>   — 데이터 보기
  dispatch(intent): Unit    — 동작 표현 (Op이 아닌 의도)

UseCase가 Intent를 Op으로 변환:
  AddTodoUseCase: Intent.AddTodo → Op.Insert(Todo(...))
```

### 경계 2: 1층 ↔ 2층

```
1층 → 2층: 
  store.outboxFlow(): Flow<List<Op>>   — push 대기 큐
  
2층 → 1층:
  store.apply(op)                       — 받은 변경 적용
  store.markSynced(opIds)               — 동기화 확정
```

### 경계 3: 2층 ↔ 3층

```
2층이 충돌 후보 발견 시:
  resolver.resolve(local, remote): Resolution
  
3층은 순수 함수, 부수효과 없음.
이게 3층 분리의 핵심 이점:
  - 단위 테스트 쉬움 (DB·네트워크 mock 불필요)
  - 정책 교체 쉬움
```

### 이 책의 챕터 매핑

각 층이 어느 챕터로 깊이 들어가는지 매핑하자.

```
+------+--------------------------------------------------------+
| Ch1  | (이 챕터) 철학 + 3층 개요                              |
+------+--------------------------------------------------------+
| Ch2  | SQLite 깊이 — WAL, fsync, 트랜잭션                     |
| Ch3  | Room/Dexie — 반응형 쿼리, 스키마 마이그레이션          |
|      | (= 1층의 구현 디테일)                                   |
+------+--------------------------------------------------------+
| Ch4  | 동기화 엔진 설계 — outbox, push/pull, 재시도           |
| Ch5  | 서버 토폴로지 — WebSocket, SSE, polling                |
| Ch6  | ID·시계 — UUID/ULID, Lamport, Hybrid Logical Clock     |
|      | (= 2층의 구현 디테일)                                   |
+------+--------------------------------------------------------+
| Ch7  | CRDT 기초 — G-Set, OR-Set, LWW-Register                |
| Ch8  | 텍스트 CRDT — RGA, Logoot, Y-CRDT                      |
| Ch9  | 그래프·트리 CRDT — Automerge, 트리 이동 문제           |
|      | (= 3층의 구현 디테일)                                   |
+------+--------------------------------------------------------+
| Ch10 | 보안 — E2E 암호화, 권한, 어뷰징 방어                   |
| Ch11 | 운영 — 모니터링, 디버깅, 마이그레이션                  |
| Ch12 | 케이스 스터디 — Linear, Excalidraw, Obsidian 분석      |
+------+--------------------------------------------------------+
```

`android-architecture-deep-dive`의 클린 아키텍처 챕터는 UI 층과 도메인 층의 분리를 다루는데, 그 위에 이 책의 1~3층이 얹힌다.

---

## 💻 실전 실험

3층 구조를 최소 코드로 구현해보자.

```kotlin
// LocalFirstStack.kt — 최소 실행 가능 3층 스택

// ============ 1층: LocalStore ============
@Entity(tableName = "todos")
data class TodoEntity(
    @PrimaryKey val id: String,
    val text: String,
    val lamport: Long,
    val deviceId: String,
    val tombstone: Boolean = false
)

@Entity(tableName = "outbox")
data class OutboxEntry(
    @PrimaryKey val opId: String,
    val payload: String,  // JSON
    val createdAt: Long
)

@Dao
interface AppDao {
    @Query("SELECT * FROM todos WHERE tombstone = 0 ORDER BY lamport ASC")
    fun observeTodos(): Flow<List<TodoEntity>>
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun upsertTodo(todo: TodoEntity)
    
    @Insert suspend fun enqueueOp(op: OutboxEntry)
    
    @Query("SELECT * FROM outbox")
    suspend fun pendingOps(): List<OutboxEntry>
    
    @Query("DELETE FROM outbox WHERE opId IN (:ids)")
    suspend fun removeOps(ids: List<String>)
}

class LocalStore(private val dao: AppDao, private val json: Json) {
    fun observe(): Flow<List<TodoEntity>> = dao.observeTodos()
    
    suspend fun apply(op: Operation) {
        when (op) {
            is Operation.Insert -> dao.upsertTodo(op.todo)
            is Operation.Delete -> dao.upsertTodo(
                dao.observeTodos().first().first { it.id == op.id }
                    .copy(tombstone = true)
            )
        }
        if (op.fromLocal) {
            dao.enqueueOp(OutboxEntry(op.id, json.encodeToString(op), now()))
        }
    }
}

// ============ 3층: ConflictResolver ============
sealed class Resolution<out T> {
    data class Use<T>(val value: T) : Resolution<T>()
    object Skip : Resolution<Nothing>()
}

class LwwResolver : ConflictResolver<TodoEntity> {
    override fun resolve(local: TodoEntity?, remote: TodoEntity): Resolution<TodoEntity> =
        when {
            local == null -> Resolution.Use(remote)
            remote.lamport > local.lamport -> Resolution.Use(remote)
            remote.lamport < local.lamport -> Resolution.Skip
            remote.deviceId > local.deviceId -> Resolution.Use(remote)  // tiebreak
            else -> Resolution.Skip
        }
}

// ============ 2층: SyncEngine ============
class SyncEngine(
    private val store: LocalStore,
    private val resolver: ConflictResolver<TodoEntity>,
    private val transport: Transport,
    private val scope: CoroutineScope
) {
    fun start() {
        scope.launch { pushLoop() }
        scope.launch { pullLoop() }
    }
    
    private suspend fun pushLoop() {
        while (currentCoroutineContext().isActive) {
            val pending = store.pendingOps()
            pending.forEach { entry ->
                try {
                    transport.send(entry.payload)
                    store.markSynced(listOf(entry.opId))
                } catch (e: IOException) {
                    delay(1000L * (1 shl minOf(retryCount, 5)))
                }
            }
            delay(100)
        }
    }
    
    private suspend fun pullLoop() {
        transport.incoming().collect { remoteJson ->
            val remoteOp = json.decodeFromString<Operation>(remoteJson)
            if (remoteOp is Operation.Insert) {
                val local = store.get(remoteOp.todo.id)
                when (val r = resolver.resolve(local, remoteOp.todo)) {
                    is Resolution.Use -> store.apply(Operation.Insert(r.value, fromLocal = false))
                    Resolution.Skip -> { /* ignore */ }
                }
            }
        }
    }
}

// ============ 사용 ============
val store = LocalStore(dao, Json)
val resolver = LwwResolver()
val sync = SyncEngine(store, resolver, WebSocketTransport(url), scope)

sync.start()

// UI에서
store.observe().collect { todos -> render(todos) }

// 사용자 동작
store.apply(Operation.Insert(
    TodoEntity(id = uuid(), text = "운동", lamport = clock.next(), deviceId = Device.id),
    fromLocal = true
))
```

각 층이 100줄 미만의 단순한 클래스다. 복잡도는 각 층 안에서 자라지만 (CRDT, WebSocket 재연결, 마이그레이션), 층 간 인터페이스는 고정이다.

---

## 📊 비교와 측정

| 측면 | 단일층 (Repository) | 2층 (DB+Network) | 3층 (DB+Sync+Resolver) |
|---|---|---|---|
| 단위 테스트 가능성 | 어려움 (모든 의존성) | 중간 | 쉬움 (3층은 pure) |
| 충돌 정책 교체 | 코드 전체 수정 | 동기화 코드 수정 | 1줄 (Resolver 교체) |
| 동기화 프로토콜 교체 | 전체 재작성 | 중간 | 2층만 교체 |
| 1층 교체 (Room→Dexie) | 전체 재작성 | 중간 | 1층만 교체 |
| 신규 엔티티 추가 비용 | 높음 | 중간 | 낮음 (Resolver만 등록) |
| 코드 라인 (todo 앱 기준) | 200 | 350 | 500 |
| 6개월 후 유지보수 비용 | 매우 높음 | 높음 | 낮음 |

초기 라인 수는 3층이 많지만, 변경 비용은 압도적으로 낮다.

---

## 🤔 트레이드오프

**3층 분리의 장점**:
- 각 층의 변경이 독립적
- 단위 테스트 용이 (3층은 순수 함수)
- 신규 도메인 추가 시 패턴 재사용
- 팀 내 책임 분배 가능 (DB 전문가, 네트워크 전문가, CRDT 전문가)

**3층 분리의 비용**:
- 초기 보일러플레이트 증가
- "단순한 todo 앱"에는 과한 구조
- 데이터 흐름 추적이 더 멀어짐 (직접 INSERT 안 됨)
- Operation 객체 정의 비용

**적용 가이드**:
- MVP 단계: 단일 Repository로 시작, 동기화 미루기
- 동기화 추가 시점: 2층 분리
- 동시 편집/충돌 발생 시점: 3층 분리
- 미리 3층으로 시작해도 좋지만, 도메인이 모호하면 over-engineering 위험

---

## 📌 핵심 정리

```
3층 책임 한 줄 요약:

1층 (Local DB)
  - "진실의 보관"
  - 영속성 + 반응형 쿼리 + outbox
  - 인터페이스: observe(), apply(op), pendingOps()
  - 챕터: Ch2 (SQLite), Ch3 (Room/Dexie)

2층 (Sync Engine)
  - "변경의 운송"
  - outbox push + remote pull + 재시도
  - 인터페이스: start(), state, send(op), receive()
  - 챕터: Ch4 (엔진 설계), Ch5 (서버), Ch6 (시계)

3층 (Conflict Resolution)
  - "변경의 화해"
  - 순수 함수: (local, remote) → resolved
  - 정책 선택: CRDT / LWW / 수동
  - 챕터: Ch7~Ch9 (CRDT 깊이)

데이터 흐름:
  사용자 → UseCase → Op → 1층 → Flow → UI
                          ↓
                       outbox → 2층 → 서버 → 다른 기기
                                     ↑
                       1층 ← apply ← 3층 ← resolve ← 2층
```

---

## 🤔 생각해볼 문제

**Q1.** 3층 분리가 좋다는 건 알겠는데, 작은 todo 앱에 이렇게까지 해야 하는가? 언제 도입 시점을 잡아야 하는가?

> 💡 **해설**
> 
> 처음부터 3층을 강요할 필요는 없다. 권장 진화 단계는 다음과 같다. (1) **MVP (단일 Repository)**: 그냥 Room + ViewModel. 동기화 없음. 50% 이하의 사용자가 단일 기기만 쓴다면 이 단계로 출시 가능. (2) **2층 도입 시점**: "다기기 동기화" 요구가 들어오는 순간. 이때 SyncEngine을 분리하고, Repository는 LocalStore로 이름 바꾸고, 동기화 로직은 별도 클래스로. (3) **3층 도입 시점**: "동시 편집"이 발생하는 순간. 두 기기에서 동시에 같은 todo를 수정해서 한쪽이 사라지는 버그가 보고되면 더 미루지 말 것. 이때 ConflictResolver 인터페이스를 도입하고 처음엔 LwwResolver로 시작. 나중에 CRDT 필요해지면 CrdtResolver로 교체. 핵심 원칙: **"동기화 추가는 처음부터 2층으로 분리"**, **"충돌 해결 추가는 처음부터 3층으로 분리"**. 한 번 단일 클래스에 우겨넣으면 다음 분리가 두 배 어렵다. 단, 1주짜리 프로토타입에는 적용하지 말 것 — 일회용 코드에 구조 비용은 손해.

**Q2.** 1층(LocalStore)이 outbox를 직접 관리하면 1층이 너무 많은 책임을 갖는 거 아닌가? outbox는 2층 책임 아닌가?

> 💡 **해설**
> 
> 이건 설계 결정에서 가장 미묘한 부분이다. 두 가지 선택이 있다. 
> 
> **선택 A: outbox는 1층 책임** (이 책의 권장). 이유는 **트랜잭션 일관성**이다. 사용자가 "todo 추가"를 했을 때 (1) todos 테이블 INSERT와 (2) outbox 테이블 INSERT가 같은 트랜잭션이어야 한다. 그렇지 않으면 "todos에는 추가됐는데 outbox에 못 들어가서 영원히 동기화 안 되는 변경" 또는 "outbox에 두 번 들어가서 두 번 동기화되는 변경"이 생긴다. 이 트랜잭션 보장은 1층(SQLite 트랜잭션)에서만 가능. 2층에서 별도 큐를 두면 1층 INSERT 성공 + 큐 push 실패의 경계 케이스를 막을 수 없다 (앱이 정확히 그 사이에 죽으면 손실). 
> 
> **선택 B: outbox는 2층 책임**. 메모리 큐 또는 별도 DB. 장점은 1층이 더 순수해짐. 단점은 위 일관성 문제와, 앱 재시작 시 outbox 복구를 어떻게 할지 별도 처리 필요. 
> 
> 결국 outbox는 **개념적으로는 2층 책임이지만, 물리적으로는 1층 DB에 같이 사는 것**이 합리적이다. SQLite는 같은 트랜잭션에 여러 테이블 INSERT를 atomic하게 보장하니까. PostgreSQL을 쓰는 백엔드 outbox 패턴(Transactional Outbox)과 같은 원리다.

**Q3.** 3층 분리가 좋다면, 왜 Yjs는 1·2·3층을 모두 합쳐서 제공하는가? 그게 더 통합적이지 않은가?

> 💡 **해설**
> 
> Yjs는 정확히 말하면 **3층(CRDT)을 라이브러리화**하고, **2층(동기화)의 일부 (y-websocket, y-webrtc)를 함께 제공**한다. 1층(영속 저장)은 어댑터(y-indexeddb, y-leveldb)로 분리되어 있다. 즉 Yjs도 결국 3층 구조를 따른다. 다만 사용자 입장에서는 `new Y.Doc()` 하나로 시작할 수 있어서 통합적으로 보일 뿐이다. 이런 통합 라이브러리의 장단점: 
> 
> **장점**: 빠른 시작, 검증된 CRDT 구현, 호환되는 동기화 프로토콜. 
> 
> **단점**: (a) Yjs가 정한 데이터 모델 안에서만 작업 가능 (Y.Map, Y.Array, Y.Text). 기존 SQLite 스키마와 통합하기 어려움. (b) Yjs의 binary state를 SQLite의 컬럼처럼 SQL로 조회 불가. 인덱스, 조인, 집계 쿼리 불가능. (c) Yjs의 history는 영구 누적 (gc 어려움). 
> 
> 따라서 두 가지 접근이 공존한다. (1) **Yjs all-in**: 문서 본문 같은 자유 형식 데이터는 Yjs로. 협업 텍스트 에디터에 최적. (2) **3층 직접 구현**: 구조화된 데이터(메시지, 할일, 캘린더)는 자기 1층(Room/Dexie)을 두고, 3층만 직접 정의. Linear, Notion이 이 접근. 둘은 트레이드오프다 — Yjs는 "협업 문서 1개"에 강하고, 직접 3층은 "수많은 구조화된 엔티티"에 강하다. 실제 앱은 두 가지를 혼합한다 (Notion은 페이지 메타데이터는 자체 동기화, 페이지 본문은 Yjs 풍의 CRDT 사용).

---

<div align="center">

**[⬅️ 이전: 적합과 부적합](./04-fit-and-misfit.md)** | **[홈으로 🏠](../README.md)**

</div>
