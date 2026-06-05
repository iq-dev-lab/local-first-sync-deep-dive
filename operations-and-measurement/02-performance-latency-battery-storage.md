# 성능 — 지연·배터리·저장

## 🎯 핵심 질문

> "로컬-퍼스트 앱은 *로컬*에 쓰니까 무조건 빠르다는 말은 반쯤만 진실이다. 실제로 사용자가 체감하는 지연(타이핑부터 다른 기기에 반영까지), 배터리 소모(WebSocket을 24시간 열어둬도 괜찮은가), 디스크 증가(CRDT 메타데이터·tombstone은 얼마나 쌓이는가) — 이 세 가지를 어떻게 측정하고 어떤 기준으로 합격 판정하는가?"

성능은 단순히 "빠르다/느리다"의 문제가 아니라 *어디서 비용이 발생하는지*를 정확히 분해하는 작업이다. 이 챕터는 측정 도구(Battery Historian, Charles Proxy, sqlite3)와 합격 기준을 함께 본다.

## 🔍 왜 이게 존재하는가

서버 중심 앱은 사용자가 *네트워크 RTT*를 직접 체감한다. 200ms는 명백히 느리고, 50ms는 빠르다. 로컬-퍼스트는 로컬 쓰기가 즉시(<10ms) 끝나므로 "체감 지연"이라는 개념 자체가 달라진다. 대신 새로운 비용이 등장한다:

- **동기 지연**: 내 기기 → 서버 → 다른 기기 ack까지. 협업 앱에서는 이게 "옆 사람의 커서가 얼마나 빨리 보이는가"
- **배터리**: WebSocket을 켜둔 채 화면 끄면 셀룰러 모뎀이 sleep 안 함. iOS는 백그라운드 socket을 강제 종료한다.
- **저장 증가**: tombstone(삭제 표시)과 CRDT 메타데이터(Lamport, vector clock, position id)는 GC가 어렵다.

이 셋을 측정하지 않으면 출시 후 사용자 리뷰에 "배터리 잡아먹는 앱"·"용량이 점점 늘어남"이 도배된다.

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "로컬-퍼스트 = 빠름이 자동"**
로컬 쓰기는 빠르지만 *재렌더*는 느릴 수 있다. Yjs 문서가 10MB가 되면 RecyclerView 전체 갱신이 200ms 걸린다. CRDT 적용 자체보다 *반응적 UI 갱신*이 병목이 되는 경우가 많다.

**오해 2: "WebSocket은 가벼우니 24시간 켜둬도 OK"**
TCP keepalive(30초마다 1패킷)만으로도 LTE 모뎀이 *RRC connected* 상태를 유지해 base 100mW를 더 쓴다. 푸시 알림으로 깨우는 방식이 통상 5~10배 효율적이다.

**오해 3: "tombstone은 작으니까 무시"**
1년간 매일 50개 항목 만들고 지우는 사용자의 Yjs 문서가 *4MB*가 된 사례를 본 적이 있다. 메타데이터 4MB는 첫 페이지 로드를 1초 이상 늦춘다.

**오해 4: "Charles로 페이로드 크기만 보면 됨"**
직렬화된 크기와 *압축 후* 크기, 그리고 *디스크 차지*는 모두 다르다. Yjs binary update는 보통 gzip이 안 먹는다(이미 압축됨). 셋 다 따로 측정해야 한다.

## ✨ 올바른 이해와 사용

각 축마다 다음을 정의한다:

| 축 | 메트릭 | 측정 도구 | 합격 기준 (예시) |
|----|--------|-----------|----------------|
| 지연 | local write→remote ack p50/p95 | OTel + 서버 echo | p50 < 300ms, p95 < 1s |
| 배터리 | 1시간 idle 소모율 | Battery Historian | < 2% / hour (screen off) |
| 저장 | 사용자당 누적 KB/일 | sqlite3 .dbinfo | < 10KB / active day |
| CPU | 동기 시 100ms 윈도우 점유율 | Android Profiler | < 15% |
| 네트워크 | 1일 평균 트래픽 | Charles/Wireshark | < 500KB / 협업 세션 |

이 표를 CI에 박아두고 회귀 발생 시 빌드를 막는 게 정석이다.

## 🔬 내부 동작 원리

### 동기 RT 지연의 구성 요소

```
[A] local write (Yjs apply)         5ms
[A] update encode                    2ms
[A] WebSocket send buffer           10ms
[net] A → server                    80ms (mobile)
[srv] auth + persist + broadcast    15ms
[net] server → B                    90ms
[B] WebSocket recv                   5ms
[B] update decode + apply           10ms
[B] React re-render                 20ms
[B] ack back to A                  175ms
─────────────────────────────────
total RT                           412ms
```

이 중 *네트워크*(170ms)와 *재렌더*(20ms)가 지배적이다. CRDT 자체(decode+apply)는 의외로 가볍다. 따라서 최적화 1순위는 네트워크(연결 재사용, batching), 2순위는 렌더(diffing).

### 배터리 — 폴링 vs 푸시 vs 푸시-알림 트리거

세 가지 모델:

1. **HTTP 폴링 (10초마다)** — 셀룰러에서 매번 RRC 상승. *최악*. 약 8%/hour.
2. **WebSocket 상시 연결** — RRC 유지. 약 3%/hour. 협업 중일 때만 켜야 함.
3. **푸시 알림 트리거 + 풀** — FCM이 깨우면 그때 WS 1회 열기. 약 0.5%/hour. *최선*.

### CRDT 메타데이터 증가

Yjs 항목 하나당 약 20~40 bytes 메타데이터 (item header + clock + parent ref). 1000개 항목을 add/delete 반복하면:
- 실제 살아있는 항목: 0
- tombstone item: 1000개
- 총 메타데이터: ~30KB

해결책: 주기적 *snapshot* + GC. Yjs의 경우 `Y.encodeStateAsUpdate`로 새 문서 만들어 교체. 단, 이때 *delete의 인과 정보*가 사라지므로 더 이상 "1년 전에 삭제됨"을 추적 못 한다.

## 💻 실전 실험

### Kotlin — 동기 RT 지연 측정

```kotlin
class SyncLatencyTracker(private val ws: WebSocket) {
    private val pending = ConcurrentHashMap<String, Long>()
    private val histogram = ConcurrentLinkedQueue<Long>()

    fun trackOutgoing(opId: String) {
        pending[opId] = SystemClock.elapsedRealtime()
    }

    fun onAckReceived(opId: String) {
        val sent = pending.remove(opId) ?: return
        val rt = SystemClock.elapsedRealtime() - sent
        histogram.add(rt)
        if (histogram.size > 1000) histogram.poll()
    }

    fun percentiles(): Triple<Long, Long, Long> {
        val sorted = histogram.toLongArray().sortedArray()
        if (sorted.isEmpty()) return Triple(0, 0, 0)
        return Triple(
            sorted[sorted.size / 2],
            sorted[(sorted.size * 95 / 100).coerceAtMost(sorted.size - 1)],
            sorted[(sorted.size * 99 / 100).coerceAtMost(sorted.size - 1)]
        )
    }
}
```

### Battery Historian 사용

```bash
# 1. 디바이스에서 배터리 통계 초기화
adb shell dumpsys batterystats --reset

# 2. 앱 사용 시나리오 실행 (1시간 idle, WebSocket open)

# 3. 통계 덤프
adb bugreport bugreport.zip

# 4. Battery Historian 실행
docker run -p 9999:9999 gcr.io/android-battery-historian/stable:3.0
# http://localhost:9999 에 bugreport.zip 업로드
```

Battery Historian에서 봐야 할 차트:
- **Mobile Radio Active** (RRC 활성 시간)
- **CPU Running** (앱이 CPU를 깨운 시간)
- **WakeLocks** (sync worker가 잡고 있는 wakelock)

### 저장 분석 — sqlite_stat1

```bash
adb exec-out run-as com.example.todo cat databases/app.db > app.db

# 테이블별 페이지 수
sqlite3 app.db "ANALYZE; SELECT * FROM sqlite_stat1;"

# 가장 큰 테이블
sqlite3 app.db "
  SELECT name, SUM(pgsize) AS bytes
  FROM dbstat
  GROUP BY name
  ORDER BY bytes DESC;
"

# Yjs blob 컬럼 평균 크기
sqlite3 app.db "
  SELECT AVG(LENGTH(yjs_state)), MAX(LENGTH(yjs_state))
  FROM documents;
"
```

### Charles Proxy로 페이로드 측정

WebSocket 트래픽을 보려면 Charles 4.6+에서 *SSL Proxying* + *WebSocket recording* 활성화. 한 시간 동안의 inbound/outbound bytes를 export하면 평균 op당 약 80~200 bytes(Yjs binary)임을 확인할 수 있다.

## 📊 비교와 측정

실측 환경: Pixel 6, LTE, 협업 todo 앱, 사용자 3명 동시 편집 1시간.

| 동기 방식 | RT p50 | RT p95 | 배터리 | 1시간 트래픽 |
|----------|-------:|-------:|------:|------------:|
| HTTP poll 10s | 5,200ms | 12,000ms | 8.1%/h | 1.2 MB |
| WebSocket 상시 | 280ms | 850ms | 3.0%/h | 320 KB |
| WS + 30s heartbeat | 290ms | 880ms | 2.7%/h | 350 KB |
| FCM 트리거 + WS burst | 1,100ms | 2,400ms | 0.6%/h | 290 KB |

해석: 협업 *액티브* 구간엔 WebSocket 상시, *비활성* 구간엔 FCM 트리거로 전환하는 *하이브리드*가 보편적 최적해.

저장 측정 (1년 시뮬레이션, 일평균 50op):
| 전략 | 1년 후 디스크 | 첫 로드 시간 |
|------|------------:|------------:|
| 메타데이터 누적 | 4.2 MB | 1,150ms |
| 월 1회 snapshot+GC | 380 KB | 110ms |
| 일 1회 incremental gc | 280 KB | 95ms |

## 🤔 트레이드오프

- **응답성 vs 배터리**: 상시 WS는 RT 짧지만 배터리 비쌈. 사용 패턴(주간 협업 / 야간 개인)에 따라 동적 전환.
- **GC vs 인과 보존**: snapshot은 디스크 절약하지만 "왜 삭제됐는지" 정보를 잃는다. 감사 로그가 필요한 도메인(법률, 의료)에선 함부로 못 한다.
- **batching vs 실시간감**: 100ms 단위로 op를 묶으면 트래픽 30% 절감, 단 실시간감 약간 손상. 협업 텍스트 에디터는 16ms 미만으로 유지해야 자연스러움.
- **압축 vs CPU**: Yjs binary는 이미 압축돼서 gzip 추가 시 5% 이득에 CPU 15% 추가. 보통 끄는 게 낫다.

## 📌 핵심 정리

1. 측정 3축: **지연(RT p50/p95)**, **배터리(%/hour)**, **저장(KB/day)**. CI에 합격 기준 박아두기.
2. 동기 모델은 *활성/비활성* 분리: 활성엔 WebSocket, 비활성엔 FCM 트리거.
3. CRDT 메타데이터·tombstone은 *반드시* GC 전략 필요. snapshot 교체가 표준.
4. Battery Historian, Charles, sqlite3 dbstat은 무료이고 충분히 강력하다. 도입 1순위.
5. 네트워크가 RT의 70%를 차지하므로, CRDT 알고리즘 최적화보다 *연결 재사용·batching*이 효과 크다.

## 🤔 생각해볼 문제

**Q1.** 사용자가 "배터리가 빨리 닳는다"고 신고한 경우, Battery Historian에서 가장 먼저 확인할 지표는?

> 💡 **해설**
> **Mobile Radio Active** 비율과 **WakeLocks** 보유 시간. WS가 keepalive를 너무 자주 보내면 RRC가 안 떨어지고, sync worker가 wakelock을 안 놓으면 deep sleep 진입을 막는다. 둘 중 하나가 원인의 80%다. 그 다음 *CPU Running*이 평소 대비 높으면 reactive UI 갱신 루프 의심.

**Q2.** Yjs 문서가 매주 100KB씩 늘어나는데 실제 사용자 항목은 200개뿐이다. 원인은?

> 💡 **해설**
> 거의 확실히 tombstone과 deleted-but-retained item 메타데이터. `Y.encodeStateVector(doc).length` vs `Y.encodeStateAsUpdate(doc).length` 비교하면 메타데이터 비중이 보인다. 해법: 월 1회 server-side snapshot 생성 → 모든 클라이언트에 적용 → 인과 정보 잃지만 디스크 95% 절감. 단, undo history도 같이 잃으니 사용자 공지 필요.

**Q3.** RT p50는 280ms로 양호한데 p99가 8초다. 어떻게 진단하는가?

> 💡 **해설**
> p99가 튀는 건 *꼬리 분포* 문제. 보통 ① 모바일 네트워크 일시 끊김(LTE→3G fallback), ② 서버 GC pause, ③ 대용량 op (사용자가 1000개 항목 일괄 import). OTel trace에서 RT > 5초인 span만 필터해 어느 단계가 느린지 본다. 네트워크면 retry+exponential backoff, 서버면 GC 튜닝, op 크기면 chunking. 합격 기준에 *p99도 반드시* 넣어야 이런 long tail이 회귀로 잡힌다.

---

<div align="center">

**[⬅️ 이전: 동기 디버깅](./01-sync-debugging.md)** | **[다음: 데이터 무결성 ➡️](./03-data-integrity-and-partition-tests.md)**

</div>
