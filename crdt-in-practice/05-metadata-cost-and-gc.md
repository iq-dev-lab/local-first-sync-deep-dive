# 메타데이터 비용 — tombstone 누적과 GC

## 🎯 핵심 질문

"Hello"를 입력했다가 지웠다. 다시 입력하고 다시 지웠다. 만 번 반복했다. 화면에 보이는 텍스트는 빈 문자열이지만 디스크의 CRDT doc은 얼마나 클까? 1만 번 편집한 1KB 문서가 raw text 대비 200배가 되는 일은 왜 일어나며, 어떻게 막는가? CRDT가 "수렴은 보장하지만 메모리는 보장하지 않는다"는 비판은 정당한가? Yjs와 Automerge가 실제로 어떤 GC/compaction 전략으로 이 문제를 다루는가?

## 🔍 왜 이게 존재하는가

CRDT는 *과거 op를 잊으면 안 된다*는 근본 제약이 있다. 이유는 두 가지.

1. **Causal correctness**: 미래의 op가 "이 id 다음에 삽입" 같은 참조를 할 수 있다. id를 지우면 그 참조가 깨진다.
2. **Tombstone semantics**: "삭제됨"이라는 정보 자체가 필요하다. 그냥 빼버리면 다른 노드의 "이 원소가 아직 있다"는 op가 머지 시 원소를 *부활*시킨다.

따라서 CRDT는 **모든 변경 이력의 메타데이터를 들고 다닌다**. 이는 단순히 doc 크기 문제가 아니다:
- 디스크 사용량 증가
- 네트워크 동기화 비용 증가
- 메모리 사용량 증가 (모든 메타데이터가 RAM에 로드되는 경우)
- 머지/parse 시간 증가

해법은 **GC(garbage collection)**다. 안전하게 잊을 수 있는 op를 식별해 메타데이터를 압축한다. 핵심 개념은 *causal stability* — "모든 활성 노드가 이 op 이후의 상태를 봤다"가 확정되면 그 이전 메타데이터를 안전히 버릴 수 있다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "CRDT doc 크기는 실제 데이터 크기에 비례한다."**
*변경 횟수*에 비례한다. 1KB 텍스트를 1만 번 수정하면 doc은 수백 KB가 될 수 있다.

**오해 2: "삭제하면 메타데이터가 줄어든다."**
오히려 늘어난다. 삭제는 *tombstone을 추가*하는 작업이라서. 빈 텍스트의 doc이 1MB일 수 있다.

**오해 3: "Yjs의 gc 옵션을 켜면 모든 tombstone이 사라진다."**
부분적으로만 사라진다. Yjs gc는 *deleted Item의 content*를 버리지만 *id와 origin chain은 유지*한다(다른 op의 참조를 위해). 진정한 압축은 *snapshot*이 필요.

**오해 4: "Causal stability를 확인하려면 모든 노드의 통신이 필요하다."**
정확히 그렇다. 그래서 *server-coordinated* GC가 일반적이다. P2P 환경에선 GC가 매우 어렵다.

## ✨ 올바른 이해와 사용

메타데이터의 종류와 GC 가능성:

| 메타데이터 종류 | 무엇 | 언제 GC 가능? |
|---------------|-----|-------------|
| Unique id (clientId, clock) | 모든 op에 1개 | causal stability 후 — id가 더 참조되지 않을 때 |
| Tombstone | 삭제 표시 | 모든 노드가 삭제를 본 후 |
| Causal info (origin, vector clock) | op 간 관계 | 다음 snapshot 만든 후 |
| Old content (전 버전) | history | history 기능 안 쓰면 즉시 |

전략 4가지:

1. **즉시 GC** (Yjs `gc: true`): deleted Item content 즉시 버림. id는 유지.
2. **Causal stability GC**: 모든 노드 ack 후 tombstone까지 제거.
3. **Snapshot + truncation**: 주기적으로 *현재 상태 스냅샷* 만들고 그 이전 op 전부 버림. 오래된 client는 reset 필요.
4. **Compaction**: op 시퀀스를 동등한 더 작은 시퀀스로 재인코딩 (Automerge 2.0+).

## 🔬 내부 동작 원리

### Yjs gc 옵션

```typescript
const doc = new Y.Doc({ gc: true });  // 기본값 true
const text = doc.getText('t');

text.insert(0, 'Hello');
text.delete(0, 5);

// Yjs 내부:
//   Item(id=(c,0), content="Hello", deleted=true) 
//   → gc=true면 content="" 또는 ContentDeleted로 치환
//   → id, origin chain은 유지 (다음 op가 참조할 수 있어서)
```

content를 버리는 것만으로도 비용 절감(특히 큰 deleted 블록). 하지만 id는 유지되어 *id 자체의 메타데이터*는 남는다. 1만 번 삽입/삭제하면 1만 개 빈 Item이 chain에 남음.

### Causal stability 기반 GC

```
3개 노드 A, B, C.
state vector:
  A: {A:100, B:50, C:30}
  B: {A:80, B:50, C:30}
  C: {A:100, B:50, C:30}

서버가 모든 클라이언트의 state vector를 수집.
"모든 노드가 본" 시점 = element-wise min = {A:80, B:50, C:30}

따라서 op (A, 79) 이전의 모든 op는 causally stable.
이 op들을 *snapshot*으로 압축, 원본 op 삭제.

B가 늦었으므로 B의 op는 (B,50) 이하만 안전. 
B가 더 catch up할 때까지 (A,80)~(A,100) op는 못 버린다.
```

핵심 어려움: *어떤 노드*를 active 노드로 카운트할지. 한 클라이언트가 한 달 오프라인이면 그를 기다리느라 GC 못 함 → 무한 누적. 정책: "30일 미접속 클라이언트는 *재설정 강제*"가 일반적.

### Snapshot

```
현재 상태:
  Doc state = op 1, 2, 3, ..., 10000 모두 보존
  Doc 크기 = 200KB

Snapshot 만들기:
  "op 1~9000을 합친 결과 = 텍스트 'Final state'"를 binary로 인코딩
  새 Doc state = snapshot(9000) + op 9001~10000
  Doc 크기 = 50KB

trade-off: 
  - snapshot 이전 시점의 history 잃음
  - snapshot 이전 시점의 op를 가진 오프라인 클라이언트는 *reset* 필요
```

### Automerge compaction

Automerge 2.0+는 *columnar storage*로 op들을 인코딩하고 compaction 시 동등한 더 작은 표현으로 변환.

```
원본: [op1, op2, op3, ...] 각자 (actor, counter, action, ref, value)
columnar: actors[], counters[], actions[], refs[], values[] 
         각 column 안에서 delta encoding, run-length encoding 적용

추가: load 시 자동 compact, save 시 더 압축된 binary
```

`Automerge.save(doc)`이 호출하는 함수가 내부적으로 compaction을 수행. doc 크기 절감 효과 큼.

## 💻 실전 실험

### 실측 1 — Yjs 1만 번 편집

```typescript
import * as Y from 'yjs';

function bytes(update: Uint8Array): number {
  return update.byteLength;
}

// gc:false로 측정 시작
const doc = new Y.Doc({ gc: false });
const text = doc.getText('t');

text.insert(0, 'Hello world');
const initial = bytes(Y.encodeStateAsUpdate(doc));

// 1만 번: 매번 끝에 'x' 추가했다가 삭제
for (let i = 0; i < 10000; i++) {
  text.insert(text.length, 'x');
  text.delete(text.length - 1, 1);
}

const finalNoGc = bytes(Y.encodeStateAsUpdate(doc));
console.log(`초기: ${initial}B, gc=false 후: ${finalNoGc}B`);
// 예: 초기 ~40B, gc=false 후 ~640KB

// 같은 시나리오 gc:true
const doc2 = new Y.Doc({ gc: true });
const text2 = doc2.getText('t');
text2.insert(0, 'Hello world');
for (let i = 0; i < 10000; i++) {
  text2.insert(text2.length, 'x');
  text2.delete(text2.length - 1, 1);
}
const finalGc = bytes(Y.encodeStateAsUpdate(doc2));
console.log(`gc=true 후: ${finalGc}B`);
// 예: ~250KB (content는 줄였지만 id chain 유지)

// raw text는 단지 11바이트("Hello world")
console.log(`raw text: ${text.toString().length}B`);
```

전형적 결과:
- raw text: 11B
- Yjs gc=true: ~250KB (22000배)
- Yjs gc=false: ~640KB (58000배)

극단적이지만 1만 번 편집 시나리오의 메타데이터 누적을 잘 보여줌.

### 실측 2 — 더 현실적 시나리오

```typescript
// Letter draft: 200단어 작성, 50번 수정 (단어 교체)
const doc = new Y.Doc({ gc: true });
const text = doc.getText('t');

const initialText = 'Lorem ipsum dolor sit amet, '.repeat(40);  // ~1100B
text.insert(0, initialText);

// 50번의 부분 수정
for (let i = 0; i < 50; i++) {
  const pos = Math.floor(Math.random() * text.length);
  const len = Math.min(5, text.length - pos);
  text.delete(pos, len);
  text.insert(pos, `mod${i} `);
}

console.log(`Text length: ${text.toString().length}B`);
console.log(`Doc size: ${Y.encodeStateAsUpdate(doc).byteLength}B`);
// 예: text=1130B, doc=4500B (4배)
```

현실적 워크로드(편집 횟수 ≈ 단어 수)에서는 4~8배 정도. 1000배 같은 극단은 *반복적 add/delete*에서만.

### 실측 3 — Automerge

```typescript
import * as Automerge from '@automerge/automerge';

let doc = Automerge.from({ text: new Automerge.Text() });
doc = Automerge.change(doc, d => {
  d.text.insertAt(0, ...'Hello world');
});

for (let i = 0; i < 10000; i++) {
  doc = Automerge.change(doc, d => {
    d.text.insertAt(d.text.length, 'x');
    d.text.deleteAt(d.text.length - 1);
  });
}

const saved = Automerge.save(doc);
console.log(`Automerge doc: ${saved.byteLength}B`);
// 2.0+ columnar: ~80KB (Yjs와 비슷한 수준)

// 추가 compaction
const reloaded = Automerge.load(saved);
const resaved = Automerge.save(reloaded);
console.log(`Re-saved: ${resaved.byteLength}B`);
// 거의 동일 — Automerge.save 자체가 compact
```

### Snapshot 전략 — Yjs

```typescript
// 주기적으로 snapshot 만들기
function snapshot(doc: Y.Doc): { snap: Uint8Array; cutoff: Map<number, number> } {
  const snap = Y.encodeStateAsUpdate(doc);
  const cutoff = new Map<number, number>();
  doc.store.clients.forEach((items, clientID) => {
    cutoff.set(clientID, items[items.length - 1].id.clock + 1);
  });
  return { snap, cutoff };
}

// 새 클라이언트는 snapshot에서 시작
const fresh = new Y.Doc();
const { snap } = snapshot(largeDoc);
Y.applyUpdate(fresh, snap);
// fresh.size << largeDoc.size 가능 (snapshot이 잘 압축되었을 때)
```

서버 측에서 snapshot을 만들고 새 클라이언트에게 그것만 보내면 *효과적 GC*가 된다. 단, 오래된 클라이언트가 snapshot 이전 op로 재접속하면 거부.

## 📊 비교와 측정

| 시나리오 | raw 데이터 | Yjs gc=true | Yjs gc=false | Automerge |
|---------|----------|-------------|--------------|-----------|
| 빈 텍스트 + 0 편집 | 0B | ~30B | ~30B | ~80B |
| "Hello" 한 번 입력 | 5B | ~50B | ~50B | ~100B |
| 200단어 + 50 수정 | 1.1KB | ~4.5KB | ~6KB | ~5KB |
| 1KB + 1만 add/del | 1KB | ~250KB | ~640KB | ~80KB |
| 1MB 텍스트 (한 번에 입력) | 1MB | ~1.05MB | ~1.05MB | ~1.1MB |
| 협업 1000 op (5명) | ~50KB | ~100KB | ~200KB | ~120KB |

핵심 관찰:
- **편집 횟수가 크기를 결정** (데이터 크기보다)
- **Yjs gc=true는 ~2배 절감**
- **Automerge 2.0+는 Yjs와 비슷한 수준** (이전 버전은 5~10배 컸음)
- **반복 add/delete 워크로드는 어떤 라이브러리도 어려움**

snapshot 적용 시 대부분 시나리오에서 doc 크기 ≈ raw 크기 + 최근 op 수준으로 압축.

## 🤔 트레이드오프

**즉시 GC (gc:true)**:
- 장점: 자동, 빠름
- 단점: 부분적 (id chain 남음), history 손실

**Causal stability GC**:
- 장점: 안전하게 최대한 제거
- 단점: *모든 노드 통신* 필요, 오래된 클라이언트가 막힘

**Snapshot**:
- 장점: 극적 압축
- 단점: history 손실, 오래된 클라이언트 reset 강제

**Compaction (Automerge)**:
- 장점: 자동, history 보존
- 단점: load/save 시 CPU 비용

**운영 패턴**:
- 단기 동기화는 gc=true 활성
- 주 1회 server-side snapshot, 새 클라이언트는 snapshot부터 받음
- 30일 미접속 클라이언트는 강제 reset (full state 다시 받음)
- history가 필요한 도메인(audit log, time-travel)은 별도 append-only 저장에

**근본적 한계**: P2P 환경(서버 없음)에서는 *누가 활성인지 모름* → causal stability 계산 불가 → GC 매우 어려움. 이것이 Yjs/Automerge가 *완전 P2P*보다 *server-coordinated*에서 빛나는 이유.

## 📌 핵심 정리

1. CRDT doc 크기는 **데이터 크기가 아니라 변경 횟수**에 비례.
2. 메타데이터: **id, tombstone, causal info**. 모두 다른 op의 참조 때문에 함부로 못 버림.
3. **Yjs gc=true**는 deleted content 즉시 버림, id chain은 유지 (~2배 절감).
4. **Causal stability GC**가 가장 강력 — 모든 노드가 본 op 이전을 안전히 제거.
5. **Snapshot**은 극적 압축 가능, 단 history 손실 + 오래된 클라이언트 reset.
6. **Automerge 2.0+ columnar storage**는 자동 compaction으로 Yjs와 비슷한 효율.
7. P2P 환경의 GC는 어렵다. **Server-coordinated** 패턴이 실용적.

## 🤔 생각해볼 문제

**Q1.** Yjs의 gc=true는 *deleted content는 버리지만 id chain은 유지*한다. 왜 id를 못 버리나? 만약 버리면 어떤 일이 벌어지나?

> 💡 **해설**: id는 다른 op의 *origin*으로 참조된다. "Item X의 origin = Item Y의 id"라는 관계가 있는데 Y의 id를 버리면 X가 *어디에 위치하는지* 결정할 수 없다. 구체적으로: 오프라인 노드가 들고 있는 op가 머지될 때 그 op의 origin이 GC된 id를 가리키면 *고아 op*가 된다 — 위치를 결정할 수 없고 결과적으로 doc이 비결정적이 된다. 그래서 id chain은 그 op를 참조하는 다른 op가 *언젠가* 들어올 수 있는 한 살려둬야 한다. id chain까지 버리는 것은 *causal stability* 확인이 필요 — 모든 노드가 ack한 후에만 가능. 이것이 단순 gc 옵션을 넘어 server-side GC가 필요한 이유.

**Q2.** 사용자가 1만 단어 문서를 만들고 *전체를 삭제*했다. 그 직후 doc 크기는? 그것이 줄어들 수 있는 방법은?

> 💡 **해설**: 단순 삭제만 하면 *doc은 더 커진다*. 1만 단어를 표현하는 모든 Item이 살아있고(deleted=true), 거기에 *삭제 op들*이 추가로 메타데이터로 들어가니까. gc=true면 content는 비워지지만 id chain은 살아있어 여전히 큼. 줄이는 방법 셋: (1) **Snapshot** — "현재 상태=빈 텍스트"를 인코딩한 새 doc으로 교체. 단, 오프라인 동료가 들고 있을 op가 reapply될 수 있어 위험. (2) **Causal stability GC** — 모든 동료가 이 삭제를 본 후 tombstone까지 제거. (3) **새 Doc** — 사용자에게 "문서 보관함을 비웠습니다"를 보여주고 새 빈 Y.Doc 시작, 이전 doc은 별도 archive. (3)이 가장 안전한 실용적 선택.

**Q3.** P2P 협업 앱(서버 없음, 직접 WebRTC)을 만들고 있다. GC가 사실상 불가능하다고 했는데, 그렇다면 1년 사용 후 doc 크기를 어떻게 관리하는가?

> 💡 **해설**: 진정한 P2P에서 GC가 어려운 이유: 누가 "활성 노드"인지 모름. *모든* 과거 참여자가 다시 돌아올 가능성을 배제할 수 없으므로 causal stability를 계산할 수 없음. 실용적 접근: (1) **시간 기반 cutoff** — "30일 이상 새 op 안 한 클라이언트는 죽었다고 본다", 그 후 GC. 돌아온 클라이언트는 full reset. 정책으로 받아들임. (2) **부분 P2P** — *어떤 한 노드*를 임시 coordinator로 (예: 첫 접속자, 또는 가장 오래 머문 자)해서 그가 GC ack를 모음. 완전 대칭은 아니지만 P2P 정신과 양립. (3) **Append-only + snapshot** — 모든 op를 IPFS 같은 content-addressed에 저장하고, 주기적으로 합의된 snapshot을 만든다(이때 일시적 합의 — 예: BFT 가벼운 변형). (4) **수용** — 일부 사용 사례(짧은 협업 세션, history가 가치 있는 도큐먼트)에선 *doc이 커지는 것을 그냥 받아들임*. 100KB가 1MB 되어도 모바일에서 큰 문제 아닐 수 있음. 도메인 따라 결정.

---

<div align="center">

**[⬅️ 이전: 리스트와 맵 CRDT](./04-list-and-map-crdt.md)** | **[다음: 라이브러리 비교 ➡️](./06-libraries-yjs-automerge.md)**

</div>
