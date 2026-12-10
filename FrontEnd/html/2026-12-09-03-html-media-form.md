# HTML 기초 3 — 이미지 · 멀티미디어와 폼(form)

> **학습일** 2026-12-09 (2026-12-10 보충)
> **키워드** `절대 경로` `상대 경로` `img` `alt` `figure` `반응형 이미지` `loading="lazy"` `a href` `target` `mailto:` `audio` `video` `preload` `autoplay` `muted` `iframe` `form` `GET` `POST` `name` `input type` `radio` `checkbox` `select` `textarea` `fieldset` `placeholder` `required` `pattern` `enctype` `:focus` `box-sizing`

## 1. 학습 목표

- 이미지 · 소리 · 영상 파일을 폴더로 정리하고, 절대 경로와 비교해 **상대 경로**를 쓰는 이유를 설명한다.
- `a` 태그로 다른 페이지 · 같은 페이지의 특정 위치 · 이메일 · 전화로 연결한다.
- `audio` · `video`의 주요 속성과 자동 재생 규칙을 이해하고, `iframe`으로 다른 페이지를 끼워 넣는다.
- 폼이 값을 **어디로(`action`)**, **어떻게(`method`)**, **어떤 이름으로(`name`)** 보내는지 설명한다.
- 입력할 값에 맞는 입력 요소를 고르고, 브라우저 입력 검사(`required`, `pattern` …)를 사용한다.

## 2. 절대 경로 vs 상대 경로

```
step_06/01/
├── index.html        ← 지금 파일 (기준 위치)
├── images/
│   ├── mountain.jpg
│   └── fox.jpg
└── media/
    └── chime.mp3
```

| 구분 | 경로 | 뜻 |
| --- | --- | --- |
| 상대 | `fox.jpg` = `./fox.jpg` | 같은 폴더의 파일 (`./`는 "현재 폴더") |
| 상대 | `images/fox.jpg` | 같은 폴더 안 `images` 폴더의 파일 |
| 상대 | `../fox.jpg` | 한 단계 **위** 폴더의 파일 |
| 절대 | `https://example.com/fox.jpg` | 프로토콜부터 전체 주소. 다른 사이트의 파일도 가리킬 수 있다 |
| 절대 | `/images/fox.jpg` | `/`로 시작하면 **사이트 루트**부터. 앞에 현재 도메인이 자동으로 붙는다 |
| 절대 | `C:\...\fox.jpg` | 내 PC의 파일 경로. **웹에 올리면 다른 사람 컴퓨터에는 없는 경로**라 쓰면 안 된다 |

- 상대 경로는 **현재 HTML 파일의 위치가 기준**이다. 폴더 이름을 바꾸거나 파일을 옮기면 경로도 고쳐야 한다.
- 절대 경로는 원본 파일이 사라지거나 프로젝트 폴더를 통째로 옮기면 하나하나 고쳐야 한다 → **내 프로젝트 안의 파일은 상대 경로**, 외부 리소스만 `https://` 절대 경로로 쓴다.
- `/`로 시작하는 경로는 서버(FastAPI 등)로 띄웠을 때 기준이 된다. HTML 파일을 더블클릭해 열면(`file://`) `/`가 **C 드라이브 루트**를 가리켜서 깨진다.

## 3. 이미지와 링크

```html
<!-- 사진 + 설명을 하나로 묶기 -->
<figure>
  <img src="images/mountain.jpg" alt="구름 사이로 보이는 산 풍경" width="320">
  <figcaption>그림 1. 아침 구름이 걸린 산</figcaption>
</figure>

<!-- 이미지를 누르면 원본을 새 탭에서 열기 -->
<a href="images/mountain.jpg" target="_blank">
  <img src="images/mountain.jpg" alt="산 풍경 (클릭하면 크게 보기)" title="원본 크기로 열기" width="240">
</a>

<!-- 아래쪽 이미지는 스크롤해서 가까워질 때 불러오기 -->
<img src="images/fox.jpg" alt="앉아 있는 여우" width="600" height="400" loading="lazy">
```

| 속성 · 태그 | 역할 |
| --- | --- |
| `src` | 이미지 경로 (상대 경로 또는 인터넷 주소) |
| `alt` | 이미지를 볼 수 없을 때 대신 읽히는 설명 (화면낭독기, 로딩 실패). **필수** |
| `title` | 마우스를 올리면 나오는 말풍선 |
| `width` · `height` | 단위 없이 **숫자만** 쓰고 픽셀(px)로 해석된다. `%` 같은 다른 단위가 필요하면 CSS로 준다 |
| `width`만 지정 | 높이는 원본 비율대로 자동 계산. 원본 비율과 다르게 둘 다 주면 **찌그러진다** |
| `figure` / `figcaption` | "이 설명은 이 사진의 것"이라는 관계를 표시 (`div`는 의미가 없음) |
| `a` 안의 `img` | 이미지가 링크가 됨. `target="_blank"`는 새 탭 |
| `loading="lazy"` | 화면에 가까워질 때 불러옴 → 첫 화면 로딩이 빨라짐 |

### 반응형 이미지

```css
img {
  max-width: 100%;   /* 부모(화면) 너비보다 커지지 않게 */
  height: auto;      /* 높이는 비율대로 */
}
```

- `width="1200"`으로 크게 지정해도 화면이 좁으면 화면 폭에 맞춰 줄어든다.
- `width` · `height`를 HTML에 적어 두면 이미지가 로딩되기 전에 자리를 미리 잡아서 화면이 덜컹거리지 않는다.

### 하이퍼링크 `a` 더 알아보기

```html
<a href="inner.html">다른 페이지로 이동</a>                  <!-- 같은 폴더의 다른 페이지 (상대 경로) -->
<a href="https://developer.mozilla.org" target="_blank">MDN 새 탭으로 열기</a>

<a href="#menu">메뉴로 이동</a>                              <!-- # + id : 같은 페이지의 특정 위치 -->
<section id="menu">...</section>                             <!-- 클릭하면 이 요소 위치로 스크롤 -->

<a href="mailto:hello@example.com">이메일 보내기</a>         <!-- 메일 앱이 열림 -->
<a href="tel:010-1234-5678">전화 걸기</a>                    <!-- 휴대폰에서 전화 앱이 열림 -->```

| `href` 값 | 연결 대상 |
| --- | --- |
| `inner.html`, `../index.html` | 내 사이트의 다른 페이지 (상대 경로) |
| `https://...` | 다른 사이트 (절대 경로) |
| `#아이디` | 같은 페이지 안에서 `id`가 같은 요소 위치 (프래그먼트). `page.html#menu`처럼 다른 페이지의 특정 위치도 가능 |
| `mailto:주소` / `tel:번호` | 이메일 쓰기 / 전화 걸기 |

| `target` 값 | 어디에 열리나 |
| --- | --- |
| `_self` | 현재 탭 (**기본값**) |
| `_blank` | 새 탭 (사용자 설정에 따라 새 창) |
| `_parent` / `_top` | `iframe` 안의 링크일 때 바깥(부모) 창 / 가장 바깥 창에서 열기. 부모가 없으면 `_self`와 같다 |

- `href`에 `#`을 쓰는 링크는 **목차 · "맨 위로" 버튼 · 본문 바로가기(접근성)** 에 많이 쓴다.
- `mailto:`에 실제 개인 이메일을 적으면 크롤러가 수집해 스팸이 올 수 있다 → 공개 페이지에는 공용 · 문의용 주소를 쓴다.

## 4. 소리 · 영상 · iframe

```html
<audio src="media/chime.mp3" controls></audio>

<!-- audio 도 source 로 여러 형식 준비 가능 -->
<audio controls preload="metadata">
  <source src="media/chime.ogg" type="audio/ogg">
  <source src="media/chime.mp3" type="audio/mpeg">
</audio>

<video src="media/sample.mp4" controls width="480" poster="media/poster.jpg"></video>

<!-- 여러 형식 준비 : 위에서부터 재생 가능한 첫 파일을 사용 -->
<video width="480" autoplay muted loop playsinline>
  <source src="media/sample.webm" type="video/webm">
  <source src="media/sample.mp4" type="video/mp4">
  이 브라우저는 video 태그를 지원하지 않습니다.   <!-- 지원하지 않는 브라우저에서만 보임 -->
</video>

<!-- 다른 페이지를 창처럼 끼워 넣기 (유튜브 · 지도 '퍼가기' 코드도 iframe) -->
<iframe src="event.html" title="이번 주 이벤트 안내" width="400" height="160"></iframe>
```

| 속성 | 역할 |
| --- | --- |
| `controls` | 재생 · 정지 · 음량 버튼 표시. 없으면 audio는 화면에 보이지 않는다 |
| `loop` | 끝나면 처음부터 반복 |
| `poster` | 영상 재생 전에 보여 줄 대표 이미지 |
| `autoplay` | 페이지가 열리면 바로 재생 |
| `muted` | 음소거. **소리 있는 자동 재생은 브라우저가 막기 때문에 `autoplay`에는 `muted`가 필요** |
| `playsinline` | 아이폰에서 전체 화면으로 바뀌지 않고 제자리에서 재생 |
| `preload` | 페이지를 열 때 미리 불러올 양. `auto`(전부, 대부분의 기본값) · `metadata`(길이 · 크기 정보만) · `none`(재생할 때까지 안 받음) |
| `width` / `height` (video) | 플레이어 크기. 하나만 주면 나머지는 영상 비율대로 계산 |
| `<source type>` | 형식별 파일 후보. 브라우저마다 지원 형식이 달라서 여러 개 준비 |
| `iframe title` | 화면낭독기가 "이 창이 무엇인지" 읽는 설명. 끼워 넣은 페이지는 자기 CSS를 따로 가진다 |

- `controls` 없이 `autoplay muted loop`를 주면 버튼 없는 **배경 영상**이 된다.
- 종합 실습(카페 소개 페이지)에서는 `section` + `h2`로 사진 · 영상 · 음악 · 이벤트를 나누고, 사진 두 장은 `display: flex; gap: 12px;`로 나란히 배치했다.

## 5. 폼의 기본 — action · method · name

```html
<form action="result.html" method="get">
  <label for="keyword">검색어</label>             <!-- for = input 의 id → 글자를 눌러도 입력창 선택 -->
  <input type="text" id="keyword" name="keyword">
  <button type="submit">검색</button>
</form>
<!-- 제출 결과 : result.html?keyword=입력값 -->
```

| 구분 | GET | POST |
| --- | --- | --- |
| 값 위치 | 주소창 뒤 `?name=값&...` (쿼리스트링) | 요청 본문(body). 주소창에 안 보임 |
| 어울리는 곳 | 검색, 필터 (주소를 공유 · 북마크 가능) | 로그인, 회원가입, 글쓰기, 파일 업로드 |
| 기본값 | `method`를 생략하면 GET | |

- **`name`이 없는 입력은 전송되지 않는다.** `id`는 페이지 안에서 찾는 이름(label · CSS · JS), `name`은 서버로 보내는 이름표다.
- 값을 실제로 받아서 처리하려면 **서버**가 필요하다 (FastAPI에서 `Form(...)`으로 받음).
- 개발자 도구 Network 탭에서 요청 방식(GET / POST)과 보낸 값을 확인할 수 있다.

### label 을 연결하는 두 가지 방법

```html
<!-- ① for ↔ id 로 연결 (label 과 input 을 따로 배치할 수 있어 가장 많이 씀) -->
<label for="username">이름</label>
<input type="text" id="username" name="username">

<!-- ② label 안에 input 을 넣기 (id 가 없어도 연결됨) -->
<label>
  이름
  <input type="text" name="username">
</label>
```

- 어느 방법이든 **글자를 눌러도 입력창이 선택**되고, 화면낭독기가 입력창 이름을 읽어 준다 → 웹 접근성.

## 6. 입력 요소 고르기

### input type

| type | 용도 | 특징 |
| --- | --- | --- |
| `text` / `password` | 글자 / 비밀번호 | password는 ●●●로 가려짐 (보안이 아니라 옆 사람용) |
| `email` | 이메일 | 제출 시 `@` 형식 검사, 휴대폰에서 `@` 키보드 |
| `tel` | 전화번호 | 휴대폰에서 숫자 키패드. **형식 검사는 안 함** → `pattern`과 함께 |
| `url` / `search` | 웹 주소 / 검색어 | url은 `https://` 형식 검사 |
| `number` | 숫자 | `min` · `max` · `step` · `value`(기본값) |
| `date` / `time` | 날짜 / 시간 | 달력 · 시간 선택기. 값은 `2026-12-09`, `09:30` 형식 |
| `month` / `week` / `datetime-local` | 연월 / 주 / 날짜+시간 | `min` · `max`로 고를 수 있는 범위 제한 |
| `range` / `color` | 슬라이더 / 색 선택 | 색 값은 `#7c3aed` 같은 색 코드 |
| `file` | 파일 첨부 | `accept="image/*"`, `multiple` |
| `hidden` | 숨은 값 | 화면에 안 보이지만 함께 전송 (예 : 가입 경로 `name="source" value="google"`) |
| `submit` / `reset` / `button` | 버튼 | `<input type="submit" value="제출">` 처럼 **`value`가 버튼 글자**. 빈 요소라 닫는 태그가 없다 |
| `image` | 이미지 제출 버튼 | `<input type="image" src="btn.png" alt="제출">`. 이미지라서 `alt`가 필요 |

- 브라우저마다 지원하는 `type`이 조금씩 다르다 → [Can I use](https://caniuse.com/)에서 확인한다. 지원하지 않는 `type`은 `text`로 보인다.
- 버튼은 `input`보다 `<button>`을 더 많이 쓴다 → 태그 사이에 글자 · 아이콘 등 **내용을 자유롭게** 넣을 수 있기 때문이다.

```html
<label for="phone">전화번호</label>
<input type="tel" id="phone" name="phone" placeholder="010-1234-5678">
```

- **`placeholder`** : 입력창이 비어 있을 때 흐리게 보이는 **입력 예시**. 값이 아니므로 전송되지 않는다.
- 글자를 입력하면 사라지므로 **`label`을 대신할 수 없다** → 입력 중에 "이 칸이 무엇이었는지" 다시 볼 수 없고, 화면낭독기도 이름으로 제대로 읽지 못한다. `label`은 항상 쓰고, `placeholder`는 형식 예시로만 쓴다.

### 고르기 · 여러 줄 · 묶기

```html
<!-- radio : 같은 name 끼리 한 그룹 → 하나만 선택 -->
<input type="radio" id="ice" name="temp" value="ice" checked> <label for="ice">ICE</label>
<input type="radio" id="hot" name="temp" value="hot">         <label for="hot">HOT</label>

<!-- checkbox : 각각 켜고 끄기 → 여러 개 선택 (topping=shot&topping=syrup) -->
<input type="checkbox" id="shot" name="topping" value="shot"> <label for="shot">샷 추가</label>

<!-- select : 정해진 목록에서만 고르기 -->
<select id="menu" name="menu">
  <optgroup label="커피">                                 <!-- 소제목 (선택 불가) -->
    <option value="latte" selected>카페라떼</option>      <!-- value 가 전송, 글자는 화면용 -->
  </optgroup>
</select>

<!-- datalist : 추천 목록 + 직접 입력도 가능 -->
<input type="text" id="branch" name="branch" list="branches">
<datalist id="branches">
  <option value="강남점"></option>
</datalist>

<!-- textarea : 여러 줄 입력 (닫는 태그 필요, 태그 사이 글자 = 초깃값) -->
<!-- rows="4" : 4줄 높이, cols="40" : 한 줄에 약 40글자 너비 -->
<textarea id="memo" name="memo" rows="4" cols="40" maxlength="100" placeholder="예) 얼음 적게 주세요"></textarea>

<!-- fieldset : 관련 입력 묶음, legend : 묶음의 제목 (radio 그룹의 '질문') -->
<fieldset>
  <legend>받는 방법</legend>
  <input type="radio" id="pickup" name="how" value="pickup" checked> <label for="pickup">매장 픽업</label>
</fieldset>
```

| 요소 | 선택 개수 | 언제 쓰나 |
| --- | --- | --- |
| `radio` | 하나만 | 선택지가 적고 모두 보여 줘야 할 때 (온도, 사이즈) |
| `checkbox` | 여러 개 | 옵션 추가, 약관 동의 |
| `select` | 하나 (목록 밖 입력 불가) | 선택지가 많을 때 |
| `datalist` | 추천 + 자유 입력 | 자주 쓰는 값을 제안하되 다른 값도 허용할 때 |

- radio · checkbox · option은 **`value`가 전송되는 값**이다. 화면 글자(`카페라떼`)가 아니라 `latte`가 서버로 간다.

## 7. 입력 검사 · 파일 전송 · 버튼

```html
<input type="text" name="id" required minlength="4" maxlength="12">
<input type="tel" name="phone" required pattern="[0-9]{3}-[0-9]{4}-[0-9]{4}" title="010-1234-5678 형식">
<input type="number" name="age" min="14" max="120">
```

| 속성 | 검사 내용 |
| --- | --- |
| `required` | 비어 있으면 제출 불가 (체크박스에 쓰면 "필수 동의") |
| `minlength` / `maxlength` | 글자 수 범위 (`maxlength`는 그 이상 입력 자체가 안 됨) |
| `min` / `max` / `step` | 숫자 · 날짜 · 시간의 범위와 간격 |
| `pattern` | 정규식 형식. `title`이 안내 말풍선에 함께 보임 |
| `readonly` | 수정 불가, **값은 전송됨** |
| `disabled` | 비활성화, **값이 전송되지 않음** |
| `autofocus` | 페이지가 열리면 이 칸에 바로 커서가 놓임 (검색창 등). 페이지에 하나만 쓴다 |

```css
input:invalid { border: 2px solid #e11d48; }   /* 검사 실패 → 빨간 테두리 */
input:valid   { border: 2px solid #16a34a; }   /* 검사 통과 → 초록 테두리 */
```

- **브라우저 검사는 사용자 편의용**이다. 개발자 도구로 `required`를 지우면 그냥 제출되므로,
  **서버에서도 반드시 다시 검사**해야 한다 (FastAPI에서는 Pydantic 검증).

```html
<form action="/review" method="post" enctype="multipart/form-data">
  <input type="file" name="photos" accept="image/*" multiple>
  <button type="submit">등록</button>      <!-- 폼 제출 -->
  <button type="reset">다시 쓰기</button>  <!-- 입력값 초기화 -->
  <button type="button">미리보기</button>  <!-- 아무 동작 없음 → JavaScript 로 연결 -->
</form>
```

- 파일은 주소에 붙일 수 없으므로 **`method="post"` + `enctype="multipart/form-data"`** 가 둘 다 필요하다.
- `form` 안의 `button`은 `type`을 생략하면 **submit**이 된다 → 의도하지 않은 제출을 막으려면 `type`을 꼭 쓴다.

### CSS로 폼 꾸미기 (종합 실습)

```css
.field label { display: block; }          /* 이름표를 입력창 위에 한 줄씩 */
.field input, .field select, .field textarea {
  width: 100%;
  padding: 8px;
  box-sizing: border-box;                 /* padding · border 를 width 100% 안에 포함 */
}
input:focus, select:focus, textarea:focus {
  outline: 2px solid #7c3aed;             /* 지금 입력 중인 칸 강조 */
}
button[type="reset"] { background-color: #9ca3af; }  /* 속성 선택자 : reset 버튼만 회색 */
```

| 속성 · 선택자 | 효과 |
| --- | --- |
| `:focus` | 클릭하거나 Tab 키로 **선택된(입력 중인) 요소**에만 스타일 적용 |
| `outline` | 테두리 바깥에 그리는 선. 자리를 차지하지 않아 레이아웃이 밀리지 않는다 |
| `box-sizing: border-box` | `width: 100%`에 `padding`을 더해도 부모 밖으로 넘치지 않게 한다 (기본값 `content-box`는 넘침) |
| `[type="reset"]` | 속성 값으로 요소를 고르는 선택자 |

- 브라우저 기본 포커스 표시를 `outline: none`으로 지우기만 하면 **키보드 사용자가 현재 위치를 잃는다** → 지울 때는 다른 강조를 꼭 넣는다.

## 8. 실습에서 확인한 점

- 이미지 폴더 이름만 바꾸고 `src`를 그대로 두면 이미지가 깨지고 `alt` 글자가 대신 보인다 → `alt`가 왜 필요한지 체감했다.
- 반응형 CSS(`max-width: 100%`)를 지우고 창을 줄이면 큰 이미지가 화면 밖으로 넘쳐 가로 스크롤이 생긴다.
- `loading="lazy"` 이미지는 개발자 도구 Network 탭에서 **스크롤해서 가까워질 때** 요청되는 것을 볼 수 있다.
- `muted`를 빼면 `autoplay`가 있어도 영상이 자동 재생되지 않는다 → 사용자를 놀라게 하는 소리를 브라우저가 정책으로 막는다.
- **`name`이 없는 폼을 제출하면 주소 끝에 `?`만 붙는다** : 값이 하나도 전송되지 않는다. `name`을 넣자 `?fname=...`이 붙었다.
- 같은 값을 GET과 POST로 보내 보니 GET은 주소창에 `?keyword=...`가 붙고, POST는 주소창이 깨끗했다.
- 한글이나 줄바꿈을 GET으로 보내면 주소창에 `%EA%B0%80...`, `%0D%0A` 처럼 **URL 인코딩**되어 보인다.
- checkbox 두 개를 체크하면 `topping=shot&topping=syrup`처럼 **같은 이름이 두 번** 전송된다 → 서버는 목록으로 받는다.
- `readonly` 칸은 주소창에 값이 있었고 `disabled` 칸은 없었다 → 화면에서는 둘 다 수정할 수 없지만 전송 여부가 다르다.
- 종합 실습(카페 예약 폼)에서 `fieldset`으로 "예약자 정보 / 예약 내용"을 나누고, 필수 동의 체크박스에 `required`를 넣어 동의 없이 제출되지 않게 했다.

### 강의 자료와 MDN을 비교하며 바로잡은 점

| 헷갈린 내용 | 바로잡은 내용 |
| --- | --- |
| `img`의 `width` · `height`에 `%`를 쓸 수 있다 | HTML 속성은 **숫자(px)만**. `%`는 CSS `width: 50%`로 준다 |
| `alt`는 필수가 아니다 | 표준에서는 사실상 **필수**. 장식용 이미지라도 `alt=""`(빈 값)를 써서 화면낭독기가 건너뛰게 한다 |
| 크롬은 자동 재생을 지원하지 않는다 | 지원하지만 **소리 있는 자동 재생만 막는다** → `autoplay muted`면 재생된다 |
| `<input type="button">클릭</button>` | `input`은 빈 요소라 닫는 태그가 없다 → `<input type="button" value="클릭">` 또는 `<button type="button">클릭</button>` |
| `<radio name="">` | `radio`는 태그가 아니라 **`<input type="radio">`의 type 값**이다 |
| 날짜 입력에 `type="datetime"` | 표준에서 빠졌다 → `datetime-local`을 쓴다 |

## 9. 다음 단계 · 연결된 학습

- [HTML 기초 4](2026-12-10-04-html-head-web-standard-accessibility.md) : `head`에 넣는 요소(`link` · `script` · 오픈그래프)와 웹 표준 · 웹 접근성
- **CSS** : `style` 속성과 `<style>` 태그로 맛본 꾸미기를 본격적으로 (선택자, 박스 모델, flex)
- **JavaScript** : `type="button"` 버튼에 클릭 동작 연결, DOM 조작, `fetch`
- [FastAPI 회원 관리 v1](../../fastapi/member-management/2026-12-01-member-management-v1.md) : 폼의 `name`을 `Form(...)` 매개변수로 받고, 서버에서 Pydantic으로 다시 검증한다.
