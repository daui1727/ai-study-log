# FrontEnd 학습 기록

백엔드에서 만든 API를 화면과 연결하기 위해 HTML · CSS · JavaScript를 공부한 과정을 정리합니다.
HTML은 46개의 작은 예제(문서 뼈대 → 기본 태그 → 의미와 개발자 도구 → 표 → 이미지 · 멀티미디어 → 폼)를 따라 하며 익혔고,
강의 자료로 `head` 메타데이터 · 오픈그래프 · 웹 표준 · 웹 접근성을 보충했습니다.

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
CSS     (예정) 선택자, 박스 모델, flex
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
