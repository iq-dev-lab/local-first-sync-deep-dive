# 동기 디버깅 — 충돌·수렴 실패 추적

## 🎯 핵심 질문

> "두 기기의 화면이 다르다. 둘 다 같은 문서를 열었고 같은 서버에 붙어 있는데, A 기기에는 '우유 사기'가 있고 B 기기에는 없다. CRDT는 수렴을 *보장*한다고 했는데, 무엇이 잘못된 건가? 어떤 작업이, 어떤 순서로, 어떤 인과 관계로 적용되었는지 어떻게 *재현 가능하게* 추적하는가?"

CRDT의 강력함은 *수학적 수렴 보장*이지만, 운영 현장에서는 그 보장이 깨지는 것처럼 *보이는* 순간이 자주 발생한다. 진짜 버그는 보통 CRDT 알고리즘이 아니라 그 주변(전송, 직렬화, persistence, clock skew, 인증 토큰)에 있다. 디버깅의 핵심은 *"무엇이 일어났는가"*를 시간 순으로 복원하는 능력이다.

## 🔍 왜 이게 존재하는가

전통적인 클라이언트-서버 모델에서는 "권위 있는 상태"가 한 곳(서버 DB)에 있고, 디버깅은 그 DB를 들여다보고 요청 로그와 대조하면 끝난다. 로컬-퍼스트는 다르다:

- **N개의 권위**: 모든 복제본이 동등하게 정통이다. "정답"이 한 곳에 없다.
- **부분 순서**: 작업은 wall-clock이 아니라 *causal*하게 정렬된다. "2시 5분에 추가됨"이라는 단일 사실이 존재하지 않을 수도 있다.
- **지연 동기화**: A 기기의 작업이 한 시간 후에 도착해 *과거 시점에* 끼어들 수 있다.

이 환경에서 "왜 A와 B가 다른가"를 답하려면 각 복제본의 작업 히스토리, causal 의존성, 네트워크 전송 이벤트, persistence 단계를 모두 합쳐서 한 줄의 타임라인으로 재구성해야 한다. 디버거가 단순히 변수 값을 보는 것을 넘어, *분산 시스템 관측 도구*가 되어야 한다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "CRDT라서 항상 수렴한다, 디버깅 필요 없다"**
수렴은 *동일한 작업 집합*이 적용되었을 때만 보장된다. 작업이 누락되거나 (네트워크 큐가 비워지지 않음, persistence 실패), 중복 적용되거나 (멱등성 깨진 wrapper), 변조되면 (잘못된 머지 코드) 수렴하지 않는다.

**오해 2: `console.log`로 충분하다**
단일 기기 로그로는 인과 관계가 보이지 않는다. "기기 A에서 op-123이 14:02에 적용됐다"는 정보만으로는 그것이 B의 op-456 *전*인지 *후*인지 알 수 없다. Lamport/Vector clock과 함께 봐야 의미가 생긴다.

**오해 3: "프로덕션에서 충돌이 안 나면 됐다"**
충돌이 *조용히* 잘못 해결되는 게 더 위험하다. 예를 들어 LWW에서 두 클라이언트의 clock skew가 1시간이라면, 늦게 도착한 변경이 항상 "최신"으로 인식되어 사용자의 최근 편집이 묻힌다. 충돌이 일어나는지조차 모르고 데이터가 사라진다.

**오해 4: "production 데이터를 그대로 재현 가능"**
실제로는 작업 로그를 별도로 보존하지 않으면 재현 불가능하다. CRDT 상태만 백업해서는 *어떻게 그 상태에 도달했는지* 알 수 없다.

## ✨ 올바른 이해와 사용

디버깅 도구는 다음 네 가지 능력을 갖춰야 한다:

1. **작업 로그 덤프** — 모든 복제본의 모든 작업을 시간·인과 정렬해 JSON으로 내보내기
2. **causal graph 시각화** — 누가 누구를 보고 다음 작업을 했는지 DAG로 표시
3. **복제본 diff** — 두 복제본의 상태 차이를 의미 있는 단위로 표시 (단순 byte diff 아님)
4. **replay buffer** — 작업 로그를 임의 순서로 재생해 같은 결과가 나오는지 확인

이 네 가지가 갖춰지면 사용자가 "내 할일이 사라졌어요"라고 신고했을 때, 그 기기의 로그를 받아서 정확히 *언제·왜* 해당 항목이 다른 작업에 의해 제거되었는지 1시간 안에 답할 수 있다.

## 🔬 내부 동작 원리

### Yjs/Automerge가 제공하는 히스토리

Yjs의 `Y.Doc`은 모든 변경을 `Y.Item`으로 보관하며, 각 item은 `(clientID, clock)` 쌍으로 식별된다. `Y.encodeStateAsUpdate(doc)`는 전체 히스토리를, `Y.encodeStateVector(doc)`는 "여기까지 알고 있다"를 보낸다. 디버깅 시에는 두 기기의 state vector를 비교해 *누가 누구의 무엇을 모르는지* 즉시 알 수 있다.

```typescript
// 두 기기 상태 비교
const svA = Y.encodeStateVector(docA)
const svB = Y.encodeStateVector(docB)
const missingInB = Y.encodeStateAsUpdate(docA, svB) // B가 모르는 A의 업데이트
const missingInA = Y.encodeStateAsUpdate(docB, svA)
console.log('B는 A의 업데이트', missingInB.byteLength, '바이트를 모름')
```

Automerge는 `Automerge.getHistory(doc)`로 commit 단위 히스토리를 반환한다. 각 commit은 `change.hash`, `change.deps`(부모 hash 배열), `change.ops`를 갖는다 — 이게 그대로 Merkle DAG다.

### OpenTelemetry 트레이싱

각 작업에 trace context를 매단다. 작업이 기기 A에서 시작 → 직렬화 → WebSocket 전송 → 서버 broadcast → 기기 B 수신 → apply의 전체 경로를 하나의 span tree로 묶으면, "어디서 5초가 걸렸는가"가 즉시 보인다.

```
Trace: op_add_todo (trace_id=abc123)
├── client_A.create (5ms)
├── client_A.encode (2ms)
├── network.send (250ms)
├── server.broadcast (8ms)
│   └── network.deliver → client_B (180ms)
└── client_B.apply (3ms)
```

## 💻 실전 실험

### Kotlin (Android) — 작업 로그를 Room에 보존

```kotlin
@Entity(tableName = "op_log")
data class OpLogEntry(
    @PrimaryKey val opId: String,          // "${clientId}:${clock}"
    val clientId: String,
    val clock: Long,
    val depsJson: String,                  // ["clientX:42", ...]
    val opType: String,                    // "add", "delete", "update"
    val payloadJson: String,
    val appliedAtMs: Long,
    val sourceDeviceId: String             // 어느 기기에서 발생했나
)

@Dao
interface OpLogDao {
    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insert(entry: OpLogEntry)

    @Query("SELECT * FROM op_log ORDER BY appliedAtMs")
    suspend fun dumpAll(): List<OpLogEntry>

    @Query("SELECT * FROM op_log WHERE opId NOT IN (:knownIds)")
    suspend fun missingFor(knownIds: List<String>): List<OpLogEntry>
}

class DebugSnapshotExporter(private val dao: OpLogDao, private val doc: YDoc) {
    suspend fun export(toFile: File) {
        val log = dao.dumpAll()
        val stateVector = doc.encodeStateVector().toBase64()
        val snapshot = mapOf(
            "deviceId" to Build.MODEL,
            "exportedAt" to System.currentTimeMillis(),
            "stateVector" to stateVector,
            "opCount" to log.size,
            "ops" to log
        )
        toFile.writeText(Json.encodeToString(snapshot))
    }
}
```

### TypeScript — replay buffer로 재현

```typescript
import * as Y from 'yjs'

interface RecordedOp { update: Uint8Array; timestamp: number; origin: string }

class ReplayBuffer {
  private ops: RecordedOp[] = []

  record(doc: Y.Doc) {
    doc.on('update', (update, origin) => {
      this.ops.push({ update, timestamp: Date.now(), origin: String(origin) })
    })
  }

  /** 임의 순서로 재생해도 같은 상태가 나오는지 확인 */
  replayShuffled(seed: number): Y.Doc {
    const shuffled = [...this.ops].sort(() => Math.random() - 0.5)
    const fresh = new Y.Doc()
    shuffled.forEach(op => Y.applyUpdate(fresh, op.update))
    return fresh
  }

  verifyConvergence(rounds = 100): boolean {
    const original = this.replayShuffled(0)
    const originalState = Y.encodeStateAsUpdate(original)
    for (let i = 1; i < rounds; i++) {
      const candidate = this.replayShuffled(i)
      if (!equalBytes(Y.encodeStateAsUpdate(candidate), originalState)) {
        console.error(`round ${i} 에서 발산`)
        return false
      }
    }
    return true
  }
}
```

이 도구로 "사용자 X의 작업 로그 100개를 1000번 셔플해서 적용해도 항상 같은 결과"를 확인하면, CRDT 자체의 문제는 배제된다.

## 📊 비교와 측정

| 도구 | 목적 | 강점 | 약점 |
|------|------|------|------|
| `console.log` + Lamport | 빠른 확인 | 설정 0 | 상관관계 추적 불가 |
| Yjs `encodeStateVector` diff | 누가 무엇을 모르는지 | 정확, 가벼움 | binary, 사람이 못 읽음 |
| Automerge `getHistory` | commit 단위 추적 | DAG 그대로 노출 | 히스토리 크기 큼 |
| OpenTelemetry | 네트워크 경로 추적 | 분산 환경 표준 | CRDT 의미는 모름 |
| Replay buffer | 수렴 검증 | 재현 가능 | 디스크 비용 |

실측: 평균 50개 작업이 쌓인 문서의 디버그 스냅샷 export는 Pixel 6에서 12ms, JSON 약 38KB. 백엔드로 업로드해서 분석 가능한 수준이다.

## 🤔 트레이드오프

- **저장 비용 vs 디버깅 능력**: 모든 op를 영구 보관하면 GC가 어렵다. 보통 30일 rolling window를 둔다.
- **프라이버시 vs 추적**: payload가 사용자 텍스트를 포함하므로 진단 업로드 시 hashing/redaction이 필요하다.
- **샘플링 vs 완전성**: OTel 100% 샘플링은 비싸다. 충돌이 감지될 때만 trace 보존하는 *tail-based sampling*이 현실적이다.
- **클라이언트 부담 vs 서버 부담**: 디버그 로그를 모두 서버로 보내면 트래픽이 폭증한다. 사용자 동의 후 *이슈 발생 시점에만* 업로드하는 게 보편적이다.

## 📌 핵심 정리

1. CRDT 수렴 보장은 *같은 작업 집합 적용* 가정에 기댄다. 누락·중복·변조가 진짜 원인일 때가 많다.
2. 디버깅에는 작업 로그, causal graph, 복제본 diff, replay buffer 네 가지가 필요하다.
3. Yjs/Automerge는 히스토리 API를 제공하니 별도 구현 전에 이걸 먼저 활용한다.
4. OpenTelemetry로 네트워크·serialization 단계까지 trace 한 줄에 묶으면 어디서 깨지는지 즉시 보인다.
5. 운영용 export는 항상 redaction을 거치고, 30일 retention과 tail-based sampling으로 비용을 통제한다.

## 🤔 생각해볼 문제

**Q1.** 사용자가 "내가 어제 추가한 항목이 오늘 사라졌어요"라고 신고했다. 어떤 데이터를 먼저 요청하겠는가?

> 💡 **해설**
> ① 해당 기기의 op_log 덤프(어제~오늘 범위), ② 현재 Yjs state vector, ③ 같은 문서를 본 다른 기기의 op_log. ①의 delete op를 찾고 그 `(clientId, clock)`가 사용자 본인인지, 아니면 다른 기기/사용자가 만든 작업이 늦게 도착해서 LWW로 묻은 건지 확인. Yjs는 일반 토글 모델에서는 add를 *덮을* 수 없으므로 delete가 어디서 왔는지가 핵심이다.

**Q2.** Lamport clock과 wall-clock이 충돌할 때 (예: 사용자의 기기 시계가 1시간 뒤로) 디버깅 화면에 어떤 시각을 표시해야 하나?

> 💡 **해설**
> 둘 다 표시한다. wall-clock은 *사람*에게 의미 있는 시각이고, Lamport는 *알고리즘*에 의미 있는 시각이다. UI에서는 wall-clock을 보여주되, 같은 Lamport 값을 가진 작업끼리는 *causal*하게 같은 시점임을 시각적으로 묶어준다(같은 색·들여쓰기). wall-clock만 쓰면 "미래에서 온 작업"이 보이고, Lamport만 쓰면 사용자가 이해 못 한다.

**Q3.** Replay buffer 검증이 99회 통과하고 1회 실패했다. 다음 행동은?

> 💡 **해설**
> 실패한 셔플 순서를 *시드*로 저장해 결정적 재현부터 만든다. 그 다음 작업 집합을 binary search로 줄여 최소 재현 케이스를 추출한다(보통 3~5개 op로 좁혀짐). 이 최소 케이스로 unit test를 추가하고 CRDT 라이브러리에 버그 리포트한다. 1%라도 발산하면 그건 *재현 가능한 결정적 버그*이므로 절대 무시하면 안 된다 — 운 나쁜 사용자에게는 100% 재현된다.

---

<div align="center">

**[홈으로 🏠](../README.md)** | **[다음: 성능 ➡️](./02-performance-latency-battery-storage.md)**

</div>
