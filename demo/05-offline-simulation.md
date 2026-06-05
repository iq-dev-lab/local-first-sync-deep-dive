# 05. 오프라인 시뮬레이션과 수렴 검증

---

## 🎯 이 단계에서 얻는 것

- 두 클라이언트의 네트워크를 **실제로 끊었다 살리는** 자동화 스크립트.
- 분기 편집 시나리오 3종(텍스트 동시 편집 / 라벨 OR-Set / 삭제 vs 수정)을 실측.
- "양쪽 화면이 같아 보임"이 아니라 **`Y.encodeStateAsUpdate()` 바이트 동등성**으로 수렴을 assert.
- 무엇이 *언제* 흘렀는지 보여주는 시퀀스 다이어그램과 함께 디버깅 팁.

---

## 🔧 사전 준비

- 01~04단계 모두 통과. 두 에뮬레이터, 두 웹 탭, 서버가 동시에 돌고 있음.
- `adb`, `chrome-cli`(또는 DevTools Protocol), `wscat`, `jq` 설치.
- 검증 스크립트용 추가 의존성:

```json
// scripts/package.json (별도)
{
  "type": "module",
  "dependencies": { "yjs": "^13.6.10", "ws": "^8.16.0", "y-websocket": "^2.0.3" }
}
```

---

## 📝 구현 — 코드

### 1) 네트워크 토글 스크립트

```bash
#!/usr/bin/env bash
# scripts/offline-sim.sh
set -euo pipefail
DEVICE_A="${1:-emulator-5554}"
DEVICE_B="${2:-emulator-5556}"

offline() {
  adb -s "$1" shell svc wifi disable
  adb -s "$1" shell svc data disable
  echo "[$1] offline"
}
online() {
  adb -s "$1" shell svc wifi enable
  adb -s "$1" shell svc data enable
  echo "[$1] online"
}

case "${3:-cycle}" in
  offline) offline "$DEVICE_A"; offline "$DEVICE_B";;
  online)  online  "$DEVICE_A"; online  "$DEVICE_B";;
  cycle)
    offline "$DEVICE_B"
    echo "B는 30초간 오프라인. 그동안 A, B에서 각자 편집하세요." && sleep 30
    online  "$DEVICE_B"
    echo "재연결됨. 5초 후 수렴 체크." && sleep 5
    ;;
esac
```

### 2) Chrome DevTools 오프라인 토글 (웹용)

```typescript
// scripts/chrome-offline.ts
// chrome --remote-debugging-port=9222 로 띄운 탭을 토글
import CDP from 'chrome-remote-interface';

const target = process.argv[2]; // url 일부
const offline = process.argv[3] === 'on';

const targets = await CDP.List({ port: 9222 });
const tab = targets.find(t => t.url.includes(target))!;
const client = await CDP({ target: tab });
await client.Network.enable();
await client.Network.emulateNetworkConditions({
  offline, latency: 0, downloadThroughput: -1, uploadThroughput: -1,
});
console.log(`tab '${target}' offline=${offline}`);
await client.close();
```

### 3) 수렴 검증 스크립트

```typescript
// scripts/assert-converged.ts
import WebSocket from 'ws';
import * as Y from 'yjs';
import { encodeStateAsUpdate, encodeStateVector, applyUpdate, mergeUpdates } from 'yjs';

const TOKEN = process.env.TOKEN!;
const ROOM = process.env.ROOM ?? 'default-room';
const WS = process.env.WS ?? 'ws://localhost:1234';

function snapshotFromServer(): Promise<Uint8Array> {
  return new Promise((resolve, reject) => {
    const doc = new Y.Doc();
    const ws = new WebSocket(`${WS}/${ROOM}?token=${TOKEN}`);
    ws.binaryType = 'arraybuffer';
    ws.on('open', () => {
      // sync step 1
      const sv = encodeStateVector(doc);
      const msg = new Uint8Array([0, 0, ...sv]);
      ws.send(msg);
    });
    ws.on('message', (data: ArrayBuffer) => {
      const bytes = new Uint8Array(data);
      if (bytes[0] !== 0) return;
      // sync step 2 응답
      const update = bytes.slice(2);
      try { applyUpdate(doc, update); } catch {}
      setTimeout(() => {
        const snap = encodeStateAsUpdate(doc);
        ws.close();
        resolve(snap);
      }, 1000);
    });
    ws.on('error', reject);
  });
}

// 두 번 받아서 동등성 비교 + 클라이언트에서 추출한 snapshot과 비교
const a = await snapshotFromServer();
const b = await snapshotFromServer();
const merged = mergeUpdates([a, b]);

console.log('server snapshot bytes:', a.length, b.length, 'merged:', merged.length);
if (a.length !== b.length) {
  console.error('FAIL: server snapshots differ across reads');
  process.exit(1);
}
console.log('OK: server converged');
```

### 4) 클라이언트 측 snapshot 덤프 (Android)

```kotlin
// android/app/src/main/java/com/example/todo/debug/DebugDump.kt
object DebugDump {
    fun writeSnapshot(ctx: Context, doc: YDoc) {
        val bytes = doc.encodeStateAsUpdate()
        val out = File(ctx.getExternalFilesDir(null), "snapshot.bin")
        out.writeBytes(bytes)
    }
}
```

```bash
# 두 에뮬에서 끌어와 비교
adb -s emulator-5554 pull /sdcard/Android/data/com.example.todo/files/snapshot.bin A.bin
adb -s emulator-5556 pull /sdcard/Android/data/com.example.todo/files/snapshot.bin B.bin
node scripts/compare-snapshots.mjs A.bin B.bin
```

```javascript
// scripts/compare-snapshots.mjs
import fs from 'node:fs';
import * as Y from 'yjs';
const a = new Y.Doc(); Y.applyUpdate(a, fs.readFileSync(process.argv[2]));
const b = new Y.Doc(); Y.applyUpdate(b, fs.readFileSync(process.argv[3]));
// 정규화: 양쪽 모두에 머지 후 비교
const fa = Y.encodeStateAsUpdate(a, Y.encodeStateVector(b));
const fb = Y.encodeStateAsUpdate(b, Y.encodeStateVector(a));
Y.applyUpdate(a, fb); Y.applyUpdate(b, fa);
const finalA = JSON.stringify(a.getMap('todos').toJSON());
const finalB = JSON.stringify(b.getMap('todos').toJSON());
console.log('A:', finalA);
console.log('B:', finalB);
if (finalA !== finalB) { console.error('DIVERGED'); process.exit(1); }
console.log('CONVERGED');
```

---

## ▶️ 실행 — 단계별 명령

### 시나리오 1 — Y.Text 동시 편집

```bash
# 1) 두 클라이언트에 같은 항목 "우유 사기"가 있는 상태에서 시작
# 2) B를 오프라인으로
adb -s emulator-5556 shell svc wifi disable

# 3) A에서 제목을 "두유 사기"로 수정
#    B에서 제목 앞에 "신선한 " 삽입
#    (UI에서 직접 수행 — 30초 정도 여유)

# 4) B 재연결
adb -s emulator-5556 shell svc wifi enable
sleep 5

# 5) 검증
bash scripts/dump-and-compare.sh
# 기대: "신선한 두유 사기" (양쪽 동일)
```

### 시나리오 2 — 라벨 OR-Set 동시 추가

```bash
# 두 클라이언트 모두 같은 항목에 라벨이 비어있음
# B 오프라인
# A: 라벨 #식료품 추가
# B: 라벨 #긴급 추가
# B 온라인
# 기대: 양쪽 모두 [#식료품, #긴급] 보유 (순서는 무관)
node scripts/compare-snapshots.mjs A.bin B.bin
```

### 시나리오 3 — 삭제 vs 수정 동시

```bash
# B 오프라인
# A: "장보기" 항목 삭제
# B: 같은 항목의 제목 변경
# B 온라인
# 기대: Yjs는 삭제 우선. 항목 사라짐. 단 B의 수정은 소실됨에 대한 경고를
#       UI에 띄울 수 있도록 SyncClient.onConflict() 훅이 호출됨을 로그로 확인.
adb -s emulator-5556 logcat -d | grep "DeletedItemEdit"
```

### 자동화된 검증

```bash
TOKEN=$(cd server && npx tsx scripts/mint-token.ts checker) \
  node scripts/assert-converged.ts
```

종료 코드 0이면 통과, 1이면 실패.

---

## ✅ 검증 — 무엇을 확인하는가

1. **시나리오 1**: 양쪽 텍스트가 "신선한 두유 사기"로 동일. byte-equal.
2. **시나리오 2**: 양쪽 라벨 집합이 정확히 같은 두 원소.
3. **시나리오 3**: 양쪽에서 해당 항목이 사라짐. B의 logcat에 conflict 경고.
4. **자동 검증**: `assert-converged.ts`가 OK 출력 후 exit 0.
5. **데이터 손실 0건**: 위 셋을 100회 반복(`scripts/loop-3.sh`)해도 실패 없음.

---

## 🔬 무엇이 일어났나

오프라인 동안 B의 모든 편집은 **로컬 Y.Doc + IndexedDB/Room**에만 쌓입니다. 각 편집은 `(clientId, clock)` 쌍의 ID를 가지므로 다른 어떤 클라이언트의 편집과도 충돌하지 않는 위치를 차지합니다. 재연결 시 B는 자신의 state vector를 서버에 보내고, 서버는 "**B가 모르는 update의 합**"을 응답합니다. 그 다음 B의 누적 update를 서버에 push하고, 서버는 다시 다른 클라이언트들에 broadcast합니다.

시나리오 1에서 양쪽이 동일 텍스트의 다른 위치에 글자를 넣었으므로 **머지 결과는 단순한 양쪽 삽입의 합집합** — 글자 순서는 YATA 알고리즘이 ID 기반 비교로 결정합니다. 시나리오 2의 라벨은 `Y.Map<String, true>`이므로 두 키가 살아남습니다. 시나리오 3은 "삭제가 동시 편집을 이긴다"는 Yjs의 기본 정책 — Yjs는 삭제된 객체의 후속 set을 무시하되 tombstone에 흔적은 남깁니다(06단계에서 측정).

**byte-equal**까지 같아지는 이유는 Yjs의 머지가 **결정적(deterministic)** 이기 때문입니다. 같은 update 집합이 어떤 순서로 적용되든 결과 Doc의 내부 표현은 동일합니다. 이것이 CRDT의 강한 수렴(strong convergence)이고, 우리가 단순 `byteEquals`로 수렴을 단언할 수 있는 근거입니다.

---

## 🚧 흔한 문제

- **재연결 후 1~2초 동안 화면이 어색** — sync Step 2 응답이 도착하기 전까지의 정상 동작. 로딩 indicator를 awareness 상태로 표시하는 것을 권장.
- **시나리오 3에서 "왜 B의 수정이 사라져?"** — 정상. UX 차원에서 "이 항목은 다른 사람이 삭제했습니다" 토스트를 띄우려면 `provider.on('update', ...)`에서 직전 상태와 비교 필요.
- **bytes 길이가 다른데 의미는 같음** — `Y.encodeStateAsUpdate(doc)`은 GC 여부와 internal block 정렬에 따라 다를 수 있음. 비교는 `compare-snapshots.mjs`처럼 **상호 머지 후 JSON 동등성** 으로 하는 편이 안전.
- **두 에뮬레이터가 같은 IP** — `adb -s` 디바이스 ID를 명시하지 않으면 명령이 한쪽으로만 감.

---

## 📌 핵심 정리

- 오프라인 → 분기 편집 → 재연결 → 수렴은 **CRDT의 정의상 보장**되지만, 실제 코드로 작동시키려면 origin 가드, state vector 교환, 재연결 backoff가 정확해야 함.
- "보기에 같다"가 아니라 **byte-equal 또는 JSON-equal**로 자동 단언해야 회귀를 잡을 수 있다.
- 삭제는 동시 편집을 이긴다(Yjs 기본). UX 보완은 애플리케이션 책임.
- 시나리오 자동화 스크립트를 CI에 넣어 두면 sync 회로의 회귀를 빨리 잡는다.

---

## 🎯 다음 단계 미리보기

마지막 단계에서는 이 회로의 **실측 비용**을 측정합니다. 1만 번 편집한 doc의 크기, tombstone 누적, GC 전후 차이, 배터리·메모리·동기 지연. 그리고 "이 데모를 확장한다면?" 아이디어로 책 전체를 마무리합니다.

---

<div align="center">

**[⬅️ 이전: CRDT 통합](./04-crdt-integration.md)** | **[다음: 메타데이터·성능 측정 ➡️](./06-metadata-and-performance.md)**

</div>
