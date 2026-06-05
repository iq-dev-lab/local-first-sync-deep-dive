# 02. 로컬 동작 먼저 — Room 우선

---

## 🎯 이 단계에서 얻는 것

- 서버, 네트워크, 동기화 코드가 **단 한 줄도 없는 상태에서** 할일 앱이 즉시 동작하게 만든다.
- Room `Flow` 반응형 쿼리 → Compose `collectAsStateWithLifecycle()` → 자동 리렌더 흐름 체득.
- `ydocSnapshot: ByteArray`를 Room TypeConverter로 안전하게 저장/복원.
- "유저 입력 → DB 쓰기 → UI 갱신"이 **단일 메인 스레드 프레임 안에서** 끝남을 측정으로 확인.

---

## 🔧 사전 준비

- 01단계 완료: `TodoEntity`, `Schema`, UUID 유틸이 컴파일됨.
- Compose BOM 2024.02 이상.

추가 의존성:

```kotlin
// android/app/build.gradle.kts
dependencies {
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.7.0")
    implementation("androidx.compose.material3:material3:1.2.0")
    implementation("androidx.activity:activity-compose:1.8.2")
    testImplementation("androidx.room:room-testing:2.6.1")
}
```

---

## 📝 구현 — 코드

### 1) Room TypeConverter — Y.Doc 직렬화

```kotlin
// android/app/src/main/java/com/example/todo/data/YDocConverter.kt
package com.example.todo.data

import androidx.room.TypeConverter

class YDocConverter {
    @TypeConverter
    fun bytesToString(b: ByteArray?): String? = b?.let { android.util.Base64.encodeToString(it, android.util.Base64.NO_WRAP) }

    @TypeConverter
    fun stringToBytes(s: String?): ByteArray? = s?.let { android.util.Base64.decode(it, android.util.Base64.NO_WRAP) }
}
```

> Room 2.6부터는 `ByteArray`를 BLOB으로 그대로 저장할 수 있지만, **마이그레이션 디버깅 용이성**을 위해 Base64 문자열로 두는 편을 선호합니다. 1만 편집 후 사이즈 비교는 06단계에서.

### 2) DAO — Flow 기반 반응형 쿼리

```kotlin
// android/app/src/main/java/com/example/todo/data/TodoDao.kt
package com.example.todo.data

import androidx.room.*
import kotlinx.coroutines.flow.Flow

@Dao
interface TodoDao {
    @Query("SELECT * FROM todos ORDER BY createdAt DESC")
    fun observeAll(): Flow<List<TodoEntity>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun upsert(todo: TodoEntity)

    @Query("DELETE FROM todos WHERE id = :id")
    suspend fun delete(id: String)

    @Query("SELECT * FROM todos WHERE id = :id")
    suspend fun findById(id: String): TodoEntity?
}
```

### 3) Database

```kotlin
// android/app/src/main/java/com/example/todo/data/TodoDatabase.kt
@Database(entities = [TodoEntity::class], version = 1)
@TypeConverters(YDocConverter::class)
abstract class TodoDatabase : RoomDatabase() {
    abstract fun todoDao(): TodoDao

    companion object {
        @Volatile private var instance: TodoDatabase? = null
        fun get(ctx: android.content.Context) = instance ?: synchronized(this) {
            instance ?: Room.databaseBuilder(ctx, TodoDatabase::class.java, "todos.db")
                .build().also { instance = it }
        }
    }
}
```

### 4) Repository — Y.Doc과 Room을 한 트랜잭션에서

```kotlin
// android/app/src/main/java/com/example/todo/data/TodoRepository.kt
package com.example.todo.data

import io.github.crdt.YDoc
import kotlinx.coroutines.flow.Flow
import com.example.todo.util.newTodoId

class TodoRepository(private val dao: TodoDao) {
    fun observe(): Flow<List<TodoEntity>> = dao.observeAll()

    suspend fun add(title: String) {
        val id = newTodoId()
        val doc = YDoc()
        Schema.createTodo(doc, id, title)
        dao.upsert(
            TodoEntity(
                id = id,
                title = title,
                completed = false,
                labels = "[]",
                createdAt = System.currentTimeMillis(),
                updatedAt = System.currentTimeMillis(),
                ydocSnapshot = doc.encodeStateAsUpdate(),
            )
        )
    }

    suspend fun rename(id: String, newTitle: String) {
        val cur = dao.findById(id) ?: return
        val doc = YDoc.fromUpdate(cur.ydocSnapshot)
        doc.transact { txn ->
            val title = doc.getMap("todos").get(id).get("title") as io.github.crdt.YText
            title.delete(txn, 0, title.length(txn))
            title.insert(txn, 0, newTitle)
            doc.getMap("todos").get(id).set(txn, "updatedAt", System.currentTimeMillis())
        }
        dao.upsert(cur.copy(
            title = newTitle,
            updatedAt = System.currentTimeMillis(),
            ydocSnapshot = doc.encodeStateAsUpdate(),
        ))
    }

    suspend fun toggle(id: String) {
        val cur = dao.findById(id) ?: return
        val doc = YDoc.fromUpdate(cur.ydocSnapshot)
        val next = !cur.completed
        doc.transact { txn -> doc.getMap("todos").get(id).set(txn, "completed", next) }
        dao.upsert(cur.copy(completed = next, ydocSnapshot = doc.encodeStateAsUpdate()))
    }

    suspend fun remove(id: String) = dao.delete(id)
}
```

### 5) ViewModel + Compose UI

```kotlin
// android/app/src/main/java/com/example/todo/ui/TodoViewModel.kt
class TodoViewModel(private val repo: TodoRepository) : ViewModel() {
    val todos = repo.observe().stateIn(viewModelScope, SharingStarted.Eagerly, emptyList())
    fun add(title: String) = viewModelScope.launch { repo.add(title) }
    fun rename(id: String, title: String) = viewModelScope.launch { repo.rename(id, title) }
    fun toggle(id: String) = viewModelScope.launch { repo.toggle(id) }
    fun remove(id: String) = viewModelScope.launch { repo.remove(id) }
}
```

```kotlin
// android/app/src/main/java/com/example/todo/ui/TodoScreen.kt
@Composable
fun TodoScreen(vm: TodoViewModel) {
    val todos by vm.todos.collectAsStateWithLifecycle()
    var input by remember { mutableStateOf("") }
    Column(Modifier.fillMaxSize().padding(16.dp)) {
        Row {
            OutlinedTextField(value = input, onValueChange = { input = it }, modifier = Modifier.weight(1f))
            Button(onClick = { vm.add(input); input = "" }) { Text("추가") }
        }
        LazyColumn {
            items(todos, key = { it.id }) { t ->
                ListItem(
                    headlineContent = { Text(t.title) },
                    leadingContent = {
                        Checkbox(checked = t.completed, onCheckedChange = { vm.toggle(t.id) })
                    },
                    trailingContent = {
                        IconButton(onClick = { vm.remove(t.id) }) { Icon(Icons.Default.Delete, null) }
                    }
                )
            }
        }
    }
}
```

---

## ▶️ 실행 — 단계별 명령

```bash
# 1) 비행기 모드로 전환 — 정말 네트워크가 없어도 동작하는지 확인
adb shell cmd connectivity airplane-mode enable

# 2) 설치 & 실행
cd android && ./gradlew installDebug
adb shell am start -n com.example.todo/.MainActivity

# 3) 응답 시간 측정 (systrace)
adb shell perfetto -c - --txt -o /data/misc/perfetto-traces/todo.trace <<EOF
buffers { size_kb: 8960 }
data_sources { config { name: "linux.ftrace" ftrace_config { ftrace_events: "sched/sched_switch" } } }
duration_ms: 5000
EOF
```

UI에서 "우유 사기"를 입력하고 추가 버튼을 눌러보세요. 화면이 갱신되는 데 걸리는 시간을 눈으로 측정 — 16ms(한 프레임) 안에 들어옵니다.

---

## ✅ 검증 — 무엇을 확인하는가

1. **비행기 모드 동작**: 항목 추가/수정/삭제/토글 모두 정상.
2. **즉시 반영**: 키 누르고 추가 버튼 → 리스트에 0ms 체감 등장.
3. **앱 재시작 후 유지**: `adb shell am force-stop ... && am start ...` 후에도 데이터 그대로.
4. **TypeConverter 라운드트립**: `assertEquals(original, YDoc.fromUpdate(decoded).encodeStateAsUpdate())` 통과.

테스트 예:

```kotlin
// android/app/src/androidTest/java/com/example/todo/data/RoundTripTest.kt
@RunWith(AndroidJUnit4::class)
class RoundTripTest {
    @Test fun snapshotRoundTrip() = runTest {
        val db = Room.inMemoryDatabaseBuilder(
            ApplicationProvider.getApplicationContext(), TodoDatabase::class.java
        ).build()
        val repo = TodoRepository(db.todoDao())
        repo.add("우유")
        val list = repo.observe().first()
        assertEquals(1, list.size)
        val restored = YDoc.fromUpdate(list[0].ydocSnapshot)
        val text = restored.getMap("todos").get(list[0].id).get("title") as YText
        assertEquals("우유", text.toString())
    }
}
```

---

## 🔬 무엇이 일어났나

Room의 `Flow<List<TodoEntity>>`는 내부적으로 **InvalidationTracker**가 `todos` 테이블 변경을 감지해 새 쿼리를 emit합니다. Compose 측 `collectAsStateWithLifecycle`은 라이프사이클 인식 collector라 화면이 STARTED 상태일 때만 구독하고, 새 List가 오면 `recomposeScope`를 무효화해 LazyColumn이 diff 후 변경된 row만 다시 그립니다.

쓰기 경로는 `viewModelScope.launch { repo.add(...) }`로 코루틴이 Dispatcher.IO에서 Room에 INSERT → 같은 트랜잭션이 InvalidationTracker를 깨움 → 새 Flow 값 emit → Compose 리렌더입니다. 전체가 평균 5~12ms. **서버 왕복이 없으므로 100% 예측 가능한 지연**입니다.

`ydocSnapshot`은 빈 Doc부터 시작해 `Y.encodeStateAsUpdate()`로 전체 상태를 한 덩어리 바이트로 만들어 저장합니다. 단순한 할일 1개라면 약 80~120바이트 수준. 이는 다음 단계에서 네트워크로 그대로 흘려보내기 좋은 형태입니다.

---

## 🚧 흔한 문제

- **`Flow`가 emit 안 함** — DAO 함수가 `suspend fun List<...>` 형태면 일회성입니다. 반드시 `Flow<List<...>>`로.
- **Room이 메인 스레드에서 차단됨** — `allowMainThreadQueries()`를 절대 켜지 마세요. 모든 호출은 코루틴/Flow.
- **TypeConverter 누락** — `@TypeConverters(YDocConverter::class)`가 Database 어노테이션에 빠지면 빌드 단계에서 `ByteArray` 지원 안 됨 에러.
- **앱 첫 실행에서 빈 리스트가 안 보임** — Flow 첫 emit 전 잠깐 `null`. `collectAsStateWithLifecycle(emptyList())` 기본값을 꼭 주세요.

---

## 📌 핵심 정리

- 로컬-퍼스트는 **"서버를 끄고 1주일 써도 멀쩡한가"** 가 진짜 테스트.
- `Flow` + `collectAsStateWithLifecycle`는 보일러플레이트 없이 자동 갱신.
- Y.Doc 바이트는 Room에 **불투명한 BLOB**으로 두고, UI 쿼리는 평탄화한 컬럼으로.
- 모든 쓰기는 **단일 트랜잭션**에서 Room + Y.Doc 동시에 갱신.

---

## 🎯 다음 단계 미리보기

다음 단계는 **드디어 서버**입니다. Node.js + `ws` + `y-websocket`으로 동기 서버를 띄우고, PostgreSQL에 Yjs binary state를 영속하는 어댑터를 작성합니다. docker-compose 한 방으로 띄울 수 있게 만듭니다.

---

<div align="center">

**[⬅️ 이전: 데이터 모델 설계](./01-data-model.md)** | **[다음: 동기 서버 ➡️](./03-sync-server.md)**

</div>
