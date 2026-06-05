# 웹과 멀티플랫폼 — IndexedDB · SQLite WASM

## 🎯 핵심 질문

> **브라우저 안에서 "오프라인에서도 동작하고, 수만 행의 데이터를 빠르게 쿼리하고, Android/iOS와 같은 동기 로직을 공유"하는 local-first 클라이언트를 어떻게 만드는가?**

서버 의존적인 SPA를 만드는 것과 local-first 웹 앱을 만드는 것은 전혀 다른 게임이다. `localStorage`로 시작하면 5MB 벽에 부딪히고, IndexedDB API의 추함에 시달리며, 결국 SQLite를 WASM으로 들고 와서 OPFS에 올린다. 그 모든 단계에서 어떤 트레이드오프가 있는지, Kotlin Multiplatform이나 TypeScript shared core로 어떻게 코드 중복을 줄이는지 다룬다.

## 🔍 왜 이게 존재하는가

### 브라우저 저장 옵션의 역사

```
1995: cookie (4KB, 매 요청마다 전송)
2009: localStorage (5~10MB, sync API)
2010: IndexedDB (수 GB, async, transactional, 추한 API)
2020: OPFS (Origin Private File System, 진짜 파일 시스템)
2022: SQLite WASM + OPFS (제대로 된 SQL on browser)
```

웹은 오랫동안 "본질적으로 stateless"라는 가정 위에 만들어졌다. local-first는 이 가정을 뒤집는다. 그래서 브라우저 저장 기술이 발전한 만큼 local-first 웹 앱의 가능성이 열렸다.

### 왜 IndexedDB로 만족 못 하는가

- **API가 callback hell**: 트랜잭션, 커서, 인덱스 모두 콜백 기반 (Promise wrapper는 third-party). `idb` 라이브러리 없이는 사람이 쓰지 못함.
- **쿼리 표현력 부족**: SQL의 JOIN, GROUP BY가 없다. 인덱스 + 클라이언트 필터링으로 흉내내야 함.
- **트랜잭션 모델이 좁다**: auto-commit 모드, 비동기 작업 중 트랜잭션이 자동 종료됨.

### 왜 SQLite WASM이 답이 되는가

- 진짜 SQL: 복잡한 쿼리, JOIN, 윈도우 함수, FTS
- 같은 SQL을 Android (Room), iOS (GRDB), 백엔드 (Postgres-ish)와 공유 가능
- OPFS 백엔드로 IndexedDB보다 빠른 I/O

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "localStorage로도 충분하다"

5~10MB 한계, 동기 API (메인 스레드 블록), 문자열만 저장, 트랜잭션 없음. 토큰 1~2개 저장용이지 데이터 스토어가 아니다.

### 오해 2: "IndexedDB는 무한대로 저장된다"

브라우저별 quota가 있다. Chrome은 디스크의 ~60%, Safari는 1GB부터 사용자 확인, Firefox는 50% 등. 또한 **storage pressure**가 발생하면 가장 오래 사용 안 한 origin부터 evict된다. `navigator.storage.persist()`로 evict 보호를 요청해야 한다.

### 오해 3: "Service Worker가 자동으로 sync를 처리해 준다"

Service Worker는 네트워크 요청을 가로채는 프록시일 뿐, 자체로 변경을 큐잉하지 않는다. **Background Sync API**가 있지만 Chrome 계열만 지원하고 Safari엔 없다.

### 오해 4: "SQLite WASM은 그냥 import하면 끝"

OPFS 백엔드는 **반드시 Web Worker 안에서만 동작**한다. 메인 스레드에선 throw. 또한 cross-origin isolation이 필요해 `Cross-Origin-Opener-Policy: same-origin` + `Cross-Origin-Embedder-Policy: require-corp` 헤더가 있어야 한다.

### 오해 5: "코드 공유는 Kotlin Multiplatform 안 쓰면 불가능하다"

핵심 sync 로직 (CRDT 머지, 충돌 해소, op 직렬화)을 **순수 TypeScript로 작성하고 그 결과를 Kotlin/Swift에서 호출**하는 것도 가능하다. Yjs, Automerge가 이렇게 한다 (Y-CRDT는 Rust + WASM/FFI).

## ✨ 올바른 이해와 사용

### 1. SQLite WASM + OPFS 부팅

```typescript
// worker.ts (Web Worker에서만 실행)
import sqlite3InitModule from '@sqlite.org/sqlite-wasm';

const sqlite3 = await sqlite3InitModule({
  print: console.log,
  printErr: console.error
});

// OPFS-backed DB (영속)
const db = new sqlite3.oo1.OpfsDb('/local.db', 'c');

db.exec(`
  CREATE TABLE IF NOT EXISTS notes (
    id TEXT PRIMARY KEY,
    title TEXT,
    body TEXT,
    updated_at INTEGER
  );

  CREATE TABLE IF NOT EXISTS outbox (
    id TEXT PRIMARY KEY,
    entity_type TEXT,
    entity_id TEXT,
    op TEXT,
    payload TEXT,
    created_at INTEGER
  );
`);
```

### 2. Worker ↔ Main Thread 브릿지

```typescript
// main.ts
const worker = new Worker(new URL('./worker.ts', import.meta.url), { type: 'module' });

function rpc<T>(method: string, args: any): Promise<T> {
  return new Promise((resolve, reject) => {
    const id = crypto.randomUUID();
    const handler = (e: MessageEvent) => {
      if (e.data.id !== id) return;
      worker.removeEventListener('message', handler);
      e.data.error ? reject(e.data.error) : resolve(e.data.result);
    };
    worker.addEventListener('message', handler);
    worker.postMessage({ id, method, args });
  });
}

await rpc('saveNote', { id: 'n1', title: 'hi', body: '...' });
```

Comlink를 쓰면 `worker.saveNote(...)` 형태로 더 깔끔해진다.

### 3. IndexedDB로 가볍게 시작하는 경우

```typescript
import { openDB } from 'idb';

const db = await openDB('app', 1, {
  upgrade(db) {
    const notes = db.createObjectStore('notes', { keyPath: 'id' });
    notes.createIndex('updatedAt', 'updatedAt');

    db.createObjectStore('outbox', { keyPath: 'id', autoIncrement: true });
  }
});

// 트랜잭션으로 데이터 + outbox 함께 쓰기
const tx = db.transaction(['notes', 'outbox'], 'readwrite');
await Promise.all([
  tx.objectStore('notes').put(note),
  tx.objectStore('outbox').add({ op: 'update', entityId: note.id, payload }),
  tx.done
]);
```

### 4. Service Worker로 sync 트리거 (Chrome)

```typescript
// service-worker.ts
self.addEventListener('sync', (event: SyncEvent) => {
  if (event.tag === 'sync-outbox') {
    event.waitUntil(syncOutbox());
  }
});

// main.ts
const reg = await navigator.serviceWorker.ready;
await reg.sync.register('sync-outbox');
// → 오프라인 상태에서도 등록 가능, 온라인 복귀 시 OS가 trigger
```

Safari엔 Background Sync가 없으므로 `online` 이벤트 + `setTimeout`으로 폴백한다:

```typescript
window.addEventListener('online', () => syncOutbox());
setInterval(() => navigator.onLine && syncOutbox(), 60_000);
```

### 5. Kotlin Multiplatform으로 코어 공유

```kotlin
// shared/src/commonMain/kotlin/SyncEngine.kt
class SyncEngine(private val store: LocalStore, private val api: SyncApi) {
    suspend fun applyLocalChange(op: CrdtOp) {
        store.append(op)
        store.enqueueOutbox(op)
        runCatching { api.push(op) }  // best-effort
    }

    suspend fun pullAndMerge(): Int {
        val ops = api.pull(store.lastSeenLamport())
        ops.forEach { store.merge(it) }
        return ops.size
    }
}

// Android: actual class LocalStore on Room
// iOS: actual class LocalStore on GRDB
// JS: actual class LocalStore on SQLite WASM
```

`LocalStore`, `SyncApi`만 플랫폼별 expect/actual로 구현하고, CRDT 머지·outbox 정책 같은 핵심 로직은 commonMain에 둔다.

## 🔬 내부 동작 원리

### OPFS는 어떻게 IndexedDB보다 빠른가

IndexedDB는 모든 작업이 트랜잭션 boundary 안에서 JS heap ↔ 디스크 직렬화 비용을 낸다. OPFS는 **synchronous file handle**을 제공해 SQLite의 pread/pwrite를 거의 그대로 실행한다 (Worker 내부에서만 동기 가능).

```
IndexedDB write: JS object → serializer → V8 → IDB internals → leveldb (Chrome) → disk
                 (~수십~수백 μs per put)

OPFS write:      sqlite vfs xWrite → FileSystemSyncAccessHandle.write → disk
                 (~수 μs per page)
```

벤치마크: 10,000행 insert
- IndexedDB (`put` in single tx): ~800ms
- SQLite WASM + IndexedDB VFS: ~1200ms (VFS 오버헤드)
- SQLite WASM + OPFS VFS: **~150ms**

### Service Worker와 sync의 관계

Service Worker 생명주기:

```
[install] → [activate] → [idle]
                ↓
        [fetch/message/sync 이벤트로 깨어남]
                ↓
        [waitUntil 끝까지 살아 있음]
                ↓
        [idle 또는 종료]
```

`event.waitUntil(promise)`를 호출하지 않으면 SW는 이벤트 핸들러 끝나자마자 죽는다. 비동기 작업을 한다면 반드시 promise를 waitUntil로 감싸야 한다.

### 멀티탭 동시성

같은 origin의 여러 탭이 같은 SQLite OPFS DB에 동시 접근하면 **lock contention**이 발생한다. 해결책:

1. **SharedWorker** 또는 **Service Worker**에 DB를 두고 모든 탭이 RPC로 접근
2. SQLite WAL 모드 (그러나 OPFS WAL은 동시 reader 한계가 있음)
3. `BroadcastChannel`로 탭 간 변경 알림

```typescript
const channel = new BroadcastChannel('db-changes');
channel.postMessage({ type: 'notes-updated', ids: [...] });
channel.onmessage = (e) => reactQueryClient.invalidateQueries(['notes']);
```

## 💻 실전 실험

### 시나리오: 오프라인 메모 앱

```yaml
# docker-compose.yml (개발 환경)
services:
  app:
    build: .
    ports: ["5173:5173"]
    # Cross-origin isolation 헤더 필요
    environment:
      - VITE_COOP=same-origin
      - VITE_COEP=require-corp
```

```typescript
// vite.config.ts
export default {
  server: {
    headers: {
      'Cross-Origin-Opener-Policy': 'same-origin',
      'Cross-Origin-Embedder-Policy': 'require-corp'
    }
  }
}
```

브라우저 콘솔에서:

```javascript
// quota 확인
const { usage, quota } = await navigator.storage.estimate();
console.log(`${(usage/1e6).toFixed(1)}MB / ${(quota/1e9).toFixed(1)}GB`);

// persist 요청 (evict 보호)
const persisted = await navigator.storage.persist();
console.log('persisted:', persisted);
```

### 측정: 10만 행 query

```typescript
const t = performance.now();
const rows = db.exec({
  sql: "SELECT * FROM notes WHERE updated_at > ? ORDER BY updated_at DESC LIMIT 50",
  bind: [Date.now() - 86400_000],
  returnValue: 'resultRows'
});
console.log(performance.now() - t, 'ms');
// Chrome 124, M1 Mac: ~3ms (인덱스 활용)
```

## 📊 비교와 측정

| 옵션 | 용량 | 쿼리 표현력 | 동기/비동기 | Worker 필수 | 멀티탭 |
|------|------|----------|-----------|------------|------|
| Cookie | 4KB | 없음 | sync | 아니오 | OK |
| localStorage | 5~10MB | 키 조회만 | sync | 아니오 | storage 이벤트 |
| sessionStorage | 5MB | 키 조회만 | sync | 아니오 | 탭별 격리 |
| IndexedDB | GB급 (quota) | 인덱스+커서 | async | 아니오 | OK |
| **SQLite + OPFS** | GB급 | **전체 SQL** | sync API | **예** | 락 주의 |
| Cache Storage | GB급 | URL 기반 | async | 아니오 | OK |

코드 공유 전략 비교:

| 전략 | 공유 가능 범위 | 빌드 복잡도 | 디버깅 |
|------|-----------|-----------|------|
| REST API only | 비즈니스 로직 0% | 낮음 | 쉬움 |
| TypeScript shared types | 타입만 | 낮음 | 쉬움 |
| WASM core (Rust/Zig) | 알고리즘 100% | 높음 | 어려움 |
| Kotlin Multiplatform | 알고리즘 + 일부 IO | 중간 | 중간 |
| React Native / Flutter | UI까지 | 중간 | 중간 |

## 🤔 트레이드오프

### IndexedDB vs SQLite WASM

- IndexedDB는 **번들 크기 0KB** (브라우저 내장), SQLite WASM은 **~700KB gzip**. 모바일 첫 로드 비용.
- IndexedDB는 메인 스레드에서 직접 호출 가능, SQLite OPFS는 Worker 강제.
- IndexedDB는 schema 변경이 `upgrade` 콜백 안에서만 가능 (불편), SQLite는 일반 ALTER TABLE.

### Service Worker 도입 비용

- HTTPS 필수 (localhost 예외)
- 캐시 무효화 정책 잘못 짜면 사용자가 영구히 옛 빌드를 봄
- 디버깅 어려움 (DevTools의 Application 탭 활용)

### 코드 공유의 함정

공유하려고 만든 추상화가 너무 일반화되어 각 플랫폼의 best practice를 차단할 수 있다. 예: Android의 Flow와 iOS의 Combine을 commonMain의 자체 stream으로 강제하면 양쪽 모두 자연스럽지 않다. **공유할 것: 순수 도메인 로직, CRDT 머지, 직렬화. 공유하지 말 것: UI, IO 추상화 상층부, reactive primitives.**

## 📌 핵심 정리

- **localStorage는 토큰용**, IndexedDB는 무난한 기본, SQLite + OPFS는 진지한 local-first의 정답.
- OPFS는 Web Worker 안에서만 동작하며 cross-origin isolation 헤더 필요.
- Service Worker로 Background Sync (Chrome) + `online` 이벤트 폴백 (Safari)으로 sync 트리거.
- `navigator.storage.persist()`로 quota eviction 방지.
- 멀티탭 동시성은 SharedWorker/Service Worker로 DB를 중앙화하거나 BroadcastChannel로 알림.
- 코드 공유는 **순수 도메인 로직만** — UI와 reactive layer는 각 플랫폼 네이티브.

## 🤔 생각해볼 문제

**Q1.** OPFS 기반 SQLite를 메인 스레드에서 직접 쓰고 싶다. 가능한가?

> 💡 **해설**
> `FileSystemSyncAccessHandle`은 Web Worker 한정 API다 (메인 스레드의 이벤트 루프를 블록할 수 있어서). 메인 스레드에선 비동기 `FileSystemFileHandle.createSyncAccessHandle()`이 reject된다. 우회 방법은 SQLite WASM의 **wa-sqlite** 같은 빌드가 제공하는 비동기 VFS (IndexedDB-backed)를 쓰는 것이지만 OPFS 성능 이점을 잃는다. 일반적으론 Comlink로 Worker를 감싸 호출자 입장에선 promise처럼 보이게 한다.

**Q2.** Kotlin Multiplatform으로 sync 코어를 만들면 Android와 iOS가 같은 객체를 직접 공유할 수 있는가?

> 💡 **해설**
> 컴파일된 framework/jar는 공유하지만 **런타임 상태는 공유 불가**다. iOS와 Android는 별개 디바이스이므로 같은 클래스의 인스턴스를 메모리에서 공유할 방법이 없다. 공유하는 것은 "같은 코드를 양쪽에서 컴파일해 동작 일관성을 보장"하는 수준이다. 같은 사용자가 두 기기에서 일관된 상태를 보려면 결국 sync 서버를 통한 데이터 교환이 필요하다.

**Q3.** Service Worker가 캐시한 옛 빌드 때문에 새 sync 로직 배포가 사용자에게 도달하지 않는다. 어떻게 해결?

> 💡 **해설**
> 정석은 **versioned cache name + skipWaiting + clients.claim** 패턴이다. 새 SW가 install되면 `self.skipWaiting()`으로 즉시 activate하고, `clients.claim()`으로 기존 탭을 takeover한다. 단, 이러면 탭이 열린 채 SW가 바뀌어 진행 중인 fetch가 깨질 수 있으므로, "업데이트 가능합니다" 토스트로 사용자 동의 후 reload하는 게 안전하다. 추가로 sync 핵심 로직은 SW가 아니라 일반 Worker에 두어 SW 캐시와 분리하는 것도 방법.

---

<div align="center">

**[⬅️ 이전: 안드로이드 — Room + WorkManager](./01-android-room-sync.md)** | **[다음: 백엔드 — 동기 서버 ➡️](./03-backend-sync-server.md)**

</div>
