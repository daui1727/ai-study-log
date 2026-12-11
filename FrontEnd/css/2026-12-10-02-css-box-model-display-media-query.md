# CSS 기초 2 — 박스 모델, display, 미디어 쿼리

> **학습일** 2026-12-10
> **키워드** `블록` `인라인` `그룹 선택자` `border` `border-bottom` `display` `block` `inline` `inline-block` `박스 모델` `content` `padding` `border` `margin` `box-sizing` `background-color` `@media` `max-width` `반응형 웹`

> 💡 **이 단원의 핵심** : 화면의 모든 요소는 **상자**다. 레이아웃이 이상할 때 "이 상자는 블록인가 인라인인가, 상자 크기는 어디까지인가"를 먼저 묻는 습관이 생기면, 이후 Flexbox · position도 훨씬 쉽게 보인다.

## 1. 학습 목표

- 블록 요소와 인라인 요소가 자리를 차지하는 방식을 **테두리로 눈에 보이게** 확인한다.
- `display`로 태그의 기본 성질을 바꾼다.
- 박스 모델(content · padding · border · margin)의 순서와 각 영역의 역할을 설명한다.
- `@media`로 화면 폭에 따라 스타일이 바뀌는 반응형 페이지를 만든다.

> 블록 · 인라인의 HTML 관점 설명은 [HTML 기초 2](../html/2026-12-09-02-html-semantic-table.md)에서 정리했다.
> STEP 2의 실습은 **HTML(`h1` 하나 + `span` 세 개)은 그대로 두고 `style.css`만 한 줄씩 바꿔 가며** 비교하는 구조다.

## 2. 블록 vs 인라인 — 테두리를 그려 보면 보인다

```css
h1,
span {                        /* 그룹 선택자 : 쉼표로 묶으면 같은 스타일을 한 번에 */
  border: 3px solid red;      /* 단축 속성 = 두께 모양 색 */
}
```

| 구분 | 블록 (`h1`, `p`, `div`) | 인라인 (`span`, `a`, `strong`) |
| --- | --- | --- |
| 가로 폭 | 부모의 **한 줄 전체** (테두리가 화면 끝까지) | **내용만큼** |
| 배치 | 다음 요소는 **아래 줄**로 | **옆으로** 나란히 |
| `width` · `height` | 적용됨 | **무시됨** |
| 위아래 `padding` · `margin` | 다른 요소를 밀어냄 | 배경은 넓어지지만 **줄 간격은 밀어내지 않음** |

- `span` 세 개 사이의 작은 틈은 HTML 코드의 **줄바꿈이 공백 한 칸**으로 보이는 것이다 ([HTML 기초 1](../html/2026-12-09-01-html-structure-basic-tags.md) 공백 규칙).
- `h1, span`(쉼표, 그리고)과 `h1 span`(공백, 안에 있는)을 헷갈리지 않는다.

### 테두리 border

```css
border: 3px solid red;              /* 네 변 모두 */
border-bottom: 1px solid black;     /* 아래만 → 블록 요소라 화면 끝까지 이어지는 '구분선' */
border-left: 8px solid purple;      /* top / right / bottom / left 로 한쪽만 */
```

- 모양 : `solid`(실선), `dashed`(긴 점선), `dotted`(점), `double`(이중선)

## 3. display — 태그의 기본 성질은 바꿀 수 있다

| 값 | 결과 |
| --- | --- |
| `block` | 한 줄 전체 차지. `span`도 블록처럼 한 줄씩 쌓이고 테두리가 화면 끝까지 늘어난다 |
| `inline` | 내용만큼만 차지. `h1`도 `span` 옆에 나란히 선다 (**글자 크기는 그대로** — `display`는 배치 방식만 바꾼다) |
| `inline-block` (보충) | 옆으로 나란히 서면서도 `width` · `height`가 적용된다 (버튼, 배지) |
| `none` (보충) | 화면에서 아예 사라지고 자리도 차지하지 않는다 |
| `flex` | 자식들을 배치하는 컨테이너가 된다 → [CSS 기초 3](2026-12-10-03-css-flexbox.md) |

> 태그를 고를 때는 **의미**(HTML), 배치는 **display**(CSS)로 따로 생각한다. "옆으로 놓고 싶어서 `span`을 쓴다"는 잘못된 이유다.

## 4. 박스 모델

```
┌─────────────── margin (바깥 여백, 투명) ───────────────┐
│  ┌──────────── border (테두리) ─────────────────────┐  │
│  │  ┌───────── padding (안쪽 여백, 배경색 칠해짐) ─┐  │  │
│  │  │                                              │  │  │
│  │  │              content (내용)                  │  │  │
│  │  │                                              │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

| 영역 | 역할 | 배경색 |
| --- | --- | --- |
| content | 글자 · 이미지가 들어가는 곳 (`width` · `height`의 기본 기준) | O |
| padding | 내용과 테두리 사이 **안쪽 여백** | **O** (padding까지 칠해진다) |
| border | 테두리 | 테두리 색 |
| margin | 다른 요소와의 **바깥 여백** | X (투명) |

```css
h1 {
  border-bottom: 1px solid black;
  padding: 10px;        /* 글자와 밑줄 사이에 숨 쉴 공간 */
}
```

### 값 개수에 따른 방향 (padding · margin 공통)

| 쓰는 법 | 뜻 |
| --- | --- |
| `padding: 10px;` | 상하좌우 모두 10px |
| `padding: 0 30px;` | 상하 0, 좌우 30px |
| `padding: 10px 20px 30px;` | 상 10, 좌우 20, 하 30 |
| `padding: 10px 20px 30px 40px;` | 상 · 우 · 하 · 좌 (**시계 방향**) |

### 보충 — box-sizing: border-box

기본값(`content-box`)에서는 `width: 200px`에 `padding`과 `border`가 **더해져** 실제 상자가 더 커진다.

```css
*,
*::before,
*::after {
  box-sizing: border-box;   /* width 안에 padding · border 를 포함 → 내가 쓴 크기 = 실제 크기 */
}
```

대부분의 실무 프로젝트가 CSS 첫 줄에 넣는 설정이다. [HTML 기초 3](../html/2026-12-09-03-html-media-form.md) 폼 실습에서 `width: 100%` 입력창이 부모 밖으로 넘치지 않게 `box-sizing`을 썼던 이유가 이것이었다.

## 5. 페이지 배경과 상속

```css
body {
  background-color: pink;   /* 화면 전체 배경 */
  color: white;             /* 글자색은 상속 → 안쪽 h1, span 이 모두 흰 글자 */
}
```

- `body`에는 페이지 공통 스타일(배경, 글꼴, 글자색)을 준다.
- 색 표기 : 이름(`pink`), 16진수(`#ffc0cb`), `rgb(255, 192, 203)` 모두 같은 색이다.

## 6. 미디어 쿼리 — 반응형 웹

```css
@media (max-width: 1280px) {   /* 화면 폭이 1280px '이하'일 때만 */
  body { background-color: pink; }
}
@media (max-width: 600px) {    /* 600px 이하 (휴대폰) */
  body { background-color: olive; }
}
```

| 화면 폭 | 만족하는 조건 | 결과 |
| --- | --- | --- |
| 1281px 이상 | 없음 | 흰색 (기본) |
| 601 ~ 1280px | 1280 | 분홍 |
| 600px 이하 | 1280 **과** 600 둘 다 | **올리브** (명시도가 같으니 **나중에 쓴 규칙**이 이김) |

- **순서가 결과를 바꾼다** : 두 `@media` 블록의 순서를 바꾸면 600px 이하에서도 분홍이 된다.
- 개발자 도구 **기기 모드(Ctrl + Shift + M)** 로 휴대폰 화면을 흉내 낼 수 있다.
- 휴대폰에서 제대로 동작하려면 HTML에 `<meta name="viewport" content="width=device-width, initial-scale=1.0">`가 있어야 한다.
- 보충 — **모바일 우선(mobile-first)** : 실무에서는 작은 화면용 스타일을 기본으로 쓰고, `@media (min-width: 768px)`처럼 **넓어질 때 덧붙이는** 방식을 많이 쓴다. 큰 → 작은 순으로 덮어쓰는 `max-width` 방식보다 규칙이 덜 꼬인다.

## 7. 실습에서 확인한 점

- 2-1 출발 화면에 직접 `<style>`을 넣어 `h1, span { border: 3px solid red; display: block; }`을 먼저 적용해 봤다. 테두리를 그리니 span이 블록이 되며 한 줄씩 쌓이고 폭이 화면 끝까지 늘어나는 것이 바로 보였다 (2-2 ~ 2-4 내용을 한 번에 확인).
- 이후 페이지 단위 실습([CSS 실습 2 — 블로그 페이지](2026-12-11-08-css-blog-page.md))에서 `* { margin: 0; padding: 0; box-sizing: border-box; }` 초기화를 직접 써 보며 박스 모델을 다시 적용했다.

## 8. 예측하고 확인할 질문

<details>
<summary>Q1. 2-3 (display: inline) 상태에서 span 에 width: 100px 을 주면?</summary>

적용되지 않는다. 인라인 요소는 `width` · `height`를 무시한다. `display: block`(2-4)이나 `inline-block`으로 바꾸면 적용된다.
</details>

<details>
<summary>Q2. 2-4 에서 span 의 테두리가 화면 끝까지 늘어나는 이유는?</summary>

`display: block`이 되면 `width`를 주지 않은 블록 요소는 **부모(body)의 가로 폭 전체**를 차지하기 때문이다. 테두리는 상자의 크기를 그대로 보여 준다.
</details>

<details>
<summary>Q3. 2-2 에서 쉼표를 지우고 h1 span 으로 쓰면?</summary>

"`h1` 안에 있는 `span`"이라는 후손 선택자가 된다. 이 HTML에는 `h1` 안에 `span`이 없으므로 **아무것도 선택되지 않아** 테두리가 사라진다.
</details>

## 9. 다음 단계

- [CSS 기초 3](2026-12-10-03-css-flexbox.md) : 블록 상자를 가로로 나란히 놓고, 가운데에 놓는 방법 — Flexbox

### 참고 자료

- [MDN — 박스 모델](https://developer.mozilla.org/ko/docs/Learn/CSS/Building_blocks/The_box_model)
- [MDN — display](https://developer.mozilla.org/ko/docs/Web/CSS/display)
- [MDN — 미디어 쿼리 사용하기](https://developer.mozilla.org/ko/docs/Web/CSS/CSS_media_queries/Using_media_queries)
