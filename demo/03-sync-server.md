# 03. 동기 서버 — WebSocket 브로드캐스트

---

## 🎯 이 단계에서 얻는 것

- Node.js + `ws` + `y-websocket` 서버 단독 구동.
- room(document) 단위로 클라이언트를 분리해 **여러 협업 공간**을 동시에 호스팅.
- 단순 Bearer 토큰 인증으로 권한 없는 접속 차단.
- PostgreSQL에 **Yjs binary state를 영속**해 서버 재시작에도 상태 보존.
- `docker compose up` 한 줄로 서버 + DB 동시 기동.

---

## 🔧 사전 준비

- 01~02단계 완료.
- Docker Desktop 4.20+ 또는 Colima.
- Node.js 20+ (서버 로컬 디버깅용).

추가 의존성:

```json
// server/package.json
{
  "name": "demo-todo-server",
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "dependencies": {
    "ws": "^8.16.0",
    "y-websocket": "^2.0.3",
    "yjs": "^13.6.10",
    "pg": "^8.11.3",
    "jose": "^5.2.0",
    "lib0": "^0.2.88"
  },
  "devDependencies": {
    "@types/ws": "^8.5.10",
    "@types/pg": "^8.10.9",
    "tsx": "^4.7.0",
    "typescript": "^5.3.3"
  }
}
```

---

## 📝 구현 — 코드

### 1) PostgreSQL 영속 어댑터

```typescript
// server/src/persistence.ts
import * as Y from 'yjs';
import pg from 'pg';

const { Pool } = pg;
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

await pool.query(`
  CREATE TABLE IF NOT EXISTS y_updates (
    room    TEXT NOT NULL,
    seq     BIGSERIAL,
    update  BYTEA NOT NULL,
    created TIMESTAMPTZ DEFAULT now(),
    PRIMARY KEY (room, seq)
  );
  CREATE TABLE IF NOT EXISTS y_snapshots (
    room       TEXT PRIMARY KEY,
    snapshot   BYTEA NOT NULL,
    up_to_seq  BIGINT NOT NULL,
    updated    TIMESTAMPTZ DEFAULT now()
  );
`);

export async function loadDoc(room: string): Promise<Y.Doc> {
  const doc = new Y.Doc();
  const snap = await pool.query<{ snapshot: Buffer; up_to_seq: string }>(
    `SELECT snapshot, up_to_seq FROM y_snapshots WHERE room=$1`, [room]);
  let fromSeq = 0n;
  if (snap.rowCount) {
    Y.applyUpdate(doc, snap.rows[0].snapshot);
    fromSeq = BigInt(snap.rows[0].up_to_seq);
  }
  const tail = await pool.query<{ seq: string; update: Buffer }>(
    `SELECT seq, update FROM y_updates WHERE room=$1 AND seq > $2 ORDER BY seq`,
    [room, fromSeq.toString()]);
  for (const r of tail.rows) Y.applyUpdate(doc, r.update);
  return doc;
}

export async function appendUpdate(room: string, update: Uint8Array): Promise<void> {
  await pool.query(
    `INSERT INTO y_updates(room, update) VALUES ($1, $2)`,
    [room, Buffer.from(update)]);
}

// 100개 업데이트마다 압축: 스냅샷 저장 + 옛 업데이트 삭제
export async function maybeCompact(room: string, doc: Y.Doc): Promise<void> {
  const { rows } = await pool.query<{ count: string; max: string }>(
    `SELECT COUNT(*) AS count, MAX(seq) AS max FROM y_updates WHERE room=$1`, [room]);
  if (Number(rows[0].count) < 100) return;
  const snapshot = Y.encodeStateAsUpdate(doc);
  await pool.query(`
    INSERT INTO y_snapshots(room, snapshot, up_to_seq)
    VALUES ($1, $2, $3)
    ON CONFLICT (room) DO UPDATE SET snapshot=$2, up_to_seq=$3, updated=now()
  `, [room, Buffer.from(snapshot), rows[0].max]);
  await pool.query(`DELETE FROM y_updates WHERE room=$1 AND seq <= $2`, [room, rows[0].max]);
}
```

### 2) 인증

```typescript
// server/src/auth.ts
import { jwtVerify } from 'jose';
const secret = new TextEncoder().encode(process.env.JWT_SECRET ?? 'dev-secret');

export async function verifyToken(token?: string): Promise<{ userId: string; rooms: string[] } | null> {
  if (!token) return null;
  try {
    const { payload } = await jwtVerify(token, secret);
    return { userId: payload.sub as string, rooms: (payload.rooms as string[]) ?? [] };
  } catch { return null; }
}
```

### 3) WebSocket 진입점

```typescript
// server/src/index.ts
import http from 'node:http';
import { WebSocketServer } from 'ws';
import * as Y from 'yjs';
import { setupWSConnection, setPersistence } from 'y-websocket/bin/utils';
import { loadDoc, appendUpdate, maybeCompact } from './persistence.js';
import { verifyToken } from './auth.js';

setPersistence({
  bindState: async (room, ydoc) => {
    const persisted = await loadDoc(room);
    Y.applyUpdate(ydoc, Y.encodeStateAsUpdate(persisted));
    ydoc.on('update', async (update: Uint8Array) => {
      await appendUpdate(room, update);
      await maybeCompact(room, ydoc);
    });
  },
  writeState: async () => {}, // we already write on every update
});

const server = http.createServer((_, res) => res.end('ok'));
const wss = new WebSocketServer({ noServer: true });

server.on('upgrade', async (req, socket, head) => {
  const url = new URL(req.url!, 'http://x');
  const room = url.pathname.replace(/^\//, '');
  const token = url.searchParams.get('token') ?? undefined;
  const auth = await verifyToken(token);
  if (!auth || !auth.rooms.includes(room)) {
    socket.write('HTTP/1.1 401 Unauthorized\r\n\r\n');
    socket.destroy();
    return;
  }
  wss.handleUpgrade(req, socket, head, (ws) => {
    setupWSConnection(ws, req, { docName: room, gc: true });
    console.log(`room '${room}' connected: ${wss.clients.size} clients (user=${auth.userId})`);
  });
});

const port = Number(process.env.PORT ?? 1234);
server.listen(port, () => console.log(`y-websocket on :${port}`));
```

### 4) docker-compose.yml

```yaml
# demo-todo/docker-compose.yml
version: "3.9"
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: yjs
      POSTGRES_USER: yjs
      POSTGRES_DB: yjs
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports: ["5432:5432"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U yjs"]
      interval: 5s
      timeout: 3s
      retries: 10

  sync:
    build: ./server
    environment:
      DATABASE_URL: postgres://yjs:yjs@postgres:5432/yjs
      JWT_SECRET: ${JWT_SECRET:-dev-secret}
      PORT: 1234
    depends_on:
      postgres: { condition: service_healthy }
    ports: ["1234:1234"]
    restart: unless-stopped

volumes:
  pgdata:
```

```dockerfile
# server/Dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json tsconfig.json ./
RUN npm ci
COPY src ./src
RUN npx tsc

FROM node:20-alpine
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
COPY package.json .
EXPOSE 1234
CMD ["node", "dist/index.js"]
```

### 5) 데모용 토큰 발급 스크립트

```typescript
// server/scripts/mint-token.ts
import { SignJWT } from 'jose';
const secret = new TextEncoder().encode(process.env.JWT_SECRET ?? 'dev-secret');
const jwt = await new SignJWT({ rooms: ['default-room'] })
  .setProtectedHeader({ alg: 'HS256' })
  .setSubject(process.argv[2] ?? 'demo-user')
  .setExpirationTime('7d')
  .sign(secret);
console.log(jwt);
```

---

## ▶️ 실행 — 단계별 명령

```bash
# 1) 빌드 & 기동
cd demo-todo
docker compose up -d --build

# 2) 헬스 체크
curl -s http://localhost:1234/ | grep ok
docker compose logs sync --tail=20

# 3) 토큰 발급 (이후 클라이언트에서 사용)
cd server && npx tsx scripts/mint-token.ts alice
# → eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.... 출력

# 4) wscat으로 직접 접속 테스트
npx wscat -c "ws://localhost:1234/default-room?token=<위 토큰>"
# 연결되면 서버 로그에 "room 'default-room' connected: 1 clients"

# 5) PostgreSQL에 무엇이 쌓이는지 보기
docker compose exec postgres psql -U yjs -c "SELECT room, COUNT(*) FROM y_updates GROUP BY room;"
```

---

## ✅ 검증 — 무엇을 확인하는가

1. **401 동작**: `?token=` 없이 접속 → `401 Unauthorized`.
2. **권한 분리**: `mint-token.ts`가 `rooms:['default-room']`만 줬는데 `/other-room`에 접속 → 401.
3. **영속**: `docker compose restart sync` 후에도 다시 접속하면 이전 상태 그대로.
4. **압축**: 업데이트 100개 이상 → `y_snapshots`에 1행 생기고 `y_updates` 행 수가 0~99로 감소.
5. **다중 룸**: `/team-a`, `/team-b` 두 룸에 각각 접속 시 서로 영향 없음.

---

## 🔬 무엇이 일어났나

`y-websocket`의 `setupWSConnection`은 두 종류의 메시지를 처리합니다.

- **sync 메시지**: `Step 1`(state vector) → `Step 2`(diff update)의 2-way 핸드셰이크로 서로 빠진 업데이트만 교환.
- **awareness 메시지**: 다른 사용자의 커서·온라인 상태(04단계에서 다룸).

서버는 각 room에 대응하는 `Y.Doc` 인스턴스를 메모리에 유지하고, 클라이언트로부터 받은 update를 다른 모든 클라이언트에 broadcast합니다. `bindState`에서 `ydoc.on('update', ...)`을 걸어 두면 **모든 변경**이 PostgreSQL에 append-only로 기록됩니다.

압축 전략은 `maybeCompact`에서 단순화했습니다. 100개 업데이트가 쌓이면 현재 상태를 통째로 스냅샷 1행에 저장하고, 그보다 옛 update 행은 삭제합니다. 이 방식은 **load 시간이 일정**하게 유지되는 장점이 있고, 06단계에서 실측 비교합니다.

JWT 인증은 의도적으로 단순합니다. 진짜 프로덕션에선 refresh token, room 단위 권한, rate limit이 필요하지만 이 데모에선 "**누구나 접속하면 안 됨**"만 보장하면 충분합니다.

---

## 🚧 흔한 문제

- **`y-websocket/bin/utils`가 ESM에서 import 안 됨** — `"type": "module"`을 켜고 `import { setupWSConnection } from 'y-websocket/bin/utils.js'`처럼 확장자 명시 필요할 수 있음. 버전별 확인.
- **PostgreSQL 연결 거부** — `depends_on.condition: service_healthy`를 빼면 sync가 먼저 떠서 죽음.
- **업데이트가 두 번 broadcast됨** — `bindState`에서 `ydoc.on('update')`로 DB 쓰기만 하고 broadcast는 `y-websocket`이 알아서 합니다. 직접 broadcast 호출하면 무한 루프.
- **토큰 만료** — 데모 클라이언트는 토큰 갱신 로직이 없으니 7d로 길게 잡고 데모 후 재발급.

---

## 📌 핵심 정리

- 동기 서버는 본질적으로 **"update 바이트 릴레이 + append-only 로그"** 다.
- room 단위 격리 + JWT만 있어도 의미 있는 권한 모델이 된다.
- update 100개마다 snapshot → 옛 update 삭제는 **로드 시간 일정** 보장 패턴.
- `docker compose up -d --build` 한 줄로 누구나 같은 환경 재현.

---

## 🎯 다음 단계 미리보기

다음 단계에서는 클라이언트(Android, Web)에서 **Y.Doc ↔ Room 양방향 sync**를 구현합니다. 사용자가 UI에서 한 편집이 Y.Doc → 서버 → 다른 클라이언트 → Y.Doc → Room → UI로 흐르는 전체 회로를 닫고, awareness로 협업자 표시까지 만듭니다.

---

<div align="center">

**[⬅️ 이전: 로컬 동작 먼저](./02-local-first-room.md)** | **[다음: CRDT 통합 ➡️](./04-crdt-integration.md)**

</div>
