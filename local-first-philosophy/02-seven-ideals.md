# Local-first 7원칙

---

## 🎯 핵심 질문

- Ink & Switch가 제시한 7원칙은 단순한 선언인가, 기술 결정을 강제하는 제약인가?
- "No spinners(즉각성)" 원칙은 왜 동기/비동기 코드 구조를 송두리째 바꾸는가?
- 7번째 원칙(User ownership)이 왜 오픈 파일 포맷·E2E 암호화를 강제하는가?
- 5번째 원칙(Longevity)을 지키면 어떤 직렬화 포맷을 선택하게 되는가? Protobuf? JSON? CBOR?
- 7원칙은 트레이드오프 없이 모두 만족할 수 있는가, 아니면 충돌하는 지점이 있는가?
- "협업(Collaboration)" 원칙이 CRDT 도입을 사실상 강제하는 이유는?

---

## 🔍 왜 이게 존재하는가

2019년 Ink & Switch 연구소는 [Local-first software: You own your data, in spite of the cloud](https://www.inkandswitch.com/local-first/)라는 에세이에서 클라우드-중심 SaaS가 사용자에게서 빼앗아간 7가지 속성을 정리했다. 그들의 주장은 단순하다: **현대 SaaS의 편리함은 90년대 데스크톱 앱의 7가지 미덕을 희생한 결과다**.

```
+----------------------------------------------------------+
|  90년대 데스크톱 앱        |  2010년대 SaaS 앱           |
+----------------------------------------------------------+
|  즉각 반응 (디스크 I/O)    |  스피너 (네트워크 RTT)      |
|  내 파일은 내 디스크에      |  서버에 있고 접근 불가       |
|  네트워크 없어도 동작       |  네트워크 의존              |
|  파일 포맷 영구 호환        |  벤더 종료 시 데이터 손실    |
|  내 키, 내 데이터           |  플랫폼 운영자가 읽을 수 있음 |
|  협업 불가 (단점)           |  실시간 협업 (장점)         |
+----------------------------------------------------------+
```

7원칙은 **데스크톱의 7가지 미덕 + 클라우드의 협업**을 동시에 얻자는 선언이다. 그리고 이 선언은 추상적 가치가 아니라, 각각이 구체적 기술 결정을 강제한다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "오프라인 모드만 지원하면 local-first다"

```kotlin
// ❌ 7원칙 중 1~3만 지킨 "반쪽 local-first"
class HalfLocalFirstRepo {
    fun observe(): Flow<List<Item>> = room.dao().observe()  // ✓ 즉각성
    suspend fun save(item: Item) {
        room.dao().insert(item)                              // ✓ 네트워크 비의존
        WorkManager.enqueue(SyncWorker())                    // ✓ 백그라운드 동기화
    }
    // 그런데...
    // ✗ 4. Collaboration: 마지막 쓰기 승리(LWW) — 다중 편집 시 데이터 손실
    // ✗ 5. Longevity: 서버 API가 사라지면 사용자 데이터 의미 잃음
    // ✗ 6. Privacy: 평문으로 서버에 업로드
    // ✗ 7. Ownership: 사용자가 데이터 export 불가
}
```

대부분의 "오프라인 지원 앱"은 이 단계에서 멈춘다. 즉각성·오프라인·다기기는 비교적 쉽게 구현되지만, 협업·장기보존·프라이버시·소유권은 훨씬 깊은 결정이 필요하다.

### 오해 2: "원칙은 점수표다 — 5/7만 지키면 충분하다"

원칙들은 독립적이지 않다. 예를 들어 **6번(Privacy)**을 만족하려면 E2E 암호화가 필요한데, 이건 **4번(Collaboration)**의 서버측 충돌 해결을 불가능하게 만든다 (서버는 암호문만 보므로 OT/CRDT를 서버에서 못 돌린다). 따라서 충돌 해결은 클라이언트에서, CRDT로 해야 한다. 즉 **6번이 4번의 구현 방식을 강제**한다.

---

## ✨ 올바른 이해와 사용

7원칙을 각각 풀어보자.

### 1. No spinners — 즉각성

> "내 작업은 디스크 속도로 진행되어야 한다. 네트워크는 부가다."

```kotlin
// ✅ 강제되는 결정: 모든 사용자 동작이 디스크 쓰기로 끝난다
suspend fun userAction(input: T) {
    db.write(input)              // 디스크 I/O: <10ms
    // UI는 Flow<List<T>>를 통해 자동 갱신
    // 네트워크는 SyncEngine에 위임
}
```

**강제하는 결정**:
- 모든 mutation을 비동기 큐로 처리하는 동기화 엔진 필요 (Ch4)
- 클라이언트 측 ID 생성 (서버 ID 기다리지 않음)
- 반응형 쿼리 (Flow / Observable / Signal)

### 2. Multi-device — 다기기

> "내 노트북에서 쓴 내용은 내 폰에서 즉시 보여야 한다."

```kotlin
// ✅ 강제되는 결정: 모든 변경은 "이벤트(operation)" 형태로 저장
@Entity
data class Operation(
    val id: String,            // 클라이언트가 생성한 UUID
    val deviceId: String,      // 어느 기기에서 발생했는가
    val lamport: Long,         // 논리적 시간
    val type: OpType,
    val payload: ByteArray
)
```

**강제하는 결정**:
- 변경을 "스냅샷"이 아니라 "이벤트"로 저장 (event-sourcing)
- 기기별 식별자 (deviceId) 필요
- 동기화 프로토콜이 양방향 (push & pull)

### 3. Network optional — 네트워크 비의존

> "비행기 모드여도 풀-기능을 써야 한다. 네트워크는 부가다."

**강제하는 결정**:
- 모든 비즈니스 로직이 클라이언트에 있어야 함 (서버에만 있는 검증 불가)
- 인증조차도 오프라인에서 일정 시간 동작해야 함 (토큰 캐싱)
- "서버 검증"을 사후 검증(post-validation)으로 변경

```typescript
// 비행기 모드에서도 풀 기능
async function createDocument(title: string) {
  // 권한 체크도 로컬에 캐싱된 정책으로
  const policy = await db.policies.get('current');
  if (!policy.canCreate) throw new Error('권한 없음');
  
  return db.documents.add({
    id: ulid(),
    title,
    content: '',
    ownerId: localUser.id,
    createdAt: Date.now()
  });
}
```

### 4. Collaboration — 협업

> "둘 이상이 같은 문서를 동시에 편집해도 데이터가 보존되어야 한다."

이 원칙이 가장 까다롭다. 단순히 "마지막 쓰기 승리(LWW)"로 처리하면 한쪽 편집이 사라진다. 동시 편집을 손실 없이 병합하려면 CRDT 또는 OT가 필요하다.

```typescript
// ✅ Yjs (CRDT) 기반 협업 — 두 클라이언트가 동시 편집해도 수렴
import * as Y from 'yjs';

const doc = new Y.Doc();
const text = doc.getText('content');

// Client A
text.insert(0, '안녕');     // "안녕"
// Client B (동시에)
text.insert(0, '여보세요 '); // "여보세요 안녕" (자동 병합)
```

**강제하는 결정**:
- CRDT 자료 구조 도입 (Ch7~Ch9)
- 변경을 commutative·associative·idempotent 연산으로 표현
- 서버는 "메시지 릴레이" 역할, 충돌 해결은 클라이언트가

`distributed-systems-theory-deep-dive` 레포의 CRDT 이론 챕터에서 왜 commutativity가 강제되는지 자세히 다룬다.

### 5. Longevity — 장기 보존

> "10년 후에도 내 데이터를 열어볼 수 있어야 한다."

이건 단순히 "서비스가 닫히면 어떡하나"의 문제가 아니다. 데이터 포맷 자체가 영구적이어야 한다.

```
+---------+---------------------------------+--------------+
| 포맷    | Longevity 적합도                | 이유         |
+---------+---------------------------------+--------------+
| Protobuf| △ schema 필요                   | 동적 로드 어려움 |
| JSON    | ○ 텍스트, 어디서나 파싱          | 스키마 없음    |
| SQLite  | ◎ ISO 표준, 1000년 보관 약속     | 가장 안정      |
| Parquet | ○ 컬럼형, 분석에 적합            | 도구 의존      |
| 독자포맷| ✗                                | 회사 망하면 끝 |
+---------+---------------------------------+--------------+
```

**강제하는 결정**:
- 데이터 저장 포맷은 SQLite 또는 평문 JSON 권장
- 스키마 마이그레이션 코드를 클라이언트에 영구 보관
- "export to JSON" 기능 필수

### 6. Privacy — 프라이버시

> "내 데이터는 나만 읽을 수 있다. 서버 운영자도 읽지 못한다."

```typescript
// ✅ E2E 암호화 — 서버는 암호문만 본다
import { encrypt, decrypt } from './crypto';

async function syncUp(doc: Doc) {
  const ciphertext = await encrypt(doc.serialize(), userKey);
  await api.upload(doc.id, ciphertext);  // 서버는 내용 모름
}

async function syncDown(docId: string): Promise<Doc> {
  const ciphertext = await api.download(docId);
  const plain = await decrypt(ciphertext, userKey);
  return Doc.deserialize(plain);
}
```

**강제하는 결정**:
- E2E 암호화 → 서버는 충돌 해결 불가 → CRDT 필수
- 키 관리: 사용자가 비밀번호를 잃으면 데이터 영구 손실 (트레이드오프)
- 메타데이터 최소화 (제목·소유자도 암호화)

### 7. User ownership — 소유권

> "내 데이터는 내 것이다. 회사가 망해도, 계정이 정지되어도, 내가 export할 수 있다."

```typescript
// ✅ 어느 시점에서나 사용자가 자기 데이터를 추출 가능
async function exportAllData(): Promise<Blob> {
  const tables = ['documents', 'messages', 'tasks'];
  const dump: Record<string, any[]> = {};
  for (const t of tables) {
    dump[t] = await db.table(t).toArray();
  }
  return new Blob([JSON.stringify(dump, null, 2)], {
    type: 'application/json'
  });
}
```

**강제하는 결정**:
- 오픈/문서화된 데이터 포맷
- "내 데이터 다운로드" 기능 일급 시민
- 서버 의존 없이 단일 기기에서 풀 기능 가능

---

## 🔬 내부 동작 원리

원칙들 간의 의존성을 그려보면 다음과 같다.

```
                +----------------------+
                |  1. No spinners      |
                |  (즉각성)            |
                +-----------+----------+
                            |
                            | 강제
                            v
        +-------------------+--------------------+
        |  로컬 우선 DB + 비동기 동기화 엔진       |
        +-------------------+--------------------+
                            |
        +-------------------+------------------+
        |         |         |          |        |
        v         v         v          v        v
   [2. Multi]  [3. Net]  [4. Collab][5. Long][6. Priv]
   deviceId   비즈로직   CRDT       SQLite   E2E
   이벤트     클라     필수        Open      암호화
                       (6이 4 강제)포맷
                            |
                            v
                       서버는 암호문 → 충돌 해결 불가
                            → CRDT가 클라이언트에서 필수
                            → 4와 6은 강하게 결합
                            
                       모든 결정 → [7. Ownership]
                       오픈 포맷, export, 단일 기기 풀기능
```

핵심 통찰: **6번(Privacy)이 4번(Collaboration)의 구현 방식을 강제한다**. E2E 암호화를 적용하면 서버는 암호문만 볼 수 있다. 따라서 서버에서 OT 알고리즘을 돌릴 수 없다. 모든 충돌 해결은 클라이언트에서, CRDT의 commutative 연산으로 처리되어야 한다.

또 다른 통찰: **5번(Longevity)은 7번(Ownership)의 전제 조건**이다. 데이터를 갖고 있어도 포맷이 사라지면 의미가 없다. 따라서 SQLite 또는 JSON 같은 ISO 표준이 강제된다.

---

## 💻 실전 실험

7원칙 중 몇 개를 만족하는지 자가진단하는 체크리스트를 코드로 만들자.

```kotlin
// experiment.kt — 앱의 local-first 점수 측정
data class LocalFirstScore(
    val noSpinners: Boolean,
    val multiDevice: Boolean,
    val networkOptional: Boolean,
    val collaboration: Boolean,
    val longevity: Boolean,
    val privacy: Boolean,
    val ownership: Boolean
) {
    val score: Int = listOf(
        noSpinners, multiDevice, networkOptional,
        collaboration, longevity, privacy, ownership
    ).count { it }
}

class LocalFirstAuditor(private val app: AppInfo) {
    fun audit(): LocalFirstScore = LocalFirstScore(
        // 1. 사용자 동작 후 첫 UI 갱신까지 p99 < 50ms?
        noSpinners = measureP99WriteLatency() < 50,
        
        // 2. 두 기기에서 같은 계정 로그인 시 동기화되는가?
        multiDevice = testCrossDeviceSync(),
        
        // 3. 비행기 모드에서 핵심 기능 모두 가능?
        networkOptional = testOfflineFeatures().allPass,
        
        // 4. 동시 편집 시 데이터 손실 없는가?
        collaboration = testConcurrentEdit().noDataLoss,
        
        // 5. 데이터 포맷이 SQLite/JSON/표준?
        longevity = app.dataFormat in listOf("sqlite", "json", "cbor"),
        
        // 6. 서버에 평문이 저장되지 않는가?
        privacy = app.encryption == EncryptionMode.END_TO_END,
        
        // 7. "내 데이터 export" 기능이 있고 동작하는가?
        ownership = testExportFeature().producesUsableFile
    )
}

// 사용
fun main() {
    val score = LocalFirstAuditor(myApp).audit()
    println("Local-first score: ${score.score}/7")
    if (score.score < 3) println("⚠️ 단순한 오프라인 캐시 앱")
    if (score.score in 3..5) println("△ 부분 local-first")
    if (score.score >= 6) println("◎ 본격 local-first")
}
```

```bash
# Docker로 두 기기 시뮬레이션 환경 띄우기
docker-compose -f docker-compose.test.yml up -d
# clientA, clientB 컨테이너가 같은 동기화 서버를 바라봄
# 네트워크 단절 시뮬레이션은 toxiproxy로
```

---

## 📊 비교와 측정

대표 앱들이 7원칙을 얼마나 만족하는지 비교해보자.

| 앱 | 1.즉각 | 2.다기기 | 3.오프라인 | 4.협업 | 5.장기 | 6.프라이버시 | 7.소유권 | 점수 |
|---|---|---|---|---|---|---|---|---|
| Google Docs | ✗ | ◎ | △ | ◎ | △ | ✗ | △ | 2.5 |
| Notion | ✗ | ◎ | △ | ◎ | ✗ | ✗ | △ | 2.5 |
| Obsidian | ◎ | △ | ◎ | △ | ◎ | ◎ | ◎ | 6 |
| Linear | ◎ | ◎ | ◎ | ◎ | △ | ✗ | △ | 4.5 |
| Figma | ✗ | ◎ | ✗ | ◎ | ✗ | ✗ | △ | 2 |
| Apple Notes (E2E) | ◎ | ◎ | ◎ | △ | △ | ◎ | △ | 5 |
| Automerge 데모 | ◎ | ◎ | ◎ | ◎ | ◎ | ◎ | ◎ | 7 |

7점 만점인 상용 앱은 거의 없다. **현실은 트레이드오프의 결과**다. Notion·Figma는 협업·다기기에 집중하고 오프라인·프라이버시를 포기했다. Obsidian은 정반대다.

---

## 🤔 트레이드오프

7원칙 사이에는 다음과 같은 충돌이 존재한다.

**4 (Collaboration) ↔ 6 (Privacy)**: 서버측 OT 불가 → CRDT 강제 → 구현 복잡도 폭증

**5 (Longevity) ↔ 4 (Collaboration)**: 복잡한 CRDT 구조는 시간이 지나면 포맷 변경되기 쉬움. Yjs/Automerge의 binary 포맷은 영구 호환성을 약속하지만 외부 도구에서 읽기 어렵다.

**1 (No spinners) ↔ 2 (Multi-device)**: 즉각 반응을 보장하려면 로컬에서 응답, 그런데 다른 기기와 동기화하려면 어쩔 수 없이 latency 발생. "내 폰에서 보낸 메시지가 노트북에 보이기까지" 시간은 0이 될 수 없음.

**6 (Privacy) ↔ 7 (Ownership)**: E2E 암호화하면 사용자가 비밀번호를 잃었을 때 데이터 복구 불가. "소유"가 "영구 손실 위험"과 짝지어진다.

이 트레이드오프를 인지하고 의식적으로 선택해야 한다. 모든 원칙을 만족하려는 시도는 종종 어느 것도 제대로 만족하지 못한다.

---

## 📌 핵심 정리

```
7원칙 한 줄 요약:

1. No spinners      → 디스크 I/O 속도로 응답
2. Multi-device     → 이벤트 기반 동기화
3. Network optional → 풀 기능이 클라이언트에
4. Collaboration    → CRDT/OT로 손실 없는 병합
5. Longevity        → SQLite/JSON 같은 표준 포맷
6. Privacy          → E2E 암호화 (서버 = 암호문 릴레이)
7. User ownership   → 오픈 포맷 + export + 단일 기기 풀기능

핵심 강제 관계:
  6 강제 4의 구현(CRDT 클라이언트)
  5 강제 7의 전제 (영속 포맷)
  1 강제 모든 mutation의 비동기화
```

---

## 🤔 생각해볼 문제

**Q1.** 7원칙 중 가장 비용이 큰 원칙은 무엇인가? 그 비용은 정확히 어디에서 발생하는가?

> 💡 **해설**
> 
> 단연 **4번(Collaboration)**이다. 다른 원칙들은 비교적 명확한 기술로 해결된다 (Room/SQLite, 백그라운드 워커, E2E 라이브러리). 하지만 협업은 분산 시스템 이론(CRDT)을 클라이언트에 직접 구현해야 한다. 비용은 세 곳에서 발생한다. (1) 학습 곡선: Y-CRDT, Automerge, RGA, Logoot 등 다양한 알고리즘과 그 트레이드오프를 이해해야 함. (2) 메모리·디스크: CRDT는 "tombstone"이라 불리는 삭제 이력을 영구 보관해 메모리·디스크 사용량이 누적됨 (gc 전략 필요). (3) 디버깅: 두 클라이언트의 상태가 다를 때 그게 동기화 지연인지, CRDT 버그인지, 사용자 의도인지 구별이 어려움. 또한 6번(E2E)과 결합되면 서버에서 검증·복구가 불가능해 클라이언트 버그가 데이터 영구 손상으로 이어질 수 있음.

**Q2.** "7원칙 모두 만족하는 앱"이 거의 없는 이유는 기술적 한계인가, 비즈니스 모델 충돌인가?

> 💡 **해설**
> 
> 둘 다이지만 후자가 더 결정적이다. 기술적으로는 Automerge·Yjs·Y-Sweet 등이 7원칙 만족 가능성을 증명했다. 하지만 비즈니스 모델 충돌이 더 깊다. (1) **수익화 충돌**: 7번(Ownership)을 만족하면 사용자가 언제든 데이터를 빼서 경쟁 서비스로 옮길 수 있어 lock-in이 약해진다. SaaS의 표준 수익 모델은 lock-in에 기반한다. (2) **운영 충돌**: 6번(Privacy, E2E)을 만족하면 서버 운영자가 사용자 데이터를 분석할 수 없어 추천·광고·AI 학습이 불가능하다. 이게 빅테크의 핵심 비즈니스다. (3) **고객 지원 충돌**: 7번을 강하게 적용하면 사용자가 데이터를 잃었을 때 서버측에서 복구가 불가능 (E2E이므로). 고객 지원 비용이 폭증한다. 결국 local-first는 기술이라기보다 **다른 비즈니스 모델**을 요구한다: 사용자가 직접 지불하고, 데이터 휴대성에 가치를 두는 사용자층(개발자, 작가, 연구자).

**Q3.** 우리 앱이 7원칙 중 3개만 만족한다. 점진적으로 더 많이 만족시키려면 어떤 순서로 추가해야 하는가?

> 💡 **해설**
> 
> 순서가 중요하다. 잘못된 순서로 추가하면 나중에 큰 폭의 재작성이 필요하다. 추천 순서: **1 → 3 → 2 → 5 → 7 → 4 → 6**. 이유는 다음과 같다. (1) **1번(즉각성)이 먼저**: 모든 데이터 흐름의 기반. 로컬 DB 도입과 반응형 쿼리. (2) **3번(오프라인)**: 1번을 이미 했으면 거의 따라옴. 비즈니스 로직을 클라이언트로 이동. (3) **2번(다기기)**: 동기화 엔진 도입. 이때 이벤트 기반 변경 추적을 적용해야 나중에 4번(CRDT)을 적용하기 쉬움. **여기서 큰 결정**: 변경을 "스냅샷"이 아니라 "operation" 형태로 저장해야 4번을 나중에 추가 가능. (4) **5번(장기)**: SQLite/JSON 포맷 고정, 스키마 마이그레이션 정책 수립. (5) **7번(소유권)**: export 기능 추가. (6) **4번(협업)**: 가장 어렵고 가장 늦게. 이미 operation-based로 저장하고 있으면 CRDT 도입 가능. (7) **6번(프라이버시)**: 4번 이후. E2E를 먼저 적용하면 4번 구현 시 서버에서 도움받을 수 없어 더 어려워짐. 가장 흔한 실수는 2번(다기기)을 "마지막 쓰기 승리"로 빠르게 구현해놓고 나중에 4번(협업)을 추가하려다가 데이터 모델 전체를 재설계하는 것.

---

<div align="center">

**[⬅️ 이전: 문제 정의](./01-problem-statement.md)** | **[다음: 진실의 원천 이동 ➡️](./03-source-of-truth-shift.md)**

</div>
