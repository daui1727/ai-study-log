# AI Study Log

백엔드·AI 서비스 개발자를 목표로 공부한 내용을 날짜별로 기록하는 저장소입니다.
개념을 제 말로 다시 설명하고, 직접 작성한 코드와 막혔던 부분까지 함께 남기는 것을 원칙으로 합니다.

## 학습 분야

| 분야 | 폴더 | 내용 |
|---|---|---|
| Python | [python-basic](python-basic) | 문법 기초, 자료구조 활용, 코딩 테스트 문제 풀이 |
| 컴퓨터 구조 · 운영체제 | [computer-architecture-os](computer-architecture-os) | CPU, 메모리, 입출력, 프로세스, CPU 스케줄링 |
| SQL | [sql](sql) | MySQL, 관계형 데이터베이스, 기본 SELECT 문 |
| LLM | [llm](llm) | RAG 개념, LangChain LCEL 기반 RAG 챗봇 |
| FastAPI | [fastapi](fastapi) | 회원 관리 API, 계층 분리 구조, SQLAlchemy ORM |
| 쓰레드 · 비동기 | [thread](thread) | asyncio, threading, Lock, GIL, ThreadPoolExecutor, Queue, FastAPI 동시성 |
| FrontEnd | [FrontEnd](FrontEnd) | HTML 문서 구조, 기본 태그, 시맨틱 태그, 블록 · 인라인 요소, 표, 멀티미디어, 폼, head 메타데이터, 웹 표준 · 접근성, CSS 선택자, 박스 모델, Flexbox, position, 가상 클래스, 애니메이션, JavaScript 변수 · 조건 · 배열 · 반복 · 함수 · 콜백 · 객체, 배열 메서드 · 이벤트 · 비동기 콜백 · Promise.all, 클로저, 객체 참조 · 복사 · 구조 분해 · JSON · 클래스, DOM 선택 · 탐색 · 조작, Node.js 구조 · 이벤트 루프 · HTTP 서버 · 부하 테스트 |
| Git · GitHub | [git-github](git-github) | Git 기본 명령어와 GitHub 협업 흐름 정리 |

## 학습 기록

### Python

| 날짜 | 주제 | 파일 |
|---|---|---|
| 2026-09-05 | 슬라이싱, range | [slicing-range](python-basic/2026-09-05-slicing-range.py) |
| 2026-09-06 | 소수 판별, 버블 정렬, 딕셔너리 리스트 정렬 | [prime-bubble-sort](python-basic/2026-09-06-prime-bubble-sort.py) |
| 2026-09-07 | 함수, 가변 매개변수 | [functions](python-basic/2026-09-07-functions.py) |
| 2026-09-08 | 리스트·딕셔너리 활용 실습 (성적 관리, 장바구니, 회원 등급) | [list-dict-practice](python-basic/2026-09-08-list-dict-practice.py) |
| 2026-09-08 | 튜플과 함수 | [tuple-function](python-basic/2026-09-08-tuple-function.py) |
| 2026-09-12 | 코딩 테스트: 문자열 문제 | [coding-test-strings](python-basic/2026-09-12-coding-test-strings.py) |
| 2026-09-13 | 코딩 테스트: 그림 확대 | [coding-test-picture-zoom](python-basic/2026-09-13-coding-test-picture-zoom.py) |

### 컴퓨터 구조 · 운영체제

| 챕터 | 날짜 | 주제 | 파일 |
|---|---|---|---|
| 01 | 2026-09-19 | 컴퓨터 구조를 알아야 하는 이유, 컴퓨터 구조의 큰 그림 | [ch01](computer-architecture-os/2026-09-19-ch01-computer-architecture-overview.md) |
| 02 | 2026-09-20 | 0과 1로 숫자·문자 표현하기 | [ch02](computer-architecture-os/2026-09-20-ch02-data-representation.md) |
| 03 | 2026-09-23 | 소스 코드와 명령어, 명령어의 구조 | [ch03](computer-architecture-os/2026-09-23-ch03-instructions.md) |
| 04 | 2026-09-26 | ALU와 제어장치, 레지스터, 명령어 사이클과 인터럽트 | [ch04](computer-architecture-os/2026-09-26-ch04-alu-control-unit.md) |
| 05-1 | 2026-09-15 | 빠른 CPU를 위한 설계 기법 (클럭, 코어, 스레드) | [ch05-1](computer-architecture-os/2026-09-15-ch05-cpu-performance-design.md) |
| 05-2 | 2026-09-16 | 명령어 병렬 처리 기법 (파이프라인과 위험) | [ch05-2](computer-architecture-os/2026-09-16-ch05-instruction-pipeline.md) |
| 06 | 2026-09-17 | RAM의 특성과 종류 | [ch06](computer-architecture-os/2026-09-17-ch06-memory-ram.md) |
| 07 | 2026-09-18 | 다양한 보조기억장치 | [ch07](computer-architecture-os/2026-09-18-ch07-secondary-storage.md) |
| 08 | 2026-09-27 | 장치 컨트롤러와 드라이버, 다양한 입출력 방법 | [ch08](computer-architecture-os/2026-09-27-ch08-io-devices.md) |
| 09 | 2026-09-28 | 운영체제를 알아야 하는 이유, 운영체제의 큰 그림 | [ch09](computer-architecture-os/2026-09-28-ch09-operating-system-basics.md) |
| 10 | 2026-10-01 | 프로세스 개요, 상태와 계층 구조, 스레드 | [ch10](computer-architecture-os/2026-10-01-ch10-process.md) |
| 11 | 2026-10-06 | CPU 스케줄링 개요 | [ch11](computer-architecture-os/2026-10-06-ch11-cpu-scheduling.md) |

### SQL

| 날짜 | 주제 | 파일 |
|---|---|---|
| 2026-09-14 | MySQL과 데이터베이스, RDBMS, PK·FK, ERD, 기본 SELECT 문 | [mysql-basics](sql/2026-09-14-mysql-basics.md) |

### LLM

| 날짜 | 주제 | 파일 |
|---|---|---|
| 2026-10-12 | RAG란 무엇이고 왜 필요한가 (LLM의 환각 문제) | [rag-concept](llm/2026-10-12-rag-concept.md) |
| 2026-10-13 | LCEL 파이프라인으로 RAG 챗봇 만들기 | [rag-chatbot-lcel](llm/2026-10-13-rag-chatbot-lcel.md) |

### FastAPI

| 날짜 | 주제 | 파일 |
|---|---|---|
| 2026-12-01 | 회원 관리 v1 — SQL 직접 작성, bcrypt, Jinja2 | [member-management-v1](fastapi/member-management/2026-12-01-member-management-v1.md) |
| 2026-12-01 | 회원 관리 v2 — 실무형 프로젝트 구조, 의존성 주입 | [member-management-v2](fastapi/member-management/2026-12-01-member-management-v2.md) |
| 2026-12-02 | SQLAlchemy ORM 기초 | [database-orm](fastapi/member-management/2026-12-02-database-orm.md) |

### 쓰레드 · 비동기

| 순서 | 날짜 | 주제 | 파일 |
|---|---|---|---|
| 1 | 2026-12-07 | 비동기(async) 기초 — 코루틴, await, 이벤트 루프 | [async-await-basics](thread/2026-12-07-01-async-await-basics.md) |
| 2 | 2026-12-07 | 프로세스와 쓰레드 — 메모리 구조와 상태 전이 | [process-vs-thread](thread/2026-12-07-02-process-vs-thread.md) |
| 3 | 2026-12-07 | 쓰레드 기본 — start · join · 인자 · 데몬 | [thread-basics](thread/2026-12-07-03-thread-basics.md) |
| 4 | 2026-12-07 | 경쟁 상태와 Lock | [race-condition-lock](thread/2026-12-07-04-race-condition-lock.md) |
| 5 | 2026-12-07 | GIL과 ThreadPoolExecutor | [gil-threadpool-executor](thread/2026-12-07-05-gil-threadpool-executor.md) |
| 6 | 2026-12-08 | Queue — 생산자 · 소비자 패턴 | [queue-producer-consumer](thread/2026-12-08-06-queue-producer-consumer.md) |
| 7 | 2026-12-08 | FastAPI와 쓰레드 — def vs async def 직접 측정 | [fastapi-def-vs-async-def](thread/2026-12-08-07-fastapi-def-vs-async-def.md) |
| 8 | 2026-12-08 | 종합 과제 — 한정 수량 주문 처리 | [limited-stock-order-system](thread/2026-12-08-08-limited-stock-order-system.md) |
| 9 | 2026-12-08 | asyncio.Queue — 코루틴으로 만드는 생산자 · 소비자 | [asyncio-queue-producer-consumer](thread/2026-12-08-09-asyncio-queue-producer-consumer.md) |

### FrontEnd

| 순서 | 날짜 | 주제 | 파일 |
|---|---|---|---|
| 1 | 2026-12-09 | HTML 기초 1 — 문서 구조와 기본 태그 | [html-structure-basic-tags](FrontEnd/html/2026-12-09-01-html-structure-basic-tags.md) |
| 2 | 2026-12-09 | HTML 기초 2 — 시맨틱 태그, 블록 vs 인라인, 표 | [html-semantic-table](FrontEnd/html/2026-12-09-02-html-semantic-table.md) |
| 3 | 2026-12-09 | HTML 기초 3 — 이미지 · 멀티미디어와 폼 | [html-media-form](FrontEnd/html/2026-12-09-03-html-media-form.md) |
| 4 | 2026-12-10 | HTML 기초 4 — head 메타데이터, 오픈그래프, 웹 표준과 접근성 | [html-head-web-standard-accessibility](FrontEnd/html/2026-12-10-04-html-head-web-standard-accessibility.md) |
| 5 | 2026-12-10 | CSS 기초 1 — 연결 방법과 선택자 | [css-basics-selectors](FrontEnd/css/2026-12-10-01-css-basics-selectors.md) |
| 6 | 2026-12-10 | CSS 기초 2 — 박스 모델, display, 미디어 쿼리 | [css-box-model-display-media-query](FrontEnd/css/2026-12-10-02-css-box-model-display-media-query.md) |
| 7 | 2026-12-10 | CSS 기초 3 — Flexbox 레이아웃 | [css-flexbox](FrontEnd/css/2026-12-10-03-css-flexbox.md) |
| 8 | 2026-12-10 | CSS 기초 4 — position | [css-position](FrontEnd/css/2026-12-10-04-css-position.md) |
| 9 | 2026-12-10 | CSS 기초 5 — 가상 클래스 선택자 | [css-pseudo-class](FrontEnd/css/2026-12-10-05-css-pseudo-class.md) |
| 10 | 2026-12-10 | CSS 기초 6 — transition · transform · animation | [css-transition-transform-animation](FrontEnd/css/2026-12-10-06-css-transition-transform-animation.md) |
| 11 | 2026-12-11 | CSS 실습 1 — Flexbox로 페이지 뼈대 만들기 | [css-layout-practice](FrontEnd/css/2026-12-11-07-css-layout-practice.md) |
| 12 | 2026-12-11 | CSS 실습 2 — 블로그 페이지 만들기와 다시 고치기 | [css-blog-page](FrontEnd/css/2026-12-11-08-css-blog-page.md) |
| 13 | 2026-12-11 | CSS 실습 3 — 프로필 카드와 글리치 효과 | [css-profile-card](FrontEnd/css/2026-12-11-09-css-profile-card.md) |
| 14 | 2026-12-14 | JavaScript 기초 1 — 출력, 변수와 자료형 | [js-output-variable-type](FrontEnd/js/2026-12-14-01-js-output-variable-type.md) |
| 15 | 2026-12-14 | JavaScript 기초 2 — 조건문과 논리 연산자 | [js-condition](FrontEnd/js/2026-12-14-02-js-condition.md) |
| 16 | 2026-12-14 | JavaScript 기초 3 — 배열과 반복문 | [js-array-loop](FrontEnd/js/2026-12-14-03-js-array-loop.md) |
| 17 | 2026-12-14 | JavaScript 기초 4 — 함수, 화살표 함수, 콜백, 객체 | [js-function-callback-object](FrontEnd/js/2026-12-14-04-js-function-callback-object.md) |
| 18 | 2026-12-14 | JavaScript 실습 — 장바구니 계산기 | [js-cart-total](FrontEnd/js/2026-12-14-05-js-cart-total.md) |
| 19 | 2026-12-16 | JavaScript 콜백 1 — 함수도 값이다, 배열 메서드 직접 만들기 | [js-callback-basics](FrontEnd/js/2026-12-16-06-js-callback-basics.md) |
| 20 | 2026-12-16 | JavaScript 콜백 2 — 배열 메서드와 체이닝 | [js-array-method-callback](FrontEnd/js/2026-12-16-07-js-array-method-callback.md) |
| 21 | 2026-12-16 | JavaScript 콜백 3 — 이벤트 리스너 콜백 | [js-event-listener](FrontEnd/js/2026-12-16-08-js-event-listener.md) |
| 22 | 2026-12-16 | JavaScript 콜백 4 — 비동기 콜백 | [js-async-callback](FrontEnd/js/2026-12-16-09-js-async-callback.md) |
| 23 | 2026-12-16 | JavaScript 콜백 종합 — 미니 쇼핑몰 | [js-mini-shop](FrontEnd/js/2026-12-16-10-js-mini-shop.md) |
| 24 | 2026-12-16 | JavaScript 콜백 실무 과제 — 배달 앱 주문 처리 (풀기 전 정리) | [js-async-delivery-practice](FrontEnd/js/2026-12-16-11-js-async-delivery-practice.md) |
| 25 | 2026-12-17 | JavaScript 클로저 — 렉시컬 스코프와 상태 숨기기 | [js-closure-scope](FrontEnd/js/2026-12-17-12-js-closure-scope.md) |
| 26 | 2026-12-21 | JavaScript 객체 1 — 속성, 메서드와 this, 순회 | [js-object-method-iteration](FrontEnd/js/2026-12-21-13-js-object-method-iteration.md) |
| 27 | 2026-12-21 | JavaScript 객체 2 — 참조와 복사, 구조 분해 | [js-reference-copy-destructuring](FrontEnd/js/2026-12-21-14-js-reference-copy-destructuring.md) |
| 28 | 2026-12-21 | JavaScript 객체 3 — 객체 배열 CRUD와 JSON | [js-object-array-json](FrontEnd/js/2026-12-21-15-js-object-array-json.md) |
| 29 | 2026-12-21 | JavaScript 객체 4 — 클래스와 도서 대출 프로젝트 (작성 중) | [js-class-library-practice](FrontEnd/js/2026-12-21-16-js-class-library-practice.md) |
| 30 | 2026-12-22 | DOM 1 — 요소 선택하고 바꾸기 | [dom-select-elements](FrontEnd/dom/2026-12-22-01-dom-select-elements.md) |
| 31 | 2026-12-22 | DOM 2 — HTMLCollection과 NodeList | [dom-collection-live-static](FrontEnd/dom/2026-12-22-02-dom-collection-live-static.md) |
| 32 | 2026-12-22 | DOM 3 — 트리 탐색, Node와 Element | [dom-traversal-node-element](FrontEnd/dom/2026-12-22-03-dom-traversal-node-element.md) |
| 33 | 2026-12-22 | DOM 4 — 생성 · 삽입 · 삭제 · 교체 | [dom-create-insert-remove](FrontEnd/dom/2026-12-22-04-dom-create-insert-remove.md) |
| 34 | 2026-12-23 | DOM 5 — 속성과 프로퍼티, class와 style | [dom-attribute-class-style](FrontEnd/dom/2026-12-23-05-dom-attribute-class-style.md) |
| 35 | 2026-12-23 | Node.js 1 — 구조와 이벤트 루프 | [nodejs-architecture-event-loop](FrontEnd/Nodejs/2026-12-23-01-nodejs-architecture-event-loop.md) |
| 36 | 2026-12-23 | Node.js 2 — 콜백 · Promise · async/await | [nodejs-callback-promise-async](FrontEnd/Nodejs/2026-12-23-02-nodejs-callback-promise-async.md) |
| 37 | 2026-12-23 | Node.js 3 — HTTP 서버, API 호출, 부하 테스트 | [nodejs-http-server-load-test](FrontEnd/Nodejs/2026-12-23-03-nodejs-http-server-load-test.md) |

### Git · GitHub

| 날짜 | 주제 | 파일 |
|---|---|---|
| 2026-09-14 | Git & GitHub 정리 (PDF) | [git-github-summary](git-github/2026-09-14-git-github-summary.pdf) |

## 파일 작성 규칙

- 파일명: `YYYY-MM-DD-핵심-키워드.md` (영문 소문자, 하이픈 구분)
- 교재 기반 학습은 챕터 번호를 키워드 앞에 붙임 (예: `2026-10-06-ch11-cpu-scheduling.md`)
- 같은 날 여러 파트로 나눈 정리는 순서 번호를 키워드 앞에 붙임 (예: `2026-12-07-01-async-await-basics.md`)
- 새 분야를 시작하면 폴더를 만들고 이 README의 표에 추가
