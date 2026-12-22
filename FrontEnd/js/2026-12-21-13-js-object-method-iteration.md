# JavaScript 객체 1 — 속성 다루기, 메서드와 this, 객체 순회

> **학습일** 2026-12-21
> **키워드** `대괄호 표기` `delete` `in` `?.` `??` `메서드 축약` `this` `메서드 체이닝` `for...in` `Object.keys` `Object.values` `Object.entries` `Object.fromEntries`

> 💡 **이 단원의 핵심** : 객체는 값을 담는 것에서 끝나지 않는다. **없을 수 있는 값은 `?.` · `??`로 읽고**, **객체를 걸러야 하면 `entries`로 배열로 바꿔** 배열 메서드를 쓴 뒤 `fromEntries`로 되돌린다.

## 1. 학습 목표

- 속성을 읽고 · 추가하고 · 지우고, 있는지 확인한다.
- 메서드에서 `this`를 쓰고, `return this`로 호출을 이어 붙인다.
- 객체를 배열로 바꿔 합계 · 최댓값 · 필터 · 변환을 한다.

> [기초 4](2026-12-14-04-js-function-callback-object.md)에서 배운 점 표기 · 대괄호 표기 · `this` 기본에 이어지는 내용이다. 실습 파일 01 ~ 03 (`JS_객체실습`)의 TODO를 작성했다.

## 2. 속성 추가 · 삭제 · 확인

```js
const product = { name: '무선 마우스', price: 29000, 'made in': '중국', stock: 12 };

product['made in'];        // 공백이 있는 키는 대괄호로만 읽는다
product.color = '검정';     // 추가
delete product.stock;      // 삭제
'stock' in product;        // false : 속성이 "있는지" 검사
Object.keys(product).length;   // 4

user.company.name;                  // ❌ company 가 없으면 TypeError
user.company?.name ?? '미등록';     // ✅ '미등록'
```

## 3. 메서드와 this — 이어 부르기

```js
const account = {
  owner: '김민준',
  balance: 10000,
  history: [],
  deposit(amount) {                       // 메서드 축약 문법
    if (amount <= 0) console.log('입금 실패 : 0원 이하');
    else { this.balance += amount; this.history.push('+' + amount); }
    return this;                          // 자기 자신을 돌려주면 이어 부를 수 있다
  },
  withdraw(amount) { /* 잔액 검사 후 차감, return this */ },
};

account.deposit(5000).withdraw(3000).withdraw(50000).deposit(-100);
// 잔액 12,000원 / 거래 내역 +5000, -3000 : 실패한 요청은 내역에 남지 않는다
```

| 메서드 작성 | `this` | 결과 |
|---|---|---|
| `hello() { return this.owner }` | 호출한 객체 | `'이서연'` |
| `hello: () => this.owner` | 객체를 가리키지 않는다 (바깥의 `this`) | `undefined` |

## 4. 객체 순회 — 객체 ⇄ 배열

| 메서드 | 결과 |
|---|---|
| `Object.keys(obj)` | `['국어', '영어', …]` |
| `Object.values(obj)` | `[92, 85, …]` |
| `Object.entries(obj)` | `[['국어', 92], ['영어', 85], …]` |
| `Object.fromEntries(쌍 배열)` | 다시 객체로 |

```js
// 90점 이상 과목 이름
Object.entries(scores)
  .filter(([, score]) => score >= 90)     // 필요 없는 자리는 비워 둔다
  .map(([subject]) => subject);           // ['국어', '과학']

// 모든 가격 10% 인상 (원본은 그대로)
const raised = Object.fromEntries(
  Object.entries(prices).map(([menu, price]) => [menu, Math.round(price * 1.1)])
);
```

```text
객체 ──entries──▶ [[키, 값], …] ──filter · map · reduce──▶ [[키, 값], …] ──fromEntries──▶ 객체
```

## 5. 실습에서 확인한 점

- 01 ~ 03의 실행 결과가 완성 기준과 모두 같았다 (Node로 실행해 비교).
- 화살표 함수로 만든 메서드는 `안녕하세요, undefined님`이 나왔다. **에러가 나지 않아서** 더 늦게 발견하는 실수다.
- `Math.round(price * 1.1)`처럼 곱한 뒤 반올림해 금액에 소수가 남지 않게 했다.

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. product.made in 이라고 쓰면?</summary>

`SyntaxError`. 점 표기에는 공백이 있는 이름을 쓸 수 없다. `product['made in']`.
</details>

<details>
<summary>Q2. 재고가 0 일 때 stock || '정보 없음' 과 stock ?? '정보 없음' 의 결과는?</summary>

`||`는 `'정보 없음'`, `??`는 `0`. `||`는 falsy 전부를, `??`는 `null` · `undefined`만 "없음"으로 본다. **0이 의미 있는 값이면 `??`**.
</details>

<details>
<summary>Q3. const f = account.info; f(); 처럼 꺼내서 호출하면 this 는?</summary>

`account`가 아니다. `this`는 **호출하는 모양**(점 앞의 객체)으로 정해진다. 일반 스크립트에서는 `window`라 `this.balance`가 `undefined`가 되어 금액을 바꾸는 `won()`에서 `TypeError`, strict 모드에서는 `this`가 `undefined`라 `this.owner`에서 바로 `TypeError`가 난다. 콜백으로 넘길 때는 `() => account.info()` 또는 `account.info.bind(account)`.
</details>

<details>
<summary>Q4. account.balance = 999999 처럼 밖에서 바꾸는 것을 막으려면?</summary>

[클로저](2026-12-17-12-js-closure-scope.md)로 `balance`를 함수 안 변수로 두거나, 클래스의 [`#private` 필드](2026-12-21-16-js-class-library-practice.md)를 쓴다.
</details>

<details>
<summary>Q5. for...in 대신 for (const [subject, score] of Object.entries(scores)) 를 쓰면?</summary>

키와 값을 한 번에 이름 붙여 받으므로 `scores[subject]`로 다시 찾지 않아도 된다. `for...in`은 상속받은 속성까지 도는 점도 다르다.
</details>

## 7. 다음 단계

- [객체 2 — 참조와 복사, 구조 분해](2026-12-21-14-js-reference-copy-destructuring.md)

### 참고 자료

- [MDN — this](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/this)
- [MDN — Object.entries()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Object/entries)
- [MDN — 옵셔널 체이닝](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
- [MDN — 널 병합 연산자](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)
