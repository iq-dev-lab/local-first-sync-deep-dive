# 안드로이드 — Room + WorkManager + 동기화

## 🎯 핵심 질문

> **앱이 꺼져 있어도, 비행기 모드였다가 풀려도, 배터리 세이버 모드에서도, 사용자가 만든 변경이 결국 서버에 도달하려면 안드로이드에서 무엇이 필요한가?**

iOS와 달리 안드로이드는 백그라운드 실행이 매우 제한적이다. 단순히 `GlobalScope.launch { uploadChanges() }`로는 절대 신뢰할 수 없다. Doze 모드, App Standby, 강제 종료, OEM 커스텀 배터리 매니저, 네트워크 변동 — 이 모든 적대적 환경을 뚫고 변경을 전송하려면 OS와 협력해야 한다. 그 협력의 표준 인터페이스가 **WorkManager**이고, 데이터 측은 **Room의 outbox 패턴**으로 받친다.

## 🔍 왜 이게 존재하는가

### 문제 1: 즉시 동기화는 불가능하다

UI에서 메모를 저장하면 사용자는 즉시 응답을 본다 (local-first). 하지만 그 순간 네트워크가 끊겨 있을 수도, 백그라운드 데이터가 제한되어 있을 수도, Doze에 들어가기 직전일 수도 있다. "지금 전송"이라는 명령은 옵션이지 보장이 아니다.

### 문제 2: 프로세스가 죽으면 메모리도 사라진다

`ViewModel`에 보관한 pending changes 큐는 프로세스 강제 종료(OOM, 사용자 swipe, OEM 킬러)와 함께 증발한다. **변경은 디스크에 영속되어야 한다.**

### 문제 3: 재시도 정책을 직접 구현하면 망한다

지수 백오프, 네트워크 가용성 감지, 충전 상태 확인, jitter, 배치, 중복 방지 — 이걸 직접 짜면 6개월간 버그 리포트만 받게 된다. WorkManager가 OS와 통합된 상태로 이 모든 걸 처리한다.

### 해결: Outbox + WorkManager 조합

```
[UI 입력] → [Room INSERT (data + outbox row)] → [enqueueUniqueWork]
                                                       ↓
                                          [OS가 제약 조건 만족 시 실행]
                                                       ↓
                                       [SyncWorker → 서버 POST → outbox DELETE]
```

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "Coroutine만 잘 짜면 WorkManager 필요 없다"

`viewModelScope` 또는 `lifecycleScope`는 화면을 떠나면 취소된다. `GlobalScope`는 프로세스가 살아 있을 때만 동작한다. 백그라운드 보장은 어떤 코루틴 스코프도 제공하지 않는다.

### 오해 2: "OneTimeWorkRequest를 매번 새로 enqueue하면 된다"

같은 outbox 행이 여러 번 enqueue되어 **중복 전송**으로 서버에 같은 변경이 2~10번 들어간다. `enqueueUniqueWork(name, ExistingWorkPolicy.KEEP)`로 막아야 한다.

### 오해 3: "WorkManager는 정확한 시간에 실행된다"

WorkManager는 **언젠가 제약 조건 만족 시** 실행한다. 정확한 시간 보장이 필요하면 `AlarmManager.setExactAndAllowWhileIdle`을 써야 한다. 동기화는 정확성보다 **결국 도달** 보장이 중요하므로 WorkManager가 맞다.

### 오해 4: "expedited work를 쓰면 즉시 실행된다"

Expedited work도 OS가 거부할 수 있다. 또한 foreground service quota를 소모하며, Android 12+에서는 quota 초과 시 일반 work로 강등된다. 남발하면 사용자 핵심 액션이 거부된다.

### 오해 5: "OEM은 Google 정책을 따른다"

Xiaomi, Huawei, Vivo는 자체 배터리 매니저가 있어 WorkManager조차 죽인다. "배터리 최적화 제외" 요청 다이얼로그 (`Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`)가 필요한 케이스가 있다.

## ✨ 올바른 이해와 사용

### 1. Outbox 테이블 설계

```kotlin
@Entity(tableName = "outbox")
data class OutboxEntry(
    @PrimaryKey val id: String = UUID.randomUUID().toString(),
    val entityType: String,        // "note", "task" 등
    val entityId: String,
    val operation: String,         // "create", "update", "delete"
    val payload: String,           // JSON 직렬화된 CRDT op
    val createdAt: Long = System.currentTimeMillis(),
    val attemptCount: Int = 0,
    val lastError: String? = null
)

@Dao
interface OutboxDao {
    @Insert
    suspend fun enqueue(entry: OutboxEntry)

    @Query("SELECT * FROM outbox ORDER BY createdAt ASC LIMIT :limit")
    suspend fun fetchBatch(limit: Int): List<OutboxEntry>

    @Query("DELETE FROM outbox WHERE id IN (:ids)")
    suspend fun ackBatch(ids: List<String>)

    @Query("UPDATE outbox SET attemptCount = attemptCount + 1, lastError = :err WHERE id = :id")
    suspend fun markFailed(id: String, err: String)
}
```

### 2. 트랜잭션으로 데이터 + outbox 함께 쓰기

```kotlin
@Transaction
suspend fun saveNote(note: Note) {
    notesDao.upsert(note)
    outboxDao.enqueue(OutboxEntry(
        entityType = "note",
        entityId = note.id,
        operation = "update",
        payload = json.encodeToString(note.toCrdtOp())
    ))
}
```

이 트랜잭션은 atomic이다 — 데이터만 저장되고 outbox에 빠지는 일은 없다.

### 3. WorkManager로 sync 트리거

```kotlin
fun enqueueSync(context: Context) {
    val constraints = Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .setRequiresBatteryNotLow(true)
        .build()

    val request = OneTimeWorkRequestBuilder<SyncWorker>()
        .setConstraints(constraints)
        .setBackoffCriteria(
            BackoffPolicy.EXPONENTIAL,
            WorkRequest.MIN_BACKOFF_MILLIS,  // 10초
            TimeUnit.MILLISECONDS
        )
        .build()

    WorkManager.getInstance(context).enqueueUniqueWork(
        "sync-outbox",
        ExistingWorkPolicy.KEEP,  // 이미 큐에 있으면 새로 만들지 않음
        request
    )
}
```

### 4. SyncWorker 구현

```kotlin
class SyncWorker(
    ctx: Context,
    params: WorkerParameters
) : CoroutineWorker(ctx, params) {

    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        val batch = outboxDao.fetchBatch(50)
        if (batch.isEmpty()) return@withContext Result.success()

        try {
            val ackedIds = syncApi.upload(batch)
            outboxDao.ackBatch(ackedIds)

            // 아직 남아 있으면 다시 enqueue
            if (outboxDao.fetchBatch(1).isNotEmpty()) {
                return@withContext Result.success(workDataOf("hasMore" to true))
                    .also { enqueueSync(applicationContext) }
            }
            Result.success()
        } catch (e: IOException) {
            Result.retry()  // 네트워크 문제 → backoff 적용 후 재시도
        } catch (e: HttpException) {
            if (e.code() in 500..599) Result.retry()
            else Result.failure()  // 4xx는 영구 실패 (수동 개입 필요)
        }
    }
}
```

## 🔬 내부 동작 원리

### WorkManager 내부 구조

```
[App] → enqueue → [WorkManager API]
                       ↓
                  [WorkDatabase (Room)]  ← 영속 큐
                       ↓
                  [GreedyScheduler] (앱 살아있을 때)
                  [SystemJobScheduler] (JobScheduler 위임)
                  [SystemAlarmScheduler] (구버전 fallback)
                       ↓
            [JobScheduler가 OS 제약 평가]
                       ↓
                  [Worker 실행]
```

WorkManager는 단순한 wrapper가 아니라 자체 SQLite DB (`androidx.work.work-runtime`)에 모든 WorkRequest를 영속한다. 프로세스가 죽어도 OS의 JobScheduler가 살아 있고, OS가 살아 있는 한 work는 결국 실행된다.

### Doze 모드와 App Standby

- **Doze**: 기기가 충전되지 않고 화면이 꺼진 채 일정 시간 정지하면 진입. 네트워크 접근, wake lock, alarm이 maintenance window 동안만 허용된다.
- **App Standby**: 사용자가 오래 안 쓴 앱을 standby bucket으로 분류. ACTIVE → WORKING_SET → FREQUENT → RARE → RESTRICTED 순으로 작업 빈도가 줄어든다.

WorkManager는 이 정책을 자동으로 준수한다. 즉, **Doze 중에는 sync work가 maintenance window까지 대기**한다. 사용자가 화면을 켜면 즉시 실행된다.

### Expedited Work (Android 12+)

```kotlin
val request = OneTimeWorkRequestBuilder<SyncWorker>()
    .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)
    .build()
```

`setExpedited`는 Doze를 우회해 즉시 실행을 요청한다. 단, 앱의 foreground service quota를 소모하고, quota 초과 시 정책에 따라 일반 work로 강등되거나 실패한다. **사용자가 명시적으로 trigger한 sync** (예: pull-to-refresh)에만 써야 한다.

## 💻 실전 실험

### 시나리오: 비행기 모드 토글

```kotlin
// 1. 비행기 모드 ON
adb shell cmd connectivity airplane-mode enable

// 2. 앱에서 메모 10개 저장
//    → outbox에 10행 적재, WorkRequest enqueue됨
//    → NetworkType.CONNECTED 제약 미충족 → 대기

// 3. work 상태 확인
WorkManager.getInstance(ctx)
    .getWorkInfosForUniqueWorkLiveData("sync-outbox")
    .observe(owner) { infos ->
        Log.d("sync", "state: ${infos.firstOrNull()?.state}")
        // ENQUEUED 상태로 머무름
    }

// 4. 비행기 모드 OFF
adb shell cmd connectivity airplane-mode disable

// 5. 자동으로 RUNNING → SUCCEEDED 전이
//    outbox가 비워짐
```

### Doze 강제 진입 테스트

```bash
# 화면 끄기
adb shell input keyevent KEYCODE_POWER

# Doze 강제 진입 (충전 해제 시뮬레이션 포함)
adb shell dumpsys battery unplug
adb shell dumpsys deviceidle step
adb shell dumpsys deviceidle step  # IDLE까지 step

# 이 상태에서 outbox에 변경 추가해도 sync work는 대기
# Maintenance window까지 기다리거나 강제 종료:
adb shell dumpsys deviceidle force-idle  # 또는 force-active
```

## 📊 비교와 측정

| 방식 | 프로세스 죽음 후 생존 | Doze 호환 | 정확한 시간 | 구현 난이도 |
|------|---------------------|---------|-----------|-----------|
| `GlobalScope.launch` | ❌ | ❌ | N/A | 낮음 |
| `Service` (foreground) | ⚠️ (살아있는 동안) | ⚠️ | ❌ | 중간 |
| `AlarmManager.setExact` | ✅ | ❌ (Doze 무시 안 함) | ✅ | 중간 |
| `JobScheduler` | ✅ | ✅ | ❌ | 높음 |
| **WorkManager** | ✅ | ✅ | ❌ | 낮음 |
| WorkManager + Expedited | ✅ | ✅ (우회) | 거의 즉시 | 낮음 |

실측: Pixel 6, Android 14, Wi-Fi 환경에서 변경 발생부터 서버 수신까지

- 화면 켜진 상태: **평균 1.2초** (greedy scheduler 즉시 실행)
- 화면 꺼진 직후 (Doze 아님): **평균 8초** (JobScheduler 배치)
- Doze 진입 후: **maintenance window까지** (수십 분 ~ 수 시간)
- Expedited: **평균 1.5초** (Doze 무시)

## 🤔 트레이드오프

### Outbox 패턴의 비용

- **쓰기 증폭**: 모든 변경이 데이터 테이블 + outbox 테이블에 두 번 쓰인다. 작은 모바일 디스크엔 미미하지만 의식해야 한다.
- **순서 보장**: outbox를 시간순으로 처리해도, 네트워크 재시도 중 같은 entity에 새 변경이 쌓이면 의미상 충돌이 생긴다. CRDT면 안전, 아니면 squash 로직 필요.

### WorkManager의 한계

- **실시간 동기화 불가**: 협업 편집처럼 ms 단위 sync가 필요하면 WebSocket이 별도로 살아 있어야 한다. WorkManager는 "최소 보장" 채널, WebSocket은 "빠른 경로"로 이중화.
- **OEM 살해**: 일부 중국 OEM은 WorkManager조차 죽인다. 대응은 사용자에게 배터리 최적화 제외 요청 + push notification으로 wake.

### Expedited 남용

Foreground service quota는 24시간당 제한이 있다. 모든 sync를 expedited로 돌리면 사용자가 명시적으로 누른 액션이 거부된다.

## 📌 핵심 정리

- **Local-first의 안드로이드 구현은 "변경을 outbox에 영속" + "WorkManager가 결국 보냄"의 조합이다.**
- Room 트랜잭션으로 데이터와 outbox를 atomic하게 저장한다.
- `enqueueUniqueWork(KEEP)`로 중복 enqueue를 방지한다.
- `NetworkType.CONNECTED` 제약과 exponential backoff는 WorkManager가 알아서 처리한다.
- Doze 모드에서는 sync가 maintenance window까지 지연된다. 사용자 의도가 명확하면 expedited work로 우회.
- 실시간성이 필요하면 WebSocket을 추가 채널로 운영하고, WorkManager는 안전망으로 둔다.

## 🤔 생각해볼 문제

**Q1.** outbox에 동일 entity에 대한 update가 50건 쌓였다. 전송 직전에 squash해서 마지막 상태 1건만 보내는 것이 옳을까?

> 💡 **해설**
> CRDT를 쓰지 않는 last-write-wins 시스템이라면 squash가 효율적이다. 하지만 CRDT 기반이면 각 op가 인과 관계를 표현하므로 squash 시 다른 클라이언트가 본 중간 상태를 재구성할 수 없게 된다. 또한 다른 클라이언트의 op와 인터리브된 머지 시점을 잃는다. 일반적으로 **CRDT에서는 squash하지 않고 batch 전송**한다 (한 요청에 여러 op를 묶음). 비-CRDT라면 entity별 최신 op만 남기는 squash가 합리적이다.

**Q2.** `OneTimeWorkRequest` 대신 `PeriodicWorkRequest`로 15분마다 sync를 돌리는 것이 더 안전하지 않을까?

> 💡 **해설**
> Periodic은 안전망으로는 좋지만 **단독으론 부적합**하다. 최소 15분 간격이라 사용자가 메모 저장 후 길게는 15분 동안 sync가 안 된다. 또한 빈 outbox 상태에서도 깨어나 배터리를 소모한다. 정답은 **이벤트 기반 OneTime + 안전망 Periodic 결합**: 변경 발생 즉시 OneTime을 enqueue하고, 별도로 Periodic을 깔아 놓아 일정 시간마다 outbox를 점검한다 (네트워크 콜백을 놓친 경우 대비).

**Q3.** SyncWorker가 4xx를 받으면 `Result.failure()`로 처리해 outbox에서 빼지 않는 것이 맞을까?

> 💡 **해설**
> 4xx (특히 401, 403, 422)는 재시도해도 같은 에러가 난다. `Result.retry()`는 의미가 없다. 그러나 outbox에서 무조건 제거하면 사용자 변경이 silently 손실된다. 권장 패턴: **outbox 행을 "dead letter" 상태로 옮기고**, 사용자에게 알림(예: "동기화 실패한 변경 3건이 있습니다")을 띄워 수동 개입을 유도한다. 401이면 토큰 갱신 후 자동 재시도, 422 (스키마 위반)면 dead letter로 보내는 식으로 코드별 정책을 분리한다.

---

<div align="center">

**[홈으로 🏠](../README.md)** | **[다음: 웹과 멀티플랫폼 ➡️](./02-web-and-multiplatform.md)**

</div>
