# JavaScript 객체 4 — 생성자 · 클래스 · 상속과 도서 대출 프로젝트

> **학습일** 2026-12-21
> **키워드** `생성자 함수` `prototype` `class` `getter · setter` `static` `#private` `extends` `super` `오버라이딩` `다형성` `localStorage`

> 💡 **이 단원의 핵심** : 클래스는 **데이터와 그 데이터를 다루는 규칙을 한 곳에** 묶는다. 도서 프로젝트처럼 저장이 있는 코드는 **저장 → 새로고침 → 복원이 이어지는지**까지 확인해야 한다.

> 📝 **상태** : 08(생성자 · 클래스) · 09(상속)는 **아직 풀기 전**, 10(도서 대출)은 **작성 중**(`library.js`의 `Book` 완성, `Library` 일부). 개념 코드는 과제 요구사항을 바탕으로 미리 정리한 것이다.

## 1. 학습 목표

- 생성자 함수와 `prototype`의 관계를 알고, 같은 것을 `class`로 쓴다.
- `getter` · `setter` · `static` · `#private`를 구분해 쓴다.
- 상속과 오버라이딩으로 종류별 동작을 바꾼다.
- `localStorage`에 객체를 저장하고 다시 인스턴스로 복원한다.

## 2. 생성자 함수와 클래스

```js
function Product(name, price) { this.name = name; this.price = price; }
Product.prototype.label = function () { return `${this.name} ${this.price}원`; };
// Object.keys(p) → name, price : label 은 인스턴스가 아니라 prototype 에 있고, 모두가 함께 쓴다

class Member {
  constructor(name, point = 0) { this.name = name; this.point = point; }
  addPoint(n) { this.point += n; return this; }            // 체이닝
  get grade() {                                            // 저장하지 않고 읽을 때 계산
    return this.point >= 1000 ? 'GOLD' : this.point >= 500 ? 'SILVER' : 'BASIC';
  }
  static compare(a, b) { return b.point - a.point; }       // 인스턴스가 아니라 클래스에 속한다
}
```

## 3. 상속 — 다른 부분만 다시 쓰기

```js
class Product {
  #stock;                                     // 클래스 밖에서 접근 불가
  constructor(name, price, stock) { this.name = name; this.price = price; this.#stock = stock; }
  get stock() { return this.#stock; }         // setter 가 없으면 읽기 전용
  finalPrice() { return this.price; }
}

class SaleProduct extends Product {
  constructor(name, price, stock, rate) { super(name, price, stock); this.rate = rate; }
  finalPrice() { return Math.round(super.finalPrice() * (1 - this.rate)); }   // 오버라이딩
}
```

- 부모의 메서드가 `this.finalPrice()`를 부르면 **자식이 다시 쓴 메서드**가 실행된다 (다형성).

## 4. 도서 대출 프로젝트 (작성 중)

```text
Book      : id · title · author · borrower,  get isBorrowed
Library   : load · save · add · borrow · giveBack · search · get stats · reset
화면      : render() + 이벤트 (submit · input · click 위임)
```

```js
class Book {
  constructor({ id, title, author, borrower = null }) {   // 객체 하나를 구조 분해로 받는다
    this.id = id; this.title = title; this.author = author; this.borrower = borrower;
  }
  get isBorrowed() { return this.borrower !== null; }
}

load() {                                                   // 저장된 것이 없으면 초기 데이터
  const saved = JSON.parse(localStorage.getItem(this.key));
  return (saved ?? SEED).map(data => new Book(data));      // 일반 객체 → Book 으로 복원
}
```

| 메서드 | 상태 |
|---|---|
| `constructor` · `load` · `find` | 작성 |
| `add` · `borrow` · `save` | 작성 (아래 버그 수정) |
| `giveBack` · `search` · `stats` · `reset` · `render` · 이벤트 | 미작성 |

## 5. 실습에서 확인한 점 — 처음 코드의 버그와 수정

`localStorage`를 흉내 낸 객체를 만들어 Node로 실행해 확인했고, **AI(Claude)의 도움을 받아** 고쳤다.

| 처음 코드 | 실제 결과 | 수정 |
|---|---|---|
| `save()`가 `this.book`을 저장 | `"undefined"`가 저장되고, 다음 `load()`에서 `SyntaxError` | `this.books` |
| `add()`에서 `this.title = title.trim()` | 다듬은 값이 검사에 쓰이지 않아 **공백만 입력해도 등록**된다 | `title = title.trim()` |
| `add()`에 `save()` · `return` 없음 | 새 책이 저장되지 않고, 화면에 보여 줄 문구가 없다 | `this.save(); return '등록 완료 : ' + title;` |
| `borrow(99, …)` | 없는 id면 `book`이 `undefined`라 `TypeError` | `if (!book) return …` 먼저 |

- 수정 후에는 등록 · 대출이 다시 불러온 `Library`에도 남고, 공백 입력은 거절되며, 없는 id는 `없는 도서입니다`를 돌려준다.
- `save`의 오타 한 글자는 **저장할 때는 조용하고 새로고침할 때 터진다.** 저장 기능은 저장 직후 값을 꺼내 보고, 다시 불러오기까지 확인해야 한다.

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. new 없이 const x = Product('키보드', 59000) 을 호출하면?</summary>

`return`이 없으므로 `x`는 `undefined`. `this`는 전역 객체가 되어 `window.name` 같은 전역 값이 생긴다(strict 모드에서는 `TypeError`). `class`는 `new` 없이 부르면 바로 에러가 난다.
</details>

<details>
<summary>Q2. grade 를 속성이 아니라 getter 로 만드는 이유는?</summary>

`point`에서 계산할 수 있는 값을 따로 저장하면 둘이 어긋날 수 있다. getter는 읽을 때마다 현재 포인트로 계산한다.
</details>

<details>
<summary>Q3. describe() 에서 this.finalPrice() 대신 this.price 를 쓰면 할인 상품은?</summary>

할인 전 가격이 표시된다. 판매 금액은 할인가인데 설명은 원가가 되는 불일치가 생긴다.
</details>

<details>
<summary>Q4. 재고 부족일 때 throw 대신 return 0 을 하면?</summary>

"0원에 판매 성공"과 구분되지 않아, 호출한 쪽이 실패를 모른 채 다음 단계로 간다. `throw`는 `try · catch`로 처리를 강제한다.
</details>

<details>
<summary>Q5. load() 에서 new Book 으로 복원하지 않으면?</summary>

JSON에는 getter가 남지 않는다. `book.isBorrowed`가 `undefined`라 **대출 중인 책도 대출 가능으로** 보인다.
</details>

<details>
<summary>Q6. 대출 기한(14일)과 연체 표시를 추가하려면 어디를 고칠까?</summary>

`Book`에 빌린 날짜와 `get isOverdue`, `Library.borrow` · `giveBack`에서 날짜 기록 · 삭제, `render`에서 표시. JSON에 저장된 날짜는 문자열이므로 `new Date()`로 되돌려 계산한다.
</details>

## 7. 다음 단계

- [x] 5번 표의 버그 4가지 수정 (Node에서 확인)
- [ ] 결과 문구를 완성 기준과 맞추기 (`대출 완료 : 클린 코드 → 김민준`)
- [ ] `giveBack` · `search` · `stats` · `reset` · `render` · 이벤트 작성
- [ ] 브라우저에서 새로고침해도 목록이 유지되는지 확인
- [ ] 08 · 09 실습 풀고 위 질문의 예상과 비교

### 참고 자료

- [MDN — 클래스](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Classes)
- [MDN — 상속과 프로토타입](https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain)
- [MDN — Private 속성](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Classes/Private_elements)
- [MDN — Window.localStorage](https://developer.mozilla.org/ko/docs/Web/API/Window/localStorage)
