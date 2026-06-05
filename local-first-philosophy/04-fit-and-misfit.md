# 적합과 부적합 — 어떤 앱이 Local-first에 맞는가

---

## 🎯 핵심 질문

- Local-first가 모든 도메인에 맞지 않는 근본적 이유는 무엇인가?
- "강한 일관성이 필요한 도메인"은 정확히 어떤 도메인인가? 무엇이 그 요건을 만든다?
- 같은 도메인이라도 일부 기능만 local-first로 만들 수 있는가? (하이브리드)
- 적합·부적합을 판단하는 3가지 차원은 무엇인가?
- "이중 지불(double-spend)" 문제는 왜 local-first의 결정적 한계인가?
- 협업 빈도가 높을수록 local-first가 더 유리한가, 아니면 어떤 임계점이 있는가?

---

## 🔍 왜 이게 존재하는가

Local-first가 매력적이라는 이유로 모든 앱을 local-first로 만들려는 시도는 종종 실패한다. 이유는 본질적이다: **최종 수렴(eventual convergence)은 동시 변경의 손실 없는 병합을 보장하지만, "한 자원의 유일성"은 보장하지 않는다**.

```
시나리오: 콘서트 마지막 한 자리 예매

같은 사용자가 두 기기에서 동시에 그 좌석을 클릭한다.

[Local-first 모델]
폰:    좌석 A 예약 → 로컬 DB 확정 → "예약 완료" 표시
노트북: 좌석 A 예약 → 로컬 DB 확정 → "예약 완료" 표시
동기화: 두 변경이 만남 → ???
        - CRDT가 둘 다 받아들이면: 좌석 하나에 두 명 예약
        - LWW로 한쪽 버리면: 사용자는 "예약됐다"고 봤다가 사후 취소
        
어느 쪽이든 UX 재앙
```

이 문제의 핵심은 **자원의 유일성(uniqueness of resource)**이다. 같은 좌석을 두 사람에게 동시에 줄 수 없는 도메인에서는, 누군가가 권위적으로 "이미 임자 있음"을 선언해야 한다. 그 권위는 서버에 있어야 한다.

같은 본질을 가진 도메인: 항공권 좌석, 호텔 객실, 한정판 굿즈, 경매 입찰, 은행 잔고 차감, 재고 차감, 도메인 등록, 사용자명 등록.

반대로, 이 본질을 갖지 않는 도메인: 노트, 할일, 메모, 채팅, 그림, 코드, 캘린더 일정, 책갈피, 음악 플레이리스트.

차이를 만드는 것은 **"동시 변경이 서로 의미적으로 충돌하는가"**다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "협업 기능 있는 앱 = local-first 적합"

```
협업 노트 (Notion 류)  → 적합 ✓
협업 디자인 (Figma 류) → 적합 ✓ (다만 큰 파일은 별 문제)
협업 시트 (Sheets)      → 부분 적합 (수식 의존성 때문에 복잡)
협업 입찰 시스템         → 부적합 ✗ (낙찰가 유일성)
협업 좌석 선택           → 부적합 ✗ (좌석 유일성)
```

협업 자체가 적합 신호는 아니다. **"동시에 같은 객체를 만져도 의미가 모두 보존되는가"**가 신호다.

### 오해 2: "은행은 부적합이니까 가계부 앱도 부적합"

가계부는 적합하다. 왜냐하면:
- 사용자가 직접 입력하는 거래 내역은 그 사용자만의 데이터다 (동시 변경 거의 없음)
- 잔고가 음수가 되어도 사용자에게 문제 없음 (실제 돈이 빠지는 게 아님)
- 다기기 사용 시 같은 거래를 두 번 입력하면 사용자가 직접 발견·삭제

같은 "돈"이라도, **결제는 부적합 / 가계부는 적합**이다. 도메인 단어가 아니라 **자원의 유일성**이 판단 기준이다.

### 오해 3: "local-first 부적합이면 아예 다 서버 권위"

대부분의 앱은 **하이브리드**다. 부분 부분이 다른 권위 모델을 가진다.

```
예: 음악 스트리밍 앱
- 좋아요 표시:       local-first (사용자별, 동시 충돌 없음)
- 플레이리스트:      local-first
- 청취 기록:         local-first
- 구독 상태:         서버 권위 (결제 연동)
- 다운로드 권한:     서버 권위 (DRM)
- 재생 큐:           local-first (개인용)
```

전체 앱을 한 모델로 통일하려는 시도는 좋은 부분도 망가뜨린다.

---

## ✨ 올바른 이해와 사용

### 판단 기준 3차원

```kotlin
data class DomainFitness(
    val concurrentEditFrequency: Frequency,    // 동시 편집 빈도
    val resourceUniqueness: Boolean,           // 자원 유일성 필요
    val perUserIsolation: Boolean,             // 사용자별 분리 가능
    val staleReadTolerance: Tolerance,         // 오래된 읽기 허용도
    val rollbackAcceptability: Acceptability   // 사후 무효화 수용도
)

enum class Frequency { NEVER, RARE, FREQUENT, CONSTANT }
enum class Tolerance { NONE, SECONDS, MINUTES, HOURS }
enum class Acceptability { UNACCEPTABLE, INCONVENIENT, OK }

fun classify(d: DomainFitness): Recommendation = when {
    d.resourceUniqueness && d.rollbackAcceptability == Acceptability.UNACCEPTABLE 
        -> Recommendation.SERVER_AUTHORITATIVE
    d.perUserIsolation && d.concurrentEditFrequency == Frequency.NEVER 
        -> Recommendation.LOCAL_FIRST_EASY
    d.concurrentEditFrequency >= Frequency.FREQUENT && !d.resourceUniqueness 
        -> Recommendation.LOCAL_FIRST_WITH_CRDT
    else 
        -> Recommendation.HYBRID
}
```

### 결정 트리

```
시작: "이 앱(또는 기능)을 local-first로 만들 것인가?"
                            |
                            v
+-----------------------------------------------+
| Q1. 동시 변경이 의미적으로 충돌하는가?         |
| (같은 자원을 두 사람이 동시에 점유 불가)        |
+-----------------------------------------------+
            | YES                    | NO
            v                        v
+-------------------+      +-----------------------+
| Q2. 사후 무효화가 |      | Q3. 동시 편집 빈도?    |
| UX적으로 수용 가능?|     +-----------------------+
+-------------------+              | NEVER/RARE     | FREQUENT/CONSTANT
       | YES   | NO                v                v
       v       v          +----------------+ +-------------------+
  [낙관적     [서버         | Local-first    | | Local-first       |
   잠금 +     권위]         | (단순 LWW 가능)| | + CRDT 필수       |
   사후                     +----------------+ +-------------------+
   검증]                           |                    |
                                   v                    v
                          [Ch4 동기화 엔진]    [Ch7~Ch9 CRDT]
                          
서버 권위로 분류된 기능도 "오프라인 읽기 + 캐싱"은 가능.
완전 서버 권위 ≠ 사용자 경험 포기.
```

### 도메인별 분류표

| 도메인 | 자원 유일성 | 동시 편집 | 사용자 분리 | 권장 모델 | 비고 |
|---|---|---|---|---|---|
| 노트 (개인) | ✗ | 없음 | ◎ | Local-first easy | 가장 적합 |
| 노트 (공유) | ✗ | 빈번 | △ | Local-first + CRDT | Yjs/Automerge |
| 할일 | ✗ | 가끔 | ◎ | Local-first | Linear가 좋은 예 |
| 채팅 | ✗ | 빈번 | △ | Local-first + CRDT | 순서가 중요 |
| 코드 에디터 | ✗ | 빈번 | △ | Local-first + CRDT | VS Code Live Share |
| 그림판 | ✗ | 빈번 | △ | Local-first + CRDT | Excalidraw |
| 가계부 | ✗ | 없음 | ◎ | Local-first easy | 개인 기록 |
| 캘린더 (개인) | ✗ | 없음 | ◎ | Local-first | |
| 캘린더 (회의실) | ◎ | 빈번 | ✗ | 하이브리드 | 회의실 점유는 서버 |
| 은행 결제 | ◎ | 빈번 | ✗ | 서버 권위 | 이중 지불 불가 |
| 항공권 예약 | ◎ | 빈번 | ✗ | 서버 권위 | 좌석 유일 |
| 경매 | ◎ | 매우 빈번 | ✗ | 서버 권위 | 낙찰가 유일 |
| 재고 차감 | ◎ | 빈번 | ✗ | 서버 권위 | 음수 재고 불가 |
| 사용자명 등록 | ◎ | 가끔 | ✗ | 서버 권위 | 유니크 제약 |
| 게임 점수표 | △ | 빈번 | ◎ (자기 점수) | 하이브리드 | 점수=local, 랭킹=서버 |
| 음악 플레이어 | ✗ | 없음 | ◎ | Local-first | |
| 이메일 | ✗ | 없음 | ◎ | Local-first | 읽음 상태도 local 가능 |
| 영상 회의 | ✗ | 실시간 | ✗ | 실시간 스트림 | local-first 아님 |

---

## 🔬 내부 동작 원리

왜 "자원 유일성"이 결정적인지 깊이 보자.

### CRDT는 "병합"을 보장한다, "유일성"을 보장하지 않는다

```typescript
// CRDT의 본질: 두 상태를 합쳐도 정보 손실 없음
import * as Y from 'yjs';

const a = new Y.Doc();
const b = new Y.Doc();

a.getArray('seats').push(['booked-by-Alice']);
b.getArray('seats').push(['booked-by-Bob']);

// 두 상태를 교환·병합
Y.applyUpdate(a, Y.encodeStateAsUpdate(b));
Y.applyUpdate(b, Y.encodeStateAsUpdate(a));

console.log(a.getArray('seats').toArray());
// ['booked-by-Alice', 'booked-by-Bob']  ← 둘 다 보존됨
// 좌석 하나에 두 사람 ← 비즈니스적으로 잘못된 상태
```

CRDT는 두 클라이언트의 변경을 모두 보존한다. 이게 노트·채팅에는 좋다 (두 사람의 발언이 다 살아남는다). 좌석 예약에는 나쁘다 (한 좌석에 두 사람이 예약된 잘못된 상태).

해결책 1: **서버 권위 + 예약 확정 시점**
```typescript
async function bookSeat(seatId: string) {
  // 서버가 권위적 응답
  const res = await api.book(seatId);
  if (res.success) showSuccess();
  else showError('이미 예약된 좌석');
}
```

해결책 2: **2단계 (hold → confirm)** + local-first로 "장바구니"만
```typescript
// 장바구니에 담기: local-first (사용자별)
async function addToCart(seatId: string) {
  await db.cart.add({ seatId, addedAt: Date.now() });
}

// 결제: 서버 권위 (트랜잭션)
async function checkout() {
  const items = await db.cart.toArray();
  const res = await api.checkout(items);  // 서버 트랜잭션
  if (res.partialFailure) {
    // 일부 좌석 이미 다른 사람이 가져감
    showError(`${res.failedSeats}는 예약 불가`);
  }
}
```

### "사후 무효화"가 가능한 도메인은 부분 local-first 가능

```kotlin
// 예: 한정판 굿즈 사전 알림 등록 (선착순 X, 그냥 알림)
suspend fun registerAlert(productId: String) {
    // local-first: 즉시 "등록됨" 표시
    db.alerts.insert(Alert(productId, "PENDING"))
    syncEngine.push()
    // 서버에서 거부될 일 거의 없음, 거부되어도 단순 토스트로 안내 가능
}

// 예: 실제 한정판 굿즈 구매 (선착순 O)
suspend fun purchase(productId: String) {
    // 서버 권위: 응답 기다림
    val res = api.purchase(productId)  // 서버가 재고 차감 결정
    when (res) {
        is Success -> db.purchases.insert(res.purchase)
        is OutOfStock -> showSnackbar("매진")
    }
    // 사용자가 "구매 완료" 본 뒤 사후 무효화는 절대 불가
}
```

---

## 💻 실전 실험

자기 앱의 각 기능을 분류하는 워크시트를 코드로 만들자.

```kotlin
// FeatureClassifier.kt
data class Feature(
    val name: String,
    val description: String,
    val resourceUniqueness: Boolean,
    val concurrentEdits: Frequency,
    val perUserData: Boolean,
    val rollbackOk: Boolean
)

fun classify(f: Feature): Strategy = when {
    f.resourceUniqueness && !f.rollbackOk -> Strategy.ServerAuthoritative(
        reason = "자원 유일성 + 사후 무효화 불가 → 서버에서 결정 필수"
    )
    !f.resourceUniqueness && f.perUserData && f.concurrentEdits == Frequency.NEVER 
        -> Strategy.LocalFirstSimple(reason = "사용자별 데이터, 충돌 없음")
    !f.resourceUniqueness && f.concurrentEdits >= Frequency.FREQUENT 
        -> Strategy.LocalFirstWithCRDT(reason = "빈번한 동시 편집 → CRDT 필요")
    f.resourceUniqueness && f.rollbackOk 
        -> Strategy.Hybrid(reason = "낙관적 시도 + 사후 검증 가능")
    else -> Strategy.LocalFirstWithLWW(reason = "기본 케이스")
}

// 예시 적용
val features = listOf(
    Feature("노트 작성", "사용자가 자기 노트 편집", false, Frequency.NEVER, true, true),
    Feature("공유 노트 편집", "여러 사용자가 한 노트 편집", false, Frequency.FREQUENT, false, true),
    Feature("좌석 예약", "콘서트 좌석 선택", true, Frequency.FREQUENT, false, false),
    Feature("좋아요", "콘텐츠에 좋아요", false, Frequency.RARE, true, true),
    Feature("결제", "신용카드 결제", true, Frequency.NEVER, false, false),
    Feature("닉네임 변경", "유니크 닉네임", true, Frequency.RARE, true, false)
)

features.forEach { f ->
    println("${f.name}: ${classify(f)}")
}
// 노트 작성: LocalFirstSimple
// 공유 노트 편집: LocalFirstWithCRDT
// 좌석 예약: ServerAuthoritative
// 좋아요: LocalFirstSimple
// 결제: ServerAuthoritative
// 닉네임 변경: ServerAuthoritative
```

```yaml
# 하이브리드 앱의 데이터 흐름 시뮬레이션
# docker-compose.yml
services:
  local-db:        # SQLite로 local-first 부분
    image: sqlite
  sync-server:     # CRDT 동기화
    image: y-sweet
  auth-server:     # 서버 권위 부분 (결제, 닉네임)
    image: postgres
  rate-limiter:    # 어뷰징 방어
    image: redis
```

---

## 📊 비교와 측정

| 도메인 카테고리 | 권장 모델 | 예시 앱 | 핵심 이유 |
|---|---|---|---|
| 개인 문서 | Local-first easy | Bear, Obsidian | 동시 변경 없음 |
| 협업 문서 | Local-first + CRDT | Notion, Linear | 변경 병합으로 충분 |
| 실시간 협업 그림 | Local-first + CRDT | Excalidraw, Figma | 모든 stroke 보존 |
| 메신저 | Local-first + CRDT | iMessage, Signal | 순서 보존 + 오프라인 |
| 캘린더 (개인) | Local-first | Apple Calendar | 사용자별 |
| 예약 시스템 | 서버 권위 | 호텔, 항공권 | 자원 유일성 |
| 결제 | 서버 권위 | Stripe, Toss | 이중 지불 방지 |
| 경매 | 서버 권위 + 실시간 | eBay | 낙찰가 유일 |
| 게임 (멀티) | 서버 권위 + 예측 | 대부분 | 부정행위 방지 |
| 게임 (싱글) | Local-first | Stardew Valley | 자기 세이브 |
| 이메일 클라이언트 | Local-first | Outlook, Mail | 읽음/플래그 local |
| 음악/영상 스트림 | 하이브리드 | Spotify, Netflix | 좋아요=local, DRM=서버 |
| 영상 회의 | 실시간 스트림 | Zoom | local-first 부적합 |

---

## 🤔 트레이드오프

**Local-first 적합 도메인의 이점**:
- 즉각 반응 + 오프라인 + 다기기를 자연스럽게 얻음
- 서버 부하 분산 (대부분 작업이 클라이언트에서)
- 사용자 데이터 소유권 강화

**Local-first 부적합 도메인에 강행할 때의 위험**:
- 데이터 무결성 위반 (이중 예약, 이중 차감)
- 사후 무효화로 인한 UX 재앙 ("예약됐다"고 봤다가 취소)
- 보안 취약점 (클라이언트 권위는 위변조 가능)
- 어뷰징 방어 비용 증가

**하이브리드의 트레이드오프**:
- 두 모델의 경계를 사용자가 인지 (어떤 동작은 즉시, 어떤 동작은 스피너)
- 개발팀이 두 멘탈 모델을 동시에 유지
- 코드 복잡도 증가

---

## 📌 핵심 정리

```
적합 판단 3대 질문:

1. 자원 유일성 필요? (같은 것을 두 사람이 동시 점유 불가)
   YES → 서버 권위
   NO → 다음 질문

2. 사용자별로 분리 가능?
   YES → Local-first easy (LWW로 충분)
   NO → 다음 질문

3. 동시 편집 빈도?
   FREQUENT → Local-first + CRDT
   RARE → Local-first + LWW

대부분의 앱 = 하이브리드
  - 개인 데이터 부분: local-first
  - 공유 자원 부분: 서버 권위
  - 협업 부분: CRDT
```

---

## 🤔 생각해볼 문제

**Q1.** Slack 같은 메신저는 동시 편집이 빈번한데도 CRDT를 안 쓴다. 왜 잘 동작하는가?

> 💡 **해설**
> 
> 메시지의 본질이 "append-only"이기 때문이다. 메신저에서 두 사용자가 "동시에 메시지를 보내는" 것은 같은 객체를 동시에 편집하는 게 아니라 **각자 새로운 객체를 추가**하는 행위다. 객체 ID는 클라이언트가 생성(또는 서버가 부여한 ULID)하고, 두 메시지가 같은 ID를 가질 일은 없다. 따라서 단순히 두 메시지를 append하고 timestamp(또는 Lamport clock)로 정렬하면 끝. 이게 CRDT 중 가장 단순한 형태인 **G-Set(Grow-only Set)** 또는 **OR-Set**의 변형이다. Slack은 이걸 모르고 쓰는 게 아니라, 이 정도면 충분해서 명시적으로 CRDT 라이브러리를 안 쓸 뿐이다. 진짜 CRDT가 필요해지는 순간은 "같은 메시지를 두 사람이 동시에 편집(reaction, 수정)"하는 경우다. Slack의 메시지 수정은 LWW로 처리되어 한쪽이 사라질 수 있지만, 사용자가 인지하고 수동 해결 가능한 빈도라 문제가 안 된다. 만약 Google Docs처럼 한 메시지를 두 사람이 글자 단위로 동시 편집한다면 CRDT가 필수가 된다.

**Q2.** "은행 앱은 서버 권위"라고 했는데, 실제 토스/카카오뱅크 앱은 오프라인에서도 잔고를 보여준다. 이건 local-first인가?

> 💡 **해설**
> 
> 부분적으로 local-first다. 정확히는 **"읽기는 local-first 캐시, 쓰기는 서버 권위"** 하이브리드다. (1) 잔고 표시·거래 내역 조회·자산 분석은 마지막으로 본 데이터를 SQLite/Realm/CoreData에 캐싱해서 오프라인에서도 보여준다. 다만 "마지막 갱신: X분 전"이라는 표시로 신선도를 알린다. (2) 송금·결제는 절대 local-first가 아니다. 사용자가 "보내기"를 누르면 명확히 스피너가 뜨고 서버 응답을 기다린다. 응답 없이 "송금 완료" 화면을 보여주지 않는다 — 이중 송금 위험 때문이다. (3) 일부 기능은 "사후 검증 local-first"다. 예: 이체한도 변경, 알림 설정 같은 메타 설정은 로컬에서 먼저 반영하고 서버 동기화한다. 이게 잘 설계된 하이브리드의 모습이다 — 도메인의 본질에 따라 각 기능마다 권위 모델을 다르게 선택. "오프라인에서 뭔가 보이면 local-first다"는 오해이고, "쓰기의 권위가 어디 있는가"가 본질이다.

**Q3.** 우리 앱은 협업 빈도가 매우 높다 (실시간 화이트보드). CRDT 도입은 확정인데, 그래도 서버에 어떤 역할이 남는가?

> 💡 **해설**
> 
> CRDT를 써도 서버는 여러 중요한 역할을 한다. (1) **메시지 릴레이(WebSocket gateway)**: 클라이언트들이 서로 직접 P2P 연결하기 어려우므로 (NAT, 방화벽) 서버가 변경을 fan-out 한다. `realtime-client-networking-deep-dive`의 WebSocket 챕터 참고. (2) **인증·권한**: "이 사용자가 이 보드에 쓸 수 있는가" 검증. 클라이언트는 거짓말할 수 있으므로 서버에서 확인. (3) **권위적 백업**: 모든 클라이언트가 데이터를 잃었을 때 복구 가능한 저장소. CRDT의 binary state를 서버에 주기적으로 snapshot. (4) **새 참여자 부트스트랩**: 새 사용자가 보드에 들어왔을 때 처음부터의 모든 변경을 받는 게 아니라, 서버가 가진 최신 snapshot + 그 이후 변경만 전송 (state-based + delta). (5) **공간 회수(garbage collection)**: CRDT의 tombstone과 history가 무한히 쌓이지 않게 주기적으로 압축. 이건 서버에서 권위적으로 결정해야 모든 클라이언트가 같은 압축 상태를 받음. (6) **레이트 리미트·어뷰징 방어**: 한 사용자가 초당 1000개 stroke를 보내면 차단. (7) **권한 변경 전파**: 보드 소유자가 어떤 사용자를 내쫓으면 서버가 그 사용자의 WebSocket을 끊고 그 사용자의 변경을 받지 않음. CRDT가 클라이언트 자율성을 늘리지만, 서버는 협력의 인프라가 된다. Yjs의 y-websocket, Liveblocks, Y-Sweet 등이 이 패턴의 구현체다.

---

<div align="center">

**[⬅️ 이전: 진실의 원천 이동](./03-source-of-truth-shift.md)** | **[다음: 3층 아키텍처 개요 ➡️](./05-three-layer-architecture.md)**

</div>
