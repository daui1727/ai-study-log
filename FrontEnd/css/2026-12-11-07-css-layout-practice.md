# CSS 실습 1 — Flexbox로 페이지 뼈대 만들기

> **학습일** 2026-12-11
> **키워드** `레이아웃` `display: flex` `flex-direction: column` `gap` `flex: 1` `margin` `CSS 변수` `:root` `var()` `border-radius`

> 💡 **이 실습의 핵심** : 예제를 따라 하는 것과 **빈 파일에서 화면을 설계하는 것**은 다르다. 같은 화면을 두 번 만들면서 "간격은 margin 대신 `gap`, 크기는 고정값 대신 `flex: 1`" 로 바꾸는 이유를 체감했다.

## 1. 목표

`header` · `nav` · `article` · `footer` 상자로 이루어진 페이지 뼈대를, 교안 없이 빈 파일에서 Flexbox로 배치한다.

```
┌──────────── header ────────────┐
├──── nav ────┬──── article ─────┤
│             │                  │
├──────────── footer ────────────┤
```

작업 순서는 주석으로 먼저 적고 시작했다 : **① 상자마다 크기 · 배경색 → ② main 안의 배치 → ③ 간격 조정**

## 2. 1차 작성 — margin으로 간격 맞추기

```css
html, body { height: 100%; }
body { display: flex; justify-content: center; align-items: center; }  /* 가운데 정렬 공식 */

header  { width: 310px; height: 50px;  margin-bottom: 10px; }
nav     { width: 100px; height: 200px; margin-right: 10px; }
article { width: 200px; height: 200px; }
footer  { width: 310px; height: 50px;  margin-top: 10px; }
main    { display: flex; }            /* nav 와 article 을 가로로 */
```

- 화면은 원하는 대로 나왔지만, 숫자가 서로 묶여 있다 : `310 = 100 + 10 + 200`.
  nav를 120px로 바꾸면 header · footer · article 폭까지 **네 군데를 함께 계산해서** 고쳐야 한다.
- 간격 10px도 `margin-bottom` · `margin-right` · `margin-top` 세 곳에 흩어져 있다.

## 3. 2차 작성 — gap, flex: 1, CSS 변수로 다시 만들기

```css
:root {
  --gap: 10px;              /* 간격과 모서리를 한곳에서 관리 */
  --radius: 10px;
}

.container {
  display: flex;
  flex-direction: column;   /* header · main · footer 를 세로로 */
  gap: var(--gap);          /* 아이템 '사이'에만 간격 → margin 3곳이 한 줄로 */
  width: 310px;             /* 전체 폭은 여기 한 곳만 */
}

header, nav, article, footer {
  border-radius: var(--radius);   /* 공통 스타일은 그룹 선택자로 */
}

main    { display: flex; gap: var(--gap); height: 200px; }
nav     { width: 200px; }
article { flex: 1; }      /* 남는 공간을 전부 차지 → 폭을 계산할 필요가 없다 */
```

| | 1차 (margin) | 2차 (gap · flex: 1) |
| --- | --- | --- |
| 간격 | 요소마다 `margin`을 따로 | 부모의 `gap` 한 줄 |
| 폭 계산 | `310 = 100 + 10 + 200`을 직접 맞춤 | 전체 폭만 정하고 나머지는 `flex: 1`이 계산 |
| nav 폭을 바꾸면 | 여러 곳 수정 | `nav` 한 곳만 수정 |
| 같은 값 반복 | `10px`, `10px` … | `var(--gap)`, `var(--radius)` |

### 새로 쓴 것

| 문법 | 뜻 |
| --- | --- |
| `gap` | flex 아이템 **사이**에만 간격. 첫 아이템 앞 · 마지막 뒤에는 생기지 않아 margin보다 깔끔하다 |
| `flex: 1` | 아이템이 **남는 공간을 나눠 가진다**. 둘이 모두 `flex: 1`이면 반씩 |
| `:root { --이름: 값; }` | CSS 변수 선언. `:root`는 `html` 요소라 문서 전체에서 쓸 수 있다 |
| `var(--이름)` | 변수 사용. 값을 바꾸면 쓰인 곳이 모두 바뀐다 |

## 4. 다시 보며 찾은 문제 — article 이 보이지 않는다

2차 HTML에서 article을 두 개로 늘리면서 `div`로 감쌌다.

```html
<main>
  <nav></nav>
  <div>                 <!-- main 의 flex 아이템은 nav 와 '이 div' -->
    <article></article> <!-- div 의 자식 → main 의 flex 아이템이 아니다 -->
    <article></article>
  </div>
</main>
```

개발자 도구로 크기를 재 보면 `div`는 `0 × 200`, 두 `article`은 `0 × 0`이다.

- `article { flex: 1; }`은 **flex 아이템일 때만** 동작한다. 부모인 `div`가 flex 컨테이너가 아니라서 무시됐다.
- `div`는 내용이 없어 폭이 0이 됐다. (높이 200은 `align-items: stretch`가 늘려 준 것)
- [CSS 기초 3](2026-12-10-03-css-flexbox.md)에서 정리한 "flex 아이템은 **직계 자식**만"이 그대로 문제가 됐다.

```css
main > div {
  flex: 1;                  /* main 안에서 남는 폭 차지 */
  display: flex;            /* 이 div 도 컨테이너로 → article 이 flex 아이템이 됨 */
  flex-direction: column;   /* article 두 개를 위아래로 */
  gap: var(--gap);
}
```

이 규칙을 추가한 뒤 다시 재 보니 `div`는 `100 × 200`(310 − nav 200 − gap 10), 두 `article`은 각각 `100 × 95`((200 − gap 10) ÷ 2)로 화면에 나타났다.
`article { flex: 1; }`도 이제 `div`의 flex 아이템이 되어 **세로 높이를 반씩** 나눠 갖는다.

> 감싸는 태그를 하나 추가하면 **flex 관계(부모 – 직계 자식)가 끊긴다**. 레이아웃이 깨지면 개발자 도구에서 그 요소의 부모가 정말 flex 컨테이너인지부터 확인한다.

## 5. 정리

- 빈 파일에서 시작할 때 **순서를 주석으로 먼저 적으니** 막히지 않았다 (크기 → 배치 → 간격).
- 같은 화면을 두 번 만들어 보면 첫 번째 코드의 불편함이 보인다. 결과가 같아도 **고치기 쉬운 코드**가 더 좋은 코드다.
- 처음부터 고정 px로 다 맞추기보다, **전체 크기 하나 + `gap` + `flex: 1`** 로 나머지를 브라우저에 맡긴다.

### 참고 자료

- [MDN — gap](https://developer.mozilla.org/ko/docs/Web/CSS/gap)
- [MDN — flex](https://developer.mozilla.org/ko/docs/Web/CSS/flex)
- [MDN — CSS 사용자 지정 속성(변수)](https://developer.mozilla.org/ko/docs/Web/CSS/Using_CSS_custom_properties)
