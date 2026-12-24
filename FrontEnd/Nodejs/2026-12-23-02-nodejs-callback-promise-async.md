# Node.js 2 — 콜백 · Promise · async/await

> **학습일** 2026-12-23
> **키워드** `에러 우선 콜백` `콜백 지옥` `Promise` `then` `catch` `finally` `async` `await` `Promise.all` `allSettled` `promisify`

> 💡 **이 단원의 핵심** : 비동기 함수는 결과를 바로 `return`할 수 없다. **콜백 → Promise → async/await**는 "나중에 생길 결과를 받는 방법"이 읽기 쉬워진 흐름이다.

## 1. 학습 목표

- 에러 우선 콜백을 작성하고, 콜백 지옥이 왜 불편한지 설명한다.
- Promise 체인에서 값과 에러가 어디로 가는지 따라간다.
- 순차 실행과 동시 실행을 구분해 쓴다.

## 2. 콜백

```js
function saveDB(user, callback) {
  setTimeout(() => {
    if (!user.email.includes('@')) return callback(new Error('이메일 형식 오류'));
    callback(null, { ...user, id: 101 });   // (에러, 결과)
  }, 200);
}
```

순서가 필요한 작업을 이으면 오른쪽으로 깊어진다.

```js
saveDB(user, (err, saved) => {
  if (err) return done(err);
  sendEmail(saved, (err, mailed) => {
    if (err) return done(err);
    getResult(mailed, done);
  });
});
```

문제 : 가독성, 단계마다 반복하는 `if (err)`, 내 콜백을 언제 몇 번 부를지 상대 함수에 맡김.

## 3. Promise

```text
new Promise((resolve, reject) => { … })     ← 이 함수는 즉시 실행
              pending (대기)
      resolve ↙            ↘ reject
  fulfilled (이행)      rejected (거부)
      .then()               .catch()        ← 콜백은 나중에 실행
              └── .finally() ──┘
```

한 번 결정되면 바뀌지 않는다. `resolve`를 두 번 불러도 첫 번째 값만 남는다.

### 체이닝과 데이터 흐름

```js
saveDB(user)          // → { ...user, id }
  .then(sendEmail)    // → { ...user, mailed }
  .then(getResult)    // → '가입 완료' 문자열
  .then(console.log)
  .catch(err => console.log(err.message))   // 어느 단계의 에러든 여기로
  .finally(() => console.log('끝'));
```

| `then` 안에서 | 다음 `then`이 받는 것 |
|---|---|
| 값을 `return` | 그 값 |
| Promise를 `return` | 끝날 때까지 기다린 결과 |
| `return` 없음 | `undefined` |
| `throw` | 남은 `then`을 건너뛰고 `catch` |

`then(playGame)`은 함수를 넘기는 것이고, `then(playGame())`은 지금 실행해 버리는 것이다.

## 4. 에러 처리

```js
// ❌ Error를 return 하면 "성공한 값"이 되어 다음 then으로 간다
.catch(err => new Error(err))

// ✅ 처리할 수 없으면 다시 던진다. cause로 원인 보존
.catch(err => { throw new Error('회원가입 실패', { cause: err }); })

// ✅ 일부러 회복할 때만 대체값
.catch(() => 0)
```

- `then(성공, 실패)`의 실패 콜백은 **같은 `then`의 성공 콜백에서 난 에러를 못 잡는다.** 뒤에 `catch`를 둔다.
- `catch`가 없는 거부된 Promise는 **Node.js 프로세스를 종료**시킨다. (Node.js 15 이상 기본값)

## 5. async / await

```js
async function main() {
  try {
    const saved = await saveDB(user);
    const mailed = await sendEmail(saved);
    console.log(await getResult(mailed));
  } catch (err) {
    console.log(err.message);
  } finally {
    console.log('끝');
  }
}
```

- `async` 함수는 **항상 Promise**를 반환한다. (`return` → 이행, `throw` → 거부)
- `await`는 **그 함수만** 잠시 멈춘다. 이벤트 루프는 계속 돈다.
- `.mjs`(ES 모듈)에서는 파일 최상위에서도 `await`를 쓸 수 있다.

### forEach 함정

```js
items.forEach(async item => await work(item));      // ❌ 기다리지 않고 지나감
for (const item of items) await work(item);         // ✅ 하나씩 순서대로
await Promise.all(items.map(item => work(item)));   // ✅ 동시에
```

## 6. 여러 Promise 다루기

```text
순차 : [회원 300ms][주문 200ms][공지 100ms]     ≈ 600ms
동시 : [회원 300ms      ]                       ≈ 300ms (가장 긴 것)
       [주문 200ms ]
       [공지 100ms]
```

| 메서드 | 끝나는 시점 | 용도 |
|---|---|---|
| `Promise.all` | 모두 성공, 또는 하나라도 실패하는 즉시 | 전부 필요한 독립 작업 |
| `Promise.allSettled` | 모두 끝난 뒤 (거부되지 않음) | 일부 실패를 허용 |
| `Promise.race` | 가장 먼저 끝난 것 (성공 · 실패 무관) | 시간 제한 |
| `Promise.any` | 가장 먼저 **성공**한 것. 모두 실패하면 `AggregateError` | 여러 서버 중 하나 |

`all`이 실패해도 이미 시작한 다른 작업이 취소되지는 않는다. 앞 결과가 다음 작업에 필요하면 `all`을 쓰지 않는다.

## 7. Node.js의 Promise API

```js
import { promisify } from 'node:util';
import { readFile, writeFile } from 'node:fs/promises';
import { setTimeout as sleep } from 'node:timers/promises';
import { once } from 'node:events';

const addAsync = promisify(legacyAdd);      // (…, callback(err, data)) 함수를 Promise 함수로
const text = await readFile('memo.txt', 'utf8');
await sleep(1000);
const [info] = await once(emitter, 'ready'); // 이벤트가 한 번 일어날 때까지
```

## 8. 예측하고 확인할 질문

<details>
<summary><code>async</code> 함수를 <code>await</code> 없이 호출해 출력하면?</summary>

값이 아니라 `Promise { <pending> }`가 출력된다.

</details>

<details>
<summary><code>fetchA().then(x => { fetchB(x); }).then(y => …)</code>에서 <code>y</code>는?</summary>

`undefined`. 중괄호 안에서 `return`을 빠뜨리면 `fetchB`를 기다리지도 않는다.

</details>

<details>
<summary>회원 100명에게 메일을 보낼 때 <code>all</code>과 <code>allSettled</code> 중 무엇이 맞을까?</summary>

`allSettled`. 한 명이 실패해도 나머지 결과를 모두 확인해야 한다.

</details>

## 9. 다음 단계

- 배운 비동기 처리를 서버와 API 호출에 적용 : [HTTP 서버와 부하 테스트](2026-12-23-03-nodejs-http-server-load-test.md)

### 참고 자료

- [MDN — Promise 사용하기](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Using_promises)
- [MDN — async function](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/async_function)
- [Node.js — util.promisify](https://nodejs.org/api/util.html#utilpromisifyoriginal)
