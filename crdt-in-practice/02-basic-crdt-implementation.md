# 기본 CRDT 직접 구현 — PN-Counter·OR-Set·LWW-Register

## 🎯 핵심 질문

이론을 코드로 옮기는 순간, 추상화 뒤에 숨어있던 구체적 결정이 드러난다. G-Counter는 *증가만* 가능한데 실전에서는 감소가 필요하다. 어떻게 단조성을 깨지 않고 감소를 표현하는가? Set에 "추가했다가 삭제했다가 다시 추가"가 동시에 다른 노드에서 일어나면 결과는? "이 값을 그냥 덮어쓰기"는 CRDT로 가능한가, 그리고 그 한계는 무엇인가? 직접 구현해야만 보이는 함정들을 본다.

## 🔍 왜 이게 존재하는가

라이브러리(Yjs, Automerge)가 텍스트와 JSON을 다 해주는데 왜 기본 CRDT를 손으로 구현해야 하나? 두 가지 이유다.

**첫째, 도메인 모델은 종종 텍스트가 아니다.** 좋아요 카운터, 사용자 태그 집합, 마지막으로 본 페이지, 활성 사용자 목록 — 이런 것들은 Y.Text나 Automerge.from()으로 표현하면 오버킬이다. 직접 만든 PN-Counter나 OR-Set이 훨씬 가볍고 명확하다.

**둘째, CRDT 디버깅은 결국 직접 만들어본 사람이 한다.** Yjs의 Y.Map이 이상하게 동작할 때, "동시 set 시 ConflictRegister가 어떤 결정을 내리는가"를 추적하려면 LWW-Register 한 번은 손으로 짜본 경험이 필요하다.

PN-Counter, OR-Set, LWW-Register는 CRDT의 "리스코프 삼총사"다. 거의 모든 더 복잡한 CRDT(Y.Map, Automerge의 list)는 이 셋의 변형 혹은 조합으로 환원된다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "PN-Counter는 그냥 int 두 개 있으면 된다."**
순진하게 `{positive: int, negative: int}`로 하면 단일 노드에서는 작동하지만 다중 노드 머지에서 망가진다. 각 *노드별로* P와 N 맵을 유지해야 한다.

**오해 2: "Set은 추가 집합과 삭제 집합 두 개면 된다."**
2P-Set은 이렇게 만들지만 "한 번 삭제된 원소는 영원히 추가 불가"라는 끔찍한 한계가 있다. OR-Set이 등장한 이유.

**오해 3: "LWW-Register는 단순하고 안전하다."**
타임스탬프가 동률일 때(특히 시계 어긋남이 있을 때) 결과가 비결정적이 된다. 노드 ID를 tiebreaker로 써야 하고, 그것도 결국 한쪽 노드의 의도를 버리는 셈이다.

**오해 4: "merge는 그냥 두 상태를 합치면 된다."**
머지가 idempotent하지 않으면 같은 update를 두 번 받았을 때 값이 바뀐다. merge() 함수 작성 시 첫째로 확인할 것: `merge(s, s) === s`인가.

## ✨ 올바른 이해와 사용

세 CRDT의 핵심 아이디어:

| CRDT | 핵심 트릭 | 단조성 보장 |
|------|----------|------------|
| **PN-Counter** | P맵과 N맵을 분리, 각각 G-Counter | 둘 다 grow-only |
| **OR-Set** | 각 추가에 unique tag 부여, 삭제는 *본 tag*만 제거 | tag 집합은 grow-only |
| **LWW-Register** | (timestamp, nodeId, value) 튜플, 큰 쪽 승리 | timestamp 단조 증가 |

공통 패턴: **메타데이터를 추가해서 *상태 공간을 늘리고* 그 공간에서 단조 증가만 하도록 만든다.** 우리가 보는 `value()`는 그 상태에서 유도된 *뷰*다. 상태 자체는 항상 위로만 간다.

## 🔬 내부 동작 원리

### PN-Counter

```
상태: { P: Map<NodeId, Int>, N: Map<NodeId, Int> }
value() = sum(P.values) - sum(N.values)

increment(nodeId): P[nodeId] += 1
decrement(nodeId): N[nodeId] += 1
merge(a, b):
  P = mergeGCounter(a.P, b.P)
  N = mergeGCounter(a.N, b.N)
```

P와 N이 각각 grow-only이므로 PN-Counter도 단조. 감소는 "N을 늘림"으로 표현되어 *상태 공간에서는 증가*다.

### OR-Set (Observed-Remove Set)

```
상태: Map<Element, Set<Tag>>  + Set<Tag>(삭제된 tag들)

add(e): 새 tag t 생성, elements[e].add(t)
remove(e): tombstones ∪= elements[e]  (현재 본 모든 tag를 무덤에)
contains(e): elements[e] - tombstones 이 비어있지 않음

merge(a, b):
  elements: 키별로 tag 집합 합치기
  tombstones: 두 집합 합치기
```

핵심: 삭제는 "지금 내가 본 tag들만" 묻는다. 동시에 다른 노드가 *새 tag로 add*하면 그 tag는 tombstone에 없으므로 살아남는다 → "동시 add+remove에서 add 승리".

```
시나리오:
  초기: 둘 다 비어있음
  Node A: add("apple") → tag a1 생성 → {apple: {a1}}
  Node B: A의 상태를 받아 add("apple") 다시 → tag b1 → {apple: {a1, b1}}
  Node B: remove("apple") → tombstones += {a1, b1}
  Node A: 동시에 add("apple") 다시 → tag a2 → {apple: {a1, a2}}

머지:
  elements[apple] = {a1, a2, b1}
  tombstones = {a1, b1}
  살아남은 tag: {a2}  → contains("apple") = true
```

### LWW-Register

```
상태: { value: T, timestamp: long, nodeId: string }

write(v, ts, nid):
  if (ts, nid) > (this.ts, this.nid):  // 사전식 비교
    value = v; timestamp = ts; nodeId = nid

merge(a, b):
  (a.ts, a.nid) > (b.ts, b.nid) ? a : b
```

`(timestamp, nodeId)` 튜플의 사전식 비교가 join이다. 노드 ID로 tiebreak해서 결정성 확보.

## 💻 실전 실험

### TypeScript 구현 — PN-Counter

```typescript
type NodeId = string;
type GCounter = Map<NodeId, number>;

class PNCounter {
  constructor(
    private nodeId: NodeId,
    private P: GCounter = new Map(),
    private N: GCounter = new Map(),
  ) {}

  increment(n: number = 1): void {
    if (n < 0) throw new Error('use decrement');
    this.P.set(this.nodeId, (this.P.get(this.nodeId) ?? 0) + n);
  }

  decrement(n: number = 1): void {
    if (n < 0) throw new Error('use increment');
    this.N.set(this.nodeId, (this.N.get(this.nodeId) ?? 0) + n);
  }

  value(): number {
    const sum = (m: GCounter) =>
      [...m.values()].reduce((a, b) => a + b, 0);
    return sum(this.P) - sum(this.N);
  }

  merge(other: PNCounter): void {
    const mergeMap = (a: GCounter, b: GCounter) => {
      for (const [k, v] of b) {
        a.set(k, Math.max(a.get(k) ?? 0, v));
      }
    };
    mergeMap(this.P, other.P);
    mergeMap(this.N, other.N);
  }
}
```

### Kotlin 구현 — OR-Set

```kotlin
import java.util.UUID

class ORSet<T>(private val nodeId: String) {
    private val elements: MutableMap<T, MutableSet<String>> = mutableMapOf()
    private val tombstones: MutableSet<String> = mutableSetOf()

    fun add(e: T) {
        val tag = "${nodeId}:${UUID.randomUUID()}"
        elements.getOrPut(e) { mutableSetOf() }.add(tag)
    }

    fun remove(e: T) {
        elements[e]?.let { tags ->
            tombstones.addAll(tags)
        }
    }

    fun contains(e: T): Boolean {
        val tags = elements[e] ?: return false
        return tags.any { it !in tombstones }
    }

    fun values(): Set<T> =
        elements.entries
            .filter { (_, tags) -> tags.any { it !in tombstones } }
            .map { it.key }
            .toSet()

    fun merge(other: ORSet<T>) {
        for ((e, tags) in other.elements) {
            elements.getOrPut(e) { mutableSetOf() }.addAll(tags)
        }
        tombstones.addAll(other.tombstones)
    }
}
```

### Property-based test — OR-Set의 핵심 보장

```typescript
import fc from 'fast-check';

// 가짜 OR-Set 인터페이스 (위 Kotlin 코드의 TS 포팅 가정)
declare class ORSet {
  constructor(nodeId: string);
  add(e: string): void;
  remove(e: string): void;
  contains(e: string): boolean;
  merge(o: ORSet): void;
  clone(): ORSet;
}

test('동시 add + remove에서 add가 이긴다', () => {
  const a = new ORSet('A');
  const b = new ORSet('B');

  a.add('apple');
  b.merge(a);  // B도 apple 본 상태

  // 동시 시나리오: A는 apple 다시 추가, B는 삭제
  a.add('apple');  // A에 새 tag
  b.remove('apple');  // B는 자기가 본 tag만 무덤에

  // 머지
  a.merge(b);
  b.merge(a);

  expect(a.contains('apple')).toBe(true);
  expect(b.contains('apple')).toBe(true);
});

test('어떤 op 순서에도 두 복제본 수렴 (property)', () => {
  type Op =
    | { type: 'add'; e: string }
    | { type: 'remove'; e: string };

  const arbOp = fc.oneof(
    fc.record({ type: fc.constant('add'), e: fc.string({ minLength: 1, maxLength: 3 }) }),
    fc.record({ type: fc.constant('remove'), e: fc.string({ minLength: 1, maxLength: 3 }) }),
  );

  fc.assert(fc.property(
    fc.array(arbOp, { maxLength: 50 }),
    fc.array(arbOp, { maxLength: 50 }),
    (opsA, opsB) => {
      const a = new ORSet('A');
      const b = new ORSet('B');
      opsA.forEach(o => o.type === 'add' ? a.add(o.e) : a.remove(o.e));
      opsB.forEach(o => o.type === 'add' ? b.add(o.e) : b.remove(o.e));

      a.merge(b);
      b.merge(a);

      // 같은 원소 집합인가
      expect([...a.values()].sort()).toEqual([...b.values()].sort());
    }
  ));
});
```

이 두 테스트가 통과하면 OR-Set 구현이 핵심 불변식을 지킨다는 강한 보장이다.

### LWW-Register와 그 함정

```typescript
class LWWRegister<T> {
  constructor(
    private nodeId: string,
    public value: T,
    public ts: number = 0,
  ) {}

  write(v: T, ts: number = Date.now()): void {
    if (this.compare(ts, this.nodeId, this.ts, this.nodeId) > 0 || ts > this.ts) {
      this.value = v;
      this.ts = ts;
    }
  }

  private compare(t1: number, n1: string, t2: number, n2: string): number {
    if (t1 !== t2) return t1 - t2;
    return n1.localeCompare(n2);
  }

  merge(other: LWWRegister<T>): void {
    if (other.ts > this.ts ||
        (other.ts === this.ts && other.nodeId > this.nodeId)) {
      this.value = other.value;
      this.ts = other.ts;
      this.nodeId = other.nodeId;
    }
  }
}
```

**함정 시연**: A의 시계가 1분 빠르다. B가 "important note"를 write, A가 동시에 "draft"를 write. A의 ts가 더 크다. 머지 후 "important note"가 사라진다. LWW는 *데이터 손실*이 디자인된 동작이다.

## 📊 비교와 측정

| CRDT | 상태 크기 | 머지 비용 | 메타데이터/op | 적합 도메인 |
|------|---------|---------|--------------|------------|
| G-Counter | O(N) (노드 수) | O(N) | 없음 | 좋아요, 조회수 |
| PN-Counter | O(N) × 2 | O(N) | 없음 | 잔액(주의), 재고 |
| 2P-Set | O(원소 수) | O(원소 수) | 없음 | 한 번 삭제 후 재추가 없는 집합 |
| **OR-Set** | O(원소 × tag) | O(원소 × tag) | tag(UUID 등) | 일반 집합 |
| LWW-Register | O(1) | O(1) | timestamp+nodeId | 단순 값 (충돌 시 손실 OK) |
| MV-Register | O(동시 쓰기 수) | O(동시 수) | 벡터시계 | "동시 쓰기를 모두 보존" |

OR-Set의 비용 폭증을 보자: 원소 e를 1000번 add/remove 반복하면 elements[e]에 1000 tag, tombstones에 1000 tag가 쌓인다. 실제 값은 "있다 or 없다" 한 비트인데 메타데이터는 16KB. 이것이 Ch5-05에서 다룰 tombstone 문제의 시작.

## 🤔 트레이드오프

**PN-Counter**: 단순함의 대가로 음수 잔액 허용 — 잔액 검증이 필요한 도메인엔 부적합. "결제는 양수만"이라는 invariant를 강제할 수 없다.

**OR-Set**: 의미적으로 가장 만족스럽지만(동시 add/remove 시 add 승) 메타데이터가 op 수에 선형으로 증가. 빈번한 add/remove 워크로드에선 압축/GC 필수.

**LWW-Register**: 가장 가볍지만 데이터 손실. 시계 정확도에 의존. 노드 ID tiebreak로 결정성은 확보하지만 *공정성*은 깨진다("Z" 노드는 항상 진다).

**선택 가이드**:
- 카운트가 음수 가능하고 정확해야 함 → PN-Counter
- 집합인데 한 번 지운 건 다시 추가 안 함 → 2P-Set (작음)
- 일반 집합 → OR-Set (+ GC 전략 필수)
- 단순 값, 손실 OK → LWW
- 동시 쓰기를 모두 보고 싶음 → MV-Register

## 📌 핵심 정리

1. **PN-Counter** = G-Counter 두 개. 감소를 "N 증가"로 환원해 단조성 유지.
2. **OR-Set**의 핵심은 unique tag: 추가는 새 tag를 만들고 삭제는 *본 tag만* 무덤에 보낸다. 동시 add+remove에서 add가 살아남는다.
3. **LWW-Register**는 가장 단순하지만 *데이터 손실이 디자인된* CRDT. 시계 정확도와 tiebreak 규칙에 의존.
4. CRDT 구현의 첫 번째 안전망은 **property-based test**: idempotent/commutative/associative + 도메인 불변식.
5. 메타데이터 비용은 운영 단계의 *진짜 적*이다. OR-Set 같은 CRDT는 GC 없이는 production에 못 올린다.

## 🤔 생각해볼 문제

**Q1.** "잔액이 음수가 되면 안 된다"는 invariant를 가진 결제 시스템에 PN-Counter를 쓸 수 있나? 못 쓴다면 왜?

> 💡 **해설**: 못 쓴다. CRDT는 *로컬에서 결정*하는데 invariant는 *글로벌 상태*에 대한 것이다. A 노드와 B 노드가 각각 잔액 100을 보고 동시에 -80, -80을 decrement하면 둘 다 로컬에선 +20으로 보이지만 머지하면 -60이 된다. invariant를 지키려면 결국 합의(2PC, Raft) 또는 *보존적 한도*(escrow: 각 노드에 잔액의 일부를 미리 배분) 같은 추가 메커니즘이 필요하다. Bounded counter라는 CRDT 변형이 이를 다루지만 결국 한도 분배 시 통신이 필요해 순수 CRDT는 아니다.

**Q2.** OR-Set에서 같은 원소를 1만 번 add/remove 반복했다. tombstones는 1만 개의 tag를 갖고 있다. 한 노드가 새 클라이언트로 처음 연결될 때 전체 상태를 받는다. 무엇이 문제이고 어떻게 해결하나?

> 💡 **해설**: 문제는 두 가지다. (1) 네트워크 비용: 1만 개 tag(각 ~30바이트) = 300KB를 한 비트짜리 정보를 위해 전송. (2) 메모리: 클라이언트가 그 모두를 들고 있어야 한다. 해결책: **causal stability 기반 GC**. 모든 활성 노드가 "tag T를 본 후의 상태"를 봤다고 확신되면 그 tag와 관련된 tombstone을 안전하게 제거할 수 있다. 또는 **snapshot + truncation**: 주기적으로 "현재 living set"을 압축한 스냅샷을 만들고 그 이전 메타데이터는 버린다. 단, 오프라인 노드가 너무 오래 떨어져 있다가 돌아오면 그가 보낸 stale op는 거부해야 한다(snapshot 이전 시점의 op).

**Q3.** LWW-Register 두 개가 같은 (timestamp, nodeId, value="x"), (timestamp, nodeId, value="y")를 갖고 있다. 같은 ts/nodeId인데 value가 다르다. 이건 가능한가? 가능하다면 어떻게 처리?

> 💡 **해설**: 정상적으로는 불가능하다. 같은 노드가 같은 시점에 두 값을 동시에 쓸 수 없으니까. 발생한다면 (a) 시스템 시계가 뒤로 갔거나 (b) 노드 ID 충돌(두 클라이언트가 같은 ID 사용) 같은 *시스템 violation*이다. 처리는 도메인 정책이다 — value를 사전식으로 비교해 tiebreak하거나, 둘 다 보존하는 MV-Register로 격상하거나, 운영 에러로 알람을 보내거나. 핵심 교훈: nodeId가 정말로 unique한지(UUID, persistent local key)를 보장하는 것이 LWW 안전성의 전제 조건이다. Yjs의 clientID 충돌 이슈가 실제 production에서 발생한 적이 있다(브라우저 localStorage 복제 시).

---

<div align="center">

**[⬅️ 이전: CRDT 복습](./01-crdt-review.md)** | **[다음: 텍스트 CRDT ➡️](./03-text-crdt.md)**

</div>
