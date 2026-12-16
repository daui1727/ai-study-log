# JavaScript 실습 — 장바구니 계산기

> **학습일** 2026-12-14
> **키워드** `객체 배열` `const` `화살표 함수` `조건문` `반복 · 누적` `filter` `map` `삼항 연산자` `Math.round` `toLocaleString` `console.table` `함수 분리`

> 💡 **이 실습의 핵심** : 문법을 하나씩 배우는 것과 **문제를 함수로 나누는 것**은 다른 능력이다. 요구사항 5줄을 "어떤 문법으로 풀까"로 먼저 바꾸고, 계산을 작은 함수로 나누니 등급 · 배송비 규칙이 바뀌어도 고칠 곳이 한 군데였다.

## 1. 요구사항 → 문법 매핑

| 요구사항 | 사용한 문법 |
| --- | --- |
| ① 장바구니 = 상품(이름 · 가격 · 수량 · 재고) 목록 | **객체 배열** |
| ② 상품별 금액(가격 × 수량)과 합계 | **반복문 · 누적** → 함수 `subtotal` |
| ③ 회원 등급 할인 : VIP 10% · GOLD 5% · 그 외 0% | **조건문** → 함수 `discountRate` |
| ④ 할인 후 50,000원 미만이면 배송비 3,000원 | **삼항 연산자** |
| ⑤ 재고 0 인 상품은 계산에서 제외 | **`filter` 콜백** |
| ⑥ 표와 금액 출력 | **`map` 콜백** · `console.table` · `toLocaleString` |

> 코드를 쓰기 전에 이 표를 먼저 만드는 것이 가장 중요한 단계였다. 표가 채워지면 남은 일은 문법을 옮겨 적는 것뿐이다.

## 2. 코드

```js
// ── 설정값 : 정책이 바뀌면 여기만 고친다 ──
const SHIPPING_FEE = 3000;
const FREE_SHIPPING = 50000;
const grade = 'VIP';

// ── 데이터 : 객체 배열 ──
const cart = [
  { name: '키보드',     price: 59000,  qty: 1, stock: 5 },
  { name: '마우스패드', price: 9500,   qty: 2, stock: 20 },
  { name: '모니터',     price: 219000, qty: 1, stock: 0 },   // 품절
  { name: 'USB 케이블', price: 5000,   qty: 2, stock: 8 },
];

// ── 계산 함수 : 하나의 함수는 하나의 일만 ──
const discountRate = (grade) => {
  if (grade === 'VIP') return 0.1;
  else if (grade === 'GOLD') return 0.05;
  else return 0;
};

const subtotal = (items) => {
  let total = 0;                                  // 누적 변수는 반복문 밖
  for (let i = 0; i < items.length; i++) {
    total += items[i].price * items[i].qty;
  }
  return total;
};

const won = (n) => n.toLocaleString('ko-KR') + '원';   // 88000 → '88,000원'

// ── 흐름 : 위 함수들을 순서대로 조립 ──
const available = cart.filter(item => item.stock > 0);          // 품절 제외
const sum = subtotal(available);                                 // 88,000
const discount = Math.round(sum * discountRate(grade));          // 8,800 (원 단위 반올림)
const afterDiscount = sum - discount;                            // 79,200
const shipping = afterDiscount < FREE_SHIPPING ? SHIPPING_FEE : 0;   // 조건 ? 참일 때 : 거짓일 때
const pay = afterDiscount + shipping;                            // 79,200

console.table(available.map(item => ({            // 객체 반환 → ( ) 로 감싸기
  상품: item.name,
  가격: won(item.price),
  수량: item.qty,
  금액: won(item.price * item.qty),
})));
console.log('결제 금액 : ' + won(pay));
```

### 결과 검증

| 등급 | 상품 합계 | 할인 | 배송비 | 결제 금액 |
| --- | --- | --- | --- | --- |
| VIP | 88,000원 | 8,800원 | 0원 | **79,200원** |
| GOLD | 88,000원 | 4,400원 | 0원 | **83,600원** |
| BASIC | 88,000원 | 0원 | 0원 | **88,000원** |

- 품절인 모니터(219,000원)가 빠져 상품은 3종, 합계는 59,000 + 19,000 + 10,000 = 88,000원.
- `grade` 한 줄만 바꿔 실행하면 세 등급 모두 완성 기준과 금액이 일치한다.
- **다르게 나온 한 줄** : 완성 기준은 `품절 제외 : 1개`(빠진 상품 수)인데, 내 코드는 `'품절 제외 개수 : ' + available.length`로 **남은 상품 수 3**을 출력했다.
  금액은 맞아서 그냥 넘어가기 쉬운 차이다. 빠진 개수는 `cart.length - available.length`로 구한다.
  고친 뒤 `품절 제외 : 1개`로 완성 기준과 일치했다.
  → 출력 문구가 **무엇을 세는지** 변수와 맞는지까지 확인해야 한다. 숫자가 맞아 보여도 라벨이 틀리면 사용자에게는 틀린 정보다.

## 3. 코드에서 배운 점

### 데이터 · 함수 · 흐름을 나눈다

코드를 **설정값 → 데이터 → 계산 함수 → 흐름** 네 덩어리로 나눴다.

- 할인율 정책이 바뀌면 `discountRate`만, 배송비 기준이 바뀌면 상수만 고치면 된다.
- 각 함수는 입력을 받아 값을 돌려줄 뿐 바깥 변수를 건드리지 않아서, 따로 떼어 확인하기 쉽다 (`discountRate('GOLD')` → `0.05`).
- 백엔드에서 배운 [계층 분리](../../fastapi/member-management/2026-12-01-member-management-v2.md)(라우터 · 서비스 · 저장소)와 같은 생각이다 — 규모만 작을 뿐이다.

### filter · map — 원본은 그대로 두고 새 배열

- `filter`로 품절을 **빼 버리지 않고** 새 배열 `available`을 만들었다. 원본 `cart`가 남아 있으니 "품절 상품 안내" 같은 기능을 나중에 붙일 수 있다.
- `map`으로 **계산용 데이터**(숫자)와 **보여 주기용 데이터**(`'88,000원'` 문자열)를 분리했다. 계산은 끝까지 숫자로 하고, 출력 직전에만 `won()`으로 바꾼다. 중간에 문자열로 바꾸면 [기초 1](2026-12-14-01-js-output-variable-type.md)의 `'10' + 5` 문제가 생긴다.

### 금액 계산

- 할인 금액은 `Math.round`로 원 단위로 맞췄다 (실수 오차 방지).
- 삼항 연산자 `조건 ? A : B`는 **값을 고르는** 짧은 if다. 두 갈래 중 하나의 값을 변수에 넣을 때 쓰고, 갈래가 셋 이상이면 `if ~ else if`가 읽기 쉽다.

## 4. 생각해 보기

<details>
<summary>Q1. 정액 2,000원 쿠폰을 추가하려면 어디를 고칠까?</summary>

상수 `COUPON = 2000`을 추가하고, **흐름** 부분에서 할인 뒤 · 배송비 판단 **전**에 빼면 된다 (`afterDiscount = sum - discount - COUPON`). 배송비 기준을 쿠폰 적용 전 금액으로 할지 후 금액으로 할지는 **정책을 먼저 정해야** 하는 문제다 — 코드보다 요구사항 확인이 먼저.
</details>

<details>
<summary>Q2. 계산 함수를 따로 나누어 두면 어떤 점이 좋을까?</summary>

- 규칙이 바뀌어도 고칠 곳이 한 군데다.
- 함수 이름이 곧 설명이라 흐름 부분이 요구사항처럼 읽힌다.
- 같은 함수를 다른 화면(주문서, 장바구니 미리보기)에서 재사용할 수 있다.
- 함수 단위로 따로 테스트할 수 있다.
</details>

<details>
<summary>Q3. subtotal 을 for 문 대신 콜백 메서드로 쓸 수 있을까?</summary>

`reduce`를 쓰면 한 줄이 된다 (→ [콜백 2](2026-12-16-07-js-array-method-callback.md)에서 학습).

```js
const subtotal = (items) => items.reduce((total, item) => total + item.price * item.qty, 0);
```
</details>

## 5. 다음 단계

- 06 ~ 08 실습 파일(함수 · 콜백 · 객체)을 작성해 개념을 다시 다진다.
- **DOM** : 콘솔 대신 화면의 `<table>`에 장바구니를 그리고, 등급 선택(`<select>`)이 바뀌면 다시 계산한다.
- **fetch** : 상품 목록을 하드코딩하지 않고 FastAPI 서버에서 JSON으로 받아 온다.

### 참고 자료

- [MDN — 조건 (삼항) 연산자](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Conditional_operator)
- [MDN — Number.prototype.toLocaleString()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Number/toLocaleString)
- [MDN — console.table()](https://developer.mozilla.org/ko/docs/Web/API/console/table_static)
- [MDN — Array.prototype.reduce()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
