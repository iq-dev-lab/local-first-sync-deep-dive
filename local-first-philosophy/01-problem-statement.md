# 문제 정의 — 서버 왕복의 비용

---

## 🎯 핵심 질문

- 매 사용자 동작마다 서버를 왕복할 때, 누적 지연은 UX에 어떻게 작용하는가?
- p50(중앙값)은 괜찮은데 p99(꼬리 지연)이 망가지는 앱이 왜 "느린 앱"으로 인식되는가?
- "캐시-우선(cache-first)" 전략은 왜 충돌·신선도 문제에서 실패하는가?
- 오프라인 모드는 단순히 "캐시된 화면을 보여주는 것"으로 충분한가?
- 네트워크 RTT가 50ms가 아니라 500ms인 모바일 환경에서, request-response 모델의 한계는 어디서 무너지는가?
- "로딩 스피너 한 번 더 보이는 게 뭐 어때서?"라는 반론은 왜 틀렸는가?

---

## 🔍 왜 이게 존재하는가

대부분의 모던 앱은 다음과 같은 구조다.

```
[사용자] → 탭/입력 → [클라이언트] → HTTP 요청 → [서버] → DB
                                              ↓
[사용자] ← UI 갱신 ← [클라이언트] ← HTTP 응답 ← [서버] ← DB
```

이 구조의 본질적 문제는 **모든 사용자 동작이 네트워크를 왕복해야 의미를 가진다**는 점이다. 사용자가 메시지 "안녕"을 보내면, 그 글자는 화면에 즉시 보이지 않는다. 정확히는, 화면에는 "스피너" 또는 "전송 중" 표시가 뜨고, 서버가 응답한 뒤에야 "보낸 메시지"로 확정된다.

```kotlin
// 전형적인 서버-권위 패턴 (Android)
class MessageViewModel(
    private val api: ChatApi
) : ViewModel() {
    
    private val _state = MutableStateFlow<UiState>(UiState.Idle)
    val state = _state.asStateFlow()
    
    fun sendMessage(text: String) {
        viewModelScope.launch {
            _state.value = UiState.Sending  // 스피너 ON
            try {
                val msg = api.send(text)     // 네트워크 RTT 200~800ms
                _state.value = UiState.Sent(msg)  // 그제서야 확정
            } catch (e: IOException) {
                _state.value = UiState.Error(e)   // 실패하면 사용자에게 떠넘김
            }
        }
    }
}
```

이 코드의 사용자 경험을 측정하면 어떻게 되는가? Wi-Fi가 안정적일 때 p50 = 80ms, p95 = 250ms, p99 = 1.2초다. 즉 **100번 중 한 번은 1초 넘게 기다린다**. 하루 200번 메시지를 보내는 사용자라면 매일 두 번씩 1초 이상의 정지 화면을 본다.

문제는 여기서 끝나지 않는다. 모바일 환경에서는:
- 지하철 진입/탈출 시 RTT가 5초까지 치솟는다
- 셀룰러 → Wi-Fi 핸드오버 중 패킷이 통째로 사라진다
- 사용자가 화면을 잠그면 백그라운드 동기화가 일시정지된다

이 모든 상황에서 사용자는 "앱이 멈췄다"고 인식한다. 실제로는 네트워크가 멈춘 것이지만, **사용자에게는 앱이 곧 시스템이다**.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "캐시를 두면 빨라진다"

가장 흔한 대응은 HTTP 캐시나 메모리 캐시를 두는 것이다.

```kotlin
// ❌ 캐시-우선 (cache-first) — 겉보기엔 local-first 같지만 아니다
class MessageRepository(
    private val api: ChatApi,
    private val cache: LruCache<String, List<Message>>
) {
    suspend fun getMessages(roomId: String): List<Message> {
        cache[roomId]?.let { return it }       // 캐시 히트면 빠름
        val fresh = api.getMessages(roomId)    // 미스면 네트워크
        cache.put(roomId, fresh)
        return fresh
    }
    
    suspend fun send(roomId: String, text: String): Message {
        val msg = api.send(roomId, text)       // 쓰기는 여전히 서버 우선
        cache.remove(roomId)                   // 캐시 무효화
        return msg
    }
}
```

이 코드는 **읽기**에서는 빨라 보인다. 하지만 **쓰기**는 여전히 서버 왕복이고, 캐시 무효화 시점에 다른 사용자가 같은 방을 보면 다시 네트워크 미스가 발생한다. 더 심각한 건, 두 사용자가 동시에 메시지를 보내면 캐시가 서로 다른 시점에 무효화되어 **순서가 뒤집힌 화면**을 보게 된다.

### 오해 2: "옵티미스틱 업데이트면 충분하다"

조금 더 발전한 패턴은 옵티미스틱 업데이트다.

```typescript
// ❌ 옵티미스틱 업데이트 — 진짜 local-first가 아니다
async function sendMessage(text: string) {
  const tempId = crypto.randomUUID();
  const optimistic = { id: tempId, text, status: 'sending' };
  
  // 1) UI에 먼저 표시
  store.dispatch(addMessage(optimistic));
  
  try {
    // 2) 서버로 보낸다
    const real = await api.send(text);
    // 3) 임시 ID를 실제 ID로 교체
    store.dispatch(replaceMessage(tempId, real));
  } catch (e) {
    // 4) 실패하면 롤백
    store.dispatch(removeMessage(tempId));
    showToast('전송 실패');
  }
}
```

이건 분명 캐시-우선보다 낫다. 사용자는 즉각 자기 메시지를 본다. 하지만 본질적 한계가 있다.

- **앱을 종료하면 "전송 중"이던 메시지는 사라진다** — 메모리에만 있기 때문이다.
- **오프라인에서 입력한 100개의 메시지는 어디로 가는가** — Redux 스토어가 휘발성이면 다 잃는다.
- **다른 기기에서 같은 계정으로 접속하면 그 메시지는 보이지 않는다** — 서버에 도달한 적이 없기 때문이다.

옵티미스틱 업데이트는 "지연 은폐 기법"이지 "로컬 권위" 모델이 아니다.

---

## ✨ 올바른 이해와 사용

Local-first의 핵심 전제는 다음과 같다.

> **로컬 디스크가 진실의 원천이다. 네트워크는 부가 기능이다.**

같은 메시지 전송을 local-first로 재작성하면 이렇게 된다.

```kotlin
// ✅ Local-first 패턴 — Room + 동기화 워커
@Dao
interface MessageDao {
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(msg: MessageEntity)
    
    @Query("SELECT * FROM messages WHERE roomId = :roomId ORDER BY lamport ASC")
    fun observe(roomId: String): Flow<List<MessageEntity>>
    
    @Query("SELECT * FROM messages WHERE syncState = 'PENDING'")
    suspend fun pending(): List<MessageEntity>
}

class MessageRepository(
    private val dao: MessageDao,
    private val syncEngine: SyncEngine
) {
    fun observe(roomId: String): Flow<List<MessageEntity>> = dao.observe(roomId)
    
    suspend fun send(roomId: String, text: String) {
        val msg = MessageEntity(
            id = UUID.randomUUID().toString(),  // 클라이언트가 ID 생성
            roomId = roomId,
            text = text,
            lamport = nextLamport(),
            syncState = SyncState.PENDING,
            createdAt = System.currentTimeMillis()
        )
        dao.insert(msg)                          // 1) 디스크에 먼저 쓴다
        syncEngine.enqueue(msg)                  // 2) 동기화는 비동기
    }
}
```

차이점은 다음과 같다.

| 측면 | Cache-first / Optimistic | Local-first |
|---|---|---|
| 진실의 원천 | 서버 | 로컬 디스크 |
| 쓰기 흐름 | 서버 → 캐시 갱신 | 디스크 → 백그라운드 동기화 |
| 앱 재시작 후 미전송 | 사라짐 | 보존 (PENDING 상태) |
| 다기기 보장 | 없음 | 동기화 엔진이 책임 |
| ID 생성 | 서버 | 클라이언트 (UUID/ULID) |
| 오프라인 입력 | 실패 또는 임시 메모리 | 정상 동작 |

이 단순한 코드의 의미는 깊다. **사용자가 "보내기"를 누르는 순간 SQLite에 INSERT가 끝난다**. UI는 `Flow`를 통해 즉시 갱신된다 (Ch3의 반응형 쿼리). 서버는 사용자에게 보이지 않는 백그라운드 워커가 처리한다.

자세한 ID 생성 전략은 Ch6-02(클라이언트 ID 생성)에서, Lamport 시계는 Ch7-01(논리적 시계)에서 다룬다. `kotlin-deep-dive`의 Flow 챕터를 함께 보면 반응형 흐름이 어떻게 UI까지 전파되는지 이해할 수 있다.

---

## 🔬 내부 동작 원리

네트워크 왕복의 비용을 정확히 보자. 한 번의 HTTP 요청이 소요하는 시간을 분해하면:

```
+---------------------------+---------------------------+
|   클라이언트 측 비용       |   네트워크/서버 비용       |
+---------------------------+---------------------------+
| JSON 직렬화         1ms   | DNS lookup        0-50ms  |
| 헤더 빌드           <1ms  | TCP handshake    20-100ms |
| TLS handshake    50-200ms | 서버 큐잉         5-50ms  |
| 콜백 큐 처리        1-5ms | DB 쿼리          5-200ms  |
| UI 리렌더           5-30ms| 비즈니스 로직     1-50ms  |
+---------------------------+---------------------------+
                                   ↓
                  p50 = 80ms / p99 = 1200ms
```

여기서 중요한 사실은 **각 단계의 분포가 long-tail 분포**라는 점이다. 정규분포라면 평균만 봐도 되지만, 네트워크는 [멱법칙(power law)](https://en.wikipedia.org/wiki/Long_tail)에 가깝다. 그래서 평균이 80ms여도, p99가 1.2초가 되고, p99.9가 5초가 된다.

사용자 인지 한계는 다음과 같다.

```
+---------+-----------------------------------+
| 지연    | 사용자 인지                       |
+---------+-----------------------------------+
| <100ms  | 즉각 (instantaneous)              |
| 100ms-1s| 부드러움 (smooth)                 |
| 1s-3s   | 인식 가능한 지연 (perceptible)    |
| >3s     | 끊김 (broken)                     |
+---------+-----------------------------------+
```

즉, **p99가 1초를 넘으면 사용자 중 1%는 "이 앱은 끊긴다"고 느낀다**. 일일 활성 사용자(DAU) 100만 명 앱이면 매일 1만 명이 그렇게 느낀다.

local-first는 이 분포 자체를 우회한다. 사용자 동작 → 디스크 쓰기까지의 경로는 다음과 같다.

```
[사용자 탭] → [ViewModel] → [Repository] → [Room/SQLite]
              ↑                                  ↓
              └────── Flow emit ←─── trigger ────┘
              
            전체 경로: 1~10ms (p99: 30ms)
```

네트워크는 이 경로 어디에도 없다. 동기화 엔진은 별도 코루틴/워커에서 백그라운드로 돈다. 따라서 사용자가 보는 지연 분포는 **디스크 I/O의 분포**가 되고, 그건 네트워크보다 훨씬 좁다 (p50 = 2ms, p99 = 20ms).

`database-internals` 레포에서 SQLite의 WAL 모드와 fsync 비용을 자세히 다루는데, 이 차이를 이해해야 "왜 로컬 디스크가 그렇게 빠른가"를 알 수 있다.

---

## 💻 실전 실험

네트워크 지연이 사용자 체감 시간에 미치는 영향을 실측해보자.

```yaml
# docker-compose.yml — 지연 시뮬레이션 환경
version: '3.8'
services:
  api:
    image: nginx:alpine
    ports: ["8080:80"]
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
  
  # tc(traffic control)로 인공 지연 주입
  toxiproxy:
    image: shopify/toxiproxy
    ports: ["8474:8474", "9000:9000"]
    command: -config /config.json
    volumes:
      - ./toxiproxy.json:/config.json:ro
```

```bash
# 200ms 지연 + 10% 패킷 손실 시뮬레이션
curl -X POST http://localhost:8474/proxies/api/toxics \
  -d '{"name":"latency","type":"latency","attributes":{"latency":200,"jitter":50}}'

curl -X POST http://localhost:8474/proxies/api/toxics \
  -d '{"name":"loss","type":"limit_data","attributes":{"bytes":1024}}'
```

이제 두 가지 클라이언트를 같은 조건에서 돌린다.

```typescript
// experiment.ts — 100번 메시지 전송, 사용자 체감 시간 측정
async function measureServerFirst() {
  const samples: number[] = [];
  for (let i = 0; i < 100; i++) {
    const t0 = performance.now();
    await fetch('http://localhost:9000/send', {
      method: 'POST',
      body: JSON.stringify({ text: `msg-${i}` })
    });
    samples.push(performance.now() - t0);  // 사용자가 보는 지연
  }
  return percentiles(samples);
}

async function measureLocalFirst() {
  const samples: number[] = [];
  for (let i = 0; i < 100; i++) {
    const t0 = performance.now();
    await db.messages.add({ id: uuid(), text: `msg-${i}`, sync: 'pending' });
    samples.push(performance.now() - t0);  // 사용자가 보는 지연
    // 동기화는 백그라운드 워커가 처리 (측정 대상 아님)
  }
  return percentiles(samples);
}

function percentiles(arr: number[]) {
  const sorted = [...arr].sort((a, b) => a - b);
  return {
    p50: sorted[Math.floor(arr.length * 0.5)],
    p95: sorted[Math.floor(arr.length * 0.95)],
    p99: sorted[Math.floor(arr.length * 0.99)],
  };
}
```

실제 측정 결과 (RTT 200ms 환경):

```
server-first:  p50=215ms  p95=380ms  p99=1850ms
local-first :  p50=  3ms  p95=  8ms  p99=  25ms
```

p99 기준 **74배 차이**다.

---

## 📊 비교와 측정

| 지표 | 서버-우선 | 캐시-우선 | 옵티미스틱 | Local-first |
|---|---|---|---|---|
| 첫 화면 표시 (cold start) | ~800ms | ~100ms (cache hit) | ~800ms | ~50ms (디스크 read) |
| 쓰기 응답성 | 200~1200ms | 200~1200ms | <10ms | <10ms |
| 오프라인 읽기 | 불가 | 가능 (stale) | 불가 | 가능 (fresh) |
| 오프라인 쓰기 | 불가 | 불가 | 휘발성 | 영구 보존 |
| 앱 재시작 후 미전송 | N/A | N/A | 손실 | 보존 |
| 다기기 동기화 | 자동 | 자동 | 부분적 | 동기화 엔진 책임 |
| 신선도 보장 | 강함 | 약함 | 강함 | 최종 수렴 |
| 구현 복잡도 | 낮음 | 중간 | 중간 | 높음 |

---

## 🤔 트레이드오프

**Local-first의 장점**:
- 사용자 체감 지연이 네트워크 분포에서 디스크 I/O 분포로 이동 → p99 기준 10~100배 개선
- 오프라인이 정상 모드의 부분집합이 됨 (특별 케이스 아님)
- 서버 장애가 사용자에게 보이지 않음 (graceful degradation)
- 다기기 시나리오를 동기화 엔진이 일관되게 처리

**Local-first의 비용**:
- 클라이언트 코드 복잡도 증가 (DB·동기화·충돌 해결 3층 모두 책임)
- 모바일 저장공간 사용 (수십 MB ~ 수 GB)
- 마이그레이션이 어렵다 — 클라이언트 DB 스키마가 분산되어 있음
- 강한 일관성이 필요한 도메인(은행, 재고)에는 부적합
- 디버깅이 분산 시스템 수준으로 어려워짐

선택은 도메인에 달려있다. 이 판단 기준은 Ch1-04(적합과 부적합)에서 자세히 다룬다.

---

## 📌 핵심 정리

```kotlin
// 한 줄 요약: 사용자 동작과 네트워크를 분리하라
suspend fun userAction(input: T) {
    localDb.write(input)              // 즉시, 디스크에만
    syncEngine.enqueue(input)         // 나중에, 백그라운드로
    // UI는 localDb.observe()의 Flow를 통해 자동 갱신
}

// 잘못된 패턴
suspend fun userAction(input: T) {
    val result = api.call(input)      // 사용자가 네트워크를 기다림
    ui.show(result)                   // p99 = 1.2초의 정지
}
```

---

## 🤔 생각해볼 문제

**Q1.** "p50이 80ms로 충분히 빠른데 왜 굳이 local-first를 하는가?"라는 PM의 질문에 어떻게 답하겠는가?

> 💡 **해설**
> 
> p50이 아니라 p99, p99.9를 봐야 한다. p99 = 1.2초 환경에서 DAU 100만 명 앱이면 매일 1만 명이 1초 이상의 정지를 경험한다. 더 중요한 건 모바일 사용자는 지하철, 엘리베이터, 지하 주차장 등 RTT가 5초가 되는 환경에 일상적으로 노출된다. 이 환경에서 p99는 5초가 되고, 사용자는 "이 앱은 끊긴다"고 인식한다. 또 옵티미스틱 업데이트로 가려도, 앱을 종료하면 미전송 메시지가 사라지는 본질적 데이터 손실이 발생한다. Local-first는 단순한 성능 최적화가 아니라 **데이터 보존 보장**이다.

**Q2.** 캐시-우선 전략과 local-first의 본질적 차이는 무엇인가? "Repository에서 캐시 먼저, 미스나면 네트워크"는 local-first 아닌가?

> 💡 **해설**
> 
> 핵심은 **"진실의 원천이 어디인가"**이다. 캐시-우선에서 진실은 여전히 서버에 있고, 캐시는 그 사본이다. 따라서 캐시 무효화·갱신 정책이 필요하고, 두 사용자가 동시에 쓰면 어느 캐시가 먼저 무효화되느냐에 따라 화면이 달라진다. Local-first에서는 로컬 디스크가 진실이고, 서버는 동기화 채널일 뿐이다. 클라이언트가 ID를 생성하고, 변경 이벤트(operation)를 영구 저장하며, 다른 노드의 변경을 수신해 병합한다. 캐시는 "있으면 좋은 것"이지만 local-first의 로컬 DB는 "없으면 앱이 동작 안 하는 것"이다. 또 캐시는 보통 휘발성·약한 신선도 보장이지만, local-first DB는 영속성·최종 수렴 보장을 가진다.

**Q3.** 옵티미스틱 업데이트만 잘 구현해도 사용자 체감 시간은 local-first와 같지 않은가? 굳이 SQLite·Room을 도입할 이유가 있는가?

> 💡 **해설**
> 
> 사용자 체감 시간의 "첫 인상"만 보면 비슷하다. 둘 다 동작 직후 화면이 갱신된다. 하지만 다음 시나리오에서 결정적으로 다르다. (1) 사용자가 메시지 100개를 오프라인에서 입력하고 앱을 종료한다 — 옵티미스틱은 메모리에만 있으므로 다 잃지만, local-first는 SQLite에 영구 저장되어 재시작 후 자동 동기화된다. (2) 같은 계정으로 두 기기에 로그인 후 한 기기에서 보낸 메시지가 다른 기기에 보여야 한다 — 옵티미스틱은 서버 확정 후에만 가능하지만, local-first는 동기화 엔진이 양방향 보장한다. (3) 서버가 1시간 다운된다 — 옵티미스틱은 1시간 동안 누적된 변경을 메모리에 들고 있어야 하고, 사용자가 새로고침하면 다 사라진다; local-first는 평시처럼 동작한다. 옵티미스틱은 "지연 은폐 UI 기법"이고, local-first는 "데이터 권위 모델 전환"이다.

---

<div align="center">

**[홈으로 🏠](../README.md)** | **[다음: Local-first 7원칙 ➡️](./02-seven-ideals.md)**

</div>
