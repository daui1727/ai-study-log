# HTML 기초 2 — 시맨틱 태그, 블록 vs 인라인, 표(table)

> **학습일** 2026-12-09
> **키워드** `시맨틱 태그` `header` `nav` `main` `section` `article` `aside` `footer` `SEO` `웹 접근성` `div` `span` `display` `개발자 도구` `table` `caption` `thead` `tbody` `tfoot` `colspan` `rowspan` `scope` `border-collapse`

## 1. 학습 목표

- "보이는 모양"과 "의미"의 차이를 이해하고, 의미에 맞는 태그를 고른다.
- 블록 요소와 인라인 요소의 배치 차이를 화면 결과로 예측한다.
- 개발자 도구(F12)로 HTML 구조를 확인하고 임시로 수정해 본다.
- `caption`, `thead` / `tbody` / `tfoot`으로 표의 구조를 나타내고, `colspan` · `rowspan`으로 칸을 합친다.

## 2. 시맨틱 태그 — 의미를 가진 태그

```html
<h2>dobby</h2>                                               <!-- ✅ '제목'이라는 의미 -->
<strong><span style="font-size: 23px">dobby</span></strong>  <!-- ❌ 크게 '보이기만' 함 -->
```

두 줄은 화면에서 비슷하게 보이지만, 브라우저 · 검색엔진 · 화면낭독기는 **첫 번째만 제목으로 인식**한다.

### 왜 제목은 h 태그로 써야 할까?

| 입장 | 이유 |
| --- | --- |
| 검색엔진 (SEO) | `h1` ~ `h6`으로 페이지의 주제와 내용의 중요도 · 계층 구조를 파악한다 |
| 화면낭독기 | 시각장애인이 제목 단위로 구조를 이해하고 원하는 부분으로 바로 이동한다 |
| 핵심 | h 태그는 글자를 키우는 도구가 아니라 **문서의 구조를 전달**하는 태그. 크기만 바꿀 때는 CSS |

### 페이지 레이아웃용 시맨틱 태그

```
┌──────────────── header (로고, 사이트 제목) ────────────────┐
├──────────────── nav (메뉴 링크) ──────────────────────────┤
│ main (페이지당 1개, 핵심 콘텐츠)            │ aside       │
│  ┌ section (주제별 구역) ────────────────┐  │ (사이드바,  │
│  │  article (독립적으로 배포 가능한 글)  │  │  광고)      │
│  └───────────────────────────────────────┘  │             │
├──────────────── footer (저작권, 연락처) ──────────────────┤
```

| 태그 | 의미 |
| --- | --- |
| `<header>` | 페이지나 구역의 머리말 (로고, 제목, 검색창) |
| `<nav>` | 다른 페이지 / 같은 페이지 다른 부분으로 가는 링크 묶음 |
| `<main>` | 문서의 핵심 콘텐츠. 페이지당 하나 |
| `<section>` | 주제별로 묶은 일반 구역 (소개, 뉴스, 연락처) |
| `<article>` | 그 자체로 완결된 콘텐츠 (게시글, 기사, 댓글) |
| `<aside>` | 본문과 간접적으로 관련된 내용 (사이드바, 광고) |
| `<footer>` | 꼬리말 (저작권, 작성자, 관련 링크) |
| `<figure>` / `<figcaption>` | 이미지 · 도표 · 코드와 그 설명 |
| `<details>` / `<summary>` | 클릭하면 펼쳐지는 추가 정보 / 그 요약 제목 |
| `<mark>` | 하이라이트(형광펜) 텍스트 |
| `<time>` | 날짜 · 시간 (`<time datetime="2026-12-09">`) |

- 의미 없는 상자가 필요할 때만 `div` · `span`을 쓴다. 전부 `div`로 만든 페이지를 흔히 "div 지옥"이라고 부른다.

## 3. 메타 정보와 SEO

```html
<meta name="description" content="Author: 홍길동, Category: 책, Price: 10,000원">
<title>코딩의 ㅋ자도 모르는 코린이를 위한 코딩 입문서</title>
```

- **SEO (Search Engine Optimization)** : 검색엔진이 내 페이지를 잘 이해하고 노출하도록 만드는 작업.
- 검색 결과의 **파란 제목 = `title`**, **아래 설명 = `meta description`** 에서 올 수 있다.
- 화면에는 안 보이므로 Ctrl + U (소스 보기)나 F12로 확인한다.

## 4. 블록 요소 vs 인라인 요소

```html
This is <div>a div</div> text.     <!-- 3줄로 보임 -->
This is <span>a span</span> text.  <!-- 1줄로 이어짐 -->
```

| 구분 | 블록 요소 (Block) | 인라인 요소 (Inline) |
| --- | --- | --- |
| 차지하는 폭 | 부모의 **가로 한 줄 전체** | **내용 크기만큼** |
| 배치 | 세로로 쌓임 (앞뒤 줄바꿈) | 가로로 이어짐 (줄바꿈 X) |
| `width` / `height` | 적용됨 | 적용 안 됨 |
| `margin` | 상하좌우 모두 | 좌우만 적용, **상하는 무시** (대신 `line-height`) |
| 용도 | 레이아웃, 구역 나누기 | 문장 안의 일부 꾸미기 |
| 대표 태그 | `div`, `h1~h6`, `p`, `ul`, `ol`, `li`, `table`, `form`, 시맨틱 태그들 | `span`, `a`, `strong`, `em`, `b`, `i`, `br`, `label`, `code` |
| 의미 없는 상자 | `div` (Division, 구역) | `span` |

- `img`, `input`, `button`, `select`, `textarea`는 인라인처럼 한 줄에 놓이지만 **`width` / `height`가 적용된다** (내용이 외부에서 들어오는 대체 요소라 `inline-block`처럼 동작).
- 인라인 요소 자체에 `text-align`을 주면 효과가 없다 → **부모 블록 요소**에 준다.

### CSS `display` 로 바꾸기

```css
div  { display: inline; }        /* 블록 → 인라인 */
span { display: block; }         /* 인라인 → 블록 */
a    { display: inline-block; }  /* 한 줄에 놓이되 width · height · 상하 margin 적용 */
```

| 값 | 표시 |
| --- | --- |
| `none` | 화면에서 사라짐 (자리도 차지 안 함) |
| `block` / `inline` | 블록 / 인라인으로 표시 |
| `inline-block` | 바깥은 인라인처럼 나란히, 안쪽은 블록처럼 크기 지정 가능 |
| `flex` | 레이아웃용 (CSS에서 자세히) |

## 5. 개발자 도구 (F12)

| 기능 | 방법 |
| --- | --- |
| 열기 | F12, Ctrl + Shift + I, 요소에서 우클릭 → 검사 |
| HTML 구조 보기 | Elements 탭 — ▶ 로 접고 펼치는 트리(DOM) |
| 임시 수정 | 글자 더블클릭으로 수정, 요소 선택 후 Delete. **새로고침하면 원래대로** |
| 영역 확인 | 요소에 마우스를 올리면 차지하는 영역이 색칠됨 → 블록 / 인라인 구분 |

- 개발자 도구로 먼저 실험 → 결과가 마음에 들면 실제 파일에 반영하는 흐름으로 쓴다.

## 6. 표(table)의 구조

```html
<table>
  <caption>코린이 카페 주문 내역</caption>   <!-- 표 전체 제목. table 의 첫 번째 자식 -->
  <thead>                                    <!-- 머리 구역 : 열 제목 줄 -->
    <tr>
      <th scope="col">메뉴</th>               <!-- th : 제목 칸 (기본 굵게 + 가운데 정렬) -->
      <th scope="col">수량</th>
      <th scope="col">금액</th>
    </tr>
  </thead>
  <tbody>                                    <!-- 본문 구역 : 실제 데이터 -->
    <tr>
      <td>아이스 아메리카노</td>               <!-- td : 일반 칸 -->
      <td>2</td>
      <td>9,000원</td>
    </tr>
  </tbody>
  <tfoot>                                    <!-- 바닥 구역 : 합계 · 요약 -->
    <tr>
      <th scope="row" colspan="2">합계</th>
      <td>9,000원</td>
    </tr>
  </tfoot>
</table>
```

| 태그 | 역할 |
| --- | --- |
| `<table>` | 표 전체 |
| `<tr>` | 행(가로 줄). 한 행의 칸 개수 = 열 개수 |
| `<th>` / `<td>` | 제목 칸 / 일반 칸. 반드시 `tr` 안에 쓴다 |
| `<caption>` | 표 제목. 표 밖의 `h3`와 달리 **이 표의 제목**이라는 관계가 코드에 남는다 |
| `<thead>` · `<tbody>` · `<tfoot>` | 행을 머리 · 본문 · 바닥으로 묶는 구역. 형제 관계로 나란히 둔다 |
| `<colgroup>` > `<col span="3">` | 열을 묶는 그룹 (열 단위로 스타일을 줄 때) |
| `scope="col"` / `scope="row"` | 이 `th`가 열 제목인지 행 제목인지 화면낭독기에 알려 준다 |

- `tbody`를 쓰지 않아도 브라우저가 자동으로 `tr`을 `tbody`로 감싼다 → 개발자 도구 Elements에서 확인할 수 있다.

## 7. 칸 합치기 — colspan · rowspan

```html
<tr>
  <th>1교시</th>
  <td rowspan="2">HTML 실습</td>   <!-- 세로 2칸 : 아래 행의 같은 자리를 차지 -->
  <td>CSS</td>
</tr>
<tr>
  <th>2교시</th>
  <!-- 월요일 칸은 위 rowspan 이 차지 → td 를 하나 덜 쓴다 -->
  <td>CSS</td>
</tr>
<tr>
  <td colspan="3">점심시간</td>     <!-- 가로 3칸을 하나로 -->
</tr>
```

| 속성 | 방향 | 주의할 점 |
| --- | --- | --- |
| `colspan="n"` | 가로로 n칸 합침 | 그 행에서 `td`를 n−1개 덜 쓴다 |
| `rowspan="n"` | 세로로 n칸 합침 | **아래 행들**에서 같은 위치의 `td`를 하나씩 덜 쓴다 |

- **칸 수 계산이 핵심이다** : 모든 행의 "칸 수 + 합쳐진 칸 수"가 열 개수와 같아야 표가 깨지지 않는다.

## 8. CSS로 표 꾸미기

```css
table, th, td { border: 1px solid #999; }   /* 테두리 */
table { border-collapse: collapse; }        /* 칸 사이 이중선 → 한 줄 */
th, td { padding: 8px 14px; }               /* 칸 안쪽 여백 */
thead th { background-color: #7386bb; color: white; }
tbody tr:nth-child(even) { background-color: #f3f4f6; }  /* 줄무늬 (짝수 행) */
tbody tr:hover { background-color: aquamarine; }         /* 마우스를 올린 행 강조 */
.num { text-align: right; }                 /* 숫자 칸은 오른쪽 정렬이 읽기 좋다 */
caption { caption-side: bottom; }           /* 표 제목을 아래로 */
```

| 속성 · 선택자 | 효과 |
| --- | --- |
| `border-collapse: collapse` | 칸마다 따로 그려지던 테두리를 하나로 합침 |
| `tr:nth-child(odd / even)` | 홀수 / 짝수 번째 행 선택 → 줄무늬 |
| `:hover` | 마우스를 올린 요소에만 스타일 적용 |
| `class="num"` + `.num` | 원하는 칸만 골라서 스타일 적용 |

- `<table border="1">`, `width`, `cellpadding`, `cellspacing` 같은 HTML 속성은 **웹 표준이 아니다** → 모양은 CSS로 정한다.

## 9. 실습에서 확인한 점 · 실수

- `ol`에서 `<li>Coffee</li>`를 개발자 도구로 지우자 번호가 **1. Tea 2. Milk** 로 자동으로 다시 매겨졌다.
- 두 `dobby`에 마우스를 올려 보니 `h2`는 영역이 **화면 끝까지**(블록), `strong + span`은 **글자 크기만큼**(인라인)이었고 위아래 기본 여백도 달랐다.
- **CSS가 없으면 표에 선이 보이지 않는다** : `table`은 구조만 정하고 모양은 CSS가 담당한다.
- **`rowspan`을 쓰고 아래 행에 `td`를 그대로 쓰면 칸이 오른쪽으로 하나 밀려 튀어나온다** : rowspan이 차지한 자리만큼 아래 행에서 빼야 한다.
- **잘못 쓴 구조도 브라우저가 고쳐서 보여 준다** : 실습 중 `<table>` 안에 `<table>`을 한 번 더 열거나,
  `<tfoot>`을 `<tbody>` 안에 `tr` 없이 넣은 적이 있었는데 화면은 정상처럼 보였다.
  → **화면만 보고 맞았다고 판단하지 말고, 개발자 도구 Elements에서 실제 구조를 확인**하는 습관이 필요하다.
- 종합 실습(주간 시간표)에서 `colspan`과 `rowspan`을 함께 쓰니, 표를 그리기 전에 **종이에 칸을 먼저 그려 보는 것**이 가장 빨랐다.
