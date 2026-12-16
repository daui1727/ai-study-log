# JavaScript 콜백 4 — 비동기 콜백 (setTimeout · 에러 우선 콜백 · 콜백 지옥 · Promise)

> **학습일** 2026-12-16
> **키워드** `비동기` `setTimeout` `이벤트 루프` `태스크 큐` `에러 우선 콜백` `(err, data)` `콜백 지옥` `Promise` `resolve` `reject` `promisify` `async` `await` `try · catch` `스프레드 {...obj}`

> 💡 **이 단원의 핵심** : `setTimeout(fn, 0)`도 **지금 실행 중인 코드가 다 끝난 뒤**에 실행된다. 비동기 함수는 결과를 `return`으로 돌려줄 수 없어서 콜백으로 전달하는데, 단계가 이어지면 콜백 안에 콜백이 쌓인다(콜백 지옥). **Promise + async/await** 는 같은 흐름을 위에서 아래로 읽히게 바꿔 준다. 백엔드에서 배운 [asyncio의 await](../../thread/2026-12-07-01-async-await-basics.md)와 같은 생각이다.

## 1. 학습 목표

- `setTimeout` 콜백의 실행 순서를 설명한다.
- 에러 우선 콜백 `(err, data)` 규칙으로 성공 · 실패를 전달한다.
- 콜백 지옥을 직접 겪고, Promise + async/await 로 바꾼다.

> 실습 파일 09 (`JS_콜백함수_실습`)의 TODO와 "생각해 보기"를 모두 작성했다. 결과가 약 3초 동안 차례로 출력되는 실습이다.

## 2. 실행 순서 — 0ms 인데 왜 마지막일까

```js
console.log('A');
setTimeout(() => console.log('B'), 0);
console.log('C');
// 출력 : A → C → B
```

```text
콜 스택 (지금 실행 중)        태스크 큐 (대기열)
 console.log('A')  → 출력
 setTimeout(...)   → 타이머에 맡김 ──0ms 뒤──▶  () => console.log('B')
 console.log('C')  → 출력                          │
 (스택이 비었다)   ◀──── 이벤트 루프가 꺼내 실행 ────┘  → 출력 B
```

- `0`은 "**최소** 0ms 뒤에 대기열에 넣어라"이지 "지금 바로"가 아니다.
- 대기열의 콜백은 **콜 스택이 비어야** 실행된다. 그래서 현재 코드(`'C'`)가 항상 먼저다.

## 3. 비동기 함수는 return 으로 결과를 줄 수 없다

```js
function getUser(id, callback) {
  setTimeout(() => {
    if (users[id]) callback(null, users[id]);                        // 성공 : 첫 인자 null
    else callback(new Error('없는 회원입니다 (id: ' + id + ')'));    // 실패 : 첫 인자 Error
  }, 300);
}

const printUser = (err, user) => {
  if (err) { console.log('오류 : ' + err.message); return; }        // 에러부터 먼저 확인
  console.log('회원 : ' + user.name + ' (' + user.grade + ')');
};
getUser(1, printUser);    // 회원 : 김철수 (VIP)
getUser(99, printUser);   // 오류 : 없는 회원입니다 (id: 99)
```

- **에러 우선 콜백** : 콜백의 **첫 번째 인자는 에러**, 두 번째가 결과. 성공이면 첫 인자에 `null`. 받는 쪽은 `if (err)`부터 확인한다 (Node.js의 전통적인 규칙).
- `getUser` 안에서 `return user`를 해도 `const u = getUser(1)`로 받을 수 없다. 그 `return`은 `setTimeout` 콜백의 return일 뿐이고, `getUser`는 300ms를 기다리지 않고 **이미 `undefined`를 return 하고 끝났다.**

## 4. 콜백 지옥 → Promise → async/await

**콜백 방식** — 앞 단계 결과가 있어야 다음 단계를 하므로 안으로 계속 들어간다.

```js
checkStock('키보드', (err, order) => {
  if (err) { console.log('주문 실패 : ' + err.message); return; }
  pay(order, (err, paid) => {
    if (err) { console.log('주문 실패 : ' + err.message); return; }     // 에러 처리 반복
    ship(paid, (err, shipped) => {
      if (err) { console.log('주문 실패 : ' + err.message); return; }   // 또 반복
      console.log('주문 처리 끝 (콜백 중첩)');
    });
  });
});
```

**Promise로 감싸기** — 에러 우선 콜백 함수를 Promise를 돌려주는 함수로 바꾼다.

```js
function promisify(fn) {
  return (arg) => new Promise((resolve, reject) => {
    fn(arg, (err, data) => err ? reject(err) : resolve(data));   // 실패 → reject, 성공 → resolve
  });
}
const checkStockP = promisify(checkStock);
const payP        = promisify(pay);
const shipP       = promisify(ship);
```

**async/await** — 같은 흐름이 위에서 아래로 읽힌다.

```js
async function orderFlow(item) {
  try {
    const order = await checkStockP(item);   // 끝날 때까지 기다렸다가 결과를 변수로
    const paid  = await payP(order);
    await shipP(paid);
    console.log('주문 처리 끝 (async/await)');
  } catch (err) {                            // 어느 단계에서 실패해도 여기 한 곳
    console.log('주문 실패 : ' + err.message);
  }
}
```

| | 콜백 중첩 | async/await |
|---|---|---|
| 모양 | 오른쪽으로 깊어짐 | 위에서 아래로 |
| 결과 받기 | 콜백의 매개변수 | `const x = await …` |
| 에러 처리 | 단계마다 `if (err)` 반복 | `try · catch` 한 곳 |
| 단계 추가 | 중첩 한 단계 더 + 에러 처리 또 | `await` 한 줄 |

- `promisify`는 **함수를 받아 새 함수를 return 하는 고차 함수**다. 종합 프로젝트의 `debounce`와 같은 모양이다.
- `{ ...order, paid: true }` : 기존 객체를 **복사**하고 속성을 더한다. 원본 `order`는 바뀌지 않는다.

## 5. 실습에서 확인한 점

- **실행 결과가 완성 기준과 순서까지 모두 일치**한다 (Node로 실행해 비교): `A → C → B`, 회원 성공 · 실패, 콜백 중첩 3단계, async/await 성공(`A-102`) 후 `주문 실패 : 재고 없음 : 품절상품`.
- `getUser(1, printUser)` · `getUser(99, printUser)` — 콜백을 **이름 있는 함수 하나로 만들어 두 번 재사용**했다. 완성 기준 코드처럼 익명 콜백 두 개를 쓰지 않아 성공 · 실패 처리 로직이 한 곳에 모였다.
- 맨 아래 `[실행]` 부분은 `setTimeout(part2, 100)`처럼 시작 시간을 나눠 출력 순서를 고정한다. 비동기 코드는 **"언제 끝나는지"를 코드가 보장하지 않으면** 실행할 때마다 순서가 섞일 수 있다는 뜻이다.

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. console.log('A'); setTimeout(B, 0); 아래에 10억 번 도는 for 문이 있으면 B 는 언제 출력될까?</summary>

for 문이 **다 끝난 뒤**. 콜 스택이 비어야 대기열의 콜백이 실행되기 때문이다. (보충) 그래서 무거운 계산을 메인 코드에서 하면 클릭 같은 이벤트 콜백도 같이 멈춘다 — 화면이 "얼어 버리는" 이유다.
</details>

<details>
<summary>Q2. part3 에 '포장' 단계를 하나 더 넣는다면 어느 쪽이 고치기 쉬울까?</summary>

async/await. `await packP(paid)` 한 줄만 추가하면 된다. 콜백 방식은 중첩이 한 단계 더 깊어지고 에러 처리 코드도 또 반복해야 한다.
</details>

<details>
<summary>Q3. part4 에서 await orderFlow('마우스') 의 await 를 빼면 출력이 어떻게 달라질까?</summary>

두 주문이 **동시에** 시작된다. `'품절상품'`은 재고 확인(300ms)에서 바로 실패하고, `'마우스'`는 결제 · 배송이 이어지므로 출력이 섞인다 — `1) 재고 확인 : 마우스` 바로 뒤에 `주문 실패 : …`가 끼어든다. 순서가 중요하면 `await`로 하나씩, 독립적이면 동시에(보충 : `Promise.all`).
</details>

## 7. 다음 단계

- [실무 과제 — 배달 앱 주문 처리](2026-12-16-11-js-async-delivery-practice.md) : 같은 흐름을 4단계로 늘리고, 실패 원인 여러 개 · `Promise.all` 동시 요청까지 (아직 풀기 전).
- **fetch** : 서버 요청은 `fetch(url)`이 Promise를 return 한다. `const res = await fetch('/api/members')` → [FastAPI](../../fastapi/README.md)에서 만든 API를 화면에서 호출해 본다.
- [콜백 종합 — 미니 쇼핑몰](2026-12-16-10-js-mini-shop.md) : 배열 메서드 · 이벤트 · 타이머를 한 화면에.

### 참고 자료

- [MDN — setTimeout()](https://developer.mozilla.org/ko/docs/Web/API/Window/setTimeout)
- [MDN — 이벤트 루프](https://developer.mozilla.org/ko/docs/Web/JavaScript/Event_loop)
- [MDN — Promise 사용하기](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Using_promises)
- [MDN — async function](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/async_function)
