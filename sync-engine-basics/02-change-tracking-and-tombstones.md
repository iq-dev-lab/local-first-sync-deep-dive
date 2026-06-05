# 변경 추적과 tombstone — 삭제를 잃지 않기

---

## 🎯 핵심 질문

- 왜 **DELETE 는 단순히 행을 지우면 안 되는가**? 다른 기기 입장에서 어떻게 보이는가?
- **tombstone** 의 구조는 어떻게 생겼고, soft delete 와 어떻게 다른가?
- Tombstone 은 영원히 남겨두어야 하는가? **GC(garbage collection)** 는 언제 안전한가?
- "지웠다가 다시 만든다" (undelete / 부활) 충돌을 어떻게 다루는가?
- INSERT/UPDATE 추적과 DELETE 추적은 왜 비대칭적으로 다뤄야 하는가?

---

## 🔍 왜 이게 존재하는가

INSERT 와 UPDATE 는 추적하기 쉽다. 행이 존재하니까. `updated_at` 을 갱신하고 cursor 보다 큰 행을 보내면 끝. 그런데 DELETE 는 다르다. 행을 물리적으로 지우는 순간 **그것이 존재했다는 증거조차 사라진다**.

기기 A 에서 todo 를 삭제했다고 하자. A 의 로컬 DB 에서 행이 사라진다. 서버에서도 사라진다. 30분 뒤 기기 B 가 온라인이 되어 pull 한다. 서버는 "lsn > B의 cursor 인 변경이 없다" 라고 답한다. 왜? 행이 없으니까. B 의 화면에는 그 todo 가 그대로 남아있다. 영원히.

이게 분산 삭제의 본질적 어려움이다. **삭제는 사건(event)이지 상태(state)가 아니다.** 사건을 다른 기기에 전파하려면 사건의 흔적, 즉 **tombstone (묘비)** 을 남겨야 한다.

CRDT 이론에서도 이건 핵심 주제다. OR-Set (Observed-Remove Set), LWW-Element-Set 등이 모두 "remove 한 element 의 id 를 기억" 해야 add 가 다시 와도 무시할 수 있다. Cassandra 의 tombstone, Riak 의 tombstone, ElectricSQL/PowerSync 의 deleted_at — 이름은 달라도 같은 개념이다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "soft delete = is_deleted = true. 끝."**
이건 절반만 맞다. `is_deleted` 컬럼만 추가하고 `updated_at` 을 갱신하지 않으면 incremental sync 가 그 변경을 못 잡는다. 또 `is_deleted=true` 행이 무한정 쌓이면 query 가 느려지고 인덱스가 커진다.

**오해 2: "tombstone 은 30일 뒤 자동 삭제해도 안전하다."**
일부 환경에서는 안전하지 않다. 한 사용자가 폰을 60일 동안 비행기 모드로 둔다고 가정해보자. 30일 차에 tombstone 이 GC 되면, 그 사용자가 60일 뒤 온라인이 되었을 때 (1) 그 행을 받지 못해 끝까지 살아있는 상태로 들고 있거나 (2) 더 나쁘게는 그 사용자의 로컬 변경이 다시 INSERT 로 서버에 올라가 "삭제됐던 게 부활" 하는 좀비 데이터가 생긴다. GC 주기는 **최대 오프라인 기간 + 안전 마진** 이상이어야 한다.

**오해 3: "DELETE 와 UPDATE 가 같은 행에 동시에 일어나면 그냥 DELETE 가 이긴다."**
이건 정책 결정이지 자명한 진실이 아니다. 사용자 A 가 메모를 "중요!" 로 편집하는 동안 B 가 그 메모를 삭제했다. LWW(Last-Writer-Wins)로 단순화하면 timestamp 가 큰 쪽이 이긴다. 그러나 일부 앱(예: 메모/문서)에서는 "edit beats delete" — 누군가가 작업 중인 것은 안 지운다 — 정책이 사용자 경험상 더 적절하다.

**오해 4: "Cascade delete 도 tombstone 으로 잘 동작한다."**
프로젝트를 삭제하면 그 안의 task 100개도 삭제된다. cascade 가 server 측에서만 일어나면 클라이언트는 100개의 task tombstone 을 못 받는다(프로젝트 tombstone 1개만 받음). 명시적으로 모든 자식 행에 대한 tombstone 을 change log 에 기록해야 한다.

---

## ✨ 올바른 이해와 사용

기본 패턴:

```sql
CREATE TABLE todos (
  id            UUID PRIMARY KEY,
  title         TEXT NOT NULL,
  done          BOOLEAN NOT NULL DEFAULT false,
  -- sync metadata
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  deleted_at    TIMESTAMPTZ,                   -- NULL = alive
  server_lsn    BIGINT NOT NULL                -- assigned on commit
);

CREATE INDEX ON todos (server_lsn);
CREATE INDEX ON todos (deleted_at) WHERE deleted_at IS NOT NULL;
```

**핵심 규칙**:
1. 사용자가 본 "삭제됨" 화면은 `deleted_at IS NOT NULL` 인 행을 숨겨서 만든다.
2. Sync 쿼리는 deleted_at 여부와 상관없이 `WHERE server_lsn > $cursor` 로 모두 가져온다.
3. 클라이언트는 tombstone 을 받으면 로컬 DB 에서 `deleted_at` 을 설정(또는 행 제거 후 별도 tombstone 테이블에 기록).

Soft delete vs Hard delete + tombstone table 두 가지 패턴이 있다:

```sql
-- 패턴 A: in-place tombstone (메인 테이블에 deleted_at)
-- 장점: 단순, 부활/복원 쉬움
-- 단점: 삭제된 행도 인덱스/disk 차지

-- 패턴 B: 별도 tombstone 테이블
CREATE TABLE tombstones (
  table_name  TEXT NOT NULL,
  row_id      UUID NOT NULL,
  deleted_at  TIMESTAMPTZ NOT NULL,
  server_lsn  BIGINT NOT NULL,
  PRIMARY KEY (table_name, row_id)
);
-- 장점: 메인 테이블은 깨끗, GC 단순
-- 단점: 복원 시 데이터가 없으므로 cascade-undelete 불가
```

대부분의 sync 엔진(ElectricSQL, PowerSync)은 패턴 A 를 선호한다. 일정 기간 뒤 vacuum job 으로 hard delete 한다.

---

## 🔬 내부 동작 원리

**삭제의 라이프사이클**:

```
[기기 A]                  [Server]                  [기기 B (offline)]
  DELETE                  
  ↓
  로컬: deleted_at=NOW    
  push                    
  ───────────────────▶    UPDATE deleted_at=NOW
                          lsn = 12345
                          change_log += {op: delete, ...}
                          
                                                    (B 가 30분 뒤 online)
                          ◀───── pull cursor=12000 ─
                          ──── changes [lsn:12345] ─▶  로컬 적용
                                                       deleted_at=NOW
                                                       UI: 행 사라짐
```

**GC (tombstone collection)**:

```sql
-- 모든 활성 클라이언트의 최소 cursor 를 추적
SELECT MIN(last_acked_lsn) FROM client_sessions
WHERE last_seen_at > NOW() - INTERVAL '90 days';

-- 그보다 작은 lsn 의 tombstone 은 안전하게 hard delete
DELETE FROM todos
WHERE deleted_at IS NOT NULL
  AND server_lsn < $safe_horizon_lsn
  AND deleted_at < NOW() - INTERVAL '90 days';
```

90일 이상 안 들어온 기기는 어차피 catch-up 이 아니라 full re-sync 해야 한다고 가정한다. 클라이언트는 "내 cursor 가 너무 오래됐다(410 Gone)" 응답을 받으면 local DB 를 비우고 처음부터 받는다.

**부활 (undelete) 충돌**:

같은 행에 대해
- 기기 A: `deleted_at = T1`
- 기기 B: `title = "edited", updated_at = T2 > T1`

가 동시에 도착했다고 하자. LWW 라면 컬럼별 timestamp 가 답이다:
- `deleted_at` 의 timestamp T1
- `title` 의 timestamp T2 > T1

→ 컬럼별 LWW (per-column LWW register CRDT) 라면 title="edited" 이 살고 deleted_at 도 살아있어 결과적으로 "수정된 채로 삭제됨" 이 된다. 이게 이상하면 정책으로 "edit 의 timestamp 가 delete 보다 크면 부활" 을 명시해야 한다:

```sql
UPDATE todos
SET title = 'edited',
    updated_at = T2,
    deleted_at = CASE WHEN deleted_at < T2 THEN NULL ELSE deleted_at END
WHERE id = ?;
```

ElectricSQL 은 더 정교한 CRDT 로 처리하지만, 작은 앱은 위 정도 명시적 정책으로 충분하다.

---

## 💻 실전 실험

클라이언트 측 변경 적용 (Kotlin):

```kotlin
suspend fun applyServerChange(c: ServerChange) {
    db.withTransaction {
        when (c.op) {
            "insert", "update" -> {
                // upsert; deleted_at 도 함께 갱신 (부활 가능)
                db.execSQL("""
                    INSERT INTO todos (id, title, done, updated_at, deleted_at, server_lsn)
                    VALUES (?, ?, ?, ?, ?, ?)
                    ON CONFLICT(id) DO UPDATE SET
                        title = excluded.title,
                        done = excluded.done,
                        updated_at = excluded.updated_at,
                        deleted_at = excluded.deleted_at,
                        server_lsn = excluded.server_lsn
                    WHERE excluded.server_lsn > todos.server_lsn
                """.trimIndent(), arrayOf(c.id, c.title, c.done, c.updatedAt, c.deletedAt, c.lsn))
            }
            "delete" -> {
                db.execSQL("""
                    UPDATE todos SET deleted_at = ?, server_lsn = ?
                    WHERE id = ? AND server_lsn < ?
                """.trimIndent(), arrayOf(c.deletedAt, c.lsn, c.id, c.lsn))
            }
        }
    }
}
```

화면 쿼리에서는 항상 필터링:

```kotlin
@Query("SELECT * FROM todos WHERE deleted_at IS NULL ORDER BY updated_at DESC")
fun observeAlive(): Flow<List<Todo>>
```

서버 측 cascade tombstone (TypeScript / Drizzle 예시):

```typescript
async function deleteProject(projectId: string, userId: string) {
  await db.transaction(async (tx) => {
    const now = new Date();
    const lsn = await tx.execute(sql`SELECT nextval('change_lsn')`);

    // 1. 프로젝트 자체
    await tx.update(projects)
      .set({ deletedAt: now, serverLsn: lsn })
      .where(eq(projects.id, projectId));

    // 2. 모든 자식 task 도 tombstone (cascade 를 명시적으로)
    await tx.update(tasks)
      .set({ deletedAt: now, serverLsn: lsn })
      .where(and(eq(tasks.projectId, projectId), isNull(tasks.deletedAt)));

    // 3. change_log 에는 각 행마다 한 줄씩
    // (트리거로 자동화하거나 수동 INSERT)
  });
}
```

---

## 📊 비교와 측정

| 방식 | tombstone 크기 | GC 복잡도 | 부활 지원 | 적용 예 |
|------|---------------|----------|----------|--------|
| Hard delete (no tombstone) | 0 | 불필요 | 불가능 | 단방향 sync, 비분산 |
| Soft delete (deleted_at) | 행 전체 | 보통 | 쉬움 | 대부분의 sync 엔진 |
| Tombstone table (id only) | 작음 (~50B) | 단순 | 데이터 없음 | Cassandra, Riak |
| OR-Set (CRDT) | 추가 metadata | 어려움 | 의미적으로 깔끔 | 협업 텍스트 |

측정해야 할 것:
- **tombstone ratio** : 활성 행 대비 tombstone 비율. 30% 이상이면 GC 정책 점검.
- **delete propagation latency** : 한 기기에서 삭제 → 모든 활성 기기에서 사라지기까지.
- **resurrected rows count** : GC 이후 다시 INSERT 된 행. 0 이어야 정상.

---

## 🤔 트레이드오프

**tombstone 보존 기간 ↔ storage 비용** : 길수록 오프라인 기기 호환성 좋고, 짧을수록 storage 절약. 일반적으로 30~180일.

**컬럼 단위 추적 ↔ 행 단위 추적** : 행 단위(LWW row)는 단순하지만 충돌 시 한쪽 변경을 통째로 버린다. 컬럼 단위(per-column LWW)는 더 합리적인 병합이 가능하지만 metadata 가 컬럼 수만큼 늘어난다.

**즉시 hard delete (GDPR) ↔ tombstone 일관성** : 사용자가 "내 데이터 즉시 삭제" 를 요청하면 tombstone 도 빨리 GC 해야 한다. 그러나 그러면 일부 오프라인 기기는 그 데이터를 끝까지 들고 있을 수 있다. → 별도의 GDPR-delete 채널로 "강제 erase" 명령을 보내고 클라이언트가 다음 동기 시 그 ID 의 모든 흔적을 지우게 한다.

---

## 📌 핵심 정리

- DELETE 를 단순 물리 삭제로 처리하면 다른 기기는 영원히 그 행을 들고 있게 된다.
- **tombstone (deleted_at / is_deleted + lsn)** 은 삭제를 변경 로그에 실어 전파하기 위한 필수 장치다.
- GC 주기는 **최대 오프라인 허용 기간 ≤ tombstone TTL** 이어야 좀비 데이터를 막을 수 있다.
- 부활(undelete) 충돌은 컬럼별 timestamp + 명시적 정책(edit beats delete vs delete wins)으로 해결.
- Cascade 삭제는 부모-자식 모든 행에 tombstone 을 명시적으로 만들어야 클라이언트가 알 수 있다.

---

## 🤔 생각해볼 문제

**Q1.** GDPR "right to be forgotten" 요청을 받았다. 사용자 데이터 100개 행을 즉시 hard delete 했다. 그런데 다른 사용자의 댓글에 그 사용자의 user_id 가 FK 로 박혀있다. tombstone 패러다임에서 이걸 어떻게 다뤄야 하나?

> 💡 **해설**
> 두 단계로 나눈다. (1) 즉시 anonymize: user_id 는 유지하되 displayName/email/avatar 같은 PII 필드를 NULL 로 교체하고 `updated_at` 을 갱신해 sync 로 전파한다. 이러면 모든 기기가 그 사용자의 흔적을 "탈식별화" 된 상태로 받는다. (2) FK 무결성을 위해 user row 자체는 "anonymous user" placeholder 로 남기거나, 댓글 같은 owned 행을 cascade-anonymize 한다. tombstone 의 영구 삭제(hard delete) 는 강제 erase 메시지를 별도로 보내고 (3) 일정 기간 후 GC. PII 와 sync identity 를 분리하는 데이터 모델링이 GDPR 친화적이다.

**Q2.** 메모 앱에서 사용자가 메모를 휴지통에 버린다. 30일 뒤 자동 영구 삭제다. 이 "휴지통" 을 tombstone 으로 구현하면 어떤 문제가 생기나?

> 💡 **해설**
> 휴지통 = `deleted_at IS NOT NULL` 로 모델링하면 두 가지 문제. (1) 휴지통 화면에서는 이 행들을 **보여줘야** 한다 — sync 시 클라이언트가 자동으로 UI 에서 숨기면 안 된다. → 데이터 모델에는 `trashed_at` (사용자 의도 + UI 노출) 과 진짜 sync tombstone 의 `deleted_at` 을 분리. (2) 30일 뒤 영구 삭제는 진짜 hard delete + tombstone 으로 전환되어야 하는데, 휴지통이 "복원 가능 상태" 이므로 그동안의 sync 는 정상 행으로 다뤄야 한다. 정답: `state ENUM('active', 'trashed', 'deleted')` + `trashed_at` + `deleted_at` 분리, sync 는 state 변화를 그대로 전파, GC 는 `deleted_at` 만 본다.

**Q3.** 한 클라이언트가 4개월 동안 오프라인이었다. 다시 연결되어 cursor=100 으로 pull 했는데 서버는 이미 그동안의 tombstone 을 GC 했다(safe horizon = 90일). 어떻게 대응해야 하는가?

> 💡 **해설**
> 서버는 클라이언트의 cursor 가 safe horizon 보다 작은 것을 감지하면 **410 Gone (또는 비슷한 에러)** 를 반환한다. 클라이언트는 이를 받으면 (1) 로컬의 모든 sync 대상 데이터를 비우고 (2) cursor 를 0 으로 재설정한 뒤 (3) full snapshot 을 받는다. 단, 그동안 클라이언트가 만든 unsynced local mutation 은 보존해서 full snapshot 적용 후 push 한다 — 그래야 4개월간 작성한 로컬 변경이 살아남는다. UX 측면에서 "처음 다시 가져오는 중…" 안내가 필요할 수 있고, snapshot 이 크면 페이지 단위로 받아 점진적으로 보여준다. ElectricSQL 의 "rewind" 와 비슷한 패턴이다.

---

<div align="center">

**[⬅️ 이전: 동기화 모델](./01-sync-models.md)** | **[다음: 멱등성 ➡️](./03-idempotency.md)**

</div>
