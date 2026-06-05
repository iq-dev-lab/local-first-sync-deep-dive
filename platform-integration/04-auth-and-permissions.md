# 인증과 권한 — 동기 데이터의 접근 제어

## 🎯 핵심 질문

> **클라이언트의 로컬 DB에 데이터를 캐시하는 local-first 모델에서, "이 사용자가 이 변경을 볼/쓸 권한이 있는가"를 어떻게 검증하고, 권한이 바뀌었을 때 이미 동기화된 데이터를 어떻게 안전하게 무효화하는가?**

전통적인 서버-중심 앱에선 매 요청마다 권한을 확인하면 끝이다. 그러나 local-first는 데이터가 디바이스에 영속된다. 어제는 워크스페이스 A의 멤버였지만 오늘 추방된 사용자의 로컬 DB에 남아 있는 데이터는? 한 시간 전 받은 토큰이 만료된 사이 변경된 ACL은? Sync 프로토콜 안에 이 모든 게 녹아 있어야 한다.

## 🔍 왜 이게 존재하는가

### 전통 모델의 가정

```
[클라] → GET /api/notes  →  [서버: row-level security 적용]  →  [DB: 권한 있는 행만 반환]
```

서버가 매 요청마다 권한을 평가하므로 클라이언트는 권한 데이터를 알 필요 없다.

### Local-first의 도전

```
[클라] → 한 번 sync로 받음 → [로컬 DB: 영속]
                                    ↓
                            [오프라인에서 계속 사용]
                                    ↓
        ⚡ 권한 변경이 일어났는데 클라이언트가 모름
```

문제들:
1. **revocation 지연**: 권한 회수가 다음 sync까지 적용 안 됨
2. **partial sync**: 사용자가 접근 가능한 일부만 받아야 함 (전체 sync 불가)
3. **write authorization**: 클라이언트가 보낸 op가 권한 위반일 때 거부 + 클라이언트 상태 복구
4. **데이터 잔존**: revoke 후 디바이스에 남은 캐시는?

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "JWT만 검증하면 권한도 끝"

JWT는 **인증 (identity)**이지 **인가 (authorization)**가 아니다. "이 사람이 alice다"와 "alice가 이 문서를 쓸 수 있다"는 별개다. JWT claim에 권한을 넣으면 권한 변경 시 토큰 만료까지 stale.

### 오해 2: "row-level security만 켜면 안전"

Postgres RLS는 서버 SQL 단에서 보호하지만, sync 서버가 RLS를 우회하는 service role로 접속하면 무의미. **sync 서버 코드 자체가 권한을 검증**해야 한다.

### 오해 3: "권한이 바뀌면 클라이언트가 알아서 새로고침"

알아서 새로고침할 트리거가 없으면 안 됨. 권한 변경 이벤트를 sync stream에 포함해서 클라이언트가 받자마자 로컬 캐시를 무효화하도록.

### 오해 4: "오프라인에서 만든 변경은 어차피 나중에 검증되니까 클라이언트는 권한 체크 안 해도 된다"

UX가 끔찍해진다. 사용자가 30분간 편집한 문서를 sync 시점에 "권한 없음" 거부받으면 30분 작업 손실. 클라이언트도 **로컬에서 권한 사전 평가**해 UI를 disable하는 게 옳다.

### 오해 5: "refresh token rotation은 보안용 사치"

Sync는 long-lived connection이라 토큰 유출이 치명적이다. Rotation으로 유출된 refresh token이 한 번만 쓰이게 → 두 번째 사용 감지 시 전체 세션 invalidate.

## ✨ 올바른 이해와 사용

### 1. 인증 레이어 분리

```typescript
// 1단계: 인증 (누구인가?)
async function authenticate(req): Promise<UserId | null> {
  const token = req.headers.authorization?.slice(7);  // "Bearer "
  if (!token) return null;
  try {
    const payload = await jwtVerify(token, JWKS, { issuer: 'https://auth' });
    return payload.sub as UserId;
  } catch {
    return null;
  }
}

// 2단계: 인가 (이 리소스에 무엇을 할 수 있는가?)
async function canRead(userId: UserId, docId: string): Promise<boolean> {
  const row = await db.oneOrNone(
    `SELECT 1 FROM doc_acl WHERE doc_id=$1 AND user_id=$2 AND permission IN ('read','write','admin')`,
    [docId, userId]
  );
  return !!row;
}

async function canWrite(userId: UserId, docId: string): Promise<boolean> {
  const row = await db.oneOrNone(
    `SELECT 1 FROM doc_acl WHERE doc_id=$1 AND user_id=$2 AND permission IN ('write','admin')`,
    [docId, userId]
  );
  return !!row;
}
```

### 2. Multi-tenant scoping

```sql
-- 모든 데이터 row는 tenant_id 보유
CREATE TABLE documents (
  id UUID PRIMARY KEY,
  tenant_id UUID NOT NULL,
  ...
);

CREATE INDEX docs_by_tenant ON documents(tenant_id);

-- RLS 활성화
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON documents
  USING (tenant_id = current_setting('app.tenant_id')::UUID);

-- sync 서버는 매 요청 시작에:
SET LOCAL app.tenant_id = '...';
```

### 3. Sync 프로토콜에 권한 이벤트 포함

```typescript
// 서버 → 클라이언트로 보내는 메시지 종류
type ServerMsg =
  | { type: 'op'; docId: string; op: CrdtOp }
  | { type: 'acl-changed'; docId: string; yourPermission: 'read'|'write'|'admin'|'none' }
  | { type: 'doc-deleted'; docId: string }
  | { type: 'token-expired' }
  | { type: 'tenant-switched' };  // 사용자가 다른 워크스페이스 강제 전환됨
```

```typescript
// 클라이언트 처리
switch (msg.type) {
  case 'acl-changed':
    if (msg.yourPermission === 'none') {
      await localDb.deleteDoc(msg.docId);  // 로컬 캐시 제거
      ui.notify(`'${msg.docId}' 접근 권한이 회수되었습니다.`);
    } else {
      ui.updatePermission(msg.docId, msg.yourPermission);
    }
    break;
  case 'token-expired':
    await refreshToken();  // 아래 참조
    reconnect();
    break;
}
```

### 4. 권한 위반 변경 거부

```typescript
ws.on('message', async (raw) => {
  const msg = JSON.parse(raw.toString());
  if (msg.type === 'change') {
    if (!await canWrite(userId, msg.docId)) {
      ws.send(JSON.stringify({
        type: 'op-rejected',
        clientOpId: msg.clientOpId,
        reason: 'permission_denied'
      }));
      return;  // broadcast 안 함, DB 저장 안 함
    }
    // ...
  }
});

// 클라이언트는 op-rejected 받으면 로컬에서 해당 op rollback
// CRDT라면 inverse op 적용, 또는 server snapshot으로 재초기화
```

### 5. Refresh token rotation

```typescript
// 발급
function issueTokens(userId: UserId) {
  const access = signJwt({ sub: userId }, { expiresIn: '15m' });
  const refresh = crypto.randomBytes(32).toString('base64url');
  db.query('INSERT INTO refresh_tokens (token_hash, user_id, family_id) VALUES ($1,$2,$3)',
    [hash(refresh), userId, crypto.randomUUID()]);
  return { access, refresh };
}

// 갱신
async function refresh(oldRefresh: string) {
  const row = await db.oneOrNone(
    'SELECT user_id, family_id, used FROM refresh_tokens WHERE token_hash=$1',
    [hash(oldRefresh)]
  );
  if (!row) throw new Error('unknown token');
  if (row.used) {
    // 재사용 감지 → 전체 family invalidate
    await db.query('DELETE FROM refresh_tokens WHERE family_id=$1', [row.family_id]);
    throw new Error('token reuse detected');
  }
  await db.query('UPDATE refresh_tokens SET used=true WHERE token_hash=$1', [hash(oldRefresh)]);
  const access = signJwt({ sub: row.user_id }, { expiresIn: '15m' });
  const newRefresh = crypto.randomBytes(32).toString('base64url');
  await db.query('INSERT INTO refresh_tokens (token_hash, user_id, family_id) VALUES ($1,$2,$3)',
    [hash(newRefresh), row.user_id, row.family_id]);
  return { access, refresh: newRefresh };
}
```

## 🔬 내부 동작 원리

### Document-level ACL 데이터 모델

```sql
CREATE TABLE doc_acl (
  doc_id UUID NOT NULL,
  principal_type TEXT NOT NULL CHECK (principal_type IN ('user','group','public')),
  principal_id UUID,  -- public이면 NULL
  permission TEXT NOT NULL CHECK (permission IN ('read','write','admin')),
  granted_by UUID,
  granted_at TIMESTAMPTZ DEFAULT now(),
  PRIMARY KEY (doc_id, principal_type, principal_id)
);

-- 효율적인 권한 조회
CREATE INDEX acl_by_user ON doc_acl(principal_id) WHERE principal_type = 'user';
```

권한 평가 시 사용자의 그룹 멤버십을 union으로 확장:

```sql
WITH user_principals AS (
  SELECT $userId::UUID AS principal_id, 'user' AS type
  UNION
  SELECT group_id, 'group' FROM group_members WHERE user_id = $userId
  UNION
  SELECT NULL, 'public'
)
SELECT MAX(permission_rank(permission)) AS max_perm
FROM doc_acl acl
JOIN user_principals up ON acl.principal_id IS NOT DISTINCT FROM up.principal_id
                       AND acl.principal_type = up.type
WHERE acl.doc_id = $docId;
```

### 캐시 무효화 트리거

ACL이 바뀌면 영향받는 사용자의 sync 세션에 즉시 알림:

```typescript
// admin이 alice의 권한을 회수
await db.query('DELETE FROM doc_acl WHERE doc_id=$1 AND principal_id=$2', [docId, aliceId]);
await kafka.send({
  topic: 'acl-changes',
  messages: [{
    key: aliceId,
    value: JSON.stringify({ type: 'acl-revoked', docId, userId: aliceId })
  }]
});

// 모든 sync 인스턴스가 acl-changes consume → 해당 사용자 연결에 알림 전달
```

### Sync 시작 시 ACL diff

```typescript
// 클라이언트는 마지막으로 본 ACL 버전을 보냄
{ type: 'hello', lastAclVersion: 42, docs: ['doc1', 'doc2'] }

// 서버는 그 이후 ACL 변경을 streaming
const aclEvents = await db.query(
  'SELECT * FROM acl_log WHERE version > $1 AND affected_user = $2',
  [42, userId]
);
for (const e of aclEvents) ws.send({ type: 'acl-changed', ...e });
```

## 💻 실전 실험

### 시나리오: 멤버 추방

```typescript
// admin이 워크스페이스 X에서 alice 추방
await db.tx(async (t) => {
  await t.query('DELETE FROM workspace_members WHERE workspace_id=$1 AND user_id=$2',
    [workspaceX, alice]);
  await t.query('DELETE FROM doc_acl USING documents d WHERE doc_acl.doc_id = d.id AND d.tenant_id=$1 AND doc_acl.principal_id=$2',
    [workspaceX, alice]);
  await t.query('INSERT INTO acl_log (affected_user, change, version) VALUES ($1, $2, nextval(\'acl_version\'))',
    [alice, JSON.stringify({ tenant_left: workspaceX })]);
});

// alice의 모든 활성 connection에 broadcast
await kafka.send({ topic: 'acl-changes', messages: [{
  key: alice,
  value: JSON.stringify({ type: 'tenant-revoked', tenantId: workspaceX })
}]});
```

```typescript
// alice 클라이언트
ws.on('message', async (raw) => {
  const msg = JSON.parse(raw.toString());
  if (msg.type === 'tenant-revoked') {
    await localDb.deleteTenantData(msg.tenantId);  // 로컬 DB에서 해당 tenant 모든 데이터 삭제
    ui.kickToTenantPicker();
  }
});
```

### 측정: 권한 회수 latency

End-to-end 시나리오: admin이 권한 회수 → 피해자 클라이언트가 로컬 데이터 삭제까지

- ACL 업데이트: ~10ms
- Kafka publish + consume: ~20ms
- sync 서버 fan-out: ~5ms
- 클라이언트 처리 + 로컬 삭제: ~50ms
- **총: 평균 85ms** (사용자 체감 즉시)

오프라인 클라이언트는 다음 재연결 시 ACL log diff로 복구.

## 📊 비교와 측정

| 권한 모델 | 표현력 | 성능 | 복잡도 | 적합 |
|---------|------|------|------|----|
| 단일 owner field | 매우 낮음 | O(1) | 매우 낮음 | 개인용 |
| Tenant scoping only | 낮음 | O(1) | 낮음 | B2B SaaS 기본 |
| Document ACL | 중간 | O(log n) | 중간 | 협업 도구 |
| Role-based (RBAC) | 중간 | O(1) | 중간 | 엔터프라이즈 |
| Attribute-based (ABAC) | 매우 높음 | O(n) policy eval | 매우 높음 | 금융/의료 |
| Relationship-based (Google Zanzibar) | 매우 높음 | O(log n) graph | 매우 높음 | Google 규모 |

토큰 전략:

| 전략 | 보안 | 복잡도 | 권한 변경 반영 |
|------|----|------|-------------|
| Long-lived JWT (만료 1일) | 낮음 | 매우 낮음 | 24시간 지연 |
| Short access + long refresh | 중간 | 낮음 | 15분 지연 |
| **Short + rotation** | 높음 | 중간 | 15분 + 즉시 invalidate |
| mTLS + cert rotation | 매우 높음 | 높음 | cert 갱신 주기 |

## 🤔 트레이드오프

### 로컬 캐시 vs 권한 보안

로컬 캐시는 빠른 UX의 핵심이지만, 권한 회수 시 디바이스에 남은 데이터는 잠재 누설 경로. 완화책:
- **disk encryption** (iOS Data Protection, Android EncryptedSharedPreferences)
- **세션 종료 시 sensitive 데이터 wipe** 옵션
- **enterprise MDM**으로 remote wipe

### Per-op 권한 체크의 비용

매 op마다 DB query는 비싸다. 캐싱:
- 인메모리 LRU (TTL 1분)로 hot path 가속
- ACL 변경 시 Kafka로 cache invalidate broadcast

### 권한 모델의 과설계

작은 팀의 도구에 Zanzibar 수준 ABAC를 도입하면 6개월 늦게 출시한다. 시작은 단순 (tenant + owner), 필요해지면 단계적으로 ACL → role → 정책 엔진.

### Refresh token UX

15분마다 토큰 갱신 → 모바일에서 백그라운드 wake 비용. 갱신 실패 시 사용자에게 재로그인 요구. 너무 자주면 짜증, 너무 가끔이면 보안 약화.

## 📌 핵심 정리

- **인증과 인가는 분리**한다. JWT는 identity, ACL/RLS는 permission.
- Tenant scoping을 기본으로 깔고, 필요 시 document-level ACL을 위에 얹는다.
- Sync 프로토콜에 **권한 변경 이벤트**를 포함해 클라이언트 캐시를 즉시 무효화.
- 권한 위반 변경은 서버에서 **거부 + 클라이언트에게 rollback 지시**.
- Refresh token rotation으로 유출 토큰의 영향을 제한.
- 로컬 캐시는 disk encryption + 권한 회수 시 wipe 정책으로 보호.

## 🤔 생각해볼 문제

**Q1.** 사용자가 워크스페이스에서 추방된 직후, 디바이스가 오프라인이라 알림을 못 받았다. 30분 후 온라인 복귀 전에 그 데이터를 누가 조회하면?

> 💡 **해설**
> 위협 모델에 따라 다르다. **본인이 디바이스를 가지고 있다면** 어차피 캐시 데이터를 보는 게 가능했던 시점에 본 것과 같다 (sync는 권한 회수만 늦췄지 historical leak를 만들지 않음). 그러나 **공유 디바이스, 손상된 디바이스, 강제 logout 요구** 시나리오에선 더 강한 대응이 필요하다. 옵션: ① disk encryption + 로그아웃 시 키 폐기, ② 데이터별 sensitivity 등급으로 critical은 항상 online-only, ③ MDM으로 remote wipe. Local-first의 본질적 트레이드오프이며 "오프라인 가용성"과 "즉시 revocation"은 양립 불가다.

**Q2.** 두 명이 같은 문서를 동시 편집하는 중 한 명의 write 권한이 read로 강등되었다. 진행 중인 변경은 어떻게 처리?

> 💡 **해설**
> 서버가 새 ACL을 받자마자 그 사용자의 후속 op는 reject한다. 이미 영속된 op는 그대로 둔다 (rollback하면 다른 사용자가 본 상태와 어긋남). 클라이언트엔 `acl-changed` 메시지로 권한 변경 알림 + 보낸 op가 reject되면 `op-rejected` 메시지로 통보. UI는 즉시 read-only로 전환. 클라이언트에 아직 미전송된 outbox의 op는 squash 또는 폐기 (사용자에게 알림 후). 보장 못 하는 것은 "권한 회수 시점에 클라이언트가 이미 전송한 op"의 가시성 — 이미 broadcast된 변경은 되돌릴 수 없다.

**Q3.** Refresh token rotation에서 "이전 토큰 재사용 감지 시 family 전체 invalidate"는 정상 사용자의 네트워크 재시도와 어떻게 구별?

> 💡 **해설**
> 정상 클라이언트가 refresh 요청을 보냈는데 응답을 못 받고 재시도하면 같은 refresh token을 두 번 쓰게 된다. 순진한 구현은 정상 사용자를 logout 시킨다. 해결책: ① 서버가 idempotency key를 받아 같은 요청은 같은 응답 반환 (refresh response를 짧은 TTL로 캐시), ② grace window (예: 같은 토큰의 두 번째 사용이 10초 내면 첫 응답 재전송), ③ 클라이언트가 응답을 받아 새 토큰을 영속한 시점을 ACK로 알리고 그 전엔 old token도 유효. 트레이드오프: grace를 길게 잡을수록 보안 약화. 보통 5~10초 grace + idempotency key 조합.

---

<div align="center">

**[⬅️ 이전: 백엔드 — 동기 서버](./03-backend-sync-server.md)** | **[다음: 기존 동기 솔루션 ➡️](./05-existing-sync-solutions.md)**

</div>
