<div align="center">

# 🔄 Local-first & Sync (CRDT) Deep Dive

**"오프라인에서도 즉각 반응하고, 재연결 시 충돌 없이 수렴하는 앱을 어떻게 만드는가"**

<br/>

> *"서버 요청-응답으로 앱을 만드는 것과, 로컬 우선 + 최종 수렴으로 오프라인에서도 즉각 반응하는 앱을 만드는 것은 다르다"*

로컬 DB(SQLite/Room) 내부부터 동기화 엔진, CRDT 충돌 해결까지
**왜 이렇게 설계됐는가** 라는 질문으로 Local-first 아키텍처의 내부를 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![SQLite](https://img.shields.io/badge/SQLite-3.x-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org)
[![Yjs](https://img.shields.io/badge/Yjs-CRDT-FF6F00?style=flat-square)](https://docs.yjs.dev)
[![Automerge](https://img.shields.io/badge/Automerge-CRDT-6E5BFF?style=flat-square)](https://automerge.org)
[![Docs](https://img.shields.io/badge/Docs-37개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

Local-first 자료는 늘어났습니다. 하지만 대부분은 **"라이브러리를 어떻게 쓰나"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "오프라인은 캐시로 해결하세요" | 로컬을 *진실의 원천*으로 두고 네트워크는 수렴 수단으로 뒤집는 아키텍처 전환, 캐시 모델이 무너지는 정확한 시나리오 |
| "충돌은 마지막 쓰기 승(LWW)으로 처리하세요" | LWW가 동시 편집에서 *데이터를 잃는* 실제 케이스를 두 클라이언트 시뮬로 재현, CRDT가 보존하는 것 |
| "Room을 쓰면 됩니다" | SQLite의 페이지·B-Tree·WAL, Room의 컴파일타임 검증·Flow 반응형 쿼리가 *왜* 그렇게 설계됐는지 |
| "CRDT는 자료구조예요" | 교환·결합·멱등의 수렴 조건을 두 복제본에 다른 순서로 연산해 *코드로* 검증, OR-Set·PN-Counter·텍스트 CRDT 직접 구현 |
| "Yjs/Automerge 쓰면 됩니다" | tombstone 누적·메타데이터 비용·GC 압축의 현실, 라이브러리 선택 기준과 한계 |
| 이론 나열 | docker 동기 서버 + 다기기 시뮬레이션 + CRDT 수렴 단위 테스트로 **눈으로 확인** |

> **선행 학습 권장**: [Distributed Systems Theory Deep Dive](https://github.com/dev-book-lab/distributed-systems-theory-deep-dive) — CRDT·일관성·벡터시계의 이론이 이 레포의 *제품*이 됩니다. [Database Internals Deep Dive](https://github.com/dev-book-lab/database-internals) — 저장·트랜잭션·MVCC의 토대. [Realtime Client Networking Deep Dive](https://github.com/dev-book-lab/realtime-client-networking-deep-dive) — 변경 전송의 실시간 채널.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Philosophy](https://img.shields.io/badge/🔹_Ch1-Local--first_철학-0EA5E9?style=for-the-badge)](./local-first-philosophy/01-problem-statement.md)
[![Storage](https://img.shields.io/badge/🔹_Ch2-로컬_저장_엔진-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](./local-storage-engine/01-sqlite-internals.md)
[![Sync](https://img.shields.io/badge/🔹_Ch3-동기화_엔진_기초-22C55E?style=for-the-badge)](./sync-engine-basics/01-sync-models.md)
[![Conflict](https://img.shields.io/badge/🔹_Ch4-충돌과_해결_전략-DC2626?style=for-the-badge)](./conflict-and-resolution/01-why-conflicts.md)
[![CRDT](https://img.shields.io/badge/🔹_Ch5-CRDT_실전-FF6F00?style=for-the-badge)](./crdt-in-practice/01-crdt-review.md)
[![Platform](https://img.shields.io/badge/🔹_Ch6-플랫폼_통합-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](./platform-integration/01-android-room-sync.md)
[![Ops](https://img.shields.io/badge/🔹_Ch7-운영과_측정-475569?style=for-the-badge)](./operations-and-measurement/01-sync-debugging.md)
[![Demo](https://img.shields.io/badge/🛠_Demo-오프라인_협업_할일_앱-181717?style=for-the-badge&logo=github&logoColor=white)](./demo/README.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: Local-first 철학

> **핵심 질문:** "로컬 우선"은 슬로건이 아니라 아키텍처다 — 무엇이 어떻게 뒤집히는가?

<details>
<summary><b>문제 정의, 7원칙, 진실의 원천 이동, 적합성 판단, 아키텍처 개요 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 문제 정의 — 서버 왕복의 비용](./local-first-philosophy/01-problem-statement.md) | 매 동작마다 서버 요청 → 로딩 스피너 → 응답 대기의 누적 지연, 오프라인 무력화, "캐시"로는 해결되지 않는 본질적 사용자 경험 격차 |
| [02. Local-first 7원칙](./local-first-philosophy/02-seven-ideals.md) | Ink & Switch의 7원칙(즉각성·다기기·네트워크 비의존·협업·장기 보존·프라이버시·소유권), 각 원칙이 *어떤 기술 결정*을 요구하는지 |
| [03. 진실의 원천 이동](./local-first-philosophy/03-source-of-truth-shift.md) | 서버 권위 모델 → 로컬 권위 + 수렴 모델, REST 멘탈 모델이 깨지는 순간, "서버는 동기화 채널일 뿐"이라는 관점 전환 |
| [04. 적합과 부적합](./local-first-philosophy/04-fit-and-misfit.md) | 노트·할일·메신저는 local-first에 맞다, 은행 잔고·재고·예약은 권위 있는 단일 서버가 필요하다 — 판단 기준 |
| [05. 3층 아키텍처 개요](./local-first-philosophy/05-three-layer-architecture.md) | 로컬 DB + 동기화 엔진 + 충돌 해결 3층 구조, 각 층의 책임 경계, 이 레포 전체의 지도 |

</details>

<br/>

### 🔹 Chapter 2: 로컬 저장 엔진

> **핵심 질문:** 모바일·웹 클라이언트에서 SQLite는 어떻게 *진실의 원천* 역할을 하는가?

<details>
<summary><b>SQLite 내부, Room, 트랜잭션, 반응형 쿼리, 인덱스, 마이그레이션 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. SQLite 내부 — 페이지·B-Tree·WAL](./local-storage-engine/01-sqlite-internals.md) | 단일 파일 DB가 어떻게 트랜잭션·동시성·내구성을 보장하는가, 페이지 캐시·B-Tree 인덱스·WAL 모드의 역할(database-internals 연결) |
| [02. Room — SQLite의 안드로이드 추상화](./local-storage-engine/02-room-overview.md) | 엔티티·DAO·Database 컴포넌트의 컴파일타임 검증, 어노테이션 프로세서가 생성하는 코드, raw SQLite 대비 안전성과 비용 |
| [03. 트랜잭션과 동시성](./local-storage-engine/03-transactions-and-concurrency.md) | ACID 보장, WAL 모드의 reader-writer 동시성, 안드로이드 메인 스레드 호출이 만드는 ANR, suspend 함수와 코루틴 통합 |
| [04. Flow로 반응형 쿼리](./local-storage-engine/04-reactive-queries-with-flow.md) | DAO가 `Flow<List<Entity>>`를 반환하면 DB 변경 시 자동으로 emit되는 메커니즘, invalidation tracker가 *어느 테이블*이 바뀌었는지 추적(kotlin 연결) |
| [05. 인덱스와 모바일 성능](./local-storage-engine/05-indexes-and-mobile-perf.md) | 인덱스 없는 LIKE의 풀스캔 비용, 복합 인덱스·커버링 인덱스, EXPLAIN QUERY PLAN으로 실행 계획 읽기, 모바일 디스크 I/O의 현실 |
| [06. 마이그레이션 — 스키마 진화](./local-storage-engine/06-migrations.md) | 버전 증가·`Migration` 객체·`MIGRATION_1_2` 작성, 자동 마이그레이션의 한계, 데이터 보존을 위한 단계적 마이그레이션 패턴 |

</details>

<br/>

### 🔹 Chapter 3: 동기화 엔진 기초

> **핵심 질문:** 로컬과 서버 사이를 무엇이 어떻게 오가야 *수렴*하는가?

<details>
<summary><b>push/pull 모델, 변경 추적, 멱등성, 인과 순서, 전송, 부분 동기화 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 동기화 모델 — push vs pull, 변경 로그](./sync-engine-basics/01-sync-models.md) | "마지막 동기 시점부터 무엇이 변했나"를 양방향으로 교환하는 구조, change log·sequence number·cursor 기반 동기화 패턴 비교 |
| [02. 변경 추적과 tombstone](./sync-engine-basics/02-change-tracking-and-tombstones.md) | INSERT/UPDATE는 쉽다, DELETE를 잃지 않고 추적하는 tombstone 패턴, 물리 삭제 vs 논리 삭제의 트레이드오프 |
| [03. 멱등성 — 두 번 적용해도 안전하게](./sync-engine-basics/03-idempotency.md) | 네트워크 재시도가 같은 변경을 두 번 보내도 데이터가 망가지지 않는 설계, operation id·dedup table·UPSERT 기반 멱등성(distributed 연결) |
| [04. 순서와 인과 — 벡터·논리 시계](./sync-engine-basics/04-order-and-causality.md) | "다른 기기의 변경이 어느 변경 *다음*에 일어났는가"를 추적, Lamport timestamp·vector clock의 실전 적용(distributed 연결) |
| [05. 전송 계층 — 배치·델타·실시간](./sync-engine-basics/05-transport-batch-delta-realtime.md) | 변경을 모아 보낼 때의 배치 크기, 델타 압축, WebSocket 실시간 푸시 vs 주기 폴링의 선택(realtime-networking 연결) |
| [06. 부분 동기화 — 구독 범위](./sync-engine-basics/06-partial-sync-and-scope.md) | 전체 데이터셋이 거대할 때 *내가 보는 부분만* 동기화하는 패턴, 페이지네이션·subscription scope·tenant 분리 |

</details>

<br/>

### 🔹 Chapter 4: 충돌과 해결 전략

> **핵심 질문:** 동시 편집은 *반드시* 일어난다 — 어떤 전략이 어떤 데이터에 맞는가?

<details>
<summary><b>충돌의 원인, LWW의 위험, 수동 병합, 의미 기반 병합, 전략 선택 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 충돌이 생기는 이유](./conflict-and-resolution/01-why-conflicts.md) | 다기기 동시 편집·오프라인 분기·네트워크 분할 후 재연결, 충돌을 "버그가 아닌 시스템의 정상 상태"로 받아들이는 관점 |
| [02. 단순 전략 — LWW와 그 위험](./conflict-and-resolution/02-lww-and-its-dangers.md) | "마지막 쓰기 승"의 단순함, 그러나 동시 편집 시 *한쪽 편집이 통째로 사라지는* 시나리오를 두 클라이언트 시뮬로 재현 |
| [03. 수동 병합 — 사용자에게 충돌 제시](./conflict-and-resolution/03-manual-merge.md) | git/문서 편집기처럼 충돌을 UI로 보여주는 패턴, 적합한 데이터(긴 텍스트·이미지)와 부적합한 데이터(카운터·플래그)의 구분 |
| [04. 의미 기반 병합 — 도메인 규칙](./conflict-and-resolution/04-semantic-merge.md) | 필드별 병합 규칙(예: 우선순위는 max, 상태는 LWW, 댓글은 합집합), 도메인 지식으로 LWW의 손실을 우회하는 패턴 |
| [05. 전략 선택 — 데이터 성격별 가이드](./conflict-and-resolution/05-strategy-selection.md) | 카운터·텍스트·집합·순서 리스트·중첩 구조 — 각 데이터 타입에 *왜* 특정 CRDT가 적합한지 결정 트리 |

</details>

<br/>

### 🔹 Chapter 5: CRDT 실전

> **핵심 질문:** 분산 이론의 CRDT가 어떻게 *동작하는 앱*이 되는가?

<details>
<summary><b>수렴 조건, 기본 CRDT 구현, 텍스트 CRDT, 리스트·맵, 메타데이터 비용, 라이브러리 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. CRDT 복습 — 수렴 조건의 의미](./crdt-in-practice/01-crdt-review.md) | 교환·결합·멱등이 *왜* 수렴을 보장하는지, 두 복제본에 다른 순서로 연산을 적용해 결과가 같음을 코드로 검증(distributed 연결) |
| [02. 기본 CRDT 직접 구현 — PN-Counter·OR-Set·LWW-Register](./crdt-in-practice/02-basic-crdt-implementation.md) | 카운터의 증감 분리, OR-Set의 태그 기반 추가/삭제 추적("동시 추가+삭제 시 추가가 이김"의 *왜*), LWW-Register의 한계 |
| [03. 텍스트 CRDT — 문자 단위 협업 편집](./crdt-in-practice/03-text-crdt.md) | RGA·Yjs·Automerge의 텍스트 자료구조, 문자마다 부여되는 고유 id, 동시 삽입 시 *둘 다 보존*되는 메커니즘 |
| [04. 리스트와 맵 CRDT — 순서와 중첩](./crdt-in-practice/04-list-and-map-crdt.md) | 순서 있는 리스트의 동시 삽입(fractional indexing·tree-based), 중첩 맵의 부분 업데이트, JSON CRDT의 구조 |
| [05. 메타데이터 비용 — tombstone 누적과 GC](./crdt-in-practice/05-metadata-cost-and-gc.md) | CRDT가 보존하는 메타데이터가 데이터 본체보다 커지는 시나리오, tombstone 압축·causal stability 기반 GC, 실측 저장 비교 |
| [06. 라이브러리 비교 — Yjs vs Automerge](./crdt-in-practice/06-libraries-yjs-automerge.md) | 두 라이브러리의 자료구조 선택, 직렬화 포맷, awareness 프로토콜, 어느 워크로드에 어느 쪽이 유리한지 |

</details>

<br/>

### 🔹 Chapter 6: 플랫폼 통합

> **핵심 질문:** 같은 동기화 로직이 안드로이드·웹·서버에서 *어떻게* 같은 모양으로 동작하는가?

<details>
<summary><b>안드로이드, 웹/멀티플랫폼, 백엔드, 인증·권한, 기존 솔루션 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 안드로이드 — Room + WorkManager + 동기화](./platform-integration/01-android-room-sync.md) | Room 변경을 큐에 적재 → WorkManager로 백그라운드 동기, 네트워크 제약(network constraint)·배터리 정책·재시도 백오프 통합 |
| [02. 웹과 멀티플랫폼 — IndexedDB·SQLite WASM](./platform-integration/02-web-and-multiplatform.md) | 브라우저에서 IndexedDB와 SQLite WASM의 트레이드오프, Kotlin Multiplatform / TypeScript로 *같은 동기 로직 공유*하는 패턴 |
| [03. 백엔드 — 동기 서버와 브로드캐스트](./platform-integration/03-backend-sync-server.md) | 변경 수신·검증·브로드캐스트하는 서버 구조, WebSocket 채널·Kafka로 다중 인스턴스 확장(realtime-networking·kafka 연결) |
| [04. 인증과 권한 — 동기 데이터의 접근 제어](./platform-integration/04-auth-and-permissions.md) | "이 사용자가 이 변경을 볼 권한이 있는가"를 동기 채널 위에서 검증, row-level security·tenant scoping·토큰 갱신 |
| [05. 기존 동기 솔루션 — PowerSync·ElectricSQL·Replicache](./platform-integration/05-existing-sync-solutions.md) | 각 솔루션의 동기화 모델·CRDT 채택 여부·서버 의존도 비교, 직접 구현 vs 채택의 의사결정 프레임 |

</details>

<br/>

### 🔹 Chapter 7: 운영과 측정

> **핵심 질문:** 동기화 시스템은 *어디서* 깨지며, *무엇을* 측정해야 하는가?

<details>
<summary><b>동기 디버깅, 성능, 데이터 무결성, 종합 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 동기 디버깅 — 충돌·수렴 실패 추적](./operations-and-measurement/01-sync-debugging.md) | "왜 두 기기 상태가 다른가"를 추적하는 도구, 변경 로그 덤프·causal graph 시각화·복제본 diff 도구 |
| [02. 성능 — 지연·배터리·저장](./operations-and-measurement/02-performance-latency-battery-storage.md) | 동기 라운드트립 지연, 배터리 소모(폴링 vs 푸시), 저장 증가율(tombstone·CRDT 메타데이터), 모바일 제약에서의 트레이드오프 |
| [03. 데이터 무결성 — 분할 후 수렴 검증](./operations-and-measurement/03-data-integrity-and-partition-tests.md) | 네트워크 분할 시뮬레이션으로 양쪽이 *반드시* 같은 상태로 수렴하는지 단위 테스트, property-based test로 어떤 순서·중복에도 수렴 검증(distributed 연결) |
| [04. 종합 — 오프라인 협업 할일 앱 끝까지](./operations-and-measurement/04-end-to-end-collab-todo-app.md) | Room + CRDT(OR-Set·LWW) + 동기 서버로 오프라인 협업 할일 앱을 처음부터 끝까지 구축, 다기기 시뮬레이션으로 수렴 확인 |

</details>

<br/>

### 🛠️ Demo — 오프라인 협업 할일 앱

> **핵심 질문:** 진짜로 이해했다면, 오프라인에서도 즉시 동작하고 재연결 시 충돌 없이 수렴하는 앱을 *직접* 만들 수 있어야 한다.

<details>
<summary><b>Room + Yjs + WebSocket 동기 서버로 끝까지 구현</b></summary>

<br/>

| 단계 | 다루는 내용 |
|------|------------|
| [01. 데이터 모델 설계](./demo/01-data-model.md) | 할일 엔티티의 CRDT 타입 선택(텍스트는 Y.Text, 완료 상태는 LWW, 라벨은 OR-Set), Room 엔티티와 CRDT 문서의 매핑 |
| [02. 로컬 동작 먼저 — Room 우선](./demo/02-local-first-room.md) | 네트워크 없이 Room만으로 추가/수정/삭제, Flow 반응형 UI 갱신, 0ms 체감 응답 확인 |
| [03. 동기 서버 — WebSocket 브로드캐스트](./demo/03-sync-server.md) | 변경 수신 → 다른 클라이언트로 푸시하는 서버 구현, 인증·룸(room) 단위 분리 |
| [04. CRDT 통합 — Yjs 문서를 Room과 연결](./demo/04-crdt-integration.md) | Y.Doc 업데이트를 Room 트랜잭션 안에서 처리, awareness로 다른 사용자의 커서·온라인 상태 표시 |
| [05. 오프라인 시뮬레이션과 수렴 검증](./demo/05-offline-simulation.md) | 두 에뮬레이터의 네트워크를 끊고 각자 편집 → 재연결 → 양쪽 모두 같은 상태로 수렴함을 *눈으로* 확인 |
| [06. 메타데이터·성능 측정](./demo/06-metadata-and-performance.md) | tombstone 증가 관찰, GC 전후 저장 비교, 배터리·동기 지연 측정 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "오프라인 지원만 빠르게 추가하고 싶다" — 캐시 모델 탈출 (2주)</b></summary>

<br/>

**Week 1 — Local-first 멘탈 모델 + 로컬 저장**
```
Ch1-01  문제 정의 — 서버 왕복의 비용
Ch1-03  진실의 원천 이동
Ch1-05  3층 아키텍처 개요
Ch2-02  Room — SQLite의 안드로이드 추상화
Ch2-04  Flow로 반응형 쿼리
```

**Week 2 — 동기화 기본기**
```
Ch3-01  동기화 모델 — push vs pull
Ch3-02  변경 추적과 tombstone
Ch3-03  멱등성 — 두 번 적용해도 안전하게
Ch4-02  단순 전략 — LWW와 그 위험
Ch4-05  전략 선택 — 데이터 성격별 가이드
```

</details>

<details>
<summary><b>🔵 Local-first 아키텍처를 원리로 이해하고 싶은 개발자 (6주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — Local-first 철학
Week 2  Chapter 2 전체 — 로컬 저장 엔진
Week 3  Chapter 3 전체 — 동기화 엔진 기초
Week 4  Chapter 4 전체 — 충돌과 해결 전략
Week 5  Chapter 5 전체 — CRDT 실전 + Demo 01~03
Week 6  Chapter 6 + Chapter 7 — 플랫폼 통합 · 운영 + Demo 04~06
```

</details>

<details>
<summary><b>🔴 CRDT가 *어떻게* 동작하는지 직접 구현하며 이해하고 싶은 개발자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (수렴 단위 테스트로 검증하며 진행)

Step 1  Ch1-03  진실의 원천 이동 — 멘탈 모델
Step 2  Ch4-01  충돌이 생기는 이유
Step 3  Ch4-02  LWW와 그 위험 — 손실 시나리오 직접 재현
Step 4  Ch5-01  CRDT 복습 — 수렴 조건 코드 검증
Step 5  Ch5-02  PN-Counter·OR-Set·LWW-Register 직접 구현
Step 6  Ch5-03  텍스트 CRDT — 협업 편집 메커니즘
Step 7  Ch5-05  메타데이터 비용과 GC
Step 8  Demo 04~05  Yjs 통합 + 오프라인 시뮬레이션

각 문서의 "💻 실전 실험" 섹션에서 두 복제본의 수렴을 단위 테스트로 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 설계 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — 많은 개발자가 틀리는 방식 |
| ✨ **올바른 이해와 사용** | After — 원리를 알고 난 후의 올바른 접근 |
| 🔬 **내부 동작 원리** | 동기 알고리즘·CRDT 수렴 증명·자료구조 추적 + 다이어그램 |
| 💻 **실전 실험** | 다기기 시뮬레이션 + 오프라인 분할 + CRDT 수렴 단위 테스트 |
| 📊 **비교와 측정** | 동기 전략별 충돌·지연·저장 비교, before/after 데이터 |
| 🤔 **트레이드오프** | 이 설계의 장단점, 언제 다른 방법을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔬 검증 환경

> docker 동기 서버 + 안드로이드/브라우저 클라이언트. **CRDT 수렴은 단위 테스트로 코드 검증**합니다.

```yaml
# docker-compose.yml — 동기 서버 + DB
services:
  sync-server:
    build: ./sync-server          # 변경 수신·브로드캐스트(WebSocket)
    ports: ["8080:8080"]
  postgres:
    image: postgres:16            # 서버측 영속
    ports: ["5432:5432"]
```

```bash
# 검증 방법
# 1) 오프라인 시뮬: 두 클라이언트(에뮬2개 / 브라우저 탭2개)
#    네트워크 끊기 → 각자 편집 → 재연결 → 수렴 확인
# 2) CRDT 수렴 단위 테스트:
#    두 복제본에 다른 순서로 연산 적용 → 결과 동일(수렴) 검증
#    assert(replicaA.value == replicaB.value)
# 3) LWW 위험 재현: 동시 편집 → 한쪽 유실 관찰 (그 후 CRDT로 고침)
# 4) Room 반응형 쿼리: Flow로 DB 변경 → UI 자동 갱신 확인
# 5) tombstone 증가 관찰 → GC 압축 전후 저장 비교
# 6) Yjs / Automerge 데모로 텍스트 협업 수렴 시각화
```

```bash
# Demo 트랙 — 레포의 핵심 산출물
cd demo
docker compose up -d              # 동기 서버 기동
./gradlew :android:installDebug   # 안드로이드 클라이언트 두 개 에뮬에 설치
cd web && npm run dev             # 웹 클라이언트도 함께 (선택)

# 단계별로 누적 구현:
# 01 → 데이터 모델 + CRDT 타입 매핑
# 02 → Room만으로 0ms 체감 로컬 동작
# 03 → 동기 서버 추가 + WebSocket 브로드캐스트
# 04 → Yjs 통합으로 다기기 자동 수렴
# 05 → 오프라인 시뮬레이션 + 수렴 검증
# 06 → tombstone·메타데이터·배터리 실측
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  distributed-systems-theory-deep-dive  → CRDT·일관성·벡터시계의 이론적 토대
  database-internals                    → SQLite·트랜잭션·MVCC의 토대
  realtime-client-networking-deep-dive  → WebSocket·실시간 채널

🤝 시너지
  android-architecture-deep-dive        → 데이터 레이어·Repository 패턴
  kotlin-deep-dive                      → Flow·코루틴 기반 반응형 쿼리
  web-apis-deep-dive                    → IndexedDB·Service Worker
  kafka-deep-dive                       → 서버측 변경 브로드캐스트 백본

🧬 수렴
  distributed-systems-theory 의 CRDT 가 여기서 *제품* 이 된다
  모바일 + 웹 클라이언트가 같은 동기 로직을 공유
  분산 이론 → 손에 잡히는 오프라인 협업 앱
```

---

## 🙏 Reference

- [Local-first software — Ink & Switch](https://www.inkandswitch.com/local-first/)
- [Automerge — Martin Kleppmann](https://automerge.org/)
- [Yjs 공식 문서](https://docs.yjs.dev/)
- [Room 공식 문서 — Android Developers](https://developer.android.com/training/data-storage/room)
- [SQLite Internals — Architecture of SQLite](https://www.sqlite.org/arch.html)
- [PowerSync · ElectricSQL · Replicache 문서](https://www.powersync.com/)
- [A Comprehensive Study of CRDTs — Shapiro et al.](https://hal.inria.fr/inria-00555588/document)
- [CRDTs: The Hard Parts — Martin Kleppmann](https://www.youtube.com/watch?v=x7drE24geUw)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"서버 요청-응답으로 앱을 만드는 것과, 로컬 우선 + 최종 수렴으로 오프라인에서도 즉각 반응하는 앱을 만드는 것은 다르다"**

</div>
