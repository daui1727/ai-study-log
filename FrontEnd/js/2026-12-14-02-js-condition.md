# JavaScript 기초 2 — 조건문과 논리 연산자

> **학습일** 2026-12-14
> **키워드** `if` `else` `else if` `중첩 if` `비교 연산자` `===` `==` `&&` `||` `!` `%` `Date` `getHours` `getMonth` `getDay` `getDate` `NaN` `parseInt`

> 💡 **이 단원의 핵심** : `else if`는 **위에서부터 처음 참인 블록 하나만** 실행한다. 그래서 조건의 **순서**가 곧 로직이다. 그리고 비교는 항상 `===`.

## 1. 학습 목표

- `if` · `else` · `else if`의 실행 흐름을 설명하고, 중첩 if를 `else if`로 바꿔 읽기 쉽게 만든다.
- `&&` · `||`로 여러 조건을 묶는다.
- `Date`로 현재 시각 · 월 · 요일을 가져오고, 각 메서드의 값 범위를 정확히 안다.

## 2. if · else · else if

```js
const hours = new Date().getHours();

if (hours < 12) {
  console.log(hours + '시 → 오전');
} else {                              // 조건을 한 번만 검사, 둘 중 '하나만' 실행이 보장됨
  console.log(hours + '시 → 오후');
}
```

`if`를 두 개(`hours < 12`, `12 <= hours`) 쓰는 것보다 `if ~ else`가 낫다. 조건을 두 번 쓰면 경계값을 실수할 수 있고, 둘 다 실행되거나 둘 다 안 되는 경우가 생길 수 있다.

### 중첩 if → else if

```js
// ❌ 중첩 if : 결과는 같지만 들여쓰기가 계속 깊어진다
if (hours < 5) { … } else { if (hours < 7) { … } else { if (hours < 9) { … } } }

// ✅ else if : 같은 결과, 한눈에 읽힌다
if (hours < 5)       { console.log('잠을 자렴'); }
else if (hours < 7)  { console.log('준비'); }
else if (hours < 9)  { console.log('출근'); }
else                 { console.log('업무'); }
```

### 순서가 로직이다 — 점수 → 학점

```js
const score = 85;
let grade;
if (score >= 90)      grade = 'A';
else if (score >= 80) grade = 'B';   // 여기서 멈춤 → 아래는 검사하지 않음
else if (score >= 70) grade = 'C';
else                  grade = 'F';
```

순서를 거꾸로(`>= 70`부터) 쓰면 85점이 첫 조건 `>= 70`에서 걸려 **C**가 된다. 범위 조건은 **큰 기준부터** 쓴다.

## 3. 연산자

| 연산자 | 의미 | 예 |
| --- | --- | --- |
| `===` · `!==` | 값과 **자료형까지** 같은지 / 다른지 | `'7' === 7` → `false` |
| `==` · `!=` | 자료형을 맞춰 바꾼 뒤 비교 | `'7' == 7` → `true` (예상 밖 결과가 많아 쓰지 않는다) |
| `&&` | 그리고 (둘 다 참) | `3 <= month && month <= 5` |
| `\|\|` | 또는 (하나라도 참) | `day === 0 \|\| day === 6` |
| `!` | 부정 | `!isMember` |
| `%` | 나머지 | `number % 2 === 0` → 짝수 |

```js
// ❌ 3 <= month <= 5  → (3 <= month) 가 먼저 true/false 가 되고, true <= 5 → 1 <= 5 → 항상 true
// ✅ 3 <= month && month <= 5
```

## 4. Date — 값의 범위를 외워 둘 것

```js
const date = new Date();
date.getFullYear();    // 2026
date.getMonth() + 1;   // 0 ~ 11 → 실제 월은 +1
date.getDate();        // 1 ~ 31 (날짜)
date.getDay();         // 0 ~ 6  (요일, 0 = 일요일)
date.getHours();       // 0 ~ 23 (그대로 쓰면 된다)
```

| 메서드 | 값 | 함정 |
| --- | --- | --- |
| `getMonth()` | 0 ~ 11 | **+1** 해야 실제 월 |
| `getDate()` | 1 ~ 31 | 이름이 '날짜' |
| `getDay()` | 0 ~ 6 | 이름이 'Day'지만 **요일**. 날짜를 구하려고 쓰면 틀린다 |
| `getHours()` | 0 ~ 23 | 24시간제 그대로. +1 하지 않는다 |

> 교안 예제(`condition_getDate.html`)도 `getDay()`로 '일'을 구하려는 실수가 있었다. 이름만 보고 짐작하지 말고 MDN에서 반환값 범위를 확인한다.

## 5. 보충 — NaN

```js
parseInt('85');        // 85    : 문자열 → 정수
Math.sqrt(-1);         // NaN   : 숫자로 표현할 수 없는 결과
typeof NaN;            // 'number' : '숫자 타입'에 속한 특별한 값
NaN === NaN;           // false : 자기 자신과도 같지 않다
NaN + 5;               // NaN   : 한 번 생기면 계산 전체로 퍼진다
Number.isNaN(Number('abc'));   // true : NaN 인지 확인하는 올바른 방법
```

- `prompt`나 입력창 값을 `Number()`로 바꿨는데 숫자가 아니면 `NaN`이 된다. `if (x === NaN)`은 **항상 false**라서 검사가 안 된다 → `Number.isNaN(x)`.

## 6. 실습에서 확인한 점

- 시간대 · 학점 · 계절 · 짝홀 · 주말 판별을 모두 작성했다. 계절은 `&&`, 주말은 `||`, 짝홀은 `%`를 썼다.
- 학점에 D 구간(`>= 60`)을 추가해 봤고, `prompt`로 점수를 입력받는 버전도 주석으로 남겨 두었다.
- **`getHours()`에 "+1 해야 함"이라고 메모했던 것은 잘못이었다.** +1이 필요한 것은 0부터 시작하는 `getMonth()`뿐이다. 0 ~ 23시는 그대로 맞다. (실습 파일 주석도 바로잡았다)
  → 비슷하게 생긴 메서드는 **범위를 표로 한 번에 정리**해 두어야 섞이지 않는다 (위 4번 표).
- `NaN`의 성질(`typeof`가 number, 자기 자신과도 같지 않음)을 콘솔로 직접 확인했다.

## 7. 예측하고 확인할 질문

<details>
<summary>Q1. '7' == 7 과 '7' === 7 의 결과는?</summary>

`true`와 `false`. `==`는 자료형을 맞춘 뒤 비교하고, `===`는 자료형까지 비교한다. `0 == ''`, `null == undefined`처럼 예상하기 어려운 `true`가 많아서 **항상 `===`** 를 쓴다.
</details>

<details>
<summary>Q2. 오늘이 일요일인지 알고 싶어서 date.getDate() === 0 으로 검사했다. 맞을까?</summary>

틀리다. `getDate()`는 날짜(1 ~ 31)라 0이 될 수 없다. 요일은 `getDay()`이고, 일요일이 `0`이다.
</details>

<details>
<summary>Q3. 같은 결과를 내는 중첩 if 와 else if 중 어느 쪽이 좋을까?</summary>

`else if`. 들여쓰기가 깊어지지 않아 조건 목록이 한눈에 보이고, 조건을 추가 · 삭제하기도 쉽다.
</details>

## 8. 다음 단계

- [JavaScript 기초 3](2026-12-14-03-js-array-loop.md) : 여러 값을 담고 반복하기 — 배열과 반복문

### 참고 자료

- [MDN — if...else](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/if...else)
- [MDN — 동등 비교 및 동일성](https://developer.mozilla.org/ko/docs/Web/JavaScript/Equality_comparisons_and_sameness)
- [MDN — Date](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Date)
