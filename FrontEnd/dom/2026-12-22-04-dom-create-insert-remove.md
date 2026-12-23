# DOM 4 — 요소 만들기 · 넣기 · 지우기 · 바꾸기

> **학습일** 2026-12-22
> **키워드** `createElement` `appendChild` `append` `prepend` `insertBefore` `insertAdjacentHTML` `DocumentFragment` `remove` `removeChild` `replaceChild` `XSS`

> 💡 **이 단원의 핵심** : 새 요소는 **만들기 → 내용 채우기 → 원하는 위치에 넣기** 3단계다. 그리고 **사용자가 입력한 값은 HTML로 해석시키지 않는다(`textContent`).**

## 1. 학습 목표

- 요소를 만들어 원하는 위치에 넣는다.
- 여러 개를 한 번에 넣는다.
- 안전하게 지우고 교체하며, 입력값을 안전하게 출력한다.

## 2. 기본 3단계

```js
const li = document.createElement('li');   // ① 만들기 (아직 화면에 없다)
li.textContent = 'Contact';                // ② 채우기
menu.appendChild(li);                      // ③ 넣기
```

## 3. 넣는 위치

| 코드 형식 | 위치 | 특징 |
|---|---|---|
| `parent.appendChild(node)` | 안쪽 맨 뒤 | 노드 1개, 넣은 노드를 반환 |
| `parent.append(node, '글자', …)` | 안쪽 맨 뒤 | 여러 개 · 문자열 가능 |
| `parent.prepend(node)` | 안쪽 맨 앞 | 최신 댓글을 위에 |
| `parent.insertBefore(새것, 기준)` | 기준 앞 | 기준이 `null`이면 맨 뒤 |
| `el.insertAdjacentHTML(위치, html)` | 아래 4곳 | HTML 문자열을 해석 |

```text
beforebegin
<div id="content">
  afterbegin
  본문
  beforeend
</div>
afterend
```

```js
// 글자와 요소를 한 번에 넣기
const span = document.createElement('span');
span.textContent = '상세 보기';
message.append('✅ 완료되었습니다 ', span);
```

- 이미 문서에 있는 노드를 다시 넣으면 **복사되지 않고 이동**한다.

## 4. 여러 개 넣기 — DocumentFragment

```js
const fragment = document.createDocumentFragment();   // 화면 밖의 임시 바구니

for (let i = 1; i <= 1000; i++) {
  const li = document.createElement('li');
  li.textContent = `항목 ${i}`;
  fragment.appendChild(li);
}
menu.appendChild(fragment);            // 실제 문서는 한 번만 바뀐다
// menu.insertBefore(fragment, 기준);  // 중간에 넣을 때
```

## 5. 지우기와 바꾸기

```js
banana.remove();                         // 자기 자신을 삭제
ul.removeChild(grape);                   // 부모에게 삭제 요청
ul.replaceChild(orange, banana);         // (새것, 헌것) 순서
```

없는 요소를 다루면 에러가 난다.

| 코드 | 에러 |
|---|---|
| `ul.removeChild(null)` | `TypeError` |
| `ul.removeChild(자식이 아닌 요소)` | `NotFoundError` |

```js
const ghost = document.getElementById('ghost');
if (ghost) ghost.remove();
else console.log('지울 요소가 없습니다.');

// 실패할 수 있는 작업을 감싸는 방법
try {
  ul.removeChild(ghost);
} catch (error) {
  console.log('삭제할 수 없습니다 : ' + error.name);
}
```

```js
// 로딩 메시지 → 2초 뒤 교체
start.addEventListener('click', () => {
  const loading = document.createElement('p');
  loading.textContent = '로딩 중...';
  box.appendChild(loading);

  setTimeout(() => {
    const done = document.createElement('p');
    done.textContent = '완료되었습니다!';
    box.replaceChild(done, loading);
  }, 2000);
});
```

## 6. 입력값 안전하게 출력하기 (XSS)

```js
// ❌ 입력값이 HTML로 해석된다
list.insertAdjacentHTML('beforeend', `<li>${input.value}</li>`);

// ✅ 글자 그대로 보인다
const li = document.createElement('li');
li.textContent = input.value;
list.appendChild(li);
```

브라우저에서 `innerHTML`에 직접 넣어 확인한 결과:

| 넣은 값 | 실행 여부 |
|---|---|
| `<script>…</script>` | 실행되지 않음 |
| `<img src="x" onerror="…">` | **실행됨** |

→ "`<script>`가 안 돌아가니 괜찮다"는 판단은 틀리다.

## 7. Fragment를 쓰는 이유

1000개의 `li`를 **바로 붙이기**와 **Fragment**로 각각 15번씩 재 본 중앙값은 `9.6ms` / `9.2ms`로 거의 차이가 없었다. 반복문 안에서 화면 크기를 읽지 않으면 브라우저가 그리기를 모아서 처리하기 때문이다.
→ Fragment의 핵심은 "항상 빠르다"가 아니라 **문서를 한 번만 바꾼다**는 것이다.

## 8. 예측하고 확인할 질문

<details>
<summary>Q1. ul.appendChild('글자') 는?</summary>

`TypeError`. `appendChild`는 노드만 받는다. 문자열은 `append`를 쓴다.
</details>

<details>
<summary>Q2. 반복문에서 prepend 로 1 ~ 5를 넣으면 순서는?</summary>

`5, 4, 3, 2, 1`. 매번 맨 앞에 넣기 때문이다.
</details>

<details>
<summary>Q3. appendChild(fragment) 뒤에 fragment 에는 무엇이 남을까?</summary>

아무것도 없다(`childNodes.length`가 0). 안의 노드가 문서로 **이동**한다.
</details>

<details>
<summary>Q4. "시작" 버튼을 여러 번 누르면?</summary>

로딩 메시지가 누른 만큼 쌓인다. 클릭하면 `button.disabled = true`로 막고, 끝난 뒤 다시 켠다.
</details>

## 9. 다음 단계

- [DOM 5 — 속성 · 프로퍼티, class와 style](2026-12-23-05-dom-attribute-class-style.md)

### 참고 자료

- [MDN — createElement()](https://developer.mozilla.org/ko/docs/Web/API/Document/createElement)
- [MDN — insertAdjacentHTML()](https://developer.mozilla.org/ko/docs/Web/API/Element/insertAdjacentHTML)
- [MDN — DocumentFragment](https://developer.mozilla.org/ko/docs/Web/API/DocumentFragment)
- [MDN — 교차 사이트 스크립팅(XSS)](https://developer.mozilla.org/ko/docs/Web/Security/Attacks/XSS)
