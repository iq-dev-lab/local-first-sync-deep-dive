# 진실의 원천 이동 — 서버 권위에서 로컬 권위로

---

## 🎯 핵심 질문

- REST 시대의 "서버 = 진실의 원천" 멘탈 모델은 왜 local-first에서 깨지는가?
- "옵티미스틱 업데이트"와 "진짜 local-first"의 본질적 차이는 무엇인가?
- 로컬이 진실이면, 서버는 무엇으로 환원되는가? (백업? 동기화 채널? 다기기 라우터?)
- "최종 수렴(eventual convergence)"은 강한 일관성보다 약한 보장인가, 다른 종류의 보장인가?
- 인증·권한·요금 계산처럼 "서버가 결정해야 하는" 것들은 local-first에서 어떻게 처리되는가?
- ID 생성 권한이 클라이언트로 이동하면 무엇이 바뀌는가?

---

## 🔍 왜 이게 존재하는가

REST(Representational State Transfer) 아키텍처가 표준이 된 2000년대 이후, 거의 모든 웹/모바일 앱은 다음과 같은 멘탈 모델을 공유한다.

```
+----------------+        +------------------+
|   클라이언트   |   ←→   |     서버         |
|   (UI 표시)    |  HTTP  |  (진실의 원천)   |
+----------------+        +--------+---------+
                                   |
                                   v
                          +------------------+
                          |   데이터베이스    |
                          |   (실제 진실)    |
                          +------------------+
```

이 모델의 핵심 가정:
- **상태는 서버에 있다**. 클라이언트는 그 상태의 한 시점 표현(representation)을 받는다.
- **변경은 서버에서 확정된다**. 클라이언트의 POST/PUT/DELETE는 "요청"일 뿐, 서버 응답을 받기 전엔 미확정.
- **ID는 서버가 부여한다**. 클라이언트가 만든 객체에 진정한 정체성은 서버 PK가 부여된 뒤 생긴다.
- **충돌은 서버가 거부한다**. ETag, optimistic locking, last-write-wins 등으로.

이 모델은 단일 클라이언트·고품질 네트워크 환경에서 깔끔하게 동작한다. 하지만 다음 조건이 추가되면 무너진다.

1. **모바일 네트워크** (RTT 200ms~5s, 패킷 손실)
2. **다기기 사용** (같은 사용자가 여러 기기에서 동시 작업)
3. **협업** (여러 사용자가 같은 객체 동시 편집)
4. **오프라인 작업** (네트워크 없이 일정 시간 작업)

이 네 조건을 동시에 만족하려면, **진실의 원천을 옮겨야 한다**.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "옵티미스틱 업데이트 = local-first"

가장 흔한 혼동이다.

```typescript
// ❌ 옵티미스틱 — 서버가 여전히 진실
function useTodos() {
  const queryClient = useQueryClient();
  const { data: todos } = useQuery('todos', () => api.getTodos());
  
  const addTodo = useMutation(api.addTodo, {
    onMutate: async (newTodo) => {
      // 옵티미스틱 업데이트
      await queryClient.cancelQueries('todos');
      const previous = queryClient.getQueryData('todos');
      queryClient.setQueryData('todos', (old) => [...old, newTodo]);
      return { previous };
    },
    onError: (err, _, context) => {
      // 실패 시 롤백
      queryClient.setQueryData('todos', context.previous);
    },
    onSettled: () => {
      queryClient.invalidateQueries('todos');  // 서버에서 다시 가져옴
    }
  });
  
  return { todos, addTodo };
}
```

이 코드는 **사용자 경험상 빠르게 보인다**. 하지만 진실의 원천은 여전히 서버다. 증거:
- `invalidateQueries`가 항상 서버에서 다시 fetch한다 → 서버 응답이 권위
- 페이지 새로고침하면 메모리 캐시가 사라져 다시 서버 fetch
- 오프라인에서 추가한 todo는 메모리에만 있고, 페이지를 닫으면 사라짐
- 다른 기기에서 추가한 todo가 보이려면 다시 서버 fetch 필요

옵티미스틱은 "서버 응답을 기다리지 않고 추측해서 UI에 미리 반영"하는 **UI 기법**이다. 모델의 권위 구조는 그대로다.

### 오해 2: "로컬 DB만 두면 local-first다"

```kotlin
// ❌ Room을 캐시로만 쓰는 패턴 — 여전히 서버 권위
class TodoRepository(
    private val api: TodoApi,
    private val dao: TodoDao
) {
    fun observe(): Flow<List<Todo>> = dao.observe()
    
    suspend fun refresh() {
        val fromServer = api.list()    // 서버가 진실
        dao.clear()
        dao.insertAll(fromServer)      // 로컬 = 서버의 그림자
    }
    
    suspend fun add(text: String) {
        val created = api.add(text)    // 서버가 ID 부여
        dao.insert(created)            // 로컬은 사후 반영
    }
}
```

Room이 있고 Flow가 흐르지만, **변경은 여전히 서버에서 시작**한다. `add()`는 네트워크가 끊기면 실패하고, 로컬 추가도 안 된다. 이것도 단순한 "오프라인 캐시"다.

---

## ✨ 올바른 이해와 사용

진짜 local-first는 권위의 방향을 뒤집는다.

```kotlin
// ✅ 로컬이 진실, 서버는 동기화 채널
class TodoRepository(
    private val dao: TodoDao,
    private val syncEngine: SyncEngine,
    private val clock: LogicalClock
) {
    fun observe(): Flow<List<Todo>> = dao.observe()
    
    suspend fun add(text: String) {
        // 1) 클라이언트가 ID 생성 — 서버 응답 기다리지 않음
        val todo = Todo(
            id = UUID.randomUUID().toString(),
            text = text,
            createdAt = clock.now(),
            deviceId = Device.id,
            tombstone = false
        )
        // 2) 로컬에 확정 (이 시점에서 "추가됨"이 진실)
        dao.insert(todo)
        // 3) 동기화 엔진에 operation 등록
        syncEngine.recordOp(Op.Insert(todo))
    }
    
    suspend fun delete(id: String) {
        // tombstone 표시 — 물리 삭제 아님
        dao.markDeleted(id, clock.now())
        syncEngine.recordOp(Op.Delete(id, clock.now()))
    }
}
```

핵심 변화:
1. **ID 생성권이 클라이언트로 이동**: UUID/ULID/Nano-ID. 서버는 그 ID를 받아들일 뿐.
2. **변경의 의미가 즉시 확정**: 사용자가 "추가"를 누른 순간 로컬에서 "추가됨"이 진실.
3. **서버는 동기화 채널**: 변경을 다른 기기로 전파하고, 백업하고, 필요하면 권한을 확인.
4. **삭제도 이벤트**: 물리 삭제가 아니라 tombstone. 그래야 다른 기기의 늦은 변경과 충돌 해결 가능.

서버의 역할도 재정의된다.

```
+-------------------------------------------------------+
|  REST 시대 서버 역할     |  Local-first 서버 역할     |
+-------------------------------------------------------+
|  진실의 원천             |  동기화 채널 (메시지 릴레이) |
|  ID 생성                 |  ID 수용                   |
|  비즈니스 로직 결정      |  비즈니스 로직 검증        |
|  충돌 거부 (ETag)        |  병합 보조 (또는 그조차 X) |
|  세션·상태 관리           |  무상태 (stateless) 가능   |
|  쿼리 처리               |  사용자별 동기화 큐 보관   |
+-------------------------------------------------------+
```

이 모델에서 서버는 다음 세 역할 중 하나 이상을 한다:

1. **메시지 릴레이**: 클라이언트 A의 변경을 클라이언트 B로 전달
2. **백업**: 모든 기기가 데이터를 잃었을 때 복구할 수 있는 저장소
3. **인증·권한 검증**: "이 사용자가 이 문서에 쓸 수 있는가" 확인 (보통 비동기 사후 검증)

자세한 동기화 엔진 구조는 Ch4(동기 엔진), 서버 역할 분리는 Ch5(서버 토폴로지)에서 다룬다.

---

## 🔬 내부 동작 원리

진실의 원천이 이동하면 데이터 흐름이 완전히 달라진다.

```
[REST 시대]
사용자 → 클라이언트 → POST /todos → 서버 → DB
                                   ↓
                                  ID
                                   ↓
사용자 ← 클라이언트 ← 201 + ID ← 서버
(이 응답을 받기 전엔 todo가 "존재하지 않음")


[Local-first]
사용자 → 클라이언트 → INSERT INTO todos(...) → SQLite
                            ↓
                       Op.Insert 기록
                            ↓
                       outbox 큐
                            ↓ (백그라운드, 사용자와 무관)
                       서버 → 다른 기기로 릴레이
                       
(INSERT 직후 todo는 "이미 존재함" — 서버와 무관)
```

다음 시나리오를 비교해보자: "사용자가 todo를 추가한 직후 비행기 모드로 전환했다가, 1시간 뒤 노트북에서 같은 계정으로 접속".

```
[REST 시대]
폰에서 추가 시도 → 네트워크 타임아웃 → 실패 토스트
사용자: "어? 왜 안 됐지?"
1시간 뒤 노트북: todo 없음 (서버에 도달한 적 없음)
결과: 사용자가 다시 입력해야 함, 또는 데이터 영구 손실


[Local-first]
폰에서 추가 → SQLite INSERT (즉시) → outbox 큐 등록
폰 비행기 모드: 큐에 쌓임 (재시도 대기)
1시간 뒤: 폰이 네트워크 복구 → 큐에서 서버로 push
       → 서버가 노트북에 push (또는 노트북이 pull)
       → 노트북 SQLite에 INSERT → UI 자동 갱신
결과: 사용자 무인지로 동기화 완료
```

**최종 수렴(eventual convergence)**의 의미를 정확히 알자. 강한 일관성(strong consistency)은 "모든 노드가 동시에 같은 상태를 본다"고 보장한다. 최종 수렴은 "모든 노드는 결국 같은 상태로 수렴한다"고 보장한다. 

```
시간 →

t=0   클라A: {a, b}     클라B: {a, b}     [동일]
t=1   클라A: {a, b, c}  클라B: {a, b}     [A가 c 추가, 아직 동기화 전]
t=2   클라A: {a, b, c}  클라B: {a, b, d}  [B가 d 추가]
t=3   클라A: {a, b, c}  클라B: {a, b, c, d} [B가 c 수신]
t=4   클라A: {a, b, c, d} 클라B: {a, b, c, d} [수렴 ✓]
```

t=2~t=3 사이에 두 클라이언트는 서로 다른 상태를 본다. 이게 약한 보장처럼 보이지만, 사실은 **다른 종류의 보장**이다. 강한 일관성은 시간을 멈춰야 한다(coordination cost). 최종 수렴은 시간을 흐르게 두고 결과를 보장한다(no coordination needed).

CRDT의 핵심 성질이 여기서 나온다: 두 상태를 어떤 순서로 병합해도 결과가 같아야 한다 (commutativity). 자세한 이론은 `distributed-systems-theory-deep-dive` 레포의 CRDT/Lattice 챕터를 참고.

---

## 💻 실전 실험

같은 todo 앱을 REST 모델과 Local-first 모델로 만들고, 네트워크 단절·재연결 시 동작을 비교하자.

```typescript
// rest-model.ts
class RestTodoStore {
  todos: Todo[] = [];
  
  async add(text: string) {
    const created = await fetch('/api/todos', {
      method: 'POST', body: JSON.stringify({ text })
    }).then(r => r.json());
    this.todos.push(created);  // 서버 응답 후에야 추가
  }
  
  async refresh() {
    this.todos = await fetch('/api/todos').then(r => r.json());
  }
}

// local-first.ts
import Dexie from 'dexie';

const db = new Dexie('todos');
db.version(1).stores({
  todos: 'id, text, createdAt, syncState',
  ops: 'id, type, payload, lamport'
});

class LocalFirstStore {
  observe(): Observable<Todo[]> {
    return liveQuery(() => db.todos.toArray());
  }
  
  async add(text: string) {
    const todo = {
      id: ulid(),
      text,
      createdAt: Date.now(),
      syncState: 'PENDING'
    };
    await db.todos.add(todo);                     // 즉시 확정
    await db.ops.add({                            // outbox
      id: ulid(),
      type: 'INSERT',
      payload: todo,
      lamport: nextLamport()
    });
    // SyncEngine이 백그라운드에서 ops를 push
  }
}
```

실험 시나리오:

```bash
# 1) 두 클라이언트 띄움
docker-compose up clientA clientB sync-server

# 2) sync-server를 toxiproxy로 차단
curl -X POST http://localhost:8474/proxies/sync/toxics \
  -d '{"name":"down","type":"bandwidth","attributes":{"rate":0}}'

# 3) clientA에서 todo 5개 추가
# REST 모델: 5개 다 실패, 사용자에게 에러
# Local-first: 5개 다 추가됨, ops 테이블에 쌓임

# 4) clientB에서 todo 3개 추가
# REST 모델: 3개 다 실패
# Local-first: 3개 추가됨

# 5) toxiproxy 해제
curl -X DELETE http://localhost:8474/proxies/sync/toxics/down

# 6) 30초 대기
# REST 모델: 여전히 양쪽 0개 (사용자가 재입력 안 했으면)
# Local-first: 양쪽 8개 (자동 수렴)
```

---

## 📊 비교와 측정

| 측면 | REST (서버 권위) | 옵티미스틱 UI | Local-first |
|---|---|---|---|
| 진실의 원천 | 서버 DB | 서버 DB | 로컬 DB |
| ID 생성 | 서버 | 서버 (임시 → 실제) | 클라이언트 |
| 사용자 동작 → 확정 시점 | 서버 응답 후 | 즉시 (사후 롤백 가능) | 즉시 |
| 오프라인 변경 보존 | 불가 | 메모리 휘발 | 디스크 영구 |
| 다기기 동기화 | 자동 (fetch) | 자동 (fetch) | 동기화 엔진 |
| 충돌 해결 | 서버 거부 (ETag) | 서버 거부 | 클라이언트 CRDT |
| 서버 다운 영향 | 모든 쓰기 실패 | 모든 쓰기 실패 | 영향 없음 |
| 일관성 모델 | 강한 일관성 | 강한 일관성 (사후) | 최종 수렴 |
| 클라이언트 복잡도 | 낮음 | 중간 | 높음 |

---

## 🤔 트레이드오프

**Local-first 권위 모델의 장점**:
- 서버 장애에도 사용자 작업이 계속됨
- 오프라인이 1급 시민
- 다기기 시나리오가 자연스럽게 처리됨
- 동시 편집 시 데이터 손실 없음 (CRDT 결합 시)

**Local-first 권위 모델의 비용**:
- 서버가 결정해야 하는 비즈니스 로직 처리가 어려움 (재고 차감, 잔고 검증, 결제 등)
- 권한 변경의 지연 전파: 관리자가 "사용자 X 차단"해도 X의 폰에 동기화될 때까지 X는 계속 쓸 수 있음
- 어뷰징 방어가 어려움: 클라이언트가 "내가 100만원 입금받았다"고 주장해도 즉시 거부 불가
- 사후 검증(post-validation) 패턴이 필요 → 검증 실패 시 사용자 작업을 거꾸로 되돌려야 함
- 클라이언트가 자체 검증을 하지 못하는 정보(예: 다른 사용자의 잔고)에 의존하는 기능은 여전히 서버 왕복 필요

따라서 모든 도메인에 local-first가 맞지 않는다. Ch1-04에서 적합·부적합을 자세히 다룬다.

---

## 📌 핵심 정리

```
권위의 이동:

REST                  Local-first
----                  -----------
서버 = 진실           로컬 = 진실
서버 = ID 부여        클라이언트 = ID 생성
서버 = 충돌 거부      클라이언트 = CRDT 병합
서버 = 비즈로직 결정  클라이언트 = 비즈로직 실행 + 서버 사후 검증
서버 다운 = 앱 다운   서버 다운 = 동기화 지연만

서버의 새 역할:
1. 메시지 릴레이 (A의 변경을 B에 전달)
2. 백업 (재해 복구)
3. 사후 검증 (권한·어뷰징 방어)
```

---

## 🤔 생각해볼 문제

**Q1.** "ID를 클라이언트가 만든다"는 결정이 만든 부작용 또는 위험은 무엇인가? UUID 충돌? 보안?

> 💡 **해설**
> 
> 우선 UUID v4의 충돌 확률은 무시 가능하다(2^122 공간, 매초 1조 개 생성해도 100년에 한 번꼴). 진짜 위험은 다른 곳에 있다. (1) **인덱스 성능**: UUID는 무작위 분포여서 B-tree 인덱스에 매번 다른 페이지를 건드린다. PostgreSQL의 BIGSERIAL 같은 순차 ID는 끝 페이지만 갱신하지만 UUID는 캐시 효율이 나쁘다. 해결책: ULID(시간순 정렬되는 UUID 대안) 또는 K-Sortable UUID(v7). (2) **enumeration**: 순차 ID는 `/api/users/123` 다음에 `/api/users/124`가 있을 거라 추측 가능하지만, UUID는 그게 불가능해서 오히려 보안에 좋다. (3) **참조 무결성 사후 확인**: 클라이언트가 만든 ID로 외래키를 거는데, 그 ID가 가리키는 객체가 서버에서 거부됐다면 외래키가 깨진다. CRDT 설계 시 tombstone과 함께 dangling reference 처리가 필요. (4) **위조 가능성**: 악의적 클라이언트가 다른 사용자의 객체 ID를 추측해 동기화 메시지에 끼워넣으려 할 수 있음. 서버에서 ownership 검증 필수. ID 생성권 이양은 분산 시스템 책임을 클라이언트에 분배한 결과이고, 그에 따른 새 책임이 생긴다.

**Q2.** "최종 수렴"이 "강한 일관성보다 약한 보장"이라는 주장은 왜 부정확한가? 사용자에게는 어떻게 보이는가?

> 💡 **해설**
> 
> "약한 보장"이라는 표현은 CAP 정리 맥락에서는 맞지만 (Consistency가 약화됨), 사용자 경험 측면에서는 **다른 종류의 보장**이다. 강한 일관성은 "쓰기가 성공한 순간 모든 노드가 그걸 본다"를 보장하지만, 그 대가로 모든 쓰기가 분산 합의(consensus)를 거쳐야 한다 — 즉 네트워크 분단 시 쓰기가 차단된다. 최종 수렴은 "분단 중에도 쓰기는 받고, 분단이 회복되면 모두가 같은 상태에 도달한다"를 보장한다. 사용자에게는 다음과 같이 보인다. (1) 강한 일관성 앱: 네트워크 끊기면 "지금 작업 불가" 에러. (2) 최종 수렴 앱: 네트워크 끊겨도 정상 동작, 다른 기기/사용자의 변경이 보이지 않을 뿐. 사용자가 인지하는 "일관성 위반"은 "다른 기기에서 본 게 여기 안 보인다"인데, 이건 보통 수초~수분 내에 해소된다. 반면 강한 일관성 앱이 네트워크 분단을 만나면 사용자는 작업 자체를 못한다 — 사용자에게는 이게 훨씬 큰 일관성 위반(앱이 멈춤)으로 인식된다. 따라서 "어떤 보장이 사용자에게 더 유용한가"는 도메인에 달려있다: 협업 노트라면 최종 수렴이 압도적으로 좋고, 결제라면 강한 일관성이 필수.

**Q3.** 서버에 비즈니스 로직(권한, 어뷰징 방어)을 두는 게 표준인데, local-first에서는 클라이언트가 그걸 다 한다. 보안이 무너지지 않는가?

> 💡 **해설**
> 
> 무너질 수 있다. 따라서 두 가지 분리가 필요하다. (1) **클라이언트 로직 = UX용**: 사용자가 정상적으로 사용할 때 권한 없는 행동을 시도하지 못하게 막는 UI 가드. 빠른 피드백 제공. (2) **서버 로직 = 보안용**: 클라이언트가 보낸 모든 operation을 서버에서 다시 검증. 부정한 operation은 거부하고, 클라이언트에 "이 op는 거부됐다"고 통지. Local-first의 새로운 패턴은 "사후 검증(post-validation)"이다. 사용자가 어떤 작업을 했을 때 즉시 로컬에 반영되고, 백그라운드로 서버에 동기화되며, 서버가 검증해서 위반이 발견되면 그 operation을 무효화하고 클라이언트에 통지한다. 클라이언트는 그 operation의 효과를 되돌린다(compensating action). 이게 비행기 예매·은행 같은 도메인에는 부적합한 이유다 — 사용자가 이미 "예약됐다"고 본 좌석이 사후에 거부되면 UX 재앙이다. 그래서 도메인별 선택이 필요하다. 어뷰징 방어의 또 다른 패턴은 **rate limit + 서명 + 감사 로그**다: 클라이언트가 보낸 operation에 클라이언트 키로 서명을 붙이고, 서버는 비정상 패턴을 감지해 차단한다. 결국 local-first는 보안을 포기하지 않고, **검증의 시점을 동기에서 비동기로 옮길** 뿐이다. 다만 그 비동기 검증을 받아들일 수 있는 도메인이어야 한다.

---

<div align="center">

**[⬅️ 이전: Local-first 7원칙](./02-seven-ideals.md)** | **[다음: 적합과 부적합 ➡️](./04-fit-and-misfit.md)**

</div>
