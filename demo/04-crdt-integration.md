# 04. CRDT 통합 — Yjs 문서를 Room과 연결

---

## 🎯 이 단계에서 얻는 것

- Y.Doc 업데이트를 관찰해 **Room 트랜잭션 안에서** 캐시 컬럼을 갱신.
- 반대로 Room을 통한 UI 편집을 Y.Doc에 반영하는 **단일 진입점(Bridge)** 만들기.
- `y-protocols/awareness`로 다른 사용자의 온라인 상태·커서 위치 표시.
- 네트워크가 끊겼다 살아나도 무손실로 따라잡는 자동 reconnection.

---

## 🔧 사전 준비

- 01~03단계 완료. 서버가 `localhost:1234`에서 응답.
- 02단계의 `TodoRepository`, `YDocConverter`가 작동 중.

추가 의존성:

```kotlin
// android/app/build.gradle.kts
dependencies {
    implementation("org.java-websocket:Java-WebSocket:1.5.4")
    implementation("io.github.crdt:y-crdt-android:0.20")
    implementation("io.github.crdt:y-protocols-android:0.20") // awareness
}
```

```json
// web/package.json
{
  "dependencies": {
    "y-websocket": "^2.0.3",
    "y-indexeddb": "^9.0.12",
    "y-protocols": "^1.0.6"
  }
}
```

---

## 📝 구현 — 코드

### 1) Android — Y.Doc 싱글톤 + WebSocket 클라이언트

```kotlin
// android/app/src/main/java/com/example/todo/sync/YDocBridge.kt
package com.example.todo.sync

import com.example.todo.data.*
import io.github.crdt.YDoc
import io.github.crdt.YText
import io.github.crdt.YMap
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.MutableStateFlow

class YDocBridge(
    private val dao: TodoDao,
    private val scope: CoroutineScope,
) {
    val doc = YDoc()
    val connectedPeers = MutableStateFlow(0)

    init {
        // 1) Y.Doc → Room: 모든 update에서 영향받은 todo만 캐시 갱신
        doc.onUpdate { update, origin ->
            if (origin == "from-room") return@onUpdate  // 자기가 쓴 거 무시
            scope.launch(Dispatchers.IO) { syncDocToRoom() }
        }

        // 2) Room → Y.Doc: 앱 시작 시 마지막 상태 복원
        scope.launch(Dispatchers.IO) {
            val all = dao.observeAll().first()
            if (all.isNotEmpty()) {
                // 각 row의 ydocSnapshot을 합쳐 doc 재구성
                all.forEach { row -> doc.applyUpdate(row.ydocSnapshot, "from-room") }
            }
        }
    }

    private suspend fun syncDocToRoom() {
        val todos = doc.getMap("todos")
        val keys = todos.keys()
        // 새로 생기거나 변한 항목 upsert
        keys.forEach { id ->
            val t = todos.get(id) as YMap
            val title = (t.get("title") as YText).toString()
            val completed = t.get("completed") as Boolean
            val labelsMap = t.get("labels") as YMap
            val labels = labelsMap.keys().toList()
            val updatedAt = t.get("updatedAt") as Long
            val createdAt = t.get("createdAt") as Long
            val snapshot = doc.encodeStateAsUpdate()
            dao.upsert(TodoEntity(
                id = id,
                title = title,
                completed = completed,
                labels = labels.joinToString(",", "[", "]") { "\"$it\"" },
                createdAt = createdAt,
                updatedAt = updatedAt,
                ydocSnapshot = snapshot,
            ))
        }
        // 삭제된 항목 정리
        val live = keys.toSet()
        dao.observeAll().first()
            .filter { it.id !in live }
            .forEach { dao.delete(it.id) }
    }

    fun localEdit(block: (YDoc) -> Unit) {
        doc.transact("from-room") { _ -> block(doc) }
        scope.launch(Dispatchers.IO) { syncDocToRoom() }
    }
}
```

### 2) WebSocket sync 클라이언트 + awareness

```kotlin
// android/app/src/main/java/com/example/todo/sync/SyncClient.kt
package com.example.todo.sync

import io.github.crdt.YDoc
import io.github.crdt.protocols.Awareness
import org.java_websocket.client.WebSocketClient
import org.java_websocket.handshake.ServerHandshake
import java.net.URI
import java.nio.ByteBuffer

class SyncClient(
    private val doc: YDoc,
    serverUrl: String,
    room: String,
    token: String,
    val userId: String,
    val displayName: String,
) {
    val awareness = Awareness(doc)
    private val ws = object : WebSocketClient(URI("$serverUrl/$room?token=$token")) {
        override fun onOpen(h: ServerHandshake) {
            sendSyncStep1()
            awareness.setLocalState(mapOf("user" to mapOf("id" to userId, "name" to displayName)))
            sendAwareness()
        }
        override fun onMessage(message: String?) {}
        override fun onMessage(bytes: ByteBuffer) {
            val type = bytes.get()
            when (type.toInt()) {
                0 -> { /* sync */ handleSync(bytes) }
                1 -> { /* awareness */ awareness.applyUpdate(bytes.toByteArray(), this) }
            }
        }
        override fun onClose(code: Int, reason: String, remote: Boolean) {
            // 자동 재연결
            Thread { Thread.sleep(1500); this@SyncClient.reconnect() }.start()
        }
        override fun onError(ex: Exception) { ex.printStackTrace() }
    }

    init {
        ws.connect()
        doc.onUpdate { update, origin ->
            if (origin == this) return@onUpdate
            send(byteArrayOf(0) + update) // 0 = sync
        }
        awareness.onUpdate { update ->
            send(byteArrayOf(1) + update) // 1 = awareness
        }
    }

    private fun sendSyncStep1() {
        val sv = doc.encodeStateVector()
        send(byteArrayOf(0, 0) + sv)
    }
    private fun handleSync(bytes: ByteBuffer) { /* y-protocols sync 코드 생략 */ }
    private fun send(payload: ByteArray) { if (ws.isOpen) ws.send(payload) }
    fun reconnect() = ws.reconnect()
}
```

### 3) Web — y-websocket 한 줄로 끝

```typescript
// web/src/store/sync.ts
import { WebsocketProvider } from 'y-websocket';
import { IndexeddbPersistence } from 'y-indexeddb';
import { ydoc } from './ydoc';

const token = localStorage.getItem('token')!;
const room = 'default-room';

// 1) 로컬 우선: IndexedDB 영속이 먼저 hydrate
export const idb = new IndexeddbPersistence(`yjs-${room}`, ydoc);
idb.on('synced', () => console.log('IndexedDB synced'));

// 2) 네트워크 sync
export const provider = new WebsocketProvider(
  import.meta.env.VITE_WS_URL ?? 'ws://localhost:1234',
  room,
  ydoc,
  { params: { token }, connect: true }
);

provider.awareness.setLocalStateField('user', {
  id: localStorage.getItem('userId') ?? 'anon',
  name: localStorage.getItem('displayName') ?? '익명',
  color: '#' + Math.floor(Math.random() * 0xffffff).toString(16),
});

provider.on('status', (e: { status: string }) => {
  console.log('ws status', e.status);
});
```

### 4) UI — 협업자 표시

```tsx
// web/src/components/Presence.tsx
import { useEffect, useState } from 'react';
import { provider } from '../store/sync';

type User = { id: string; name: string; color: string };

export function Presence() {
  const [users, setUsers] = useState<User[]>([]);
  useEffect(() => {
    const update = () => {
      const list: User[] = [];
      provider.awareness.getStates().forEach((s) => {
        if (s.user) list.push(s.user as User);
      });
      setUsers(list);
    };
    provider.awareness.on('change', update);
    update();
    return () => provider.awareness.off('change', update);
  }, []);
  return (
    <div style={{ display: 'flex', gap: 4 }}>
      {users.map((u) => (
        <span key={u.id} title={u.name}
          style={{ background: u.color, color: 'white', borderRadius: 12, padding: '2px 8px' }}>
          {u.name}
        </span>
      ))}
    </div>
  );
}
```

### 5) Android UI 통합

```kotlin
// android/app/src/main/java/com/example/todo/MainActivity.kt
class MainActivity : ComponentActivity() {
    override fun onCreate(s: Bundle?) {
        super.onCreate(s)
        val db = TodoDatabase.get(this)
        val bridge = YDocBridge(db.todoDao(), lifecycleScope)
        val client = SyncClient(
            doc = bridge.doc,
            serverUrl = "ws://10.0.2.2:1234",
            room = "default-room",
            token = BuildConfig.DEMO_TOKEN,
            userId = Settings.Secure.getString(contentResolver, Settings.Secure.ANDROID_ID),
            displayName = "에뮬레이터",
        )
        setContent {
            TodoScreen(
                onAdd = { title -> bridge.localEdit { d -> Schema.createTodo(d, newTodoId(), title) } },
                onToggle = { id -> bridge.localEdit { d ->
                    val t = d.getMap("todos").get(id) as YMap
                    d.transact("from-room") { txn -> t.set(txn, "completed", !(t.get("completed") as Boolean)) }
                } },
            )
        }
    }
}
```

---

## ▶️ 실행 — 단계별 명령

```bash
# 1) 서버 (03단계에서 이미 떠 있음) 확인
docker compose ps

# 2) 토큰 발급 후 Android BuildConfig에 주입
TOKEN=$(cd server && npx tsx scripts/mint-token.ts alice)
echo "DEMO_TOKEN=\"$TOKEN\"" > android/local.properties

# 3) 두 에뮬레이터 기동
cd android && ./gradlew installDebug
adb -s emulator-5554 shell am start -n com.example.todo/.MainActivity
adb -s emulator-5556 shell am start -n com.example.todo/.MainActivity

# 4) Web 두 탭
cd web && npm run dev
open -a "Google Chrome" --args --new-window http://localhost:5173
open -a "Google Chrome" --args --new-window http://localhost:5173
```

---

## ✅ 검증 — 무엇을 확인하는가

1. **broadcast 동작**: 에뮬 A에서 항목 추가 → 1초 안에 에뮬 B + 웹 두 탭에 등장.
2. **재연결 후 따라잡기**: A에서 비행기 모드 → 편집 → 네트워크 복귀 → 변경이 다른 클라이언트에 흘러감.
3. **awareness**: 한 탭에서 사용자 이름을 바꾸면 다른 탭 Presence가 1초 안에 갱신.
4. **무한 루프 없음**: Y.Doc update가 Room으로 갔다가 다시 Y.Doc로 돌아오는 echo 없음 → `origin == "from-room"` 가드 확인.

---

## 🔬 무엇이 일어났나

핵심은 **origin 태그**입니다. `doc.transact("from-room") { ... }`로 트랜잭션을 시작하면 그 안에서 발생한 update가 콜백에 `origin = "from-room"`으로 전달됩니다. SyncClient는 자기가 보낸 origin을 보면 broadcast하지 않고, YDocBridge는 자기가 만든 origin을 보면 Room 재기록을 건너뜁니다. 이로써 **A → 서버 → B → A**의 무한 echo가 끊깁니다.

`y-protocols/awareness`는 Y.Doc과 분리된 *ephemeral state*입니다. 영속도 머지도 안 하고, 단순 LWW + 하트비트(30s)로 동작합니다. 사용자가 탭을 닫으면 30초 후 자동 정리되므로 "유령 협업자" 문제가 없습니다.

WebSocket 재연결 전략은 의도적으로 단순합니다: `onClose` → 1.5초 sleep → `reconnect()`. 재연결되면 sync Step 1이 다시 흐르고, 자신이 가진 state vector를 서버에 보내 **빠진 update만** 받습니다. 즉, 끊어진 동안의 변경이 통째로 다시 전송되지 않습니다.

`y-indexeddb`는 웹에서 02단계의 Room 역할입니다. 페이지를 새로고침해도 즉시 데이터가 보이고, 네트워크가 늦게 붙어도 UI가 멈추지 않습니다.

---

## 🚧 흔한 문제

- **에뮬레이터에서 `localhost:1234`** — 호스트의 localhost는 에뮬에선 `10.0.2.2`. iOS 시뮬레이터는 `localhost` 그대로.
- **update echo로 CPU 100%** — origin 가드를 까먹으면 발생. 모든 `transact`/`applyUpdate`에 일관된 origin을.
- **awareness 상태가 남음** — `provider.destroy()` 호출 안 하고 페이지를 떠나면 30초까지 남음. `beforeunload`에서 `provider.disconnect()` 권장.
- **Room → Y.Doc 초기 복원에서 충돌** — 02단계의 `ydocSnapshot`은 항목 1개분이 아니라 doc 전체. 마이그레이션 시 doc 단위로 저장하는 편이 단순.

---

## 📌 핵심 정리

- **origin 태그**가 양방향 sync의 echo를 막는 단 하나의 핵심 트릭.
- awareness는 영속 안 하고 LWW + 하트비트.
- 재연결은 state vector 덕에 **자동 차등 sync** — 우리가 따로 코드를 안 짜도 무손실.
- 클라이언트의 IndexedDB / Room이 **첫 화면 0ms** 를 보장.

---

## 🎯 다음 단계 미리보기

다음 단계에서는 이번에 만든 회로를 **혹독하게 시험**합니다. 두 클라이언트의 네트워크를 끊고 각자 다르게 편집한 다음 다시 붙였을 때, 정말로 양쪽이 같은 상태로 수렴하는지 3종의 시나리오로 검증합니다.

---

<div align="center">

**[⬅️ 이전: 동기 서버](./03-sync-server.md)** | **[다음: 오프라인 시뮬레이션 ➡️](./05-offline-simulation.md)**

</div>
