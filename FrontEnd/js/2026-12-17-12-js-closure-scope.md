# JavaScript 클로저 — 렉시컬 스코프와 상태 숨기기

> **학습일** 2026-12-17
> **키워드** `스코프` `렉시컬 스코프` `클로저` `정보 은닉` `캡슐화` `팩토리 함수` `버튼별 상태` `var vs let` `즉시 실행 함수`

> 💡 **이 단원의 핵심** : 함수의 상위 스코프는 **어디서 불렀는지가 아니라 어디에 적었는지**로 정해진다. 그래서 바깥 함수가 끝난 뒤에도 안쪽 함수는 자기가 태어난 곳의 변수를 계속 쓸 수 있다. 앞에서 [카운터](2026-12-16-08-js-event-listener.md)와 [`debounce`](2026-12-16-10-js-mini-shop.md)를 썼을 때 값이 남아 있던 이유가 이것이다.

## 1. 학습 목표

- 렉시컬 스코프로 변수를 어디서 찾는지 설명한다.
- 클로저로 밖에서 직접 바꿀 수 없는 상태를 만든다.
- 반복문 안에서 함수를 만들 때 `var`와 `let`의 결과가 왜 다른지 안다.

## 2. 렉시컬 스코프 — 정의한 위치가 기준

```js
const x = 1;

function foo() {
  const x = 10;
  bar();              // 여기서 "호출"해도
}

function bar() {      // bar 는 전역에 "정의"되었으므로 상위 스코프는 전역
  console.log(x);
}

foo();                // 1  (10 이 아니다)
```

## 3. 클로저 — 끝난 함수의 변수를 기억한다

```js
function outer() {
  const message = '안녕하세요';
  function inner() {
    console.log(message);     // outer 의 지역 변수를 참조
  }
  return inner;               // 실행하지 않고 함수 자체를 돌려준다
}

const greet = outer();        // outer 는 여기서 끝났지만
greet();                      // '안녕하세요' — message 는 살아 있다
```

```text
outer() 실행 ─▶ message 생성 ─▶ inner 반환 ─▶ outer 종료
                    ▲                │
                    └── inner 가 계속 가리키고 있어서 사라지지 않음
```

## 4. 쓰임 1 — 상태 숨기기 (계좌)

```js
function createBankAccount(initBalance) {
  let balance = initBalance;          // 밖에서는 접근할 방법이 없다

  return {                            // balance 를 볼 수 있는 것은 이 메서드들뿐
    deposit(amount) {
      balance += amount;
      return balance;
    },
    withdraw(amount) {
      if (amount > balance) {
        console.log('잔액 부족');
        return balance;
      }
      balance -= amount;
      return balance;
    },
    getBalance() { return balance; },
  };
}

const account = createBankAccount(10000);
account.deposit(5000);
account.getBalance();   // 15000
account.balance;        // undefined : 속성이 아니라 클로저 안의 변수
```

- [객체 메서드 실습](2026-12-21-13-js-object-method-iteration.md)의 계좌는 `account.balance = 999999`처럼 밖에서 바꿀 수 있다. 클로저로 만들면 **정해 둔 메서드를 거쳐야만** 값이 바뀐다.

## 5. 쓰임 2 — 버튼마다 따로 기억하는 카운터

```js
function setUpButton(buttonId, label) {
  let clickCount = 0;                       // 호출할 때마다 새로 만들어진다

  document.getElementById(buttonId).addEventListener('click', () => {
    clickCount++;
    console.log(`${label} 버튼 클릭 횟수: ${clickCount}`);
  });
}

setUpButton('likeBtn', '좋아요');
setUpButton('dislikeBtn', '싫어요');       // 좋아요와 별개의 clickCount
setUpButton('shareBtn', '공유');
```

- 전역 변수 3개를 만들지 않아도 버튼마다 자기 숫자를 갖는다.
- 세 버튼에 같은 코드를 복사하지 않고 `setUpButton` 하나를 재사용한다.

## 6. 자주 하는 실수 — var 와 반복문

```js
const funcs = [];
for (var i = 0; i < 3; i++) funcs[i] = () => i;
funcs.map(f => f());   // [3, 3, 3] : var i 는 하나뿐이고, 호출할 때의 값은 3

const funcs2 = [];
for (let i = 0; i < 3; i++) funcs2[i] = () => i;
funcs2.map(f => f());  // [0, 1, 2] : let 은 반복마다 새 i 를 만든다
```

## 7. 실습에서 확인한 점

- 은닉과 **검증은 다른 문제**였다. 위 계좌는 `balance`를 직접 바꿀 수는 없지만, 메서드에 검사가 없어서 잘못된 값이 그대로 들어간다. 10000원 계좌를 Node로 실행해 보면:

  | 호출 | 결과 | 문제 |
  |---|---|---|
  | `withdraw(-500)` | `10500` | 음수 출금이 입금이 된다 |
  | 이어서 `deposit('100')` | `'10500100'` | 문자열이 들어오면 `+`가 이어 붙인다 |

  → 메서드 첫 줄에 `if (typeof amount !== 'number' || amount <= 0) return balance;` 같은 검사가 필요하다.

## 8. 예측하고 확인할 질문

<details>
<summary>Q1. createBankAccount 를 두 번 호출하면 두 계좌는 balance 를 공유할까?</summary>

공유하지 않는다. 호출할 때마다 새 `balance`가 만들어지고, 반환된 객체는 각자의 것을 가리킨다.
</details>

<details>
<summary>Q2. 객체에 num: 0 속성을 두는 것과 클로저 변수 let num 의 차이는?</summary>

속성은 누구나 `counter.num = -100`으로 바꿀 수 있다. 클로저 변수는 반환한 메서드를 통해서만 바뀐다.
</details>

<details>
<summary>Q3. 객체를 하나만 만들고 싶을 때는?</summary>

함수를 정의하자마자 실행하는 **즉시 실행 함수**를 쓴다.

```js
const counter = (function () {
  let num = 0;
  return {
    increase() { return ++num; },
    decrease() { return num > 0 ? --num : 0; },
  };
}());
```
</details>

## 9. 다음 단계

- 생성자 함수 안의 `let` 변수로 정보를 숨기는 방법과, [클래스의 `#private`](2026-12-21-16-js-class-library-practice.md)를 비교한다.

### 참고 자료

- [MDN — 클로저](https://developer.mozilla.org/ko/docs/Web/JavaScript/Closures)
- [MDN — let](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/let)
- [MDN — IIFE](https://developer.mozilla.org/ko/docs/Glossary/IIFE)
