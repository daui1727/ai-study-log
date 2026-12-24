# FrontEnd 학습 기록

백엔드에서 만든 API를 화면과 연결하기 위해 HTML · CSS · JavaScript를 공부한 과정을 정리합니다.
HTML은 46개의 작은 예제(문서 뼈대 → 기본 태그 → 의미와 개발자 도구 → 표 → 이미지 · 멀티미디어 → 폼)를 따라 하며 익혔고,
강의 자료로 `head` 메타데이터 · 오픈그래프 · 웹 표준 · 웹 접근성을 보충했습니다.
CSS는 57개의 작은 예제(선택자 → 박스 모델 → Flexbox → position → 가상 클래스 → 애니메이션)를 **CSS가 지워진 빈칸 파일에 직접 작성**하며 익혔습니다.
JavaScript는 기본 문법(출력 → 변수 → 조건 → 배열 → 반복 → 함수 → 콜백 → 객체)을 **TODO 주석을 따라 직접 작성하고 콘솔로 확인**하며 익히고, 장바구니 계산기로 종합했습니다.
이어서 콜백 함수 실습 10단계(함수도 값 → 배열 메서드 직접 구현 → reduce · sort → 체이닝 → 이벤트 → 비동기)를 풀고, 미니 쇼핑몰로 묶었습니다.
이후 클로저로 "값이 남는 이유"를 정리하고, 객체 실습(속성 · 참조 · CRUD · JSON · 클래스)으로 데이터를 다루는 방법을 넓혔습니다.
DOM은 **선택 → 탐색 → 생성 · 삭제 → 속성 · class** 순서를 익히고 [dom](dom) 폴더에 5개 노트로 정리했습니다.
Node.js는 **구조 · 이벤트 루프 → 비동기 처리 → HTTP 서버 · 부하 테스트** 순서로 [Nodejs](Nodejs) 폴더에 3개 노트로 정리했습니다.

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
JS 1    출력 · 변수 · 자료형 — alert vs console.log, let · const, typeof, '10' + 5, 0.1 + 0.2
 ↓
JS 2    조건문 — if · else if 순서, === vs ==, && · ||, Date 범위, NaN
 ↓
JS 3    배열 · 반복문 — 인덱스 · length · push · includes, for · while · break, 누적
 ↓
JS 4    함수 · 콜백 · 객체 — 함수 선언 vs 표현식, 화살표 함수, filter · map, 객체 배열
 ↓
실습    장바구니 계산기 — 요구사항 → 문법 매핑, 함수 분리, filter · map, 삼항 연산자
 ↓
콜백 1  함수도 값이다 — f vs f(), 고차 함수, 콜백 계산기, myForEach · myMap · myFilter 직접 구현
 ↓
콜백 2  배열 메서드 — map · filter · reduce · sort · find · some · every, 메서드 체이닝 정산 리포트
 ↓
콜백 3  이벤트 리스너 — addEventListener, e.target, preventDefault, 이벤트 위임, { once: true }
 ↓
콜백 4  비동기 — setTimeout 실행 순서, 에러 우선 콜백, 콜백 지옥 → Promise · async/await
 ↓
실습    미니 쇼핑몰 — 상태 → 계산 → render, SORTERS, 이벤트 위임 장바구니, debounce
 ↓
과제    배달 앱 주문 처리 — 실패 조건 순서, 4단계 async/await, Promise.all 동시 요청 (풀기 전 정리)
 ↓
클로저  렉시컬 스코프, 상태 숨기기, 버튼별 카운터, var vs let
 ↓
객체 1  속성 · 메서드 · this · 순회 (entries ⇄ fromEntries)
 ↓
객체 2  참조와 복사, 구조 분해 · 전개
 ↓
객체 3  객체 배열 CRUD, JSON 변환과 집계
 ↓
객체 4  클래스 · 상속, 도서 대출 프로젝트 (작성 중)
 ↓
DOM 1   요소 선택 — id · class · CSS 선택자, 읽기 · 바꾸기 · 이벤트
 ↓
DOM 2   살아있는 목록 vs 정적 목록, 반복 중 삭제
 ↓
DOM 3   트리 탐색 — 부모 · 자식 · 형제, Node vs Element
 ↓
DOM 4   생성 · 삽입 · 삭제 · 교체, 입력값 안전 출력
 ↓
DOM 5   attribute vs property, classList와 style
 ↓
Node 1  구조와 이벤트 루프 — V8 · libuv · 스레드 풀, 실행 순서
 ↓
Node 2  비동기 처리 — 콜백 → Promise → async/await, Promise.all
 ↓
Node 3  HTTP 서버 — 요청 · 응답 흐름, fetch, k6 부하 테스트
 ↓
다음    (예정) fetch로 FastAPI 연결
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
| 14 | 2026-12-14 | JavaScript 기초 1 — 출력, 변수와 자료형 | `alert` vs `console.log`, 템플릿 문자열, `const` 기본, `typeof`, `'10' + 5`, `0.1 + 0.2`, `Number.EPSILON` | [정리 보기](js/2026-12-14-01-js-output-variable-type.md) |
| 15 | 2026-12-14 | JavaScript 기초 2 — 조건문과 논리 연산자 | `else if` 순서, `===` vs `==`, `&&` · `\|\|` · `%`, `getMonth() + 1`, `getDay()` vs `getDate()`, `NaN` | [정리 보기](js/2026-12-14-02-js-condition.md) |
| 16 | 2026-12-14 | JavaScript 기초 3 — 배열과 반복문 | 인덱스 · `length - 1`, `push` · `includes`, `undefined` vs 에러, `?.`, 누적 변수, `break`, 별 트리 | [정리 보기](js/2026-12-14-03-js-array-loop.md) |
| 17 | 2026-12-14 | JavaScript 기초 4 — 함수, 화살표 함수, 콜백, 객체 | 호이스팅, 화살표 함수 생략 규칙, `=> ({ })`, 콜백, `forEach` · `filter` · `map`, `this`, `obj[key]`, 객체 배열 | [정리 보기](js/2026-12-14-04-js-function-callback-object.md) |
| 18 | 2026-12-14 | JavaScript 실습 — 장바구니 계산기 | 요구사항 → 문법 매핑, 설정 · 데이터 · 함수 · 흐름 분리, `filter` · `map`, 삼항 연산자, `toLocaleString`, `console.table` | [정리 보기](js/2026-12-14-05-js-cart-total.md) |
| 19 | 2026-12-16 | JavaScript 콜백 1 — 함수도 값이다, 배열 메서드 직접 만들기 | `f` vs `f()`, 고차 함수, 객체에 함수 저장(`ops`), `myForEach` · `myMap` · `myFilter`, 배열 `===`는 참조 비교 | [정리 보기](js/2026-12-16-06-js-callback-basics.md) |
| 20 | 2026-12-16 | JavaScript 콜백 2 — 배열 메서드와 체이닝 | `reduce` 초기값 · 그룹별 합계, `sort` 비교 콜백 · 원본 변경 · `[...arr]`, `find` · `some` · `every`, `filter → map → sort → reduce` | [정리 보기](js/2026-12-16-07-js-array-method-callback.md) |
| 21 | 2026-12-16 | JavaScript 콜백 3 — 이벤트 리스너 콜백 | `addEventListener`, `e.target`, `preventDefault`, `textContent` vs `innerHTML`, 버블링 · 이벤트 위임, `closest`, `{ once: true }` | [정리 보기](js/2026-12-16-08-js-event-listener.md) |
| 22 | 2026-12-16 | JavaScript 콜백 4 — 비동기 콜백 | `setTimeout(fn, 0)` 순서, 이벤트 루프, 에러 우선 콜백, 콜백 지옥, `promisify`, `async` · `await` · `try/catch` | [정리 보기](js/2026-12-16-09-js-async-callback.md) |
| 23 | 2026-12-16 | JavaScript 콜백 종합 — 미니 쇼핑몰 | 상태 → 계산 → `render`, 비교 콜백 객체, `map + join`, `data-id` 문자열, 이벤트 위임, `debounce` · 클로저 | [정리 보기](js/2026-12-16-10-js-mini-shop.md) |
| 24 | 2026-12-16 | JavaScript 콜백 실무 과제 — 배달 앱 주문 처리 (풀기 전 정리) | 타이머끼리의 순서, 실패 조건 검사 순서, `=== undefined` vs falsy, 4단계 `async/await`, `Promise.all` · 구조 분해, 순차 vs 동시 | [정리 보기](js/2026-12-16-11-js-async-delivery-practice.md) |
| 25 | 2026-12-17 | JavaScript 클로저 — 렉시컬 스코프와 상태 숨기기 | 렉시컬 스코프, 클로저, 정보 은닉, 버튼별 카운터, `var` vs `let`, 즉시 실행 함수 | [정리 보기](js/2026-12-17-12-js-closure-scope.md) |
| 26 | 2026-12-21 | JavaScript 객체 1 — 속성, 메서드와 this, 순회 | `delete` · `in`, `?.` · `??`, `this`, 메서드 체이닝, `Object.entries` · `fromEntries` | [정리 보기](js/2026-12-21-13-js-object-method-iteration.md) |
| 27 | 2026-12-21 | JavaScript 객체 2 — 참조와 복사, 구조 분해 | 원시값 vs 참조, 얕은 · 깊은 복사, `structuredClone`, `freeze`, 구조 분해, 전개 | [정리 보기](js/2026-12-21-14-js-reference-copy-destructuring.md) |
| 28 | 2026-12-21 | JavaScript 객체 3 — 객체 배열 CRUD와 JSON | 불변 CRUD, 색인 `Map`, `JSON.parse` · `stringify`, `try · catch`, `reduce` 집계 | [정리 보기](js/2026-12-21-15-js-object-array-json.md) |
| 29 | 2026-12-21 | JavaScript 객체 4 — 클래스와 도서 대출 프로젝트 (작성 중) | `prototype`, `class`, getter · `static` · `#private`, `extends` · `super`, `localStorage` | [정리 보기](js/2026-12-21-16-js-class-library-practice.md) |
| 30 | 2026-12-22 | DOM 1 — 요소 선택하고 바꾸기 | `getElementById`, `querySelector(All)`, CSS 선택자, `null`, `textContent`, `value` | [정리 보기](dom/2026-12-22-01-dom-select-elements.md) |
| 31 | 2026-12-22 | DOM 2 — HTMLCollection과 NodeList | live · static, 반복 중 삭제, `Array.from`, 역순 반복 | [정리 보기](dom/2026-12-22-02-dom-collection-live-static.md) |
| 32 | 2026-12-22 | DOM 3 — 트리 탐색, Node와 Element | 부모 · 자식 · 형제, `closest`, `childNodes` vs `children`, `nodeType` | [정리 보기](dom/2026-12-22-03-dom-traversal-node-element.md) |
| 33 | 2026-12-22 | DOM 4 — 생성 · 삽입 · 삭제 · 교체 | `createElement`, `append` · `prepend`, `DocumentFragment`, `replaceChild`, XSS | [정리 보기](dom/2026-12-22-04-dom-create-insert-remove.md) |
| 34 | 2026-12-23 | DOM 5 — 속성과 프로퍼티, class와 style | attribute vs property, `checked`, `classList`, `getComputedStyle` | [정리 보기](dom/2026-12-23-05-dom-attribute-class-style.md) |
| 35 | 2026-12-23 | Node.js 1 — 구조와 이벤트 루프 | V8, libuv, 스레드 풀, 블로킹, `nextTick` · 마이크로태스크 · `setImmediate` | [정리 보기](Nodejs/2026-12-23-01-nodejs-architecture-event-loop.md) |
| 36 | 2026-12-23 | Node.js 2 — 콜백 · Promise · async/await | 에러 우선 콜백, 체이닝, 에러 처리, `all` · `allSettled` · `race` · `any`, `promisify` | [정리 보기](Nodejs/2026-12-23-02-nodejs-callback-promise-async.md) |
| 37 | 2026-12-23 | Node.js 3 — HTTP 서버, API 호출, 부하 테스트 | `http.createServer`, 라우팅, `fetch` · `res.ok`, 재시도, `k6`, p95 | [정리 보기](Nodejs/2026-12-23-03-nodejs-http-server-load-test.md) |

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

## JavaScript 치트시트

| 분류 | 코드 | 정리 |
|---|---|---|
| 출력 | `console.log(a, b)`, `` `문장 ${값}` ``, `console.table(배열)` | JS 1 · 실습 |
| 변수 | `const`(기본), `let`(바뀔 때만), `typeof` | JS 1 |
| 형 변환 | `Number('10')`, `parseInt('85')`, `Number.isNaN(x)` | JS 1 · 2 |
| 숫자 | `Math.round()`, `toFixed(2)`(문자열!), `toLocaleString('ko-KR')` | JS 1 · 실습 |
| 조건 | `if` · `else if` · `else`, `===` · `!==`, `&&` · `\|\|` · `!`, `조건 ? A : B` | JS 2 · 실습 |
| 날짜 | `getFullYear()`, `getMonth() + 1`, `getDate()`, `getDay()`, `getHours()` | JS 2 |
| 배열 | `arr[i]`, `arr.length`, `arr[arr.length - 1]`, `push`, `includes`, `?.` | JS 3 |
| 반복 | `for (let i = 0; i < arr.length; i++)`, `while`, `break`, `continue` | JS 3 |
| 함수 | `function f() {}`, `const f = () => {}`, `x => x * 2`, `() => ({ })` | JS 4 |
| 콜백 | `forEach`, `filter`, `map`, `setTimeout(f, ms)` | JS 4 · 실습 |
| 객체 | `{ 키: 값 }`, `obj.key` · `obj[key]`, 메서드 · `this`, `for (const key in obj)` | JS 4 |
| 배열 메서드 | `reduce((acc, x) => …, 초기값)`, `[...arr].sort((a, b) => a - b)`, `find` · `findIndex` · `some` · `every`, `Object.entries` | 콜백 2 |
| 이벤트 | `el.addEventListener('click', fn)`, `e.target`, `e.preventDefault()`, `closest()`, `dataset`, `{ once: true }` | 콜백 3 · 종합 |
| 비동기 | `setTimeout` · `clearTimeout`, `(err, data) =>`, `new Promise((resolve, reject) => …)`, `async` · `await` · `try/catch`, `Promise.all([...])` | 콜백 4 · 종합 · 과제 |
| 클로저 | 함수 안의 `let` + 함수 반환, `(function () { … }())` | 클로저 |
| 객체 다루기 | `delete`, `'키' in obj`, `??`, `Object.keys · values · entries · fromEntries` | 객체 1 |
| 복사 | `{ ...obj }`(얕은), `structuredClone(obj)`(깊은), `Object.freeze()` | 객체 2 |
| 구조 분해 | `const { a, b = 1, ...rest } = obj`, `const [x, ...others] = arr` | 객체 2 |
| JSON | `JSON.parse(문자열)`, `JSON.stringify(객체)`, `new Map(쌍 배열)` | 객체 3 |
| 클래스 | `class`, `constructor`, `get` · `set`, `static`, `#필드`, `extends`, `super` | 객체 4 |

### 헷갈리는 짝 한 번에 보기 (JS)

| 짝 | 구분 기준 |
|---|---|
| `alert` vs `console.log` | 화면을 멈춤 / 멈추지 않음 · 디버깅용 |
| `let` vs `const` | 다시 대입 가능 / 불가 — 기본은 `const` |
| `'10' + 5` vs `'10' - 5` | `+`만 문자열 연결(`'105'`) / 나머지는 숫자 계산(`5`) |
| `==` vs `===` | 자료형을 바꿔 비교 / 자료형까지 비교 — 항상 `===` |
| `getDay()` vs `getDate()` | 요일 0 ~ 6 / 날짜 1 ~ 31 |
| `arr[10]` vs `arr[10].length` | `undefined`(에러 아님) / TypeError |
| `break` vs `continue` | 반복 끝 / 이번 회차만 건너뜀 |
| `function` 선언 vs `const` 함수 | 선언 전 호출 가능(호이스팅) / 불가 |
| `f` vs `f()` | 함수 자체(콜백으로 넘김) / 실행한 결과 |
| `filter` vs `map` | 조건에 맞는 요소만(길이 ≤) / 바꾼 값(길이 =) |
| `obj.key` vs `obj[key]` | 이름이 'key'인 속성 / 변수 key에 담긴 이름의 속성 |
| `map` vs `forEach` | 새 배열을 return / `undefined` (체이닝 불가) |
| `find` vs `filter` | 첫 요소 하나(없으면 `undefined`) / 배열(없으면 `[]`) |
| `sort` vs `map` · `filter` | 원본을 바꿈 → `[...arr]` 복사 후 / 새 배열, 원본 그대로 |
| `input` vs `change` | 값이 바뀔 때마다 / 값이 확정될 때 |
| `textContent` vs `innerHTML` | 글자 그대로 (사용자 입력) / HTML로 해석 (내가 쓴 틀) |
| `return` vs 콜백 (비동기) | 바로 결과를 줌 / 나중에 끝나는 결과를 전달 |
| `await` 여러 번 vs `Promise.all` | 앞 결과가 필요할 때 순차(시간 합) / 서로 필요 없을 때 동시(가장 느린 것 하나) |
| `!obj[key]` vs `obj[key] === undefined` | 0 · '' 도 없다고 판단 / 정말 값이 없을 때만 |
| `\|\|` vs `??` | 0 · ''도 기본값으로 바꿈 / `null` · `undefined`만 |
| `b = a` vs `{ ...a }` vs `structuredClone(a)` | 같은 객체 / 한 겹 복사 / 전체 복사 |
| `const` vs `Object.freeze` | 재할당을 막음 / 속성 변경을 막음(한 겹) |
| 객체 속성 vs 클로저 변수 · `#private` | 밖에서 바꿀 수 있음 / 메서드로만 |

## DOM 치트시트

```text
① 선택  →  ② 읽기 · 바꾸기  →  ③ 이벤트 연결  →  화면 갱신
```

| 분류 | 코드 형식 | 정리 |
|---|---|---|
| 선택 | `getElementById('id')`, `querySelector('#box .item')`, `querySelectorAll('.item')` | DOM 1 |
| 읽기 · 바꾸기 | `el.textContent`, `input.value`, `el.style.backgroundColor` | DOM 1 |
| 반복 적용 | `목록.forEach((el, i) => …)`, `Array.from(컬렉션)` | DOM 2 |
| 탐색 | `parentElement`, `children`, `nextElementSibling`, `closest('.card')` | DOM 3 |
| 생성 · 삽입 | `createElement` → `textContent` → `append` · `prepend` · `insertBefore` | DOM 4 |
| 삭제 · 교체 | `el.remove()`, `parent.replaceChild(새것, 헌것)` | DOM 4 |
| 속성 · class | `getAttribute` · `setAttribute`, `classList.add · toggle · contains` | DOM 5 |

### 헷갈리는 짝 한 번에 보기 (DOM)

| 짝 | 구분 기준 |
|---|---|
| `getElementById('a')` vs `querySelector('#a')` | `#` 없이 / `#`을 붙여서 |
| `getElementsBy…` vs `querySelectorAll` | 살아있는 목록 / 찾은 순간의 목록 |
| `children` vs `childNodes` | 요소만 / 공백 텍스트까지 |
| `appendChild` vs `append` | 노드 1개 / 여러 개 · 문자열 |
| `textContent` vs `innerText` | 숨긴 글자 포함 / 화면에 보이는 글자 |
| attribute vs property | HTML에 적힌 처음 값 / 지금 값 |
| `classList` vs `style` | 상태에 따른 모양 / 계산되는 값 |

## Node.js 치트시트

```text
① 요청 · 작업  →  ② libuv · OS에 위임  →  ③ 콜백 큐  →  ④ 이벤트 루프가 실행
```

| 분류 | 코드 형식 | 정리 |
|---|---|---|
| 실행 순서 | 동기 → `process.nextTick` → `Promise` → `setTimeout` · I/O · `setImmediate` | Node 1 |
| 비동기 | `(err, data) =>`, `then` · `catch`, `async` · `await`, `Promise.all` | Node 2 |
| 내장 API | `fs/promises`, `timers/promises`, `promisify`, `events.once` | Node 2 |
| 서버 | `createServer((req, res) => …)`, `res.end()`, `listen(포트)` | Node 3 |
| 호출 · 측정 | `fetch` + `res.ok`, `AbortSignal.timeout(ms)`, `k6 run` | Node 3 |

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

## JavaScript를 공부하며 정한 방법

CSS는 틀리면 화면이 이상해 보이기라도 하지만, JS는 **틀린 값이 조용히 흘러가다가** 나중에 엉뚱한 곳에서 문제가 된다 (`'10' + 5`, `undefined`, `NaN`).
첫날 실습에서 실제로 틀린 부분들을 돌아보며 아래처럼 정리했다.

| 방법 | 실천 | 이유 · 실제 사례 |
|---|---|---|
| **식으로 옮기기 전에 숫자 하나로 손계산** | 요구사항 문장을 코드로 쓰기 전에, 예시 값으로 기대 결과를 먼저 적는다 | 결제 금액을 `(price + price) * TAX_RATE`로 써서 33000 대신 6000이 나왔다. 30000 + 3000 = 33000을 먼저 적었다면 바로 보였다 ([기초 1](js/2026-12-14-01-js-output-variable-type.md)) |
| **완성 기준과 한 줄씩 대조** | 금액만 보지 말고 출력의 **라벨과 의미**까지 비교한다 | 장바구니에서 금액은 다 맞았지만 '품절 제외 개수'에 남은 상품 수(3)를 찍었다. 기준은 빠진 수(1) ([실습](js/2026-12-14-05-js-cart-total.md)) |
| **비슷한 API는 범위를 표로** | `getMonth` · `getDate` · `getDay` · `getHours`처럼 이름이 비슷한 것은 반환값 범위를 한 표에 정리한다 | `getHours()`에도 +1이 필요하다고 잘못 메모했다. +1은 `getMonth()`만 ([기초 2](js/2026-12-14-02-js-condition.md)) |
| **콘솔에서 경계값 실험** | `cart[10]`, `NaN === NaN`, `0.1 + 0.2`처럼 "이상한 입력"을 일부러 넣어 본다 | 에러가 나는지, 조용히 `undefined`가 되는지 알아야 방어 코드를 쓸 수 있다 |
| **과제를 한 단계 더 변형** | 별 삼각형 → 가운데 트리, `[32, 103]` → 3단 중첩 배열, 함수 하나를 세 가지 문법으로 | 정답을 맞힌 뒤 조건을 바꿔 보면 원리를 이해했는지 확인된다 |
| **요구사항 → 문법 표 먼저** | 종합 실습에서 요구사항마다 쓸 문법을 표로 먼저 매핑한 뒤 코딩했다 | 빈 파일 앞에서 막히는 것은 문법을 몰라서가 아니라 문제를 쪼개지 못해서다 |
| **백엔드 지식과 연결** | `console.log` ↔ `print`, 객체 배열 ↔ API 응답 JSON, 함수 분리 ↔ 계층 분리, `setTimeout` ↔ 이벤트 루프 | 이미 아는 개념에 붙이면 새 문법이 빨리 자리 잡는다 |

### 다음에 해 볼 것

- [DOM 노트](dom)의 예상 질문을 직접 실행해 결과를 비교한다.
- 아직 작성하지 않은 06 함수 · 07 콜백 · 08 객체 실습 파일을 풀어 개념을 다시 다진다.
- [도서 대출 프로젝트](js/2026-12-21-16-js-class-library-practice.md)의 남은 메서드 · 화면을 완성한 뒤, 08 · 09 클래스 실습을 푼다.
- [객체 3](js/2026-12-21-15-js-object-array-json.md)의 CRUD · JSON 변환을 코드를 가린 채 혼자 다시 작성한다.
- `for` + 누적으로 쓴 `subtotal`을 `reduce`로 바꿔 보고, 둘 중 어느 쪽이 읽기 쉬운지 비교한다.
- ~~DOM 단원에서 장바구니를 화면에 그리고, `<select>`가 바뀌면 다시 계산한다.~~ → [미니 쇼핑몰](js/2026-12-16-10-js-mini-shop.md)에서 `render()` · `change` 이벤트로 진행
- [배달 앱 과제](js/2026-12-16-11-js-async-delivery-practice.md)의 TODO 1 ~ 9를 풀고, 노트의 예상 질문과 실제 결과를 비교해 기록한다.
- 미니 쇼핑몰 장바구니에 수량 · 삭제를 붙이고, 상품 목록을 `fetch` + `async/await`로 FastAPI 서버에서 받아 온다.
