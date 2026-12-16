# JavaScript 콜백 실무 과제 — 배달 앱 주문 처리 (비동기 심화 · Promise.all)

> **학습일** 2026-12-16
> **키워드** `이벤트 루프` `setTimeout 순서` `에러 우선 콜백` `실패 조건 순서` `undefined vs falsy` `콜백 지옥` `promisify` `async · await` `try · catch` `Promise.all` `구조 분해` `순차 vs 동시`

> 💡 **이 과제의 핵심** : [콜백 4](2026-12-16-09-js-async-callback.md)에서 배운 비동기 흐름을 "배달 앱"이라는 실무 상황에 옮긴다. 새로 더해지는 것은 두 가지다. 실패 원인이 **여러 개**일 때 **검사 순서**, 그리고 서로 기다릴 필요가 없는 요청을 **`Promise.all`로 동시에** 보내 시간을 줄이는 것. "무엇을 기다려야 하고 무엇은 기다리지 않아도 되는가"를 판단하는 연습이다.

> 📝 **상태 : 아직 풀지 않은 과제** (`async_delivery_pratice.html`, TODO 1 ~ 9 비어 있음)
> 이 노트는 **풀기 전에** 무엇을 연습하는 과제인지, 어디서 막힐지를 먼저 정리한 것이다. 아래 질문의 답은 접어 두었으니 **예상을 먼저 적고** 코드를 작성한 뒤 펼쳐서 비교한다. 다 풀면 "6. 풀고 나서 확인할 것"을 채운다.

## 1. 상황과 학습 목표

배달 앱의 주문 기능을 맡았다. 서버 API가 아직 없어서 `setTimeout(…, 300)`으로 응답 지연을 흉내 낸다. 예전 개발자가 콜백으로 짠 주문 흐름을 `async/await`로 옮기고, 가게 상세 화면의 로딩 속도도 줄인다.

- "버튼 클릭 → 로딩 표시 → 서버 응답" 순서를 이벤트 루프로 설명한다.
- 실패 원인이 여러 가지인 비동기 함수를 에러 우선 콜백으로 작성한다.
- 4단계 주문 흐름을 콜백 중첩으로 쓴 뒤 `promisify` + `async/await` + `try/catch`로 바꾼다.
- 서로 기다릴 필요가 없는 요청은 `Promise.all`로 동시에 보낸다.

## 2. 실습 09와 비교 — 무엇이 늘었나

| | 실습 09 (온라인 쇼핑) | 이 과제 (배달 앱) |
|---|---|---|
| 실행 순서 | `setTimeout(0)` 1개 | `setTimeout(0)`과 `setTimeout(100)` — **타이머끼리의 순서**까지 |
| 실패 원인 | 회원 없음 1가지 | 가게 없음 · 영업 전 **2가지** → 검사 순서가 중요 |
| 주문 단계 | 재고 → 결제 → 배송 (3단계) | 장바구니 → 쿠폰 → 결제 → 라이더 (**4단계**) |
| 실패 지점 | 1단계에서만 | 1단계(최소 금액 미달) · 2단계(잘못된 쿠폰) |
| 동시 요청 | 없음 | 가게 · 메뉴 · 리뷰를 **`Promise.all`** 로 |

## 3. 작성 전에 정리한 흐름

```text
part1  콜 스택 : log('1') → setTimeout(4, 100) 맡김 → setTimeout(3, 0) 맡김 → log('2')
       태스크 큐 : 0ms 짜리가 먼저 도착 → '3', 100ms 뒤 → '4'

part3  validateCart ─▶ applyCoupon ─▶ requestPayment ─▶ assignRider      (앞 결과가 있어야 다음)
         orderId 생성      payAmount 계산    orderId · payAmount 사용

part5  getRestaurant ─┐
       getMenu       ─┼─▶ Promise.all ─▶ [가게, 메뉴, 리뷰]                 (서로 필요 없음 → 동시에)
       getReview     ─┘
```

| 판단 기준 | 순차 (`await` 하나씩) | 동시 (`Promise.all`) |
|---|---|---|
| 다음 작업이 앞 결과를 쓰나? | 쓴다 (`orderId`, `payAmount`) | 안 쓴다 |
| 순서가 의미가 있나? | 있다 (검증 전에 결제하면 안 됨) | 없다 |
| 걸리는 시간 | 단계 시간의 **합** | 가장 느린 요청 **하나** |
| 하나가 실패하면 | 그 단계에서 멈춤 | **전체가 실패** (`catch`로) |

## 4. 막히기 쉬운 곳 — 과제 속 💡 힌트 정리

<details>
<summary>Q1. part1 의 4줄은 어떤 순서로 출력될까? (작성 전에 예상)</summary>

`1 → 2 → 3 → 4`. 일반 `console.log`(1, 2)가 콜 스택에서 먼저 끝나고, 타이머 콜백은 그 뒤에 대기열에서 나온다. 타이머끼리는 **예약한 순서가 아니라 시간이 다 된 순서** — 코드에는 `4`(100ms)를 먼저 적었지만 `3`(0ms)이 먼저 나온다.
</details>

<details>
<summary>Q2. getRestaurant 의 두 실패 조건은 어떤 순서로 검사해야 할까?</summary>

**"없는 가게"를 먼저.** `R9`는 `restaurants['R9']`가 `undefined`라서, `open`을 먼저 검사하면 `undefined.open` → `TypeError`.
그리고 실패 콜백을 부른 뒤에는 반드시 **`return`** 으로 빠져나와야 한다. 없으면 아래 코드까지 실행되어 콜백이 **두 번** 불린다 (실패 + 성공).
</details>

<details>
<summary>Q3. part2 에서 R1 · R2 · R9 세 번 호출할 때 콜백은 몇 개 만들어야 할까?</summary>

**하나.** 세 번 모두 같은 처리(에러면 `오류 :`, 아니면 `가게 :`)이므로 [실습 09](2026-12-16-09-js-async-callback.md)의 `printUser`처럼 이름 있는 콜백 하나를 재사용한다.
</details>

<details>
<summary>Q4. "0원 할인" 쿠폰이 생겨도 정상 처리되려면 쿠폰이 없는지 어떻게 검사해야 할까?</summary>

`if (!coupons[code])`는 **틀린 검사**다. `0`은 falsy라서 0원 쿠폰도 "없는 쿠폰"으로 판단한다.
**값이 없는지**를 물어야 한다 — `coupons[code] === undefined` 또는 `!(code in coupons)`.
([콜백 1](2026-12-16-06-js-callback-basics.md)의 truthy · falsy, [기초 2](2026-12-14-02-js-condition.md)의 `===`와 같은 함정)
</details>

<details>
<summary>Q5. part4 의 두 실패 주문은 각각 몇 번째 단계에서 멈출까?</summary>

- `라면 4,500원` : **1단계** 장바구니 확인에서 실패 (최소 주문 10,000원 미달). `1)` 줄도 안 나온다.
- `떡볶이 세트 FREE9999` : 1단계는 통과(`1) 장바구니 확인` 출력, 주문번호 `D-2003` 발급) → **2단계** 쿠폰에서 실패.

`try` 안의 `await`가 reject 되는 순간 **아래 `await`는 실행되지 않고** 바로 `catch`로 간다.
</details>

<details>
<summary>Q6. Promise.all 에 넘기는 배열에는 무엇을 넣어야 할까? 함수 자체? 호출한 결과?</summary>

**호출한 결과(Promise)** 를 넣는다 — `Promise.all([getRestaurantP('R1'), getMenuP('R1'), getReviewP('R1')])`.
콜백은 "나중에 불러 달라고 함수를 맡기는 것"이라 괄호가 없지만, `Promise.all`은 "**이미 출발한 요청들**이 다 끝나길 기다리는 것"이라 괄호를 붙여 **지금 출발**시켜야 한다. 결과는 넣은 순서대로 배열로 오므로 `const [shop, menu, review] = await …` 구조 분해로 받는다.
</details>

<details>
<summary>Q7. part5 를 await 세 번으로 쓰면 몇 ms 걸릴까? part4 는 왜 Promise.all 로 바꿀 수 없을까?</summary>

- `await` 세 번 : 300 + 300 + 300 = **약 900ms**. `Promise.all` : 셋이 동시에 출발하므로 **약 300ms**.
- part4는 다음 단계가 앞 단계 결과(`orderId`, `payAmount`)를 써야 하고, 검증 전에 결제하면 안 되는 **순서가 있는 흐름**이라 동시에 보낼 수 없다.
</details>

<details>
<summary>Q8. part5 에서 R1 을 R2 로 바꾸면?</summary>

`화면 로딩 실패 : 영업 준비 중입니다 : 피자나라 역삼점`. 메뉴 · 리뷰 요청은 실패하지 않아도 **하나라도 reject 되면 `Promise.all` 전체가 reject** 된다. 일부만 실패해도 나머지를 보여 주고 싶다면 `Promise.allSettled`를 쓴다 (보충).
</details>

<details>
<summary>Q9. FREE9999 주문은 실패했는데 주문번호 D-2003 은 이미 쓰였다. 실제 서비스라면 무엇이 문제일까?</summary>

실패한 주문이 번호를 차지해 **번호가 비고**, 실제 서비스라면 재고 · 라이더 같은 자원을 잡아 둔 채 실패할 수도 있다. **값싼 검사(쿠폰 유효성)를 비싼 작업(주문번호 발급, 결제) 앞에** 두는 것이 좋다.
순서를 바꾸기는 `async/await` 쪽이 쉽다 — `await` 두 줄의 순서만 바꾸면 된다. 콜백 방식은 중첩 구조 자체를 다시 짜야 한다.
</details>

## 5. 정답 확인 방법

- 맨 아래 `[실행]` 부분은 수정하지 않는다. part 별 시작 시간을 나눠 출력 순서를 고정해 둔 것이다.
- F12 → Console에서 약 5초 동안 출력되는 결과를 완성 기준과 **한 줄씩** 대조한다. 숫자뿐 아니라 **문구 · 띄어쓰기**까지 비교한다 (장바구니 · 정산 리포트 실습에서 두 번 놓친 부분).
- part5는 소요 시간이 `약 300ms`로 나오는지 확인한다. 900ms가 나오면 동시가 아니라 순차로 기다린 것이다.

## 6. 풀고 나서 확인할 것

- [ ] TODO 1 ~ 9 작성, 완성 기준과 출력 일치
- [ ] part1 순서를 콜 스택 · 태스크 큐 · 이벤트 루프로 말로 설명해 보기
- [ ] 위 Q1 ~ Q9 에 내가 먼저 적은 예상과 실제 결과 비교 — 틀린 것만 아래에 기록
- [ ] 쿠폰 검사를 장바구니 확인보다 앞으로 옮겨 보고, `D-2003`이 발급되지 않는지 확인

## 7. 다음 단계

- `Promise.allSettled` · `Promise.race`(시간 초과 처리)를 MDN에서 읽고 part5에 적용해 본다.
- `fetch`로 실제 [FastAPI](../../fastapi/README.md) 서버에 요청하면 `setTimeout` 흉내 대신 진짜 지연이 생긴다. 이번 `orderFlow` 구조를 그대로 옮겨 본다.

### 참고 자료

- [MDN — Promise.all()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)
- [MDN — Promise.allSettled()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled)
- [MDN — 구조 분해 할당](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [MDN — in 연산자](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/in)
