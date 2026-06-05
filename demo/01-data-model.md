# 01. 데이터 모델 설계 — CRDT 타입 매핑

---

## 🎯 이 단계에서 얻는 것

- 할일(Todo) 엔티티의 각 필드를 **어떤 CRDT 타입으로 표현해야 안전한가**에 대한 결정 기준.
- Room `@Entity`와 Yjs `Y.Doc` 양쪽에서 동시에 의미가 통하는 스키마 정의.
- 분산 환경에서 충돌 없이 동작하는 **ID 전략(UUID v7)** 선택과 그 근거.
- 이후 모든 단계의 토대가 되는 디렉토리/패키지 구조 확정.

---

## 🔧 사전 준비

이 단계는 **첫 단계**라 의존성이 최소입니다.

- JDK 17, Android Studio Hedgehog 이상, Node.js 20+.
- `git clone https://github.com/example/demo-todo && cd demo-todo`로 빈 스켈레톤만 받아 둡니다.
- Android 모듈에 Room/Compose, Web 모듈에 React/Vite가 이미 set up되어 있다고 가정합니다 (책의 `init` 스크립트가 처리).

추가 의존성:

```kotlin
// android/app/build.gradle.kts
dependencies {
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    ksp("androidx.room:room-compiler:2.6.1")
    implementation("com.benasher44:uuid:0.8.4")          // UUID v7 보조
    implementation("io.github.crdt:y-crdt-android:0.20") // Yjs Kotlin 바인딩
}
```

```json
// web/package.json (발췌)
{
  "dependencies": {
    "yjs": "^13.6.10",
    "y-indexeddb": "^9.0.12",
    "uuidv7": "^1.0.2"
  }
}
```

---

## 📝 구현 — 코드

### 1) 필드별 CRDT 타입 결정

| 필드 | 의미 | CRDT 타입 | 근거 |
|---|---|---|---|
| `id` | 전역 식별자 | `String` (UUID v7) | 분산 환경에서 충돌 불가능한 키. v7은 시간 순서 유지로 인덱스 친화. |
| `title` | 할일 제목 | `Y.Text` | 동시 편집 시 문자 단위 머지가 필요. LWW 단순 문자열은 한쪽 입력 손실. |
| `completed` | 완료 여부 | LWW-Register (`Y.Map.set("completed", Boolean)`) | "마지막 클릭이 이긴다"가 자연스러움. 토글이라 충돌 의미가 모호하지 않음. |
| `labels` | 라벨 집합 | OR-Set 흉내: `Y.Map<String, Boolean>` | 동시에 다른 라벨 추가 시 둘 다 보존. 삭제도 안전. |
| `createdAt` | 생성 시각 | `Long` (불변) | 생성 후 변하지 않으므로 충돌 없음. |
| `updatedAt` | 마지막 변경 시각 | LWW (`Y.Map.set("updatedAt", Long)`) | 표시용. 신뢰할 수 있는 진실은 Y.Doc 자체. |

### 2) Room Entity

```kotlin
// android/app/src/main/java/com/example/todo/data/TodoEntity.kt
package com.example.todo.data

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "todos")
data class TodoEntity(
    @PrimaryKey val id: String,           // UUID v7
    val title: String,                    // Y.Text를 평탄화한 현재 문자열
    val completed: Boolean,
    val labels: String,                   // JSON 배열 직렬화 (UI 편의용)
    val createdAt: Long,
    val updatedAt: Long,
    val ydocSnapshot: ByteArray,          // Y.encodeStateAsUpdate(doc) 결과
)
```

> `ydocSnapshot`이 **진실의 원천**입니다. 다른 컬럼들은 UI가 빨리 쿼리하기 위한 캐시일 뿐입니다.

### 3) Y.Doc 스키마

```typescript
// web/src/store/ydoc.ts
import * as Y from 'yjs';
import { uuidv7 } from 'uuidv7';

export type TodoView = {
  id: string;
  title: string;
  completed: boolean;
  labels: string[];
  createdAt: number;
  updatedAt: number;
};

export const ydoc = new Y.Doc();

// 모든 할일은 ymap의 키 = todoId
export const ytodos: Y.Map<Y.Map<unknown>> = ydoc.getMap('todos');

export function createTodo(title: string): string {
  const id = uuidv7();
  ydoc.transact(() => {
    const t = new Y.Map();
    const yTitle = new Y.Text();
    yTitle.insert(0, title);
    t.set('title', yTitle);
    t.set('completed', false);
    t.set('labels', new Y.Map<boolean>()); // OR-Set 흉내
    t.set('createdAt', Date.now());
    t.set('updatedAt', Date.now());
    ytodos.set(id, t);
  });
  return id;
}

export function toView(id: string, t: Y.Map<unknown>): TodoView {
  const labelsMap = t.get('labels') as Y.Map<boolean>;
  return {
    id,
    title: (t.get('title') as Y.Text).toString(),
    completed: t.get('completed') as boolean,
    labels: Array.from(labelsMap.keys()),
    createdAt: t.get('createdAt') as number,
    updatedAt: t.get('updatedAt') as number,
  };
}
```

### 4) Android에서 동일 스키마

```kotlin
// android/app/src/main/java/com/example/todo/data/YDocSchema.kt
package com.example.todo.data

import io.github.crdt.YDoc
import io.github.crdt.YMap
import io.github.crdt.YText

object Schema {
    fun createTodo(doc: YDoc, id: String, title: String) {
        doc.transact { txn ->
            val todos = doc.getMap("todos")
            val t = YMap()
            val yTitle = YText().apply { insert(txn, 0, title) }
            t.set(txn, "title", yTitle)
            t.set(txn, "completed", false)
            t.set(txn, "labels", YMap())
            t.set(txn, "createdAt", System.currentTimeMillis())
            t.set(txn, "updatedAt", System.currentTimeMillis())
            todos.set(txn, id, t)
        }
    }
}
```

### 5) ID 전략 — 왜 UUID v7인가

```kotlin
// android/app/src/main/java/com/example/todo/util/Ids.kt
import com.benasher44.uuid.uuid4   // v7 헬퍼가 없는 경우 fallback
fun newTodoId(): String = Uuidv7.generate()
```

- **충돌 확률**: 2^62 정도의 분기, 단말 1만 대가 평생 생성해도 충돌 사실상 0.
- **시간 정렬**: 상위 48bit가 ms 타임스탬프 → DB 인덱스가 단조 증가, B-tree fragmentation 회피.
- **디버깅**: 로그에서 "이 항목이 언제 생성된 줄"을 ID만 봐도 추정 가능.

---

## ▶️ 실행 — 단계별 명령

```bash
# 1) Android 컴파일 확인 (실행은 02 단계에서)
cd android && ./gradlew :app:compileDebugKotlin

# 2) Web 타입체크
cd ../web && npx tsc --noEmit

# 3) 스키마 호환성 sanity 테스트
cd ../web && npx vitest run src/store/ydoc.test.ts
```

`ydoc.test.ts`는 다음을 검증합니다.

```typescript
// web/src/store/ydoc.test.ts
import { describe, it, expect } from 'vitest';
import * as Y from 'yjs';
import { ydoc, createTodo, toView, ytodos } from './ydoc';

describe('schema', () => {
  it('Y.Text 동시 삽입이 머지된다', () => {
    const id = createTodo('우유');
    const remote = new Y.Doc();
    Y.applyUpdate(remote, Y.encodeStateAsUpdate(ydoc));
    const rTitle = (remote.getMap('todos').get(id) as Y.Map<unknown>).get('title') as Y.Text;
    rTitle.insert(2, ' 사기');
    (ytodos.get(id)!.get('title') as Y.Text).insert(0, '신선한 ');
    // 양방향 머지
    Y.applyUpdate(ydoc, Y.encodeStateAsUpdate(remote));
    Y.applyUpdate(remote, Y.encodeStateAsUpdate(ydoc));
    expect(toView(id, ytodos.get(id)!).title).toBe('신선한 우유 사기');
  });
});
```

---

## ✅ 검증 — 무엇을 확인하는가

1. **Room 컴파일 통과**: `compileDebugKotlin` BUILD SUCCESSFUL.
2. **타입 정합성**: `tsc --noEmit` 에러 0건.
3. **머지 테스트 통과**: 동시 삽입이 손실 없이 합쳐진다.
4. **ID 단조 증가**: `for i in 1..100; do echo $(uuidv7); done`을 sort해보면 원본 순서와 일치.

---

## 🔬 무엇이 일어났나

`Y.Text`는 내부적으로 **YATA(Yet Another Transformation Approach)** 기반 시퀀스 CRDT를 사용합니다. 각 문자가 `(clientId, clock)` 쌍의 ID를 가지므로 어디에 삽입되든 전역적으로 유일한 위치를 차지합니다. 두 사용자가 같은 위치에 동시에 글자를 넣어도, ID 비교로 결정된 순서대로 줄 세워져 **둘 다 살아남습니다**.

`Y.Map`은 **LWW-Map**으로 동작합니다. 동일 키에 두 값이 동시에 쓰이면 timestamp + clientId tiebreak로 한쪽이 이깁니다. `completed`처럼 의미상 "최신값이면 충분"한 필드에 잘 맞습니다.

라벨을 `Y.Map<String, Boolean>`으로 표현한 이유는 **OR-Set 의미**를 흉내내기 위함입니다. "A가 #식료품 추가 + B가 #긴급 추가"가 동시에 일어나면 두 키 모두 살아남습니다. 삭제 시에는 키를 지우는데, Yjs는 내부적으로 tombstone을 유지해 "삭제 vs 동시 추가" 경합을 안전하게 처리합니다.

Room의 `ydocSnapshot: ByteArray`는 **재생 가능한 진실**입니다. 앱을 죽였다 켜도 이 바이트만 있으면 정확히 같은 상태로 복원되며, 다른 단말에 통째로 보내도 머지가 가능합니다.

---

## 🚧 흔한 문제

- **"왜 Room에 title 같은 컬럼을 또 둬?"** — Yjs 바이트는 쿼리/정렬 불가. UI가 매번 `Y.Doc`을 풀어서 그릴 수는 없으니 캐시가 필요합니다. 단, 캐시는 04단계에서 **자동 동기화**합니다.
- **UUID v4를 써도 되나** — 가능하지만 인덱스 폭발이 발생합니다. v7이 없으면 ULID도 좋은 대안.
- **Y.Text를 `String`으로 두고 LWW로 처리하면?** — 두 사람이 동시에 한 글자씩 추가하면 한쪽 입력이 통째로 사라집니다. 협업 텍스트에는 부적합.
- **createdAt을 LWW로?** — 생성 시각은 변하지 않으므로 일반 값으로 충분합니다. 굳이 CRDT 메타데이터 비용을 낼 이유 없음.

---

## 📌 핵심 정리

- 모든 필드를 CRDT로 만들 필요는 없다. **"동시 편집의 의미"가 있는 것만** CRDT로.
- 텍스트는 거의 항상 `Y.Text`, 집합은 OR-Set 의미의 `Y.Map<key, true>`, 토글성 값은 LWW.
- `ydocSnapshot`이 진실, 나머지 컬럼은 **UI 캐시**.
- UUID v7로 ID 충돌과 인덱스 친화성을 동시에 해결.

---

## 🎯 다음 단계 미리보기

다음 단계에서는 **서버 없이** Room + Flow + Compose만으로 즉시 응답하는 UI를 만듭니다. 0ms 체감 응답이 어떤 느낌인지 직접 확인하고, `ydocSnapshot`을 Room TypeConverter로 어떻게 저장/복원하는지 다룹니다.

---

<div align="center">

**[⬅️ Demo 개요](./README.md)** | **[다음: 로컬 동작 먼저 ➡️](./02-local-first-room.md)**

</div>
