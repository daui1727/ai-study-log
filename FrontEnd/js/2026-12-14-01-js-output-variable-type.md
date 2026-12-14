# JavaScript 기초 1 — 출력, 변수와 자료형

> **학습일** 2026-12-14
> **키워드** `script` `alert` `console.log` `템플릿 문자열` `let` `const` `var` `typeof` `number` `string` `boolean` `형 변환` `Number()` `부동소수점` `toFixed` `Math.round` `Number.EPSILON`

> 💡 **이 단원의 핵심** : JS는 틀린 코드도 **에러 없이 이상한 값**을 내놓는 경우가 많다 (`'10' + 5 = '105'`, `0.1 + 0.2 ≠ 0.3`). 그래서 결과를 **콘솔로 직접 찍어 확인하는 습관**이 문법보다 먼저다.

## 1. 학습 목표

- `alert`와 `console.log`의 차이를 알고, 개발자 도구 Console 탭으로 결과를 확인한다.
- `let` · `const`로 변수를 선언하고, 언제 무엇을 쓰는지 구분한다.
- `typeof`로 자료형을 확인하고, 문자열과 숫자가 섞일 때 일어나는 **자동 형 변환**을 예측한다.
- `0.1 + 0.2`가 `0.3`이 아닌 이유와 금액 계산에서의 대처법을 안다.

> 실습 방식 : HTML의 `<script>` 안에 TODO 주석 순서대로 직접 작성 → 브라우저로 열고 F12 → Console에서 완성 기준과 비교했다.

## 2. 출력 — alert vs console.log

```js
alert('Hello JavaScript .. !');              // 경고창. 확인을 누를 때까지 다음 코드가 멈춘다
console.log('1 + 2 =', 1 + 2);               // 콘솔에 출력. 쉼표로 여러 값을 한 번에 → 1 + 2 = 3
console.log('"1 + 2" 는 글자 :', '1 + 2');   // 따옴표가 있으면 글자 그대로
console.log(`오늘은 ${new Date().getFullYear()}년입니다`);  // 백틱 템플릿 문자열 : ${ } 안에 값 · 식
```

| 출력 | 특징 | 쓰는 곳 |
| --- | --- | --- |
| `alert()` | 화면을 **멈추는** 경고창 | 사용자 알림 (실무에선 거의 안 씀) |
| `console.log()` | 개발자 도구 콘솔에 출력, 멈추지 않음 | **디버깅 · 값 확인** |
| `` `문장 ${값}` `` | 문자열 안에 값을 끼워 넣기 | `+`로 이어 붙이는 것보다 읽기 쉽다 |

- `alert`가 떠 있는 동안에는 다음 줄의 `console.log`도 실행되지 않는다 → JS는 **한 줄씩 순서대로** 실행된다.
- 보충 : 백엔드(FastAPI)에서 `print()`로 값을 확인하던 것이 프론트엔드에서는 `console.log()`다.

## 3. 변수 — let · const · var

```js
let radius = 10;          // 다시 대입 가능
const TAX_RATE = 0.1;     // 다시 대입 불가
TAX_RATE = 0.2;           // ❌ TypeError: Assignment to constant variable.
```

| 키워드 | 다시 대입 | 쓰는 곳 |
| --- | --- | --- |
| `const` | 불가 | **기본으로 사용** — 바뀌지 않는 값 |
| `let` | 가능 | 값이 바뀌어야 할 때만 (합계, 반복 변수) |
| `var` | 가능 | 옛 방식. 같은 이름으로 다시 선언해도 에러가 없어 실수가 생기기 쉽다 → 쓰지 않는다 |

- **`const`를 기본으로** 쓰고, 다시 대입해야 할 때만 `let`으로 바꾼다. 코드를 읽는 사람이 "이 값은 안 바뀐다"는 것을 바로 알 수 있다.
- 상수 이름은 `TAX_RATE`처럼 대문자 + 밑줄로 쓰는 관례가 있다.

## 4. 자료형과 typeof

| 자료형 | 예 | `typeof` 결과 |
| --- | --- | --- |
| 숫자 | `273`, `3.14` | `'number'` |
| 문자열 | `'안녕'`, `"안녕"` | `'string'` |
| 불 | `true`, `false` | `'boolean'` |
| 배열 · 객체 | `[1, 2]`, `{a: 1}` | `'object'` |
| 함수 | `function () {}` | `'function'` |
| 값 없음 | `undefined` | `'undefined'` |

## 5. 문자열 + 숫자 — 자동 형 변환

```js
console.log('10' + 5);           // '105' : + 는 한쪽이 문자열이면 '연결'
console.log('10' - 5);           // 5     : - * / 는 숫자로 바꿔 '계산'
console.log('10' / 5);           // 2
console.log(Number('10') + 5);   // 15    : 직접 숫자로 바꾼 뒤 더하기
console.log('가' + '나' + 10 + 105 + 'Number' + true);  // '가나10105Numbertrue' : 앞에서부터 차례로 연결
```

- `+`만 두 가지 뜻(덧셈 · 연결)을 가져서 생기는 문제다.
- **입력창(`<input>`)에서 받은 값은 전부 문자열**이다. 더하기 전에 `Number()`로 바꾸지 않으면 `'1' + '2' = '12'`가 된다.

## 6. 0.1 + 0.2 는 왜 0.3 이 아닐까

```js
console.log(0.1 + 0.2);                          // 0.30000000000000004
console.log((0.1 + 0.2).toFixed(2));             // '0.30' (문자열!)
console.log(Math.round((0.1 + 0.2) * 100) / 100); // 0.3   (숫자)
console.log(Math.abs((0.1 + 0.2) - 0.3) < Number.EPSILON);  // true : 실수 비교는 '충분히 가까운가'로
console.log(1/3 + 1/3 + 1/3);                    // 1 : 오차가 항상 보이는 건 아니다
```

- 컴퓨터는 소수를 **2진수**로 저장하는데, 0.1은 2진수로 끝나지 않는 무한소수라 가장 가까운 값으로 반올림해 저장한다. 그 작은 오차가 계산 결과에 드러난다.
- `1/3 + 1/3 + 1/3`처럼 반올림 오차가 우연히 상쇄되면 정확히 `1`로 보이기도 한다 → "가끔 틀리는 것"이라 더 위험하다.
- 실수끼리 `===`로 비교하지 않는다. 차이가 `Number.EPSILON`(아주 작은 수)보다 작은지로 비교한다.
- **금액**은 원 단위 정수로 계산하거나 `Math.round`로 반올림한다. `toFixed()`는 결과가 **문자열**이라 다시 계산에 쓰면 `+`가 연결이 되어 버린다.
- 보충 : 이는 JS만의 문제가 아니라 IEEE 754 부동소수점을 쓰는 모든 언어(Python 포함)의 공통 현상이다. [컴퓨터 구조 ch02](../../computer-architecture-os/2026-09-20-ch02-data-representation.md)의 0과 1로 숫자 표현하기와 연결된다.

## 7. 실습에서 확인한 점

- 파일 끝에 `alert`를 하나 더 넣어 두 번 띄워 봤다. 경고창을 닫아야 다음 코드가 실행된다 → 출력 확인은 콘솔로.
- `const TAX_RATE`에 다시 대입하는 줄을 넣어 콘솔 에러를 확인한 뒤 주석 처리했다.
- **결제 금액 계산을 틀렸다** : `total = (price + price) * TAX_RATE`로 써서 `6000`이 나왔다. 완성 기준은 `33000`.
  - 올바른 식은 `price + price * TAX_RATE` (가격 + 세금). 곱셈이 덧셈보다 먼저 계산되므로 괄호가 필요 없다.
  - 문장("가격에 세금을 더한다")을 **식으로 옮기기 전에 숫자 하나로 손계산**(30000 + 3000 = 33000)을 먼저 해 두면 바로 잡을 수 있었다.
- 같은 줄의 `total`은 `let` 없이 대입해서 **선언하지 않은 변수**가 됐다. 브라우저는 에러 없이 전역 변수를 만들어 버리므로, 반드시 `const` · `let`으로 선언한다.
- → `let total = price + price * TAX_RATE;`로 고쳐 `결제 금액 : 33000` · `바뀐 가격 : 50000`이 완성 기준과 일치하는 것을 확인했다.
- `0.1 + 0.2` 오차를 확인한 뒤 해결 방법 4가지(`toFixed`, `Math.round`, 정수로 계산, `EPSILON` 비교)를 직접 비교해 봤다.

## 8. 예측하고 확인할 질문

> 답을 먼저 말해 보고 펼쳐서 확인한다.

<details>
<summary>Q1. 실무에서 alert 와 console.log 는 각각 언제 쓸까?</summary>

`console.log`는 개발 중 값 확인(디버깅)에 쓰고, 배포 전에 지운다. `alert`는 화면 전체를 멈추고 디자인을 바꿀 수 없어 실제 서비스에서는 거의 쓰지 않는다. 사용자 알림은 HTML 요소(모달, 토스트)로 만든다.
</details>

<details>
<summary>Q2. let 과 const 중 기본으로 무엇을 쓰는 것이 좋을까?</summary>

`const`. 다시 대입할 일이 있을 때만 `let`을 쓴다. 실수로 값을 덮어쓰는 것을 에러로 막아 준다.
</details>

<details>
<summary>Q3. 입력창 두 개에 1 과 2 를 입력해 더했더니 12 가 나왔다. 왜?</summary>

`input.value`는 항상 **문자열**이라 `'1' + '2'`가 연결됐다. `Number(input.value)`로 바꾼 뒤 더한다.
</details>

## 9. 다음 단계

- [JavaScript 기초 2](2026-12-14-02-js-condition.md) : 조건에 따라 다른 코드 실행하기 — if · else if · 논리 연산자

### 참고 자료

- [MDN — let](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/let) · [const](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/const)
- [MDN — 템플릿 리터럴](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Template_literals)
- [MDN — Number.EPSILON](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Number/EPSILON)
