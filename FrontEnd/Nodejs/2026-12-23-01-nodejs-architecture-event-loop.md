# Node.js 1 — 구조와 이벤트 루프

> **학습일** 2026-12-23
> **키워드** `V8` `libuv` `콜 스택` `스레드 풀` `이벤트 루프` `논블로킹` `process.nextTick` `마이크로태스크` `setImmediate`

> 💡 **이 단원의 핵심** : 자바스크립트를 실행하는 **메인 스레드는 하나**다. 대신 **기다리는 일은 libuv와 운영체제에 맡기고**, 끝난 작업의 콜백을 **이벤트 루프**가 하나씩 꺼내 실행한다.

## 1. 학습 목표

- Node.js가 싱글 스레드인데도 여러 요청을 다루는 이유를 설명한다.
- 비동기 코드의 실행 순서를 예측한다.
- 이벤트 루프를 막는 코드를 알아본다.

## 2. 구조와 데이터 흐름

```text
내 JavaScript 코드
   │ ① 호출
   ▼
V8 (콜 스택 · 메인 스레드 1개)
   │ ② fs · net · http · timers 같은 Node API
   ▼
libuv ──┬─ ③ 운영체제 커널 : 네트워크 소켓
        └─ ③ 스레드 풀(기본 4개) : 파일 · dns.lookup · 암호화 · 압축
   │ ④ 작업 완료 → 콜백이 큐에 쌓임
   ▼
이벤트 루프 ── ⑤ 콜 스택이 비면 콜백을 꺼내 실행 ──▶ V8
```

| 구성 요소 | 하는 일 |
|---|---|
| V8 | 자바스크립트 실행. 바로 실행하는 인터프리터 + 자주 쓰는 코드를 최적화하는 컴파일러(JIT) |
| libuv | 비동기 입출력과 이벤트 루프 제공 (C로 작성) |
| Node API | 자바스크립트에 없는 기능(파일 · 네트워크 · 타이머)을 함수로 제공 |

"싱글 스레드"는 **내 코드를 실행하는 스레드가 하나**라는 뜻이다. 프로세스 전체에는 스레드 풀 같은 보조 스레드가 있다.

## 3. 동기 · 비동기 · 블로킹

```js
import { readFileSync, readFile } from 'node:fs';

readFileSync('a.txt');                  // 동기 : 다 읽을 때까지 다음 줄로 못 감
readFile('a.txt', (err, data) => {});   // 비동기 : 맡기고 바로 다음 줄로
```

비동기는 **내 코드 여러 줄이 동시에 실행된다는 뜻이 아니다.** 겹쳐서 진행되는 것은 "기다리는 일"이다.

```js
const start = Date.now();
setTimeout(() => console.log('타이머', Date.now() - start, 'ms'), 100);
while (Date.now() - start < 300) {}     // 300ms 동안 콜 스택 점유
console.log('동기 작업 끝');
// 동기 작업 끝 → 타이머 300 ms   (100ms 타이머가 300ms 뒤에 실행)
```

타이머의 시간은 "정확히 그때"가 아니라 **"최소한 그만큼 뒤"** 다.

## 4. 실행 순서

### 우선순위

```text
동기 코드  →  process.nextTick  →  Promise(마이크로태스크)  →  이벤트 루프 단계의 콜백
```

```js
console.log('A');
setTimeout(() => console.log('E'), 0);
Promise.resolve().then(() => console.log('D'));
process.nextTick(() => console.log('C'));
console.log('B');
// A → B → C → D → E
```

### 이벤트 루프의 단계

```text
┌▶ timers        setTimeout · setInterval
│  pending       미뤄진 시스템 콜백
│  poll          파일 · 네트워크 완료 콜백
│  check         setImmediate
└─ close         close 이벤트
   ※ 콜백 하나가 끝날 때마다 nextTick 큐 → Promise 큐를 먼저 비운다
```

```js
import { readFile } from 'node:fs';

readFile(import.meta.filename, () => {                // poll 단계
  setTimeout(() => console.log('2 timeout'), 0);      // 다음 바퀴의 timers
  setImmediate(() => console.log('1 immediate'));     // 바로 다음 check 단계
});
```

I/O 콜백 안에서는 `setImmediate`가 **항상** 먼저다. 파일 최상위에서 둘을 비교하면 순서가 보장되지 않는다.

## 5. 주의할 점

| 상황 | 내용 |
|---|---|
| 큰 반복문 · `readFileSync`를 요청 처리에 사용 | 콜 스택이 비지 않아 **다른 모든 요청이 기다림** |
| 스레드 풀 작업이 4개를 넘음 | 5번째부터는 차례를 기다림 (`pbkdf2` 5개 실행 예 : 4개는 약 0.4초, 1개는 약 0.66초. PC마다 다름) |
| `nextTick`과 `Promise`의 순서에 의존 | `await` 뒤처럼 **Promise 작업 안에서는 Promise가 먼저** 실행된다. 순서에 기대는 코드는 쓰지 않는다 |

## 6. 예측하고 확인할 질문

<details>
<summary><code>setTimeout(fn, 0)</code>이면 바로 실행될까?</summary>

아니다. 지금 실행 중인 동기 코드와 마이크로태스크가 모두 끝난 뒤, 루프가 timers 단계에 왔을 때 실행된다.

</details>

<details>
<summary>타이머 A의 콜백 안에서 <code>nextTick</code>을 등록하면, 타이머 B보다 먼저일까?</summary>

먼저다. 콜백 하나가 끝날 때마다 nextTick 큐와 Promise 큐를 비우고 다음 콜백으로 넘어간다. (Node.js 11 이상)

</details>

<details>
<summary>콜 스택이 하나인데 요청 여러 개를 어떻게 받을까?</summary>

기다리는 일을 커널과 스레드 풀에 맡기고, 메인 스레드는 그동안 다른 요청의 코드를 실행한다.

</details>

## 7. 다음 단계

- 이벤트 루프에 맡긴 결과를 받는 방법 : [콜백 · Promise · async/await](2026-12-23-02-nodejs-callback-promise-async.md)

### 참고 자료

- [Node.js — The Node.js Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [MDN — 이벤트 루프](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Execution_model)
