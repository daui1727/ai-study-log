# JavaScript 콜백 3 — 이벤트 리스너 콜백

> **학습일** 2026-12-16
> **키워드** `addEventListener` `click` `input` `submit` `이벤트 객체 e` `e.target` `preventDefault` `textContent` `classList.toggle` `createElement` `이벤트 버블링` `이벤트 위임` `closest` `{ once: true }` `클로저`

> 💡 **이 단원의 핵심** : 지금까지 콜백은 **내 코드가** 바로 불렀다. 이벤트 리스너의 콜백은 **브라우저가, 사용자가 행동한 "그때"** 부른다. 그래서 등록할 때는 괄호 없이 함수만 맡겨 두고, 실행에 필요한 정보는 브라우저가 넘겨주는 **이벤트 객체 `e`** 에서 꺼낸다.

## 1. 학습 목표

- `addEventListener(이벤트, 콜백)`의 콜백이 언제 실행되는지 이해한다.
- 이벤트 객체의 `target` · `preventDefault()`를 쓴다.
- **이벤트 위임**으로 부모 하나에 리스너를 달아 나중에 추가된 자식까지 처리한다.

> 실습 파일 08 (`JS_콜백함수_실습`)의 TODO와 "생각해 보기"를 모두 작성했다. 결과는 콘솔이 아니라 **브라우저 화면**에서 확인하는 실습이다.

## 2. 이벤트 리스너 기본

```js
let count = 0;
document.getElementById('count-btn').addEventListener('click', function () {
  count++;                                   // 클릭할 때마다 브라우저가 이 함수를 호출
  document.getElementById('count').textContent = '클릭 ' + count + '회';
});

memo.addEventListener('input', e => {        // function (e) { } 로 써도 같다
  if (e.target.value.length > 100) {
    e.target.value = e.target.value.slice(0, 100);   // 100자를 넘으면 잘라냄 (나중에 추가한 코드)
  }
  const len = e.target.value.length;         // e.target = 이벤트가 일어난 요소
  chars.textContent = len + ' / 100자';
  chars.classList.toggle('over', len > 100); // 두 번째 인자가 true 면 추가, false 면 제거
});
```

> ⚠️ **잘라내는 코드를 추가하자 `over` 표시가 죽은 코드가 되었다.** 자른 **뒤에** 길이를 재므로 `len`은 최대 100이고, `len > 100`은 절대 참이 될 수 없다. 브라우저에서 101자를 넣어 보면 `100 / 100자`로 바뀌고 `over` 클래스는 붙지 않는다.
> 요구사항은 "100자 **초과 시 표시**"(경고) 였는데 코드는 "100자 **넘게 못 쓰게**"(차단)로 바뀐 셈이다. 둘 중 하나를 고르면 된다.
>
> | 의도 | 방법 |
> |---|---|
> | 경고만 (요구사항 그대로) | `slice` 부분을 지운다 → 101자부터 `over` |
> | 아예 차단 | HTML에 `<textarea maxlength="100">` — 브라우저가 막아 준다. JS로 `value`를 자르면 중간을 고칠 때 커서가 끝으로 튀고, 한글 조합 중에 글자가 깨질 수 있다. 이 경우 `toggle('over', …)` 줄은 필요 없다 |
>
> 코드 한 줄을 **추가할 때는 그 아래 줄들의 조건이 여전히 성립하는지** 다시 읽어야 한다.

| 이벤트 | 언제 | 실습 |
|---|---|---|
| `click` | 클릭할 때 | 카운터, 삭제 버튼 |
| `input` | 값이 **바뀔 때마다** (한 글자마다) | 글자 수 세기 |
| `change` | 값이 **확정될 때** (`<select>` 선택 등) | [종합 프로젝트](2026-12-16-10-js-mini-shop.md)의 정렬 · 카테고리 |
| `submit` | 폼을 제출할 때 (Enter 포함) | 할 일 추가 |

- `script`는 `body` 맨 아래에 둔다. 요소가 만들어지기 **전에** `getElementById`를 하면 `null`이 나온다 (또는 `<script defer>`).
- `count`는 콜백 바깥 변수인데, 콜백이 실행될 때마다 이전 값을 기억한다. 함수가 자기가 만들어진 곳의 변수를 계속 쓰는 것을 **클로저**라고 한다 (보충 — 종합 프로젝트의 `debounce`에서 다시 나온다).
- `toggle('over', 조건)` 한 줄이 `if (조건) add else remove`를 대신한다.

## 3. 폼 제출 — preventDefault 와 textContent

```js
document.getElementById('todo-form').addEventListener('submit', function (e) {
  e.preventDefault();                       // 폼의 기본 동작(페이지 새로고침) 막기
  const text = todoInput.value.trim();      // 앞뒤 공백 제거
  if (text === '') return;                  // 공백만 입력했으면 무시

  const li = document.createElement('li');
  li.innerHTML = '<span></span> <button class="del">삭제</button>';   // 틀은 내가 쓴 HTML
  li.querySelector('span').textContent = text;                         // 사용자 입력은 textContent
  todoList.appendChild(li);
  todoInput.value = '';
  todoInput.focus();                        // 입력창에 커서를 돌려놓아 바로 다음 할 일 입력
  updateCount();
});
```

- `preventDefault()`가 없으면 제출과 동시에 페이지가 새로고침되어 추가한 할 일이 사라진다. [HTML 폼](../html/2026-12-09-03-html-media-form.md)에서 배운 `<form>`의 기본 동작을 JS가 가로채는 것이다.
- **`innerHTML` vs `textContent`** : 사용자 입력을 `innerHTML`에 넣으면 HTML로 해석된다. `textContent`로 넣으면 `<b>운동</b>`을 입력해도 태그가 아니라 **글자 그대로** 보인다. 남이 입력한 값은 `textContent` — 보안(XSS)의 기본이다.
- 개수 표시를 `updateCount()` 함수로 분리해서 **추가할 때도 삭제할 때도** 같은 함수를 부른다.

## 4. 이벤트 위임 — 부모 하나로 모든 자식 처리

```js
todoList.addEventListener('click', function (e) {     // ul 에 리스너 1개
  if (e.target.classList.contains('del')) {            // 클릭된 것이 삭제 버튼일 때만
    e.target.closest('li').remove();                   // 가장 가까운 조상 li 삭제
    updateCount();
  }
});
```

```text
버튼 클릭 → button 에서 이벤트 발생
              ↓ 버블링 (부모로 전달)
            li
              ↓
            ul  ← 여기 단 리스너가 받는다. e.target 은 여전히 "실제로 클릭된 button"
```

- 할 일은 **나중에** 추가되므로, 처음 코드가 실행될 때는 삭제 버튼이 하나도 없다. 버튼마다 리스너를 달려면 추가할 때마다 다시 달아야 한다.
- 위임은 이미 있는 부모(`ul`)에 한 번만 달면 끝이다. 1,000개가 되어도 리스너는 1개다.
- `e.target.closest('li')` : 버튼 구조가 바뀌어도(`li > div > button`) 안전하게 li를 찾는다.

## 5. 한 번만 실행 — { once: true } 와 이름 있는 콜백

```js
function handleOnce() {
  document.getElementById('once-msg').textContent = '첫 클릭만 기록됩니다 ✔';
}
document.getElementById('once-btn').addEventListener('click', handleOnce, { once: true });
//                                                         ↑ 괄호 없음      ↑ 1번 실행 후 리스너 자동 제거
```

- 이름 있는 함수로 만들면 다른 곳에서 재사용하거나 `removeEventListener('click', handleOnce)`로 떼어낼 수 있다. 익명 함수는 떼어낼 방법이 없다.

## 6. 실습에서 확인한 점

- 브라우저에서 기능을 하나씩 실행해 보면 완성 기준대로 동작한다.
  - 카운터는 두 번 누르면 `클릭 2회`가 된다.
  - 글자 수는 입력할 때마다 바뀐다. 다만 100자 자르기를 추가한 뒤로는 101자를 넣어도 `100 / 100자`에서 멈추고 `over`는 붙지 않는다 (위 ⚠️ 참고).
  - 할 일을 추가하면 입력창이 비고 커서가 입력창에 남아 있다 (`focus()` 추가).
  - 앞뒤 공백은 지워지고, 공백만 입력하면 추가되지 않는다.
  - 삭제하면 `남은 할 일` 개수가 줄어든다.
  - `once` 버튼은 두 번째 클릭에 반응하지 않는다.
- `updateCount`를 `querySelectorAll('li').length`로 **화면에서 직접 세는** 방식으로 만들었다. 따로 숫자 변수를 관리하지 않으니 추가 · 삭제 어디서 불러도 어긋날 일이 없다.

## 7. 예측하고 확인할 질문

<details>
<summary>Q1. addEventListener('click', handleOnce()) 처럼 괄호를 붙이면?</summary>

등록하는 순간 `handleOnce`가 **바로 실행**되고, 그 return 값(`undefined`)이 리스너로 넘어간다. 클릭해도 아무 일도 일어나지 않는다. [콜백 1](2026-12-16-06-js-callback-basics.md)의 `run(sayHello(), …)`과 같은 실수다.
</details>

<details>
<summary>Q2. 할 일이 1,000개일 때 버튼마다 리스너를 다는 방식과 위임 방식의 차이는?</summary>

개별 방식은 리스너가 1,000개(메모리 증가)이고 새 항목마다 다시 등록해야 한다. 위임 방식은 부모에 1개만으로 새로 추가된 항목까지 처리한다.
</details>

<details>
<summary>Q3. 할 일 추가에서 e.preventDefault() 를 빼면 어떻게 될까?</summary>

폼이 제출되며 페이지가 새로고침된다. 추가된 `li`가 잠깐 보였다가 사라지고, 입력값은 URL 쿼리(`?`)로 붙는다 (`action`이 없으면 같은 페이지로 GET 제출).
</details>

## 8. 다음 단계

- [콜백 4 — 비동기 콜백](2026-12-16-09-js-async-callback.md) : "그때" 실행되는 또 하나의 경우, 타이머와 서버 응답.

### 참고 자료

- [MDN — EventTarget.addEventListener()](https://developer.mozilla.org/ko/docs/Web/API/EventTarget/addEventListener)
- [MDN — Event.preventDefault()](https://developer.mozilla.org/ko/docs/Web/API/Event/preventDefault)
- [MDN — 이벤트 버블링과 위임](https://developer.mozilla.org/ko/docs/Learn_web_development/Core/Scripting/Event_bubbling)
- [MDN — Element.closest()](https://developer.mozilla.org/ko/docs/Web/API/Element/closest)
