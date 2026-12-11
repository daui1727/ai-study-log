# CSS 기초 1 — CSS 연결 방법과 선택자

> **학습일** 2026-12-10
> **키워드** `CSS 규칙` `선택자` `속성` `값` `style` `link rel="stylesheet"` `user agent stylesheet` `*` `태그 선택자` `#id` `.class` `다중 클래스` `후손 선택자` `자식 선택자` `그룹 선택자` `color` `font-size` `text-align` `캐스케이드` `명시도` `상속`

> 💡 **이 단원의 핵심** : CSS는 결국 **"누구를(선택자) 어떻게(속성: 값) 꾸밀까"** 의 반복이다. 속성은 필요할 때 찾아보면 되지만, 선택자는 원하는 요소를 정확히 고르는 능력이라 확실히 익혀 둔다.

## 1. 학습 목표

- CSS를 HTML에 연결하는 세 가지 방법을 구분하고, 실무 기본인 **외부 파일 연결**을 직접 한다.
- `선택자 { 속성: 값; }` 규칙 구조를 이해하고 보지 않고 작성한다.
- 전체 · 태그 · id · class · 후손 선택자로 원하는 요소만 골라 꾸민다.
- 두 규칙이 부딪힐 때 **어느 쪽이 이기는지** (캐스케이드) 설명한다.

> HTML 쪽 `link` · `style` 태그는 [HTML 기초 4](../html/2026-12-10-04-html-head-web-standard-accessibility.md)에서 정리했다.

## 2. CSS 규칙의 구조

```css
/* 선택자 { 속성: 값; } */
p {
  color: red;        /* 선언(declaration) = 속성: 값; */
  font-size: 20px;   /* 한 규칙 안에 선언을 여러 개 쓸 수 있다 */
}
```

| 용어 | 뜻 | 예 |
| --- | --- | --- |
| 선택자(Selector) | **누구를** 꾸밀지 고르는 표현 | `p`, `#p1`, `.container` |
| 속성(Property) | **무엇을** 바꿀지 | `color`, `font-size` |
| 값(Value) | **어떻게** 바꿀지 | `red`, `100px` |
| 선언(Declaration) | `속성: 값;` 한 줄 | `color: red;` |

- CSS 주석은 `/* */` 하나뿐이다. HTML 주석(`<!-- -->`)과 모양이 다르다.
- 숫자와 단위는 **붙여 쓴다** : `100px` (O), `100 px` (X → 선언 전체가 무시된다).

## 3. CSS를 적용하는 3가지 방법

```html
<!-- ① 인라인 : 요소 하나에 직접 -->
<p style="color: red;">문단</p>

<!-- ② 내부 스타일 : 이 페이지 안 style 태그 (head 안) -->
<style>
  p { color: red; }
</style>

<!-- ③ 외부 스타일 : .css 파일을 따로 만들고 link 로 연결 (head 안) ← 실무 기본 -->
<link rel="stylesheet" href="style.css">
```

| 방법 | 장점 | 단점 | 언제 |
| --- | --- | --- | --- |
| 인라인 `style=""` | 바로 적용 | 재사용 불가, 우선순위가 너무 높아 나중에 덮기 어렵다 | 거의 안 씀 (JS가 동적으로 바꿀 때 정도) |
| 내부 `<style>` | 파일 하나로 끝 | 다른 페이지와 공유 불가 | 간단한 실습, 한 페이지 전용 |
| 외부 `.css` + `<link>` | 여러 페이지가 **파일 하나를 공유** → 한 곳만 고치면 전체 반영 | 파일 관리 필요 | **실무 기본** |

- `.css` 파일에는 `<style>` 태그 없이 **CSS 규칙만** 적는다.
- `link`가 가리키는 파일이 없어도 **에러 화면이 뜨지 않고 그냥 적용이 안 된다** → 스타일이 안 먹으면 개발자 도구 Console / Network 탭에서 `404`부터 확인한다.

### 브라우저 기본 스타일 (user agent stylesheet)

CSS를 한 줄도 안 써도 `h1`은 크고 굵고, `p`에는 위아래 여백이 있다. 브라우저가 가진 **기본 CSS** 때문이다.
개발자 도구 → Elements → Styles 패널에서 `user agent stylesheet`라고 표시된 부분이 그것이다.
→ HTML은 **의미**(이건 제목이다), CSS는 **모양**(제목을 빨갛게)을 담당한다. `h1`을 `20px`로 줄여도 여전히 '제목'이다.

## 4. 선택자 정리

| 선택자 | 쓰는 법 | 고르는 대상 | 레슨 |
| --- | --- | --- | --- |
| 전체 | `*` | 페이지의 **모든** 요소 | 1-7 |
| 태그(타입) | `p` | 모든 `p` | 1-8 |
| id | `#p1` | `id="p1"`인 요소 **하나** | 1-9 |
| class | `.container` | `class="container"`인 **모든** 요소 | 1-10 |
| 후손 | `div p` (공백) | `div` **안에 있는** 모든 `p` (자식 · 손자 · …) | 1-12 |
| 자식 | `div > p` | `div`의 **바로 아래** 자식 `p`만 | 1-12 |
| 그룹 | `h1, span` (쉼표) | `h1`과 `span` **둘 다** | 2-2 |

```css
* { margin: 0; }              /* 전체 : 범위가 너무 넓어 '여백 초기화' 같은 용도로만 조심해서 */
#p1 { color: red; }           /* id   : 한 페이지에 하나뿐인 이름 */
.container { color: red; }    /* class: 여러 요소가 공유하는 그룹 이름 (태그 종류 무관) */
div p { color: red; }         /* 후손 : 같은 p 라도 '어디 안에 있느냐'로 골라낸다 */
```

### id vs class

| 구분 | id | class |
| --- | --- | --- |
| 기호 | `#` | `.` |
| 페이지 안 개수 | **하나만** (주민등록번호) | 여러 요소가 같은 값 가능 (그룹 이름) |
| 한 요소에 여러 개 | 불가 | `class="my-class1 my-class2"` (띄어쓰기로 구분) |
| 주 용도 | JS로 특정 요소 찾기, 페이지 안 링크(`href="#id"`) | **스타일링의 기본 단위** |

- **다중 클래스** : `class="my-class1 my-class2"`인 요소는 두 규칙이 **합쳐져** 적용된다 (빨간 글자 + 배경색).
- 보충 : 선택자를 붙여 쓴 `.my-class1.my-class2`는 "두 class를 **모두** 가진 요소"라는 뜻이다. 띄어 쓰면 후손이 되니 주의.

### 공백 하나, 쉼표 하나로 뜻이 완전히 바뀐다

| 선택자 | 뜻 |
| --- | --- |
| `h1 span` | `h1` **안에 있는** `span` |
| `h1, span` | `h1` **그리고** `span` |
| `div > p` | `div`의 **직계 자식** `p` |
| `p.intro` | `class="intro"`를 가진 **`p`** (붙여 씀 = 그리고) |

## 5. 이번 단원의 속성

| 속성 | 뜻 | 값 예시 |
| --- | --- | --- |
| `color` | 글자 색 | `red`, `#ff0000`, `rgb(255, 0, 0)` |
| `background-color` | 배경 색 | `cadetblue` |
| `font-size` | 글자 크기 | `100px` (`h1` 기본값은 약 `32px`) |
| `font-weight` | 글자 굵기 | `bold`, `700` |
| `text-align` | 블록 안 글자 정렬 | `left` / `center` / `right` / `justify` |

## 6. 보충 — 규칙이 부딪히면 누가 이기나 (캐스케이드)

CSS의 C는 **Cascading(폭포처럼 떨어지며 덮어씀)** 이다. 같은 요소에 같은 속성을 두 규칙이 정하면 아래 순서로 승자를 정한다.

1. **명시도(Specificity)** 가 높은 쪽이 이긴다.
2. 명시도가 같으면 **나중에 쓴 규칙**이 이긴다. (2-8 미디어 쿼리 순서, 5-4 `:hover` 덮어쓰기가 이 원리)

| 선택자 | 명시도 (대략적인 세기) |
| --- | --- |
| 인라인 `style=""` | 가장 강함 |
| `#id` | 강함 |
| `.class`, `:hover` 같은 가상 클래스 | 중간 |
| `p` 같은 태그 | 약함 |
| `*` | 0 |

```css
#p1 { color: red; }
p   { color: blue; }   /* 나중에 썼지만 #p1 이 더 구체적이라 id="p1" 인 문단은 빨강 */
```

- 개발자 도구 Styles 패널에서 **취소선이 그어진 선언** = 우선순위 싸움에서 진 선언이다. "왜 안 먹지?"의 답은 대부분 여기 있다.
- **상속** : `color`, `font-size` 같은 글자 속성은 부모에게 주면 자식이 물려받는다 (`body { color: white; }` → 안쪽 글자가 모두 흰색). `border`, `padding`, `background` 같은 상자 속성은 상속되지 않는다.
- `!important`는 모든 우선순위를 무시하는 비상 수단이라, 쓰기 시작하면 나중에 덮을 방법이 없어진다 → 쓰지 않는 습관을 들인다.

## 7. 실습에서 확인한 점

- 실습 파일은 **CSS 코드가 지워진 빈칸 형태**였다. 교안을 보지 않고 주석(`✏️ 코드 3줄`)만 보고 직접 작성했다.
- 1-3 은 일부러 `style.css`가 없는 폴더였다. 파일을 직접 만들고 `p { color: red; }`, `h1 { color: blue; }`를 적어 연결했다 → `link`는 **파일이 있어야** 의미가 있다.
- 작성한 코드를 다시 보니 `p{color:red;}`처럼 한 줄로 쓴 곳과 여러 줄로 쓴 곳이 섞여 있었다. 브라우저 결과는 같지만 선언이 늘어나면 읽기 어렵다
  → **한 선언에 한 줄**로 쓰고, VS Code 포매터(Prettier)로 모양을 통일하기로 했다.

## 8. 예측하고 확인할 질문

> 답을 먼저 말해 보고 펼쳐서 확인한다.

<details>
<summary>Q1. 세미콜론(;)이나 닫는 중괄호(})를 지우면?</summary>

- **마지막 선언의 `;`** 는 빠져도 동작한다. 하지만 선언 **사이의** `;`가 빠지면 다음 선언까지 값으로 이어 붙어 **두 선언 모두 무시**된다.
- `}`가 빠지면 그 뒤 규칙들이 앞 규칙 안으로 빨려 들어가 줄줄이 깨진다.
- CSS는 틀려도 **에러 없이 조용히 무시**한다 → 그래서 개발자 도구로 확인하는 습관이 중요하다.
</details>

<details>
<summary>Q2. paragraph 2 에도 id="p1" 을 붙이면?</summary>

브라우저는 관대해서 CSS는 두 문단 모두 빨갛게 칠한다. 하지만 HTML 규칙 위반이고, JS의 `document.getElementById("p1")`는 **첫 번째 요소만** 돌려준다 → 여러 개에 쓰려면 class를 쓴다.
</details>

<details>
<summary>Q3. 1-12 구조에서 div > p 로 바꾸면? neighborhood child 만 파랗게 하려면?</summary>

- `div > p`도 child 1 · child 2 · grandchild가 모두 빨갛다. grandchild도 **안쪽 div의 직계 자식**이기 때문이다. (`body > div > p`로 쓰면 grandchild가 빠진다)
- neighborhood child는 `body > p`로 고를 수 있다. 실무라면 class를 붙이는 쪽이 더 명확하다.
</details>

## 9. 다음 단계

- [CSS 기초 2](2026-12-10-02-css-box-model-display-media-query.md) : 모든 요소는 상자다 — 박스 모델, `display`, 미디어 쿼리

### 참고 자료

- [MDN — CSS 선택자](https://developer.mozilla.org/ko/docs/Web/CSS/CSS_selectors)
- [MDN — 명시도](https://developer.mozilla.org/ko/docs/Web/CSS/Specificity)
- [MDN — 상속](https://developer.mozilla.org/ko/docs/Web/CSS/Inheritance)
