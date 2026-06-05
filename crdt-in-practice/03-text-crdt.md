# 텍스트 CRDT — 문자 단위 협업 편집

## 🎯 핵심 질문

다섯 명이 Google Docs에서 같은 문장 "Hello world"의 같은 위치(인덱스 5)에 각자 다른 문자를 동시에 삽입했다. 결과는 결정적이어야 하고, 누구의 입력도 사라지면 안 되며, 모두의 화면이 같아야 한다. 단순히 "인덱스 5에 'X'를 삽입"이라는 op를 그대로 전달하면 어떤 일이 벌어지는가? 텍스트는 왜 set이나 counter보다 어려운가? Yjs와 Automerge는 같은 문제를 어떻게 다르게 푸는가?

## 🔍 왜 이게 존재하는가

텍스트가 본질적으로 어려운 이유는 **위치(position)가 상대적**이라는 데 있다. "5번째 자리"라는 표현은 *언제 측정한 5번째인지*에 따라 다른 위치를 가리킨다. A가 인덱스 5에 'X'를 삽입하는 사이 B도 인덱스 5에 'Y'를 삽입하면, A는 자기 결과 "HelloX world"를 기준으로 5번째를 생각하고, B는 "HelloY world"를 기준으로 5번째를 생각한다. 둘의 op를 단순 적용하면:

```
A의 op 먼저: "HelloX world" → 인덱스 5에 Y → "HelloYX world"
B의 op 먼저: "HelloY world" → 인덱스 5에 X → "HelloXY world"
```

다른 결과 → 수렴 실패. CRDT가 풀어야 할 핵심 문제다.

해법은 **인덱스 대신 안정적 식별자(stable identifier)**를 쓰는 것이다. 각 문자는 *전역적으로 unique한 id*를 갖고, "이 문자 *뒤에* 새 문자를 삽입"으로 표현한다. id는 변하지 않으므로 위치가 안정된다. 이 단순한 아이디어를 어떻게 효율적으로(O(log n) 삽입, 작은 메타데이터로) 구현하느냐가 RGA, Treedoc, Logoot, Yjs, Fugue 등 여러 알고리즘으로 갈라진다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "Operational Transformation(OT)이랑 같은 것 아닌가?"**
다르다. OT는 인덱스 기반 op를 *서로 변환*해서 결과를 맞춘다. 중앙 서버가 op 순서를 정해야 정확한 변환이 가능하다 — peer-to-peer 환경에서는 변환 함수의 조합 폭발이 일어난다(TP2 property 위반). CRDT는 변환 없이 *id로 op를 적용*해서 자동 수렴.

**오해 2: "문자 하나마다 id가 있으면 메모리가 폭발한다."**
순진하게 구현하면 그렇다. Yjs는 *연속 문자열을 하나의 Item으로 묶는* 최적화로 메모리를 줄인다. "Hello"가 한 노드에 한 번에 삽입되면 5개 id가 아니라 1개 id + 길이 5다(run-length encoding 비슷).

**오해 3: "동시 삽입은 한쪽만 살리고 한쪽 버리면 되지 않나."**
이게 LWW의 사고방식인데, 텍스트에서 LWW는 데이터 손실이다. CRDT는 *둘 다 보존*해야 한다. 순서가 결정되는 규칙은 (id, origin) 비교지만, 그것은 *순서*를 정할 뿐 *지우는* 게 아니다.

**오해 4: "삭제는 그냥 배열에서 빼면 된다."**
빼면 다른 노드의 op가 "이 문자 뒤에 삽입"이라는 참조를 잃는다. 삭제는 *tombstone*으로 표시하되 id는 유지해야 한다.

## ✨ 올바른 이해와 사용

텍스트 CRDT의 공통 구조:

```
Char Item:
  id: (clientId, clock)  ← 전역 unique
  value: 'X'
  origin: (clientId, clock)?  ← "이것 다음에 삽입됨"
  rightOrigin: (clientId, clock)?
  deleted: bool
```

문서는 Item들의 *순서 있는* 리스트. 삽입 시 origin을 보고 어디에 끼울지 결정. 동시 삽입은 (clientId, clock) 같은 규칙으로 tiebreak.

**RGA (Replicated Growable Array)**: 가장 영향력 있는 초기 알고리즘. 각 char는 부모(origin)를 가리키는 트리 구조로 시작하지만, 효율을 위해 평탄화된 linked list로 표현한다.

**Yjs**: RGA의 변형. 각 Item은 left origin과 right origin을 모두 가져서 동시 삽입의 위치를 더 명확히 결정. *연속 삽입을 단일 Item으로 묶는* 최적화로 성능 우수.

**Automerge**: OpSet 기반. 각 op는 OpId(actor, counter)를 갖고, "이 OpId 뒤에 삽입"으로 표현. 머지 시 OpId 정렬 규칙으로 순서 결정.

## 🔬 내부 동작 원리

### RGA 직관

```
초기 문서: "ABC"

Item 리스트:
  [A:(c1,1)] → [B:(c1,2), origin=A] → [C:(c1,3), origin=B]

Node X: B 뒤에 'X' 삽입
  새 Item: X:(cX,4), origin=B
  결과: [A] → [B] → [X] → [C]

Node Y: 동시에 B 뒤에 'Y' 삽입 (B의 X를 아직 못 봄)
  새 Item: Y:(cY,5), origin=B
  결과: [A] → [B] → [Y] → [C]

머지:
  B의 자식이 X, Y 둘. tiebreak 필요.
  규칙: id 큰 것이 *먼저* (혹은 나중)
  (cY,5) > (cX,4) → Y가 먼저
  결과: [A] → [B] → [Y] → [X] → [C]
  
두 노드가 같은 규칙을 적용하므로 같은 결과.
```

### Yjs Y.Text의 Item 구조

Yjs는 더 정교하다. 각 Item은 양쪽 이웃 정보를 갖는다.

```
Item 구조:
  id: ID(client, clock)
  content: ContentString("hello") | ContentDeleted | ...
  left: Item?     // 왼쪽 직전 이웃
  right: Item?    // 오른쪽 직후 이웃
  origin: ID?     // 삽입 시점의 left.id
  rightOrigin: ID? // 삽입 시점의 right.id
  deleted: bool
```

동시 삽입 충돌 시 Yjs 알고리즘:

```
1. 같은 origin/rightOrigin을 가진 다른 Item들(conflicts)을 찾는다
2. 그 conflicts들을 (origin, id) 기준으로 비교해 위치 결정
3. clientId가 작은 것이 왼쪽(or 오른쪽 — 일관된 규칙)
```

Yjs는 *연속 삽입을 하나의 Item으로 압축*한다. 사용자가 "hello"를 한 번에 타이핑하면 5개 Item이 아니라 content=ContentString("hello") 하나. 다른 노드의 op가 그 사이에 끼면 Item을 split해서 두 개로 나눈다.

### Automerge text의 OpId

Automerge는 트리가 아니라 op 시퀀스를 유지한다.

```
각 op:
  id: OpId(counter, actorId)
  action: 'set' | 'del' | 'makeList' | ...
  obj: 대상 객체 id
  key: insertAfter(이전 op의 id) | property name
  value: ...

텍스트 = list 객체 + insertAfter 연결
```

머지: 두 노드의 op 집합을 합치고, OpId로 정렬해 일관된 순서를 만든다. OpId 비교는 (counter, actorId) lexicographic. counter는 Lamport 시계라 causal info를 갖는다.

### 동시 삽입 — 5명이 같은 위치

```
문서: "Hello world", 5명이 모두 인덱스 5(space 자리) 직전에 삽입.

각자 입력:
  Alice (clientId=1):   "X"
  Bob   (clientId=2):   "Y"  
  Carol (clientId=3):   "Z"
  Dave  (clientId=4):   "W"
  Eve   (clientId=5):   "V"

모두 origin = "o"(Hello의 마지막 글자).

Yjs 규칙: 같은 origin인 동시 삽입은 clientId 큰 것이 먼저
순서 결정: Eve(5) → Dave(4) → Carol(3) → Bob(2) → Alice(1)

결과 (모든 노드에서 동일):
"HelloVWZYX world"
```

순서가 알파벳 순도, 입력 순도 아니지만 *결정적*. 누구도 잃지 않음.

## 💻 실전 실험

### Yjs로 동시 편집 시뮬레이션

```typescript
import * as Y from 'yjs';

// 5개의 독립 Y.Doc — 5명의 클라이언트를 시뮬레이션
function makeDocs(n: number): Y.Doc[] {
  return Array.from({ length: n }, (_, i) => {
    const doc = new Y.Doc({ guid: `doc-${i + 1}` });
    doc.clientID = i + 1;  // 결정적 clientId
    return doc;
  });
}

const docs = makeDocs(5);
const texts = docs.map(d => d.getText('shared'));

// 모두 같은 초기 상태로
docs[0].transact(() => texts[0].insert(0, 'Hello world'));
const initUpdate = Y.encodeStateAsUpdate(docs[0]);
for (let i = 1; i < 5; i++) {
  Y.applyUpdate(docs[i], initUpdate);
}

// 5명이 동시에 인덱스 5에 자기 문자 삽입 (서로 못 본 상태)
const chars = ['V', 'W', 'X', 'Y', 'Z'];
chars.forEach((c, i) => {
  texts[i].insert(5, c);
});

// 모든 update를 모두에게 전파
const updates = docs.map(d => Y.encodeStateAsUpdate(d));
for (let i = 0; i < 5; i++) {
  for (let j = 0; j < 5; j++) {
    if (i !== j) Y.applyUpdate(docs[i], updates[j]);
  }
}

// 모두 같은 결과인가
const results = texts.map(t => t.toString());
console.log(results);
// 모두 동일, 예: "HelloZYXWV world" 같은 결정적 순서

console.assert(new Set(results).size === 1, '수렴 실패!');
```

### Automerge로 같은 실험

```typescript
import * as Automerge from '@automerge/automerge';

type Doc = { text: Automerge.Text };

let docs: Automerge.Doc<Doc>[] = [];
for (let i = 0; i < 5; i++) {
  docs.push(
    Automerge.from<Doc>({ text: new Automerge.Text() }, { actor: `client-${i}` })
  );
}

// 초기화 (한 노드가 텍스트 작성 후 전파)
docs[0] = Automerge.change(docs[0], d => {
  d.text.insertAt(0, ...'Hello world');
});
const init = Automerge.save(docs[0]);
for (let i = 1; i < 5; i++) {
  docs[i] = Automerge.load(init, { actor: `client-${i}` });
}

// 동시 삽입
const chars = ['V', 'W', 'X', 'Y', 'Z'];
for (let i = 0; i < 5; i++) {
  docs[i] = Automerge.change(docs[i], d => {
    d.text.insertAt(5, chars[i]);
  });
}

// 머지 (모두 모두에게)
for (let i = 0; i < 5; i++) {
  for (let j = 0; j < 5; j++) {
    if (i !== j) docs[i] = Automerge.merge(docs[i], docs[j]);
  }
}

const results = docs.map(d => d.text.toString());
console.assert(new Set(results).size === 1, '수렴 실패!');
console.log(results[0]);  // 모두 동일 결정적 결과
```

### 부분 동기화 — 한 명이 늦게 합류

```typescript
// Alice, Bob이 한참 편집 후 Carol이 합류
const alice = new Y.Doc();
const bob = new Y.Doc();
const aText = alice.getText('t');
const bText = bob.getText('t');

aText.insert(0, 'The quick ');
Y.applyUpdate(bob, Y.encodeStateAsUpdate(alice));
bText.insert(bText.length, 'brown fox ');
Y.applyUpdate(alice, Y.encodeStateAsUpdate(bob));
aText.insert(aText.length, 'jumps');

// Carol이 이제 합류 — 전체 상태를 받는다
const carol = new Y.Doc();
Y.applyUpdate(carol, Y.encodeStateAsUpdate(alice));
console.log(carol.getText('t').toString());
// "The quick brown fox jumps"

// Carol이 편집, 그것을 다시 Bob에게
carol.getText('t').insert(0, '~~ ');
Y.applyUpdate(bob, Y.encodeStateAsUpdate(carol));
console.log(bob.getText('t').toString());
// "~~ The quick brown fox jumps"
```

부분 동기화도 자연스럽게 수렴 — state vector로 "내가 본 것"을 표현하고 그 차이만 받기 때문이다(`encodeStateAsUpdate(doc, remoteStateVector)`).

## 📊 비교와 측정

| 알고리즘 | 핵심 자료구조 | 삽입 복잡도 | 메타데이터/char | 대표 구현 |
|---------|-------------|-----------|---------------|---------|
| **RGA** | linked list / tree | O(n) naive, O(log n) optimized | id(8B) + origin(8B) | Riak DT |
| **Logoot** | sorted list of position IDs | O(log n) | variable-length position | Atom Teletype |
| **Treedoc** | tree | O(log n) avg | path in tree | 연구용 |
| **Yjs (YATA)** | doubly-linked Item list | O(log n) avg | id + origin + rightOrigin | Yjs |
| **Automerge (RGA-like)** | OpSet | O(log n) | OpId + ref | Automerge |

성능 벤치마크 (Kevin Jahns의 yjs-benchmarks 기반, "B4 - Real-world editing trace" 적용 1만 op):

| 라이브러리 | doc 크기(B) | encode 시간(ms) | 메모리 |
|-----------|------------|---------------|-------|
| Yjs | ~159 KB | ~10 | ~5 MB |
| Automerge (Rust core) | ~145 KB | ~25 | ~12 MB |
| Automerge (old JS) | ~230 KB | ~600 | ~120 MB |

Yjs가 실시간 협업에 가장 빠르다는 게 일반적 결과(저자 Kevin Jahns의 적극적 최적화 덕). Automerge는 Rust 코어 도입(automerge 2.0+) 이후 격차가 좁혀짐.

## 🤔 트레이드오프

**Yjs**:
- 장점: 매우 빠름, 작은 doc 크기, awareness 프로토콜(커서/선택 영역) 내장
- 단점: API가 mutable("Y.Text를 직접 조작"), JavaScript 중심(다른 언어 포팅이 뒤따라옴), history 추적이 1급 시민이 아님

**Automerge**:
- 장점: immutable JSON-like API(`Automerge.change(doc, d => { ... })`), 변경 history 내장(branch/diff 가능), Rust 코어로 cross-language
- 단점: Yjs보다 doc 크기 약간 큼, JS binding 오버헤드, API 학습 곡선

**공통 트레이드오프**: 둘 다 char-level 메타데이터를 유지하므로 raw text와 비교하면 doc이 크다. 1만 단어 문서가 raw로 100KB라면 Yjs/Automerge로는 150~200KB. 다음 장에서 자세히.

**언제 RGA 직접 구현**: 거의 안 함. 학습 외에는 검증된 라이브러리를 쓰는 것이 옳다. text CRDT의 엣지 케이스(undo, 동시 split-merge)는 라이브러리 개발자가 수년간 다듬은 결과다.

## 📌 핵심 정리

1. 텍스트가 어려운 이유는 **위치가 상대적**이라서. 인덱스 op는 동시 편집에서 수렴 안 됨.
2. 해결: 각 문자에 **stable id**, "이 id 뒤에 삽입"으로 표현. Yjs는 (clientId, clock), Automerge는 OpId.
3. **RGA**는 가장 영향력 있는 패밀리. Yjs(YATA), Automerge가 변형.
4. 동시 같은 위치 삽입은 **clientId tiebreak**로 결정적 순서. 누구도 잃지 않음.
5. Yjs는 연속 삽입을 **하나의 Item으로 압축**하는 최적화로 성능 우수.
6. Automerge는 **OpSet + OpId 정렬**로 같은 보장을 다른 방식으로 구현.

## 🤔 생각해볼 문제

**Q1.** RGA에서 동시 삽입 tiebreak로 "id가 큰 쪽이 *왼쪽*"으로 한다고 하자. 두 노드가 같은 origin에 각자 글자 100개씩 한 번에 입력하면 어떻게 배치되나? "두 클라이언트의 텍스트가 인터리브되지 않고 *블록*으로 분리"되는가?

> 💡 **해설**: 핵심은 *연속 삽입의 origin 사슬*이다. Alice의 두 번째 글자는 origin=Alice의 첫 글자, 세 번째는 origin=두 번째... 이런 식으로 자기 사슬을 만든다. Bob도 마찬가지. 머지 시 양쪽의 첫 글자만이 같은 origin을 공유하므로 그 두 첫 글자 사이에서만 tiebreak이 일어나고, 나머지는 자기 사슬 안에서 자동 결정. 따라서 결과는 [Bob의 100자] [Alice의 100자] 같은 *블록 형태*가 된다(또는 그 반대, tiebreak 규칙에 따라). 이는 사용자가 원하는 동작이다 — 인터리브되면 두 사람의 문장이 뒤섞여 의미를 잃는다. Yjs와 Automerge 모두 이 동작을 보장한다.

**Q2.** Yjs에서 `text.insert(5, 'hello')`와 `'hello'.split('').forEach((c, i) => text.insert(5+i, c))`의 결과는 같지만 내부 표현이 다르다. 어떻게 다르며 왜 중요한가?

> 💡 **해설**: 전자는 *하나의 Item*(content=ContentString("hello"), length=5)을 만든다. 후자는 *5개의 Item*을 만든다(각 char마다 id 별도). 메타데이터 비용이 5배 차이. 또한 후자는 다른 노드가 그 사이에 동시 삽입할 가능성이 높은 만큼 *Item 분할*이 더 자주 일어나고 doc이 부풀어 오른다. 중요성: API 호출 단위가 *물리적 저장 단위*를 직접 결정한다. 텍스트 입력을 처리할 때 한 IME 입력 세션을 하나의 insert로 묶으면 doc 크기가 극적으로 작아진다. 이것이 Yjs의 textarea/codemirror 통합에서 자동으로 일어나는 일.

**Q3.** Carol이 한 달간 오프라인이었고, 그 사이 동료들이 1만 번 편집했다. Carol이 다시 연결되면 무엇을 받아야 하나? 단순히 "전체 doc"을 받는 것과 "내가 본 후의 update만" 받는 것의 차이는?

> 💡 **해설**: Yjs/Automerge 모두 *state vector*(또는 vector clock 비슷)를 사용한다. Carol이 자기 state vector를 서버에 보내면, 서버는 "Carol이 못 본 update들"을 binary diff로 만들어 보낸다. 단순히 전체 doc(예: 200KB)을 보내는 대신 *Carol이 못 본 op만* (예: 50KB)을 보낸다. 그리고 Carol이 오프라인에서 한 자기 변경(예: 30KB)을 서버에 보낸다. 단, 한 달이 지나 *garbage collection*이 일어났다면 Carol의 오래된 state vector가 더 이상 유효하지 않을 수 있다 — 그 경우 fallback으로 full state를 받고 자기 로컬 변경을 그 위에 reapply한다. 라이브러리는 이 모든 경우를 자동 처리하지만 *오프라인 기간이 길수록 GC와 충돌할 위험*이 커진다는 운영적 함의가 있다.

---

<div align="center">

**[⬅️ 이전: 기본 CRDT 직접 구현](./02-basic-crdt-implementation.md)** | **[다음: 리스트와 맵 CRDT ➡️](./04-list-and-map-crdt.md)**

</div>
