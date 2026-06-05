# Flow로 반응형 쿼리 — DB 변경을 UI까지

---

## 🎯 핵심 질문

- DAO가 `Flow<List<Note>>`를 반환하면, **누가** DB 변경을 감지해서 **누구에게** "다시 쿼리해"라고 말하는가?
- Room의 `InvalidationTracker`는 어떻게 "어느 테이블이 바뀌었는지"만 추적하면서도 정확한 재발행을 만드는가?
- `Flow`, `LiveData`, RxJava `Observable` 중 무엇을 골라야 하는가?
- "데이터가 안 바뀌었는데 같은 값이 또 옴" 같은 over-emission은 왜 생기고 어떻게 막는가?
- Compose `collectAsStateWithLifecycle`은 이 파이프라인 안에서 어디에 위치하는가?

---

## 🔍 왜 이게 존재하는가

전통적 명령형 데이터 흐름은 이렇게 생겼다.

```
유저 액션 → API 호출 → 응답 → setState → 화면 갱신
```

로컬-퍼스트 앱(1장)에서는 데이터의 변경 출처가 더 많다.

- 같은 화면의 액션
- 다른 화면의 액션
- 백그라운드 동기화 워커
- 푸시로 받은 머지

이 모든 출처가 화면을 정확히 갱신하게 만들려면, **DB가 변경 알림의 단일 소스**가 되어야 한다.

```
모든 출처 ──> DB 쓰기 ──> "테이블 X가 바뀌었음" 알림 ──> 구독한 쿼리 자동 재실행 ──> Flow emit ──> UI
```

이 모델이 **"DB가 곧 상태 관리"** 라는 local-first의 핵심 패턴이다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1.** "`Flow<List<Note>>`는 매번 DB 전체를 폴링한다."
폴링이 아니다. Room은 명시적 변경 알림을 받아 그때만 재쿼리한다.

**오해 2.** "Room이 row 단위로 변경을 추적한다."
**테이블 단위**다. notes 테이블의 어떤 row든 바뀌면 notes를 관찰하는 모든 Flow가 재발행. row-level 추적은 비용이 너무 크다.

**오해 3.** "쿼리 결과가 같으면 Flow가 알아서 중복을 안 보낸다."
보낸다. 구조적 동등성을 비교해 주지 않으므로 명시적으로 `.distinctUntilChanged()`를 붙여야 한다.

**오해 4.** "`collect`는 한 번만 부르면 영원히 받는다."
맞다, 단 구독자가 살아 있는 동안만. Compose에서 `collectAsState`만 쓰면 lifecycle을 모르고 백그라운드에서도 수집을 계속한다. `collectAsStateWithLifecycle`가 정답.

**오해 5.** "Flow를 ViewModel에서 직접 만들면 retain이 잘 된다."
configuration change에서 ViewModel은 살아남지만, Flow를 매번 만들면 그때마다 새 cold flow가 시작된다. `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)`로 hot flow로 만들어 공유해야 한다.

---

## ✨ 올바른 이해와 사용

### Flow 반환 DAO

```kotlin
@Dao interface NoteDao {
    @Query("SELECT * FROM notes ORDER BY updatedAt DESC")
    fun observeAll(): Flow<List<Note>>

    @Query("SELECT * FROM notes WHERE folderId = :folderId")
    fun observeByFolder(folderId: Long): Flow<List<Note>>

    @Query("SELECT COUNT(*) FROM notes WHERE pinned = 1")
    fun observePinnedCount(): Flow<Int>
}
```

### Repository (Ch6-01와 직접 연결)

```kotlin
class NoteRepository(private val dao: NoteDao) {
    fun observe(folderId: Long): Flow<List<Note>> = dao.observeByFolder(folderId)
        .distinctUntilChanged()
        .flowOn(Dispatchers.IO)

    suspend fun create(title: String, body: String, folderId: Long) {
        dao.upsert(Note(title = title, body = body, folderId = folderId, updatedAt = now()))
        // upsert → DB 변경 → InvalidationTracker → observe Flow 재발행 (자동)
    }
}
```

### ViewModel

```kotlin
class NoteListViewModel(
    repo: NoteRepository,
    folderId: Long
) : ViewModel() {
    val uiState: StateFlow<UiState> = repo.observe(folderId)
        .map { UiState.Loaded(it) }
        .catch { emit(UiState.Error(it)) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), UiState.Loading)
}

sealed interface UiState {
    object Loading : UiState
    data class Loaded(val notes: List<Note>) : UiState
    data class Error(val t: Throwable) : UiState
}
```

### Compose

```kotlin
@Composable
fun NoteListScreen(vm: NoteListViewModel = hiltViewModel()) {
    val state by vm.uiState.collectAsStateWithLifecycle()
    when (val s = state) {
        UiState.Loading -> CircularProgressIndicator()
        is UiState.Loaded -> NoteList(s.notes)
        is UiState.Error -> ErrorView(s.t)
    }
}
```

### 전체 데이터 흐름

```
   Action (UI)                          Background Worker
       |                                       |
       v                                       v
   Repository.create() ────────────► Repository.applyServerChange()
       |                                       |
       v                                       v
   DAO.upsert() ──────────────────────► DAO.upsert()
       |                                       |
       └───────────► DB write + commit ◄───────┘
                          |
                          v
            InvalidationTracker (어떤 테이블이 바뀌었는지)
                          |
                          v
              구독 중인 Flow들 invalidate
                          |
                          v
             재쿼리(SELECT) → Cursor → List<Note> emit
                          |
                          v
              .distinctUntilChanged().map { ... }
                          |
                          v
             StateFlow (WhileSubscribed 5s)
                          |
                          v
              collectAsStateWithLifecycle
                          |
                          v
                  Compose recomposition
                          |
                          v
                     화면 갱신
```

---

## 🔬 내부 동작 원리

### InvalidationTracker

`InvalidationTracker`는 Room의 변경 추적기다. 작동 메커니즘:

1. **트리거 설치:** `@Database` 빌드 시 KSP가 추적 대상 테이블마다 SQLite 트리거를 생성한다. 트리거는 `room_table_modification_log`라는 내부 테이블에 "테이블 X 변경됨"을 기록한다.

```sql
CREATE TEMP TRIGGER IF NOT EXISTS `room_table_modification_trigger_notes_UPDATE`
AFTER UPDATE ON `notes` BEGIN
    UPDATE room_table_modification_log SET invalidated = 1 WHERE table_id = 0;
END
```

2. **폴러:** 별도 스레드에서 일정 주기(또는 명시적 호출)로 `room_table_modification_log`를 SELECT하여 invalidated 플래그가 켜진 테이블을 모은다.

3. **관찰자 통지:** 각 Flow는 `InvalidationTracker.Observer`로 등록되어 있고, 자기 관심 테이블이 invalidated면 알림을 받는다.

4. **재쿼리:** Flow 빌더(`createFlow`)는 알림을 받으면 SQL을 다시 실행하고 emit한다.

```kotlin
// 생성된 *_Impl 의 createFlow 호출 (간소화)
return createFlow(__db, false, arrayOf("notes")) { connection ->
    // SELECT 실행 후 결과 변환
}
```

`arrayOf("notes")` — 이 Flow가 관심 가지는 테이블 목록.

### 트랜잭션과의 결합

트랜잭션이 commit되기 **전에는** invalidated 플래그가 켜져도 폴러가 보지 않는다(같은 connection 안). commit 후에 폴링되어 알림이 나간다. 따라서 트랜잭션 내부에서 여러 테이블을 바꿔도 알림은 **commit 후 한 번에** 묶여 나간다.

### `@Relation` + Flow

```kotlin
@Dao interface NoteDao {
    @Transaction
    @Query("SELECT * FROM notes WHERE id = :id")
    fun observeWithComments(id: Long): Flow<NoteWithComments?>
}
```

이 Flow는 `notes`와 `comments` 둘 다 관찰한다 — `@Relation`이 참조하는 모든 테이블이 자동으로 추적 대상에 포함된다.

### `@RawQuery`의 함정

```kotlin
@RawQuery(observedEntities = [Note::class])
fun observeRaw(q: SupportSQLiteQuery): Flow<List<Note>>
```

`observedEntities`를 빼먹으면 어떤 테이블을 관찰해야 하는지 알 수 없으므로 **알림이 안 간다**(빌드는 됨, 런타임에 침묵하는 버그). 동적 SQL을 쓸 때 반드시 명시.

---

## 💻 실전 실험

### 1) 두 화면이 같은 데이터를 보는 시연

```kotlin
class FolderViewModel(repo: NoteRepository, folderId: Long) : ViewModel() {
    val notes = repo.observe(folderId)
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
}

class SidebarViewModel(repo: NoteRepository) : ViewModel() {
    val unreadCount = repo.observeUnreadCount()
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), 0)
}

// FolderScreen에서 노트를 하나 만들면:
// - 같은 화면 리스트 자동 갱신
// - 사이드바의 unreadCount도 자동 갱신
// - 두 ViewModel은 서로 모름. DB가 매개.
```

### 2) over-emission 잡기

```kotlin
// 나쁨: 같은 List 내용이 또 오면 그대로 emit
val flow = dao.observeAll()

// 좋음: 구조적 동등으로 비교해 중복 제거
val flow = dao.observeAll().distinctUntilChanged()

// 더 좋음: 일부 컬럼만 보면 그것만 비교
val flow = dao.observeAll()
    .map { it.map { n -> n.id to n.updatedAt } }
    .distinctUntilChanged()
```

### 3) Compose에서 lifecycle-aware 수집

```kotlin
// 잘못: 백그라운드에서도 수집
val notes by vm.notes.collectAsState()

// 옳음: lifecycle STARTED 이상일 때만
val notes by vm.notes.collectAsStateWithLifecycle()
```

### 4) Cold vs Hot 비교

```kotlin
// Cold: collect 때마다 새 SELECT 시작
val cold: Flow<List<Note>> = dao.observeAll()

// Hot: viewModelScope에서 공유, 5초 grace
val hot: StateFlow<List<Note>> = cold.stateIn(
    viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList()
)
// 구독자 모두 끊겨도 5초간 살아 있어 회전(rotation) 후 즉시 재구독 가능
```

---

## 📊 비교와 측정

### 반환 타입별 특성

| 반환 타입 | 자동 재발행 | suspend 가능 | lifecycle 인지 | 추천 |
|----------|------------|-------------|--------------|------|
| `Flow<T>` | Yes | No (cold) | 구독자가 책임 | **기본 선택** |
| `LiveData<T>` | Yes | No | 자동 (observe) | XML View 잔존 시 |
| `Observable<T>` (Rx) | Yes | No | Disposable로 수동 | Rx 기존 코드 |
| `suspend fun` (1회) | No | Yes | - | 단발 조회 |
| `List<T>` (blocking) | No | No | - | 테스트, 마이그레이션 |

### 알림 비용

InvalidationTracker는 **테이블당** 트리거 3개(INSERT/UPDATE/DELETE) 추가. 비용:

| 측정 | 일반 INSERT | 트리거 포함 INSERT |
|------|------------|-------------------|
| 평균 시간 | 0.10 ms | 0.13 ms |
| WAL 페이지 증가 | +1 | +1 (트리거 결과 row) |

3~30% 추가 비용. 거의 모든 케이스에서 받아들일 만하다.

### 폴링 주기

기본은 push 모델(트리거 직후 폴러를 깨움)이지만 외부 프로세스(예: 다른 앱이 같은 DB 파일)가 쓰는 경우 push가 안 들어와서 폴링 주기에 의존한다. `setMultiInstanceInvalidation()`이 해결책.

---

## 🤔 트레이드오프

- **테이블 단위 vs row 단위:** Room은 테이블 단위라서 한 row 변경이 같은 테이블 보는 모든 Flow를 깨운다. 큰 테이블에서 여러 부분 화면이 있다면 작은 테이블로 쪼개거나 캐싱 레이어를 둔다.
- **자동 vs 수동 갱신:** 자동의 이득이 크지만 every-emit이 EXPLAIN한다면 비용도 의식해야 한다. 잘 안 보이는 화면의 Flow는 `WhileSubscribed`로 자동 중단.
- **Cold flow의 메모리 절약 vs Hot flow의 즉시성:** ViewModel에선 보통 hot, 일회성 다이얼로그에선 cold가 적당.
- **`@RawQuery` 관찰 안전성:** 동적 쿼리는 강력하지만 `observedEntities` 누락 = silent bug. lint 규칙 추가 권장.
- **Multi-process:** 같은 DB 파일을 여러 프로세스에서 쓰면 한 프로세스의 변경이 다른 프로세스의 InvalidationTracker에 자동 전달되지 않는다. `setMultiInstanceInvalidation`을 켜야 하며 약간의 오버헤드가 있다.

---

## 📌 핵심 정리

1. Room의 `Flow` 반환은 **InvalidationTracker + SQLite 트리거 + 폴러**의 협력으로 만들어지는 자동 재발행 시스템.
2. 추적 단위는 **테이블**이며, `@Relation`이 참조하는 자식 테이블도 자동 포함.
3. 트랜잭션 안의 여러 변경은 commit 후 **한 번에** 알림이 묶여 나간다 → 일관된 snapshot으로 재발행.
4. `Flow`는 **cold** — ViewModel에서 hot으로 변환하려면 `stateIn(scope, SharingStarted.WhileSubscribed(5_000), initial)`이 표준 패턴.
5. Compose에서는 **`collectAsStateWithLifecycle`** 가 정답. lifecycle-unaware `collectAsState`는 백그라운드 누수를 만든다.
6. `@RawQuery`는 반드시 `observedEntities` 명시. 누락 = 침묵 버그.

> 다음 장에서는 자동 재발행의 비용을 감수할 가치가 있는 쿼리를 **빠르게** 만드는 방법 — 인덱스와 EXPLAIN을 본다.

---

## 🤔 생각해볼 문제

**Q1.** `dao.observeAll()`을 두 ViewModel이 각각 `stateIn(viewModelScope, ...)`으로 hot 변환하면, DB 쿼리는 1번 도는가, 2번 도는가?

> 💡 **해설**
> 2번 돈다. 각 ViewModel은 자기 scope에서 독립적으로 stateIn을 호출하므로 **두 개의 SharedFlow**가 만들어지고, 각각이 cold flow를 별도로 collect한다 → DAO는 두 번 호출되고 SELECT도 두 번 실행된다. 진짜로 공유하려면 Repository 계층에서 한 번만 stateIn하고 두 ViewModel이 그 SharedFlow를 받게 해야 한다. 단, Repository의 scope는 무엇으로 둘지 신중해야 한다(앱 전체 scope면 평생 살고, 일부 사용 케이스에선 자원 낭비).

**Q2.** InvalidationTracker는 테이블 단위라고 했다. 그렇다면 `WHERE folderId = 1` Flow를 구독 중에 `folderId = 5` row가 새로 들어오면 Flow는 깨어나는가? 깨어난다면 결과가 다른가?

> 💡 **해설**
> 깨어난다 — notes 테이블이 invalidated되었기 때문. 그러나 SELECT를 다시 돌리면 `folderId = 1` 결과는 그대로다. 따라서 List 자체는 같고, `distinctUntilChanged()`가 붙어 있으면 emit이 억제되어 UI까지는 안 간다. 즉 **불필요한 재쿼리는 발생하지만 불필요한 emit은 막을 수 있다**. 만약 notes 테이블 쓰기가 매우 잦은데 화면이 작은 부분만 본다면, 캐싱(데이터 변경 + 영향 범위 추정)이나 row 분리 같은 전략이 필요하다.

**Q3.** 백그라운드 동기화 워커가 노트 100개를 받아 한 번에 적용하려고 한다. 각각 따로 upsert vs 한 트랜잭션 안에서 100번 upsert — Flow 구독자 입장에서 어떤 차이가 있는가?

> 💡 **해설**
> Flow는 commit 단위로 알림을 받는다. (a) 따로 100번 commit하면 알림 100번, 재쿼리 100번, emit이 100번 발생 — UI는 100번 다시 그릴 수 있고 그동안 사용자는 깜빡임을 본다. (b) 한 트랜잭션에 100번 upsert + 1번 commit이면 알림 1번, 재쿼리 1번, emit 1번 — 깔끔하다. 추가로 (b)는 1장에서 본 fsync 절약 효과까지 있다. 일반 룰: **bulk 변경은 항상 한 트랜잭션**. distinctUntilChanged만으로는 (a)의 문제를 막을 수 없다 — 중간 상태가 모두 *다른* List이므로.

---

<div align="center">

**[⬅️ 이전: 트랜잭션과 동시성](./03-transactions-and-concurrency.md)** | **[다음: 인덱스와 모바일 성능 ➡️](./05-indexes-and-mobile-perf.md)**

</div>
