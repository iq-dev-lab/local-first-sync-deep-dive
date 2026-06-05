# 전략 선택 — 데이터 성격별 가이드

## 🎯 핵심 질문

- "이 필드에 어떤 머지 전략을 써야 하나?"를 빠르게 결정하는 트리는 어떻게 생겼나?
- 카운터, 텍스트, 집합, 순서 리스트, 중첩 구조 — 각각의 *기본 추천*은 무엇인가?
- 단일 권한 필드에 LWW가 *정말* OK인 조건은?
- 이 결정 트리가 어떻게 Ch5의 CRDT로 자연스럽게 이어지는가?

## 🔍 왜 이게 존재하는가

지금까지 본 전략들 — LWW, 수동 머지, 의미 머지 — 은 각각 *적절한 영역*이 있다. 그러나 실제 앱은 한 가지 데이터 타입만 다루지 않는다. 한 화면의 한 객체 안에서도 필드마다 적절한 전략이 다르다. 이슈 카드의 priority와 본문은 같은 카드 안에 있지만 머지 정책은 완전히 다르다.

따라서 *데이터의 성격을 분석해 전략을 매핑하는 결정 트리*가 필요하다. 이 트리는 두 가지 역할을 한다.

1. **설계 시점**: 새 필드를 추가할 때 어떤 머지 정책을 부여할지 결정.
2. **마이그레이션 시점**: 기존 LWW 필드가 손실을 일으키고 있다면 어떤 정책으로 옮길지 결정.

트리의 잎(leaf)에 있는 정책들은 대부분 *CRDT 카탈로그*의 항목과 일치한다 — PN-Counter, OR-Set, Yjs/Automerge 텍스트 CRDT, RGA, fractional indexing, JSON CRDT. 즉 이 챕터의 결정 트리가 곧 Ch5에서 다룰 각 CRDT의 사용 사례 표가 된다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "모든 필드에 CRDT를 쓰면 안전하다."**
CRDT는 *기본*값이 아니다. single-writer 필드, 불변 메타데이터, 짧은 enum에는 과한 메타데이터 비용을 발생시킨다. 단순한 LWW가 적절한 자리가 분명히 있다.

**오해 2: "한 라이브러리(Yjs)를 도입하면 모든 데이터 타입이 풀린다."**
Yjs/Automerge는 다양한 CRDT를 묶어 제공하지만, 카운터·집합·트리는 별개의 구조다. 각 구조의 의미를 이해하지 않고 *Y.Map에 모든 걸 넣으면* 정작 카운터의 sum 의미가 안 살아나고 결국 LWW스럽게 동작한다. 도구가 아니라 *데이터 타입과 의미*가 먼저.

**오해 3: "텍스트는 무조건 텍스트 CRDT다."**
짧은 텍스트(제목, 라벨)는 LWW나 수동 머지가 더 가볍다. 텍스트 CRDT의 비용은 *문자당 메타데이터*다. 긴 협업 문서에만 정당화된다.

**오해 4: "결정 트리는 한 번 만들면 끝."**
앱이 자라면 데이터 의미도 바뀐다. 처음엔 single-writer였던 필드가 협업 기능 추가 후 동시 편집 대상이 된다. *정기적인 머지 정책 감사*가 필요하다.

## ✨ 올바른 이해와 사용

다음 결정 트리를 모든 필드에 적용한다.

```
[필드 시작]
   │
   ├─ 동시 편집 가능한가?
   │     아니오 ──> single-writer 가정. LWW (가능하면 HLC).
   │     예
   │     ↓
   ├─ 데이터 타입은?
   │     ├─ 정수/실수 카운터
   │     │     ├─ 증가만 → G-Counter
   │     │     └─ 증감 모두 → PN-Counter
   │     ├─ 불리언/플래그
   │     │     ├─ 켜기 우선 → enable-wins
   │     │     ├─ 끄기 우선 → disable-wins
   │     │     └─ 최신 의도 → LWW
   │     ├─ 집합
   │     │     ├─ 추가만 → G-Set
   │     │     ├─ 추가/제거, add-wins → OR-Set
   │     │     └─ 한번 제거하면 영구 → 2P-Set
   │     ├─ 짧은 enum/스칼라
   │     │     └─ LWW (의미 명확하면) 또는 MV-Register
   │     ├─ 짧은 텍스트 (제목, 라벨)
   │     │     └─ LWW 또는 수동 머지
   │     ├─ 긴 협업 텍스트
   │     │     └─ 텍스트 CRDT (Yjs, Automerge)
   │     ├─ 순서 있는 리스트
   │     │     ├─ append-only → append + ts 정렬
   │     │     ├─ 자유 순서 변경 → fractional indexing
   │     │     └─ 문자 단위 협업처럼 정밀 → RGA
   │     ├─ 중첩 객체/트리
   │     │     └─ JSON CRDT (Automerge) 또는 트리 CRDT (Yjs)
   │     ├─ 이미지/바이너리
   │     │     └─ 수동 머지 또는 분리 보존
   │     └─ 자유 문서 (워드 프로세싱)
   │           └─ 텍스트 CRDT + 블록 단위 머지
```

이 트리를 코드 옆에 *주석*으로 두는 것이 핵심. 다음과 같은 패턴이 권장된다.

```typescript
// MergePolicy: PN-Counter (multi-writer increment/decrement)
view_count: number;
// MergePolicy: LWW (single-writer setting)
dark_mode: boolean;
// MergePolicy: OR-Set (add-wins multi-writer)
tags: Set<string>;
// MergePolicy: text CRDT (Yjs Y.Text)
body: YText;
// MergePolicy: fractional indexing
position: string; // "a0", "a0g", ...
```

이 주석들이 사실상 *데이터 명세*가 된다. 새 개발자가 코드를 읽을 때 머지 의미를 즉시 파악할 수 있다.

## 🔬 내부 동작 원리

각 정책의 핵심을 한 줄씩 정리.

- **G-Counter**: 노드별 카운터 배열, 합산이 전체 값. `merge = element-wise max`.
- **PN-Counter**: 두 개의 G-Counter (P=positive, N=negative). 값 = sum(P) - sum(N).
- **G-Set**: 추가만 가능한 집합. `merge = union`.
- **OR-Set**: 각 추가에 unique tag, 제거는 *내가 본 tag 집합* 만 지움. add-wins.
- **2P-Set**: add set + tombstone set. 한 번 tombstone 되면 영구.
- **LWW-Register**: 값 + ts + node. 머지는 ts max + node tie-break.
- **MV-Register**: concurrent 쓰기를 모두 보존, 읽을 때 multi-value 반환.
- **Fractional Index**: 정렬 키를 *문자열*로 표현, 두 키 사이에 새 키를 *항상* 생성 가능 (a < ag < ah < b).
- **RGA (Replicated Growable Array)**: 각 element에 고유 id, *부모 id* 참조로 순서 정의. 텍스트 CRDT의 한 구현.
- **JSON CRDT (Automerge)**: 객체·배열·텍스트를 합성. 모든 키에 인과 메타데이터 부착.
- **Y.Text / Y.Array / Y.Map (Yjs)**: 실용적 CRDT 묶음. Y.Doc 단위로 동기화.

각 구조의 메타데이터 비용:

```
G-Counter:    O(N) 노드 수
PN-Counter:   O(2N)
G-Set:        O(|S|)
OR-Set:       O(|S| * k)   k = element당 평균 tag 수
LWW-Register: O(1)
MV-Register:  O(c)         c = concurrent 값 수
Fractional:   O(log L)     L = 리스트 길이 (키 자체)
RGA:          O(N * c)     문자 수에 비례
JSON CRDT:    O(전체 op 수)
```

이 비용표는 곧 *왜 모든 필드에 무거운 CRDT를 쓰지 않는가*의 근거다. single-writer 설정에 OR-Set은 낭비.

## 💻 실전 실험

데이터 모델을 결정 트리로 분류하는 예시 — 협업 노트 앱.

```yaml
note:
  id: string                    # immutable
  title: string                 # short text, multi-writer
    policy: LWW (HLC)
  body: rich_text               # long collaborative text
    policy: Y.XmlFragment
  tags: set<string>             # multi-writer add/remove
    policy: OR-Set
  pinned: bool                  # single-writer (owner only)
    policy: LWW
  view_count: int               # multi-writer increment
    policy: G-Counter
  position_in_folder: string    # multi-writer reorder
    policy: fractional index
  attachments: list<file_id>    # multi-writer add/remove
    policy: OR-Set (with tombstones)
  comments:
    - id: string
      author: string            # immutable
      body: rich_text           # long collaborative text
        policy: Y.XmlFragment
      created_at: timestamp     # immutable
      reactions: set<emoji>     # multi-writer
        policy: OR-Set
```

Kotlin으로 정책 매핑 dispatcher.

```kotlin
sealed class MergePolicy {
    object LwwHlc : MergePolicy()
    object GCounter : MergePolicy()
    object PnCounter : MergePolicy()
    object OrSet : MergePolicy()
    object FractionalIndex : MergePolicy()
    object YjsText : MergePolicy()
    object Manual : MergePolicy()
}

data class FieldSpec(val path: String, val policy: MergePolicy)

val noteSchema = listOf(
    FieldSpec("/title", MergePolicy.LwwHlc),
    FieldSpec("/body", MergePolicy.YjsText),
    FieldSpec("/tags", MergePolicy.OrSet),
    FieldSpec("/pinned", MergePolicy.LwwHlc),
    FieldSpec("/view_count", MergePolicy.GCounter),
    FieldSpec("/position", MergePolicy.FractionalIndex),
)

fun mergerFor(policy: MergePolicy): (List<Op>) -> Op = when (policy) {
    MergePolicy.LwwHlc -> ::lwwMerge
    MergePolicy.GCounter -> ::counterMerge
    MergePolicy.OrSet -> ::orSetMerge
    MergePolicy.FractionalIndex -> ::fiMerge
    MergePolicy.YjsText -> ::yjsMerge
    MergePolicy.PnCounter -> ::pnMerge
    MergePolicy.Manual -> ::queueForUser
}
```

fractional index 한 예시:

```typescript
function midpoint(a: string, b: string): string {
  // a < result < b가 항상 가능한 문자열 생성
  // 실제 구현은 jitter + base62 등 사용
  let i = 0;
  while (i < a.length && i < b.length && a[i] === b[i]) i++;
  const ca = a.charCodeAt(i) ?? 96;   // '`' = 96
  const cb = b.charCodeAt(i) ?? 123;  // '{' = 123
  if (cb - ca > 1)
    return a.slice(0, i) + String.fromCharCode(Math.floor((ca + cb) / 2));
  return a.slice(0, i + 1) + midpoint(a.slice(i + 1) || '`', b.slice(i + 1) || '{');
}

console.log(midpoint('a', 'b'));   // 'aq' 정도
console.log(midpoint('a', 'aq'));  // 'ai'
```

두 사용자가 같은 두 카드 사이에 동시 삽입하면, 둘 다 약간 다른 fractional 키를 받아 *둘 다 살아남고* 자연스럽게 인접 위치에 정렬된다. LWW나 정수 인덱스라면 한쪽이 사라진다.

ASCII로 결정 트리 요약.

```
┌──────────────────────────────────────────────┐
│  single-writer? → LWW                        │
│  counter? → G/PN-Counter                     │
│  set? → OR-Set (또는 G-Set/2P-Set)            │
│  short scalar? → LWW                          │
│  long text? → Yjs/Automerge                  │
│  ordered list? → fractional index 또는 RGA    │
│  nested? → JSON CRDT                          │
│  binary/image? → manual 또는 분리 보존         │
└──────────────────────────────────────────────┘
```

## 📊 비교와 측정

| 데이터 성격 | 권장 정책 | 메타데이터 오버헤드 | 손실 위험 | 다음 챕터 |
|------------|----------|---------------------|----------|---------|
| single-writer 설정 | LWW | 매우 낮음 | 낮음 | Ch5: LWW-Register |
| 카운터 (증감) | PN-Counter | 노드 수 비례 | 0 | Ch5: PN-Counter |
| 집합 (add-wins) | OR-Set | element*tag | 낮음 | Ch5: OR-Set |
| 협업 텍스트 | Yjs/Automerge | 문자당 메타 | 매우 낮음 | Ch5: Text CRDT |
| 순서 리스트 | Fractional Index | 키 자체 | 낮음 | Ch5: Fractional/RGA |
| 중첩 객체 | JSON CRDT | 전체 op | 낮음 | Ch5: Automerge |
| 자유 문서 | 텍스트 CRDT + 블록 | 큼 | 매우 낮음 | Ch5: Block CRDT |
| 바이너리 | 수동 머지 | 0 | 사용자 결정 | Ch4-03 |

검증 메트릭.

- **정책 적합도 점수**: 무작위 시뮬레이션에서 의도 보존율. 정책별 90% 이상이 목표.
- **메타데이터/데이터 비율**: 실제 데이터 크기 대비 머지 메타데이터 크기. 노트 앱 기준 30% 이하면 합격.
- **수렴 시간**: 분기 후 모든 노드가 동일 상태에 도달하기까지의 동기화 라운드 수. 모든 정책이 1라운드여야 정상.

## 🤔 트레이드오프

- **균일성 ↔ 효율**: 모든 필드에 같은 CRDT를 쓰면 단순하지만 메타데이터 비용이 부풀어 오른다. 필드별 정책 매핑이 효율적이지만 복잡성 증가.
- **현재 데이터 모델 ↔ 미래 협업 요구**: 지금은 single-writer지만 미래에 multi-writer가 될 수 있는 필드를 *미리* CRDT로 만들 것인가, *나중에* 마이그레이션할 것인가. 후자가 흔하지만 데이터 마이그레이션은 비싸다.
- **라이브러리 의존 ↔ 자체 구현**: Yjs/Automerge는 검증된 CRDT를 한 묶음 제공하지만 데이터 모델을 라이브러리에 맞춰야 한다. 자체 구현은 자유롭지만 *교환·결합·멱등 증명* 부담.
- **정확성 ↔ 사용자 인지 부하**: 자동 머지를 강하게 하면 사용자가 손실을 인식하지 못한다. 일부 정책은 *변경 히스토리·undo*를 같이 제공해야 신뢰가 유지된다.

## 📌 핵심 정리

- 정책은 *데이터 타입과 동시 편집 가능성*의 함수다. 한 모델 안에서 필드마다 다른 정책이 정상.
- single-writer 필드와 불변 메타데이터에는 LWW가 적절. 그 외에는 데이터 의미에 맞는 CRDT.
- 카운터→PN-Counter, 집합→OR-Set, 순서→fractional/RGA, 텍스트→Yjs/Automerge, 중첩→JSON CRDT가 *기본 매핑*.
- 모든 필드를 무거운 CRDT로 채우는 것도, 모든 필드를 LWW로 채우는 것도 잘못된 극단.
- 이 결정 트리의 잎들이 Ch5의 CRDT 카탈로그로 이어진다 — 각 정책의 *증명과 구현*이 다음 챕터의 주제.

## 🤔 생각해볼 문제

1. "지금은 single-writer지만 미래에 multi-writer로 바뀔 수 있는 필드"를 어떻게 설계해야 하는가? 처음부터 CRDT로 만들 것인가, 마이그레이션 비용을 감수할 것인가?

> 💡 **해설**: 일반적인 답은 *데이터 타입이 의미적으로 자명한 CRDT 매핑을 갖는가*에 달려있다. 카운터·집합처럼 CRDT가 가벼우면 처음부터 그렇게 시작하는 게 좋다(메타데이터 비용이 작고 미래 확장에 자유). 텍스트·트리처럼 무거운 CRDT면 *지금 협업 요구가 명확해질 때까지 LWW로 두고*, 마이그레이션 시점에 op log 재생으로 변환. 마이그레이션 비용을 줄이는 핵심은 *op log를 처음부터 유지*하는 것. 정책만 바뀌고 데이터의 본질(op들의 시퀀스)은 유지된다.

2. 같은 *집합* 필드인데 OR-Set과 2P-Set의 선택이 도메인에 따라 달라진다. assignees는 OR-Set이 적절하고, blocked_users는 2P-Set이 적절한 이유는?

> 💡 **해설**: OR-Set은 *add-wins* — 동시 add/remove에서 add가 이긴다. assignees에서 "A가 alice를 제거 + B가 동시에 alice를 추가"는 보통 B의 의도(추가)를 살리는 게 사용자 기대다. 잘못된 제거를 복원할 수 있다. 반면 blocked_users(차단 목록)에서 "A가 X를 차단 해제 + B가 동시에 X를 차단"이라면 *차단을 유지*하는 게 안전 — 즉 2P-Set처럼 *한 번 추가된 차단은 의도적 해제까지 영구*가 더 적합. 도메인의 *어느 방향이 안전한 디폴트인가*가 OR-Set vs 2P-Set의 선택 기준.

3. fractional indexing은 두 카드 사이에 새 키를 *항상* 생성 가능하지만, 같은 위치에 동시 삽입이 반복되면 키 문자열이 무한히 길어진다. 이 문제는 실제 시스템에서 어떻게 다루는가?

> 💡 **해설**: 세 가지 흔한 완화책. (a) *Jitter*: midpoint에 노드 ID 기반 무작위 suffix를 더해, 같은 베이스로 시작해도 다른 키. (b) *Rebalancing*: 키 길이가 임계 이상이 되면 백그라운드에서 *전체 키 재배포*. CRDT라면 rebalance 자체가 충돌할 수 있어서 단일 노드(leader 또는 latest writer) 책임으로. (c) *RGA로 갈아타기*: 정밀 위치가 정말 중요하면 fractional이 아니라 RGA처럼 *부모 참조 기반* 구조로 전환. 협업 카드 보드 앱들은 보통 (a)+(b) 조합으로 키 길이를 평균 5~8자로 유지한다.

<div align="center">

**[⬅️ 이전: 의미 기반 병합](./04-semantic-merge.md)** | **[홈으로 🏠](../README.md)**

</div>
