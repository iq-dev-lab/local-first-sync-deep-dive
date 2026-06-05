# Room — SQLite의 안드로이드 추상화

---

## 🎯 핵심 질문

- Room은 단순한 ORM인가, 아니면 더 깊은 무언가인가?
- `@Entity`, `@Dao`, `@Database` 어노테이션 뒤에서 **KSP(Kotlin Symbol Processing)** 가 어떤 코드를 생성하는가? 그 생성된 `*_Impl` 클래스를 직접 들여다본다면 무엇이 보이는가?
- **컴파일타임 SQL 검증**이라는 가치는 raw `SQLiteDatabase` 대비 얼마나 큰 이득인가?
- SQLDelight, SQLCipher 같은 대안과 비교했을 때 Room의 위치는?

---

## 🔍 왜 이게 존재하는가

### Pre-Room 시대의 고통

2017년 Room 발표 이전, Android의 SQLite 접근은 다음 셋 중 하나였다.

1. **Raw `SQLiteOpenHelper`** — `Cursor`를 직접 다루며 `getColumnIndexOrThrow("title")` 같은 문자열 키로 컬럼을 찾는다. 컴파일러가 도와줄 게 없다.
2. **GreenDAO / Cupboard** — 외부 ORM, 어노테이션 기반이지만 SQL이 마법처럼 숨겨진다. 복잡한 join은 결국 raw로 떨어진다.
3. **OrmLite / DBFlow** — 비슷한 문제. 런타임 반사(reflection)로 느림.

가장 흔한 버그는 다음이었다.

```kotlin
val cursor = db.rawQuery("SELECT id, titel FROM note", null)  // typo: titel
// 컴파일 OK. 런타임에 "no such column: titel" 크래시.
```

### Room의 약속

> *Room provides an abstraction layer over SQLite to allow for more robust database access while harnessing the full power of SQLite.*
> — Android 공식 문서

세 가지 핵심 가치:

1. **컴파일타임 SQL 검증** — `@Query("SELECT ... FROM note")`의 SQL을 KSP가 빌드 시점에 파싱하고 스키마와 대조한다. 오타·미존재 컬럼·타입 불일치는 빌드 실패.
2. **타입 안전 매핑** — `Cursor` 직접 다룰 필요 없음. `@Entity` 클래스로 자동 매핑.
3. **반응형 통합** — `Flow`, `LiveData`, `Observable`을 반환 타입으로 선언만 하면 자동 재발행(4장에서 깊이).

Room은 SQLite를 **가리지 않는다**. 오히려 SQLite의 모든 PRAGMA, raw 쿼리, 트리거를 그대로 노출하면서 **타입과 컴파일 시점 검증**만 얹는다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1.** "Room은 ORM이다. 객체 그래프를 마법처럼 저장한다."
아니다. Room은 의도적으로 **lazy loading**, **dirty tracking** 같은 풀-ORM 기능을 제공하지 않는다. 모든 SQL은 명시적이다. `@Relation`은 별도의 쿼리를 명시적으로 두 번 실행한다.

**오해 2.** "어노테이션이 마법이다. 무엇을 하는지 알 필요 없다."
모든 어노테이션은 KSP가 빌드 시 보통의 Java/Kotlin 코드로 풀어낸다. `build/generated/ksp/.../UserDao_Impl.kt`을 직접 보면 그 안에는 `database.compileStatement(...)`, `cursor.getColumnIndex(...)` 같은 평범한 코드가 있다.

**오해 3.** "`@Entity` 클래스를 도메인 모델로 그대로 써도 된다."
가능하지만 위험하다. 스키마 변경이 도메인까지 흔든다. 일반적으로는 DTO/Entity와 도메인 모델을 분리하고 매퍼를 둔다(Ch6-01 Repository 패턴 참고).

**오해 4.** "`@Relation`은 join이다."
join이 아니다. 부모 N개를 가져온 뒤, 자식 테이블에 `WHERE parentId IN (...)` 한 번을 더 친다. 즉 **2-쿼리 패턴**. 그래서 N+1이 아니라 2다.

**오해 5.** "Room을 쓰면 SQLite를 몰라도 된다."
정확히 반대다. Room은 SQL을 숨기지 않고 **노출**한다. WHERE 절·인덱스·EXPLAIN을 모르면 Room으로 같은 함정에 빠진다.

---

## ✨ 올바른 이해와 사용

Room의 세 가지 핵심 어노테이션을 정확히 이해한다는 것은:

### `@Entity` — 테이블의 선언

```kotlin
@Entity(
    tableName = "notes",
    indices = [Index(value = ["updatedAt"]), Index(value = ["title"], unique = false)],
    foreignKeys = [ForeignKey(
        entity = User::class,
        parentColumns = ["id"],
        childColumns = ["authorId"],
        onDelete = ForeignKey.CASCADE
    )]
)
data class Note(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val body: String,
    @ColumnInfo(name = "author_id") val authorId: Long,
    val updatedAt: Long = System.currentTimeMillis()
)
```

`@Entity`는 `CREATE TABLE` DDL로 변환된다. `indices`는 `CREATE INDEX`, `foreignKeys`는 `FOREIGN KEY` 절.

### `@Dao` — 쿼리의 컨테이너

```kotlin
@Dao
interface NoteDao {
    @Query("SELECT * FROM notes WHERE author_id = :authorId ORDER BY updatedAt DESC")
    fun observeByAuthor(authorId: Long): Flow<List<Note>>

    @Query("SELECT * FROM notes WHERE id = :id")
    suspend fun findById(id: Long): Note?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun upsert(note: Note): Long

    @Update suspend fun update(note: Note)
    @Delete suspend fun delete(note: Note)

    @Transaction
    @Query("SELECT * FROM notes WHERE id = :id")
    suspend fun findWithComments(id: Long): NoteWithComments?
}
```

각 메서드는 `*_Impl` 클래스에서 구현된다. `Flow` 반환은 InvalidationTracker와 연결(4장).

### `@Database` — 컨테이너의 컨테이너

```kotlin
@Database(
    entities = [Note::class, User::class, Comment::class],
    version = 3,
    exportSchema = true,
    autoMigrations = [AutoMigration(from = 2, to = 3)]
)
@TypeConverters(InstantConverter::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao
    abstract fun userDao(): UserDao
}
```

이걸로 KSP는 `AppDatabase_Impl`, `NoteDao_Impl`, `UserDao_Impl`을 생성한다.

### TypeConverter

Room이 기본으로 모르는 타입(예: `Instant`, `UUID`, enum)은 변환기를 등록한다.

```kotlin
class InstantConverter {
    @TypeConverter fun toLong(i: Instant?): Long? = i?.toEpochMilli()
    @TypeConverter fun fromLong(l: Long?): Instant? = l?.let(Instant::ofEpochMilli)
}
```

### `@Embedded` & `@Relation`

```kotlin
data class NoteWithComments(
    @Embedded val note: Note,
    @Relation(parentColumn = "id", entityColumn = "noteId")
    val comments: List<Comment>
)
```

`@Embedded`는 컬럼 인라인(같은 row), `@Relation`은 2-쿼리 패턴.

---

## 🔬 내부 동작 원리

### KSP가 생성하는 것

`./gradlew kspDebugKotlin` 이후 `build/generated/ksp/debug/kotlin/.../NoteDao_Impl.kt`을 열면(간소화):

```kotlin
public class NoteDao_Impl(__db: RoomDatabase) : NoteDao {
    private val __db: RoomDatabase = __db
    private val __insertAdapterOfNote: EntityInsertAdapter<Note> = object : EntityInsertAdapter<Note>() {
        override fun createQuery(): String =
            "INSERT OR REPLACE INTO `notes` (`id`,`title`,`body`,`author_id`,`updatedAt`) VALUES (nullif(?,0),?,?,?,?)"
        override fun bind(statement: SQLiteStatement, entity: Note) {
            statement.bindLong(1, entity.id)
            statement.bindText(2, entity.title)
            statement.bindText(3, entity.body)
            statement.bindLong(4, entity.authorId)
            statement.bindLong(5, entity.updatedAt)
        }
    }

    public override suspend fun upsert(note: Note): Long =
        performSuspending(__db, false, true) { connection ->
            __insertAdapterOfNote.insertAndReturnId(connection, note)
        }

    public override fun observeByAuthor(authorId: Long): Flow<List<Note>> {
        val _sql = "SELECT * FROM notes WHERE author_id = ? ORDER BY updatedAt DESC"
        return createFlow(__db, false, arrayOf("notes")) { connection ->
            val _stmt = connection.prepare(_sql)
            try {
                _stmt.bindLong(1, authorId)
                val _columnIndexOfId = getColumnIndexOrThrow(_stmt, "id")
                val _columnIndexOfTitle = getColumnIndexOrThrow(_stmt, "title")
                // ... 컬럼 인덱스 캐싱
                val _result = mutableListOf<Note>()
                while (_stmt.step()) {
                    _result.add(Note(
                        id = _stmt.getLong(_columnIndexOfId),
                        title = _stmt.getText(_columnIndexOfTitle),
                        /* ... */
                    ))
                }
                _result
            } finally { _stmt.close() }
        }
    }
}
```

핵심 관찰:
- **모든 SQL은 문자열 리터럴**로 박혀 있다. 마법 없음.
- **컬럼 인덱스를 미리 캐싱**하여 매 row마다 문자열 lookup 안 함.
- **`createFlow(..., arrayOf("notes"))`** — 어떤 테이블을 관찰할지 명시. InvalidationTracker가 이걸로 키를 만든다.

### 컴파일타임 검증의 메커니즘

KSP는 `@Query` 어노테이션의 문자열을 SQLite 파서로 파싱하고, `@Database`에 선언된 entity들로부터 만든 스키마와 대조한다.

```kotlin
@Query("SELECT id, titel FROM notes")  // typo
fun bad(): List<Note>
```

빌드:
```
error: There is a problem with the query: [SQLITE_ERROR] SQL error or missing database
(no such column: titel)
```

런타임이 아니라 **빌드 시점**에 에러가 나온다. 이게 raw SQLite 대비 가장 큰 가치 중 하나다.

### 스키마 export

`exportSchema = true`이면 `app/schemas/com.example.AppDatabase/3.json`에 JSON 스키마가 저장된다. 마이그레이션 테스트와 회귀 방어에 쓰인다(6장).

---

## 💻 실전 실험

```kotlin
// build.gradle.kts (app)
plugins {
    id("com.google.devtools.ksp") version "2.0.21-1.0.27"
}
dependencies {
    implementation("androidx.room:room-runtime:2.7.0")
    implementation("androidx.room:room-ktx:2.7.0")
    ksp("androidx.room:room-compiler:2.7.0")
}

android {
    ksp {
        arg("room.schemaLocation", "$projectDir/schemas")
        arg("room.incremental", "true")
    }
}
```

```kotlin
// 단일 인스턴스 패턴
object Db {
    @Volatile private var instance: AppDatabase? = null
    fun get(ctx: Context): AppDatabase = instance ?: synchronized(this) {
        instance ?: Room.databaseBuilder(ctx.applicationContext, AppDatabase::class.java, "app.db")
            .fallbackToDestructiveMigrationOnDowngrade(false)
            .build()
            .also { instance = it }
    }
}

// 사용
suspend fun seed(ctx: Context) {
    val dao = Db.get(ctx).noteDao()
    dao.upsert(Note(title = "first", body = "hello", authorId = 1))
    val all = dao.findById(1)
    println(all)
}
```

생성된 코드 보기:

```bash
./gradlew :app:kspDebugKotlin
find app/build/generated/ksp -name "*_Impl.kt" | head
# app/build/generated/ksp/debug/kotlin/com/example/NoteDao_Impl.kt
# app/build/generated/ksp/debug/kotlin/com/example/AppDatabase_Impl.kt
```

---

## 📊 비교와 측정

### Room vs Raw SQLiteOpenHelper vs SQLDelight vs Realm

| 기준 | Raw SQLite | Room | SQLDelight | Realm |
|------|-----------|------|------------|-------|
| 컴파일타임 SQL 검증 | No | **Yes** | **Yes (가장 강력)** | N/A (SQL 안 씀) |
| 코드 생성 | 없음 | KSP | gradle plugin | 어노테이션 프로세서 |
| 반응형 쿼리 | 직접 | **Flow/LiveData 내장** | Flow 내장 | RealmResults 자체가 live |
| KMP(멀티플랫폼) | 한정적 | 실험적 | **본격 KMP 지향** | KMP 지원 |
| 학습 곡선 | 낮음(SQL만) | 낮음 | 중간(.sq 파일) | 높음(자체 모델) |
| 마이그레이션 | 수동 | Migration 객체 + auto | .sq 버전 파일 | 자체 마이그레이션 |
| 의존 | SDK | AndroidX | gradle plugin | native lib |

Android 단일 플랫폼이고 Jetpack 생태계 안에 있다면 Room이 거의 항상 정답.

### SQLCipher 통합

암호화가 필요하면 SQLCipher를 SupportSQLiteOpenHelper.Factory로 끼운다.

```kotlin
val factory = SupportFactory("user-passphrase".toByteArray())
Room.databaseBuilder(ctx, AppDatabase::class.java, "secure.db")
    .openHelperFactory(factory)
    .build()
```

성능 페널티: 일반적으로 5~15% (AES-CBC + HMAC-SHA1/SHA512).

---

## 🤔 트레이드오프

- **KSP 빌드 시간 비용:** 처음 빌드는 5~30초 추가될 수 있다. 증분 빌드는 빠르지만 entity가 많으면 누적.
- **컴파일타임 검증의 한계:** 동적으로 만든 SQL(`SimpleSQLiteQuery`)은 검증되지 않는다. `@RawQuery`도 마찬가지.
- **`@Relation`의 2-쿼리:** 부모가 만 개면 자식 쿼리의 IN 절에 만 개가 들어간다. SQLite 999개 제한에 걸리고 Room이 자동 분할. 더 큰 결과면 직접 join 짜는 게 빠르다.
- **TypeConverter는 컬럼 단위:** 복합 타입(예: 임베디드 객체 + 변환)은 우회가 복잡. `@Embedded`로 평탄화하는 게 보통 더 깨끗하다.
- **단일 책임 vs 모놀리식 DAO:** DAO를 도메인별로 쪼개면 좋지만, 트랜잭션 범위를 넘기는 메서드를 만들기 어려워질 수 있다(3장 참고).

---

## 📌 핵심 정리

1. Room은 **얇은** 어노테이션 기반 추상화이며, KSP가 평범한 Kotlin 코드(`*_Impl`)로 풀어낸다. 마법 없음.
2. 핵심 가치는 (a) **컴파일타임 SQL 검증** (b) **타입 안전 매핑** (c) **`Flow` 반환을 통한 반응형 통합**.
3. `@Entity` → CREATE TABLE, `@Dao` → 쿼리 구현, `@Database` → 컨테이너 + 마이그레이션 + InvalidationTracker.
4. `@Embedded`는 인라인 컬럼, `@Relation`은 2-쿼리 패턴(N+1 아님).
5. SQLite를 **숨기지 않는다**. PRAGMA, raw SQL, EXPLAIN을 그대로 노출하므로 SQLite 지식은 여전히 필요.
6. 대안 비교: SQLDelight(KMP), Realm(자체 모델), SQLCipher(암호화 데코레이터) — 단일 플랫폼 Android 앱은 거의 Room이 정답.

> 다음 장에서는 Room의 트랜잭션과 동시성 — connection pool, WAL, coroutine의 결합 지점을 본다.

---

## 🤔 생각해볼 문제

**Q1.** Room의 `@Query` 어노테이션 값은 일반 문자열인데, 어떻게 컴파일 시점에 검증되는가? 동적으로 만든 SQL(예: 정렬 컬럼을 런타임에 결정)에는 어떻게 대응하는가?

> 💡 **해설**
> 어노테이션 값은 컴파일 시점에 KSP가 읽을 수 있는 상수 문자열이다. KSP는 그 문자열을 SQLite 파서로 파싱하고, `@Database`에 등록된 entity들로 만든 가짜 in-memory 스키마와 비교한다. 동적 SQL은 검증할 수 없으므로 `@RawQuery`와 `SupportSQLiteQuery`(또는 `SimpleSQLiteQuery`)를 쓴다. 단, 이 경로는 검증을 잃는 대가가 있으므로 **whitelist 기반 컬럼 검증을 직접** 구현해서 SQL injection을 막아야 한다(예: `val safe = setOf("title", "updatedAt"); require(orderBy in safe)`).

**Q2.** `@Relation`은 join이 아니라 2-쿼리라고 했다. 그런데도 join을 명시적으로 쓰는 게 더 빠를 때는 언제인가?

> 💡 **해설**
> 부모-자식 cardinality가 1:1이거나 자식이 적을 때, 또는 자식 쪽 컬럼 몇 개만 필요할 때다. 2-쿼리 패턴은 자식 row를 모두 가져와서 메모리에서 그룹핑하는데, 자식이 매우 많고 그 중 일부만 보여 줄 거면 낭비다. 이 경우 `JOIN ... LIMIT`을 직접 짠 `@Query`가 디스크 I/O와 메모리 모두 절약된다. 반대로 부모가 수십 개, 자식이 평균 몇 개씩이면 2-쿼리가 단순하고 좋다.

**Q3.** Room을 쓰는 앱에서 raw `SQLiteDatabase`를 직접 만지는 게 정당화될 때는 언제인가?

> 💡 **해설**
> 세 가지 케이스: (1) **PRAGMA 튜닝** — `mmap_size`, `temp_store`, `cache_size`를 동적으로 바꿀 때 `db.openHelper.writableDatabase.execSQL`로 내려간다(콜백 `RoomDatabase.Callback.onOpen`에서 흔히). (2) **트리거나 가상 테이블(FTS5, R-Tree)** — Room이 직접 모델링하지 않는 SQLite 기능을 쓸 때(FTS는 `@Fts4`로 일부 지원). (3) **대량 ETL/마이그레이션** — 수십만 row를 옮길 때 entity 매핑 비용을 피하려고 raw cursor를 쓸 수 있다. 이런 케이스에서도 Room이 막지 않고, 같은 connection pool을 공유하므로 안전하게 섞을 수 있다.

---

<div align="center">

**[⬅️ 이전: SQLite 내부](./01-sqlite-internals.md)** | **[다음: 트랜잭션과 동시성 ➡️](./03-transactions-and-concurrency.md)**

</div>
