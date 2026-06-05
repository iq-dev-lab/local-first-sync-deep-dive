# 부분 동기화 — 구독 범위

---

## 🎯 핵심 질문

- 왜 sync 엔진에서 **"전체 데이터를 다 동기" 가 비현실적**인 경우가 많은가?
- **subscription scope** (방, 프로젝트, 폴더)는 어떤 단위로 잡는 것이 좋은가?
- ElectricSQL 의 **shape-based sync** 가 SQL 쿼리로 어떻게 sync 범위를 표현하는가?
- 사용자의 **권한이 변할 때** (프로젝트에서 제외, 폴더 공유 해제) sync 상태를 어떻게 정리하나?
- **다중 테넌트** 환경에서 데이터 격리와 sync 효율성을 어떻게 양립시키나?

---

## 🔍 왜 이게 존재하는가

기업 SaaS 의 데이터셋은 거대하다. 한 회사가 50,000 개의 프로젝트, 5,000,000 개의 task 를 가지고 있다고 가정해보자. 한 사용자가 그중 50개 프로젝트에 속해있다면 500만 행을 다 받을 이유가 없다. 받는다면:
- 모바일 SQLite 가 GB 단위가 됨
- 초기 sync 가 수십 분
- 권한 없는 데이터를 클라이언트가 볼 수 있음 (보안)

**부분 동기화 (partial sync, scoped sync)** 는 "내가 보는 것만 받는다" 를 sync 엔진 단에서 지원하는 메커니즘이다.

가장 단순한 형태는 권한 필터. `WHERE actor_id IN visible_actors`. 그러나:
- 사용자가 새 프로젝트에 추가됨 → 그 프로젝트의 모든 과거 데이터를 어떻게 받을까?
- 권한이 박탈됨 → 로컬에 남은 데이터를 어떻게 지울까?
- 같은 데이터를 여러 사용자가 다른 scope 로 보면 캐시 효율은?

ElectricSQL 의 "shapes", Replicache 의 "spaces"/"subscribe queries", PowerSync 의 "sync rules", Linear sync 의 "delta packets" 모두 이 문제에 대한 답이다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "권한 필터를 pull 쿼리에 끼우면 끝."**
`WHERE visible_to(user, row)` 한 줄로 보안은 되지만, 사용자가 새 프로젝트에 추가됐을 때 그 프로젝트의 lsn 이 사용자 cursor 보다 작아 영원히 안 가져온다. **scope 변화 시점 처리** 가 별도로 필요.

**오해 2: "scope = 사용자" 면 단순."**
한 사용자가 보는 데이터는 시간에 따라 변한다(프로젝트 가입/탈퇴, 공유 폴더). cursor 만으로는 "추가된 scope" 를 처리 못 한다.

**오해 3: "다중 테넌트는 DB schema 분리만 하면 된다."**
schema-per-tenant 는 sync 엔진과 잘 안 맞는다(connection 폭증, 통합 cursor 어려움). 더 일반적인 패턴은 `tenant_id` 컬럼으로 row-level 격리 + sync 엔진이 tenant 스코프 강제.

**오해 4: "subscription 은 클라이언트가 마음대로 선언."**
서버에서 권한 검증 안 하면 임의의 SQL 으로 남의 데이터 끌어올 수 있다. shape 는 항상 서버에서 권한 통과 검증 후 evaluate.

**오해 5: "권한 박탈 = 로컬 행 그냥 두기."**
민감 정보가 그대로 남는다. 명시적으로 "삭제 (revoke)" 신호를 보내야 한다.

---

## ✨ 올바른 이해와 사용

**Scope 설계의 단위 선택** :
- **자연 경계** : 채팅방, 프로젝트, 폴더, 도큐먼트 — 사용자 권한이 명확
- **시간 윈도우** : 최근 30일, 이번 분기 — 오래된 데이터는 on-demand
- **데이터 종류** : 메타데이터만 (목록) vs 본문 (열 때만)

**Shape-based sync (ElectricSQL)** :

```typescript
// 클라이언트가 선언
const shape = await db.electric.sync({
  table: 'tasks',
  where: 'project_id = $1',
  params: [currentProjectId],
  include: { comments: true }
});

// 서버는 이 shape 의 결과를 항상 클라이언트에 sync
// 행이 shape 에 들어오면 push, 나가면 explicit "out of scope" 메시지
```

서버 측 로직 :
- shape 등록 시 권한 검증 (사용자가 이 project_id 를 볼 수 있는가)
- shape 의 row set 변경 감지 (project_id 변경, INSERT, DELETE)
- 들어온 row → 새 데이터 sync
- 나간 row → "row left shape" 메시지 (클라이언트는 로컬 삭제)

**Replicache 의 mutator + subscribe** :

```typescript
// 클라이언트
const r = new Replicache({
  pullURL: '/api/replicache-pull',
  pushURL: '/api/replicache-push',
  schemaVersion: '1',
  mutators: { createTask, updateTask }
});

// subscribe: 현재 사용자가 볼 수 있는 task 만 reactive query
const tasks = useSubscribe(r, async tx => {
  return await tx.scan({ prefix: `proj/${projId}/task/` }).toArray();
});
```

key prefix 로 scope 를 표현하는 단순한 패턴. server pull 응답이 그 사용자의 모든 키-값을 incremental 로 줌.

**PowerSync 의 sync rules (YAML)** :

```yaml
bucket_definitions:
  user_projects:
    parameters: select id from projects where owner_id = request.user_id()
    data:
      - select * from projects where id = bucket.id
      - select * from tasks where project_id = bucket.id
      - select * from comments where task_id in (select id from tasks where project_id = bucket.id)
```

bucket = sync 단위. 사용자의 bucket 목록이 동적으로 결정되고 각 bucket 의 데이터가 sync 됨.

---

## 🔬 내부 동작 원리

**Subscription change 처리 흐름** :

```
[t=0]  사용자 U 가 프로젝트 P 에 속해있음
       sync state: { user_scopes: [P], cursor_P: 1000 }

[t=1]  서버에서 새 task in P (lsn=1050)
       → U 의 sync stream 에 task 전달
       cursor_P → 1050

[t=2]  관리자가 U 를 새 프로젝트 Q 에 추가
       서버: U 의 scope 변경 이벤트 발행
       → U 에게: "scope_added: Q, snapshot_lsn=2000"
       → U: 즉시 Q 의 snapshot (모든 행) 받아서 적용
       → U: cursor_Q = 2000 으로 시작

[t=3]  관리자가 U 를 P 에서 제외
       서버: "scope_removed: P, as_of_lsn=2100"
       → U: 로컬에서 project P 및 그 자식 행 모두 삭제
       → U: state 에서 P 제거
```

**Snapshot vs Stream** :
- 새로 scope 에 들어가면 처음에는 snapshot (현재 상태 전체)
- 그 후부터는 stream (cursor 기반 incremental)
- 두 단계 사이의 race 를 방지하려면 snapshot 에 LSN 을 표시하고 stream 은 그 LSN 이후만

```
GET /scope/Q/snapshot
  → { snapshot_lsn: 2000, data: [...] }

이후
GET /scope/Q/stream?cursor=2000
  → 2001 이후 변경들
```

**권한 박탈 시 삭제** :

```kotlin
suspend fun handleScopeRemoved(scopeId: String) {
    db.withTransaction {
        // 1. 해당 scope 의 모든 행 삭제 (cascade)
        db.execSQL("DELETE FROM tasks WHERE project_id = ?", arrayOf(scopeId))
        db.execSQL("DELETE FROM comments WHERE project_id = ?", arrayOf(scopeId))
        db.execSQL("DELETE FROM projects WHERE id = ?", arrayOf(scopeId))
        // 2. unsynced local mutation 도 폐기 또는 알림
        db.execSQL("DELETE FROM mutation_queue WHERE scope_id = ? AND state = 'pending'", arrayOf(scopeId))
        // 3. scope state 갱신
        db.metaDao().removeScope(scopeId)
    }
}
```

이 삭제는 tombstone 이 아니다 — 로컬에서만 지우고 서버엔 알리지 않는다 (서버는 이미 권한을 박탈했다는 사실을 안다).

**다중 테넌트 격리** :

```sql
-- 모든 sync 쿼리에 tenant 필터 강제 (RLS 권장)
ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON tasks
  USING (tenant_id = current_setting('app.current_tenant')::uuid);

-- change_log 도 tenant 별 partition
CREATE TABLE change_log (
  tenant_id UUID NOT NULL,
  lsn BIGSERIAL,
  ...
) PARTITION BY HASH (tenant_id);
```

각 sync session 시작 시 `SET app.current_tenant = ?` 으로 컨텍스트 설정. 실수로 tenant 누락된 쿼리가 다른 회사 데이터를 가져올 가능성 차단.

---

## 💻 실전 실험

shape-based sync 의 단순 구현 :

```typescript
// 서버: shape evaluator
type Shape = { table: string; where: string; params: any[] };

async function rowsInShape(shape: Shape, sinceLsn: number) {
  // 권한 검증: shape.where 가 현재 사용자에 허용된 형태인지
  validateShape(shape, currentUser);
  // shape 결과 + change_log 조인
  return db.query(`
    SELECT t.*, t.server_lsn
    FROM ${shape.table} t
    WHERE ${shape.where} AND t.server_lsn > $${shape.params.length + 1}
    ORDER BY t.server_lsn
    LIMIT 500
  `, [...shape.params, sinceLsn]);
}

// 클라이언트 측 shape life-cycle
class ShapeManager {
  private shapes = new Map<string, ShapeState>();

  async subscribe(shape: Shape): Promise<string> {
    const id = uuid();
    const snapshot = await api.shapeSnapshot(shape);
    await this.applySnapshot(snapshot);
    this.shapes.set(id, { shape, cursor: snapshot.lsn });
    return id;
  }

  async unsubscribe(id: string) {
    const s = this.shapes.get(id);
    if (!s) return;
    // 다른 shape 에 속하지 않는 행만 삭제
    await this.gcRowsOnlyInShape(s.shape);
    this.shapes.delete(id);
  }

  async tick() {
    for (const [id, s] of this.shapes) {
      const changes = await api.shapeStream(s.shape, s.cursor);
      await this.applyChanges(changes);
      s.cursor = changes.nextCursor;
    }
  }
}
```

**참조 카운팅으로 GC** :

```kotlin
// 한 행이 여러 shape 에 속할 수 있을 때
// row_id 별로 "이 행이 속한 shape 수" 를 관리
@Entity(tableName = "row_shape_ref")
data class RowShapeRef(
    @PrimaryKey(autoGenerate = true) val pk: Long,
    val tableName: String,
    val rowId: String,
    val shapeId: String
)

// shape 해제 시
suspend fun unsubscribe(shapeId: String) {
    db.withTransaction {
        val refs = db.refDao().findByShape(shapeId)
        db.refDao().deleteByShape(shapeId)
        for (r in refs) {
            val remaining = db.refDao().countForRow(r.tableName, r.rowId)
            if (remaining == 0) {
                db.execSQL("DELETE FROM ${r.tableName} WHERE id = ?", arrayOf(r.rowId))
            }
        }
    }
}
```

---

## 📊 비교와 측정

| 패턴 | 표현력 | 구현 복잡도 | 캐시 효율 | 적용 예 |
|------|-------|---------|---------|--------|
| 전체 sync | N/A | 가장 단순 | N/A | 작은 단일 사용자 앱 |
| Key prefix subscribe | 낮음 | 단순 | 좋음 | Replicache |
| Shape (SQL where) | 높음 | 중간 | 보통 | ElectricSQL |
| Bucket rules (YAML) | 중간 | 중간 | 좋음 | PowerSync |
| Delta packets | 매우 높음 | 어려움 | 매우 좋음 | Linear (proprietary) |

측정 :
- **bytes per user per day** : scope 가 잘 잡혔는지 가늠
- **initial sync time** : 처음 앱 열고 사용 가능까지
- **scope churn rate** : 시간당 subscribe/unsubscribe 빈도 (UX 이슈일 수 있음)
- **cross-scope row count** : 여러 shape 에 동시 속한 행 비율

---

## 🤔 트레이드오프

**Scope 세분화 ↔ 캐시 재사용** : 사용자별 scope 가 좁으면 데이터 양은 적지만 같은 행을 여러 사용자가 따로 받아 서버 cache hit 률 낮음. 넓은 scope (예: 팀 단위) 는 cache 재사용 좋지만 사용자가 보지 않는 데이터까지 전송.

**Snapshot 비용 ↔ Stream 단순성** : Scope 가 자주 변하면 snapshot 자주 받음 → 비싸다. Scope 가 안정적이면 snapshot 거의 안 받고 stream 만 쭉 흐름.

**클라이언트 선언 ↔ 서버 강제** : 클라이언트가 shape 를 자유롭게 선언하면 유연하지만 검증 부담. 서버가 미리 정의된 bucket 목록을 강제하면 단순하지만 새 view 마다 백엔드 변경 필요.

**Eventual scope sync ↔ Strong scope** : 권한 박탈이 즉시 모든 기기에서 반영돼야 하나? 보안 민감이면 push 우선, 일반적으론 eventual 도 허용.

---

## 📌 핵심 정리

- 거대한 데이터셋에서는 "내 것만" 동기화하는 **subscription scope** 가 필수.
- scope 는 자연 경계(방, 프로젝트), 시간 윈도우, 데이터 종류 등의 단위로 잡고, **서버에서 권한 검증** 후 evaluate.
- 새 scope 진입 = snapshot (LSN 표시) + 이후 stream. scope 박탈 = explicit delete signal + local 정리.
- 같은 행이 여러 scope 에 걸칠 수 있으면 **참조 카운트** 로 GC.
- 다중 테넌트 환경에선 RLS + tenant 별 partition 으로 격리, sync session 마다 tenant context 강제.

---

## 🤔 생각해볼 문제

**Q1.** Trello 같은 칸반 앱에서 사용자가 평균 20개 보드에 접근한다. "내 보드들" 만 sync 하는 가장 단순한 설계는? 사용자가 새 보드에 초대됐을 때 무엇이 일어나는가?

> 💡 **해설**
> shape: `WHERE board_id IN (user_visible_board_ids)`. 클라이언트는 자신이 속한 board id 목록을 알아야 한다 (이 목록 자체도 sync 대상 — 사용자별 boards membership 테이블).
> 초대 이벤트: (1) membership 테이블에 새 행 INSERT → sync 로 클라이언트 전달 (이건 user-scoped scope 라 항상 sync). (2) 클라이언트가 이 변경을 감지하고 `boards/${newId}` snapshot 요청. (3) snapshot 받아 적용. (4) 이후 그 board 의 stream 도 자동 구독.
> 핵심: membership 자체가 "메타 scope" 로 항상 sync 되고, 그 결과에 따라 data scope 가 동적으로 추가/제거. 두 계층 (membership stream + per-board stream) 으로 깔끔하게 분리.

**Q2.** 한 사용자의 권한이 박탈되는 순간, 이미 그 기기는 오프라인이다. 다음 온라인 복귀까지 그 사용자는 로컬에 남아있는 민감 데이터를 계속 볼 수 있다. 어떻게 완화할 수 있나?

> 💡 **해설**
> 완전 차단은 불가능 (오프라인 + local DB 가 있는 한). 완화책:
> (a) **즉시 push notification** (silent FCM/APNs): "scope 박탈, 앱 시작 시 sync 강제" 메시지를 OS 레벨로 전달. 기기가 잠시라도 깨면 받음.
> (b) **로컬 데이터 암호화 키 회수**: 민감 scope 의 데이터를 별도 키로 암호화하고, 권한 박탈 시 키 회수 요청을 sync 보낼 때 같이 처리. 키 없이는 로컬 데이터 복호화 불가.
> (c) **TTL on cached data**: 클라이언트가 일정 시간(예: 24h) 안에 서버 검증을 받지 못한 민감 scope 는 자동 로컬 삭제.
> (d) **사용자 단위 wipe**: 관리자가 "remote wipe" 트리거 → 다음 sync 시 MDM-style 전체 로컬 데이터 제거.
> 보안 요구 수준에 따라 (a)+(c) 가 일반적, 엔터프라이즈는 (b)+(d) 추가.

**Q3.** ElectricSQL 의 shape 가 `WHERE assignee_id = $user_id` 같이 사용자별 동적이라면, 한 task 의 assignee 가 바뀔 때 — A 의 shape 에서는 빠지고 B 의 shape 에 들어가야 한다. 서버는 어떻게 이를 감지하고 push 하나?

<!-- continued -->

> 💡 **해설**
> 서버는 shape 의 row membership 을 실시간으로 추적해야 한다. 두 가지 접근:
> (1) **change-driven**: 변경(UPDATE)이 발생할 때 변경 전/후 row 가 각 shape predicate 를 만족하는지 평가. 만족 → "row entered shape", 미만족 → "row left shape" 이벤트 생성. ElectricSQL 의 shape replay 알고리즘이 이런 방식. 단점: 모든 shape 에 대해 평가해야 하므로 active shape 수가 많으면 비싸다.
> (2) **per-shape materialized view**: 각 shape 를 materialized view 로 만들고 incremental view maintenance (IVM) 로 자동 추적. Materialize, RisingWave, Differential Dataflow 가 이를 한다. 표현력 강력하지만 인프라 무거움.
> 실무에서는 보통 (1) + caching. shape 가 사용자 단위로 많다면 shape 그룹화(같은 predicate template 묶기)로 평가 비용 감소. 더 단순하게는 "shape 의 predicate column 이 변경되면 shape 재평가" 트리거만으로도 대부분 커버.

---

<div align="center">

**[⬅️ 이전: 전송 계층](./05-transport-batch-delta-realtime.md)** | **[홈으로 🏠](../README.md)**

</div>
