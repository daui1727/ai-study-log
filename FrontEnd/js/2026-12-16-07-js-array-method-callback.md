# JavaScript 콜백 2 — 배열 메서드 (map · filter · reduce · sort · find)와 체이닝

> **학습일** 2026-12-16
> **키워드** `map` `filter` `reduce` `누적값` `초기값` `그룹별 합계` `sort` `비교 콜백` `localeCompare` `[...arr]` `find` `findIndex` `some` `every` `메서드 체이닝` `Object.entries` `slice` `console.table`

> 💡 **이 단원의 핵심** : 배열 메서드는 **"무엇을 돌려주는가"** 로 구분하면 헷갈리지 않는다. 새 배열을 돌려주는 메서드는 이어 붙일 수 있고(체이닝), 그러면 `filter → map → sort → reduce`가 **데이터 처리 파이프라인**이 된다. 콜백에 `isPaid` · `toSettlement` 같은 이름을 붙이니 코드가 요구사항 문장처럼 읽혔다.

## 1. 학습 목표

- 객체 배열에 `map` · `filter`를 써서 필요한 데이터만 만들고 고른다.
- `reduce`로 합계 · 최댓값 · 그룹별 합계 · 개수 세기를 한다.
- `sort` 비교 콜백 규칙과 "원본을 바꾼다"는 함정을 안다.
- 메서드를 체이닝해 정산 리포트를 만든다.

> 실습 파일 04 ~ 07 (`JS_콜백함수_실습`)의 TODO와 "생각해 보기"를 모두 작성했다.

## 2. 한눈에 보는 배열 메서드

| 메서드 | 콜백이 return 하는 것 | 메서드가 return 하는 것 | 원본 |
|---|---|---|---|
| `forEach` | (안 씀) | `undefined` | 그대로 |
| `map` | 바꾼 값 | 새 배열 (길이 같음) | 그대로 |
| `filter` | 참 / 거짓 | 새 배열 (길이 ≤) | 그대로 |
| `reduce` | 다음 누적값 | **누적값 하나** (숫자 · 객체 · 무엇이든) | 그대로 |
| `sort` | 음수 / 0 / 양수 | **같은 배열** | ⚠️ **바뀜** |
| `find` | 참 / 거짓 | 첫 번째 **요소** (없으면 `undefined`) | 그대로 |
| `findIndex` | 참 / 거짓 | 첫 번째 **위치** (없으면 `-1`) | 그대로 |
| `some` | 참 / 거짓 | 하나라도 참이면 `true` | 그대로 |
| `every` | 참 / 거짓 | 모두 참이어야 `true` | 그대로 |

## 3. map · filter — 객체 배열 다루기 (실습 04)

```js
const averages = students.map(s => {
  const avg = (s.kor + s.eng + s.math) / 3;
  return { name: s.name, avg: Math.round(avg * 10) / 10 };   // 필요한 속성만 담은 새 객체
});

const toGrade = avg => avg >= 90 ? 'A' : avg >= 80 ? 'B' : avg >= 70 ? 'C' : avg >= 60 ? 'D' : 'F';
// 실습에서는 if ~ else if 로 작성 — 위에서부터 검사하므로 하한만 비교하면 된다

const labels = averages.map(a => a.name + '(' + toGrade(a.avg) + ')');   // 콜백 안에서 다른 함수 재사용
const passed = averages.filter(a => a.avg >= 70);
console.log('합격자 ' + passed.length + '명 : ' + passed.map(a => a.name).join(', '));
```

- **조건이 복잡한 콜백은 이름 있는 함수로 뺀다.** `toGrade`를 따로 두니 `map` 콜백은 한 줄로 남고, 등급 기준이 바뀌어도 `toGrade`만 고친다.
- `map(a => ({ 이름: a.name }))` — 객체를 바로 return 할 때는 `( )`로 감싼다 ([기초 4](2026-12-14-04-js-function-callback-object.md)에서 배운 규칙).

## 4. reduce — 배열을 값 하나로 접기 (실습 05)

```js
//                     (누적값, 현재 요소) => 다음 누적값,  초기값
const total = orders.reduce((sum, o) => sum + o.price * o.qty, 0);   // 54,500

// 초기값 없이 : 첫 요소가 max 로 시작, 두 번째 요소부터 콜백 실행
const biggest = orders.reduce((max, o) => (o.price * o.qty > max.price * max.qty ? o : max));

// 초기값을 빈 객체로 → 그룹별 합계
const byCategory = orders.reduce((acc, o) => {
  acc[o.category] = (acc[o.category] || 0) + o.price * o.qty;   // 처음 나온 키는 undefined → 0 부터
  return acc;                                                    // ⚠️ 빠뜨리면 다음 acc 가 undefined
}, {});
// { 커피: 32500, 디저트: 16500, 음료: 5500 }
```

| `[1, 2, 3].reduce((sum, n) => sum + n, 0)` | sum | n | return |
|---|---|---|---|
| 1회 | 0 (초기값) | 1 | 1 |
| 2회 | 1 | 2 | 3 |
| 3회 | 3 | 3 | **6** ← 최종 결과 |

- **그룹별 합계와 개수 세기는 같은 패턴**이다. 금액 대신 `1`을 더하면 `{ 아메리카노: 2, 카페라떼: 1, … }` 개수 세기가 된다.
- `acc[o.category]` — 키가 변수이므로 점 표기가 아닌 **대괄호 표기**.
- 객체 결과는 `Object.entries(obj)`로 `[키, 값]` 배열로 바꾸면 다시 `map` · `sort`를 쓸 수 있다.

## 5. sort · find · some · every (실습 06)

```js
const byPrice  = [...products].sort((a, b) => a.price - b.price);       // 오름차순
const byRating = [...products].sort((a, b) => b.rating - a.rating || a.price - b.price);
//                                    1순위 : 평점 높은 순      평점이 같으면(0 = falsy) → 2순위 : 가격
const byName   = [...products].sort((a, b) => a.name.localeCompare(b.name, 'ko'));   // 문자열은 빼기 대신

const pick     = products.find(p => p.price <= 50000 && p.rating >= 4.5);  // 요소 하나
const camIndex = products.findIndex(p => p.name === '웹캠');               // 5
products.some(p => p.stock === 0);       // true  : 하나라도
products.every(p => p.rating >= 4.0);    // false : 전부
```

| 비교 콜백 `(a, b)`의 return | 결과 |
|---|---|
| 음수 | `a`가 앞 |
| 0 | 순서 유지 |
| 양수 | `b`가 앞 |

> **외우는 법** : `a - b` = 오름차순, `b - a` = 내림차순.

- ⚠️ **`sort`는 원본을 바꾼다.** `[...products]`로 **복사본을 정렬**해야 원본 순서가 유지된다. 실습 마지막에 `products[0].name`이 여전히 `'무선 마우스'`인 것으로 확인했다.
- ⚠️ **비교 콜백 없이 숫자를 정렬하면** 문자열 사전순이 된다. `[10, 9, 100, 1].sort()` → `[1, 10, 100, 9]`.
- `||` 로 정렬 기준 2개 : 앞의 차이가 `0`(falsy)일 때만 뒤의 비교로 넘어간다.
- `localeCompare(…, 'ko')`로 이름순을 정렬하면 한글이 영문보다 앞에 와서 `USB 허브`가 마지막이었다.

## 6. 메서드 체이닝 — 주문 정산 리포트 (실습 07)

```js
const isPaid       = o => o.status === 'paid';
const toSettlement = o => {
  const fee = Math.round(o.amount * FEE_RATE);      // 32000 × 0.033 = 1056
  return { 주문번호: o.id, 고객: o.customer, 결제금액: o.amount, 수수료: fee, 정산금액: o.amount - fee };
};
const byAmountDesc = (a, b) => b.결제금액 - a.결제금액;

const settled = orders.filter(isPaid).map(toSettlement).sort(byAmountDesc);   // 거르고 → 바꾸고 → 정렬
//                     ↑ "결제 완료만 골라 정산 형태로 바꾸고 금액 순으로" — 요구사항이 그대로 읽힌다

const summary = settled.reduce((acc, s) => {
  acc.count += 1; acc.amount += s.결제금액; acc.fee += s.수수료; acc.net += s.정산금액;
  return acc;
}, { count: 0, amount: 0, fee: 0, net: 0 });        // 누적값을 객체로 → 합계 4개를 한 번에

const top3 = Object.entries(byCustomer)             // { 이영희: 77000, … } → [['이영희', 77000], …]
  .sort((a, b) => b[1] - a[1])
  .slice(0, 3);
```

- **체이닝 순서가 중요하다.** `filter`를 먼저 해야 한다. `.map(toSettlement).filter(isPaid)`로 바꾸면 새 객체에는 `status`가 없어서 **빈 배열**이 된다. 거르기를 먼저 하면 불필요한 변환도 줄어든다.
- `.sort()`를 체인 중간에 써도 원본 `orders`는 안전하다. 앞의 `filter` · `map`이 **이미 새 배열**을 만들었기 때문이다.
- 콜백에 이름을 붙이면 재사용도 쉽다. `'pending'`도 예상 매출로 보고 싶으면 `isPaid` 하나만 바꾸면 나머지 파이프라인은 그대로다.

## 7. 실습에서 확인한 점

- **04 ~ 07의 계산 결과는 모두 완성 기준과 일치**한다 (Node로 실행해 비교): 총 매출 54,500원, 결제 249,000원 · 수수료 8,217원 · 정산 240,783원, 고객 TOP 3 이영희 77,000원 / 정다은 76,000원 / 김철수 73,000원.
- **07의 출력 문구는 완성 기준과 다르다.** 문자열을 `+`로 이어 붙이면서 띄어쓰기가 빠졌다.

  | | 출력 |
  |---|---|
  | 완성 기준 | `결제 완료 6건 · 결제 249,000원 · 수수료 8,217원 · 정산 240,783원` |
  | 내 코드 | `결제 완료6건 · 결제249,000원· 수수료8,217원 · 정산240,783원` |

  → 긴 문장은 `+` 연결보다 **템플릿 문자열**이 실수가 적다. 결과 모양 그대로 쓰고 값 자리에만 `${}`를 넣는다.
  ```js
  console.log(`결제 완료 ${summary.count}건 · 결제 ${won(summary.amount)} · 수수료 ${won(summary.fee)} · 정산 ${won(summary.net)}`);
  ```
  장바구니 실습의 라벨 실수에 이어 두 번째다. **숫자뿐 아니라 출력 문구도 완성 기준과 한 글자씩 대조**하는 습관이 필요하다.

## 8. 예측하고 확인할 질문

<details>
<summary>Q1. reduce 에서 초기값 0 을 빼면 총 매출은 어떻게 될까?</summary>

첫 주문 **객체**가 `sum`의 시작값이 된다. `객체 + 숫자`는 문자열 연결이라 `'[object Object]10000…'` 같은 이상한 문자열이 나오고, 첫 주문 금액(13,500원)은 계산에서 빠진다.
→ 누적값과 요소의 자료형이 다르면 **초기값을 꼭 준다.** (최댓값 찾기처럼 누적값도 요소인 경우에만 생략)
</details>

<details>
<summary>Q2. map · filter 로 할 일을 reduce 하나로 할 수 있는데, 왜 map · filter 를 쓸까?</summary>

이름만 봐도 의도(map = 변환, filter = 선별)가 드러나 읽기 쉽고, `return acc` 누락 같은 실수 여지가 적다. `reduce`는 "값 하나로 모을 때"에 쓴다.
</details>

<details>
<summary>Q3. find 결과가 undefined 일 때 pick.name 을 출력하면?</summary>

`TypeError: Cannot read properties of undefined`. `if (pick) { … }`로 먼저 확인하거나 `pick?.name ?? '없음'`으로 대비한다 ([기초 3](2026-12-14-03-js-array-loop.md)의 `?.`).
</details>

<details>
<summary>Q4. 평균 → 합격자 → 이름만, 세 단계를 한 줄로 쓸 수 있을까?</summary>

`students.map(평균 계산).filter(a => a.avg >= 70).map(a => a.name)` — 각 메서드가 새 배열을 return 하므로 이어 쓸 수 있다.
</details>

<details>
<summary>Q5. 과목이 10개로 늘면 평균 계산을 어떻게 바꿀까?</summary>

점수를 `scores: [95, 88, …]` 배열로 두고 `scores.reduce((sum, n) => sum + n, 0) / scores.length`로 계산하면 과목 수와 상관없이 동작한다.
</details>

## 9. 다음 단계

- [장바구니 계산기](2026-12-14-05-js-cart-total.md)의 for 문 `subtotal`을 `reduce` 한 줄로 바꿔 본다.
- [콜백 3 — 이벤트 리스너](2026-12-16-08-js-event-listener.md) : 콜백을 "내가" 아니라 **브라우저가** 부르는 경우.

### 참고 자료

- [MDN — Array.prototype.reduce()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [MDN — Array.prototype.sort()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [MDN — Array.prototype.find()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/find)
- [MDN — Object.entries()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Object/entries)
- [MDN — String.prototype.localeCompare()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
