# FrontEnd 학습 기록

백엔드에서 만든 API를 화면과 연결하기 위해 HTML · CSS · JavaScript를 공부한 과정을 정리합니다.
HTML은 46개의 작은 예제(문서 뼈대 → 기본 태그 → 의미와 개발자 도구 → 표 → 이미지 · 멀티미디어 → 폼)를 따라 하며 익혔고,
강의 자료로 `head` 메타데이터 · 오픈그래프 · 웹 표준 · 웹 접근성을 보충했습니다.
CSS는 57개의 작은 예제(선택자 → 박스 모델 → Flexbox → position → 가상 클래스 → 애니메이션)를 **CSS가 지워진 빈칸 파일에 직접 작성**하며 익혔습니다.

## 학습 흐름

```
HTML 1  문서 구조와 기본 태그 — DOCTYPE · head · body, 요소 · 속성, 텍스트 · 목록
 ↓
HTML 2  의미와 배치, 표 — 시맨틱 태그, 블록 vs 인라인, 개발자 도구, table · colspan · rowspan
 ↓
HTML 3  멀티미디어와 폼 — 절대 · 상대 경로, img · a · audio · video · iframe, GET vs POST, 입력 요소, 입력 검사
 ↓
HTML 4  head와 웹 표준 · 접근성 — link · script · base, 오픈그래프, 웹 표준, WCAG
 ↓
CSS 1   연결 방법과 선택자 — style · link, *, 태그, #id, .class, 후손 · 자식, 캐스케이드
 ↓
CSS 2   박스 모델 · display · 반응형 — border, padding, block vs inline, @media
 ↓
CSS 3   Flexbox — 주축 · 교차축, justify-content, align-items, flex-direction, 가운데 정렬 공식
 ↓
CSS 4   position — static · relative · absolute · fixed, 기준 조상, relative + absolute
 ↓
CSS 5   가상 클래스 — :hover · :focus · :visited · :disabled, -child vs -of-type
 ↓
CSS 6   움직임 — transition, transform, @keyframes · animation
 ↓
실습    빈 파일에서 직접 만들기 — 페이지 뼈대(flex · gap), 블로그 페이지(풀다운 메뉴 · 리팩터링), 프로필 카드(position · animation + JS)
 ↓
JS      (예정) DOM 조작, 이벤트, fetch
```

## 학습 목록

| 순서 | 날짜 | 주제 | 핵심 키워드 | 문서 |
|---|---|---|---|---|
| 1 | 2026-12-09 | HTML 기초 1 — 문서 구조와 기본 태그 | 웹 3대 기술, 요소 · 속성, `head` / `body`, `meta`, DOM, Emmet, `strong` vs `b`, `ul` / `ol` / `dl` | [정리 보기](html/2026-12-09-01-html-structure-basic-tags.md) |
| 2 | 2026-12-09 | HTML 기초 2 — 시맨틱 태그, 블록 vs 인라인, 표 | 시맨틱 레이아웃, SEO, `display`, F12, `caption`, `thead` / `tbody` / `tfoot`, `colspan` · `rowspan` | [정리 보기](html/2026-12-09-02-html-semantic-table.md) |
| 3 | 2026-12-09 | HTML 기초 3 — 이미지 · 멀티미디어와 폼 | 절대 · 상대 경로, `figure`, `loading="lazy"`, `a href` · `target`, `autoplay muted`, `iframe`, GET vs POST, `name`, `required` · `pattern` | [정리 보기](html/2026-12-09-03-html-media-form.md) |
| 4 | 2026-12-10 | HTML 기초 4 — head 메타데이터, 오픈그래프, 웹 표준과 접근성 | `link` · `script defer` · `base`, 파비콘, `og:` 태그, 트위터 카드, W3C · WHATWG, WCAG 4원칙 | [정리 보기](html/2026-12-10-04-html-head-web-standard-accessibility.md) |
| 5 | 2026-12-10 | CSS 기초 1 — 연결 방법과 선택자 | 내부 · 외부 스타일, user agent stylesheet, `*` · `p` · `#id` · `.class`, 다중 클래스, `div p` vs `div > p`, 명시도, 상속 | [정리 보기](css/2026-12-10-01-css-basics-selectors.md) |
| 6 | 2026-12-10 | CSS 기초 2 — 박스 모델, display, 미디어 쿼리 | 그룹 선택자, `border`, `display: block / inline`, content · padding · border · margin, `box-sizing`, `@media (max-width)` | [정리 보기](css/2026-12-10-02-css-box-model-display-media-query.md) |
| 7 | 2026-12-10 | CSS 기초 3 — Flexbox 레이아웃 | flex 컨테이너 · 아이템, 주축 · 교차축, `justify-content`, `align-items: stretch`, `flex-direction`, 가운데 정렬 공식 | [정리 보기](css/2026-12-10-03-css-flexbox.md) |
| 8 | 2026-12-10 | CSS 기초 4 — position | 보통 흐름, `relative` 누적, `absolute` 기준 조상, `relative + absolute`, `fixed`, `opacity`, `vh` | [정리 보기](css/2026-12-10-04-css-position.md) |
| 9 | 2026-12-10 | CSS 기초 5 — 가상 클래스 선택자 | `:hover` · `:active` · `:focus`, `:visited`, `:disabled`, `:first-child`, `:nth-of-type()` vs `:nth-child()`, `2n + 1` | [정리 보기](css/2026-12-10-05-css-pseudo-class.md) |
| 10 | 2026-12-10 | CSS 기초 6 — transition · transform · animation | `transition`, `rotate` · `skew` · `scale` · `translate`, 변형 순서, 레이아웃 영향 없음, `@keyframes`, `infinite` · `alternate` | [정리 보기](css/2026-12-10-06-css-transition-transform-animation.md) |
| 11 | 2026-12-11 | CSS 실습 1 — Flexbox로 페이지 뼈대 만들기 | margin → `gap`, 고정 폭 → `flex: 1`, CSS 변수, flex 아이템은 직계 자식만 | [정리 보기](css/2026-12-11-07-css-layout-practice.md) |
| 12 | 2026-12-11 | CSS 실습 2 — 블로그 페이지 만들기와 다시 고치기 | 초기화, `margin: 0 auto`, 풀다운 메뉴, `z-index`, 검색창, 1차 작성본 → 개선본 비교, float | [정리 보기](css/2026-12-11-08-css-blog-page.md) |
| 13 | 2026-12-11 | CSS 실습 3 — 프로필 카드와 글리치 효과 | `overflow: hidden`, `object-fit`, 버튼 눌림 효과, `@keyframes`, `pointer-events`, JS `classList`로 상태 전환 | [정리 보기](css/2026-12-11-09-css-profile-card.md) |

## 태그 치트시트

| 분류 | 태그 |
|---|---|
| 문서 구조 | `<!DOCTYPE html>`, `<html lang>`, `<head>`, `<body>` |
| 메타 정보 | `<meta charset>`, `<meta name="viewport">`, `<meta name="description">`, `<title>` |
| 외부 파일 · 기타 head | `<link rel="stylesheet">`, `<link rel="icon">`, `<script src defer>`, `<style>`, `<base href>` |
| 공유 미리보기 | `<meta property="og:title / og:description / og:image / og:url">`, `<meta name="twitter:card">` |
| 텍스트 | `<h1>`~`<h6>`, `<p>`, `<br>`, `<hr>`, `<strong>`, `<em>` |
| 링크 | `<a href target>`, `href="#id"`, `mailto:`, `tel:` |
| 영역 묶기 | `<div>` (블록), `<span>` (인라인) |
| 목록 | `<ul>`, `<ol>`, `<li>`, `<dl>` · `<dt>` · `<dd>`, 중첩 목록 |
| 표 | `<table>`, `<caption>`, `<tr>`, `<th scope>`, `<td colspan rowspan>`, `<thead>` · `<tbody>` · `<tfoot>` |
| 이미지 | `<img src alt width height loading>`, `<figure>` · `<figcaption>` |
| 멀티미디어 | `<audio controls>`, `<video controls poster autoplay muted loop preload>`, `<source type>`, `<iframe title>` |
| 폼 | `<form action method enctype>`, `<label for>`, `<input type id name value placeholder>`, `<button type>` |
| 폼 입력 | `<select>` · `<optgroup>` · `<option>`, `<datalist>`, `<textarea rows cols>`, `<fieldset>` · `<legend>` |
| 입력 검사 | `required`, `minlength` · `maxlength`, `min` · `max` · `step`, `pattern`, `readonly`, `disabled`, `autofocus` |
| 시맨틱 | `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` |
| CSS 맛보기 | `<style>`, `background-image`, `display`, `:hover`, `:invalid` · `:valid`, `:focus` · `outline`, `box-sizing` |

## CSS 치트시트

| 분류 | 속성 · 선택자 | 정리 |
|---|---|---|
| 연결 | `<style>`, `<link rel="stylesheet" href="style.css">` | CSS 1 |
| 선택자 | `*`, `p`, `#id`, `.class`, `.a.b`, `div p`, `div > p`, `h1, span` | CSS 1 · 2 |
| 글자 | `color`, `font-size`, `font-weight`, `font-style`, `text-align` | CSS 1 · 5 |
| 박스 | `width`, `height`, `border`, `border-bottom`, `padding`, `margin`, `border-radius`, `box-sizing` | CSS 2 · 6 |
| 배경 · 투명도 | `background-color`, `background`, `opacity` | CSS 1 · 4 |
| 배치 | `display: block / inline / inline-block / none / flex` | CSS 2 · 3 |
| Flexbox | `flex-direction`, `justify-content`, `align-items` (+ `gap`, `flex-wrap`) | CSS 3 |
| 위치 | `position: static / relative / absolute / fixed`, `top` · `right` · `bottom` · `left` | CSS 4 |
| 반응형 | `@media (max-width: 600px) { }`, `vh` | CSS 2 · 4 |
| 가상 클래스 | `:hover`, `:active`, `:focus`, `:visited`, `:disabled`, `:first-child`, `:last-child`, `:nth-of-type()`, `:only-of-type` | CSS 5 |
| 움직임 | `transition`, `transform: rotate() skew() scale() translate()`, `@keyframes`, `animation` | CSS 6 |

### 헷갈리는 짝 한 번에 보기

| 짝 | 구분 기준 |
|---|---|
| `h1, span` vs `h1 span` | 쉼표 = 그리고 / 공백 = 안에 있는 |
| `id` vs `class` | 페이지에 하나 / 여러 개, 스타일링은 class가 기본 |
| `block` vs `inline` | 한 줄 전체 · 크기 지정 O / 내용만큼 · `width` 무시 |
| `padding` vs `margin` | 테두리 안쪽(배경 칠해짐) / 바깥쪽(투명) |
| `justify-content` vs `align-items` | 주축 / 교차축 (가로 · 세로가 아님!) |
| `relative` vs `absolute` | 내 자리 기준 · 자리 남김 / 조상 기준 · 자리 없어짐 |
| `:first-child` vs `:first-of-type` | 모든 형제 중 첫째 / 같은 태그 중 첫째 |
| `transition` vs `animation` | 값이 바뀔 때 한 번 / 스스로 반복 |
| `width` · `top` vs `transform` | 주변을 밀어냄 / 그려지는 모습만 바뀜 |

## 사용 환경

| 구분 | 내용 |
|---|---|
| 에디터 | VS Code (Emmet 기본 내장) |
| 브라우저 | Chrome 개발자 도구 (F12) |
| 실습 | 각 레슨 폴더의 `index.html`을 브라우저로 열고, 수정 → 저장 → 새로고침(F5) |

## 연결된 학습

- [FastAPI 학습 기록](../fastapi/README.md) : 폼이 보낸 값(`name`)을 서버에서 받아 처리
- FastAPI 메모앱 과제 : Jinja2로 그린 HTML 화면에서 JavaScript `fetch`로 API를 호출

## 학습 원칙

- 태그를 외우기보다 "이 내용은 어떤 의미인가"를 먼저 생각하고 태그를 고른다.
- 결과를 먼저 예측하고, 브라우저와 개발자 도구로 확인한다.
- 실습 과제에서 직접 실험한 결과를 함께 남긴다.

## CSS를 공부하며 정한 방법

CSS는 문법이 단순한 대신 **"왜 이렇게 보이지?"** 를 스스로 설명하지 못하면 결과를 운에 맡기게 된다.
57개 예제를 따라가면서, 단순히 결과를 보는 것보다 실력이 느는 방법이 무엇일지 고민하고 아래처럼 정리했다.

| 방법 | 실천 | 이유 |
|---|---|---|
| **빈칸에 직접 쓰기** | 실습 파일의 CSS가 지워져 있어, 교안을 보지 않고 주석(`✏️ 코드 3줄`)만 보고 채운다 | 보고 따라 치면 "아는 느낌"만 남는다. 빈칸을 채우려면 문법을 떠올려야 해서 기억에 오래 남는다 |
| **한 번에 한 줄만 바꾸기** | 각 STEP은 HTML을 고정하고 CSS 한 줄만 바꿔 비교하는 구조다. 과제를 풀 때도 한 줄씩만 바꾼다 | 여러 줄을 동시에 바꾸면 어떤 줄이 원인인지 알 수 없다. 3-6에서 상자를 늘린 원인은 적혀 있던 `justify-content: stretch`가 아니라 **보이지 않는 기본값** `align-items: stretch`였다 |
| **결과를 먼저 예측하기** | 새로고침 전에 결과를 말로 먼저 예측한다. 노트의 질문도 답을 접어(`<details>`) 두었다 | 틀린 예측이 가장 많이 배우는 순간이다. 다시 볼 때도 답을 가리고 스스로 설명해 본다 |
| **"기준이 누구인가"로 묻기** | 속성을 외우기보다 기준을 먼저 확인한다 | flex는 **부모**에, `absolute`는 **position 조상** 기준, `fixed`는 **화면** 기준, `transform`은 **자기 자신**. 기준을 알면 처음 보는 코드도 읽힌다 |
| **헷갈리는 것은 짝으로 표 만들기** | 위의 "헷갈리는 짝" 표처럼 정리했다 | 비슷한 두 개를 따로 외우면 섞인다. 차이점 한 줄로 구분해 두면 오래 간다 |
| **개발자 도구로 답 찾기** | Styles 패널의 취소선(우선순위에서 진 규칙), 박스 모델 그림, 기기 모드(Ctrl + Shift + M)를 확인한다 | CSS는 틀려도 에러 없이 조용히 무시된다. "왜 안 먹지?"의 답은 대부분 개발자 도구에 있다 |
| **MDN으로 교차 확인** | 교안 설명을 MDN과 비교하고, 보충한 내용(명시도, `box-sizing`, `:focus-visible`, `prefers-reduced-motion`)은 노트에 "보충"으로 표시했다 | 한 자료만 보면 그 자료의 빈틈도 그대로 배운다 |
| **같은 화면 두 번 만들기** | 페이지 뼈대를 margin으로 한 번, `gap` · `flex: 1`로 한 번 만들었다. 블로그 페이지는 1차 작성본과 개선본을 나란히 비교했다 | 첫 코드의 불편함은 다시 만들어 볼 때 보인다. 결과가 같아도 **고치기 쉬운 코드**가 더 좋은 코드다 |

### 다음에 해 볼 것

- ~~예제가 아닌 실제 화면 하나를 Flexbox + position으로 처음부터 만들어 본다.~~ → [실습 1 ~ 3](css/2026-12-11-07-css-layout-practice.md)에서 진행
- 블로그 페이지에 `@media`를 넣어 휴대폰 폭에서는 사이드바가 본문 아래로 내려가게 만든다.
- FastAPI 메모앱 템플릿의 CSS를 읽으며 이번에 배운 속성이 어디에 쓰였는지 찾아본다.
- 반응형은 모바일 화면부터 만들고 `min-width`로 넓혀 가는 방식으로 연습한다.
