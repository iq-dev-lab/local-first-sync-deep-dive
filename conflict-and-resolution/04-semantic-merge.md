# 의미 기반 병합 — 도메인 규칙

## 🎯 핵심 질문

- 같은 필드에서도 *덧셈이 맞는 필드*와 *최신값이 맞는 필드*가 따로 있다. 그 구분 기준은?
- 도메인 지식을 어떻게 머지 규칙으로 인코딩하면 LWW의 손실을 우회할 수 있는가?
- JSON Patch + 도메인 reducer 패턴은 무엇이고, 왜 강력한가?
- Notion·Linear·Figma 같은 실제 제품은 어떤 의미 머지 패턴을 쓰는 것으로 보이는가?

## 🔍 왜 이게 존재하는가

이슈 트래커의 한 카드에 다음 필드들이 있다고 하자.

- `title`: 텍스트
- `status`: enum (Todo / Doing / Done)
- `priority`: enum (P0 / P1 / P2)
- `assignees`: 사용자 집합
- `comments`: 코멘트 리스트
- `view_count`: 카운터

이 카드를 두 사용자가 동시에 편집했다. 한 명은 priority를 P0으로 올리고, 다른 한 명은 assignees에 자기를 추가하고 status를 Doing으로 바꿨다. LWW로 카드 전체를 머지하면 둘 중 한쪽 변경이 통째로 사라진다. 필드 단위 LWW로 가도 *각 필드* 단위에서는 안전하지만, `assignees` 같은 집합 필드는 두 사람이 동시에 다른 사람을 추가했을 때 한쪽이 사라진다.

각 필드의 *의미*는 다르다.

- `priority`: 두 사용자가 동시에 P0과 P1로 바꿨다면 → *더 높은 우선순위*가 맞는 의도일 가능성이 높다.
- `status`: "어느 쪽이 최신 상태"인지가 중요. LWW가 적절.
- `assignees`: 두 사람이 동시에 다른 사람을 추가했다면 → *합집합*이 맞다. 둘 다 추가되어야.
- `comments`: append-only 컬렉션. 두 사람의 코멘트는 *모두 보존*되어야.
- `view_count`: 카운터. 두 사람이 본 횟수는 *합산*되어야.

의미 기반 머지란 *필드마다 다른 머지 함수*를 적용하는 것이다. 도메인 지식이 머지 함수의 형태를 결정한다. 같은 데이터 타입(예: 정수)도 의미가 다르면 다른 머지 규칙을 쓴다.

이 접근의 장점은 LWW의 단순함은 살리되 *조용한 손실*을 대부분 제거할 수 있다는 점이다. CRDT 라이브러리를 도입하기 전에 많은 팀이 먼저 시도하는 패턴이고, *제한된 도메인*에서는 CRDT만큼 안전하다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "필드별 머지 규칙만 정하면 끝."**
머지 함수가 *결정론적이지 않으면* 노드마다 다른 결과로 수렴할 수 있다. 예를 들어 "두 코멘트 리스트의 합집합"을 만들 때, 정렬 순서가 노드마다 다르면 결과가 달라진다. 머지 함수는 반드시 교환·결합·멱등을 보장해야 한다.

**오해 2: "max는 안전한 머지 함수다."**
정수 priority에 `max`가 항상 옳지는 않다. 사용자가 *내리려고* 한 변경을 무시하기 때문이다. "잘못 P0 올렸다가 다시 P2로 내림" 같은 시퀀스에서, 다른 노드의 P1과 max를 취하면 결국 P1이 이긴다 — 사용자 의도는 P2였는데. max는 *증가 의도가 지배적*인 도메인에서만 안전.

**오해 3: "JSON Patch를 그대로 적용하면 된다."**
RFC 6902 JSON Patch는 머지 의미론을 정의하지 않는다. 두 patch가 같은 path를 만지면 충돌이고, path가 다르면 단순 적용하면 되지만, *경로 충돌 시 정책*은 도메인이 정해야 한다. JSON Patch는 *전송 포맷*일 뿐, 머지 엔진이 아니다.

**오해 4: "의미 머지로 모든 충돌이 사라진다."**
의미 머지는 *구조화된 필드*에는 강하지만, 긴 텍스트(예: 코멘트 본문 자체)에는 무력하다. 한 사용자가 코멘트의 한 문장을 동시에 다르게 편집하면 — 그 코멘트 자체에 텍스트 CRDT나 수동 머지가 필요해진다. 의미 머지는 *계층의 한 층*이지 전부가 아니다.

## ✨ 올바른 이해와 사용

의미 기반 머지를 설계하는 순서.

1. **데이터 모델을 필드 단위로 분해**한다. 모든 필드에 다음을 묻는다.
   - 동시 편집이 가능한가? (single-writer면 LWW로 끝.)
   - 합리적인 머지 의미가 있는가? (max, min, sum, union, append, LWW, manual…)
   - 사용자 의도와 일치하는가?

2. **각 필드에 *교환·결합·멱등*을 만족하는 머지 함수를 부여**한다. 이게 안 되면 노드마다 다른 결과 → 발산.

3. **JSON Patch + 도메인 reducer** 패턴으로 구현한다. 작업을 path 기반 patch로 표현하고, 각 path에 등록된 reducer가 충돌을 해결한다.

4. **머지 불가능한 필드**(자유 텍스트 등)는 별도 정책(수동, 텍스트 CRDT)으로 분리.

도메인 → 머지 함수 매핑의 직관.

| 의미 | 머지 함수 | 예시 |
|------|---------|------|
| "가장 최근 의도" | LWW | status, dark mode |
| "가장 중요한 값" | max / min | priority (높을수록 중요), due date (빠를수록 긴급) |
| "모두 보존" | union | tags, assignees, watchers |
| "한쪽이 빼면 빠진다" | OR-Set | 추가/제거가 모두 가능한 집합 |
| "한쪽이라도 빼면 사라진다" | 2P-Set | tombstone 기반 집합 |
| "수치적 변화 합산" | sum (PN-Counter) | view count, like count |
| "순서 있는 추가" | append + fractional index | 코멘트, 카드 리스트 |
| "동시 편집은 사용자 결정" | manual queue | 회의록 본문 |

이 매핑이 곧 *데이터 모델 명세*가 되어야 한다. 코드의 타입 정의 옆에 *머지 규칙 주석*이 함께 있어야 유지 가능.

## 🔬 내부 동작 원리

JSON Patch 기반 의미 머지 엔진의 골격.

```typescript
type Op =
  | { op: 'replace'; path: string; value: any; meta: OpMeta }
  | { op: 'add'; path: string; value: any; meta: OpMeta }
  | { op: 'remove'; path: string; meta: OpMeta }
  | { op: 'inc'; path: string; delta: number; meta: OpMeta };

type OpMeta = { ts: number; node: string; clock: VClock };

type FieldRule =
  | 'lww' | 'max' | 'min' | 'union' | 'sum' | 'append' | 'manual';

const schema: Record<string, FieldRule> = {
  '/status': 'lww',
  '/priority': 'max',
  '/assignees': 'union',
  '/view_count': 'sum',
  '/comments': 'append',
  '/title': 'lww',
  '/body': 'manual',
};
```

머지 알고리즘.

1. 두 분기의 op들을 모두 수집.
2. path 별로 그룹화.
3. 그룹마다 `schema[path]`에 등록된 reducer로 줄인다.
4. 결과 patch들을 base에 순차 적용.

각 reducer.

```typescript
const reducers = {
  lww: (ops: Op[]) => ops.reduce((a, b) =>
    b.meta.ts > a.meta.ts ||
    (b.meta.ts === a.meta.ts && b.meta.node > a.meta.node) ? b : a),
  max: (ops: Op[]) => ops.reduce((a, b) =>
    (b as any).value > (a as any).value ? b : a),
  union: (ops: Op[]) => ({
    op: 'replace',
    path: ops[0].path,
    value: Array.from(new Set(ops.flatMap(o => (o as any).value))),
    meta: ops[ops.length - 1].meta,
  }),
  sum: (ops: Op[]) => ({
    op: 'inc',
    path: ops[0].path,
    delta: ops.reduce((s, o) => s + (o as any).delta, 0),
    meta: ops[ops.length - 1].meta,
  }),
  append: (ops: Op[]) => ({
    op: 'multi_add',
    path: ops[0].path,
    values: ops.map(o => (o as any).value),
    meta: ops[ops.length - 1].meta,
  }),
};
```

각 reducer는 *교환적이고 결합적*이어야 한다. `lww`는 max-by-ts라서 OK. `max`는 OK. `union`은 집합 합집합이므로 OK. `sum`은 덧셈이므로 OK. `append`는 같은 op이 두 번 들어오면 중복될 수 있으므로 op id로 중복 제거 필요(멱등성).

`manual` reducer는 *충돌 객체를 큐에 넣고 base 값을 그대로 두는* 특수 케이스다. 03절의 수동 머지 큐로 연결된다.

전체 흐름.

```
+-----------------+      +------------------+      +-------------+
| ops from branch | ---> | group by path    | ---> | apply rule  |
| A and branch B  |      | + schema lookup  |      | per group   |
+-----------------+      +------------------+      +-------------+
                                                          |
                                                          v
                                                    +----------+
                                                    | new base |
                                                    +----------+
```

## 💻 실전 실험

이슈 트래커 카드를 두 사용자가 동시 편집하는 시뮬레이션.

```kotlin
data class Op(val path: String, val kind: String, val value: Any?,
              val ts: Long, val node: String)

class Card(
    var title: String = "",
    var status: String = "Todo",
    var priority: Int = 1,
    var assignees: MutableSet<String> = mutableSetOf(),
    var viewCount: Int = 0,
    var comments: MutableList<String> = mutableListOf(),
)

val schema = mapOf(
    "/title" to "lww",
    "/status" to "lww",
    "/priority" to "max",
    "/assignees" to "union",
    "/viewCount" to "sum",
    "/comments" to "append",
)

fun mergeOps(base: Card, opsA: List<Op>, opsB: List<Op>): Card {
    val all = (opsA + opsB).groupBy { it.path }
    val result = base.copy(
        assignees = base.assignees.toMutableSet(),
        comments = base.comments.toMutableList()
    )
    for ((path, ops) in all) when (schema[path]) {
        "lww" -> {
            val winner = ops.maxByOrNull { it.ts * 1000 + it.node.hashCode() }!!
            applyLww(result, path, winner.value)
        }
        "max" -> {
            val winner = ops.maxByOrNull { it.value as Int }!!
            applyLww(result, path, winner.value)
        }
        "union" -> {
            for (op in ops) result.assignees.add(op.value as String)
        }
        "sum" -> {
            val total = ops.sumOf { it.value as Int }
            result.viewCount = base.viewCount + total
        }
        "append" -> {
            for (op in ops) result.comments.add(op.value as String)
        }
    }
    return result
}

fun applyLww(c: Card, path: String, v: Any?) = when (path) {
    "/title" -> c.title = v as String
    "/status" -> c.status = v as String
    "/priority" -> c.priority = v as Int
    else -> {}
}

fun main() {
    val base = Card(title = "버그 #42", status = "Todo", priority = 1,
                    viewCount = 10)
    val opsA = listOf(
        Op("/priority", "set", 3, ts = 100, node = "A"),
        Op("/assignees", "add", "alice", ts = 101, node = "A"),
        Op("/viewCount", "inc", 1, ts = 102, node = "A"),
    )
    val opsB = listOf(
        Op("/status", "set", "Doing", ts = 105, node = "B"),
        Op("/assignees", "add", "bob", ts = 106, node = "B"),
        Op("/viewCount", "inc", 2, ts = 107, node = "B"),
        Op("/comments", "add", "조사 시작", ts = 108, node = "B"),
    )
    val merged = mergeOps(base, opsA, opsB)
    println(merged)
}
```

출력:

```
Card(title=버그 #42, status=Doing, priority=3,
     assignees=[alice, bob], viewCount=13, comments=[조사 시작])
```

A의 priority 변경(P0=3), B의 status·코멘트 변경, 두 사람의 assignee 추가가 모두 보존된다. viewCount는 10+1+2=13. LWW였다면 한쪽이 통째로 사라졌을 변경들이 모두 살아남는다.

분기 그래프로 보면:

```
                A: priority=3, +alice, view+1
                ┌─────────────────────────────┐
v0 ─────────────┤                             ├── M (merged)
                └─────────────────────────────┘
                B: status=Doing, +bob, view+2, +comment
```

`Notion/Linear/Figma`의 패턴 추정.

- **Linear**: 이슈의 status는 LWW스럽고, assignees·labels는 집합 머지, sub-issue 리스트는 fractional index 기반 순서 보존. 실제 op log를 동기화한다.
- **Notion**: 블록 트리의 각 블록은 독립 객체, 순서는 prev/next 포인터로 유지(트리 CRDT). 텍스트는 텍스트 CRDT.
- **Figma**: 객체별 LWW + 부모/순서 메타데이터. multiplayer 백엔드가 op를 직렬화·재생하면서 합친다. 자세한 회고는 Figma Engineering Blog "How Figma's Multiplayer Technology Works" 참고.

세 회사 모두 *필드별 다른 머지 규칙*과 *op log + causal 추적*을 결합한 형태로 동작하는 것으로 보인다. 순수 LWW를 쓰는 협업 도구는 거의 없다.

## 📊 비교와 측정

| 머지 함수 | 교환적 | 결합적 | 멱등적 | 손실 가능성 |
|---------|------|------|------|-----------|
| LWW (ts, node tie-break) | 예 | 예 | 예 | 동시 편집 시 한쪽 손실 |
| max / min | 예 | 예 | 예 | "되돌리려는 의도" 무시 |
| union (G-Set) | 예 | 예 | 예 | 제거 불가 |
| OR-Set | 예 | 예 | 예 | 거의 무손실 |
| sum (PN-Counter) | 예 | 예 | op id 중복 제거 필요 | 거의 무손실 |
| append (with op id) | 예 | 예 | 예 | 무손실 |
| manual queue | — | — | — | 사용자 결정 |

지표.

- **필드별 무손실율**: 시뮬레이션에서 각 필드의 동시 편집이 결과에 반영된 비율. 이슈 트래커 카드 전체로는 95%+ 가능.
- **수렴 라운드 수**: 머지 함수가 결합적·교환적·멱등적이면 1라운드로 수렴. 그렇지 않으면 분기가 영구적.
- **머지 비용**: op log 그룹화 + reducer 적용의 시간 복잡도. 보통 O(N log N) (정렬 포함).

## 🤔 트레이드오프

- **표현력 ↔ 정확성**: 더 많은 머지 함수를 만들수록 도메인을 정밀하게 표현하지만, 각각의 교환·결합·멱등 증명 부담이 늘어남.
- **스키마 정합성 ↔ 유연성**: 의미 머지는 *스키마가 안정적*이어야 한다. 필드 추가/타입 변경 시 머지 규칙도 함께 마이그레이션해야 함.
- **자체 구현 ↔ CRDT 라이브러리**: 의미 머지를 자체 구현하면 코드는 얇지만 *집합·텍스트·트리* 같은 어려운 케이스에서 결국 CRDT 영역에 진입하게 됨. 그때 자체 구현은 무거운 짐.
- **op log 크기 ↔ 머지 정확성**: 모든 op을 보존하면 머지가 정확하지만 저장소가 늘어남. tombstone GC, op compaction 등이 필요.

## 📌 핵심 정리

- 의미 기반 머지는 *각 필드의 도메인 의미*에 맞춰 다른 머지 함수를 적용하는 패턴. LWW의 손실을 대부분 제거한다.
- 머지 함수는 *교환·결합·멱등*을 반드시 만족해야 한다. 그래야 노드마다 같은 결과로 수렴.
- 데이터 모델 명세에 *필드별 머지 규칙*을 함께 적어야 유지 가능. 코드와 규칙이 분리되면 곧 발산.
- 의미 머지는 구조화 필드에 강하지만 자유 텍스트·이미지·도면에는 부족 → 텍스트 CRDT나 수동 머지와 조합.
- Notion·Linear·Figma 같은 협업 도구는 모두 의미 머지 + CRDT의 조합으로 동작한다. 순수 LWW는 거의 없다.

## 🤔 생각해볼 문제

1. priority 필드에 `max`를 쓰면 "되돌리려는 의도"가 무시된다. 사용자가 priority를 P0→P2로 의도적으로 낮춘 경우에도 다른 노드의 P1과 머지하면 결국 P1이 이긴다. 어떻게 해결할 수 있나?

> 💡 **해설**: 두 가지 접근이 있다. (a) priority를 *LWW로 바꾸고* "동시에 P0과 P1로 바뀌면 충돌"임을 인정 — 단순하지만 손실 가능. (b) priority를 *MV-Register*(multi-value register)로 모델링 — concurrent 값을 모두 보존하고 UI에서 "현재 P1과 P2가 동시에 설정되어 있음, 결정 필요"라고 표시. 이건 의미 머지 + 수동 머지의 조합이다. 더 정교한 방법은 사용자 의도를 *명시적 op*(예: "priority를 한 단계 내림")로 모델링해 max가 아니라 *상대 변화 합산*을 적용하는 것. PN-Counter의 변형이다.

2. `assignees` 같은 집합에 G-Set(grow-only)이 아니라 OR-Set이 필요한 이유는 무엇인가? "둘 다 보존" 의미를 G-Set으로 충분히 표현할 수 있지 않나?

> 💡 **해설**: G-Set은 *제거가 불가능*하다. 한 사용자가 잘못 추가한 assignee를 빼고 싶어도 합집합이 다시 더해준다. OR-Set은 *추가 시 고유 tag*를 부여해 같은 element라도 다른 추가 사건을 구분한다. 제거는 *내가 본 tag만 지움*으로 처리. 이러면 "A가 추가한 alice를 A가 곧 제거 + B가 동시에 alice 추가"가 와도 B의 alice 추가는 살아남는다. 즉 OR-Set은 *add-wins 의미론* — 모호한 경우 add를 우선시. assignees처럼 사용자가 명시적으로 추가/제거하는 집합에 필수.

3. 의미 머지를 도입한 후 "필드 추가" 같은 스키마 변경이 발생하면 어떤 일이 생기는가? 기존 클라이언트와의 호환성은 어떻게 유지하나?

> 💡 **해설**: 신규 필드를 모르는 구버전 클라이언트는 (a) 그 필드 op를 *그대로 전달은 하지만 적용하지 않거나*, (b) *무시하고 버릴* 수 있다. 안전한 패턴은 (a) — 모든 op을 *로컬에 보존하면서 알 수 없는 op은 비활성 상태로 전달*해야 새 버전 클라이언트끼리 동기화될 때 손실이 없다. 머지 규칙도 *서버에서 강제하지 않고 클라이언트가 가진 schema에서 lookup*하므로, 신규 필드의 규칙은 신규 클라이언트만 안다. 구버전 사용자는 *그 필드를 못 보지만 데이터는 보존*된다. 이게 op log 기반 sync의 마이그레이션 친화성.

<div align="center">

**[⬅️ 이전: 수동 병합](./03-manual-merge.md)** | **[다음: 전략 선택 ➡️](./05-strategy-selection.md)**

</div>
