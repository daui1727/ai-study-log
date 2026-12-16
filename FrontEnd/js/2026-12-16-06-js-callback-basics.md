# JavaScript 콜백 1 — 함수도 값이다, 배열 메서드 직접 만들기

> **학습일** 2026-12-16
> **키워드** `일급 함수` `콜백` `고차 함수` `f vs f()` `함수 선언문` `함수 표현식` `화살표 함수` `객체에 함수 저장` `myForEach` `myMap` `myFilter` `(요소, 인덱스, 배열)` `truthy · falsy`

> 💡 **이 단원의 핵심** : 콜백은 새 문법이 아니라 **"함수를 값처럼 넘긴다"** 는 한 문장이다. 받는 쪽(고차 함수)은 **언제 · 몇 번** 부를지를, 넘기는 쪽(콜백)은 **무엇을 할지**를 정한다. `map` · `filter`를 for 문으로 직접 만들어 보니 내장 메서드가 마법이 아니라 이 역할 분담이라는 것이 보였다.

## 1. 학습 목표

- 함수 이름 `sayHello`와 함수 호출 `sayHello()`의 차이를 설명한다.
- 하나의 고차 함수에 다른 콜백을 끼워 동작을 바꾼다.
- `forEach` · `map` · `filter`를 for 문 + 콜백 호출로 직접 구현한다.

> 실습 파일 01 ~ 03 (`JS_콜백함수_실습`)의 TODO와 "생각해 보기"를 모두 작성했다. 앞 단원 [기초 4 — 함수 · 콜백 · 객체](2026-12-14-04-js-function-callback-object.md)에서 개념만 본 콜백을 이번에 손으로 구현했다.

## 2. 함수도 값이다

```js
function sayHello(name) {
  return '안녕하세요, ' + name + '님';
}

const greet = sayHello;          // 괄호 없음 → 함수 "자체"를 담는다
greet('철수');                    // '안녕하세요, 철수님'

function run(callback, value) {  // 함수를 받는 함수 = 고차 함수
  console.log(callback(value));  // 받은 함수를 "언제" 부를지는 run 이 정한다
}
run(sayHello, '영희');                                  // 이름 있는 함수
run(function (n) { return n + '님 환영합니다'; }, '민수'); // 익명 함수도 OK
```

| 코드 | 뜻 | `typeof` |
|---|---|---|
| `sayHello` | 함수 **자체** (포장된 상자) | `'function'` |
| `sayHello('지수')` | 함수를 **실행한 결과** | `'string'` |

> ⚠️ **가장 흔한 실수** : `run(sayHello(), '영희')` — 괄호를 붙이면 `sayHello()`가 **먼저 실행**되어 문자열 `'안녕하세요, undefined님'`이 넘어간다. `run` 안에서 문자열을 함수처럼 부르니 `TypeError: callback is not a function`.
> 콜백을 넘길 때는 **괄호 없이**. 이 규칙은 `addEventListener('click', handle)`, `setTimeout(fn, 1000)`에서도 똑같다.

## 3. 콜백 계산기 — 같은 함수, 다른 콜백

```js
function calc(a, b, operation) {
  return operation(a, b);            // 계산 "방법"은 모른다. 받은 콜백에 맡긴다
}

function add(a, b) { return a + b; }              // 함수 선언문
const sub = function (a, b) { return a - b; };    // 함수 표현식
const mul = (a, b) => a * b;                      // 화살표 함수
const div = (a, b) => b === 0 ? '0으로 나눌 수 없음' : a / b;

const ops = { '+': add, '-': sub, '*': mul, '/': div };   // 기호 → 콜백 (객체에 함수를 값으로)

calc(10, 3, ops['*']);               // 30
calc(2, 10, (a, b) => a ** b);       // 1024 : ops 에 없는 연산은 즉석에서 넘긴다
```

- **세 가지 문법 모두 콜백이 될 수 있다.** 콜백인지 아닌지는 쓰는 문법이 아니라 **넘겨지는 방식**이 정한다.
- **객체에 함수 저장** : `if (symbol === '+') … else if …` 대신 `ops[symbol]` 한 줄로 고른다. 연산을 추가할 때 `calc`는 그대로 두고 `ops`에 한 줄만 더한다 — 이 구조가 [종합 프로젝트](2026-12-16-10-js-mini-shop.md)의 `SORTERS`에서 다시 나온다.
- **방어 코드** : 없는 기호(`'^'`)를 넣으면 `ops['^']`가 `undefined`이고, `calc` 안에서 `undefined(a, b)` → `TypeError`. 호출 전에 `if (!ops[symbol]) return;`으로 막는다.

## 4. 배열 메서드를 직접 만들어 보기

```js
function myForEach(arr, callback) {
  for (let i = 0; i < arr.length; i++) {
    callback(arr[i], i, arr);          // (요소, 인덱스, 배열) 순서로 전달
  }                                    // return 없음 → undefined
}

function myMap(arr, callback) {
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    result.push(callback(arr[i], i, arr));          // 콜백의 return 값 = 새 요소
  }
  return result;
}

function myFilter(arr, callback) {
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    if (callback(arr[i], i, arr)) result.push(arr[i]);   // return 이 참이면 "원래 요소"를 담음
  }
  return result;
}
```

| | 콜백의 `return` 값을 어떻게 쓰나 | 메서드의 `return` |
|---|---|---|
| `forEach` | **안 쓴다** | `undefined` |
| `map` | 그 값을 **새 배열의 요소**로 | 길이가 같은 새 배열 |
| `filter` | **참 / 거짓 판단**에만 (담는 건 원래 요소) | 길이가 같거나 짧은 새 배열 |

- 셋 다 **for 문 + 콜백 호출**이고, 차이는 "콜백의 return 값을 어디에 쓰느냐" 하나뿐이다.
- `filter`는 `true` / `false`가 아니어도 **truthy · falsy**로 판단한다. `0` · `''` · `null` · `undefined` · `NaN`은 빠지고, 나머지는 담긴다.

## 5. 실습에서 확인한 점

- **01 ~ 03 실행 결과가 완성 기준과 모두 일치**한다 (Node로 실행해 비교). 01은 이름을 `'철수'` 대신 `'유미'`로 넣어 첫 줄만 다르다.
- **배열 비교는 `===`로 할 수 없다.** `myMap` 결과와 내장 `map` 결과를 비교할 때 `[2, 4] === [2, 4]`는 `false`다. 배열은 **참조(주소)** 를 비교하기 때문이다. 실습에서는 `JSON.stringify()`로 문자열로 바꿔 **내용**을 비교했다.
- `myMap` · `myFilter`는 새 배열을 만들어 돌려주므로 마지막에 출력한 원본 `nums`는 `[1,2,3,4,5]` 그대로였다.
- **02의 `div`는 숫자 또는 문자열을 return 한다.** 그래서 `printCalc`에서 `typeof result === 'number'`를 확인한 뒤에만 반올림했다. (보충) 한 함수가 상황에 따라 다른 자료형을 돌려주면 받는 쪽이 매번 검사해야 한다. 실무에서는 실패를 에러(`throw`)나 `null`로 알리는 경우가 많다 — [콜백 4](2026-12-16-09-js-async-callback.md)의 에러 우선 콜백과 비교해 보자.

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. 콜백을 쓰면 run() 을 고치지 않고 다른 동작을 시킬 수 있다. 왜 편리할까?</summary>

"**언제** 실행할지"(`run`)와 "**무엇을** 할지"(콜백)가 분리되어 있기 때문이다. 새 동작이 필요하면 함수만 새로 만들어 넘기면 되고, 이미 검증된 `run`은 건드리지 않는다 (재사용 · 확장).
</details>

<details>
<summary>Q2. 나머지 연산('%')을 추가하려면 calc 를 고쳐야 할까?</summary>

고칠 필요 없다. `ops`에 `'%': (a, b) => a % b` 한 줄만 추가한다. `calc`는 콜백을 **호출만** 하기 때문이다.
</details>

<details>
<summary>Q3. const r = myForEach(...) 로 받으면 r 에는 무엇이 들어갈까?</summary>

`undefined`. `myForEach`에 `return`이 없다. 내장 `forEach`도 같다 — 그래서 `forEach`는 체이닝(`.forEach().map()`)이 안 된다.
</details>

<details>
<summary>Q4. myFilter 의 콜백이 숫자 0 이나 문자열을 return 하면?</summary>

truthy · falsy로 판단한다. `0` · `''`은 빠지고, 0이 아닌 숫자 · 내용 있는 문자열은 담긴다.
</details>

## 7. 다음 단계

- [콜백 2 — 배열 메서드](2026-12-16-07-js-array-method-callback.md) : 직접 만든 `map` · `filter`를 객체 배열에 쓰고, `reduce` · `sort` · `find`로 넓힌다.

### 참고 자료

- [MDN — 콜백 함수](https://developer.mozilla.org/ko/docs/Glossary/Callback_function)
- [MDN — 일급 함수](https://developer.mozilla.org/ko/docs/Glossary/First-class_Function)
- [MDN — Array.prototype.map()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [MDN — Array.prototype.filter()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
