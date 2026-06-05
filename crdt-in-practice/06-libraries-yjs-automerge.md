# 라이브러리 비교 — Yjs vs Automerge

## 🎯 핵심 질문

새 협업 앱을 만든다. CRDT 라이브러리는 Yjs와 Automerge 둘이 사실상 표준이다. 두 라이브러리는 같은 이론(text/list/map CRDT, SEC 보장)을 구현하지만 *디자인 철학*이 다르다. 어떤 워크로드에서 누가 강한가? API 모델은 어떻게 다르며 어떤 사고방식을 강제하는가? 멀티 언어 지원, awareness, history, 직렬화 효율 같은 *주변 인프라*는 어디가 더 성숙한가? 둘을 섞어 쓰는 게 가능한가? "어느 것을 골라야 하는가"에 대한 정답은 무엇인가?

## 🔍 왜 이게 존재하는가

CRDT 라이브러리는 2010년대 중반부터 여러 시도가 있었지만 두 가지가 살아남았다.

**Yjs** (Kevin Jahns, 2016~): 박사논문 연구에서 출발. 성능 최적화에 극단적으로 집중. JavaScript 생태계(특히 협업 텍스트 에디터)와 결합. ProseMirror, CodeMirror, TipTap, Monaco 등 거의 모든 주류 에디터에 통합. y-websocket, y-webrtc, y-indexeddb 등 풍부한 provider 생태계.

**Automerge** (Martin Kleppmann + Ink & Switch, 2017~): "Designing Data-Intensive Applications"의 저자가 주도. 학술적 엄밀성과 *개발자 친화성* 강조. Immutable JSON-like API. 2.0에서 Rust 코어로 재작성하며 성능 격차 좁힘. Multi-language(JS, Rust, Swift, Python WIP) 지원.

두 라이브러리의 존재 이유는 *철학 차이*다. Yjs는 "최고 성능 + JS 중심 도구체인"을 추구하고, Automerge는 "올바른 모델 + cross-platform"을 추구한다. 같은 문제의 다른 해.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "Yjs가 빠르니까 무조건 Yjs."**
성능은 워크로드 의존. 대용량 텍스트 협업은 Yjs가 우월하지만 구조화된 도메인 데이터(스키마 있는 JSON) 동기화는 Automerge의 API가 더 자연스럽고 *디버깅이 쉽다*.

**오해 2: "Automerge 1.x는 느렸다 → 지금도 느리다."**
2.0(2022)에서 Rust 코어 도입으로 큰 격차 해소. 2024 기준 두 라이브러리 성능은 비슷한 자릿수. 일부 워크로드는 여전히 Yjs 우위지만 차이가 압도적이지 않음.

**오해 3: "둘 다 wire format이 호환된다."**
호환 안 됨. Y.Doc binary와 Automerge save binary는 완전히 다른 포맷. 한 앱에서 한쪽만 골라야 한다.

**오해 4: "Awareness는 CRDT의 일부."**
아니다. Awareness(누가 어디 커서를 두고 있나, 누가 온라인인가)는 *임시 데이터*로 CRDT처럼 영구 저장하면 안 된다. Yjs는 별도 awareness 프로토콜을 제공, Automerge는 사용자가 직접 구현해야 함.

## ✨ 올바른 이해와 사용

핵심 비교:

| 측면 | Yjs | Automerge |
|------|-----|-----------|
| **언어** | JavaScript 1급 (코어 JS) | Rust 1급, JS 바인딩 |
| **API 스타일** | Mutable shared types (`map.set`) | Immutable functional (`Automerge.change`) |
| **데이터 모델** | Shared types 트리 (Y.Map/Y.Array/Y.Text) | JSON 1급 |
| **History** | 비공식 (snapshot 기반 가능) | 1급 (Automerge.history()) |
| **Branching/diff** | 없음 | `Automerge.fork`, `Automerge.diff` |
| **Awareness** | 내장 (y-protocols/awareness) | 직접 구현 |
| **Doc 크기** | 작음 (특히 텍스트) | 작음 (2.0+), 약간 더 큼 |
| **Encode/decode 속도** | 매우 빠름 | 빠름 (Rust), JS 바인딩 오버헤드 |
| **Multi-language** | 제한적 (Y-CRDT Rust 포팅 있음) | 1급 (JS, Rust, Swift in dev) |
| **에디터 통합** | 풍부 (CodeMirror, ProseMirror, TipTap, Monaco) | 적음 |
| **Provider 생태계** | 풍부 (websocket, webrtc, indexeddb, dat) | 적음 (자체 sync server, repo) |
| **메모리 사용** | 낮음 | 보통 (2.0+ 개선됨) |

## 🔬 내부 동작 원리

### Yjs 아키텍처

```
Y.Doc
├── store
│   └── clients: Map<clientID, Item[]>  ← op들이 client별로 저장
├── shared types (key → Y.Type)
│   ├── Y.Map
│   ├── Y.Array
│   ├── Y.Text
│   └── Y.XmlElement
└── encoders/decoders
    └── update format (변경 사항을 binary로)
```

핵심 알고리즘: **YATA (Yet Another Transformation Approach)** — RGA 변형. 각 Item은 left/right origin을 모두 가지며, 동시 삽입 시 (origin, clientID)로 결정적 순서.

업데이트 포맷: variable-length integer 인코딩, run-length encoding으로 연속 Item 압축.

### Automerge 아키텍처

```
Automerge.Doc
├── opSet (Rust 코어)
│   ├── ops: columnar storage
│   ├── actors: actor 메타데이터
│   └── indexes: 빠른 lookup
├── changes (변경 그룹)
│   └── 각 change = ops + deps (causal info)
└── JS proxy (.text, .list, .map → JS 객체처럼 보임)
```

핵심: **OpSet** + **OpId 정렬**. 모든 op는 (counter, actorID) OpId를 갖고, op 적용 순서는 OpId로 결정. Causal info는 *change의 deps*(이전 change들의 hash)로 표현.

Columnar storage: op들을 행이 아니라 *열 단위*로 저장(actor 열, counter 열, action 열 등). 같은 actor가 연속 op 하면 run-length로 압축.

### API 비교 — 같은 작업

**Yjs**:
```typescript
import * as Y from 'yjs';

const doc = new Y.Doc();
const todos = doc.getArray<Y.Map<any>>('todos');

// 추가
doc.transact(() => {
  const todo = new Y.Map();
  todo.set('title', 'Write report');
  todo.set('done', false);
  todos.push([todo]);
});

// 수정
doc.transact(() => {
  todos.get(0).set('done', true);
});

// 관찰
todos.observeDeep((events) => {
  console.log('changed!', events);
});

// 직렬화
const binary: Uint8Array = Y.encodeStateAsUpdate(doc);
const newDoc = new Y.Doc();
Y.applyUpdate(newDoc, binary);
```

**Automerge**:
```typescript
import * as Automerge from '@automerge/automerge';

type Todo = { title: string; done: boolean };
type Doc = { todos: Todo[] };

let doc = Automerge.from<Doc>({ todos: [] });

// 추가
doc = Automerge.change(doc, d => {
  d.todos.push({ title: 'Write report', done: false });
});

// 수정 (immutable: 새 doc 반환)
doc = Automerge.change(doc, d => {
  d.todos[0].done = true;
});

// 관찰: change 비교
const newDoc = Automerge.change(doc, d => { /* ... */ });
const patches = Automerge.diff(doc, newDoc);
console.log(patches);

// 직렬화
const binary: Uint8Array = Automerge.save(doc);
const restored = Automerge.load<Doc>(binary);
```

차이가 두드러지는 점:
- Yjs: mutable, 트랜잭션 명시, 옵저버 패턴
- Automerge: immutable, change 콜백, diff 비교

## 💻 실전 실험

### Awareness 비교

Yjs는 내장 awareness:
```typescript
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';

const doc = new Y.Doc();
const provider = new WebsocketProvider('wss://demos.yjs.dev', 'my-room', doc);

provider.awareness.setLocalState({
  user: { name: 'Alice', color: '#f00' },
  cursor: { line: 5, ch: 12 },
});

provider.awareness.on('change', () => {
  const states = provider.awareness.getStates();
  states.forEach((state, clientID) => {
    console.log(`Client ${clientID}: ${state.user.name} at line ${state.cursor.line}`);
  });
});

// awareness는 ephemeral — 클라이언트 disconnect 시 자동 사라짐
```

Automerge는 직접 구현:
```typescript
// Automerge는 awareness를 doc 안에 넣지 말 것을 권장.
// 별도 channel(WebSocket, BroadcastChannel)로 직접 송신.
import { io } from 'socket.io-client';

const socket = io('wss://my-server');
socket.emit('presence', {
  user: 'Alice',
  cursor: { line: 5, ch: 12 },
});

socket.on('presence', (data) => {
  // 다른 클라이언트의 presence 업데이트
});
```

### History — Automerge의 강점

```typescript
import * as Automerge from '@automerge/automerge';

let doc = Automerge.from<{ text: Automerge.Text }>({
  text: new Automerge.Text(),
});

doc = Automerge.change(doc, 'Initial draft', d => {
  d.text.insertAt(0, ...'Hello');
});

doc = Automerge.change(doc, 'Add greeting', d => {
  d.text.insertAt(d.text.length, ...', world!');
});

doc = Automerge.change(doc, 'Make formal', d => {
  d.text.deleteAt(0, 5);
  d.text.insertAt(0, ...'Greetings');
});

// History 조회
const history = Automerge.getHistory(doc);
for (const entry of history) {
  console.log(entry.change.message, entry.change.time);
  console.log('Snapshot at this point:', entry.snapshot.text.toString());
}
// Initial draft → "Hello"
// Add greeting → "Hello, world!"
// Make formal → "Greetings, world!"
```

Yjs로 동등한 작업은 *snapshot을 직접 관리*해야 한다(`Y.snapshot`, `Y.encodeSnapshotV2` 등이 있지만 1급 시민 아님).

### Branching — Automerge fork/merge

```typescript
let main = Automerge.from<{ todos: any[] }>({ todos: [] });
main = Automerge.change(main, d => d.todos.push({ title: 'A' }));

// branch off
let feature = Automerge.fork(main);
feature = Automerge.change(feature, d => d.todos.push({ title: 'B (feature)' }));

main = Automerge.change(main, d => d.todos.push({ title: 'C (main)' }));

// merge back
const merged = Automerge.merge(main, feature);
console.log(merged.todos);
// [{title:'A'}, {title:'C (main)'}, {title:'B (feature)'}]
// 또는 일관된 다른 순서 (CRDT 결정적)
```

git처럼 branch/merge — Automerge 특유의 기능. Yjs로는 흉내내려면 별도 Y.Doc을 만들어 update를 신중히 관리해야 함.

### Multi-language — Automerge with Rust

```rust
use automerge::{AutoCommit, ReadDoc, transaction::Transactable};

fn main() {
    let mut doc = AutoCommit::new();
    doc.put(automerge::ROOT, "title", "My document").unwrap();
    
    let list = doc.put_object(automerge::ROOT, "items", automerge::ObjType::List).unwrap();
    doc.insert(&list, 0, "first").unwrap();
    doc.insert(&list, 1, "second").unwrap();
    
    // Save & send over network
    let binary = doc.save();
    
    // 다른 노드(JS, Swift)가 같은 binary 로드 가능
}
```

JS 클라이언트와 Rust 서버가 같은 Automerge doc을 공유 가능 — wire format 호환. Yjs는 이 시나리오를 위해 y-crdt(Rust 포팅)가 있지만 아직 features parity가 완전하지 않음.

## 📊 비교와 측정

벤치마크 결과 (Kevin Jahns의 crdt-benchmarks, B4 시나리오: 실제 텍스트 편집 trace 18만 op):

| 지표 | Yjs | Automerge 2.0 (Rust 코어) | 
|------|-----|---------------------------|
| 메모리 사용 | ~30MB | ~50MB |
| 적용 시간 | ~700ms | ~2000ms |
| 인코드 시간 | ~10ms | ~60ms |
| Doc 크기 (encoded) | ~159KB | ~145KB |
| Doc 크기 (parsed) | ~5MB | ~12MB |

소규모 doc(< 1만 op):
- 두 라이브러리 성능 비슷
- API 선호도가 더 큰 결정 요인

대규모 doc(> 10만 op):
- Yjs 우월 (메모리, 시간 모두)
- Automerge는 partial loading 같은 전략 필요

**워크로드별 권장**:

| 워크로드 | 권장 |
|---------|------|
| 협업 텍스트 에디터 (Google Docs 류) | **Yjs** — 성능 + 에디터 통합 |
| 코드 협업 (CodePen, repl.it 류) | **Yjs** — CodeMirror/Monaco 1급 통합 |
| 구조화된 협업 (Notion 류 블록) | 둘 다 가능, **Automerge**가 모델 단순 |
| 멀티 플랫폼 동기화 (모바일/데스크탑/웹) | **Automerge** — Rust 코어, multi-language |
| Git-like history/branching 필요 | **Automerge** — 1급 지원 |
| 빠른 실시간 동기 + Awareness | **Yjs** — provider 풍부 |
| 오프라인 우선 + 가끔 동기 | 둘 다 가능 |

## 🤔 트레이드오프

**Yjs를 택하면 잃는 것**:
- Cross-language 어려움 (JS 코어, 다른 언어는 보조적)
- History/branching 1급 지원 없음
- Functional/immutable 모델 선호자에겐 API가 낯섦
- Awareness는 좋지만 그 이상의 *presence protocol*은 직접 구축

**Automerge를 택하면 잃는 것**:
- 일부 워크로드에서 성능 격차
- 에디터 통합 약함 (CodeMirror/ProseMirror plugin 있지만 Yjs만큼 매끄럽지 않음)
- Provider 생태계 작음 (자체 sync server, automerge-repo가 주된 인프라)
- Awareness 직접 구축

**섞어 쓸 수 있나?**: 같은 데이터에 두 라이브러리를 동시에 못 씀(wire format 다름). 단, 앱 내에서 *데이터 종류별로 분리*는 가능: "텍스트 에디터는 Yjs, 메타데이터는 Automerge". 운영 복잡도가 늘어나서 권장 안 함.

**미래 시점**:
- Yjs: ProseMirror/CodeMirror 결합으로 협업 에디터 분야 표준 지속
- Automerge: Ink & Switch의 R&D에 힘입어 local-first 패턴의 reference implementation 역할

## 📌 핵심 정리

1. **Yjs**: 성능 + 에디터 통합 + JS 중심. 협업 텍스트 에디터의 사실상 표준.
2. **Automerge**: JSON 1급 + Rust 코어 + multi-language + history/branching. local-first 일반 도구.
3. API 차이: Yjs는 **mutable shared types**(transact 내 set), Automerge는 **immutable functional**(change 콜백).
4. Wire format 호환 안 됨 — 한 앱에서 한쪽만 선택.
5. **Awareness**: Yjs는 내장(y-protocols), Automerge는 직접 구현.
6. 일반 권장: *텍스트 협업 = Yjs*, *구조화 데이터 + 멀티 플랫폼 = Automerge*.
7. 둘 다 production-ready. 선택은 워크로드와 팀 도구체인의 함수.

## 🤔 생각해볼 문제

**Q1.** Notion 같은 *블록 기반 문서*(각 블록이 text/list/image/code)를 만든다. Yjs와 Automerge 중 어느 쪽이 더 자연스러운가? 왜?

> 💡 **해설**: 답은 *경우에 따라*. **Yjs**가 자연스러운 점: 텍스트가 핵심이라 각 블록의 텍스트를 Y.Text로 하면 에디터 통합(TipTap, ProseMirror)이 매끄럽다. Y.Map으로 블록 메타(type, attrs), Y.Array로 블록 순서. 성능 우수. **Automerge**가 자연스러운 점: 블록을 `{ type, attrs, children }` 같은 nested JSON으로 자연스럽게 표현, history/diff로 "30분 전 버전" 같은 기능 무료. 모바일 앱(iOS Swift)에서 같은 doc을 다루기도 쉬움. *실전 결정*: 사용자가 *문서를 쓰는* 시간 비중이 크면 Yjs(에디터 매끄러움이 UX 차이를 만듦). 사용자가 *데이터를 조회/관리*하는 비중이 크면 Automerge. Notion 자체는 자체 CRDT를 쓰지만 두 라이브러리 중 고른다면 Yjs 쪽으로 기우는 게 일반적.

**Q2.** Yjs의 mutable API와 Automerge의 immutable API는 각각 어떤 종류의 버그를 *유발하기 쉽고* 어떤 종류는 *예방하기 쉬운가*?

> 💡 **해설**: **Yjs (mutable)** 유발하기 쉬운 버그: 트랜잭션 잊고 여러 set 호출 → 동기화 시 분리된 op들로 전송, 부분 머지 가능성. 옵저버 안에서 또 set → 무한 루프. 같은 Y.Type을 두 Y.Map에 attach → 한쪽 detach 시 다른 쪽도 영향. 예방: 명시적 mutation으로 *변경 의도가 코드에 직접 보임*. **Automerge (immutable)** 유발하기 쉬운 버그: change 콜백 안에서 외부 mutable 상태 캡처 → 콜백 재실행 시 다른 결과. doc = Automerge.change(...) 할당 잊음 → 변경이 적용 안 됨 (silent bug). 큰 doc에서 매 change마다 새 doc 만드는 비용. 예방: immutability로 race condition이 거의 없음. diff/patch로 무엇이 변했는지 추적이 쉽다. *결론*: 두 모델 모두 함정 있고 둘 다 *팀이 패턴을 숙지*해야 한다. Yjs는 명령형 사고, Automerge는 함수형 사고가 자연스러운 팀에 맞는다.

**Q3.** 5년 후 두 라이브러리 중 한쪽으로 마이그레이션해야 한다고 하자(예: 회사가 멀티 플랫폼으로 확대하며 Yjs → Automerge 검토). 어떤 단계로 진행해야 하나?

> 💡 **해설**: Wire format이 호환 안 되니 *데이터 변환*이 필요. (1) **현재 상태 추출**: 모든 활성 Yjs doc을 일반 JSON으로 export (`Y.Map.toJSON()` 류). (2) **Automerge로 변환**: 같은 데이터를 `Automerge.from(json)`으로 새 doc 생성. **History는 잃는다** — Yjs의 op 시퀀스를 Automerge op 시퀀스로 직역할 수 없음. 새 doc은 "한 번의 change로 만들어진" history만 갖는다. (3) **마이그레이션 윈도우**: 모든 사용자가 *동시에* 새 클라이언트로 전환해야 함. 일부가 Yjs를 계속 쓰면 양쪽이 격리됨. 보통 (a) 새 기능을 새 라이브러리로 작성, (b) 사용자 점진적 이전(deadline 통보), (c) 마이그레이션 종료 후 구 클라이언트 거부. (4) **검증**: 변환된 doc이 원본과 의미적으로 동등한지 자동 테스트. *실전 교훈*: CRDT 라이브러리 선택은 *5년 결정*이다. 초기에 *데이터 추상화 레이어*를 두어(예: `Repo.save(todo)` 같은 자체 API) 라이브러리를 캡슐화하면 미래 변경이 덜 고통스럽다. 두 라이브러리 모두 그 캡슐화 위에서 어댑터로 끼우는 패턴이 권장.

---

<div align="center">

**[⬅️ 이전: 메타데이터 비용](./05-metadata-cost-and-gc.md)** | **[홈으로 🏠](../README.md)**

</div>
