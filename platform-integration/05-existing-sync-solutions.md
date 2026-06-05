# 기존 동기 솔루션 — PowerSync · ElectricSQL · Replicache

## 🎯 핵심 질문

> **앞 장들에서 다룬 outbox, CRDT, sync 서버, ACL을 직접 만들 것인가, 아니면 PowerSync/ElectricSQL/Replicache 같은 기성 솔루션을 채택할 것인가? 각 솔루션이 어떤 모델을 채택했고 어디까지 책임지는지 알아야 결정할 수 있다.**

"local-first sync 라이브러리"라고 묶이지만 각 제품의 철학과 모델은 다르다. PowerSync는 SQLite를 양쪽에 두고 차이를 sync, ElectricSQL은 shape 기반 부분 복제, Replicache는 mutator/pull 모델로 서버 형식에 거의 무관. Firebase Realtime이나 Supabase Realtime도 비교 대상이다. 이 장은 비교 + 의사결정 프레임이다.

## 🔍 왜 이게 존재하는가

### 직접 만들기의 비용

앞 장들을 그대로 구현하면:
- CRDT 라이브러리 통합 (Yjs, Automerge): ~1~2주
- Outbox + WorkManager/Service Worker: ~2주
- WebSocket 서버 + Kafka 백본: ~3주
- ACL + 권한 회수: ~2~3주
- 모니터링, 재연결, 디버깅 도구: ~2주
- **총 2~3개월** + 운영 부담

### 기성 솔루션이 가져다 주는 것

- 검증된 sync 프로토콜
- 클라이언트 라이브러리 (TypeScript, Kotlin, Swift)
- 서버 컴포넌트 (Cloud 또는 self-host)
- 충돌 해소 정책
- 권한 모델 (제품마다 다름)

대가: lock-in, 모델 제약, 가격.

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "Firebase Realtime이면 local-first가 끝난다"

Firebase Realtime DB / Firestore는 **온라인 우선**이다. 오프라인 캐시는 있지만 본질은 서버 변경을 streaming. 충돌은 last-write-wins 기본. 진정한 CRDT 머지나 복잡한 데이터 모델엔 부적합.

### 오해 2: "Supabase Realtime은 Postgres + Realtime이면 끝 아닌가"

Supabase Realtime은 **Postgres logical replication을 클라이언트에 broadcast**하는 것이지 sync 엔진이 아니다. 클라이언트 → 서버 쓰기는 별도 REST/RPC. 오프라인 큐, 충돌 해소, 부분 복제는 직접 구현.

### 오해 3: "ElectricSQL은 Postgres만 있으면 자동 작동"

ElectricSQL은 Electric 서버 (Elixir, 자체 컴포넌트)를 띄워야 한다. Postgres에 logical replication slot 추가, shape 정의, 클라이언트 SDK 연동. 셋업이 가볍지 않다.

### 오해 4: "Replicache는 CRDT를 쓴다"

Replicache는 CRDT를 쓰지 않는다. **client-side mutator (낙관적 실행) + server-side mutator (권위 있는 실행) + pull endpoint (현재 상태 snapshot)** 모델이다. 충돌은 server mutator의 결정이 final.

### 오해 5: "PowerSync는 풀스택 솔루션이다"

PowerSync는 **client → server (write)**를 자동화하지 않는다. write는 직접 백엔드 API로 보내고, PowerSync는 **server → client (read sync)**만 책임진다. 양방향이 자동인 줄 알고 도입하면 절반만 작동한다.

## ✨ 올바른 이해와 사용

### PowerSync 모델

```
[Client SQLite] ←─ sync rules ─ [PowerSync Service] ←─ logical replication ─ [Postgres]
       │
       └─ write ─→ [Your API] ─→ [Postgres]
```

- 클라이언트가 SQLite를 가짐 (모바일/웹 모두)
- PowerSync 서비스가 Postgres의 변경을 sync rules에 따라 클라이언트에게 streaming
- Sync rules: SQL-like DSL로 "이 사용자에게 이 행들" 정의
- **Watched queries**: 클라이언트 SQL 결과가 데이터 변경에 자동 반응 (Compose/React state)
- Write는 직접 API로 (PowerSync가 outbox 큐는 제공, 전송 정책은 개발자 책임)

```typescript
// Sync rules 예시 (YAML)
bucket_definitions:
  user_docs:
    parameters: select request.user_id() as user_id
    data:
      - select * from documents where owner_id = bucket.user_id
      - select * from documents where id in (
          select document_id from doc_acl where user_id = bucket.user_id
        )
```

```typescript
// 클라이언트
const docs = useQuery('SELECT * FROM documents WHERE updated_at > ?', [yesterday]);
// → 자동 reactive
```

### ElectricSQL 모델

```
[Client SQLite] ←─ shape sync ─ [Electric Server (Elixir)] ←─ logical replication ─ [Postgres]
       │
       └─ write (CRDT op) ─→ Electric Server ─→ Postgres
```

- Postgres가 진실의 원본
- **Shape**: 클라이언트가 관심 있는 데이터의 부분집합 정의 (`shape = { table: 'issues', where: 'assigned_to = $user' }`)
- Electric이 shape 변경을 streaming
- **Postgres LRS** (logical replication stream) 활용
- 충돌 해소는 자체 CRDT 적용 (자동 변환된 schema)

```typescript
// 클라이언트 (TypeScript)
const { db } = await electrify(conn, schema, config);
const shape = await db.issues.sync({ where: { assigned_to: userId } });
await shape.synced;  // 초기 sync 완료 대기

const issues = await db.issues.findMany({ where: { status: 'open' } });
```

### Replicache 모델

```
[Client IndexedDB] ─ push (mutations) → [Your push endpoint] ─→ [Your DB]
       │              ↑                                              │
       │              └── pull (snapshot diff) ─ [Your pull endpoint]┘
       └─ optimistic mutator (client-side)
```

- **Mutator**: 클라이언트와 서버 양쪽에서 같은 함수를 실행
- 클라이언트는 즉시 낙관적 실행 (UI 반응)
- 서버는 push로 받은 mutations를 권위 있는 순서로 실행
- 클라이언트는 주기적으로 pull → 자신의 cookie 이후 변경을 받아 로컬에 반영
- **서버 형식 자유**: Postgres, DynamoDB, 그 무엇이든

```typescript
// 클라이언트 mutator
const rep = new Replicache({
  pushURL: '/api/push',
  pullURL: '/api/pull',
  mutators: {
    async createTodo(tx, { id, title }) {
      await tx.set(`todo/${id}`, { id, title, done: false });
    }
  }
});

await rep.mutate.createTodo({ id: 't1', title: 'hi' });
// 즉시 UI 반영, 백그라운드로 /api/push 호출
```

```typescript
// 서버 push 핸들러 (개발자 작성)
app.post('/api/push', async (req, res) => {
  for (const m of req.body.mutations) {
    if (m.name === 'createTodo') {
      await db.query('INSERT INTO todos ...');
    }
  }
});
```

## 🔬 내부 동작 원리

### 비교: 충돌 모델

```
PowerSync:    서버(Postgres)의 결정이 final. 클라이언트는 read-only sync.
              write는 별도 API로 보내고 conflict는 서버에서 해결.

ElectricSQL:  CRDT를 schema에 자동 매핑. 행 단위 last-write-wins, 또는 일부 자료형에 OR-set.
              Postgres에 commit된 순간이 진실.

Replicache:   클라이언트 낙관적 실행 + 서버 권위 재실행.
              서버가 다른 순서로 실행하면 클라이언트가 다음 pull에서 정정.
              충돌 해소 = 서버 mutator의 로직.

Yjs/Automerge: CRDT 자체가 머지를 보장. 서버는 단순 relay.
              (Y-Sweet, automerge-repo 같은 동반 서버 사용)
```

### 부분 복제 (partial sync)

이게 가장 큰 차이다.

- **PowerSync**: bucket = "동기화 단위". 사용자가 속한 bucket의 모든 데이터를 받음. bucket 정의가 SQL-like.
- **ElectricSQL**: shape = 클라이언트가 명시적으로 sync 시작. `db.table.sync({ where })`.
- **Replicache**: pull endpoint가 cookie를 받고 그 사용자에게 보여줄 모든 데이터의 diff 반환. 개발자가 endpoint 안에서 권한 + 필터 직접 작성.
- **Firebase Firestore**: 쿼리별 listener. listener를 detach하면 sync 중단.
- **Supabase Realtime**: postgres_changes filter (`eq.user_id.123`).

### 클라이언트 저장

| 솔루션 | 저장 | 모바일 | 웹 |
|------|------|------|---|
| PowerSync | SQLite | ✅ (Android, iOS, RN, Flutter) | ✅ (WASM SQLite) |
| ElectricSQL | SQLite | ✅ (RN, Capacitor) | ✅ (WASM SQLite) |
| Replicache | IndexedDB | ⚠️ (React Native 별도 어댑터) | ✅ |
| Yjs | 메모리 + 영속 어댑터 | ⚠️ | ✅ |
| Firestore | proprietary cache | ✅ | ✅ |
| Supabase Realtime | 없음 (client-side cache 직접 구현) | ✅ | ✅ |

## 💻 실전 실험

### PowerSync 셋업 (간단 예)

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
    command: postgres -c wal_level=logical

  powersync:
    image: journeyapps/powersync-service:latest
    environment:
      POWERSYNC_CONFIG_PATH: /config/config.yaml
    volumes:
      - ./powersync-config.yaml:/config/config.yaml
    ports: ["8080:8080"]
```

```yaml
# powersync-config.yaml
replication:
  connections:
    - type: postgresql
      uri: postgresql://postgres:secret@postgres/app

sync_rules:
  bucket_definitions:
    by_user:
      parameters: select request.user_id() as user_id
      data:
        - select * from documents where owner_id = bucket.user_id
```

```kotlin
// Android
val powersync = PowerSyncBuilder.from(this)
    .url("http://10.0.2.2:8080")
    .credentials { fetchUserToken() }
    .build()

powersync.watch("SELECT * FROM documents WHERE updated_at > ?", listOf(yesterday))
    .collect { docs -> render(docs) }
```

### Replicache mutator 예제

```typescript
// shared/mutators.ts (클라/서버 공유)
export const mutators = {
  async incrementCounter(tx: WriteTransaction, { id, delta }) {
    const cur = (await tx.get(`counter/${id}`)) as number ?? 0;
    await tx.set(`counter/${id}`, cur + delta);
  }
};

// server.ts
app.post('/api/push', async (req, res) => {
  await db.tx(async (t) => {
    const tx = new ServerTransaction(t, req.body.clientID);
    for (const m of req.body.mutations) {
      if (m.id <= await tx.lastMutationId()) continue;  // idempotent
      await mutators[m.name](tx, m.args);
      await tx.setLastMutationId(m.id);
    }
  });
  res.json({});
});
```

## 📊 비교와 측정

| 항목 | PowerSync | ElectricSQL | Replicache | Yjs (+server) | Firebase | Supabase RT |
|------|----------|------------|-----------|---------------|---------|-------------|
| CRDT | ❌ | 자체 자동 | ❌ | ✅ | ❌ | ❌ |
| 서버 형식 | Postgres | Postgres | 자유 | 자유 | Firebase 전용 | Postgres |
| Self-host | ✅ | ✅ | ✅ (pull/push 직접) | ✅ | ❌ | ✅ |
| 클라 저장 | SQLite | SQLite | IndexedDB | 메모리+영속 | proprietary | 없음 |
| 부분 복제 | bucket SQL | shape | pull endpoint | doc 단위 | 쿼리 listener | filter |
| 충돌 해소 | 서버 권위 | CRDT (자동) | mutator 재실행 | CRDT | LWW | 없음 (overwrite) |
| 양방향 자동 | read만 | ✅ | ✅ | ✅ | ✅ | read만 |
| 권한 모델 | sync rules + 백엔드 | shape where + RLS | pull/push 내부 | 직접 구현 | Firebase rules | RLS |
| 가격 | 유료 (free tier) | 오픈소스 + cloud | 오픈소스 (라이선스 fee) | 무료 (CRDT lib) | 사용량 과금 | 사용량 과금 |
| 성숙도 | 중 | 알파~베타 | 중 (Rocicorp) | 매우 높음 (CRDT) | 매우 높음 | 높음 |

### 의사결정 프레임

```
Q1. 협업 편집 (동시 텍스트/canvas)이 핵심인가?
   YES → Yjs / Automerge + 자체 서버 (또는 Liveblocks, Y-Sweet)
   NO → 다음

Q2. 백엔드가 이미 Postgres인가?
   YES → ElectricSQL 또는 PowerSync 후보
   NO → Replicache 또는 직접 구현

Q3. 서버 → 클라 sync만 자동화하면 되는가? (write는 직접 API)
   YES → PowerSync
   NO → ElectricSQL (양방향) 또는 Replicache (mutator)

Q4. 모바일 우선이고 SQLite를 선호하는가?
   YES → PowerSync, ElectricSQL
   NO → Replicache (IndexedDB) 가능

Q5. 작은 데이터, 단순 CRUD, 빠른 prototype?
   YES → Firebase / Supabase (sync 깊이 ↓, 속도 ↑)
   NO → 위 솔루션

Q6. 데이터 주권 / on-prem 강제?
   YES → ElectricSQL, Replicache (self-host), PowerSync OSS
   NO → cloud 서비스 가능
```

## 🤔 트레이드오프

### Lock-in vs 개발 속도

기성 솔루션은 sync 모델이 그 제품의 추상화에 묶인다. 5년 후 모델이 안 맞아 교체하려면 마이그레이션 비용이 크다. 반면 직접 구현은 처음 2~3개월 비용 + 지속 유지보수. 시드~시리즈 A 스타트업이면 lock-in 감수하고 속도, 시리즈 B 이후로 핵심 차별화면 직접 구현 고려.

### CRDT 자동 vs 명시적

ElectricSQL의 "schema → CRDT 자동 변환"은 편하지만 강한 의미적 충돌 (예: "회의 두 명이 같은 슬롯 예약")엔 부족하다. Yjs/Automerge는 데이터 모델을 CRDT primitive에 맞춰 직접 설계해야 하지만 충돌 의도가 명확히 표현됨.

### Replicache의 mutator 모델

서버 mutator를 양쪽 모두 작성해야 함 → 일관성 보장이 개발자 책임. 그러나 백엔드가 무엇이든 적용 가능 → 기존 monolith에 가장 통합하기 쉬움.

### Firebase의 함정

빠르게 출시는 좋지만 schema migration 어려움, 쿼리 제약 (composite index 폭증), 비용 예측 어려움, 벤더 lock-in 강함.

## 📌 핵심 정리

- **PowerSync**: Postgres → SQLite (모바일/웹) sync rules, watched query. write는 직접 API.
- **ElectricSQL**: Postgres + shape 기반 부분 복제, 자체 CRDT, 알파~베타 단계.
- **Replicache**: 백엔드 자유, mutator 모델, push/pull endpoint. 가장 유연 + 가장 많은 직접 코드.
- **Firebase/Supabase Realtime**: 빠른 prototype, 깊이 있는 sync는 부족.
- **Yjs/Automerge**: 진짜 CRDT 협업이 필요할 때.
- 의사결정은 백엔드, 데이터 모델, 모바일/웹 우선순위, lock-in 감수 정도로 결정.

## 🤔 생각해볼 문제

**Q1.** Replicache는 클라/서버에서 같은 mutator를 실행하는 모델이다. 두 코드가 분기하면 어떻게 되는가?

> 💡 **해설**
> 서버 결과가 권위 있는 진실이다. 클라이언트는 다음 pull에서 서버가 만들어 낸 snapshot을 받아 자신의 낙관적 상태를 재계산한다. 즉 **클라이언트 mutator가 서버와 살짝 달라도 결국 서버 상태로 수렴**한다. 그러나 너무 다르면 UI에서 "내가 한 변경이 사라지거나 다른 결과로 바뀜" 깜빡임이 보인다. 권장은 **공통 코드 (TypeScript)를 양쪽에서 import**해 분기 자체를 막는 것. Replicache 공식 예제도 mutators를 shared 모듈로 분리한다.

**Q2.** ElectricSQL의 "shape" 모델로 facebook-style 무한 피드를 만들 수 있나?

> 💡 **해설**
> 어렵다. Shape은 보통 "조건에 맞는 모든 행"이라 무한 피드 (사용자마다 다른 ML ranking, 페이지네이션)엔 직접 매칭이 안 된다. Shape 1개에 수만 행이 매칭되면 클라이언트 SQLite가 부담스럽다. 페이지네이션 가능한 shape (sliding window: `where created_at between $start and $end`)으로 부분적으로 흉내낼 수 있지만 ranking이 동적이면 shape 정의가 자주 바뀌어야 한다. 무한 피드는 전통적 REST + 클라 캐시가 더 적합하고, local-first sync는 "내가 편집하는 데이터" (notes, tasks, documents)에 적합.

**Q3.** 기성 솔루션 채택 후 sync 동작이 의심스러울 때 디버깅은 어떻게?

> 💡 **해설**
> 각 솔루션이 제공하는 도구를 활용한다. PowerSync는 대시보드에서 bucket별 sync lag, 클라이언트별 다운로드 상태 확인. ElectricSQL은 Electric 서버 로그 + Postgres replication slot 확인. Replicache는 mutation log + pull response를 직접 로깅. 공통 원칙: ① 네트워크 레벨 (WS frames, HTTP body)을 캡처해 무엇이 오갔는지 본다, ② 클라 로컬 DB 상태를 dump해 무엇이 영속됐는지 본다, ③ 서버 DB와 클라 DB를 diff 한다. 직접 구현 대비 내부가 불투명하다는 게 lock-in의 또 다른 얼굴이다.

---

<div align="center">

**[⬅️ 이전: 인증과 권한](./04-auth-and-permissions.md)** | **[홈으로 🏠](../README.md)**

</div>
