# CSS 기초 4 — position 으로 원하는 위치에 놓기

> **학습일** 2026-12-10
> **키워드** `position` `보통 흐름(normal flow)` `static` `relative` `absolute` `fixed` `top` `right` `bottom` `left` `기준 조상` `relative + absolute` `opacity` `vh`

> 💡 **이 단원의 핵심** : position은 값마다 **"무엇을 기준으로 움직이나"** 와 **"원래 자리를 남기나"** 두 가지만 구분하면 된다. 결과 모양이 같아도 기준이 다르면 다른 코드다 (4-8 vs 4-11).

## 1. 학습 목표

- 요소가 기본적으로 배치되는 **보통 흐름(normal flow)** 을 이해한다.
- `static` · `relative` · `absolute` · `fixed`의 **기준점**과 **원래 자리 유지 여부**를 구분한다.
- `absolute`의 기준이 되는 조상을 찾고, 실무 패턴인 **부모 relative + 자식 absolute**를 쓴다.

> STEP 4는 같은 HTML(형제 상자 `.up` · `.down` / 중첩 상자 조부모 · 부모 · 자식)에서 position 값만 바꿔 **기준 화면(4-5, 4-7)과 비교**하는 구조다.

## 2. 한눈에 비교

| 값 | 기준점 | 원래 자리 | `top` · `left` | 대표 용도 |
| --- | --- | --- | --- | --- |
| `static` | — (기본값, 보통 흐름) | 차지함 | **무시됨** | 기본 |
| `relative` | **자기 원래 자리** | **남겨 둠** (다른 요소는 안 움직임) | 원래 자리에서 이동 | 살짝 옮기기, **absolute의 기준 만들기** |
| `absolute` | **가장 가까운 position 조상** (static 제외) | **없어짐** (흐름에서 빠짐) | 기준 조상에서 위치 | 배지, 닫기 버튼, 겹치는 요소 |
| `fixed` | **화면(뷰포트)** | 없어짐 | 화면 기준 위치 | 상단 메뉴바, 채팅 버튼 |

- `top: 20px`은 "위로 20px"이 아니라 **"위쪽에서 20px 떨어지게" = 아래로 20px** 이동이다.
- 위치 값은 음수도 된다 : `top: -20px` → 위로 20px.

## 3. static — 보통 흐름

```css
div { position: static; }   /* 기본값이라 안 써도 같다. top 을 줘도 움직이지 않는다 */
```

보통 흐름 : 블록은 위에서 아래로 한 줄씩, 인라인은 왼쪽에서 오른쪽으로 흐르는 기본 배치. 나머지 position 값은 모두 **이 흐름에서 어떻게 벗어나느냐**의 차이다.

## 4. relative — 내 원래 자리 기준

```css
.down {
  position: relative;
  top: 20px;          /* 원래 자리에서 아래로 20px. 원래 자리는 빈 채로 남는다 */
}
```

- 눈에 보이는 위치만 옮겨지고 **차지하던 공간은 그대로** → `.down` 아래에 문단을 추가해도 문단은 따라 내려가지 않는다.

### 중첩 relative — 이동이 누적된다 (4-8)

```css
.parent { position: relative; top: 20px; }   /* 부모가 20px 내려가면 안의 자식도 같이 내려간다 */
.child  { position: relative; top: 20px; }   /* 이동한 부모 안에서 다시 20px → 조부모 기준 40px */
```

### 음수 top 과 opacity (4-9)

```css
.parent {
  position: relative;
  top: -20px;        /* 조부모 경계 밖으로 튀어나온다 — 넘쳐도 기본적으로 잘리지 않는다 */
  opacity: 0.5;      /* 1 불투명 · 0.5 반투명 · 0 투명 */
}
```

- `opacity`는 **자식까지 통째로** 흐리게 만든다. 부모가 0.2면 자식이 1이어도 0.2보다 진해질 수 없다.
  (배경만 흐리게 하려면 `background-color: rgba(0, 0, 0, 0.5)`처럼 색에 투명도를 준다)

## 5. absolute — 가장 가까운 position 조상 기준

```css
.down {
  position: absolute;   /* 흐름에서 빠짐 → 원래 자리가 사라진다 */
  top: 20px;            /* position 있는 조상이 없으면 → 페이지 맨 위 기준 */
}
```

**기준 찾는 법** : 자신에서 위로 올라가며 `static`이 아닌 position을 가진 첫 조상. 끝까지 없으면 페이지(초기 컨테이닝 블록)가 기준이다.

```css
.grandparent { position: relative; }
.parent      { position: relative; top: 20px; }   /* ← 자식에게 가장 가까운 position 조상 */
.child       { position: absolute; top: 20px; }   /* 부모의 위쪽에서 20px (조부모 기준이 아님!) */
```

### 실무 패턴 — 부모 relative + 자식 absolute

```css
.card  { position: relative; }                          /* 기준만 만들고 자기는 안 움직임 */
.badge { position: absolute; top: 8px; right: 8px; }    /* 카드의 오른쪽 위 모서리에 고정 */
```

부모에 `relative`를 주는 이유는 "움직이려고"가 아니라 **"자식 absolute의 기준이 되려고"** 다. 이 조합이 position에서 가장 많이 쓰인다.

### 4-8 과 4-11 은 왜 다른 코드인가

화면은 똑같이 보이지만,
- **4-8** 자식은 `relative` → **자기 원래 자리**에서 20px 이동 (흐름 안에 있음)
- **4-11** 자식은 `absolute` → **부모 상자 위쪽**에서 20px 위치 (흐름 밖)

부모 안에 다른 내용이 더 들어오거나 부모의 position을 지우면 두 결과가 달라진다.

## 6. fixed — 화면에 고정

```css
body { height: 1000vh; }   /* vh = 화면 높이의 1%. 1000vh = 화면 10배 → 스크롤이 생긴다 */
#second {
  position: fixed;          /* top · left 가 없으면 원래 있던 자리 그대로 화면에 고정 */
  top: 0;
  right: 0;                 /* 화면 오른쪽 위에 고정 */
}
```

스크롤해도 화면의 같은 위치에 머문다. absolute처럼 흐름에서 빠지므로 뒤 요소가 그 자리로 올라온다.

보충 : `position: sticky`는 평소엔 흐름 안에 있다가 스크롤로 정해진 위치(`top: 0`)에 닿으면 그때부터 고정된다 (표 머리글, 섹션 제목). 요소가 겹칠 때 앞뒤 순서는 `z-index`로 정한다 (position이 있는 요소에만 적용).

## 7. 실습에서 확인한 점

- 교안 파일이 아닌 **빈 파일**에 4-4(fixed + `1000vh` 스크롤)와 4-5(형제 상자 기준 화면)를 다시 작성했다.
- 배운 position을 실제 화면에 적용했다 : 풀다운 메뉴([CSS 실습 2](2026-12-11-08-css-blog-page.md)), 경계에 걸친 프로필 사진과 화면 전체 덮개([CSS 실습 3](2026-12-11-09-css-profile-card.md)).
- 블로그 페이지 1차 작성 때 사이드바를 `absolute`로 배치했다가 본문과 겹치는 문제가 있었다 → **레이아웃 배치는 flex, absolute는 겹쳐야 하는 요소에만**.

## 8. 예측하고 확인할 질문

<details>
<summary>Q1. 4-3 에서 #second 에 top: 50px 을 주면 움직이나?</summary>

움직이지 않는다. `static`은 위치 값(`top` · `left` …)을 무시한다. `relative`로 바꾸면 그때 움직인다.
</details>

<details>
<summary>Q2. 4-11 에서 .parent 의 position: relative 한 줄만 지우면 자식은?</summary>

부모가 기준 자격을 잃어서, 위로 올라가 다음 position 조상인 **조부모 기준**으로 `top: 20px`에 놓인다. 부모의 `top: 20px`도 함께 무시되므로 부모는 조부모의 왼쪽 위로 돌아간다.
</details>

<details>
<summary>Q3. 4-10 에서 top: 20px 을 지우면 분홍 상자는?</summary>

위치 값이 없는 `absolute`는 **원래 흐름에서 있었을 자리**에 그대로 그려진다. 그래서 겉보기엔 `.up` 바로 아래에 있지만, 자리를 차지하지 않으므로 뒤에 요소가 오면 겹친다.
</details>

## 9. 다음 단계

- [CSS 기초 5](2026-12-10-05-css-pseudo-class.md) : 사용자 동작 · 상태 · 순서에 따라 스타일 바꾸기 — 가상 클래스

### 참고 자료

- [MDN — position](https://developer.mozilla.org/ko/docs/Web/CSS/position)
- [MDN — 컨테이닝 블록](https://developer.mozilla.org/ko/docs/Web/CSS/Containing_block)
