# DOM 5 — 속성과 프로퍼티, classList와 style

> **학습일** 2026-12-23
> **키워드** `attribute` `property` `getAttribute` `setAttribute` `value` `checked` `className` `classList` `toggle` `style` `getComputedStyle`

> 💡 **이 단원의 핵심** : **attribute는 HTML에 적힌 처음 값**, **property는 지금 DOM 객체의 값**이다. 모양은 `style`을 하나씩 바꾸기보다 **CSS class를 붙였다 떼는 것**으로 관리한다.

## 1. 학습 목표

- attribute와 property를 구분해 읽고 쓴다.
- `classList`로 상태에 따른 모양을 바꾼다.
- `style`과 class 중 무엇을 쓸지 판단한다.

## 2. attribute vs property

```text
<input value="초기값">        ← attribute (HTML에 적힌 값)
          │ 파싱
          ▼
input.value === '초기값'      ← property (지금 화면의 값)
```

| 코드 형식 | 대상 |
|---|---|
| `el.getAttribute('value')` · `el.setAttribute('value', …)` · `removeAttribute` | attribute |
| `el.value` · `el.checked` · `el.disabled` · `el.src` | property |

`value="초기값"`인 입력창에서 순서대로 실행한 결과:

| 실행 | `input.value` | `getAttribute('value')` |
|---|---|---|
| `setAttribute('value', '속성')` | `'속성'` | `'속성'` |
| `input.value = '프로퍼티'` | `'프로퍼티'` | `'속성'` |
| 다시 `setAttribute('value', '다시')` | **`'프로퍼티'`** | `'다시'` |

→ 값이 한 번 바뀐 뒤에는 attribute를 바꿔도 화면이 따라오지 않는다. **현재 값은 property로 읽고 쓴다.**

### checked — true · false 속성의 함정

```js
checkbox.setAttribute('checked', false);
checkbox.getAttribute('checked');   // 'false' (문자열)
checkbox.checked;                   // true ! : 속성이 "있으면" 체크

checkbox.checked = false;           // ✅ 체크 끄기
checkbox.removeAttribute('checked');
```

## 3. class 다루기

| 코드 형식 | 동작 |
|---|---|
| `el.classList.add('a', 'b')` | 추가 |
| `el.classList.remove('a')` | 제거 |
| `el.classList.toggle('a')` | 있으면 제거, 없으면 추가 (결과를 `true` · `false`로 반환) |
| `el.classList.contains('a')` | 있는지 확인 |
| `el.classList.replace('active', 'highlight')` | 교체 |
| `el.className = 'box highlight'` | **전체를 덮어씀** |

```js
// 다크 모드
toggleButton.addEventListener('click', () => {
  document.body.classList.toggle('dark-mode');
});
```

```css
.dark-mode { background: #222; color: #eee; }
```

## 4. style — 인라인 스타일

```js
box.style.backgroundColor = 'lightblue';   // background-color
box.style.borderRadius = '10px';           // 단위까지 문자열로
box.style.color = '';                      // 인라인 값 제거 → CSS 로 복귀

box.style.width;                 // '' : <style>에 적은 값은 읽히지 않는다
getComputedStyle(box).width;     // '160px' : 실제 적용된 값
```

| | `classList` | `style` |
|---|---|---|
| 모양을 정의하는 곳 | CSS | JavaScript |
| 여러 속성 한 번에 | class 하나 | 속성마다 한 줄 |
| 알맞은 경우 | 선택됨 · 다크 모드 같은 **상태** | 좌표 · 진행률처럼 **계산되는 값** |

## 5. 상태는 class에 맡기기

```js
// 변수로 상태를 따로 기억 : 변수와 화면을 함께 맞춰야 한다
let isDark = false;
button.addEventListener('click', () => {
  isDark = !isDark;
  box.style.backgroundColor = isDark ? 'black' : 'white';
  box.style.color = isDark ? 'white' : 'black';
});

// class 하나로 : 상태와 모양이 어긋날 일이 없다
button.addEventListener('click', () => box.classList.toggle('dark'));
```

```js
// 현재 상태가 필요하면 class 를 확인
const isActive = button.classList.contains('active');
console.log(isActive ? '비활성화됨' : '활성화됨');
```

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. 입력창에 직접 타이핑한 뒤 getAttribute('value') 는?</summary>

처음 HTML에 적힌 값 그대로. 타이핑은 property만 바꾼다.
</details>

<details>
<summary>Q2. 10개 항목을 빨강 · 굵게 만들 때 classList 와 style 중 무엇이 좋을까?</summary>

`classList`. 모양을 CSS 한 곳에서 고칠 수 있고, 적용 · 해제가 한 번에 된다. 인라인 `style`은 우선순위가 높아 CSS로 덮기도 어렵다.
</details>

<details>
<summary>Q3. className = 'highlight' 를 'box active' 요소에 실행하면?</summary>

`box`와 `active`가 모두 사라지고 `highlight`만 남는다.
</details>

## 7. 다음 단계

- 선택 → 조작을 [미니 쇼핑몰](../js/2026-12-16-10-js-mini-shop.md)의 `render()`와 [이벤트 위임](../js/2026-12-16-08-js-event-listener.md)에 적용해 다시 읽어 보기

### 참고 자료

- [MDN — Element.getAttribute()](https://developer.mozilla.org/ko/docs/Web/API/Element/getAttribute)
- [MDN — Element.classList](https://developer.mozilla.org/ko/docs/Web/API/Element/classList)
- [MDN — Window.getComputedStyle()](https://developer.mozilla.org/ko/docs/Web/API/Window/getComputedStyle)
