# CSS 실습 2 — 블로그 페이지 만들기와 다시 고치기

> **학습일** 2026-12-11
> **키워드** `초기화` `float` `width: 960px; margin: 0 auto` `box-shadow` `풀다운 메뉴` `relative + absolute` `display: none` `z-index` `line-height` `CSS 변수` `box-sizing` `inset` `margin-left: -1px` `flex` `인접 형제 선택자 +`

> 💡 **이 실습의 핵심** : 헤더 · 메뉴 · 검색창 · 본문 · 사이드바 · 푸터가 있는 **진짜 페이지**를 만들고, 1차 작성본을 다시 고쳤다. 지금까지 배운 선택자 · 박스 모델 · position · 가상 클래스가 한 화면에서 어떻게 함께 쓰이는지 보는 것이 목표.

## 1. 페이지 구조

```
#page-wrapper (960px, 가운데)
├── header#main-header      제목 · 부제
├── nav#main-navigation     [HTML5 ▾][CSS3 ▾][JavaScript ▾]      [검색창][검색]
├── div#content
│   ├── section#main-section   article × 2 (제목 · 날짜 · 이미지 · 본문)
│   └── aside#main-aside       카테고리 · 최근 글
└── footer#main-footer
```

HTML은 시맨틱 태그(`header` · `nav` · `section` · `article` · `aside` · `footer`)로 먼저 구조를 잡고, 모양은 전부 CSS에서 줬다.

## 2. 초기화와 페이지 틀

```css
* { margin: 0; padding: 0; box-sizing: border-box; }  /* 브라우저 기본 여백 제거 */
a  { text-decoration: none; color: inherit; }          /* 링크 밑줄 · 파란색 제거 */
li { list-style: none; }                               /* 목록 점 제거 */
img { display: block; max-width: 100%; }               /* 이미지가 부모 밖으로 넘치지 않게 */

body {
  width: 960px;
  margin: 0 auto;          /* 좌우 margin 을 auto 로 → 블록을 가운데에 */
}
#page-wrapper {
  margin: 40px 0;
  padding: 10px 20px;      /* 안쪽 너비 = 960 - 40 = 920px */
  background: white;
  border-radius: 5px;
  box-shadow: 0 2px 6px rgba(100, 100, 100, 0.3);   /* x  y  흐림  색 */
}
```

- **초기화**를 먼저 하는 이유 : 브라우저 기본 스타일([CSS 기초 1](2026-12-10-01-css-basics-selectors.md))이 남아 있으면 내가 준 값과 섞여 크기 계산이 어긋난다.
- `margin: 0 auto` : 폭이 정해진 블록 요소를 가로 가운데에 놓는 가장 기본적인 방법.

## 3. 풀다운 메뉴 — relative + absolute + :hover

```css
.outer-menu-item {
  float: left;
  position: relative;          /* 자식 .inner-menu 의 기준점 */
}
.inner-menu {
  display: none;               /* 평소엔 숨김 */
  position: absolute;
  top: 100%;                   /* 부모 높이만큼 아래 = 메뉴 바로 밑 */
  left: 0;
  width: 100%;                 /* 부모 메뉴 폭과 같게 */
  z-index: 1000;               /* 아래 본문보다 위에 그려지게 */
}
.outer-menu-item:hover > .inner-menu {
  display: block;              /* 부모에 마우스를 올리면 자식 메뉴 표시 */
}
.menu-title {
  display: block;
  height: 40px;
  line-height: 40px;           /* 높이 = 줄 높이 → 한 줄 글자가 세로 가운데 */
  padding: 0 20px;
}
```

| 배운 것 | 어디서 |
| --- | --- |
| 부모 `relative` + 자식 `absolute` → 부모 기준으로 메뉴를 바로 아래에 붙인다 | [CSS 기초 4](2026-12-10-04-css-position.md) |
| `부모:hover > 자식` → 부모의 상태로 **자식**의 스타일을 바꾼다 | [CSS 기초 5](2026-12-10-05-css-pseudo-class.md) |
| `display: none` ↔ `block` 으로 보이기 · 숨기기 | [CSS 기초 2](2026-12-10-02-css-box-model-display-media-query.md) |
| `z-index` → absolute 메뉴가 본문 글자 뒤로 숨지 않게 | 이번에 새로 씀 |
| `top: 40px` 대신 `top: 100%` → 메뉴 높이가 바뀌어도 고칠 필요 없음 | 개선하며 바꿈 |

## 4. 검색창 — 입력창과 버튼 붙이기

```css
.search-bar { display: flex; }               /* 입력창 + 버튼 나란히 */
.input-search,
.input-search-submit {
  height: 26px;                              /* border-box 라 테두리 포함 높이가 딱 같다 */
  border: 1px solid var(--input-line);
}
.input-search        { border-radius: 15px 0 0 15px; }   /* 왼쪽만 둥글게 (좌상 우상 우하 좌하) */
.input-search-submit { border-radius: 0 15px 15px 0;     /* 오른쪽만 둥글게 */
                       margin-left: -1px; }               /* 붙는 곳 테두리 1px 겹치기 → 두꺼운 선 방지 */
.input-search:focus {
  position: relative;
  z-index: 1;                                /* 겹친 1px 아래로 파란 테두리가 숨지 않게 */
  border-color: var(--focus);
  outline: 0;                                /* 기본 포커스 표시 대신 테두리 색으로 */
}
```

## 5. 1차 작성본 → 개선본 비교

1차로 직접 작성한 CSS를 다시 읽으며 고친 점이다.

| 1차 작성본 | 문제 | 개선 |
| --- | --- | --- |
| `:root { --line: #c8c8c8 --text: #181818 … }` | 선언 사이 **`;` 누락** → 변수 하나에 뒤 내용이 전부 값으로 이어 붙는다 | 줄마다 `;` |
| 변수를 선언만 하고 본문에서는 `#C8C8C8`을 그대로 반복 | 색을 바꾸려면 모든 곳을 찾아 고쳐야 한다 | `var(--line)`으로 통일 |
| `box-shadow: insert 0 1px …` | **오타** (`inset`이 맞음) → 선언 전체가 조용히 무시됨 | `inset` |
| `border: #CCCCCC;` | 두께 · 모양 없이 색만 → 테두리가 그려지지 않음 | `border: 1px solid var(--input-line)` |
| 사이드바를 `position: absolute; right: 10px; width: 20%` 로 배치, 본문은 `width: 100%` | absolute는 흐름에서 빠져 **본문 글 위에 겹친다**. 사이드바가 길어져도 부모 높이에 반영되지 않는다 | `#content { display: flex; justify-content: space-between; }` 로 본문 710px + 사이드 200px |
| `top: 40px`, `height: 30px` + `padding: 5px` 같은 숫자 맞추기 | 한 값을 바꾸면 다른 값도 다시 계산해야 함 | `top: 100%`, `height` = `line-height` |
| 문단 · 이미지 사이를 HTML `<br><br>` 로 띄움 | 간격은 모양이므로 CSS의 일 | `.article-body p + p { margin-top: 15px; }` |
| `img`에 `alt` 없음, `<html>`에 `lang` 없음, `meta charset` 없음 | 접근성 · 한글 깨짐 | `alt=""`, `lang="ko"`, `<meta charset="UTF-8">` |

- `p + p` : **인접 형제 선택자**. "바로 앞에 p가 있는 p" = 두 번째 문단부터만 위 여백 → 첫 문단 위에는 여백이 생기지 않는다.
- CSS는 틀린 선언을 **에러 없이 무시**하기 때문에, `insert` 오타나 `;` 누락은 화면만 봐서는 눈치채기 어렵다. 개발자 도구 Styles 패널에서 노란 경고 아이콘 · 취소선으로 표시된다.

### float 에 대해

1차 작성본은 메뉴 · 검색창 좌우 배치를 `float: left / right`로 했다. float는 Flexbox가 나오기 전 레이아웃에 쓰던 방법이라 오래된 코드에서 자주 보인다.
원래는 글 옆에 이미지를 띄워 글자가 감싸게 하는 용도라, 레이아웃에 쓰면 부모 높이가 0이 되는 문제(그래서 `#main-navigation`에 `height`를 고정해야 했다)를 따로 처리해야 한다. **새로 만드는 배치는 Flexbox**로 하고, float는 읽을 수 있을 정도로만 알아 둔다.

## 6. 정리

- 처음 작성한 코드를 버리지 않고 **고친 코드와 나란히 비교**하니, 무엇이 왜 나빴는지가 가장 잘 보였다.
- 숫자를 직접 맞추는 코드(`top: 40px`, `310 = 100 + 10 + 200`)는 한 곳만 바꿔도 깨진다. `100%`, `flex`, 변수처럼 **관계로 표현**하는 쪽이 고치기 쉽다.
- 레이아웃 배치에 absolute를 쓰면 겹침 문제가 생긴다. absolute는 메뉴 · 배지처럼 **겹쳐야 하는 것**에만 쓴다.

### 참고 자료

- [MDN — float](https://developer.mozilla.org/ko/docs/Web/CSS/float)
- [MDN — z-index](https://developer.mozilla.org/ko/docs/Web/CSS/z-index)
- [MDN — 인접 형제 결합자](https://developer.mozilla.org/ko/docs/Web/CSS/Next-sibling_combinator)
