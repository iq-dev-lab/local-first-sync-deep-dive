# 마이그레이션 — 스키마 진화와 데이터 보존

---

## 🎯 핵심 질문

- 사용자가 1년간 쌓아 둔 데이터가 있는 채로 스키마를 바꾸려면 무엇을 고려해야 하는가?
- Room의 **자동 마이그레이션**(autoMigrations)은 어디까지 해 주고, 어디서부터 직접 `Migration` 객체를 써야 하는가?
- 컬럼 이름 변경, 테이블 분리, 타입 변경 같은 "비-자명한" 변경은 어떻게 안전하게 적용하는가?
- `exportSchema = true`와 마이그레이션 회귀 테스트는 왜 협상 불가능한가?
- `fallbackToDestructiveMigration`이 왜 폭탄인가, 그럼에도 정당화되는 경우가 있는가?

---

## 🔍 왜 이게 존재하는가

스키마는 일회성이 아니다. 앱이 살아 있으면 스키마는 계속 진화한다. 그러나 사용자 폰에는 **이전 버전의 DB 파일**이 그대로 있다. 잘못 다루면:

- 앱 업데이트 직후 "DB version mismatch" 크래시 → 별점 1점 폭격.
- 마이그레이션 도중 전원 끊김 → DB 손상.
- 잘못된 변환 → 사용자 데이터 영구 손실.

서버 DB라면 DBA가 백업하고 점검 시간을 잡고 롤백 계획을 세운다. 모바일에선 그게 다 사용자 디바이스에서, 백그라운드에서, 한 번에 일어난다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1.** "version만 올리면 Room이 알아서 다 한다."
아니다. 새 entity를 추가하거나 컬럼을 더하는 정도는 autoMigration이 처리하지만, **rename·split·타입 변경**은 모두 직접 코드 필요.

**오해 2.** "마이그레이션 실패하면 한 번만 깨지고 다음에 정상화된다."
정확히 반대. 한 번 실패하면 그 사용자의 모든 다음 실행에서 똑같이 실패한다(완전히 다른 빌드로 업데이트할 때까지).

**오해 3.** "ALTER TABLE은 다 빠르고 안전하다."
SQLite는 `ALTER TABLE`이 제한적이다. 컬럼 추가는 OK. 컬럼 삭제·rename·type change는 3.25 이전에는 아예 안 됐고, 지금도 일부 제약. 안전한 패턴은 **"temp table → copy → drop → rename"**.

**오해 4.** "`fallbackToDestructiveMigration()`은 안전망이다."
이건 "버전 mismatch 시 DB 전체 삭제 후 다시 만들기". 사용자 데이터 전부 날아간다. local-first 앱에선 **재앙**.

**오해 5.** "테스트는 마이그레이션에 불필요하다."
Room이 제공하는 `MigrationTestHelper`는 거의 무료다. 안 쓰는 게 게으름.

---

## ✨ 올바른 이해와 사용

### 마이그레이션의 두 길

```
@Database(version = N+1, autoMigrations = [...])  ─┐
                                                    ├─ 자동
@AutoMigration(from = N, to = N+1, spec = ...)    ─┘

vs

val MIGRATION_N_TO_NP1 = object : Migration(N, N+1) {  ─┐
    override fun migrate(db: SupportSQLiteDatabase) {    ├─ 수동
        db.execSQL("...")                                 │
    }                                                     │
}                                                        ─┘
Room.databaseBuilder(...).addMigrations(MIGRATION_N_TO_NP1)
```

### 자동 마이그레이션이 처리하는 변경

- 새 테이블 추가
- 새 컬럼 추가 (NOT NULL이면 default 필요)
- 인덱스 추가/삭제
- FK 추가/삭제

### 자동 마이그레이션이 못 하는 (또는 hint 필요한) 변경

- **컬럼 rename** — `@RenameColumn(tableName, fromColumnName, toColumnName)` spec 필요
- **테이블 rename** — `@RenameTable`
- **컬럼 삭제** — `@DeleteColumn`
- **테이블 삭제** — `@DeleteTable`
- **타입 변경** — autoMigration 불가, 수동 Migration 필요
- **테이블 분리/합치기** — 수동
- **데이터 변환을 동반하는 변경** (예: 평문 → 해시) — 수동

### Migration spec 예시

```kotlin
@RenameColumn(tableName = "notes", fromColumnName = "body", toColumnName = "content")
class V3to4Spec : AutoMigrationSpec

@Database(
    entities = [Note::class],
    version = 4,
    autoMigrations = [
        AutoMigration(from = 3, to = 4, spec = V3to4Spec::class)
    ],
    exportSchema = true
)
abstract class AppDatabase : RoomDatabase()
```

### 수동 Migration 예시 (테이블 분리)

```kotlin
val MIGRATION_4_5 = object : Migration(4, 5) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("""
            CREATE TABLE notes_new (
                id INTEGER PRIMARY KEY NOT NULL,
                title TEXT NOT NULL,
                content TEXT NOT NULL DEFAULT '',
                folder_id INTEGER NOT NULL DEFAULT 0,
                updated_at INTEGER NOT NULL DEFAULT 0
            )
        """.trimIndent())

        db.execSQL("""
            INSERT INTO notes_new (id, title, content, folder_id, updated_at)
            SELECT id, title, content, folder_id, updated_at FROM notes
        """.trimIndent())

        db.execSQL("DROP TABLE notes")
        db.execSQL("ALTER TABLE notes_new RENAME TO notes")
        db.execSQL("CREATE INDEX idx_notes_folder_updated ON notes(folder_id, updated_at)")
    }
}
```

이게 "**temp table → copy → drop → rename**" 패턴 — SQLite에서 어떤 ALTER 작업도 안전하게 흉내낼 수 있는 만능 패턴.

### schemas 폴더 사용

```kotlin
// build.gradle.kts
ksp {
    arg("room.schemaLocation", "$projectDir/schemas")
}
```

빌드하면 `app/schemas/com.example.AppDatabase/1.json`, `2.json`, ... 가 git에 커밋된다. autoMigration은 이 JSON 파일들을 비교해서 변경점을 자동 계산한다.

### 마이그레이션 테스트

```kotlin
@RunWith(AndroidJUnit4::class)
class MigrationTest {
    private val TEST_DB = "test.db"

    @get:Rule
    val helper = MigrationTestHelper(
        InstrumentationRegistry.getInstrumentation(),
        AppDatabase::class.java
    )

    @Test
    fun migrate_4_to_5() {
        helper.createDatabase(TEST_DB, 4).use { db ->
            db.execSQL("INSERT INTO notes (id, title, content, folder_id, updated_at) VALUES (1, 'a', 'b', 0, 100)")
        }
        val db = helper.runMigrationsAndValidate(TEST_DB, 5, true, MIGRATION_4_5)
        val cursor = db.query("SELECT title, content FROM notes WHERE id = 1")
        cursor.moveToFirst()
        assertEquals("a", cursor.getString(0))
        assertEquals("b", cursor.getString(1))
    }
}
```

`runMigrationsAndValidate`는 마이그레이션 결과 스키마가 `5.json`과 정확히 일치하는지 검증.

---

## 🔬 내부 동작 원리

### Room의 버전 확인 흐름

```
앱 시작
  │
  └─> AppDatabase.openHelper.writableDatabase 접근
        │
        └─> SQLite open
              │
              ├─> 파일이 없으면 → onCreate (v=현재) + room_master_table에 hash 저장
              │
              └─> 파일이 있으면 → PRAGMA user_version 읽음
                    │
                    ├─> stored == current → room_master_table hash 검증 → OK
                    ├─> stored < current → migrations 체인 적용 → user_version 업데이트
                    ├─> stored > current → onDowngrade (없으면 IllegalStateException)
                    └─> 적용할 마이그레이션 없음 → IllegalStateException
                          ("Migration didn't properly handle: ...")
```

### room_master_table

Room은 entity 스키마를 SHA-256 해시로 저장한다. 마이그레이션 후 hash가 entity와 다르면 "**Pre-packaged database has an invalid schema**" 같은 에러로 죽는다 — 이는 마이그레이션이 의도와 다른 결과를 만들었다는 강력한 신호.

### autoMigration 코드 생성

`@AutoMigration(from=3, to=4)`은 KSP가 `AppDatabase_AutoMigration_3_4_Impl.java`를 생성:

```java
public final class AppDatabase_AutoMigration_3_4_Impl extends Migration {
    public AppDatabase_AutoMigration_3_4_Impl() { super(3, 4); }
    public void migrate(@NonNull SupportSQLiteDatabase db) {
        db.execSQL("ALTER TABLE `notes` RENAME COLUMN `body` TO `content`");
        // 추가 변경이 있으면 이어짐
    }
}
```

여러 마이그레이션 체인을 거치는 경우 Room은 가장 짧은 경로를 찾는다 (3→5가 등록되어 있으면 3→4→5 대신 그걸 씀).

### 트랜잭션과의 결합

Room은 각 Migration을 **하나의 트랜잭션**으로 감싼다. 중간에 실패하면 전체 롤백. 단 `DROP TABLE` + `CREATE TABLE` 같은 DDL이 길면 fsync 비용으로 1~5초 멈출 수 있다.

---

## 💻 실전 실험

### 1) 점진적 마이그레이션의 예시 — JSON 컬럼을 정규화 테이블로 분해

```kotlin
val MIGRATION_5_6 = object : Migration(5, 6) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("""
            CREATE TABLE tags (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                note_id INTEGER NOT NULL,
                name TEXT NOT NULL,
                FOREIGN KEY(note_id) REFERENCES notes(id) ON DELETE CASCADE
            )
        """)
        db.execSQL("CREATE INDEX idx_tags_note ON tags(note_id)")

        // 기존 JSON 배열 컬럼 'tags_json'을 파싱해 행으로 풀기
        val c = db.query("SELECT id, tags_json FROM notes WHERE tags_json IS NOT NULL AND tags_json != ''")
        c.use {
            while (it.moveToNext()) {
                val noteId = it.getLong(0)
                val json = it.getString(1)
                val names = parseJsonArray(json)  // ["a","b","c"]
                for (name in names) {
                    db.execSQL("INSERT INTO tags(note_id, name) VALUES(?, ?)", arrayOf<Any>(noteId, name))
                }
            }
        }

        // tags_json 컬럼 제거 — SQLite 3.35+ 면 ALTER TABLE DROP COLUMN 가능
        // 안 되는 환경이면 temp table 패턴
        db.execSQL("ALTER TABLE notes DROP COLUMN tags_json")
    }
}

private fun parseJsonArray(json: String): List<String> {
    return try { JSONArray(json).let { (0 until it.length()).map { i -> it.getString(i) } } }
    catch (_: Throwable) { emptyList() }
}
```

### 2) 마이그레이션 등록

```kotlin
Room.databaseBuilder(ctx, AppDatabase::class.java, "app.db")
    .addMigrations(MIGRATION_4_5, MIGRATION_5_6)
    // autoMigration은 @Database에 선언
    .build()
```

### 3) 큰 데이터 마이그레이션의 안전한 패턴

```kotlin
val MIGRATION_6_7 = object : Migration(6, 7) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE notes ADD COLUMN search_blob TEXT NOT NULL DEFAULT ''")
        // 무거운 변환은 마이그레이션 안에서 다 하지 말고, 플래그만 켜고 WorkManager로 백그라운드 처리
        db.execSQL("CREATE TABLE pending_index_jobs (note_id INTEGER PRIMARY KEY)")
        db.execSQL("INSERT INTO pending_index_jobs SELECT id FROM notes")
    }
}

// 앱 시작 후 WorkManager가 pending_index_jobs를 chunk(500개씩)로 처리
```

### 4) MigrationTestHelper 사용

```kotlin
@Test
fun migrate_5_to_6_preserves_tags() {
    helper.createDatabase("test.db", 5).use { db ->
        db.execSQL("INSERT INTO notes(id, title, content, folder_id, updated_at, tags_json) " +
                "VALUES(1, 't', 'c', 0, 0, '[\"work\",\"important\"]')")
    }
    val db = helper.runMigrationsAndValidate("test.db", 6, true, MIGRATION_5_6)
    val c = db.query("SELECT name FROM tags WHERE note_id = 1 ORDER BY name")
    val names = mutableListOf<String>()
    while (c.moveToNext()) names.add(c.getString(0))
    assertEquals(listOf("important", "work"), names)
}
```

---

## 📊 비교와 측정

### 변경 유형별 처리 전략

| 변경 | autoMigration | 필요 spec | 수동 권장 |
|------|--------------|----------|----------|
| 새 entity 추가 | OK | 없음 | - |
| 컬럼 추가 (nullable) | OK | 없음 | - |
| 컬럼 추가 (NOT NULL) | OK | default 필요 | - |
| 컬럼 삭제 | OK | `@DeleteColumn` | - |
| 컬럼 rename | OK | `@RenameColumn` | - |
| 컬럼 타입 변경 | 불가 | - | 수동 |
| FK 추가 | OK | 없음 | - |
| 인덱스 변경 | OK | 없음 | - |
| 테이블 분리/합치기 | 불가 | - | 수동 |
| 데이터 변환 (해시화 등) | 불가 | - | 수동 |

### 마이그레이션 코스트(대략)

| 작업 | 1k row | 100k row |
|------|-------|---------|
| ALTER ADD COLUMN | <10ms | <30ms |
| CREATE INDEX | ~20ms | ~1s |
| temp table 패턴 (copy) | ~50ms | ~3~10s |
| `VACUUM` | ~100ms | ~5~30s |
| Row 단위 데이터 변환 (Kotlin 통과) | ~200ms | ~20~60s |

100k row + 변환 = 사용자 대기 1분 가능 → 백그라운드로 빼야 함.

---

## 🤔 트레이드오프

- **자동 vs 수동:** 자동이 편하지만, 데이터 변환을 동반하는 변경에는 무력. 처음부터 수동 Migration에 익숙해지는 게 길게 보면 이득.
- **마이그레이션 안에서 다 vs 백그라운드 워커로 분할:** 한 번에 끝내면 일관성이 깔끔하나 앱 첫 실행이 느려진다. 분할하면 빠르지만 "마이그레이션 중" 상태를 UI가 인지해야 한다.
- **`fallbackToDestructiveMigration` 사용:** 거의 항상 잘못된 선택. 단 예외는 (a) 캐시 전용 DB(원본이 서버에 있는 경우), (b) 개발 빌드, (c) 이전 버전과의 호환을 명시적으로 끊는 메이저 업데이트(사용자 동의 받고 데이터 export 옵션 제공).
- **`exportSchema` off의 비용:** schema JSON이 없으면 마이그레이션 검증·autoMigration 모두 불가. 사실상 필수.
- **점진적 vs 빅뱅:** 매 버전마다 작은 마이그레이션이 큰 마이그레이션 한 번보다 안전. v3 → v8 점프 시 Room이 v3→4, 4→5, ..., 7→8을 차례로 적용.
- **롤백 계획:** Room은 downgrade를 잘 다루지 않는다. 사용자가 이전 버전으로 다운그레이드하는 시나리오는 거의 없지만 sideload 환경(F-Droid 등)에선 가능. `fallbackToDestructiveMigrationOnDowngrade()`로 정책 명시.

---

## 📌 핵심 정리

1. 모바일 마이그레이션은 **사용자 디바이스에서 한 번 실행**되며, 실패하면 그 사용자는 계속 실패한다. 보수적으로 설계.
2. **autoMigration**은 컬럼 추가/삭제/rename, FK 변경, 인덱스 변경까지. spec 어노테이션(`@RenameColumn` 등)으로 hint 제공.
3. **수동 `Migration`** 는 데이터 변환·테이블 분리·타입 변경에 필수. "**temp table → copy → drop → rename**"이 만능 패턴.
4. `exportSchema = true` + `app/schemas/`를 git에 커밋. **`MigrationTestHelper`** 로 모든 버전 전환 케이스 회귀 테스트.
5. **`fallbackToDestructiveMigration()`** 는 사용자 데이터 삭제와 동의어. local-first 앱에선 거의 금기.
6. 무거운 변환은 마이그레이션 안에서 다 끝내려 하지 말고, **flag 켜고 WorkManager가 백그라운드로 chunk 처리**.
7. 매 버전 작은 마이그레이션 > 큰 빅뱅. 점진적이 안전.

> 이 장의 끝. 다음 장(Ch3)에서는 이 로컬 DB가 어떻게 원격 서버와 양방향으로 동기화되는가 — sync layer, outbox, CRDT의 입구를 본다.

---

## 🤔 생각해볼 문제

**Q1.** 사용자가 v2 앱에서 v5 앱으로 점프 업데이트한다. Room은 어떤 순서로 마이그레이션을 적용하는가? 만약 MIGRATION_3_4를 깜빡 등록하지 않았다면 어떤 일이 일어나는가?

> 💡 **해설**
> Room은 등록된 마이그레이션들의 그래프에서 v2 → v5의 최단 경로를 찾는다. 일반적으로는 2→3, 3→4, 4→5 체인. 더 짧은 점프 마이그레이션(예: 2→5 직접)이 등록되어 있으면 그것을 우선 사용한다. MIGRATION_3_4가 없으면 3에서 4로 갈 길이 끊어져서 "Migration from 3 to 5 was not found" `IllegalStateException`이 던져진다. 이 에러는 사용자에게 무한 크래시 루프로 보인다. 그래서 마이그레이션은 **반드시 빠짐없이** 등록해야 하고, CI에서 `MigrationTestHelper`로 모든 (n, n+1) 쌍을 검증하는 게 표준 관행.

**Q2.** "어차피 폐기될 v3 컬럼에 사용자가 입력한 데이터를 v4에서는 안 쓰기로 했다. 그냥 컬럼만 삭제해도 되지 않을까?" 어떤 위험이 있는가?

> 💡 **해설**
> 두 가지. (1) **롤백 불가** — 사용자가 다시 v3을 깔 일은 거의 없지만, **A/B 테스트나 단계적 롤아웃**에서 일부 사용자가 v4를 받고 일부는 v3 그대로일 때, 동기화 서버가 두 버전 모두를 지원해야 한다면 한 쪽 데이터를 영원히 잃는 결과가 된다. (2) **사용자 동의** — 사용자가 5년간 쌓아 둔 데이터를 알리지도 않고 삭제하는 것은 신뢰 문제. 안전한 패턴은 (a) 먼저 v4에서 "deprecated, 표시만"으로 두고, (b) 사용자에게 export 옵션 제공, (c) v5나 v6에서 실제 삭제. 또한 삭제 직전 마이그레이션에서 백업 테이블 `deprecated_<old>`로 옮겨두면 원하면 복구 가능.

**Q3.** 10만 row 테이블에서 한 컬럼을 평문 → bcrypt 해시로 바꾸는 마이그레이션이 필요하다. 마이그레이션 함수 안에서 10만 번 bcrypt를 돌리면 무엇이 잘못되는가? 더 나은 패턴은?

> 💡 **해설**
> bcrypt는 본질적으로 느리다(work factor 10 기준 한 번에 ~100ms). 10만 row면 약 3시간. 마이그레이션은 앱 첫 실행 시 동기적으로 돌므로 **사용자는 앱이 영구히 멈춘 줄 안다**(ANR + 강제 종료 + 다시 깠을 때 또 같은 일). 더 나쁜 건 Room이 마이그레이션을 트랜잭션으로 감싸므로 그동안 WAL이 무한 팽창. 더 나은 패턴: (1) 마이그레이션에서는 **새 컬럼 `password_hash`만 추가**하고 `pending_hash_jobs(user_id)` 큐 테이블에 모든 user_id를 채워 넣는다. (2) 앱 시작 후 WorkManager나 코루틴이 큐에서 chunk(예: 100개)씩 가져와 백그라운드로 bcrypt 변환, 완료된 것부터 password_hash에 쓰고 큐에서 삭제. (3) UI는 "보안 업그레이드 중"을 표시하고, 그 동안 인증은 평문/해시 둘 다 시도하는 fallback 로직을 두었다가, 큐가 비면 평문 fallback을 제거하는 후속 마이그레이션 적용. 이게 **"마이그레이션은 메타데이터만, 데이터 변환은 백그라운드"** 라는 모바일 표준 패턴이다.

---

<div align="center">

**[⬅️ 이전: 인덱스와 모바일 성능](./05-indexes-and-mobile-perf.md)** | **[홈으로 🏠](../README.md)**

</div>
