# CSS 기초 6 — transition · transform · animation

> **학습일** 2026-12-10
> **키워드** `transition` `ms` `s` `linear` `ease` `ease-in-out` `transform` `rotate()` `skew()` `scale()` `translate()` `deg` `border-radius` `@keyframes` `from` `to` `animation` `infinite` `alternate` `rgb()` `prefers-reduced-motion`

> 💡 **이 단원의 핵심** : 세 가지의 역할을 나눠 기억한다. **transform = 모양을 바꾸는 것**, **transition = 바뀌는 과정을 부드럽게**, **animation = 스스로 반복 재생**. 그리고 transform은 **배치(레이아웃)를 바꾸지 않는다**는 성질 덕분에 움직임에 쓰인다.

## 1. 학습 목표

- `transition`으로 `:hover` 때의 변화를 시간에 걸쳐 부드럽게 만든다.
- `transform`의 네 가지 함수(회전 · 기울이기 · 크기 · 이동)를 쓰고, 여러 개를 조합한다.
- transform이 주변 요소의 배치에 영향을 주지 않는 이유를 설명한다.
- `@keyframes`와 `animation`으로 자동 반복 애니메이션을 만든다.

> STEP 6의 transform 실습은 토마토색 테두리 `.container`(원래 자리를 보여 주는 **기준 틀**) 안에 움직이는 `.transformed` 상자를 두고 `transform` 값 한 줄만 바꿔 비교하는 구조다.

## 2. transition — 바뀌는 과정을 부드럽게

```css
div {
  background: blueviolet;
  transition: 500ms linear;      /* 바뀌는 '모든' 속성을 0.5초 동안 일정한 속도로 */
}
div:hover {
  background: green;
}
```

```css
transition: transform 1s ease-in-out;
/*          속성      시간  속도 곡선     (+ 지연 시간 : 0.2s 처럼 두 번째 시간 값) */
```

| 항목 | 값 |
| --- | --- |
| 속성 | 생략하면 `all`. 특정 속성만 : `transform`, `background-color` … |
| 시간 | `500ms` = `0.5s`, `1000ms` = `1s` |
| 속도 곡선 | `ease`(기본, 천천히 → 빠르게 → 천천히) · `linear`(일정) · `ease-in`(천천히 시작) · `ease-out`(천천히 끝) · `ease-in-out` |

**transition은 `:hover`가 아닌 평소 규칙에 쓴다.**
평소 규칙에 쓰면 마우스를 올릴 때와 뗄 때 **양방향** 모두 부드럽다. `:hover` 안에만 쓰면 올릴 때만 부드럽고 뗄 때는 **뚝** 돌아온다.

## 3. transform — 회전 · 기울이기 · 크기 · 이동

| 함수 | 뜻 | 예 |
| --- | --- | --- |
| `rotate(45deg)` | 시계 방향 회전 (음수는 반시계) | `rotate(-45deg)` |
| `skew(20deg)` | 비스듬히 기울이기 (평행사변형) | 한 방향만 : `skewX()`, `skewY()` |
| `scale(0.5)` | 크기 배율 (1 = 원래, **가운데 기준**) | 가로 · 세로 따로 : `scale(1.5, 0.5)` |
| `translate(50px)` | 이동 (값 하나면 가로만) | `translate(50px, 30px)`, `translateY(-30px)` |

```css
.transformed {
  border-radius: 5px;                       /* 모서리 둥글게 (50% 면 원) */
  transition: transform 1s ease-in-out;
}
.transformed:hover {
  transform: rotate(45deg);
}
```

- `scale`은 글자까지 함께 커지고 작아진다. 상자를 '그림'처럼 통째로 변형하기 때문이다.

### 여러 변형 한 번에 — 한 줄에, 순서 주의

```css
.transformed:hover {
  transform: rotate(90deg) scale(0.5) translateX(50px);   /* 띄어쓰기로 나열, 쉼표 없음 */
}
```

- **순서가 결과를 바꾼다** : 오른쪽 함수부터 적용된다고 생각하면 쉽다. 회전한 뒤 이동하면 **돌아간 방향**으로 이동한다.
- **두 줄로 나눠 쓰면 마지막 줄만 남는다** : `transform`은 속성 하나라서 아래 선언이 위를 덮어쓴다. 반드시 한 줄에 모두 적는다.

## 4. transform 은 배치를 바꾸지 않는다

```css
div:hover {
  transform: rotate(90deg) scale(2) translateX(50px);
}
```

상자가 2배로 커져도 아래 `<p>hello world</p>`는 **밀려나지 않고** 커진 상자에 가려질 뿐이다.

| | `width` · `height` · `top` 으로 바꾸기 | `transform`으로 바꾸기 |
| --- | --- | --- |
| 주변 요소 | 밀려난다 (레이아웃 다시 계산) | **그대로** (그려지는 모습만 바뀜) |
| 원래 자리 크기 | 바뀐다 | 그대로 |
| 애니메이션 | 매 프레임 배치를 다시 계산해 버벅이기 쉽다 | 브라우저가 따로 그려 **부드럽다** |

> 그래서 움직임 효과는 `top` · `left` · `width` 대신 **`transform`과 `opacity`** 로 만드는 것이 기본이다.
> [CSS 기초 4](2026-12-10-04-css-position.md)의 `relative + top`과 `translate`는 화면상 결과가 비슷하지만, 애니메이션에는 `translate`가 유리하다.

## 5. @keyframes + animation — 스스로 반복

```css
div {
  animation: mymove 3s infinite;     /* 이름 시간 반복횟수 */
}
@keyframes mymove {                   /* 장면 정의 */
  0%   { transform: rotate(90deg); }  /* 시작 */
  25%  { transform: rotate(180deg); }
  75%  { transform: rotate(270deg); } /* 50% 가 없어도 사이는 브라우저가 이어 준다 */
  100% { transform: rotate(360deg); } /* 끝 */
}
```

```css
@keyframes mymove {
  from { transform: rotate(90deg); }  /* from = 0% */
  to   { transform: rotate(360deg); } /* to = 100% — 장면이 두 개뿐일 때 간단히 */
}
```

| 항목 | 예 |
| --- | --- |
| 반복 횟수 | `infinite`(무한), `2`(두 번) |
| 속도 곡선 | `linear` — 회전처럼 끊김 없이 돌아야 하는 움직임에 |
| 방향 | `alternate` — 0% → 100% → 0% 로 왕복 (좌우로 왔다 갔다) |

- 반복할 때 상자가 **뚝 튀는** 이유 : 100%(360°)에서 끝나고 다음 회차는 0%(90°)에서 다시 시작하기 때문. 360°와 0°는 같은 모양이므로 0%를 `0deg`로 바꾸면 매끄럽게 이어진다.

### transition vs animation

| | transition | animation |
| --- | --- | --- |
| 시작 조건 | 값이 **바뀔 때** (`:hover`, JS로 class 변경) | 페이지가 열리면 **스스로** |
| 장면 | 시작 · 끝 두 개 | `@keyframes`로 **여러 장면** |
| 반복 | 변화가 있을 때 한 번 | `infinite`로 무한 반복 가능 |
| 용도 | 버튼 hover 효과, 메뉴 열고 닫기 | 로딩 스피너, 주목 효과 |

### 보충 — 움직임을 줄이고 싶은 사용자

움직임에 어지러움을 느끼는 사용자는 운영체제에서 '동작 줄이기'를 켠다. CSS로 이 설정을 존중할 수 있다.

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation: none;
    transition: none;
  }
}
```

## 6. 예측하고 확인할 질문

<details>
<summary>Q1. 6-1 의 div:hover 에 width: 500px 을 추가하면 크기도 부드럽게 바뀌나?</summary>

바뀐다. `transition: 500ms linear`처럼 속성 이름을 생략하면 `all`이라 `width`도 함께 부드럽게 변한다. 다만 `width`는 레이아웃을 다시 계산하므로 주변 요소가 함께 밀린다.
</details>

<details>
<summary>Q2. 6-6 의 순서를 translateX(50px) rotate(90deg) scale(0.5) 로 바꾸면?</summary>

멈춘 위치가 달라진다. 원래 순서는 회전된 좌표에서 이동해 결과적으로 **아래쪽**으로 움직이고, 바꾼 순서는 이동이 회전의 영향을 받지 않아 **오른쪽**으로 움직인다. 변형 함수는 "어떤 좌표계에서 적용되느냐"가 순서에 따라 바뀐다.
</details>

<details>
<summary>Q3. 상자가 좌우로 왔다 갔다 하게 만들려면?</summary>

```css
div { animation: slide 1s ease-in-out infinite alternate; }
@keyframes slide {
  from { transform: translateX(0); }
  to   { transform: translateX(200px); }
}
```
`alternate`가 100%에서 0%로 **거꾸로 재생**해 주므로 뚝 튀지 않고 왕복한다.
</details>

## 7. 다음 단계

- [CSS 실습 1 ~ 3](2026-12-11-07-css-layout-practice.md) : 배운 내용을 조합해 페이지 뼈대 · 블로그 페이지 · 프로필 카드를 직접 만든다.
- **JavaScript** : `:hover` · `:active` 대신 클릭 이벤트로 class를 붙였다 떼며 transition을 일으킨다 (`element.classList.toggle()`).
- **실전 읽기** : FastAPI 메모앱 템플릿(`memos.html`)의 CSS에서 flex · position · keyframes가 어디에 쓰였는지 찾아본다.

### 참고 자료

- [MDN — transition](https://developer.mozilla.org/ko/docs/Web/CSS/transition)
- [MDN — transform](https://developer.mozilla.org/ko/docs/Web/CSS/transform)
- [MDN — CSS 애니메이션 사용하기](https://developer.mozilla.org/ko/docs/Web/CSS/CSS_animations/Using_CSS_animations)
- [MDN — prefers-reduced-motion](https://developer.mozilla.org/ko/docs/Web/CSS/@media/prefers-reduced-motion)
