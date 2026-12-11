# CSS 기초 5 — 가상 클래스 선택자

> **학습일** 2026-12-10
> **키워드** `가상 클래스` `:hover` `:active` `:focus` `:focus-visible` `:visited` `:link` `:disabled` `:enabled` `:first-child` `:last-child` `:nth-of-type()` `:nth-child()` `:only-of-type` `2n+1` `odd` `even` `cursor`

> 💡 **이 단원의 핵심** : 가상 클래스는 HTML에 class를 붙이지 않고 **상태 · 순서로 요소를 고르는** 선택자다. 가장 많이 헷갈리는 것은 `-child`(모든 형제 중 순서)와 `-of-type`(같은 태그끼리 순서)의 차이, 그리고 **콜론 앞 띄어쓰기 하나**가 뜻을 바꾼다는 점이다.

## 1. 학습 목표

- `선택자:상태` 문법으로 마우스 · 키보드 동작에 반응하는 스타일을 만든다.
- 방문한 링크, 비활성 입력창처럼 **요소의 상태**에 따라 스타일을 준다.
- 형제 중 몇 번째인지로 요소를 고르고, `-child`와 `-of-type`의 차이를 설명한다.

## 2. 문법 — 콜론 앞에는 띄어쓰기 없이

```css
button:active { color: lime; }      /* '누르고 있는 button' */
span :only-of-type { color: red; }  /* ⚠ 띄어쓰기 = 후손 : 'span 안에 있는 요소 중' only-of-type */
```

| 쓰는 법 | 뜻 |
| --- | --- |
| `button:active` | 누르는 중인 **button 자신** |
| `button :active` | button **안의 후손** 중 누르는 중인 요소 |
| `.red-input:focus` | class 선택자와 붙여 쓸 수 있다 → `red-input` 중 입력 중인 것 |

## 3. 사용자 동작

| 가상 클래스 | 적용되는 순간 | 레슨 |
| --- | --- | --- |
| `:hover` | 마우스 포인터가 **올라가 있는 동안** (가장 많이 씀) | 5-4 |
| `:active` | 마우스를 **누르고 있는 동안** (떼면 원래대로) | 5-1 |
| `:focus` | 클릭 · Tab 키로 **입력할 준비가 된** 요소 (한 번에 하나만) | 5-5 |

```css
span { background-color: powderblue; }   /* ① 평소 모습 */
span:hover {                              /* ② 상태 모습 : 명시도가 더 높아 상태일 때 ①을 덮는다 */
  background-color: gold;
  cursor: pointer;                        /* 클릭할 수 있다는 신호로 손가락 커서 */
}
```

- **평소 규칙 + 상태 규칙** 두 개를 짝으로 쓰는 것이 기본 패턴이다.
- 터치 화면에는 '마우스를 올린 상태'가 없다 → 중요한 정보나 기능을 `:hover`에만 숨기지 않는다.
- 보충 — 접근성 : `:focus` 스타일(`outline`)을 지우면 키보드 사용자가 현재 위치를 잃는다. 마우스 클릭 때 테두리가 거슬리면 지우지 말고 **키보드로 이동할 때만** 보이는 `:focus-visible`을 쓴다 ([HTML 기초 4 — 웹 접근성](../html/2026-12-10-04-html-head-web-standard-accessibility.md)).

## 4. 요소의 상태

| 가상 클래스 | 대상 | 주의 |
| --- | --- | --- |
| `:link` | 아직 방문하지 않은 링크 | |
| `:visited` | 방문 기록이 있는 링크 | 방문 기록을 몰래 알아내지 못하도록 **색 관련 속성만** 바꿀 수 있다 (`font-size`는 무시) |
| `:disabled` | `disabled` 속성이 있는 입력 요소 | 클릭 · 입력 불가, 폼 전송에도 **포함되지 않음** |
| `:enabled` | 비활성이 아닌 입력 요소 | `:disabled`의 반대 |

- 링크 상태를 한꺼번에 꾸밀 때는 `:link` → `:visited` → `:hover` → `:active` 순서로 쓴다 (**LoVe HAte**). 명시도가 같아 나중 규칙이 이기므로, 순서가 틀리면 `:hover`가 `:visited`에 덮여 동작하지 않는다.
- `disabled`와 `readonly`의 전송 차이는 [HTML 기초 3](../html/2026-12-09-03-html-media-form.md)에서 직접 확인했다.

## 5. 순서로 고르기 — 구조 가상 클래스

| 가상 클래스 | 고르는 대상 |
| --- | --- |
| `:first-child` | 부모의 **첫 번째 자식**일 때 |
| `:last-child` | 부모의 **마지막 자식**일 때 |
| `:nth-of-type(n)` | **같은 태그끼리** 세어서 n 번째 |
| `:nth-child(n)` (보충) | 태그 상관없이 **모든 형제**를 세어서 n 번째 |
| `:only-of-type` | 형제 중 **그 태그가 하나뿐**일 때 |

### 조건은 두 개 — "p 이면서" + "첫째이면서"

```html
<div>
  <p>선택됨</p>            <!-- p 이고 첫째 → p:first-child ✅ -->
  <p>선택 안 됨</p>
</div>
<div>
  <h2>선택 안 됨</h2>      <!-- 첫째지만 p 가 아님 → ❌ -->
</div>
```

`p:first-child`는 "첫 번째 p"가 **아니다**. "첫째 자식인데 그게 p라면"이다. 첫째가 `h2`면 그 부모 안의 p는 하나도 선택되지 않는다.
→ "**p 중에서** 첫 번째 / 마지막"을 원하면 `p:first-of-type`, `p:last-of-type`을 쓴다.

### -child vs -of-type

```html
<div>
  <div>카운트 X</div>      <!-- 형제 1번 -->
  <p>첫 번째 p</p>         <!-- 형제 2번, p 중 1번 -->
  <p>두 번째 p</p>         <!-- 형제 3번, p 중 2번 -->
  <div>카운트 X</div>      <!-- 형제 4번 -->
  <p>세 번째 p</p>         <!-- 형제 5번, p 중 3번 -->
</div>
```

| 선택자 | 세는 방식 | 선택되는 문장 |
| --- | --- | --- |
| `p:nth-of-type(2n + 1)` | p끼리 1, 3번째 | 첫 번째 p, 세 번째 p |
| `p:nth-child(2n + 1)` | 형제 전체 1, 3, 5번째 중 p | 두 번째 p(형제 3번), 세 번째 p(형제 5번) |
| `p:nth-of-type(1)` | p끼리 1번째 | 첫 번째 p |
| `p:nth-child(1)` | 형제 1번째가 p라면 | 없음 (형제 1번은 div) |

### n 수식

| 쓰는 법 | 결과 (n = 0, 1, 2, …) |
| --- | --- |
| `2n + 1` 또는 `odd` | 1, 3, 5 … 홀수 |
| `2n` 또는 `even` | 2, 4, 6 … 짝수 |
| `3` | 3번째 하나 |
| `3n` (보충) | 3, 6, 9 … |
| `-n + 3` (보충) | 3, 2, 1 → **앞에서 3개** |

- 한 요소에 여러 규칙이 걸리면 **합쳐진다** : 첫 번째 p는 홀수 규칙(빨강) + 1번째 규칙(기울임 `font-style: italic`)이 함께 적용된다.
- 실무 예 : 표의 줄무늬 `tr:nth-child(even) { background: #f5f5f5; }`, 목록 마지막 구분선 없애기 `li:last-child { border-bottom: none; }`

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. 5-9 에서 span :only-of-type 의 띄어쓰기를 없애 span:only-of-type 으로 바꾸면?</summary>

"형제 중 하나뿐인 **span 자신**"을 고르는 뜻이 된다. body 안에 span이 하나뿐이라 **span 전체가 빨갛게** 되고, 안쪽 글자도 색을 상속받아 모두 빨개진다.
</details>

<details>
<summary>Q2. 5-7 의 두 번째 div 에서도 p 가 강조되게 하려면?</summary>

`p:last-of-type`으로 바꾼다. "마지막 자식"이 아니라 "**p 중** 마지막"을 고르므로 뒤에 `h2`가 있어도 선택된다.
</details>

<details>
<summary>Q3. 5-6 에서 p:first-child 를 :first-child 로만 바꾸면?</summary>

태그 조건이 사라져 **모든 부모의 첫째 자식**이 선택된다. 첫 번째 `div`(body의 첫째), 그 안의 첫 `p`, 두 번째 div 안의 `h2`까지 스타일이 적용된다. (`head`도 `html`의 첫째라 선택되지만 화면에 보이지 않는다)
</details>

## 7. 다음 단계

- [CSS 기초 6](2026-12-10-06-css-transition-transform-animation.md) : `:hover`의 변화를 부드럽게 — transition · transform · animation

### 참고 자료

- [MDN — 가상 클래스](https://developer.mozilla.org/ko/docs/Web/CSS/Pseudo-classes)
- [MDN — :nth-child()](https://developer.mozilla.org/ko/docs/Web/CSS/:nth-child)
