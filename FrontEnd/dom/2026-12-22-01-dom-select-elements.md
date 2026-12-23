# DOM 1 — 요소 선택하고 바꾸기

> **학습일** 2026-12-22
> **키워드** `DOM` `getElementById` `getElementsByClassName` `getElementsByTagName` `querySelector` `querySelectorAll` `CSS 선택자` `null` `textContent` `value` `style` `addEventListener`

> 💡 **이 단원의 핵심** : DOM 조작은 언제나 **① 찾고 → ② 읽거나 바꾸고 → ③ 이벤트에 연결**하는 순서다. 찾기에 실패해도 조용히 넘어가는 경우가 있어서, **"몇 개를 찾았는지"** 부터 확인한다.

## 1. 학습 목표

- 상황에 맞는 선택 메서드를 고른다.
- 선택한 요소의 글자 · 입력값 · 스타일을 바꾼다.
- 선택에 실패했을 때의 결과를 알고 대비한다.

## 2. DOM과 작업 흐름

브라우저는 HTML을 읽어 **객체들의 트리**(DOM)를 만든다. JavaScript는 HTML 파일이 아니라 이 트리를 바꾸고, 화면은 트리를 따라 다시 그려진다.

```text
HTML 문서 ──파싱──▶ DOM 트리 ──JS로 선택 · 변경──▶ 화면 갱신
                        ▲
                        └── 사용자 이벤트 (click · input · submit)
```

- 요소를 만들기 **전에** 스크립트가 실행되면 찾을 수 없다. 그래서 `<script>`를 `<body>` 끝에 둔다(또는 `defer`).

## 3. 선택 메서드 — 형식과 반환값

| 코드 형식 | 반환 | 못 찾으면 |
|---|---|---|
| `document.getElementById('title')` | 요소 1개 | `null` |
| `document.querySelector('CSS 선택자')` | 처음 1개 | `null` |
| `document.querySelectorAll('CSS 선택자')` | `NodeList` | 길이 0 |
| `document.getElementsByClassName('item')` | `HTMLCollection` | 길이 0 |
| `document.getElementsByTagName('li')` | `HTMLCollection` | 길이 0 |

- `getElementById` · `getElementsByClassName`에는 `#` · `.`을 **붙이지 않는다.** `querySelector`에는 **붙인다.**
- `querySelector(All)` · `getElementsBy…`는 요소에서도 호출할 수 있다 → 그 **안에서만** 찾는다.

```js
const menu = document.getElementById('menu');
const link = menu.querySelector('a');          // #menu 안의 첫 번째 a
```

### 자주 쓰는 선택자

| 선택자 | 뜻 |
|---|---|
| `'#box'` · `'.item'` · `'p'` | id · class · 태그 |
| `'.tag.hot'` | 두 class를 **모두** 가진 요소 |
| `'#box .item'` / `'#box > .item'` | 후손 / 직계 자식 |
| `'input[type="text"]'` · `'[data-role="main"]'` | 속성 선택자 |
| `'li:nth-of-type(even)'` | 짝수 번째 `li` |

## 4. 바꾸기 — 무엇을 바꾸느냐에 따라

| 대상 | 코드 형식 | 참고 |
|---|---|---|
| 글자 | `el.textContent = '…'` | 태그도 글자 그대로 |
| 화면에 보이는 글자 | `el.innerText` | CSS로 숨긴 글자는 제외 |
| 입력값 | `input.value` | 입력창은 `textContent`가 아니다 |
| 인라인 스타일 | `el.style.backgroundColor = 'blue'` | 하이픈 → 카멜 표기 |
| class | `el.classList.add · toggle('active')` | [DOM 5](2026-12-23-05-dom-attribute-class-style.md) |

### 여러 개에 한 번에 적용

```js
document.querySelectorAll('p').forEach((p, index) => {
  p.textContent = `${index + 1}. ${p.textContent}`;
});

// for...of : getElementsBy… 로 받은 목록도 순회할 수 있다
for (const h2 of document.getElementsByTagName('h2')) {
  h2.textContent = h2.textContent.toUpperCase();
}
```

## 5. 이벤트에 연결

```js
// 여러 요소에 같은 동작 : 하나씩 등록한다
document.querySelectorAll('.btn').forEach(btn => {
  btn.addEventListener('click', () => alert('클릭됨'));
});
```

```js
const input = document.getElementById('userInput');
const button = document.getElementById('submitBtn');
const output = document.getElementById('output');

button.addEventListener('click', () => {
  output.textContent = input.value;     // 값은 클릭한 순간에 읽는다
});
```

```js
// 1초마다 갱신 — 처음 1초 동안 비지 않도록 먼저 한 번 호출
function updateTime() {
  const now = new Date();
  const pad = n => String(n).padStart(2, '0');
  clock.textContent = `${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`;
}
updateTime();
setInterval(updateTime, 1000);
```

## 6. 주의할 점

- **선택에 실패해도 에러가 안 날 수 있다.** 목록이 비면 `forEach`는 아무것도 하지 않고 지나간다. 특히 `<ol>`처럼 화면이 이미 번호를 보여 주면 코드가 동작한 것처럼 보인다. `length`를 먼저 확인한다.
- 빈 목록도 `true`로 판단되므로 `if (!list)`로는 걸러지지 않는다.

  ```js
  const list = document.querySelectorAll('.none');
  if (list.length === 0) console.log('선택된 요소 없음');
  ```

- 하나만 고를 때는 `null`인지 확인하고 쓴다.

  ```js
  const target = document.querySelector('.none');
  if (target !== null) target.style.color = 'blue';
  else console.log('선택 실패 : 해당 요소가 없습니다.');
  ```

- 마우스를 올릴 때의 색 변화처럼 **CSS `:hover`로 되는 것은 CSS로** 처리한다.
- `:nth-of-type()`은 class가 아니라 **같은 태그끼리의 순서**를 센다.

## 7. 예측하고 확인할 질문

<details>
<summary>Q1. document.getElementById('#box') 의 결과는?</summary>

`null`. id가 `#box`인 요소를 찾기 때문이다. `#`은 `querySelector`에서만 쓴다.
</details>

<details>
<summary>Q2. querySelector('.item') 과 querySelectorAll('.item') 의 차이는?</summary>

앞은 첫 요소 하나(없으면 `null`), 뒤는 전부 담은 목록(없으면 길이 0). 목록에는 `style`이 없으므로 하나씩 꺼내 적용한다.
</details>

<details>
<summary>Q3. 입력창의 글자를 input.textContent 로 읽으면?</summary>

빈 문자열. `input`은 자식 글자가 없고, 입력한 값은 `value` 프로퍼티에 있다.
</details>

## 8. 다음 단계

- [DOM 2 — 살아있는 목록과 정적인 목록](2026-12-22-02-dom-collection-live-static.md)

### 참고 자료

- [MDN — DOM 소개](https://developer.mozilla.org/ko/docs/Web/API/Document_Object_Model/Introduction)
- [MDN — querySelector()](https://developer.mozilla.org/ko/docs/Web/API/Document/querySelector)
- [MDN — getElementById()](https://developer.mozilla.org/ko/docs/Web/API/Document/getElementById)
- [MDN — textContent](https://developer.mozilla.org/ko/docs/Web/API/Node/textContent)
