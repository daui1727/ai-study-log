# DOM 3 — 트리 탐색, Node와 Element

> **학습일** 2026-12-22
> **키워드** `parentNode` `children` `childNodes` `previousElementSibling` `firstChild` `firstElementChild` `closest` `nodeType` `nodeName` `nodeValue` `텍스트 노드`

> 💡 **이 단원의 핵심** : 전부 다시 검색하지 않고, **이미 잡은 요소에서 위 · 아래 · 옆으로 이동**할 수 있다. 이때 이름에 `Element`가 없는 것은 **줄바꿈 공백(텍스트 노드)** 까지 만난다.

## 1. 학습 목표

- 부모 · 자식 · 형제로 이동한다.
- 클릭한 버튼이 속한 카드만 바꾼다.
- Node와 Element의 차이를 안다.

## 2. 트리에서 이동하기

```text
          parentElement
                ▲
previousElementSibling ◀─ 기준 요소 ─▶ nextElementSibling
                ▼
      children (firstElementChild … lastElementChild)
```

| 방향 | 요소만 (주로 사용) | 모든 노드 |
|---|---|---|
| 부모 | `parentElement` | `parentNode` |
| 자식 | `children` | `childNodes` |
| 첫 · 끝 자식 | `firstElementChild` · `lastElementChild` | `firstChild` · `lastChild` |
| 형제 | `previousElementSibling` · `nextElementSibling` | `previousSibling` · `nextSibling` |
| 조상 검색 | `closest('.card')` — 자신부터 위로 올라가며 찾는다 | |

```js
const button = document.querySelector('button');
button.previousElementSibling.textContent;   // 바로 앞 요소의 글자

for (const child of button.parentElement.children) {
  console.log(child.tagName);                // 'H2' 'P' 'BUTTON' (대문자)
}
```

## 3. 자주 쓰는 형식 — 내 카드만 바꾸기

```js
document.querySelectorAll('.card button').forEach(button => {
  button.addEventListener('click', () => {
    const card = button.closest('.card');          // 내가 속한 카드
    card.querySelector('img').src = 'new.jpg';     // 그 카드 안에서만 검색
  });
});
```

- `button.parentNode`로도 되지만, 버튼을 `<div>`로 한 번 더 감싸면 깨진다. `closest`는 구조가 조금 바뀌어도 동작한다.

## 4. Node와 Element

DOM 트리의 모든 조각이 **Node**이고, 그중 태그가 **Element**다.

| `nodeType` | 노드 | `nodeName` | `nodeValue` |
|---|---|---|---|
| 1 | 요소 | `'LI'` | `null` |
| 3 | 텍스트 | `'#text'` | 글자(공백 · 줄바꿈 포함) |
| 8 | 주석 | `'#comment'` | 주석 내용 |

```html
<ul id="menu">
  <li>Home</li>
  <li>About</li>
</ul>
```

```js
menu.children.length;     // 2 : li, li
menu.childNodes.length;   // 5 : 텍스트, li, 텍스트, li, 텍스트
menu.firstChild;          // 공백 텍스트 노드
menu.firstElementChild;   // <li>Home</li>
```

```js
// ❌ 텍스트 노드에는 classList 가 없어 TypeError
for (const node of menu.childNodes) node.classList.add('highlight');

// ✅ 요소만 순회
for (const li of menu.children) li.classList.add('highlight');
```

## 5. 주의할 점

- `console.log(child)`는 **요소 자체**를 출력한다. 태그 이름만 필요하면 `child.tagName`(대문자)이다.
- 요소 목록은 `for...of`, 객체는 `for...in`이나 `Object.entries`로 순회한다. 목록에 `for...in`을 쓰면 요소가 아니라 키가 나온다.
- 태그를 `<ul><li>A</li><li>B</li></ul>`처럼 붙여 쓰면 공백 노드가 없어 `childNodes`도 2개가 된다. 코드가 **HTML 들여쓰기에 영향받지 않게** 하려면 `children`을 쓴다.

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. 버튼 앞에 줄바꿈이 있을 때 button.previousSibling 은?</summary>

앞의 `<p>`가 아니라 공백 텍스트 노드. 요소가 필요하면 `previousElementSibling`.
</details>

<details>
<summary>Q2. childNodes 중 요소만 고르려면?</summary>

```js
[...menu.childNodes].filter(node => node.nodeType === Node.ELEMENT_NODE);
```
대부분은 처음부터 `children`을 쓰는 것이 간단하다.
</details>

<details>
<summary>Q3. 형제가 없으면 nextElementSibling 은?</summary>

`null`. 이어서 `.textContent`를 읽으면 `TypeError`이므로 `?.`나 `if`로 확인한다.
</details>

## 7. 다음 단계

- [DOM 4 — 생성 · 삽입 · 삭제 · 교체](2026-12-22-04-dom-create-insert-remove.md)

### 참고 자료

- [MDN — Node](https://developer.mozilla.org/ko/docs/Web/API/Node)
- [MDN — Element](https://developer.mozilla.org/ko/docs/Web/API/Element)
- [MDN — Element.closest()](https://developer.mozilla.org/ko/docs/Web/API/Element/closest)
