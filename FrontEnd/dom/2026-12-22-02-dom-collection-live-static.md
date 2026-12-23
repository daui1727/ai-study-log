# DOM 2 — HTMLCollection과 NodeList, 살아있는 목록

> **학습일** 2026-12-22
> **키워드** `HTMLCollection` `NodeList` `live` `static` `length` `remove` `Array.from` `역순 반복` `forEach`

> 💡 **이 단원의 핵심** : `getElementsBy…`가 돌려주는 목록은 **문서가 바뀌면 같이 바뀌고(live)**, `querySelectorAll`의 결과는 **찾은 순간에 고정(static)** 된다. 반복하면서 지우거나 추가할 때 결과가 갈린다.

## 1. 학습 목표

- 두 목록의 차이를 `length`로 설명한다.
- 반복 중 삭제에서 요소가 남는 이유를 안다.
- 안전하게 전부 지우는 방법을 고른다.

## 2. 비교표

| | `HTMLCollection` | `NodeList` (`querySelectorAll`) |
|---|---|---|
| 얻는 방법 | `getElementsByTagName` · `getElementsByClassName` · `children` | `querySelectorAll` |
| 문서 변경 | **바로 반영** (live) | 반영 안 됨 (static) |
| `forEach` | **없음** | 있음 |
| `for...of` · `[i]` · `length` | 가능 | 가능 |

- `childNodes`도 `NodeList`지만 **live**다. "NodeList = 정적"이 아니라 `querySelectorAll`의 결과가 정적이다.

```js
const coll  = document.getElementsByTagName('p');   // p 2개
const nodes = document.querySelectorAll('p');       // p 2개

document.body.appendChild(document.createElement('p'));

coll.length;    // 3 : 살아있는 목록
nodes.length;   // 2 : 처음 그대로
```

## 3. 반복 중 삭제 — 왜 남을까

```js
const list = document.getElementsByTagName('li');   // 철수 · 지민 · 영희
for (let i = 0; i < list.length; i++) list[i].remove();
// 남는 것 : 지민
```

```text
i=0 : [철수, 지민, 영희] → 철수 삭제 → 목록이 당겨짐 [지민, 영희]
i=1 : [지민, 영희]       → 영희 삭제 → [지민]
i=2 : length 가 1 이라 종료 → 지민은 검사도 못 하고 남는다
```

## 4. 안전하게 전부 지우는 4가지

```js
// ① 정적인 목록으로 선택
document.querySelectorAll('li').forEach(li => li.remove());

// ② 살아있는 목록을 배열로 복사
Array.from(list).forEach(li => li.remove());

// ③ 뒤에서부터 : 지워도 앞쪽 번호가 안 바뀐다
for (let i = list.length - 1; i >= 0; i--) list[i].remove();

// ④ 남아 있는 동안 첫 번째를 삭제
while (list.length > 0) list[0].remove();
```

| 상황 | 고를 방법 |
|---|---|
| 새로 선택해도 된다 | ① 가장 읽기 쉽다 |
| 이미 `HTMLCollection`을 받았다 | ② |
| `filter` · `map`이 필요하다 | `Array.from` 또는 `[...목록]` |

## 5. 주의할 점

- 살아있는 목록을 `for (i < live.length)`로 돌면서 **같은 class의 요소를 추가하면 반복이 끝나지 않는다.** 돌 때마다 `length`가 늘어나기 때문이다.
- 지우거나 추가할 때 결과가 이상하면 "이 목록이 live인가?"부터 확인한다.
- 새 요소에 class를 줄 때는 `className`(N 대문자)이다. `classname`으로 쓰면 **에러 없이** class가 붙지 않아 선택 결과가 달라진다.

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. getElementsByClassName('item').forEach(…) 는?</summary>

`TypeError`. `HTMLCollection`에는 `forEach`가 없다. `Array.from(…).forEach` 또는 `querySelectorAll('.item').forEach`.
</details>

<details>
<summary>Q2. getElementsByClassName('menu-item active') 는 무엇을 찾을까?</summary>

두 class를 **모두** 가진 요소. 선택자로 쓰면 `querySelectorAll('.menu-item.active')`와 같은 대상이다.
</details>

<details>
<summary>Q3. getElementsByTagName('*').length 에는 body 밖의 태그도 포함될까?</summary>

`document`에서 호출하면 `html` · `head` · `meta` · `title` · `script`까지 모두 센다. 화면 요소만 세려면 `document.body.getElementsByTagName('*')`.
</details>

## 7. 다음 단계

- [DOM 3 — 트리 탐색, Node와 Element](2026-12-22-03-dom-traversal-node-element.md)

### 참고 자료

- [MDN — HTMLCollection](https://developer.mozilla.org/ko/docs/Web/API/HTMLCollection)
- [MDN — NodeList](https://developer.mozilla.org/ko/docs/Web/API/NodeList)
- [MDN — Array.from()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/from)
