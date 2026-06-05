# CRDT 복습 — 수렴 조건의 의미

## 🎯 핵심 질문

CRDT(Conflict-free Replicated Data Type)는 어떻게 "어떤 순서로 연산이 도착하든, 어떤 네트워크 분할이 발생하든, 결국 모든 복제본이 같은 상태로 수렴한다"는 강력한 보장을 수학적으로 만들어낼 수 있는가? "충돌이 없다(conflict-free)"는 말은 정확히 무엇을 의미하며, 이것이 가능하려면 데이터 타입의 연산이 어떤 조건을 만족해야 하는가? 그리고 그 조건이 만족된다는 것을 우리는 코드로 어떻게 검증할 수 있는가?

## 🔍 왜 이게 존재하는가

전통적인 분산 시스템에서 "충돌"은 두 노드가 동시에 같은 데이터를 수정했을 때 발생한다. 해결 방법은 셋 중 하나였다.

1. **합의(consensus)**: Raft, Paxos로 한 노드만 쓰게 한다. 가용성이 희생되고 지연이 커진다.
2. **마지막 쓰기 승리(LWW)**: 타임스탬프 큰 쪽만 남긴다. 데이터를 잃는다.
3. **수동 머지(manual merge)**: 사용자에게 "어느 쪽을 쓸래?" 묻는다. UX 재앙이다.

로컬-우선 앱은 네 번째 길이 필요했다. **연산 자체를 수학적 구조로 설계해서, 머지가 자동으로 "옳은" 결과를 내도록 한다.** 이것이 CRDT다. Shapiro et al.의 2011년 논문 "Conflict-free Replicated Data Types"가 시작점이다. 핵심 아이디어는 join-semilattice(반격자)라는 대수 구조 위에서 데이터를 정의하는 것이다.

Strong Eventual Consistency(SEC)는 CRDT가 약속하는 보장이다. Eventual Consistency가 "충분한 시간이 지나면 수렴한다(언제, 어떻게는 모름)"라면, SEC는 "**같은 연산 집합을 본 모든 복제본은 즉시 같은 상태를 갖는다**"를 약속한다. 순서 무관, 중복 무관, 도착 시점 무관. 이것이 가능한 이유는 합치는 연산(merge) 자체가 수학적으로 결정적이기 때문이다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "CRDT는 충돌을 마법처럼 해결해준다."**
아니다. CRDT는 충돌을 *미리 정의된 규칙*으로 해결한다. OR-Set은 "동시 추가/삭제 시 추가가 이긴다"고 *결정한다*. LWW-Register는 "타임스탬프 큰 쪽이 이긴다"고 *결정한다*. 이 결정이 사용자의 의도와 맞지 않으면 데이터는 수렴하되 의미가 어긋난다.

**오해 2: "교환·결합·멱등 셋 중 하나만 만족해도 된다."**
세 조건은 각각 다른 종류의 비결정성을 막는다. 교환(commutative)은 *순서* 무관, 결합(associative)은 *그룹화* 무관, 멱등(idempotent)은 *중복* 무관이다. 셋 모두 필요하다. 예: TCP가 메시지를 재전송해 같은 op가 두 번 적용되면 멱등이 없으면 카운터가 부풀어 오른다.

**오해 3: "state-based와 op-based는 본질적으로 다른 종류다."**
둘은 동일한 수학적 추상을 다른 시점에 적용한 것이다. State-based(CvRDT)는 *상태를 합치는 함수* `merge(s1, s2)`가 join-semilattice를 이룬다. Op-based(CmRDT)는 *연산을 적용하는 순서*가 commutative하다. Shapiro 논문은 둘이 서로 변환 가능함을 증명했다.

**오해 4: "CRDT면 메타데이터가 영원히 누적되어도 괜찮다."**
이론적으로는 그렇지만 실전에서는 망한다. Tombstone 누적은 Ch5-05에서 자세히 다룬다.

## ✨ 올바른 이해와 사용

CRDT를 설계할 때 던져야 할 질문은 이렇다.

1. **상태(state)**: 합치는 연산 `⊔`이 무엇인가? `⊔`이 idempotent, commutative, associative한가?
2. **부분 순서(partial order)**: `s1 ⊑ s2`를 어떻게 정의하나? 모든 상태에 대해 `s ⊑ s ⊔ s'`가 성립하는가? (이것이 monotonicity)
3. **수렴(convergence)**: 두 복제본이 서로의 모든 업데이트를 받았을 때 같은 상태에 도달하는가?

이 세 가지가 만족되면 그 데이터 타입은 join-semilattice를 이루고, 자동으로 SEC를 보장한다.

직관적으로 설명하면: 모든 상태를 점으로, `⊑`를 화살표로 그린 그래프를 생각하자. 두 상태 `s1`, `s2`가 있으면 둘을 모두 포함하는 *가장 작은 상태* `s1 ⊔ s2`가 항상 유일하게 존재한다. 어느 노드에서 어떤 순서로 합치든 결국 같은 최상단(LUB, Least Upper Bound)으로 수렴한다.

```
        s1 ⊔ s2 ⊔ s3   ← 모두가 도달하는 수렴점
            ↑
        ┌───┼───┐
        s1  s2  s3    ← 각자의 로컬 상태
            ↑
        s0 (초기 상태)
```

State-based vs Op-based 선택 기준:

- **State-based**: 전체 상태를 주기적으로 동기화. 네트워크 신뢰성이 낮을 때 강함(중복 수신 OK). 큰 상태에는 비효율적.
- **Op-based**: 연산만 전파. 네트워크가 정확히-한-번(exactly-once) 전달을 보장해야 함(혹은 멱등성을 따로 보장). 작은 페이로드.

Yjs, Automerge는 둘의 하이브리드다. 내부적으로는 op 기반이지만 update를 binary로 묶어 전송하고 멱등성을 보장한다.

## 🔬 내부 동작 원리

가장 단순한 CRDT, G-Counter(Grow-only Counter)의 구조를 보자.

```
G-Counter 상태:
  Map<NodeId, Int>  — 각 노드별 카운트

  Node A: {A: 3, B: 5, C: 2}  → value = 10
  Node B: {A: 3, B: 7, C: 2}  → value = 12

merge(s1, s2):
  각 키에 대해 max(s1[k], s2[k])
  → {A: 3, B: 7, C: 2} → value = 12
```

검증:
- **Idempotent**: `merge(s, s) = s`. max(x, x) = x.
- **Commutative**: `merge(s1, s2) = merge(s2, s1)`. max(a, b) = max(b, a).
- **Associative**: `merge(merge(s1, s2), s3) = merge(s1, merge(s2, s3))`. max는 결합적.

세 조건 모두 max라는 *연산 자체*의 성질에서 따라온다. 이것이 핵심이다 — 자료구조의 성질이 아니라 합치는 연산의 대수적 성질이 보장을 만든다.

이제 join-semilattice 정의에서 부분 순서를 끌어내자. `s1 ⊑ s2`를 "모든 키 k에 대해 `s1[k] ≤ s2[k]`"로 정의한다. 그러면:

- `s ⊑ s` (반사성) ✓
- `s1 ⊑ s2 ∧ s2 ⊑ s1 ⇒ s1 = s2` (반대칭성) ✓
- `s1 ⊑ s2 ∧ s2 ⊑ s3 ⇒ s1 ⊑ s3` (추이성) ✓
- 임의의 `s1, s2`에 대해 LUB `s1 ⊔ s2`가 유일하게 존재 ✓

이것이 join-semilattice다. CRDT의 모든 연산은 이 격자 위에서 *위로만* 움직인다(monotonic). 따라서 어떤 순서로 합쳐도 결국 같은 봉우리(수렴 상태)에 도달한다.

## 💻 실전 실험

세 조건을 property-based test로 검증해보자. TypeScript + fast-check.

```typescript
import fc from 'fast-check';

type GCounter = Record<string, number>;

const merge = (a: GCounter, b: GCounter): GCounter => {
  const keys = new Set([...Object.keys(a), ...Object.keys(b)]);
  const result: GCounter = {};
  for (const k of keys) {
    result[k] = Math.max(a[k] ?? 0, b[k] ?? 0);
  }
  return result;
};

const value = (c: GCounter): number =>
  Object.values(c).reduce((a, b) => a + b, 0);

// fast-check generator: 임의의 G-Counter
const arbCounter = fc.dictionary(
  fc.string({ minLength: 1, maxLength: 3 }),
  fc.nat({ max: 1000 })
);

describe('G-Counter는 join-semilattice다', () => {
  test('idempotent: merge(s, s) === s', () => {
    fc.assert(
      fc.property(arbCounter, (s) => {
        expect(merge(s, s)).toEqual(s);
      })
    );
  });

  test('commutative: merge(a, b) === merge(b, a)', () => {
    fc.assert(
      fc.property(arbCounter, arbCounter, (a, b) => {
        expect(merge(a, b)).toEqual(merge(b, a));
      })
    );
  });

  test('associative: merge(merge(a,b),c) === merge(a,merge(b,c))', () => {
    fc.assert(
      fc.property(arbCounter, arbCounter, arbCounter, (a, b, c) => {
        expect(merge(merge(a, b), c)).toEqual(merge(a, merge(b, c)));
      })
    );
  });
});
```

이제 *실제 시나리오*로 수렴을 확인한다. 세 노드가 다른 순서로 같은 연산을 받는다.

```typescript
test('어떤 순서로 머지하든 결과 동일', () => {
  // 세 노드의 로컬 변경
  const a: GCounter = { A: 5, B: 0, C: 0 };
  const b: GCounter = { A: 0, B: 3, C: 0 };
  const c: GCounter = { A: 0, B: 0, C: 7 };

  // Node X는 A→B→C 순으로 받음
  const x = merge(merge(a, b), c);
  // Node Y는 C→A→B 순으로 받음
  const y = merge(merge(c, a), b);
  // Node Z는 B→C→A 순, 그리고 A를 다시 한 번 더 받음(중복)
  const z = merge(merge(merge(merge(b, c), a), a), a);

  expect(x).toEqual(y);
  expect(y).toEqual(z);
  expect(value(x)).toBe(15);
});
```

세 노드 모두 `{A:5, B:3, C:7}`로 수렴, 합 15. 중복 전달, 순서 뒤집힘, 어떤 변형에도 같은 결과. 이것이 SEC의 코드 수준 증명이다.

## 📊 비교와 측정

| 보장 수준 | 정의 | 예 |
|---------|------|---|
| **Linearizability** | 모든 노드가 같은 글로벌 순서로 본다 | Spanner, etcd |
| **Sequential** | 각 클라이언트는 자기 순서대로 보지만 글로벌 순서 있음 | 단일 마스터 DB |
| **Causal** | 인과 관계만 보존, 동시 연산은 다른 순서 가능 | COPS, AntidoteDB |
| **Strong Eventual** | 같은 op 집합을 본 노드는 같은 상태 | CRDT (Yjs, Automerge) |
| **Eventual** | 결국 수렴(언제? 모름) | DynamoDB(LWW) |

CRDT의 자리는 Causal과 Eventual 사이다. Linearizability를 포기하는 대신 *합의 없이* 가용성을 얻고, Eventual보다는 강한 자동 수렴 보장을 얻는다.

```
가용성   ←————————————————————→  일관성
[DynamoDB(LWW)]  [CRDT]  [Causal]  [Spanner]
   약함            ↑        강함     강함
              자동 수렴 보장
              + 모든 상황 가용
```

## 🤔 트레이드오프

**얻는 것**:
- 합의 불필요 → 오프라인 가능, 지연 0
- 자동 수렴 → 머지 충돌 UI 불필요
- 결정적 → 디버깅 용이

**잃는 것**:
- *의미적* 충돌 해결 권한. "동시에 같은 셀을 다른 값으로 썼다" 같은 상황을 CRDT는 자기 규칙대로 해결하지만 그게 사용자 의도와 다를 수 있다.
- 모든 연산을 monotonic하게 표현해야 함. "이 노트를 비우기" 같은 비단조 연산은 tombstone 필요(메모리 폭증).
- Invariant 보장 어려움. "잔액 ≥ 0" 같은 글로벌 불변식은 합의 없이는 못 지킨다.

**언제 쓰지 말아야 하나**: 금융 트랜잭션, 재고 차감, 좌석 예약. 이런 도메인은 강한 일관성이 필요하다. CRDT는 *동시성을 수용해도 의미가 망가지지 않는 도메인*(문서, 노트, 화이트보드, 카운터)에 적합하다.

## 📌 핵심 정리

1. CRDT의 수렴 보장은 **연산이 idempotent + commutative + associative**에서 따라온다.
2. 이 셋이 만족되면 데이터 타입은 **join-semilattice**를 이루고, 자동으로 **Strong Eventual Consistency**가 성립한다.
3. **State-based(CvRDT)**는 상태 전체를 합치고, **Op-based(CmRDT)**는 연산을 전파한다. 둘은 상호 변환 가능.
4. CRDT는 충돌을 "마법처럼" 없애지 않는다 — *미리 정의된 규칙*으로 결정적으로 해결한다.
5. Property-based test로 세 조건을 검증하는 것이 CRDT 구현의 최소 안전망이다.

## 🤔 생각해볼 문제

**Q1.** 다음 카운터는 CRDT인가? 상태는 `int`, 연산은 `set(x)`로 임의의 값을 세팅. 머지는 `max(a, b)`.

> 💡 **해설**: `max`는 idempotent/commutative/associative이므로 *수렴은 한다*. 하지만 사용자 의도와 어긋난다. A가 `set(10)`, B가 `set(5)` 후 머지하면 10이 살고 B의 의도는 무시된다. 게다가 `set(3)` 같은 *감소* 연산은 절대 반영되지 않는다(max니까). 이는 monotonic write만 가능한 LWW의 한 형태로, "CRDT지만 의미적으로 거의 쓸모없는" 사례다. CRDT 설계의 핵심은 수렴 *그리고* 의도 보존이다.

**Q2.** Op-based CRDT를 쓰는데 네트워크가 같은 op를 두 번 전달했다. 이때 적용 함수 `apply(op)`가 멱등하지 않으면 어떤 일이 벌어지나? 멱등성을 보장하는 두 가지 방법은?

> 💡 **해설**: 두 번 적용되면 카운터가 두 번 증가하는 등 상태가 어긋난다. 해결책 1: 각 op에 **고유 ID**를 부여하고 노드가 이미 본 ID 집합을 유지해 중복 거부. 해결책 2: 전송 계층(예: Reliable Causal Broadcast)이 정확히-한-번 전달을 보장. Yjs는 후자에 가깝게 update binary에 노드ID + clock으로 dedupe 정보를 포함시킨다. 두 방법 모두 결국 "본 op를 기억"하는 메타데이터 비용을 치른다.

**Q3.** 두 복제본 A, B가 있다. A는 `+5`를, B는 `+3`을 적용 후 서로의 상태를 받았다. State-based CRDT(G-Counter)와 Op-based CRDT(같은 카운터)에서 각각 네트워크가 전달해야 할 데이터 크기를 비교하라.

> 💡 **해설**: State-based: A는 자기 전체 카운터 맵 `{A:5}`를 보내고, B도 `{B:3}`을 보낸다. 노드 수에 비례한 크기. Op-based: A는 `+5` 한 번, B는 `+3` 한 번만 보낸다. 상수 크기. 네트워크 효율은 op-based가 우월하지만, op-based는 중복/누락에 대응하려면 매 op마다 ID와 causal info를 붙여야 해서 *메타데이터 오버헤드*가 커진다. 작은 op가 많을수록 state-based가 유리해질 수 있고, 큰 상태에 op가 드물면 op-based가 유리하다. Yjs/Automerge는 op-based지만 여러 op를 묶어(batched update) 전송해 양쪽 이점을 취한다.

---

<div align="center">

**[홈으로 🏠](../README.md)** | **[다음: 기본 CRDT 직접 구현 ➡️](./02-basic-crdt-implementation.md)**

</div>
