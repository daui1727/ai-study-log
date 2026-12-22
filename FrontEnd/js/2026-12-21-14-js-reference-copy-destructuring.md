# JavaScript 객체 2 — 참조와 복사, 구조 분해 · 전개 문법

> **학습일** 2026-12-21
> **키워드** `원시값` `참조` `얕은 복사` `깊은 복사` `structuredClone` `const` `Object.freeze` `구조 분해` `기본값` `나머지 · 전개` `계산된 속성명`

> 💡 **이 단원의 핵심** : 객체 변수에는 객체가 아니라 **객체를 가리키는 주소(참조)** 가 들어 있다. `b = a`는 복사가 아니고, `{ ...a }`는 **한 겹만** 복사한다.

## 1. 학습 목표

- 원시값 복사와 참조 복사의 차이를 안다.
- 얕은 복사와 깊은 복사를 구분해 쓴다.
- 구조 분해와 전개 문법으로 객체를 간결하게 다룬다.

> 실습 파일 04 · 05 (`JS_객체실습`)의 TODO를 작성했다.

## 2. 값 복사 vs 참조 복사

```js
let a = 10;
let b = a;   b = 20;          // a 는 10 그대로 : 원시값은 값이 복사된다

const p1 = { name: '마우스', price: 29000 };
const p2 = p1;                // 같은 객체를 가리킨다
p2.price = 0;                 // p1.price 도 0
p1 === p2;                    // true
({ x: 1 }) === ({ x: 1 });    // false : 내용이 같아도 다른 객체
```

## 3. 얕은 복사 vs 깊은 복사

```js
const user = { name: '김민준', address: { city: '서울' } };

const shallow = { ...user };
shallow.address.city = '부산';          // user.address.city 도 '부산' — address 는 공유

const oneMore = { ...user, address: { ...user.address } };   // 안쪽까지 직접 펼치기
const deep = structuredClone(user);                           // 전체를 깊게 복사
```

| 방법 | 안쪽 객체 | 참고 |
|---|---|---|
| `b = a` | 공유 (복사 아님) | |
| `{ ...a }` · `[...arr]` | **공유** | 한 겹만 복사 |
| `structuredClone(a)` | 새로 만듦 | 함수는 복사 불가, 클래스는 일반 객체가 된다 |
| `JSON.parse(JSON.stringify(a))` | 새로 만듦 | `Date` → 문자열, `undefined` 사라짐 ([객체 3](2026-12-21-15-js-object-array-json.md)) |

### const 와 freeze 는 막는 대상이 다르다

```js
const settings = { volume: 5 };
settings.volume = 8;          // 가능 : const 는 변수 재할당만 막는다

const config = Object.freeze({ theme: 'dark' });
config.theme = 'light';       // 무시됨 (strict 모드에서는 TypeError). 단, freeze 도 한 겹만
```

## 4. 구조 분해 · 전개

```js
const { id, total } = order;                        // 같은 이름의 변수로 꺼내기
const { total: amount, coupon = '없음' } = order;   // 이름 바꾸기 + 기본값
const { customer: { name, grade } } = order;        // 중첩
const [first, ...others] = order.items;             // 배열 : 첫 요소 + 나머지
const { items, ...summary } = order;                // items 만 뺀 새 객체

function createButton({ text = '확인', color = 'blue', size = 'md' } = {}) {
  return `[${size}] ${text} (${color})`;
}
createButton();                                     // '[md] 확인 (blue)' : = {} 덕분에 인자 없이 호출 가능

const options = { ...defaults, ...userOptions };    // 뒤에 온 값이 덮어쓴다
const member = { name: memberName, age, ['is' + 'Adult']: age >= 19 };   // 단축 속성 · 계산된 속성명
```

## 5. 실습에서 확인한 점

- 04의 얕은 복사 문제는 **복사본을 바꾸면 원본도 `'부산'`이 되는 것**을 보는 것이 과제였다. 나는 `{ ...user, address: { ...user.address } }`로 써서 원본이 `'서울'`로 남았고, 완성 기준과 그 줄이 달랐다.
  - 결과가 다른 이유 : `address`까지 펼쳐서 더 이상 얕은 복사가 아니었다.
  - 배운 점 : 안전한 코드를 먼저 쓰면 **문제 상황 자체를 관찰하지 못할 수 있다.** `{ ...user }`로도 실행해 두 결과를 나란히 비교해 보는 것이 좋다.
- 05의 실행 결과는 완성 기준과 모두 같았다 (Node로 실행해 비교).

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. 함수에 객체를 넘기고 안에서 속성을 바꾸면 밖의 객체도 바뀔까?</summary>

바뀐다. 매개변수가 같은 객체의 참조를 받는다. 단, 매개변수에 **새 객체를 대입**하는 것은 밖에 영향을 주지 않는다.
</details>

<details>
<summary>Q2. 원본을 고치지 않고 새 객체를 만드는 방식(불변 업데이트)이 왜 권장될까?</summary>

어디서 값이 바뀌었는지 추적하기 쉽고, 이전 상태가 남아 되돌리기 · 비교가 가능하다. "참조가 달라졌는가"만 보면 변경 여부를 알 수 있다.
</details>

<details>
<summary>Q3. order 에 coupon: null 이 있으면 const { coupon = '없음' } = order 의 coupon 은?</summary>

`null`. 구조 분해 기본값은 `undefined`일 때만 적용된다. `null`도 바꾸려면 `order.coupon ?? '없음'`.
</details>

<details>
<summary>Q4. { ...userOptions, ...defaults } 순서로 쓰면?</summary>

`defaults`가 덮어써서 사용자 설정이 무시된다. 항상 **기본값 먼저, 사용자 값 나중**.
</details>

## 7. 다음 단계

- [객체 3 — 객체 배열 CRUD와 JSON](2026-12-21-15-js-object-array-json.md)

### 참고 자료

- [MDN — structuredClone()](https://developer.mozilla.org/ko/docs/Web/API/Window/structuredClone)
- [MDN — 구조 분해 할당](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [MDN — 전개 구문](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
- [MDN — Object.freeze()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze)
