# 순서와 인과 — 벡터·논리 시계

---

## 🎯 핵심 질문

- 왜 **`Date.now()` 만으로는 분산 시스템의 이벤트 순서를 정할 수 없는가**?
- **Lamport timestamp** 와 **Vector clock** 의 차이는? 각각 어떤 정보를 표현하는가?
- "답글이 원글보다 먼저 도착" 같은 **인과 위반** 은 실제 어떤 버그로 나타나는가?
- **Hybrid Logical Clock (HLC)** 가 두 세계(물리/논리)를 어떻게 결합하는가?
- Sync 엔진에서 인과 순서를 보존하지 않으면 사용자에게 어떤 모순이 보이는가?

---

## 🔍 왜 이게 존재하는가

"이 두 변경 중 어느 게 먼저 일어났나?" — 분산 시스템의 가장 어려운 질문 중 하나다.

같은 머신 안에서는 쉽다. 한 변수에 두 번 쓰면 두 번째가 마지막. 그러나 여러 기기가 동시에 같은 데이터를 수정하면:
- 기기 A: `Date.now() = 1717900000000` 에 title 을 "A" 로 변경
- 기기 B: `Date.now() = 1717899999500` 에 title 을 "B" 로 변경

LWW 로 "큰 timestamp 가 이긴다" 라면 A 가 이긴다. 그런데 사실 B 의 시계가 1초 빠르다면? 진짜 물리적 순서는 정반대다. **시계는 거짓말한다**.

NTP 동기로 ~50ms 오차로 줄일 수 있지만, 모바일 기기에서는 사용자가 시계를 수동으로 바꿀 수도 있다 (예: 게임 데일리 리워드 해킹). 1년 전으로 돌려놓은 폰에서 만든 변경이 다른 기기를 모두 덮어버린다.

Lamport (1978) 는 이 문제를 인식하고 "물리 시계 말고 **논리 시계 (logical clock)** 를 쓰자" 고 제안했다. 메시지를 주고받을 때마다 카운터를 올리고, 받은 카운터 + 1 로 자신을 갱신. 그러면 적어도 happens-before 관계는 보존된다.

Vector clock 은 한 발 더 나아가 "concurrent vs causally ordered" 를 구분할 수 있다. CRDT 의 기초 이론이 모두 여기서 시작한다.

> 자세한 이론은 `distributed-systems-theory-deep-dive` 의 시간/인과성 챕터 참고. 여기서는 sync 엔진 실무에 필요한 정도만 다룬다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "NTP 로 동기화하면 `Date.now()` 충분."**
NTP 오차 자체가 50~200ms 다. 두 기기가 같은 행을 50ms 안에 수정하면 순서가 뒤집힐 수 있다. 또 NTP 안 되는 환경(폐쇄망, 비행기 모드 복귀 직후)에서는 임의로 큰 오차. 사용자가 시계를 의도적으로 변경하면 무력화.

**오해 2: "Lamport timestamp 가 같으면 동시(concurrent) 사건이다."**
틀렸다. Lamport 는 happens-before(→) 를 보존하지만 그 역은 아니다. ts(A) < ts(B) 라고 A → B 라는 보장 없음. concurrent 여부를 판단하려면 vector clock 이 필요하다.

**오해 3: "Vector clock 은 너무 무거우니 production 에는 안 쓴다."**
Riak, Voldemort, Cassandra(일부), Yjs, Automerge 등 실제로 많이 쓴다. 노드(=actor) 수가 제한되면 비용도 제한된다. 핵심은 actor 단위(기기? 사용자? replica?)를 잘 정의하는 것.

**오해 4: "서버 단일 lsn 만 있으면 인과 보존된다."**
서버를 거치는 모든 변경에는 맞다. 그러나 (1) 오프라인 변경이 늦게 도착하거나 (2) p2p 직접 동기화나 (3) 다중 서버 샤딩에서는 단일 lsn 으로 부족하다.

**오해 5: "인과 위반은 드문 일이라 무시해도 된다."**
실제 버그 사례: 댓글이 게시물보다 먼저 나타남(parent 가 아직 없어 orphan), 결제 완료 알림이 결제 완료 이벤트보다 먼저 표시, "B 가 A 를 차단했다" 가 적용되기 전에 A 의 메시지 도착, 그룹 채팅 reply 가 원문보다 위에 표시 — 모두 실제 사례.

---

## ✨ 올바른 이해와 사용

**선택 기준** :

| 도구 | 장점 | 단점 | 적합한 상황 |
|------|-----|------|----------|
| 물리 timestamp (NTP) | 단순 | clock skew 취약 | 서버 단일, 정밀도 불필요 |
| Lamport timestamp | 가벼움, total order | concurrent 식별 불가 | 단순 순서만 필요 |
| Vector clock | concurrent 식별 | 크기 = #actors | CRDT, 다중 replica |
| HLC | 물리+논리 결합, NTP 친화 | 구현 미묘 | 분산 DB (CockroachDB, MongoDB) |

**Lamport 의 규칙** :
```
1. 로컬 이벤트: counter += 1
2. 메시지 전송: counter += 1, 메시지에 counter 첨부
3. 메시지 수신: counter = max(local, received) + 1
```

**Vector clock 의 규칙** :
```
각 actor i 마다 자신의 V[i] 만 증가시킬 수 있다.
- 로컬 이벤트: V[self] += 1
- 메시지 전송: V[self] += 1, V 첨부
- 메시지 수신: for all j: V[j] = max(V[j], received[j]); V[self] += 1

비교:
  V1 ≤ V2  ⟺  ∀i: V1[i] ≤ V2[i]
  V1 < V2  ⟺  V1 ≤ V2 and V1 ≠ V2   → "V1 happens-before V2"
  V1 ∥ V2  ⟺  not(V1 ≤ V2) and not(V2 ≤ V1)  → "concurrent"
```

---

## 🔬 내부 동작 원리

**Vector clock 예시** :

```
세 기기 A, B, C 가 협업.

A: V = [1,0,0]  edit title
A → B: V = [1,0,0]
B receives: V = [1,1,0]  edit body
B → C: V = [1,1,0]
C receives: V = [1,1,1]  add comment

이제 C 는 (1,1,1).
한편 A 는 (1,0,0) 상태에서 또 edit:
A: V = [2,0,0]

A → C: V = [2,0,0]
C 가 (1,1,1) 인 상태에서 (2,0,0) 을 받음:
- (2,0,0) ≤ (1,1,1)?  No (V[0]=2 > 1)
- (1,1,1) ≤ (2,0,0)?  No (V[1]=1 > 0)
→ concurrent! 충돌 처리 필요.
```

**HLC (Hybrid Logical Clock)** — Kulkarni et al, 2014:

```
구조: HLC = (l, c) — l 은 물리 시계 기반 큰 부분, c 는 작은 카운터

로컬 이벤트:
  pt = physical_time_now()
  l' = max(l, pt)
  c' = if l' == l then c+1 else 0
  return (l', c')

메시지 수신 (received hlc = (lm, cm)):
  pt = physical_time_now()
  l' = max(l, lm, pt)
  c' = match l':
    l' == l == lm → max(c, cm) + 1
    l' == l        → c + 1
    l' == lm       → cm + 1
    else           → 0
  return (l', c')

비교: 단순한 (l, c) lexicographic. 물리 시계와 일치하면서 인과 보존.
```

CockroachDB, YugabyteDB, MongoDB 가 HLC 를 쓴다. 8바이트 정수로 표현 가능(48bit 물리 + 16bit 카운터).

**Sync 엔진에서의 활용** :

```typescript
type Operation = {
  opId: string;
  rowId: string;
  field: string;
  value: any;
  hlc: [number, number];   // (l, c)
  actorId: string;          // 동률 시 tie-break
};

function compareOps(a: Operation, b: Operation): number {
  // HLC 우선
  if (a.hlc[0] !== b.hlc[0]) return a.hlc[0] - b.hlc[0];
  if (a.hlc[1] !== b.hlc[1]) return a.hlc[1] - b.hlc[1];
  // 동률 → actorId 로 결정적 tie-break
  return a.actorId.localeCompare(b.actorId);
}
```

이 비교가 결정적이어야(같은 두 op 에 대해 모든 노드가 같은 답) eventual consistency 가 성립한다.

---

## 💻 실전 실험

Kotlin HLC 구현:

```kotlin
class HybridLogicalClock {
    @Volatile private var l: Long = 0L
    @Volatile private var c: Int = 0
    private val lock = Any()

    fun now(): Hlc = synchronized(lock) {
        val pt = System.currentTimeMillis()
        val newL = maxOf(l, pt)
        val newC = if (newL == l) c + 1 else 0
        require(newC < (1 shl 16)) { "HLC counter overflow" }
        l = newL; c = newC
        Hlc(l, c)
    }

    fun receive(remote: Hlc): Hlc = synchronized(lock) {
        val pt = System.currentTimeMillis()
        val newL = maxOf(l, remote.l, pt)
        val newC = when (newL) {
            l, remote.l -> maxOf(
                if (newL == l) c else 0,
                if (newL == remote.l) remote.c else 0
            ) + 1
            else -> 0
        }
        l = newL; c = newC
        Hlc(l, c)
    }
}

data class Hlc(val l: Long, val c: Int) : Comparable<Hlc> {
    override fun compareTo(other: Hlc): Int =
        compareValuesBy(this, other, { it.l }, { it.c })
    fun encode(): Long = (l shl 16) or c.toLong()
}
```

**인과 위반 재현 실험** :

```typescript
// 댓글 시스템에서 인과 보존 안 한 경우
async function applyEvent(e: Event) {
  if (e.type === 'comment.created') {
    await db.comments.insert(e);  // ⚠️ parent post 존재 여부 확인 안 함
  }
  // ...
}

// 시나리오:
// 1. user A: post.create(id=P1)
// 2. user A: comment.create(parent=P1)
// 3. 두 이벤트가 다른 sync batch 로 도착
// 4. 받는 쪽에서 comment 가 먼저 도착하면 → FK violation 또는 orphan UI

// 해결: causal pending queue
const pending: Event[] = [];
async function applyEventCausal(e: Event) {
  if (e.parentHlc && !(await haveAppliedUpTo(e.parentHlc))) {
    pending.push(e);
    return;
  }
  await applyEvent(e);
  await drainPending();
}
```

---

## 📊 비교와 측정

**오버헤드** (1M 이벤트 기준):
- Physical timestamp: 8B/event = 8MB
- Lamport: 8B/event = 8MB
- HLC: 8B/event = 8MB
- Vector clock (10 actors): 80B/event = 80MB

**clock skew 영향** (LWW conflict resolution 결과):
- Skew 0~10ms: 인지 불가
- Skew 100ms~1s: 가끔 "내가 한 변경이 사라짐"
- Skew >1s: 빈번한 데이터 손실 신고
- Skew >1년 (악의적): 모든 동시 변경을 덮어씀

**측정 지표** :
- **causal violation rate** : parent 가 없는 event 가 도착하는 빈도
- **HLC drift** : 평균/최대 (HLC.l - physical_time)
- **pending queue size** : 인과 대기 중인 이벤트 개수

---

## 🤔 트레이드오프

**Total order ↔ Partial order** : 단일 lsn 또는 HLC 는 total order. Vector clock 은 partial order (concurrent 가 비교 불가). CRDT 는 partial order 를 받아들이고 그 위에서 merge 정의.

**시계 크기 ↔ 표현력** : Vector clock 이 가장 표현력 있지만 actor 가 많아질수록 무거워진다. Dotted version vectors, interval tree clocks 같은 최적화가 있다.

**복잡도 ↔ 정확도** : LWW + 단일 timestamp 가 가장 단순. HLC 가 다음. Full vector clock + CRDT 는 가장 견고하지만 구현 복잡. 앱의 동시 편집 빈도와 데이터 중요도에 따라 선택.

---

## 📌 핵심 정리

- 물리 시계는 NTP 가 있어도 **분산 시스템에서 사건 순서의 근거가 될 수 없다**.
- **Lamport timestamp** 는 happens-before 의 필요 조건은 보존하지만 동시성을 구분 못 한다.
- **Vector clock** 은 concurrent vs causally ordered 를 정확히 구분하지만 actor 수만큼 커진다.
- **HLC** 는 물리 시계의 의미성과 논리 시계의 인과성을 8바이트로 결합 — 분산 DB 의 사실상 표준.
- 인과 위반은 실제 UI 버그로 나타난다 (orphan comment, 차단 후 메시지 등) — sync 엔진은 parent dependency 를 만족할 때까지 pending 해야 한다.

---

## 🤔 생각해볼 문제

**Q1.** 채팅 앱에서 사용자가 "A 차단" → "A 에게서 마지막 메시지 도착" 순서로 했다. 그런데 다른 기기에서는 메시지가 차단보다 먼저 적용되어 알림이 떴다. 어떤 도구가 어떻게 도움이 되는가?

> 💡 **해설**
> 두 사건이 인과 관계(차단 → 메시지 처리 안 함)에 있다는 걸 표현하려면 단순 timestamp 로는 부족하다. HLC 또는 vector clock 으로 사건 발급. "차단 이벤트의 HLC" 보다 메시지 도착 처리 시점이 더 작으면 메시지는 보류 또는 무시. 더 정교하게는: "차단" 같은 정책 변경은 user 단위로 monotonic counter 를 두고, 메시지 처리 로직이 항상 최신 정책 counter 를 적용한 뒤 결정. 결국 sync 엔진이 인과 의존성(이 메시지는 이 정책 버전 이후에만 의미)을 명시적으로 모델링해야 한다. UI 측에서도 "차단된 사용자의 메시지" 는 알림 큐에서 사후 필터링하는 layered defense 추가.

**Q2.** Vector clock 을 도입했는데 actor 가 "사용자" 인지 "기기" 인지 "탭" 인지 정해야 한다. 어떤 기준으로 결정해야 하나?

> 💡 **해설**
> "동시에 같은 데이터를 독립적으로 수정할 수 있는 최소 단위" 가 actor. 사용자 단위면 한 사용자가 두 기기에서 동시 편집해도 같은 actor → 마지막 쓰기가 이전 쓰기를 단순 덮어씀(잘못된 결과). 기기 단위가 일반적으로 좋다 — 사용자가 폰과 노트북에서 동시 편집을 정확히 다룰 수 있다. 탭 단위까지 가면 한 기기에 탭이 100개면 vector clock 이 너무 커지므로 보통 안 함. 추가로, 협업 앱(같은 문서를 여러 사용자가 편집)에서는 "기기 × 사용자" 단위. Yjs 는 randomly assigned client_id 를 쓰고 클라이언트가 생성될 때마다 새 ID 를 받는다 (충돌 확률 무시). 단점: 같은 사람의 여러 기기/세션이 모두 별개 actor 로 카운트되어 vector 크기 증가.

**Q3.** HLC 를 도입했는데 한 기기의 시계가 실수로 1년 미래로 설정됐다. 어떤 일이 일어나며 어떻게 방어하나?

> 💡 **해설**
> HLC 의 `l = max(l, pt)` 규칙 때문에, 그 기기에서 만든 이벤트의 l 이 1년 미래값이 된다. 그 이벤트가 sync 되면 다른 모든 기기도 max 규칙으로 자신의 HLC 의 l 을 1년 미래로 끌어올린다. 이후 모든 LWW 비교에서 정상 기기의 모든 이벤트가 그 미래 이벤트에 밀린다(= 사실상 데이터 손실). 방어: (1) HLC 에 **drift 상한** 을 두기 — `max(l, pt)` 가 아니라 `min(max(l, pt), pt + MAX_DRIFT)` 로 제한. CockroachDB 의 max_offset (기본 500ms) 이 이 역할. drift 초과 노드는 신뢰 못한다고 거부. (2) 서버 측 도착 시 timestamp 검증 — 너무 미래 이벤트는 거부 또는 보정. (3) 클라이언트 시계가 의심되면 NTP/서버 시간을 기준으로 reset. 모바일 앱이라면 시스템 시계 대신 서버에서 받은 시간 기반의 monotonic 추적이 더 안전.

---

<div align="center">

**[⬅️ 이전: 멱등성](./03-idempotency.md)** | **[다음: 전송 계층 ➡️](./05-transport-batch-delta-realtime.md)**

</div>
