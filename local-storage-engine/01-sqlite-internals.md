# SQLite 내부 — 페이지·B-Tree·WAL

---

## 🎯 핵심 질문

- **단일 파일 하나**가 어떻게 ACID(Atomicity, Consistency, Isolation, Durability)를 만족시키는가?
- 왜 거의 모든 모바일 OS(Android, iOS), 거의 모든 데스크톱 브라우저, 거의 모든 임베디드 장치가 **약속이라도 한 듯 SQLite**를 채택했는가?
- Rollback Journal과 WAL(Write-Ahead Logging)은 무엇이 다르며, 모바일에서 어느 쪽을 선택해야 하는가?
- 페이지 캐시·체크포인트·`fsync`는 어떻게 협력해서 "전원이 갑자기 꺼져도 DB가 깨지지 않는" 보장을 만들어 내는가?

이 장은 Room을 보기 전에 **그 아래에 깔린 엔진** 자체를 분해한다. Room은 SQLite의 얇은 추상화일 뿐이며, SQLite를 모르면 Room의 성능과 한계도 설명할 수 없다.

---

## 🔍 왜 이게 존재하는가

### 클라이언트-서버 DB의 한계

PostgreSQL, MySQL, Oracle은 모두 **서버 프로세스**다. 클라이언트는 소켓을 통해 SQL을 보내고 응답을 받는다. 이 구조는 다음을 가정한다.

- DBMS는 항상 켜져 있다.
- 네트워크가 있다(혹은 같은 머신의 UNIX socket).
- 별도의 DBA가 설치·튜닝·백업을 한다.

모바일 앱에서는 이 모든 가정이 깨진다. 핸드폰 안에 PostgreSQL 데몬을 띄울 수도 없고, 사용자에게 "DB 서버를 먼저 켜 주세요"라고 말할 수도 없다.

### SQLite의 답: 라이브러리로 들어가는 DBMS

> *SQLite is not a client-server database engine. SQLite is an embedded SQL database engine. Unlike most other SQL databases, SQLite does not have a separate server process.*
> — SQLite 공식 문서

SQLite는 **앱 프로세스에 링크되는 C 라이브러리**다. DB 파일은 그냥 디스크의 파일 하나(`my.db`)다. zero-config, 별도 데몬 없음, ACID 보장. Android `libsqlite.so`는 시스템에 기본 탑재되어 있고, 앱은 `SQLiteOpenHelper`나 Room을 통해 그것을 호출할 뿐이다.

Local-first(1-01에서 본 철학)의 첫 번째 요구사항인 **"로컬이 진실의 출처"** 는, 사실상 SQLite 같은 임베디드 DB가 있기에 가능해진 것이다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1.** "SQLite는 장난감 DB다. 대용량은 못 쓴다."
실제로는 단일 DB 파일이 281TB까지 허용되며, 페이스북·구글 크롬·iOS Safari가 GB급 SQLite DB를 일상적으로 굴린다.

**오해 2.** "파일이 하나라서 동시성이 없다."
WAL 모드를 켜면 **다중 reader + 1 writer**가 동시에 동작한다(3장에서 자세히).

**오해 3.** "트랜잭션을 안 걸어도 INSERT는 빠르다."
정반대다. SQLite는 모든 statement를 **암묵적 트랜잭션**으로 감싸기 때문에, 1000번 INSERT는 1000번 `fsync`를 의미할 수 있다. 명시적 트랜잭션 안에 묶지 않으면 100배 이상 느려진다.

**오해 4.** "WAL은 항상 빠르다. 무조건 켜라."
대부분 맞지만, WAL은 `-wal`, `-shm` 보조 파일을 만들고 체크포인트 비용이 있다. 단발성 쿼리만 도는 read-only DB에는 굳이 켤 필요가 없다.

**오해 5.** "쿼리만 잘 짜면 DB는 알아서 해 준다."
페이지 캐시 크기(`PRAGMA cache_size`), journal 모드, synchronous 레벨 같은 PRAGMA를 한 번도 만지지 않은 앱은 보통 기본값에 머물러 있고, 그 기본값은 종종 모바일 워크로드에 최적이 아니다.

---

## ✨ 올바른 이해와 사용

SQLite를 "그냥 작은 DB"가 아니라 **잘 설계된 ACID 스토리지 엔진**으로 본다는 것은 다음을 의미한다.

1. **단위는 "페이지"다.** I/O는 row 단위가 아니라 페이지(기본 4096 byte) 단위로 일어난다. 한 row를 읽어도 페이지 전체를 읽는다. 따라서 row가 작고 자주 같이 읽힌다면 같은 페이지에 모으는 것이 유리하다.
2. **모든 테이블·인덱스는 B-Tree다.** rowid 테이블은 rowid를 키로 하는 B+Tree, 인덱스도 별도의 B-Tree. `SELECT * WHERE id = ?`은 B-Tree 탐색(log N)이고, 그 외 컬럼 조회는 인덱스가 없으면 풀스캔이다(5장에서 깊이 본다).
3. **WAL이 기본 선택이다.** Android에서 Room은 자동으로 WAL을 켠다(WriteAheadLoggingEnabled 기본 true). reader-writer 동시성이 필요 없는 경우에만 끈다.
4. **fsync는 비싸다, 그러나 필수다.** `fsync`는 OS가 디스크에 "정말로 써라"라고 명령하는 시스템 콜이다. 이게 없으면 페이지 캐시에만 있고 전원이 꺼지면 사라진다.
5. **PRAGMA가 곧 튜닝 다이얼이다.** `journal_mode`, `synchronous`, `cache_size`, `page_size`, `mmap_size`, `temp_store` — 이 여섯이 90%다.

---

## 🔬 내부 동작 원리

### 1) 파일 = 페이지의 배열

DB 파일은 고정 크기 페이지(기본 4096 byte, 1.x 시절 1024였음)의 배열이다. 페이지 1은 헤더, 그 뒤로는 테이블·인덱스·overflow·freelist 페이지가 섞여 있다.

```
DB file layout
+------+------+------+------+------+------+------+
| P1   | P2   | P3   | P4   | P5   | P6   | P7   | ...
| hdr  | root | leaf | leaf | idx  | free | ovfl |
+------+------+------+------+------+------+------+
        ^------ Table A B-Tree ------^
                              ^---- Table A index ----^
```

### 2) B-Tree 인덱스 구조

각 테이블은 rowid를 키로 하는 B+Tree로 저장된다. internal node에는 키 + child pointer만, leaf node에 실제 row payload가 들어간다.

```
              [50 | 120]              <- internal (page 2)
             /    |     \
       [10|30] [70|90] [150|200]      <- internal (page 3,4,5)
       /  |  \  ...
   [leaf][leaf][leaf]                 <- leaf pages (실제 row)
```

`WHERE rowid = 75` 같은 쿼리는 root → page 4(70~120 사이) → 해당 leaf 페이지로 내려가는 log N 탐색이다.

### 3) Rollback Journal (legacy)

전통적 SQLite는 트랜잭션 시작 시 **수정될 페이지의 원본**을 `mydb-journal` 파일에 복사하고, 본 DB 파일을 in-place로 덮어쓴다. COMMIT 시점에 journal을 지운다.

```
1. BEGIN
2. journal에 page 5 원본 복사 + fsync(journal)
3. DB의 page 5 수정 + fsync(db)
4. COMMIT → journal 삭제
5. (크래시 시) journal 발견 → 원본 복원 = rollback
```

문제: 트랜잭션이 진행 중이면 reader도 막힌다(SHARED → RESERVED → PENDING → EXCLUSIVE 락 승급).

### 4) WAL (Write-Ahead Logging)

WAL은 정반대 전략이다. **DB 파일은 건드리지 않고**, 변경 사항을 `mydb-wal` 파일에 append-only로 쓴다.

```
WAL 파일                DB 파일(읽기 전용처럼 유지)
+-----+-----+-----+
| f1  | f2  | f3  |     +-----+-----+-----+-----+
| (page 5 v2)     |     | P1  | P2  | P3  | P4  | ...
| (page 9 v2)     |     +-----+-----+-----+-----+
+-----+-----+-----+

Reader: WAL에서 가장 최근 버전 페이지 사용
Writer: WAL에 append (DB는 건드리지 않음)
Checkpoint: WAL의 페이지들을 DB 파일로 옮기고 WAL 비움
```

- **Reader는 writer를 막지 않고, writer는 reader를 막지 않는다.**
- COMMIT은 WAL에 새 프레임 append + `fsync(wal)` 한 번이면 된다. DB 파일에는 fsync 안 함.
- 체크포인트(주로 1000 페이지 단위 자동)에서 WAL → DB 파일로 옮긴다.

`-shm` 파일은 reader들이 "지금 WAL 어디까지가 유효한가"를 공유하는 mmap 영역이다.

### 5) Durability와 synchronous PRAGMA

```
PRAGMA synchronous = OFF      // fsync 안 함 — 전원 끊김 시 손상 위험
PRAGMA synchronous = NORMAL   // WAL 모드의 기본. 체크포인트에서만 fsync
PRAGMA synchronous = FULL     // rollback journal의 기본
PRAGMA synchronous = EXTRA    // FULL + 추가 디렉토리 fsync
```

NORMAL + WAL 조합이 모바일의 sweet spot이다 — 충분히 빠르고, 전원 끊김에서도 DB가 깨지지는 않는다(다만 마지막 트랜잭션 몇 개를 잃을 수는 있다).

### 6) 페이지 캐시

SQLite는 자체 페이지 캐시(LRU)를 들고 있다. `PRAGMA cache_size = -20000`은 "20MB 캐시"를 의미한다(음수는 KB, 양수는 페이지 개수). 캐시 히트면 디스크 안 간다.

---

## 💻 실전 실험

Android에서 raw SQLite를 직접 만져 보자(Room을 쓰더라도 PRAGMA는 그대로 적용된다).

```kotlin
// app/src/main/java/com/example/SqliteLab.kt
class SqliteLab(context: Context) : SQLiteOpenHelper(context, "lab.db", null, 1) {
    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL("CREATE TABLE note(id INTEGER PRIMARY KEY, body TEXT)")
    }
    override fun onUpgrade(db: SQLiteDatabase, o: Int, n: Int) {}

    fun benchmark() {
        val db = writableDatabase
        // 모드 점검
        db.rawQuery("PRAGMA journal_mode", null).use {
            it.moveToFirst(); println("journal_mode=${it.getString(0)}")  // wal 기대
        }
        db.rawQuery("PRAGMA page_size", null).use {
            it.moveToFirst(); println("page_size=${it.getInt(0)}")        // 4096
        }

        // 1) 트랜잭션 없이 1000번 INSERT
        val t1 = measureTimeMillis {
            repeat(1000) { i -> db.execSQL("INSERT INTO note(body) VALUES(?)", arrayOf("x$i")) }
        }
        // 2) 트랜잭션 안에서 1000번
        val t2 = measureTimeMillis {
            db.beginTransaction()
            try {
                repeat(1000) { i -> db.execSQL("INSERT INTO note(body) VALUES(?)", arrayOf("y$i")) }
                db.setTransactionSuccessful()
            } finally { db.endTransaction() }
        }
        println("no-tx=${t1}ms, tx=${t2}ms")  // 보통 50~100배 차이
    }
}
```

WAL 직접 켜기(Room 외부):

```kotlin
db.enableWriteAheadLogging()
// 또는
db.execSQL("PRAGMA journal_mode=WAL")
db.execSQL("PRAGMA synchronous=NORMAL")
db.execSQL("PRAGMA cache_size=-20000")  // 20MB
```

WAL 파일 확인:

```bash
adb shell run-as com.example.app ls -la databases/
# lab.db
# lab.db-shm
# lab.db-wal      <- WAL 활성 증거
```

---

## 📊 비교와 측정

### journal 모드별 특성

| 모드 | reader 동시성 | writer 동시성 | crash 안전성 | 보조 파일 | 추천 사용처 |
|------|--------------|--------------|------------|----------|-----------|
| DELETE (기본) | Yes | 1 (writer 시 reader block) | 높음 | `-journal` (트랜잭션 중) | 단순 read-only |
| TRUNCATE | Yes | 1 | 높음 | `-journal` | 일부 임베디드 |
| PERSIST | Yes | 1 | 높음 | `-journal` (재사용) | 디스크 wear 줄이기 |
| **WAL** | **Yes (writer와 동시)** | 1 | 높음 | `-wal`, `-shm` | **모바일/Room 기본** |
| MEMORY | Yes | 1 | 낮음 (전원 끊김 시 손실) | 없음 | 캐시·테스트 |
| OFF | Yes | 1 | 매우 낮음 | 없음 | 폐기성 데이터 |

### synchronous 레벨별 성능/안전성

| synchronous | fsync 횟수 | INSERT 1000건(ms, 대략) | 전원 끊김 시 |
|-------------|-----------|------------------------|------------|
| OFF | 0 | 5~10 | DB 손상 가능 |
| NORMAL | 체크포인트 시 | 30~80 | 마지막 트랜잭션 일부 손실 |
| FULL | 트랜잭션마다 | 200~500 | 손상 없음 |
| EXTRA | 트랜잭션 + 디렉토리 | 250~600 | 손상 없음 (가장 보수) |

(실제 수치는 기기/플래시에 따라 ±2배 변동)

---

## 🤔 트레이드오프

- **WAL의 비용:** 보조 파일 2개가 더 생기고, 체크포인트 타이밍에 잠깐의 스파이크가 있다. 백업할 때 `-wal`/`-shm`을 같이 복사하지 않으면 데이터 손실.
- **`synchronous=NORMAL`의 비용:** 전원이 갑자기 꺼지면 마지막 commit 일부가 사라질 수 있다. 일반 노트 앱은 OK, 금융 트랜잭션이라면 FULL 고려.
- **페이지 크기:** 4096이 거의 항상 정답. 8192/16384로 키우면 큰 BLOB에 유리하지만, 작은 row 위주면 캐시 효율이 떨어진다.
- **mmap_size:** mmap을 켜면 read가 빨라지지만 Android 32-bit 프로세스에서는 주소 공간 부족 위험. 일반적으로 모바일에서는 작게 유지(64MB 이하).
- **단일 파일의 운영 단순성 vs 분산 DB의 복원력:** SQLite는 그 자체로 복제·HA를 제공하지 않는다. local-first에서는 이게 정상 — 동기화 계층(Ch3, Ch4)이 그 역할.

---

## 📌 핵심 정리

1. SQLite는 **앱 프로세스에 링크되는 임베디드 ACID 엔진**이며, 모바일 표준이 된 이유는 zero-config + 단일 파일 + 라이브러리 형태이기 때문.
2. 모든 데이터는 **페이지(기본 4KB) 단위 B-Tree**로 저장되고, I/O 단위도 페이지다.
3. **WAL 모드**는 reader-writer 동시성과 빠른 commit을 제공하며 Room에서 기본 활성화된다. `-wal`, `-shm` 보조 파일을 동반.
4. **`synchronous=NORMAL` + WAL**이 모바일의 표준 sweet spot. fsync 비용과 안전성의 균형.
5. **트랜잭션 묶음**은 선택이 아니라 필수다. 1000번 단발 INSERT는 1000번 fsync로 100배 느려질 수 있다.
6. 페이지 캐시(`cache_size`), 페이지 크기, mmap, temp_store는 PRAGMA로 조정 가능한 **튜닝 다이얼**.

> 다음 장에서는 이 엔진 위에 올라간 Room의 추상화 계층을 본다. Room은 SQLite를 가리지 않고, **컴파일타임 SQL 검증**과 **반응형 쿼리**라는 두 가지 큰 가치를 더한다.

---

## 🤔 생각해볼 문제

**Q1.** WAL 모드에서 reader는 writer가 commit하지 않은 데이터를 보게 되는가?

> 💡 **해설**
> 보지 않는다. 각 reader는 시작 시점의 "end mark"(WAL 마지막 유효 프레임)를 캡처하고 그 이후 추가된 프레임은 무시한다. 즉 **snapshot isolation**이 자연스럽게 성립한다. writer가 새 프레임을 append해도 진행 중인 reader는 이전 스냅샷을 본다. 이 점이 다중 reader + 1 writer 동시성이 실제로 일관성 있게 동작하는 비밀이다.

**Q2.** `PRAGMA synchronous = OFF`로 설정하면 INSERT가 빨라지는데, 모바일 앱에서 이 옵션을 쓰면 안 되는 이유는?

> 💡 **해설**
> OFF는 `fsync`를 전혀 하지 않는다. 트랜잭션이 commit되어 보이지만 실제로는 OS 페이지 캐시에만 있고 디스크에 내려가지 않을 수 있다. 모바일 기기는 배터리 분리/강제 재부팅/OS 킬 등이 일상적이라, 이런 상황에서 **DB 파일 자체가 깨질 위험(corruption)** 이 있다. 단순히 마지막 트랜잭션을 잃는 게 아니라 **B-Tree 무결성**이 깨지면 앱이 다시 켜졌을 때 DB를 열 수도 없다. 모바일에서는 최소 NORMAL을 유지해야 한다.

**Q3.** SQLite는 클라이언트-서버 DB가 아닌데, 어떻게 "동시에 여러 프로세스가 같은 DB 파일을 연다"가 가능한가? Android에서 같은 앱 안의 여러 스레드는 어떤 메커니즘으로 충돌을 피하는가?

> 💡 **해설**
> SQLite는 OS 수준 파일 락(POSIX advisory lock, Windows LockFileEx)을 사용한다. 각 연결(connection)은 파일 락 상태 머신(UNLOCKED → SHARED → RESERVED → PENDING → EXCLUSIVE)을 통해 다른 연결과 협상한다. WAL 모드에서는 `-shm` 파일의 mmap된 영역을 통해 더 가벼운 동기화를 한다. Android에서 Room은 내부적으로 **connection pool**(reader 여러 개 + writer 1개)을 두어, 코루틴/스레드가 풀에서 연결을 빌려 쓴다. 같은 스레드라도 다른 connection을 잡을 수 있으므로 **트랜잭션은 connection 단위**임을 기억해야 한다(`withTransaction`이 이 점을 추상화). 다음 장에서 자세히.

---

<div align="center">

**[홈으로 🏠](../README.md)** | **[다음: Room — SQLite의 안드로이드 추상화 ➡️](./02-room-overview.md)**

</div>
