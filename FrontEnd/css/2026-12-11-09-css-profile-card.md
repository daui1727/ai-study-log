# CSS 실습 3 — 프로필 카드와 글리치 효과

> **학습일** 2026-12-11
> **키워드** `카드 UI` `overflow: hidden` `relative + absolute` `left: 50%` `border-radius: 50%` `object-fit: cover` `background: cover` `웹 폰트` `transition` `:hover` `:active` `@keyframes` `text-shadow` `pointer-events` `backdrop-filter` `classList`

> 💡 **이 실습의 핵심** : STEP 4~6에서 따로 배운 position · 가상 클래스 · transform · animation을 **카드 하나에 모두** 써 봤다. 그리고 CSS만으로 안 되는 "클릭하면 상태가 바뀌는" 부분을 JavaScript가 **class를 붙이는 방식**으로 연결해, CSS와 JS의 역할 분담을 처음 경험했다.

## 1. 만든 것

```
┌─────────────────────┐
│█████ 검은 헤더 █████│
│       ┌─────┐        │ ← 원형 프로필 사진이 헤더와 본문 경계에 걸침
│       │ 사진 │        │
│       └─────┘        │
│        이 름          │
│   [    ENTER    ]     │ ← 누르면 눌리는 버튼
│ ──  누르지 마세요  ── │
└─────────────────────┘
버튼을 누르면 → 1.5초 동안 화면 노이즈 + 카드 흔들림 → 글자가 깨진 채로 화면이 어두워짐
```

## 2. 카드 레이아웃

### 사진을 경계에 걸치기 — relative + absolute

```css
.card {
  position: relative;        /* 사진의 기준점 */
  width: 280px;
  margin: 110px auto 0;      /* 가로 가운데 */
  border-radius: 28px;
  overflow: hidden;          /* 둥근 모서리 밖으로 나간 자식을 잘라 냄 */
}
.card-header { height: 115px; background-color: #000; }

.profile {
  position: absolute;
  top: 55px;                 /* 헤더(115px) 중간쯤 → 경계에 걸침 */
  left: 50%;                 /* 왼쪽 끝을 카드 가운데로 */
  margin-left: -57.5px;      /* 자기 폭(115px)의 절반만큼 왼쪽으로 → 정가운데 */
  width: 115px;
  height: 115px;
  border-radius: 50%;        /* 정사각형 + 50% = 원 */
}
.card-body { padding: 70px 25px 25px; }   /* absolute 사진은 자리를 안 차지하므로 위 padding 으로 공간 확보 */
```

- `left: 50%` 만 주면 사진의 **왼쪽 끝**이 가운데에 오므로, 폭의 절반만큼 다시 당겨야 한다.
  보충 : 폭을 몰라도 되는 방법은 `left: 50%; transform: translateX(-50%);`. 다만 이 카드는 hover 때 `transform: scale()`을 쓰기 때문에 transform이 **덮어써지는 문제**([CSS 기초 6](2026-12-10-06-css-transition-transform-animation.md))가 생겨 margin 방식이 오히려 맞았다.
- absolute 요소는 공간을 차지하지 않으므로 아래 내용이 사진 밑으로 파고든다 → `card-body`의 위 padding으로 자리를 비워 둔다.

### 이미지 다루기

```css
.profile img {
  width: 100%;
  height: 100%;
  object-fit: cover;          /* 비율을 유지한 채 상자를 꽉 채우고 넘치는 부분은 잘라 냄 */
}
body {
  min-height: 100vh;
  background: #111 url("images/office.png") center / cover no-repeat fixed;
  /*          색    이미지                    위치   / 크기  반복 안 함  스크롤해도 고정 */
}
```

| | `img` 태그 | `background-image` |
| --- | --- | --- |
| 채우기 | `object-fit: cover` | `background-size: cover` |
| 용도 | **의미 있는** 사진 (`alt` 필요) | 꾸미기용 배경 |

## 3. 상호작용 — transition, :hover, :active

```css
.profile       { transition: transform 0.3s; }
.profile:hover { transform: scale(1.1); }        /* 마우스를 올리면 살짝 커짐 */

.follow-btn {
  box-shadow: 0 4px 0 #d9a800;                    /* 흐림 0 인 그림자 = 버튼의 '두께' */
  transition: transform 0.1s, box-shadow 0.1s;
  font-family: inherit;                           /* 버튼은 글꼴을 상속하지 않아 직접 지정 */
}
.follow-btn:active {
  transform: translateY(4px);                     /* 4px 내려가고 */
  box-shadow: 0 0 0 #d9a800;                      /* 두께가 사라짐 → 눌린 것처럼 보임 */
}
```

- 버튼 눌림 효과는 **그림자 두께만큼 내려가고 그림자를 없애는** 두 줄 조합이다. `translateY`는 배치를 바꾸지 않아 주변이 흔들리지 않는다.
- `button` · `input`은 `font-family`를 부모에게서 물려받지 않는 요소라 `inherit`을 명시했다.

## 4. 클릭 후 효과 — JS는 class만, 모양은 CSS가

```js
btn.addEventListener('click', () => {
  document.body.classList.add('glitching');      // 1.5초 동안
  // ... 노이즈 그리기 ...
  document.body.classList.remove('glitching');
  document.body.classList.add('corrupted');      // 그 뒤 상태
});
```

```css
body.glitching .noise { display: block; }              /* body 에 class 가 붙으면 노이즈 표시 */
body.glitching .card  { animation: shake 0.1s infinite; }
@keyframes shake {                                     /* 0.1초마다 위치를 조금씩 → 덜덜 떨림 */
  0%   { transform: translate(0, 0); }
  25%  { transform: translate(-6px, 3px); }
  50%  { transform: translate(5px, -4px); }
  75%  { transform: translate(-3px, -2px); }
  100% { transform: translate(4px, 2px); }
}

body.corrupted .tone { opacity: 1; }                   /* 어두운 막을 1초에 걸쳐 (transition: opacity 1s) */
body.corrupted .name { animation: glitch-text 0.3s infinite; }
@keyframes glitch-text {                               /* 빨강 · 청록 잔상을 흔들어 깨진 화면처럼 */
  0%   { text-shadow: 2px 0 red, -2px 0 cyan; }
  33%  { text-shadow: -2px 1px red, 2px -1px cyan; }
  66%  { text-shadow: 1px -1px red, -1px 1px cyan; }
  100% { text-shadow: 2px 0 red, -2px 0 cyan; }
}
```

- **역할 분담** : JS는 "지금 어떤 상태인지"를 `body`의 class로 알려 주기만 하고, 그 상태의 모양은 전부 CSS에 있다. 색이나 속도를 바꿀 때 JS를 건드릴 필요가 없다.
- `body.glitching .card` : "`glitching` class를 가진 body **안의** .card" (후손 선택자). 상태 class를 조상 하나에만 붙여 여러 요소를 한 번에 바꾼다.

### 화면 전체를 덮는 막

```css
.tone, .noise {
  position: fixed;
  top: 0; left: 0;
  width: 100%; height: 100%;   /* 화면 전체 */
  pointer-events: none;        /* 막이 클릭을 가로채지 않고 아래로 통과 */
}
.tone  { z-index: 50;  backdrop-filter: grayscale(0.7) brightness(0.6); }  /* 뒤 화면을 흑백 · 어둡게 */
.noise { z-index: 100; image-rendering: pixelated; }                       /* 저해상도로 그려 크게 늘려 거친 노이즈 */
```

## 5. 정리

| 배운 단원 | 이 카드에서 쓴 곳 |
| --- | --- |
| position (CSS 기초 4) | 사진 겹치기(relative + absolute), 화면 덮개(fixed) |
| 가상 클래스 (CSS 기초 5) | 사진 `:hover`, 버튼 `:active` |
| transform · transition (CSS 기초 6) | `scale` 확대, `translateY` 눌림 |
| animation (CSS 기초 6) | 카드 흔들림, 글자 잔상 |
| 새로 쓴 것 | `overflow: hidden`, `object-fit`, `pointer-events`, `backdrop-filter`, `text-shadow`, 웹 폰트 |

- 단원별 예제는 속성 하나씩 보여 주지만, 실제 화면은 여러 개를 **조합**해야 한다. 조합하면서 "transform이 덮어써진다", "absolute는 자리를 안 차지한다" 같은 앞 단원 내용이 실제 문제로 나타났다.
- 접근성 보충 : 흔들림 · 깜빡임이 강한 효과라, 실제 서비스라면 `prefers-reduced-motion`일 때 애니메이션을 끄는 처리가 필요하다.

### 참고 자료

- [MDN — object-fit](https://developer.mozilla.org/ko/docs/Web/CSS/object-fit)
- [MDN — pointer-events](https://developer.mozilla.org/ko/docs/Web/CSS/pointer-events)
- [MDN — Element.classList](https://developer.mozilla.org/ko/docs/Web/API/Element/classList)
