# 리스트와 맵 CRDT — 순서와 중첩

## 🎯 핵심 질문

Trello 카드를 드래그해서 보드의 순서를 바꾼다. Figma에서 레이어를 위로 옮긴다. Notion에서 블록 사이에 새 블록을 끼운다. 이 모든 동작이 오프라인 + 동시 편집에서도 결정적으로 수렴해야 한다. 그리고 그 리스트의 각 원소는 또 다른 객체(맵)이고, 그 맵 안에 다시 텍스트(Y.Text)가 있을 수 있다. **순서 있는 리스트의 CRDT를 어떻게 만들고, 어떻게 중첩해서 임의의 JSON 구조를 표현하는가?** 

## 🔍 왜 이게 존재하는가

텍스트 CRDT를 일반화하면 리스트 CRDT가 된다. 텍스트는 *char의 순서 있는 리스트*고, 일반 리스트는 *임의 객체의 순서 있는 리스트*다. 같은 RGA 구조를 char 대신 object id로 채우면 된다.

하지만 두 도전이 더 있다.

**도전 1: 효율적 reorder.** "10번째 원소를 1번째 자리로 이동"이 빈번한 워크로드(칸반 보드, Figma 레이어)에서 매번 RGA의 origin 사슬을 재구성하면 비용이 크다. **Fractional indexing**이라는 다른 접근이 등장한다.

**도전 2: 중첩.** 리스트의 원소가 또 객체이고 그 객체의 필드 중 하나가 다시 리스트이면, 각 레벨에서 CRDT semantics가 합쳐져야 한다. *동시에 같은 맵 필드를 다른 값으로 set* 같은 충돌 처리, *부모가 삭제된 자식의 변경* 처리 등 의미적 결정이 필요하다.

Yjs(Y.Map, Y.Array), Automerge(JSON 구조 1급)는 이 문제들을 각자 다른 미적 감각으로 푼다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "리스트도 텍스트처럼 RGA로 하면 된다 — 끝."**
RGA 기반 리스트는 *삽입*은 잘 처리하지만 *이동(move)*이 약하다. 이동을 "삭제 + 삽입"으로 분해하면 동시 이동 시 원소가 *복제*되거나 *사라*진다. Move CRDT는 별도 알고리즘이 필요(Kleppmann 2020 "A highly-available move operation").

**오해 2: "Fractional indexing은 단순하고 좋다."**
간단하지만 *키 길이 폭발*과 *interleaving anomaly* 두 함정. 동시 삽입 시 한쪽이 항상 인덱스를 늘려야 하면 키 문자열이 무한정 길어진다.

**오해 3: "맵의 동시 set은 LWW로 처리하면 된다."**
일반적으론 LWW로 처리하지만, 값이 *컬렉션*(다른 Y.Map, Y.Array)일 때는 다르다. Yjs와 Automerge 모두 *컬렉션 값은 둘 다 보존하거나 한쪽을 고아로* 만드는 정책을 갖는다.

**오해 4: "JSON CRDT면 그냥 일반 JSON처럼 다루면 된다."**
Automerge의 JSON CRDT는 표면적으론 JS 객체처럼 보이지만 *모든 변경은 Automerge.change 콜백 안에서*, *원자 단위는 객체 자체가 아니라 필드*라는 규칙을 깨면 의미가 무너진다.

## ✨ 올바른 이해와 사용

세 가지 리스트 표현 비교:

| 방식 | 핵심 아이디어 | 강점 | 약점 |
|------|------------|------|------|
| **RGA-list (Yjs Y.Array)** | 텍스트 CRDT의 원소를 객체로 | 삽입/삭제 효율적, 동시 삽입 수렴 | move가 약함 |
| **Fractional indexing (Figma 식)** | 각 원소에 "1/4 < key < 1/2" 같은 fractional key | 이동이 단순(키만 갱신), 원소 자체에 변경 없음 | 키 길이 폭발, interleaving |
| **JSON CRDT (Automerge)** | RGA-like list + OpId 정렬 | JSON과 동일한 멘탈 모델 | 메타데이터 큼 |

**맵 CRDT**: 키 → 값. 동시 set은 마지막 쓰기 승리(ConflictRegister)가 기본. 값이 컬렉션이면 두 컬렉션을 머지하는 게 더 의미가 있어 라이브러리마다 정책이 다름.

**중첩**: Y.Map 안에 Y.Array 안에 Y.Text — Yjs는 *shared type*들의 트리. 부모-자식 관계를 명시적으로 attach해야 한다(`map.set('items', new Y.Array())`). Automerge는 자연스러운 JSON 트리.

## 🔬 내부 동작 원리

### Fractional Indexing (Figma 방식)

```
초기 리스트: [A, B, C]
각 원소에 fractional key 부여:
  A: "a"
  B: "n"
  C: "z"

새 원소 X를 A, B 사이에 삽입:
  key = midpoint("a", "n") = "g"
  결과: [(A,"a"), (X,"g"), (B,"n"), (C,"z")]

B를 맨 뒤로 이동:
  새 key = midpoint("z", end) = "z5"
  결과: [(A,"a"), (X,"g"), (C,"z"), (B,"z5")]

동시 삽입 충돌:
  Alice: A,B 사이에 X (key="g")
  Bob:   A,B 사이에 Y (key="g")
  ← 같은 key! 충돌
  
해법: key를 (fractional_key, clientId) 튜플로 →
  X: ("g", "alice"), Y: ("g", "bob")
  사전식 정렬로 결정적 순서
```

**키 길이 폭발 시연**:
```
연속 prepend: [item], 매번 맨 앞에 새 원소.
key 시퀀스: "n" → "g" → "d" → "b5" → "b25" → ...
N번 prepend 후 key 길이 ~ log_2(N) 자리 폭증
```

**Interleaving anomaly** (Figma 식의 약점):
```
Alice가 [A,B] 사이에 "X1, X2, X3"을 순서대로 삽입
Bob도 동시에 [A,B] 사이에 "Y1, Y2, Y3"를 순서대로 삽입

각자 fractional keys:
  Alice의 X1=midpoint(A,B), X2=midpoint(X1,B), X3=midpoint(X2,B)
  Bob의 Y1=midpoint(A,B), Y2=midpoint(Y1,B), Y3=midpoint(Y2,B)

머지하면 key 정렬 결과:
  [A, X1, Y1, X2, Y2, X3, Y3, B]  ← Alice/Bob 문장이 인터리브!
```

RGA-list는 같은 origin 사슬이 묶이므로 인터리브 없음(블록 보존). 이것이 텍스트에 fractional indexing을 쓰지 않는 이유.

### Yjs Y.Array — RGA-list

```typescript
import * as Y from 'yjs';

const doc = new Y.Doc();
const arr = doc.getArray<string>('items');

arr.insert(0, ['A', 'B', 'C']);
// 내부: 3개 Item, 각자 id, origin chain A→B→C

arr.insert(1, ['X', 'Y']);
// 내부: 2개 Item, origin=A.id, 다음 Item이 B
// X, Y는 *블록*으로 함께 들어감
```

이동(move)이 약한 이유:
```typescript
arr.delete(0);  // A 삭제 (tombstone)
arr.insert(2, ['A']);  // 새 위치에 새 A 삽입

// 만약 다른 노드가 동시에 같은 move를 했다면:
//   양쪽 다 새 A 삽입 → A가 두 개로 복제됨
```

Yjs는 최근 `Y.XmlElement`에 한정된 `moveTo` 실험 중이지만 generic move는 어렵다.

### Y.Map — 동시 set과 ConflictRegister

```typescript
const map = doc.getMap('config');
map.set('theme', 'dark');     // Alice
// 동시에
map.set('theme', 'light');    // Bob (Alice 결과 못 봄)

// 머지 시 ConflictRegister:
//   각 키에 대해 동시 쓰기 후보 리스트 보존
//   getter는 결정적 규칙(clientId 비교)으로 하나 선택
//   → 모든 노드가 같은 값 봄

map.get('theme');  // 'light' or 'dark', 모두 동일
```

값이 *Y.Type*인 경우:
```typescript
map.set('items', new Y.Array());  // Alice
// 동시에  
map.set('items', new Y.Array());  // Bob

// 머지 시: 한쪽 Y.Array가 *orphan* — 더 이상 map에서 접근 안 됨
// 양쪽의 변경 내용이 *살아남는 쪽*에만 머지되지 않음 → 데이터 손실 가능
```

이를 피하려면: 한 곳에서만 set, 둘 다 같은 Y.Array를 변경해야 함(공통 부모 attach 후 그 안에서만 작업).

### Automerge — JSON CRDT

```typescript
import * as Automerge from '@automerge/automerge';

type Board = {
  cards: { id: string; title: string; tags: string[] }[];
};

let doc = Automerge.from<Board>({ cards: [] });

doc = Automerge.change(doc, d => {
  d.cards.push({ id: '1', title: 'Task A', tags: ['urgent'] });
  d.cards.push({ id: '2', title: 'Task B', tags: [] });
});

// 동시 변경
let docAlice = doc;
let docBob = doc;

docAlice = Automerge.change(docAlice, d => {
  d.cards[0].title = 'Task A (priority)';  // Alice가 title 수정
});

docBob = Automerge.change(docBob, d => {
  d.cards[0].tags.push('backend');  // Bob이 tag 추가
});

const merged = Automerge.merge(docAlice, docBob);
console.log(merged.cards[0]);
// { id: '1', title: 'Task A (priority)', tags: ['urgent', 'backend'] }
// 두 변경 모두 보존 — 다른 필드라서
```

내부적으로는 각 변경이 Op로 표현되고 (counter, actorId) OpId로 정렬, 머지 시 OpId 기준으로 일관된 순서.

## 💻 실전 실험

### 칸반 보드 시뮬레이션 — Y.Array of Y.Map

```typescript
import * as Y from 'yjs';

const doc = new Y.Doc();
const cards = doc.getArray<Y.Map<any>>('cards');

function newCard(title: string, status: string): Y.Map<any> {
  const m = new Y.Map();
  m.set('title', title);
  m.set('status', status);
  m.set('tags', new Y.Array<string>());
  return m;
}

cards.push([
  newCard('Setup CI', 'todo'),
  newCard('Write tests', 'todo'),
]);

// 두 클라이언트 시뮬레이션
const alice = new Y.Doc();
const bob = new Y.Doc();
Y.applyUpdate(alice, Y.encodeStateAsUpdate(doc));
Y.applyUpdate(bob, Y.encodeStateAsUpdate(doc));

const aCards = alice.getArray<Y.Map<any>>('cards');
const bCards = bob.getArray<Y.Map<any>>('cards');

// Alice: 첫 카드 상태 변경
aCards.get(0).set('status', 'in-progress');
// Alice: 두 번째 카드의 tag 추가
(aCards.get(1).get('tags') as Y.Array<string>).push(['urgent']);

// Bob: 동시에 첫 카드의 다른 필드 변경
bCards.get(0).set('title', 'Setup CI + linting');
// Bob: 새 카드 push
bCards.push([newCard('Deploy', 'todo')]);

// 머지
Y.applyUpdate(alice, Y.encodeStateAsUpdate(bob));
Y.applyUpdate(bob, Y.encodeStateAsUpdate(alice));

// 결과
function dump(doc: Y.Doc): string {
  const arr = doc.getArray<Y.Map<any>>('cards');
  return arr.map(c => ({
    title: c.get('title'),
    status: c.get('status'),
    tags: (c.get('tags') as Y.Array<string>).toArray(),
  })).map(x => JSON.stringify(x)).join('\n');
}

console.log('Alice:\n', dump(alice));
console.log('Bob:\n', dump(bob));
// 둘 다 동일:
// {title: "Setup CI + linting", status: "in-progress", tags: []}
// {title: "Write tests", status: "todo", tags: ["urgent"]}
// {title: "Deploy", status: "todo", tags: []}
```

다른 필드를 변경한 동시 편집은 모두 보존된다. 같은 필드 동시 set은 LWW(clientId tiebreak).

### Fractional indexing — 간단 구현

```typescript
function midpoint(a: string, b: string): string {
  // 단순화된 버전: base-36 string을 중간값으로
  // 실제 production은 Steve Wittens의 lexicographic algorithm 사용
  let result = '';
  let i = 0;
  while (true) {
    const ca = i < a.length ? a.charCodeAt(i) : 'a'.charCodeAt(0);
    const cb = i < b.length ? b.charCodeAt(i) : 'z'.charCodeAt(0) + 1;
    if (cb - ca > 1) {
      result += String.fromCharCode(Math.floor((ca + cb) / 2));
      return result;
    }
    result += String.fromCharCode(ca);
    i++;
    if (i > 20) throw new Error('too long');
  }
}

type Item = { id: string; key: string; value: string };
let list: Item[] = [
  { id: 'a', key: 'm', value: 'A' },
  { id: 'b', key: 's', value: 'B' },
];

function insert(after: string, value: string): Item {
  const idx = list.findIndex(x => x.id === after);
  const left = list[idx].key;
  const right = idx + 1 < list.length ? list[idx + 1].key : 'z' + String.fromCharCode(0);
  const key = midpoint(left, right);
  const item = { id: crypto.randomUUID(), key, value };
  list.push(item);
  list.sort((x, y) => x.key.localeCompare(y.key));
  return item;
}

insert('a', 'X');  // A와 B 사이
console.log(list);
// [{id:'a',key:'m',value:'A'}, {id:..,key:'o',value:'X'}, {id:'b',key:'s',value:'B'}]

function move(id: string, afterId: string | null) {
  const item = list.find(x => x.id === id)!;
  const idx = afterId ? list.findIndex(x => x.id === afterId) : -1;
  const left = idx >= 0 ? list[idx].key : 'a';
  const next = list.find(x => x.key > left && x.id !== id);
  const right = next ? next.key : 'z' + String.fromCharCode(0);
  item.key = midpoint(left, right);
  list.sort((x, y) => x.key.localeCompare(y.key));
}

move('a', 'b');  // A를 B 뒤로
```

이 구조에서 move는 *키만 갱신*하므로 원자적. 두 노드가 같은 카드를 동시에 다른 위치로 옮기면 (key, clientId) tiebreak으로 한 위치 결정 — 원소 자체는 한 번만 존재(복제 없음).

### Automerge로 중첩 구조

```typescript
type Doc = {
  workspace: {
    projects: {
      name: string;
      tasks: { title: string; done: boolean }[];
    }[];
  };
};

let alice = Automerge.from<Doc>({
  workspace: {
    projects: [
      { name: 'Alpha', tasks: [{ title: 'design', done: false }] },
    ],
  },
});
let bob = Automerge.clone(alice);

alice = Automerge.change(alice, d => {
  d.workspace.projects[0].tasks.push({ title: 'review', done: false });
});

bob = Automerge.change(bob, d => {
  d.workspace.projects[0].tasks[0].done = true;
  d.workspace.projects.push({ name: 'Beta', tasks: [] });
});

const merged = Automerge.merge(alice, bob);
console.log(JSON.stringify(merged, null, 2));
// 두 변경 모두 살아남음:
// projects: [
//   { name: 'Alpha', tasks: [{title:'design', done:true}, {title:'review',done:false}] },
//   { name: 'Beta', tasks: [] }
// ]
```

JSON처럼 보이지만 내부적으로는 각 필드/원소가 OpId 달린 CRDT 노드.

## 📊 비교와 측정

| 워크로드 | Y.Array (RGA) | Fractional indexing | Automerge list |
|---------|--------------|---------------------|----------------|
| 삽입 (10000회) | O(log n) 빠름 | O(1) per insert | O(log n) |
| 이동 (1000회) | 약함, 복제 위험 | 강함, O(1) | 약함 |
| 동시 같은 위치 삽입 | 블록 보존 | 인터리브 위험 | 블록 보존 |
| 키 크기 | id ~16B/원소 | 가변, 폭발 가능 | OpId ~10B/원소 |
| 임의 재정렬 | 느림 | 빠름 | 느림 |

**칸반 보드 워크로드** (이동이 많음):
- Trello/Linear 등은 *fractional indexing* 사용 (move 친화)
- 다만 conflict 시 LWW 가까운 의미

**문서/협업 편집** (insert/delete 많음, move 적음):
- Yjs Y.Array, Automerge list 사용 (RGA 친화)
- 블록 보존이 중요

## 🤔 트레이드오프

**Fractional indexing**:
- 장점: move 1급, 키만 갱신, 단순
- 단점: 키 폭발(긴 prepend 시퀀스), 인터리빙 anomaly, 동시 같은 위치 삽입 시 한쪽 키 길이가 누적 증가

**RGA-list (Y.Array)**:
- 장점: 블록 보존, 메타데이터 예측 가능
- 단점: move 없음(삭제+삽입으로 흉내 — 복제/소실 위험)

**Move CRDT** (Kleppmann 2020):
- 정확한 move 지원하지만 알고리즘 복잡, sibling이 동시 move 시 사이클 방지 로직 필요
- 아직 주류 라이브러리에 완전 통합 안 됨

**선택 가이드**:
- 칸반/리스트 reorder가 핵심 → fractional indexing (인터리브 위험 감수)
- 텍스트/문서/JSON 협업 → RGA-list (Yjs, Automerge)
- 이상적이지만 어려움 → Move CRDT

**중첩 CRDT의 함정**: Y.Map.set('items', new Y.Array()) 같은 동시 set은 한쪽이 orphan이 된다. 컬렉션 값을 동시 set하는 패턴을 피하라 — 초기화는 한 번만, 이후 모두 같은 컬렉션 내부에서 변경.

## 📌 핵심 정리

1. 리스트 CRDT는 **RGA-list**(Y.Array, Automerge list)와 **fractional indexing**(Figma 식) 두 가지 주요 방식.
2. RGA-list는 *블록 보존*에 강하지만 *move가 약함*. fractional indexing은 *move에 강함*이지만 *키 폭발과 인터리빙*.
3. 맵 CRDT의 동시 set은 보통 **LWW(ConflictRegister)** — 컬렉션 값 동시 set은 orphan 위험.
4. **중첩 CRDT** (Y.Map > Y.Array > Y.Text)는 자연스럽게 합쳐지지만 각 레벨의 의미를 이해해야 함.
5. **Automerge의 JSON CRDT**는 immutable JSON-like API로 가장 직관적이지만 메타데이터 비용 있음.
6. 정확한 move는 어렵다. **Move CRDT**는 미해결에 가깝고 주류 라이브러리도 제한적 지원.

## 🤔 생각해볼 문제

**Q1.** Figma는 fractional indexing을 쓴다. 사용자가 같은 레이어 그룹에서 1000번 prepend(맨 위에 새 레이어 추가)를 빠르게 하면 무슨 일이 벌어지나? 어떻게 완화하나?

> 💡 **해설**: 각 prepend는 *현재 첫 키보다 작은 새 키*를 만들어야 한다. 가능한 가장 작은 키는 점점 짧아지다가 결국 lexicographic하게 더 작을 수 있는 값을 만들기 위해 *문자열이 길어진다*. 1000번이면 키가 수십 자에 이를 수 있고 메모리/네트워크 비용. 완화책: (1) 주기적 *재인덱싱* — 백그라운드 작업으로 모든 키를 균등하게 재분배. 단, 그 자체가 동시 편집과 충돌. (2) *고정 길이 키 + 외부 정렬* — 키는 고정 길이 random이고 별도 order 메타로 관리. (3) *base-95 같은 큰 알파벳* — 키 길이를 더 천천히 늘림. Figma는 base-95 변형을 쓰고, 주기적 재인덱싱 없이 운영. 키 길이 분석을 통해 실용적으로 충분함을 입증.

**Q2.** Yjs에서 `map.set('list', new Y.Array())`를 두 클라이언트가 동시에 호출했다. 각자 그 Y.Array에 push도 했다. 머지 후 한 Y.Array는 orphan이 됐다. 잃은 데이터를 *복구*할 수 있나? 어떻게 이런 패턴을 처음부터 피해야 하나?

> 💡 **해설**: 이론적으로 Yjs doc의 모든 op는 보존되므로 orphan Y.Array에 적용된 op도 doc binary 안에 살아있다. 하지만 `map.get('list')`로 접근 불가 — 즉 *API에서는 잃었지만 binary에선 있다*. 복구는 가능하지만 매우 까다롭다 (Y.Doc.store의 내부 구조를 직접 파야 함). 예방: (1) 컬렉션은 *한 곳에서만 한 번* 초기화(예: doc 생성 시점). 이후 모두 같은 컬렉션을 변경. (2) 초기화 책임을 *명시적 leader*에게(첫 클라이언트나 서버). (3) 스키마를 미리 결정하고 모든 클라이언트가 같은 구조로 만들기(Yjs는 *처음 set*이 동시 충돌해도 한쪽만 살리므로 동등한 구조면 어느 쪽이든 OK). 운영 규칙으로는 "*Y.Type 인스턴스를 set할 때는 idempotent하지 않다*"를 팀에 공유.

**Q3.** Trello에서 카드를 보드 A에서 보드 B로 이동했다. 동시에 다른 사용자가 같은 카드를 삭제했다. 이 카드의 운명은? RGA-list와 fractional indexing은 각각 어떻게 처리?

> 💡 **해설**: RGA-list로 *move = delete + insert*면 이 시나리오에서 데이터 복제 위험(A에서도 살아남고 B에도 새로 생김) 또는 데이터 소실(둘 다 사라짐) 발생 가능. Trello가 쓰는 fractional indexing 방식이면 *move는 키만 갱신*이고 *삭제는 별도 flag*. 동시 move(키 갱신)와 delete(flag set) 머지 시 — delete가 LWW로 살아남으면 카드는 사라지고, move만 살아남으면 카드는 B에 존재. 운영 정책 이슈: "동시 move+delete는 delete가 이긴다"가 보통이지만 사용자에게 *undo 기회* 제공이 옵션. 정확한 move CRDT(Kleppmann)에서는 move-then-delete를 causal하게 sequence화해서 결과가 명확하지만 동시 move+delete는 여전히 의미 결정이 필요. 정답이 없는 영역 — *도메인이 선택한 정책*이 답.

---

<div align="center">

**[⬅️ 이전: 텍스트 CRDT](./03-text-crdt.md)** | **[다음: 메타데이터 비용과 GC ➡️](./05-metadata-cost-and-gc.md)**

</div>
