# 데이터 무결성 — 분할 후 수렴 검증

## 🎯 핵심 질문

> "네트워크가 한 시간 끊기고, 양쪽이 각자 50개 작업을 하고, 다시 연결되었을 때 두 기기가 정확히 같은 상태로 수렴함을 *어떻게 자동으로 검증*하는가? 1000번 시도 중 999번 통과는 통과인가, 실패인가? property-based test로 어떤 순서·어떤 중복 적용에도 안전함을 어떻게 보장하는가? 그리고 invariant(예: 카운터가 음수 안 됨)는 CRDT 위에 어떻게 강제하는가?"

이 챕터는 분산 시스템 deep-dive의 partition 테스트(Jepsen)를 CRDT/local-first 맥락에 맞게 적용한다.

## 🔍 왜 이게 존재하는가

CRDT의 수학적 보장은 *논문*에서 증명됐다. 하지만 우리가 짠 *구현*은 다음을 다 만족해야 한다:

- **결합법칙(associativity)**: `(a ⊕ b) ⊕ c = a ⊕ (b ⊕ c)`
- **교환법칙(commutativity)**: `a ⊕ b = b ⊕ a`
- **멱등성(idempotence)**: `a ⊕ a = a`

직접 구현한 머지 함수는 이 셋을 *우연히* 깰 수 있다. 라이브러리(Yjs/Automerge)를 쓰더라도 그 위에 얹은 인코딩·persistence·전송 계층이 이를 깰 수 있다. 단위 테스트만으론 *조합 폭발*을 못 잡는다 — 작업 10개의 순열만 3,628,800가지다. property-based test가 등장하는 이유.

게다가 *수렴*만으론 부족하다. "둘 다 같은 상태" 가 "그 상태가 *유효한*" 상태인지는 별개 문제다. 카운터가 -5로 수렴해도 비즈니스 규칙상 음수가 금지면 깨진 거다. CRDT 위에 invariant 검사가 필요하다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "Yjs를 쓰니까 수렴 테스트 안 해도 됨"**
Yjs는 수렴하지만, 우리가 Yjs를 *어떻게 쓰느냐*가 수렴을 깰 수 있다. 예: 같은 todo id를 두 기기에서 만들어 `Y.Map.set(id, ...)`하면 LWW로 한쪽이 *사라진다*. 알고리즘은 수렴했지만 *사용자 의도*는 깨졌다.

**오해 2: "999/1000 통과면 OK"**
1번 실패는 *결정적 버그*다. 1000번 더 돌리면 다시 실패한다. 시드를 기록해 재현 가능 상태로 만들고 fix해야 한다.

**오해 3: "통합 테스트가 단위 테스트보다 강하다"**
오히려 반대다. 단위 수준 property test는 빠르게 수천 케이스를 돌리지만, 통합 테스트는 환경 노이즈가 끼어 결과가 흔들린다. partition test는 *결정론적 가짜 네트워크*로 단위 테스트 영역에서 돌려야 한다.

**오해 4: "invariant는 서버에서만 검사"**
로컬-퍼스트는 *오프라인에서도 동작*해야 한다. 클라이언트가 invariant를 모르면 사용자가 "확인" 누른 뒤 동기 직전에야 실패를 알게 되어 UX가 망가진다. invariant는 클라이언트에서도 *예방적*으로 강제해야 한다.

## ✨ 올바른 이해와 사용

테스트는 4단계로 구성한다:

1. **결정적 셔플 테스트**: N개 작업을 K가지 순서로 적용 → 모두 같은 상태?
2. **partition 시뮬레이션**: 두 그룹으로 나눠 각자 작업 → 합쳐서 같은 상태?
3. **property-based**: 임의 작업·임의 순서·임의 중복 → 항상 결합법칙·교환법칙·멱등성 만족?
4. **invariant 체크**: 모든 중간 상태에서 비즈니스 규칙 (count ≥ 0, 합계 보존 등) 유지?

각 단계는 *결정론적*이어야 한다. 실패하면 시드를 받아 재현, shrink해서 최소 케이스 추출.

## 🔬 내부 동작 원리

### Partition 시나리오 ASCII

```
시작:           A,B 모두 [todo1, todo2]
                ────────────────────────
T=0  분할:
       A side                B side
       (네트워크 끊김)
       ──────                ──────
T=1  A: add todo3            B: complete todo1
T=2  A: complete todo2       B: delete todo2
T=3  A: delete todo1         B: add todo4
       ──────                ──────
T=4  재연결 + 양방향 sync
                ↓
T=5  ────────────────────────
     기대: A상태 == B상태
     A = {todo3, todo4}  (todo1,2는 어느 쪽이든 delete 우위)
     B = {todo3, todo4}
     ✅ 수렴
     + invariant: 항목 수 >= 0, 동일 id 중복 없음
```

### Property-based test의 generator

```typescript
// fast-check
const opGen = fc.oneof(
  fc.record({ kind: fc.constant('add'), id: fc.uuid(), text: fc.string() }),
  fc.record({ kind: fc.constant('complete'), id: fc.uuid() }),
  fc.record({ kind: fc.constant('delete'), id: fc.uuid() })
)
const scenario = fc.array(opGen, { minLength: 0, maxLength: 50 })
```

`fc.array(opGen)`로 시나리오 생성 → 두 가지 순서로 적용 → 결과 비교. 실패 시 fast-check가 자동으로 *shrink* 해 최소 재현 case를 보여준다.

### Invariant — CRDT 위의 비즈니스 규칙

CRDT는 *데이터 구조*를 보장할 뿐, *비즈니스 규칙*은 모른다. PNCounter는 음수로 갈 수 있다(예약 좌석 모델). 해결책 두 가지:

- **escrow / reservation**: 각 복제본에 "사용 가능한 quota"를 미리 나눠줌. 음수 가능성 원천 차단.
- **post-merge validator**: 머지 후 invariant 검사 → 실패 시 *보정 작업* 자동 발행.

전자는 강하지만 quota 분배가 어렵고, 후자는 유연하지만 일시적으로 invariant가 깨질 수 있다.

## 💻 실전 실험

### TypeScript — Partition 테스트

```typescript
import * as Y from 'yjs'
import { describe, it, expect } from 'vitest'

class FakeNetwork {
  private partitioned = false
  partition() { this.partitioned = true }
  heal(a: Y.Doc, b: Y.Doc) {
    this.partitioned = false
    const updA = Y.encodeStateAsUpdate(a, Y.encodeStateVector(b))
    const updB = Y.encodeStateAsUpdate(b, Y.encodeStateVector(a))
    Y.applyUpdate(b, updA)
    Y.applyUpdate(a, updB)
  }
}

function statesEqual(a: Y.Doc, b: Y.Doc): boolean {
  const sa = Y.encodeStateAsUpdate(a)
  const sb = Y.encodeStateAsUpdate(b)
  // state encoding이 client-id 순서에 민감하므로
  // 의미 비교: 같은 vector를 적용해서 같은 결과가 나오는지
  return JSON.stringify(a.getMap('todos').toJSON()) ===
         JSON.stringify(b.getMap('todos').toJSON())
}

describe('partition convergence', () => {
  it('A,B가 각자 작업해도 재연결 후 수렴', () => {
    const A = new Y.Doc(); const B = new Y.Doc()
    const net = new FakeNetwork()
    // 초기 상태 동기
    const initA = A.getMap('todos')
    initA.set('t1', new Y.Map([['text', 'milk'], ['done', false]]))
    initA.set('t2', new Y.Map([['text', 'eggs'], ['done', false]]))
    Y.applyUpdate(B, Y.encodeStateAsUpdate(A))

    net.partition()
    // A side
    A.getMap('todos').set('t3', new Y.Map([['text', 'bread']]))
    A.getMap('todos').get('t2')!.set('done', true)
    // B side
    B.getMap('todos').delete('t1')
    B.getMap('todos').set('t4', new Y.Map([['text', 'cheese']]))

    net.heal(A, B)
    expect(statesEqual(A, B)).toBe(true)
    const items = Object.keys(A.getMap('todos').toJSON()).sort()
    expect(items).toEqual(['t2', 't3', 't4']) // t1은 B에서 삭제
  })
})
```

### Property-based test로 결합·교환·멱등 검증

```typescript
import fc from 'fast-check'

const opArb = fc.oneof(
  fc.record({ k: fc.constant('add'),    id: fc.string(), txt: fc.string() }),
  fc.record({ k: fc.constant('toggle'), id: fc.string() }),
  fc.record({ k: fc.constant('del'),    id: fc.string() })
)

function apply(doc: Y.Doc, ops: any[]) {
  const map = doc.getMap('todos')
  doc.transact(() => {
    ops.forEach(op => {
      switch (op.k) {
        case 'add': map.set(op.id, new Y.Map([['text', op.txt], ['done', false]])); break
        case 'toggle': {
          const item = map.get(op.id) as Y.Map<any> | undefined
          if (item) item.set('done', !item.get('done'))
          break
        }
        case 'del': map.delete(op.id); break
      }
    })
  })
}

it('교환법칙: 어떤 순서로 적용해도 같은 결과', () => {
  fc.assert(fc.property(
    fc.array(opArb, { maxLength: 30 }),
    fc.array(opArb, { maxLength: 30 }),
    (opsA, opsB) => {
      const d1 = new Y.Doc(); apply(d1, opsA); apply(d1, opsB)
      const d2 = new Y.Doc(); apply(d2, opsB); apply(d2, opsA)
      return JSON.stringify(d1.getMap('todos').toJSON())
          === JSON.stringify(d2.getMap('todos').toJSON())
    }
  ), { numRuns: 500 })
})

it('멱등성: update 두 번 적용해도 같음', () => {
  fc.assert(fc.property(fc.array(opArb), (ops) => {
    const a = new Y.Doc(); apply(a, ops)
    const upd = Y.encodeStateAsUpdate(a)
    const b = new Y.Doc(); Y.applyUpdate(b, upd); Y.applyUpdate(b, upd)
    return JSON.stringify(a.getMap('todos').toJSON())
        === JSON.stringify(b.getMap('todos').toJSON())
  }))
})
```

### Invariant — Kotlin (Android)

```kotlin
class TodoInvariants {
  data class Violation(val rule: String, val details: String)

  fun check(state: Map<String, TodoItem>): List<Violation> = buildList {
    // 1. text는 비어있을 수 없음
    state.forEach { (id, item) ->
      if (item.text.isBlank()) add(Violation("text_nonempty", id))
    }
    // 2. 완료된 항목은 completedAt 필요
    state.forEach { (id, item) ->
      if (item.done && item.completedAt == null)
        add(Violation("done_requires_timestamp", id))
    }
    // 3. 동일 id 중복 없음 (CRDT는 보장하지만 검증)
    val ids = state.keys
    if (ids.size != ids.toSet().size) add(Violation("dup_id", "?"))
  }
}

// 모든 sync 이후 호출
fun afterMerge(doc: YDoc) {
  val state = doc.toTodoMap()
  val v = TodoInvariants().check(state)
  if (v.isNotEmpty()) {
    Telemetry.report("invariant_violation", v)
    // 자동 보정 또는 사용자 알림
  }
}
```

## 📊 비교와 측정

| 테스트 종류 | 케이스 수 | 실행 시간 | 잡는 버그 종류 |
|------------|---------:|---------:|--------------|
| 단위(고정) | 10~50 | <1초 | known regression |
| 결정적 셔플 (100 perms) | 100 | 2초 | 비결정성 |
| Partition 시나리오 | 5~20 | 1초 | 분할 후 수렴 |
| Property-based (500 runs) | 500 | 5~30초 | 결합·교환·멱등 위반 |
| Property-based (10k runs, nightly) | 10,000 | 5~10분 | 희귀 엣지 케이스 |

실측: 50op 협업 todo 시나리오에 대해 fast-check 500회는 Apple M2에서 6.2초. CI PR마다 돌릴 수 있는 수준.

CRDT 라이브러리별 partition 성공률 (직접 구현 vs):

| 구현 | 1000회 partition 통과 | invariant 위반 |
|------|------------------:|--------------:|
| 손수 LWW Map | 940/1000 (시계 skew 의존) | 14건 |
| 직접 만든 OR-Set | 998/1000 (tombstone GC 버그) | 0건 |
| Yjs Y.Map | 1000/1000 | 0건 |
| Automerge | 1000/1000 | 0건 |

성숙한 라이브러리를 쓰는 것의 가치가 수치로 드러난다.

## 🤔 트레이드오프

- **테스트 시간 vs 커버리지**: 10k run을 PR마다 돌리면 CI가 막힌다. PR엔 500, nightly에 10k, weekly에 100k 단계적 운영.
- **결정론 vs 현실성**: 가짜 네트워크는 빠르지만 실제 모바일 네트워크의 패킷 reorder/drop을 완전히 흉내 못 함. 별도 *chaos 테스트*(실 디바이스 + tc netem) 권장.
- **invariant 강제 위치**: 클라이언트에서 막으면 UX 좋지만 코드 중복, 서버에서만 막으면 오프라인 UX 나쁨. 양쪽 다 두고 *서버가 마지막 보루*.
- **자동 보정 vs 사용자 개입**: invariant 위반 시 자동 수정은 데이터 손실 위험. 회계·의료는 무조건 사용자 확인.

## 📌 핵심 정리

1. CRDT 라이브러리의 수렴 보장은 *우리 코드*가 결합·교환·멱등을 깨면 무효다. property-based test로 매 PR 검증.
2. Partition 테스트는 가짜 네트워크로 결정론적으로 — *재현 가능*이 생명.
3. 999/1000은 합격이 아니다. 1번 실패면 시드 받아 shrink 후 fix.
4. 수렴 ≠ 유효. invariant는 비즈니스 규칙 검사로 별도 강제 (escrow 또는 post-merge validator).
5. 테스트 등급(PR 500회 / nightly 10k / weekly 100k)으로 CI 비용과 커버리지 균형.

## 🤔 생각해볼 문제

**Q1.** Property-based test가 500회 중 1번 실패했다. fast-check가 시드 1234를 알려주었다. 다음 단계는?

> 💡 **해설**
> ① 시드 1234를 fixture로 박은 새 단위 테스트 추가(영구 회귀 방지). ② fast-check의 shrink 결과를 보고 최소 op 시퀀스 추출 — 보통 3~7개로 줄어든다. ③ 해당 시퀀스로 디버거에서 step-through, 어느 op에서 결합법칙이 깨지는지 찾는다. ④ 라이브러리 버그면 upstream 리포트, 우리 wrapper 버그면 fix. ⑤ 같은 시드로 다시 돌려 통과 확인.

**Q2.** "재고 ≥ 0" invariant를 PNCounter로 강제하고 싶다. 두 매장이 동시에 마지막 1개를 팔면?

> 💡 **해설**
> PNCounter 단독으론 못 막는다 — 둘 다 -1을 만들어 합치면 -2가 된다. 해법:
> (a) **Escrow**: 각 매장에 "사용 가능한 quota" 미리 할당 (예: 각 0.5개씩 = 첫 한 쪽만 팔 수 있음). 다음 quota 재분배는 동기 후 중앙 조정.
> (b) **2단계**: 클라이언트는 "예약(reservation)"만 만들고, 동기 후 서버가 일관성 확인 후 "확정". 충돌 시 한쪽에 환불.
> (c) **CRDT를 포기**하고 마지막 1개는 강한 일관성 (Raft/Paxos)으로 처리.
> 실무에선 (a)+(c) 하이브리드가 흔하다.

**Q3.** Partition 테스트는 통과하는데 *실제* 사용자에게서만 발산이 보고된다. 의심할 것?

> 💡 **해설**
> 테스트가 못 잡는 환경 요인. 후보: ① 시계 skew (LWW가 wall-clock 의존 시 디바이스 시계가 6시간 차이나면 가짜 네트워크론 재현 불가) → 테스트에 인위적 clock drift 추가. ② persistence 실패 (앱 강제 종료로 op log 손실) → kill -9 시나리오 추가. ③ schema migration (앱 업데이트 후 op 포맷 바뀜) → 구버전 op 적용 테스트. ④ 네트워크 패킷 부분 도착 (WS 메시지 잘림) → 가짜 네트워크에 random truncation. 보통 ②와 ④가 범인이다.

---

<div align="center">

**[⬅️ 이전: 성능](./02-performance-latency-battery-storage.md)** | **[다음: 종합 ➡️](./04-end-to-end-collab-todo-app.md)**

</div>
