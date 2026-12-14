# JavaScript 기초 3 — 배열과 반복문

> **학습일** 2026-12-14
> **키워드** `배열` `인덱스` `length` `push` `includes` `undefined` `?.` `중첩 배열` `for` `while` `누적 변수` `중첩 반복` `break` `continue` `무한 반복`

> 💡 **이 단원의 핵심** : 배열과 반복문은 한 쌍이다. 인덱스는 **0부터 `length - 1`까지**, 반복 조건은 숫자 대신 **`i < arr.length`**. 이 두 줄이 몸에 배면 배열 관련 실수의 대부분이 사라진다.

## 1. 학습 목표

- 배열을 만들고 인덱스로 요소를 읽고 바꾼다.
- `length`로 개수와 마지막 요소를 구하고, `push` · `includes`를 쓴다.
- `for` · `while`로 합계를 누적하고 배열을 순회한다.
- `break`로 원하는 값을 찾으면 반복을 끝낸다.

## 2. 배열 기본

```js
const cart = ['키보드', '마우스', '모니터'];

cart[0];                     // '키보드'     : 인덱스는 0 부터
cart[1] = '무선 마우스';      // 요소 바꾸기 (const 여도 '안의 값'은 바꿀 수 있다)
cart.length;                 // 3
cart.push('USB 허브');       // 끝에 추가 → length 4
cart[cart.length - 1];       // 'USB 허브'  : 마지막 요소는 길이와 상관없이 이 식으로
cart.includes('모니터');     // true        : 들어 있는지
```

| 코드 | 결과 | 기억할 것 |
| --- | --- | --- |
| `arr[i]` | 요소 | 범위는 `0` ~ `length - 1` |
| `arr.length` | 개수 | 마지막 인덱스보다 1 크다 |
| `arr.push(값)` | 끝에 추가 | 원본 배열이 바뀐다 |
| `arr.includes(값)` | `true` / `false` | 글자 하나만 달라도 false (`'무선마우스'` ≠ `'무선 마우스'`) |
| `arr[없는 번호]` | `undefined` | **에러가 아니다** |

- `const` 배열도 `push` · 요소 변경이 된다. `const`가 막는 것은 **변수에 다른 배열을 다시 대입**하는 것뿐이다.

### 없는 인덱스 — undefined 와 에러의 차이

```js
cart[10];               // undefined : 읽기만 하면 에러가 아니다
cart[10].length;        // ❌ TypeError : undefined 의 속성을 읽으려 하면 그때 에러
cart[10]?.length;       // undefined : 옵셔널 체이닝 — 값이 없으면 멈추고 undefined
```

`undefined`가 조용히 흘러가다가 **나중에 다른 곳에서** 에러가 난다. 에러 위치와 원인 위치가 다를 수 있다는 것을 기억한다.

### 배열 안의 배열

```js
const array = [273, '문자열', true, [32, 103, [100, 200]]];
array.length;       // 4 : 안쪽 배열은 요소 1개로 센다
array[3][1];        // 103
array[3][2][0];     // 100 : 바깥부터 한 단계씩 들어간다
```

- 배열에는 자료형이 섞여도 된다. 하지만 실무에서는 **같은 모양의 값**(예 : 상품 객체들)을 담는 것이 일반적이다.
- `alert(배열)`은 요소를 쉼표로 이어 문자열로 보여 준다 (객체는 `[object Object]`). 구조를 보려면 `console.log`.

## 3. 반복문

### for — 횟수를 알 때, 배열 순회

```js
let sum = 0;                              // 누적 변수는 반복문 '밖'에서
for (let i = 1; i <= 100; i++) {          // 초기식 → 조건 → 본문 → 증감 → 조건 → …
  sum += i;
}
console.log(sum);                          // 5050

for (let i = 0; i < cart.length; i++) {   // i < 3 처럼 숫자를 쓰지 않는다
  console.log((i + 1) + '번째 상품 : ' + cart[i]);
}
```

- 합계 변수를 반복문 **안에서** `0`으로 선언하면 매 회차 초기화되어 마지막 값만 남는다.
- 반복문 안에 `if`를 넣으면 조건에 맞는 것만 처리한다 : `if (i % 2 === 0) even += i;` → 짝수 합 2550.

### while — 언제 끝날지 모를 때

```js
let n = 1;
while (n <= 9) {
  console.log(`2 x ${n} = ${2 * n}`);
  n++;                     // ⚠ 빠뜨리면 조건이 영원히 참 → 무한 반복, 브라우저가 멈춘다
}
```

| 문법 | 쓰는 곳 |
| --- | --- |
| `for` | 반복 횟수를 알 때, 배열 순회 |
| `while` | 조건이 언제 끝날지 모를 때 |
| `break` | 반복을 **즉시 끝냄** |
| `continue` | **이번 회차만** 건너뜀 |

### break — 찾으면 멈춘다

```js
const numbers = [7, 10, 3, 9, 12];
for (let i = 0; i < numbers.length; i++) {
  if (numbers[i] % 3 === 0) {
    console.log('처음 나오는 3의 배수 :', numbers[i]);   // 3
    break;                                              // 9, 12 는 검사하지 않음
  }
}
```

### 중첩 반복 — 별 찍기

```js
for (let line = 1; line <= 4; line++) {        // 바깥 : 줄
  let stars = '';                               // 줄마다 새로 시작
  for (let star = 0; star < line; star++) {    // 안쪽 : 그 줄의 별 개수
    stars += '*';
  }
  console.log(stars);                           // * / ** / *** / ****
}
```

## 4. 실습에서 확인한 점

- `cart[10]`은 `undefined`지만 `cart[10].length`는 에러가 나는 것을 직접 확인했다. 그래서 길이 검사(`if (10 < cart.length)`)와 옵셔널 체이닝(`cart[10]?.length`) 두 가지 방어 방법을 써 봤다.
- 과제의 `[32, 103]` 대신 한 단계 더 넣은 `[32, 103, [100, 200]]`을 만들어 `array[3][2][0]`으로 꺼내 봤다.
- 별 삼각형 과제를 응용해 **가운데 정렬 트리**도 만들었다. 한 줄 = (빈칸 `4 - line`개) + (별 `2 × line - 1`개).
  ```
     *
    ***
   *****
  *******
  ```
  → 모양을 바로 코드로 옮기기보다 **줄 번호와 개수의 관계를 표로 먼저** 적으면(1줄 : 빈칸 3 · 별 1, 2줄 : 빈칸 2 · 별 3 …) 식이 보인다.

## 5. 예측하고 확인할 질문

<details>
<summary>Q1. cart[cart.length] 에 값을 넣으면?</summary>

마지막 다음 칸에 값이 들어가 **`push`와 같은 효과**가 난다. 하지만 `cart[10] = 'x'`처럼 멀리 떨어진 번호에 넣으면 그 사이가 빈 칸(empty)으로 채워지므로, 추가는 `push`를 쓴다.
</details>

<details>
<summary>Q2. 1초 동안 while 로 count++ 만 반복하는 예제를 실행하면 화면은?</summary>

수백만 ~ 수천만 번 반복하는 동안 **브라우저 화면이 완전히 멈춘다.** JS는 한 번에 한 가지 일만 하므로 반복이 끝나야 화면을 그린다. 시간을 기다릴 때는 `setTimeout`을 쓴다.
</details>

<details>
<summary>Q3. for 와 while 은 각각 언제 쓰면 좋을까?</summary>

반복 횟수나 범위를 알면 `for` (배열 순회, 1 ~ 100). "사용자가 그만할 때까지", "조건이 바뀔 때까지"처럼 끝을 모르면 `while`.
</details>

## 6. 다음 단계

- [JavaScript 기초 4](2026-12-14-04-js-function-callback-object.md) : 코드를 묶어 재사용하기 — 함수, 화살표 함수, 콜백, 객체

### 참고 자료

- [MDN — Array](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN — 루프와 반복](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Loops_and_iteration)
- [MDN — 옵셔널 체이닝](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
