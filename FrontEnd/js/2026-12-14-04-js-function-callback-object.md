# JavaScript 기초 4 — 함수, 화살표 함수, 콜백, 객체

> **학습일** 2026-12-14
> **키워드** `함수 선언` `함수 표현식` `매개변수` `return` `호이스팅` `화살표 함수` `콜백` `forEach` `filter` `map` `setTimeout` `객체` `속성` `메서드` `this` `점 표기` `대괄호 표기` `for in` `객체 배열`

> 💡 **이 단원의 핵심** : JS에서 **함수는 값**이다. 변수에 담을 수 있고, 다른 함수에 넘길 수 있다(콜백). 이 한 문장을 이해하면 `filter` · `map`, 이벤트 처리(`onclick`), `setTimeout`이 모두 같은 원리로 보인다.

## 1. 학습 목표

- 함수 선언과 함수 표현식을 만들고, 매개변수와 `return`으로 값을 주고받는다.
- 화살표 함수로 함수를 짧게 쓰고, 생략 규칙을 안다.
- 함수를 다른 함수에 넘기는 **콜백**을 이해하고 `filter` · `map`을 쓴다.
- 객체로 관련 데이터를 묶고, **객체 배열**을 다룬다.

> 06(함수) · 07(콜백) · 08(객체) 단원은 교안으로 개념을 학습했고, 화살표 함수는 별도 파일에서 직접 연습했다. 개념은 [실습 — 장바구니 계산기](2026-12-14-05-js-cart-total.md)에 모두 적용했다.

## 2. 함수 — 코드 묶음에 이름 붙이기

```js
function square(x) {        // 함수 선언 : x 는 매개변수
  return x * x;             // return : 결과를 돌려주고 함수 종료
}
square(3);                  // 9 : 호출할 때 넘기는 3 은 인자

const square2 = function (x) {   // 함수 표현식 : 이름 없는 함수를 변수에 담음
  return x * x;
};
```

| | 함수 선언 `function f() {}` | 함수 표현식 `const f = function () {}` |
| --- | --- | --- |
| 선언 전에 호출 | 가능 (**호이스팅** — 실행 전에 미리 만들어짐) | 불가 (`ReferenceError`) |
| 같은 이름 다시 만들기 | `var` · `function`끼리는 조용히 덮어씀 | `let` · `const`는 에러로 막아 줌 |

- `return`이 없는 함수는 `undefined`를 돌려준다.
- 교안 예제 `let 함수 = …` + `function 함수() {}`는 같은 이름 때문에 `SyntaxError`가 나서 **스크립트 전체가 실행되지 않는다.** 한 줄의 에러가 파일 전체를 멈출 수 있다.

## 3. 화살표 함수 (ES6)

```js
function add(x) { return x * 2; }           // 함수 선언
const doubleOld = function (x) { return x * 2; };   // 함수 표현식
const double = (x) => { return x * 2; };    // 화살표 함수

const square = x => x * x;                  // 매개변수 1개 → 괄호 생략, 한 줄이면 { return } 생략
const hello = () => '안녕하세요';            // 매개변수 0개 → () 필수
const divide = (a, b) => a / b;             // 2개 이상 → () 필수
const makeProduct = (name, price) => ({ name, price });   // 객체를 바로 반환 → ( ) 로 감싸기
```

| 생략 규칙 | 예 |
| --- | --- |
| 매개변수가 **1개**면 괄호 생략 가능 | `x => x * 2` |
| 매개변수가 **0개 · 2개 이상**이면 괄호 필수 | `() => …`, `(a, b) => …` |
| 본문이 **식 하나**면 `{ }`와 `return` 생략 | `x => x * x` |
| **객체를 바로 반환**하면 `( )`로 감싼다 | `() => ({ name: '키보드' })` — 안 감싸면 `{ }`를 함수 본문으로 읽는다 |

- `{ name: name, price: price }`처럼 키와 변수 이름이 같으면 `{ name, price }`로 줄여 쓸 수 있다 (단축 속성).
- ⚠ 객체의 **메서드는 화살표 함수로 만들지 않는다.** 화살표 함수에는 자기 `this`가 없어서 `this.name`이 객체를 가리키지 않는다.

## 4. 콜백 — 함수를 넘기기

```js
function callTenTimes(callback) {
  for (let i = 0; i < 10; i++) {
    callback();               // 받은 함수를 '원하는 때에' 호출
  }
}
callTenTimes(() => console.log('함수 호출'));   // 함수를 값으로 넘김
callTenTimes(sayHi);          // ✅ 이름만 넘긴다
callTenTimes(sayHi());        // ❌ 지금 실행한 결과(undefined)를 넘김
```

### 배열의 콜백 메서드

```js
const prices = [59000, 29000, 219000];

prices.forEach(p => console.log(p));               // 요소마다 실행 (돌려주는 값 없음)
const expensive = prices.filter(p => p >= 50000);  // true 를 돌려준 요소만 → [59000, 219000]
const withTax = prices.map(p => p * 1.1);          // 돌려준 값으로 새 배열 → 같은 길이
setTimeout(() => console.log('1초 뒤'), 1000);     // 1000ms 뒤에 실행 (그동안 다음 줄이 먼저 실행됨)
```

| 메서드 | 콜백이 돌려줄 것 | 결과 |
| --- | --- | --- |
| `forEach` | 없음 | 없음 (그냥 반복) |
| `filter` | `true` / `false` | 조건에 맞는 요소만 담은 **새 배열** (길이 ≤ 원본) |
| `map` | 바꾼 값 | 바꾼 값을 담은 **새 배열** (길이 = 원본) |

- `filter` · `map`은 원본을 바꾸지 않고 **새 배열**을 만든다. 그래서 `for` + `push`보다 실수가 적다.
- `button.onclick = function () {…}`, `setInterval(함수, 1000)`도 모두 콜백이다 — DOM 단원과 연결된다.

## 5. 객체 — 관련 데이터 묶기

```js
const product = {
  name: '키보드',          // 키: 값  → 속성
  price: 59000,
  stock: 5,
  info: function () {       // 값이 함수인 속성 → 메서드
    return `${this.name} : ${this.price}원`;   // this = 이 메서드를 호출한 객체
  },
};

product.name;              // 점 표기
product['price'];          // 대괄호 표기 (키에 공백 · 특수문자가 있거나, 키가 변수에 담겨 있을 때)
product.stock = 7;         // 속성 변경
product.sale = true;       // 속성 추가
product.info();            // '키보드 : 59000원'

for (const key in product) {
  console.log(key, product[key]);   // ⚠ product.key 는 이름이 'key' 인 속성을 찾는다 → undefined
}
```

### 객체 배열 — 실무 데이터의 기본 형태

```js
const cart = [
  { name: '키보드',   price: 59000, qty: 1 },
  { name: '마우스패드', price: 9500, qty: 2 },
];
cart[0].name;              // '키보드' : 배열 인덱스 → 객체 속성 순서로
console.table(cart);       // 콘솔에 표로 출력
```

- 서버 API가 돌려주는 JSON이 바로 이 모양이다. [FastAPI 학습](../../fastapi/README.md)에서 Pydantic 모델 목록을 응답으로 보낸 것이 프론트엔드에서는 객체 배열로 도착한다.

## 6. 실습에서 확인한 점

- 같은 "2배 하기" 함수를 **함수 선언 → 함수 표현식 → 화살표 함수** 순서로 바꿔 쓰며 생략 규칙을 비교했다.
- 매개변수 0개(`() => …`), 1개(`x => …`), 2개(`(a, b) => …`), 객체 반환(`=> ({ … })`)의 괄호 규칙을 각각 예제로 만들어 확인했다. 객체 반환에서 소괄호를 빠뜨리기 쉬워 주석에 강조해 두었다.
- 06 ~ 08 실습 파일(넓이 · 최댓값, repeat · filter · map, 상품 객체)은 아직 작성하지 않았다. 대신 개념을 [장바구니 계산기](2026-12-14-05-js-cart-total.md)에 적용했다 → 다음 학습 때 06 ~ 08 실습으로 다시 다지기.

## 7. 예측하고 확인할 질문

<details>
<summary>Q1. const f = () => { name: '키보드' }; f() 의 결과는?</summary>

`undefined`. 소괄호가 없으면 `{ }`를 함수 본문으로 읽고, `name:`은 라벨로 해석되어 아무것도 반환하지 않는다. 객체를 반환하려면 `() => ({ name: '키보드' })`.
</details>

<details>
<summary>Q2. 선언 전에 square(3) 을 호출하면? (function 선언 / const 화살표 함수 각각)</summary>

`function square(x) {}`는 호이스팅되어 `9`가 나온다. `const square = x => x * x`는 선언 전에 쓸 수 없어 `ReferenceError`. 그래서 함수 표현식 · 화살표 함수는 **사용하기 전에 위쪽에 정의**한다.
</details>

<details>
<summary>Q3. setTimeout(콜백, 1000) 바로 다음 줄에 console.log 가 있으면 어느 쪽이 먼저 찍힐까?</summary>

다음 줄이 먼저. `setTimeout`은 "1초 뒤에 실행해 달라"고 예약만 하고 바로 넘어간다. [비동기 학습](../../thread/2026-12-07-01-async-await-basics.md)의 이벤트 루프와 같은 원리다.
</details>

## 8. 다음 단계

- [실습 — 장바구니 계산기](2026-12-14-05-js-cart-total.md) : 변수 · 조건 · 배열 · 반복 · 함수 · 콜백 · 객체 종합

### 참고 자료

- [MDN — 함수](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Functions)
- [MDN — 화살표 함수](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
- [MDN — Array.prototype.filter()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) · [map()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [MDN — 객체로 작업하기](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Working_with_objects)
