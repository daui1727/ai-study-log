# HTML 기초 4 — head 메타데이터, 오픈그래프, 웹 표준과 웹 접근성

> **학습일** 2026-12-10
> **키워드** `head` `메타데이터` `title` `meta` `link` `favicon` `style` `script` `defer` `base` `오픈그래프` `og:` `twitter:card` `웹 표준` `W3C` `WHATWG` `웹 접근성` `WCAG`

## 1. 학습 목표

- `head`에 들어가는 요소들의 역할을 구분하고, CSS · JS · 파비콘을 연결한다.
- 오픈그래프(Open Graph) 태그로 링크를 공유했을 때 보이는 **미리보기 카드**를 설정한다.
- 웹 표준과 웹 접근성이 무엇이고 왜 지켜야 하는지 설명한다.
- 지금까지 배운 태그 중 **접근성을 위한 것**을 정리하고, 앞으로 작성할 때 적용한다.

> `meta charset` · `viewport` · `title`은 [HTML 기초 1](2026-12-09-01-html-structure-basic-tags.md), `meta description`과 SEO는 [HTML 기초 2](2026-12-09-02-html-semantic-table.md)에서 정리했다.

## 2. head 에 들어가는 요소

`head`는 화면에 보이지 않는 **문서 정보(메타데이터)** 를 담는다.

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>코린이 카페</title>                         <!-- 탭 제목. 태그를 넣어도 글자로만 취급 -->
  <link rel="icon" href="favicon.ico">              <!-- 탭 아이콘 (파비콘) -->
  <link rel="stylesheet" href="css/style.css">      <!-- 외부 CSS 파일 연결 -->
  <style>
    .title { color: blue; }                          /* 이 페이지에만 쓰는 CSS */
  </style>
  <script src="js/main.js" defer></script>          <!-- 외부 JS 파일 연결 -->
</head>
```

| 요소 | 역할 | 비고 |
| --- | --- | --- |
| `<title>` | 브라우저 탭 · 검색 결과 제목 | 문서에 하나. 글자만 넣을 수 있다 |
| `<meta>` | 다른 태그로 표현할 수 없는 정보 (인코딩, 화면 폭, 설명, 오픈그래프) | 빈 요소 |
| `<link>` | 현재 문서와 **외부 파일의 관계**를 표시 | `rel`이 관계 종류 (`stylesheet`, `icon`) |
| `<style>` | 이 페이지 안에 직접 쓰는 CSS | 여러 페이지가 함께 쓰면 `link`로 파일을 분리 |
| `<script>` | JavaScript 코드 또는 파일 | `body` 끝에 두는 경우도 많다 |
| `<base>` | 문서 안 **모든 상대 경로의 기준**을 바꿈 | 문서에 하나만. 잘 쓰지 않는다 |

### link — 외부 파일 연결

| 예 | 뜻 |
| --- | --- |
| `<link rel="stylesheet" href="css/style.css">` | 이 파일을 스타일 시트로 사용 (가장 많이 씀) |
| `<link rel="icon" href="favicon.ico">` | 탭에 보이는 파비콘. 예전 자료의 `rel="shortcut icon"`은 옛 IE용 표기 |
| `<link rel="apple-touch-icon" href="icon-180.png">` | 아이폰 홈 화면에 추가했을 때 아이콘 |

- 경로 규칙은 `img src`와 같다 (상대 경로는 HTML 파일 위치 기준).
- CSS를 파일로 빼면 여러 페이지가 **같은 파일 하나**를 공유해서, 한 곳만 고쳐도 전체 모양이 바뀐다.

### script — JavaScript 연결

```html
<script src="js/main.js"></script>         <!-- 만나는 순간 HTML 읽기를 멈추고 JS 를 받아 실행 -->
<script src="js/main.js" defer></script>   <!-- HTML 을 다 읽은 뒤에 실행 -->
```

- `head`에 `defer` 없이 두면 JS가 실행될 때 아직 `body`가 없어서 **요소를 찾지 못하는 오류**가 날 수 있다 → `defer`를 쓰거나 `</body>` 바로 앞에 둔다.

### base — 상대 경로의 기준 바꾸기

```html
<base href="/assets/images/">
<img src="apple.png" alt="사과">   <!-- 실제로는 /assets/images/apple.png 를 불러옴 -->
```

- 문서의 **모든** 상대 경로(링크, CSS, JS까지)에 영향을 주므로, 모르고 쓰면 다른 경로가 전부 깨질 수 있다.

## 3. 오픈그래프 (Open Graph) — 공유 미리보기

카카오톡 · 페이스북 · 슬랙 등에 링크를 붙여 넣으면 **제목 · 설명 · 이미지 카드**가 뜬다. 이 카드에 쓸 정보를 `meta` 태그로 지정하는 규칙이 오픈그래프다.

```html
<!-- 기본으로 넣는 og 태그 -->
<meta property="og:type" content="website">
<meta property="og:url" content="https://example.com/cafe.html">
<meta property="og:title" content="코린이 카페">
<meta property="og:description" content="동네 작은 카페의 메뉴와 예약 안내">
<meta property="og:image" content="https://example.com/images/og-cafe.jpg">
<meta property="og:site_name" content="코린이 카페">
<meta property="og:locale" content="ko_KR">

<!-- 필수는 아니지만 권장 : 이미지 크기 (1200 × 630 이 흔한 권장 크기) -->
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
```

| 태그 | 카드에서 쓰이는 곳 |
| --- | --- |
| `og:title` | 카드 제목 |
| `og:description` | 제목 아래 설명 글 |
| `og:image` | 미리보기 이미지. **`https://`로 시작하는 절대 경로**여야 SNS 서버가 가져갈 수 있다 |
| `og:url` | 이 페이지의 대표 주소 |
| `og:type` | 콘텐츠 종류 (`website`, `article` 등) |
| `og:site_name` | 사이트 이름 |
| `og:locale` | 언어 · 지역 (`ko_KR`, `en_US`) |

- 일반 `meta`는 `name="..."`, 오픈그래프는 **`property="og:..."`** 를 쓴다.
- 네이버 블로그 · 카카오톡도 같은 `og:` 태그를 읽는다.

### 트위터(X) 카드 · 앱 링크

```html
<meta name="twitter:card" content="summary_large_image">   <!-- 카드 모양 : summary(작은 이미지), summary_large_image(큰 이미지) 등 -->
<meta name="twitter:title" content="코린이 카페">
<meta name="twitter:description" content="동네 작은 카페의 메뉴와 예약 안내">
<meta name="twitter:image" content="https://example.com/images/og-cafe.jpg">

<!-- 앱 링크 : 링크를 눌렀을 때 설치된 앱으로 열기 -->
<!-- iOS -->
<meta property="al:ios:url" content="앱 URL">
<meta property="al:ios:app_store_id" content="앱스토어 ID">
<meta property="al:ios:app_name" content="앱 이름">
<!-- Android -->
<meta property="al:android:url" content="앱 URL">
<meta property="al:android:package" content="패키지 이름">
<meta property="al:android:app_name" content="앱 이름">
```

- `twitter:` 태그가 없으면 X는 `og:` 태그를 대신 읽는다 → 보통 `twitter:card`만 추가해도 된다.
- SNS는 미리보기를 **저장(캐시)** 해 두기 때문에, 태그를 고쳐도 한동안 예전 카드가 보일 수 있다.

## 4. 웹 표준

웹 페이지를 만들 때 따르는 **공통 규칙**이다. HTML · CSS · JavaScript를 어떻게 써야 하는지 정해 둔 약속.

| 표준 | 관리하는 곳 |
| --- | --- |
| HTML | WHATWG의 **HTML Living Standard** (2019년부터 W3C와 합의해 하나로 관리) |
| CSS | W3C |
| JavaScript | Ecma International의 ECMAScript |

- **왜 지키나** : 브라우저(크롬 · 사파리 · 파이어폭스)가 모두 같은 표준을 따르므로, 표준대로 만들면 **어느 브라우저에서나 같은 결과**가 나온다.
- 표준대로 쓴 HTML은 검색엔진(SEO)과 화면낭독기(접근성)도 정확히 이해한다.
- 이미 정리한 예 : `<table border="1">`, `cellpadding` 같은 모양용 HTML 속성은 표준이 아니다 → 모양은 CSS로 ([HTML 기초 2](2026-12-09-02-html-semantic-table.md)).

## 5. 웹 접근성

> 장애 여부, 나이, 사용하는 기기 · 브라우저 · 환경과 관계없이 **누구나 웹의 정보를 똑같이 이용할 수 있게** 하는 것.

| 이런 사용자 | 이렇게 이용한다 |
| --- | --- |
| 시각장애인 | 화면낭독기가 HTML을 소리로 읽어 준다 → 태그의 **의미**와 `alt`가 중요 |
| 마우스를 쓰기 어려운 사용자 | 키보드(Tab · Enter)만으로 이동한다 → 포커스 표시가 중요 |
| 고령자 · 저시력 사용자 | 글자를 확대하거나 고대비로 본다 |
| 느린 네트워크 · 작은 화면 | 모바일, 이미지가 안 뜨는 환경에서도 내용을 알 수 있어야 한다 |

### WCAG — 웹 접근성 지침

W3C가 만든 접근성 가이드라인(Web Content Accessibility Guidelines). 4가지 원칙으로 묶인다.

| 원칙 | 뜻 | 예 |
| --- | --- | --- |
| 인식의 용이성 | 모든 정보를 볼 수 있거나 들을 수 있게 | 이미지 `alt`, 영상 자막, 충분한 색 대비 |
| 운용의 용이성 | 키보드로도 모든 기능을 쓸 수 있게 | 포커스 표시, 충분한 클릭 영역 |
| 이해의 용이성 | 내용과 사용법을 이해하기 쉽게 | `lang` 지정, 입력 칸 `label`, 오류 안내 |
| 견고성 | 다양한 브라우저 · 보조기기에서 동작하게 | 웹 표준에 맞는 HTML |

### 지금까지 배운 접근성 실천

| 배운 것 | 접근성에 도움이 되는 이유 | 정리한 곳 |
| --- | --- | --- |
| `<html lang="ko">` | 화면낭독기가 한국어 발음으로 읽는다 | 기초 1 |
| `strong` · `em` | 화면낭독기가 억양을 달리할 수 있다 (`b` · `i`는 모양만) | 기초 1 |
| `h1`~`h6` 계층 | 제목 단위로 구조를 파악하고 원하는 곳으로 바로 이동 | 기초 2 |
| 시맨틱 태그 (`nav`, `main` …) | "메뉴 영역", "본문" 단위로 건너뛸 수 있다 | 기초 2 |
| `caption`, `th scope` | 표의 제목과 각 칸이 어느 열 · 행에 속하는지 읽어 준다 | 기초 2 |
| `img alt` | 이미지 내용을 소리로 전달. 장식 이미지는 `alt=""` | 기초 3 |
| `iframe title` | 끼워 넣은 창이 무엇인지 알려 준다 | 기초 3 |
| `label for` · `fieldset` · `legend` | 입력 칸과 질문의 이름을 읽어 준다 | 기초 3 |
| `:focus` 스타일 | 키보드 사용자가 현재 위치를 볼 수 있다 | 기초 3 |

- 접근성은 장애인만을 위한 것이 아니다 : `label`을 누르면 입력창이 선택되는 것, 이미지가 안 뜰 때 `alt`가 보이는 것처럼 **모든 사용자가 편해진다**.
- 웹 표준을 지켜 의미에 맞는 태그를 쓰는 것이 접근성의 출발점이다.

## 6. 정리하며 바로잡은 점

| 헷갈린 내용 | 바로잡은 내용 |
| --- | --- |
| 강의 자료의 `content="<https://example.com/...>"` | 꺾쇠(`< >`)는 복사 과정에서 붙은 것. 실제로는 `content="https://example.com/..."` |
| `<--iOS-->` 로 쓴 주석 | HTML 주석은 **`<!-- -->`** (`!` 필수). 틀리면 글자가 화면에 그대로 보인다 |
| 미리보기 예제에서 `og:title`을 두 번 씀 (콘텐츠 제목 · 사이트 이름) | 사이트 이름은 **`og:site_name`** 이다 |
| 웹 표준 = W3C가 권고 | CSS는 W3C가 맞지만 **HTML은 WHATWG의 Living Standard**가 기준이다 |

## 7. 다음 단계 · 연결된 학습

- **CSS** : `link rel="stylesheet"`로 CSS 파일을 분리해서 선택자, 박스 모델, flex를 배운다.
- **JavaScript** : `script defer`로 JS 파일을 연결하고, DOM 조작 · 이벤트 · `fetch`를 배운다.
- **접근성 확인** : 크롬 개발자 도구 Lighthouse 탭의 Accessibility 점수로 지금까지 만든 페이지를 점검해 본다.

### 참고 자료

- [MDN — head 요소](https://developer.mozilla.org/ko/docs/Web/HTML/Element/head)
- [MDN — a 요소](https://developer.mozilla.org/ko/docs/Web/HTML/Element/a)
- [MDN — input 요소](https://developer.mozilla.org/ko/docs/Web/HTML/Element/Input)
- [WCAG 2.1 한국어 번역](http://www.kwacc.or.kr/WAI/wcag21/)
- [The Open Graph protocol](https://ogp.me/)
