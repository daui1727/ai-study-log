# JavaScript 객체 3 — 객체 배열 CRUD와 JSON 데이터 변환

> **학습일** 2026-12-21
> **키워드** `CRUD` `불변 업데이트` `map + 전개` `filter` `자동 증가 id` `색인` `Map` `JSON.parse` `JSON.stringify` `try · catch` `?.` `??` `reduce 집계`

> 💡 **이 단원의 핵심** : 화면에서 다루는 데이터는 대부분 **객체 배열**이고, 서버와는 **JSON 문자열**로 주고받는다. 받은 모양 그대로 쓰지 않고 **필요한 모양으로 한 번 변환**해 두면 고칠 곳이 줄어든다.

## 1. 학습 목표

- 객체 배열에 추가 · 조회 · 수정 · 삭제를 원본을 고치지 않고 구현한다.
- JSON 문자열과 객체를 서로 바꾸고, 없을 수 있는 값을 안전하게 읽는다.
- API 응답을 화면용 데이터로 바꾸고 그룹별로 합산한다.

> 실습 파일 06 · 07 (`JS_객체실습`)은 **AI(Claude)의 도움을 받아** 풀이와 주석을 작성했고, 실행 결과를 확인한 뒤 정리했다.

## 2. CRUD — 4가지를 새 배열로

```js
let nextId = 4;

function addMember(name, email) {                                   // C
  if (members.some(m => m.email === email)) return null;            // 중복 검사
  const member = { id: nextId++, name, email, active: true };
  members = [...members, member];                                   // push 대신 새 배열
  return member;
}
const findMember   = id => members.find(m => m.id === id) ?? null;  // R
function updateMember(id, changes) {                                // U
  members = members.map(m => (m.id === id ? { ...m, ...changes } : m));
  return findMember(id);
}
function deleteMember(id) {                                         // D
  const before = members.length;
  members = members.filter(m => m.id !== id);
  return members.length !== before;                                 // 실제로 지웠는지
}
```

- 수정 전에 `const before = members;`로 잡아 두면, 수정 후에도 `before`의 3번 이름은 그대로다. 원본 객체를 직접 고치지 않았기 때문이다.
- **id는 다시 쓰지 않는다.** 2번을 지우고 새로 추가하면 5번이다. 번호를 재사용하면 예전 2번의 주문 · 글이 새 회원에게 연결될 수 있다.

### 많이 찾는다면 — 색인

```js
const byId = new Map(members.map(m => [m.id, m]));
byId.get(4);      // 회원 수와 상관없이 바로 찾는다
```

`find`는 앞에서부터 하나씩 비교한다. 대신 색인은 추가 · 수정 · 삭제할 때 **함께 갱신**해야 한다.

## 3. JSON — 문자열 ⇄ 객체

```js
const res = JSON.parse(responseText);     // 받은 문자열 → 객체
const body = JSON.stringify(payload);     // 객체 → 보낼 문자열

const cityOf = o => o.user.address?.city ?? '주소 미등록';
```

- 잘린 문자열을 `JSON.parse`하면 `SyntaxError`로 코드가 멈춘다. 외부에서 온 데이터는 `try · catch`로 감싼다.

## 4. API 응답 → 화면용 데이터

```js
const rows = orders.map(o => {
  const 금액 = o.items.reduce((s, it) => s + it.price * it.qty, 0);
  const 수량 = o.items.reduce((s, it) => s + it.qty, 0);        // 종류 수(length)가 아니라 수량 합
  const 할인 = Math.round(금액 * (o.coupon?.rate ?? 0));        // 쿠폰 null · 없음 모두 0
  return { 주문번호: o.id, 고객: o.user.name, 상품수: 수량 + '개', 금액, 할인, 결제: 금액 - 할인 };
});
```

```text
서버 응답(중첩) ──map──▶ rows(평평한 구조) ──▶ 화면 / 도시별 합계(reduce) / 전송 데이터
```

## 5. 실습에서 확인한 점

- 06 · 07의 출력이 완성 기준과 같았다 (Node로 실행해 비교). 결제 합계는 `329,100원`.
- JSON으로 복사하면 `Date`는 **문자열**이 되고, 값이 `undefined`인 속성은 **사라진다.** `structuredClone`은 `Date`를 날짜 그대로 복사한다.

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. 2번 주문처럼 address 가 없는데 o.user.address.city 로 읽으면?</summary>

`TypeError`. `?.`로 읽으면 `undefined`가 되고, `??`로 기본값을 준다.
</details>

<details>
<summary>Q2. 화면용 rows 를 만들지 않고 orders 를 그대로 그리면?</summary>

화면 코드 곳곳에서 같은 계산과 깊은 경로를 반복하고, 서버 구조가 바뀌면 여러 곳을 고쳐야 한다.
</details>

<details>
<summary>Q3. findMember(2).name 은? (2번은 삭제됨)</summary>

`findMember(2)`가 `null`이라 `TypeError`. `findMember(2)?.name ?? '없음'`.
</details>

## 7. 다음 단계

- 06 · 07을 코드를 가린 채 **혼자 다시 작성**해 보고, 막힌 부분을 기록한다.
- [객체 4 — 클래스와 도서 대출 프로젝트](2026-12-21-16-js-class-library-practice.md)

### 참고 자료

- [MDN — JSON](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/JSON)
- [MDN — Map](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Map)
- [MDN — try...catch](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/try...catch)
