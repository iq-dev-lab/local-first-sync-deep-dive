# 인덱스와 모바일 성능

---

## 🎯 핵심 질문

- 인덱스가 없는 컬럼에 `WHERE`/`ORDER BY`를 걸면 정확히 무슨 비용이 드는가?
- 복합 인덱스 `(a, b, c)`의 **컬럼 순서**가 왜 그렇게 중요한가?
- **커버링 인덱스**(covering index)는 어떻게 테이블 액세스 자체를 없애는가?
- `EXPLAIN QUERY PLAN`을 읽어서 "이 쿼리가 인덱스를 쓰는지"를 어떻게 확신하는가?
- 모바일 디스크(eMMC/UFS) 현실에서 풀스캔의 진짜 비용은 얼마인가?

---

## 🔍 왜 이게 존재하는가

서버 DB라면 풀스캔 1초도 견딜 만하다. 모바일에선 같은 쿼리가 ANR을 만든다. 이유:

- **메인 스레드 5초 제한**(ANR) — 100k row 테이블 풀스캔이 200ms 걸리면 그 자체로는 ANR 미만이지만, 같은 시점 다른 쿼리·GC·렌더링이 겹치면 임계점.
- **배터리** — CPU + 디스크 I/O가 동시에 깨어나면 baseband 깨우는 것보다 비싸다.
- **사용자 인식** — "검색창에 한 글자 칠 때마다 150ms 멈춤"은 즉시 체감된다.

인덱스는 "거의 무료"가 아니다 — 쓰기 비용·디스크 공간·캐시 부담을 늘린다. 그러나 잘 고른 인덱스 3~5개는 일반적인 모바일 앱의 90% 쿼리를 sub-millisecond로 만든다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1.** "모든 컬럼에 인덱스를 걸면 항상 빠르다."
쓰기는 인덱스마다 추가 B-Tree 갱신이 필요하다. 한 row INSERT가 인덱스 5개면 B-Tree 6개를 갱신. 쓰기-중심 워크로드에서 인덱스 5개는 흔히 INSERT를 5배 느리게 만든다.

**오해 2.** "`LIKE '%foo%'`는 인덱스를 쓴다."
prefix가 와일드카드면 **인덱스 못 쓴다**. `LIKE 'foo%'`(앞 고정)만 가능. 일반적인 full-text 검색은 **FTS5 가상 테이블**이 답.

**오해 3.** "복합 인덱스 `(a, b)`가 있으면 `b`만으로도 쓸 수 있다."
못 쓴다. 복합 인덱스는 **leftmost prefix**만 활용 가능. `WHERE a = ?`, `WHERE a = ? AND b = ?`은 OK, `WHERE b = ?`은 풀스캔.

**오해 4.** "PRIMARY KEY가 있으니 자동으로 빠르다."
PK 컬럼 조회는 OK. 그러나 다른 컬럼 조회는 PK와 무관. 또한 SQLite는 INTEGER PRIMARY KEY를 rowid alias로 특별 취급하지만, `STRING PRIMARY KEY`는 별도 인덱스를 만든다.

**오해 5.** "EXPLAIN은 서버 DB 얘기, Room/SQLite엔 필요 없다."
SQLite도 `EXPLAIN QUERY PLAN`을 제공하며 모바일에서 가장 신뢰할 만한 진단 도구.

---

## ✨ 올바른 이해와 사용

### 인덱스의 본질

인덱스는 **별도의 B-Tree**다. `CREATE INDEX idx_notes_updated ON notes(updatedAt)`는

```
인덱스 B-Tree (updatedAt 키 → rowid 값)
   [t100, t200, t300]
       \    |    /
   [leaf: (t150, rid=42), (t180, rid=7)] ...
```

`WHERE updatedAt = 180` → 인덱스에서 rid=7 찾기 → notes 본 테이블에서 rid=7 페이지 읽기 → row 반환.

본 테이블 액세스가 한 번 추가된다는 게 핵심. 이걸 **bookmark lookup**이라고 부른다.

### 복합 인덱스의 leftmost prefix

```kotlin
@Entity(
    indices = [Index(value = ["folderId", "updatedAt"])]
)
data class Note(/* ... */)
```

쓸 수 있는 쿼리:
- `WHERE folderId = ?` ✓
- `WHERE folderId = ? AND updatedAt > ?` ✓ (range)
- `WHERE folderId = ? ORDER BY updatedAt DESC` ✓ (정렬 자유)
- `WHERE updatedAt > ?` ✗ (folderId 없음)

**규칙:** WHERE의 등치(equality) 컬럼을 앞에, range·정렬 컬럼을 뒤에.

### 커버링 인덱스

```sql
CREATE INDEX idx_cov ON notes(folderId, updatedAt, title);
```

`SELECT title FROM notes WHERE folderId = ? ORDER BY updatedAt DESC LIMIT 50`은 이 인덱스 안에 `title`까지 들어 있으므로 본 테이블을 **건드리지 않는다**. EXPLAIN에서 `USING INDEX`만 보이고 `SEARCH TABLE`이 안 보인다.

리스트 UI(썸네일 + 제목 + 날짜)에 흔히 쓰는 패턴. 단, 인덱스 크기가 커지므로 LIMIT 큰 컬럼은 빼야 한다.

### FTS5 (전문 검색)

Room의 `@Fts4`/`@Fts5`로 가상 테이블을 만든다.

```kotlin
@Fts4(contentEntity = Note::class)
@Entity(tableName = "notes_fts")
data class NoteFts(
    @ColumnInfo(name = "title") val title: String,
    @ColumnInfo(name = "body") val body: String
)

@Query("SELECT * FROM notes JOIN notes_fts ON notes.id = notes_fts.rowid WHERE notes_fts MATCH :q")
suspend fun search(q: String): List<Note>
```

`MATCH 'kotlin'`은 인덱스로 즉시 찾아간다. `LIKE '%kotlin%'` 풀스캔과 100x~1000x 차이.

### EXPLAIN QUERY PLAN

```sql
EXPLAIN QUERY PLAN
SELECT * FROM notes WHERE folderId = 1 ORDER BY updatedAt DESC LIMIT 50;
```

좋은 결과:
```
SEARCH notes USING INDEX idx_notes_folder_updated (folderId=?)
```

나쁜 결과:
```
SCAN notes
USE TEMP B-TREE FOR ORDER BY
```

`SCAN`은 풀스캔, `USE TEMP B-TREE`는 메모리에서 정렬 — 둘 다 비용 신호.

---

## 🔬 내부 동작 원리

### 풀스캔의 비용 모델

1만 row 테이블, 평균 row 200 byte, 페이지 4096 byte → 약 500 페이지.

- **In-cache 풀스캔:** 500 페이지 메모리 readout = 약 1~3ms.
- **Cold 풀스캔:** 500 페이지 디스크 read. UFS 3.1 random 4K read latency 약 50µs → 500 * 50µs = 25ms (이상적). 실제로는 컨테이너 오버헤드로 50~100ms.
- **eMMC 5.1:** random 4K read latency 약 100~200µs → 50~100ms cold scan, 더 나쁘면 200ms+.

`WHERE updatedAt > T`에 인덱스가 있으면 매칭되는 N개 row의 인덱스 leaf 페이지만 + 본 테이블 N 페이지(최악)만 읽으므로 1~2 페이지(sub-ms)에 끝날 수 있다.

### 인덱스의 쓰기 비용

INSERT 시 B-Tree 분할(split) 가능성:

- row 추가 → 본 테이블 leaf에 추가(필요 시 페이지 분할).
- 인덱스마다 leaf에 추가(분할 가능). N개 인덱스 = N개 B-Tree 갱신.
- WAL append는 페이지 단위로 새 버전 기록.

인덱스 1개 추가 = 쓰기 비용 약 +20~40%.

### ANALYZE와 PRAGMA optimize

쿼리 플래너는 통계를 보고 인덱스 사용 여부를 결정한다.

```sql
ANALYZE;                      -- 전체 테이블 통계 갱신 (sqlite_stat1)
PRAGMA optimize;              -- 필요한 통계만 자동 갱신
```

Room 2.6+는 `RoomDatabase.Builder.setQueryCallback`이나 콜백에서 주기적으로 실행 권장. 통계가 stale하면 플래너가 인덱스를 안 쓰기로 결정할 수 있다.

### VACUUM

DELETE해도 페이지가 free list에 들어갈 뿐 파일 크기는 줄지 않는다. `VACUUM`은 전체를 재작성해 단편화를 제거하고 파일을 줄인다. **매우 비싸다** — 모바일에서는 사용자가 보지 않는 시점(주 1회 자정 워커)에만 실행.

`PRAGMA auto_vacuum = INCREMENTAL`을 켜면 부분 회수가 가능하지만 일반 사용에는 OFF가 보통 더 빠르다.

---

## 💻 실전 실험

### 1) EXPLAIN으로 확인

```kotlin
fun explain(db: SupportSQLiteDatabase, sql: String) {
    db.query("EXPLAIN QUERY PLAN $sql").use { c ->
        while (c.moveToNext()) {
            println((0 until c.columnCount).joinToString("\t") { c.getString(it) })
        }
    }
}

// 사용
explain(db, "SELECT * FROM notes WHERE folderId = 1 ORDER BY updatedAt DESC LIMIT 50")
// 출력 예:
// 3 0 0  SEARCH notes USING INDEX idx_notes_folder_updated (folderId=?)
```

### 2) 인덱스 추가 전후 측정

```kotlin
suspend fun benchSearch(dao: NoteDao) {
    val cold = measureTimeMillis {
        dao.recentByFolder(folderId = 1, limit = 50)
    }
    println("first(cold)=$cold ms")
    val warm = measureTimeMillis {
        dao.recentByFolder(folderId = 1, limit = 50)
    }
    println("second(warm)=$warm ms")
}
// 인덱스 없음: cold=120ms, warm=15ms
// 인덱스 추가: cold=8ms, warm=1ms
```

### 3) 커버링 인덱스 시연

```sql
-- 일반 인덱스
CREATE INDEX i1 ON notes(folderId, updatedAt);
EXPLAIN QUERY PLAN
SELECT title FROM notes WHERE folderId=1 ORDER BY updatedAt DESC LIMIT 50;
-- SEARCH notes USING INDEX i1 (folderId=?)  ← 인덱스 + bookmark lookup

-- 커버링
CREATE INDEX i2 ON notes(folderId, updatedAt, title);
EXPLAIN QUERY PLAN
SELECT title FROM notes WHERE folderId=1 ORDER BY updatedAt DESC LIMIT 50;
-- SEARCH notes USING COVERING INDEX i2 (folderId=?)  ← lookup 없음
```

### 4) FTS5로 검색 갈아끼우기

```kotlin
@Query("SELECT n.* FROM notes n JOIN notes_fts f ON n.id = f.rowid WHERE f MATCH :q ORDER BY rank")
suspend fun fullText(q: String): List<Note>

// "kotlin"로 검색 시 LIKE 풀스캔 200ms → FTS5 3ms
```

### 5) PRAGMA optimize 자동화

```kotlin
class AppDb : RoomDatabase() {
    companion object {
        fun build(ctx: Context) = Room.databaseBuilder(ctx, AppDb::class.java, "app.db")
            .addCallback(object : Callback() {
                override fun onOpen(db: SupportSQLiteDatabase) {
                    db.execSQL("PRAGMA optimize")
                }
            }).build()
    }
}
```

---

## 📊 비교와 측정

### 쿼리 패턴별 인덱스 활용

| 쿼리 | 인덱스 사용? | 비고 |
|------|------------|------|
| `WHERE id = ?` | INTEGER PK 자동 | rowid alias |
| `WHERE folderId = ?` | `(folderId)` or `(folderId, ...)` | leftmost |
| `WHERE updatedAt > ?` | `(updatedAt)` 또는 leftmost | range OK |
| `WHERE folderId = ? AND updatedAt > ?` | `(folderId, updatedAt)` | 최적 |
| `WHERE updatedAt > ? AND folderId = ?` | 같음 | 순서 무관 |
| `WHERE title LIKE 'foo%'` | `(title)` 가능 | prefix만 |
| `WHERE title LIKE '%foo%'` | 사용 못함 | FTS5 필요 |
| `ORDER BY updatedAt` | `(updatedAt)` | 정렬 회피 |
| `GROUP BY folderId` | `(folderId)` | 가능 |
| `WHERE NOT pinned` | low cardinality는 미사용 가능 | bool/enum |

### 디스크 매체별 풀스캔 시간 (10k row, 2MB 테이블)

| 매체 | Cold | Warm |
|------|------|------|
| RAM (in-cache) | 0ms | 1~3ms |
| UFS 3.1 | 25~50ms | 1~3ms |
| UFS 2.1 | 50~80ms | 2~5ms |
| eMMC 5.1 | 80~150ms | 3~8ms |
| eMMC 4.5 (저가) | 200~400ms | 5~15ms |

### Sqlite 가상 테이블/인덱스 종류

| 종류 | 용도 |
|------|------|
| B-Tree index | 일반 |
| Partial index `WHERE deleted=0` | 활성 row만 인덱싱(공간 절약) |
| Expression index `LOWER(title)` | 함수 적용 결과로 인덱싱 |
| FTS5 | 전문 검색 |
| R-Tree | 공간 인덱스 (lat/lng 범위) |

---

## 🤔 트레이드오프

- **인덱스 개수의 sweet spot:** 보통 핫 쿼리당 1개, 테이블당 3~5개. 그 이상은 쓰기 비용이 누적되어 INSERT-heavy 워크로드에서 역효과.
- **VACUUM 비용:** 사용자가 보는 시간엔 절대 돌리지 마라. 노트 1만 개 DB 50MB의 VACUUM = 2~5초 디스크 I/O.
- **`auto_vacuum = INCREMENTAL`:** 페이지 회수가 부분적이라 좋아 보이지만 매 트랜잭션마다 약간의 오버헤드. 매우 큰 DB에서만 의미.
- **`ANALYZE` 빈도:** 통계가 잘못되면 인덱스를 안 쓰게 된다. 그러나 매번 부르면 비용. `PRAGMA optimize`로 위임이 정답.
- **FTS5 디스크 비용:** 본 데이터의 50~100% 추가 공간. 검색이 핵심 기능이면 정당화, 아니면 LIKE prefix로 충분.
- **partial/expression index:** 강력하지만 Room에서 직접 어노테이션 지원이 없어 수동 마이그레이션 SQL로 만들어야 한다.

---

## 📌 핵심 정리

1. **인덱스 없는 컬럼의 WHERE/ORDER BY = 풀스캔.** 모바일 cold cache에서 100~400ms를 만들 수 있다.
2. 복합 인덱스는 **leftmost prefix**만 활용 — 컬럼 순서는 "equality → range → sort"가 황금 패턴.
3. **커버링 인덱스**는 본 테이블 액세스를 없애 sub-ms 쿼리를 만든다. 리스트 UI에 자주 쓰는 패턴.
4. `EXPLAIN QUERY PLAN`은 모바일에서 가장 신뢰할 만한 진단 도구. `SCAN`/`USE TEMP B-TREE`가 보이면 빨간불.
5. **FTS5 가상 테이블**로 LIKE '%...%' 풀스캔을 100x 이상 가속 가능.
6. 인덱스는 **쓰기 비용**(20~40%/index)을 동반. 너무 많이 거는 것은 INSERT-heavy 시스템에서 역효과.
7. `PRAGMA optimize`를 `onOpen`에서 호출해 통계를 신선하게 유지. `VACUUM`은 비싸므로 사용자 idle 시간에만.

> 다음 장에서는 스키마가 **시간이 지나며 어떻게 진화**하는가 — 자동 마이그레이션의 한계와 단계적 마이그레이션 패턴을 본다.

---

## 🤔 생각해볼 문제

**Q1.** `(folderId, updatedAt)` 인덱스가 있는데 `WHERE folderId = 1 ORDER BY updatedAt ASC LIMIT 10`은 빠르지만 `WHERE folderId = 1 ORDER BY title ASC LIMIT 10`은 느릴 수 있다. 왜인가?

> 💡 **해설**
> 인덱스 leaf는 (folderId, updatedAt) 순으로 정렬되어 있다. `ORDER BY updatedAt`은 그 정렬을 그대로 사용해 LIMIT 10이면 leaf 처음 10개만 읽으면 끝(매우 빠름). `ORDER BY title`은 인덱스 정렬과 무관하므로 매칭되는 모든 row를 가져와 메모리에서 다시 정렬(`USE TEMP B-TREE FOR ORDER BY`). folderId = 1에 100k row가 있다면 100k를 다 읽고 정렬해야 한다. 해결: `(folderId, title)` 인덱스를 추가하거나, `title` 정렬이 정말 필요한 화면에만 별도 인덱스를 두는 것.

**Q2.** `CREATE INDEX ... WHERE deleted = 0` 같은 partial index가 일반 index보다 유리한 케이스는?

> 💡 **해설**
> 활성 row가 전체의 작은 비율(예: 5%)인 경우. soft-delete 패턴에서 deleted=1 row가 누적되면 일반 인덱스는 그 row들까지 다 인덱싱해서 크고 느려진다. partial은 활성 5%만 인덱싱하므로 크기 1/20, 캐시 효율 20배, 쓰기 비용도 20분의 1(deleted=0 → deleted=1 업데이트는 인덱스에서 삭제, 그래도 평균 비용은 낮음). 단점: Room이 직접 어노테이션을 제공하지 않으므로 마이그레이션 SQL에서 `CREATE INDEX ... WHERE`를 직접 작성해야 한다.

**Q3.** "모든 컬럼에 인덱스를 걸어 두면 SELECT는 다 빠르지 않을까?" 이 직관이 모바일에서 깨지는 이유 3가지를 설명하라.

> 💡 **해설**
> (1) **쓰기 비용 폭발** — 인덱스 N개면 INSERT/UPDATE가 N+1개 B-Tree를 갱신. 동기화 워커가 100개 row를 받으면 N배 느려진다. (2) **WAL 팽창** — 각 인덱스 갱신이 WAL 페이지를 만들어 체크포인트 부담 증가, 결국 메인 스레드 잠시 멈춤 위험. (3) **플래너 혼란** — 통계가 stale한 상태에서 후보 인덱스가 많으면 잘못된 인덱스를 선택할 가능성이 늘어난다. 또한 (4) **디스크 공간** — 모바일에서 GB 단위 DB는 인덱스가 본 데이터를 초과할 수 있고, 사용자가 앱 데이터 크기를 보고 삭제할 수 있다. 일반 가이드: 핫 쿼리 측정(Bench) → 가장 느린 5개에만 인덱스 추가 → 재측정. 카드 패턴: "수치 없이 인덱스 추가하지 말 것".

---

<div align="center">

**[⬅️ 이전: Flow로 반응형 쿼리](./04-reactive-queries-with-flow.md)** | **[다음: 마이그레이션 ➡️](./06-migrations.md)**

</div>
