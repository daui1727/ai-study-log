# FastAPI 회원 관리 v1 — MySQL · bcrypt · Jinja2

> **학습일** 2026-12-01
> **키워드** `FastAPI` `PyMySQL` `SQL 직접 작성` `bcrypt` `Pydantic` `REST API` `Jinja2` `PRG 패턴`

## 1. 학습 목표

ORM(SQLAlchemy) 없이 **SQL을 직접 작성**하면서 회원가입 / 조회 / 비밀번호 수정 / 탈퇴 기능을 FastAPI로 구현한다.
같은 업무 로직을 **JSON API(Postman)** 와 **HTML 화면(브라우저)** 두 가지 방식으로 제공하는 구조를 익힌다.

## 2. 기술 스택

| 구분 | 사용 기술 | 역할 |
| --- | --- | --- |
| 웹 프레임워크 | `fastapi`, `uvicorn` | API·화면 라우팅 / 실행 서버 |
| DB | MySQL 8, `pymysql`, `cryptography` | DB 연결 드라이버 / MySQL 8 기본 인증(caching_sha2_password) 지원 |
| 보안 | `bcrypt` | 비밀번호 단방향 해시 |
| 검증 | `pydantic` | 요청 데이터 검증, 응답 형식 지정 |
| 화면 | `jinja2`, `python-multipart` | HTML 템플릿 / `<form>` 데이터 처리 |

## 3. 구현 기능

### JSON API (`/api/users`)

| 기능 | 메서드 | 주소 | 요청 바디 | 성공 응답 |
| --- | --- | --- | --- | --- |
| 회원가입 | POST | `/api/users` | `UserCreate` | 201 + `UserOut` |
| 목록 조회 | GET | `/api/users` | — | 200 + `List[UserOut]` |
| 상세 조회 | GET | `/api/users/{user_id}` | — | 200 + `UserOut` (없으면 404) |
| 비밀번호 수정 | PUT | `/api/users/{user_id}/password` | `PasswordUpdate` | 200 + message |
| 회원 탈퇴 | DELETE | `/api/users/{user_id}` | `UserDelete` | 200 + message |

### HTML 화면

| 화면 | 메서드 | 주소 |
| --- | --- | --- |
| 회원 목록 | GET | `/` |
| 회원가입 폼 / 처리 | GET / POST | `/signup` |
| 회원 상세 | GET | `/users/{user_id}` |
| 비밀번호 수정 | POST | `/users/{user_id}/password` |
| 회원 탈퇴 | POST | `/users/{user_id}/delete` |

## 4. 전체 구조

```
[Postman]  → JSON API  ─┐
                        ├→ 업무 로직 → DB 함수(SQL) → MySQL
[브라우저] → HTML 화면 ─┘      │              │
                            bcrypt      접속 정보 / 테이블 생성
            Pydantic 모델 = 입력 검증 + 응답 형식
```

- **아래 계층부터 위로** 구현했다: DB 접속 → 테이블 → 해시 → 모델 → SQL 함수 → 업무 로직 → API → 화면
- API와 HTML 화면이 **같은 업무 로직을 공유**하므로, 규칙(중복 가입, 본인 확인 등)은 한 번만 작성하면 된다.

## 5. 단계별 핵심 정리

### 5-1. DB 접속과 테이블 생성

```python
DB_CONFIG = {
    "host": "127.0.0.1",
    "port": 3306,                               # 문자열 X, 숫자로
    "user": "root",
    "password": "********",
    "database": "fastapi_db1",
    "charset": "utf8mb4",                       # 한글 + 이모지 저장
    "cursorclass": pymysql.cursors.DictCursor,  # 결과를 dict로 → row["password"]
}

def get_connection():
    return pymysql.connect(**DB_CONFIG)         # ** : 딕셔너리를 키=값 인자로 언패킹
```

```sql
CREATE TABLE IF NOT EXISTS user (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    name       VARCHAR(50)  NOT NULL,
    phone      VARCHAR(13)  NOT NULL UNIQUE,     -- 010-1234-5678 = 13자, 중복 가입 방지
    password   VARCHAR(255) NOT NULL,            -- bcrypt 해시(60자), 여유 있게
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

- **DB에 두 번 접속하는 이유** : DB가 아직 없으면 `database=...`로 접속할 수 없다.
  `database` 키를 뺀 설정으로 먼저 접속해 DB를 만들고, 그다음 `get_connection()`으로 테이블을 만든다.
  ```python
  config = {k: v for k, v in DB_CONFIG.items() if k != "database"}  # 키 하나 제외
  ```
- `IF NOT EXISTS` 덕분에 서버를 여러 번 재시작해도 에러가 나지 않는다.
- `lifespan` : `yield` 앞 코드는 **서버 시작 시 1번** 실행된다 → 여기서 `init_db()` 호출.
- MySQL의 `utf8`은 3바이트까지만 지원하므로 이모지까지 저장하려면 `utf8mb4`를 써야 한다.

### 5-2. 비밀번호 해시 (bcrypt)

```python
def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode("utf-8"), bcrypt.gensalt()).decode("utf-8")

def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode("utf-8"), hashed.encode("utf-8"))
```

- **암호화 vs 해시** : 암호화는 복호화가 가능하지만 해시는 되돌릴 수 없다(단방향). 비밀번호는 해시로 저장한다.
- **솔트(salt)** : `gensalt()`가 매번 랜덤 값을 섞기 때문에 같은 비밀번호도 해시 결과가 매번 다르다.
  → 그래서 `==`로 비교하지 않고 `checkpw()`로 비교한다(해시 문자열 안에 솔트가 포함되어 있음).
- bcrypt는 `bytes`를 다루므로 `encode()` / `decode()` 변환이 필요하다.
- 저장 형태 : `$2b$12$...` (60자) — `2b`는 알고리즘, `12`는 반복 비용

### 5-3. Pydantic 모델 — 용도별로 분리

```python
PHONE_PATTERN = r"^010-\d{4}-\d{4}$"

class UserCreate(BaseModel):          # 가입 요청
    name: str = Field(..., min_length=1, max_length=50)
    phone: str = Field(..., pattern=PHONE_PATTERN)
    password: str = Field(..., min_length=8, max_length=20)

class UserOut(BaseModel):             # 응답 — password 필드 없음
    id: int
    name: str
    phone: str
    created_at: datetime

class PasswordUpdate(BaseModel):      # 비밀번호 수정 요청
    current_password: str
    new_password: str = Field(..., min_length=8, max_length=20)

class UserDelete(BaseModel):          # 탈퇴 요청 (본인 확인용)
    password: str
```

- 같은 회원 데이터라도 **가입 / 응답 / 수정 / 탈퇴** 용도별로 모델을 나눈다.
- `response_model=UserOut` 으로 지정하면 모델에 없는 필드는 응답에서 빠진다
  → 비밀번호가 실수로 응답에 노출되는 것을 **구조적으로** 막는다.
- `Field(...)`의 `...`은 필수 값이라는 뜻. 검증 실패 시 FastAPI가 자동으로 **422** 응답.
- 모델 객체를 직접 생성할 때(`UserCreate(name=...)`)도 검증이 실행되고, 실패하면 `ValidationError`가 발생한다 → HTML 화면에서 활용.

### 5-4. DB 함수 — SQL 직접 작성

```python
def db_create_user(name: str, phone: str, hashed_pw: str) -> int:
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(
                "INSERT INTO user (name, phone, password) VALUES (%s, %s, %s)",
                (name, phone, hashed_pw),
            )
            new_id = cur.lastrowid      # 방금 INSERT된 행의 AUTO_INCREMENT id
        conn.commit()                   # INSERT/UPDATE/DELETE는 commit 필수
    return new_id

def db_get_password_hash(user_id: int):
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT password FROM user WHERE id = %s", (user_id,))
            row = cur.fetchone()
        return row["password"] if row else None
```

| 배운 점 | 내용 |
| --- | --- |
| CRUD ↔ SQL | Create=INSERT, Read=SELECT, Update=UPDATE, Delete=DELETE |
| `%s` 플레이스홀더 | 값을 SQL 문자열에 직접 붙이지 않고 따로 전달 → **SQL 인젝션 방지** (`f"... {user_id}"` ❌) |
| 튜플 쉼표 | 값이 1개면 `(user_id,)` — `(user_id)`는 튜플이 아니라 그냥 값 |
| `commit()` | 빼먹으면 에러 없이 "저장만 안 되는" 가장 흔한 실수. SELECT는 불필요 |
| `fetchone()` / `fetchall()` | dict 1개 또는 `None` / dict 리스트 |
| 필요한 컬럼만 조회 | 목록·상세 조회에서는 password를 SELECT하지 않고, 해시는 `db_get_password_hash()`로만 꺼낸다 |

### 5-5. 업무 로직 — 규칙과 예외 처리

```python
def signup(data: UserCreate) -> int:
    try:
        return db_create_user(data.name, data.phone, hash_password(data.password))
    except pymysql.err.IntegrityError:          # phone UNIQUE 위반
        raise HTTPException(status_code=409, detail="이미 가입된 휴대폰 번호입니다.")

def check_password(user_id: int, password: str) -> None:
    hashed = db_get_password_hash(user_id)
    if hashed is None:
        raise HTTPException(status_code=404, detail="회원을 찾을 수 없습니다.")
    if not verify_password(password, hashed):
        raise HTTPException(status_code=401, detail="비밀번호가 일치하지 않습니다.")

def change_password(user_id: int, current_pw: str, new_pw: str) -> None:
    check_password(user_id, current_pw)          # ① 본인 확인 먼저
    if current_pw == new_pw:
        raise HTTPException(status_code=400, detail="새 비밀번호가 현재 비밀번호와 같습니다.")
    db_update_password(user_id, hash_password(new_pw))   # ② DB 변경은 마지막에

def withdraw(user_id: int, password: str) -> None:
    check_password(user_id, password)
    db_delete_user(user_id)
```

| 상황 | 상태 코드 | 메시지 |
| --- | --- | --- |
| 중복 휴대폰 번호 | 409 Conflict | 이미 가입된 휴대폰 번호입니다. |
| 회원 없음 | 404 Not Found | 회원을 찾을 수 없습니다. |
| 비밀번호 불일치 | 401 Unauthorized | 비밀번호가 일치하지 않습니다. |
| 새 비번 = 현재 비번 | 400 Bad Request | 새 비밀번호가 현재 비밀번호와 같습니다. |

- **계층 분리** : DB 함수는 SQL만, 업무 로직은 규칙만 담당한다.
- **DB 제약조건 활용** : 미리 SELECT로 중복을 확인하지 않고, `UNIQUE` 위반(`IntegrityError`)을 잡아 409로 변환했다.
- **재사용** : `check_password()` 하나를 비밀번호 변경과 탈퇴에서 함께 쓴다.

### 5-6. JSON API — REST 설계

```python
@app.post("/api/users", response_model=UserOut, status_code=201)
def api_signup(user: UserCreate):
    new_id = signup(user)
    return db_get_user(new_id)

@app.delete("/api/users/{user_id}")
def api_withdraw(user_id: int, body: UserDelete):
    withdraw(user_id, body.password)
    return {"message": "회원 탈퇴가 완료되었습니다."}
```

- **REST** : 자원(`/api/users`)은 주소로, 행위는 HTTP 메서드(GET/POST/PUT/DELETE)로 표현한다.
- 경로 매개변수 `{user_id}`에 `int` 타입 힌트 → 자동 변환, 숫자가 아니면 422.
- 매개변수 타입이 Pydantic 모델이면 JSON 바디로 받는다.
- 생성 성공은 `201 Created`.
- DB가 돌려준 dict를 그대로 반환해도 `response_model`이 `UserOut` 형식으로 변환해 준다.

### 5-7. HTML 화면 — Form, Jinja2, PRG 패턴

```python
@app.post("/users/{user_id}/password")
def page_change_password(request: Request, user_id: int,
                         current_password: str = Form(...), new_password: str = Form(...)):
    try:
        body = PasswordUpdate(current_password=current_password, new_password=new_password)
        change_password(user_id, body.current_password, body.new_password)
    except ValidationError as e:                       # 입력값 형식 오류
        return render_detail(request, user_id, error=validation_message(e), status_code=400)
    except HTTPException as e:                         # 업무 로직 오류
        if e.status_code == 404:
            raise                                      # 회원이 없으면 화면을 그릴 수 없음
        return render_detail(request, user_id, error=e.detail, status_code=e.status_code)
    return RedirectResponse(f"/users/{user_id}?msg=password", status_code=303)
```

- **HTML `<form>`은 GET/POST만 가능** → PUT/DELETE 대신 `POST /users/{id}/password`, `POST /users/{id}/delete` 처럼 별도 주소를 사용한다.
- **`Form(...)`** : `<input name="phone">`의 `name` 속성 = 함수 매개변수 이름.
- **`TemplateResponse(request, "파일.html", {...})`** : 딕셔너리의 키가 템플릿 변수가 된다.
- **PRG 패턴 (Post → Redirect → Get)** : 처리 성공 후 `303 See Other`로 리다이렉트 → 새로고침(F5)해도 POST가 다시 전송되지 않는다.
- **메시지 전달** : `/?msg=signup` 쿼리 스트링 → `MESSAGES.get(msg, "")`로 한글 메시지 변환.
- **에러 시 입력값 유지** : `form = {"name": name, "phone": phone}`를 다시 넘긴다(비밀번호는 보안상 제외).
- **공통 함수** `render_detail()` : 상세 조회 / 수정 실패 / 탈퇴 실패 화면이 함께 재사용.

## 6. JSON API vs HTML 화면 비교

| 구분 | JSON API | HTML 화면 |
| --- | --- | --- |
| 입력 | JSON 바디 (Pydantic 자동 검증) | Form 데이터 → 모델 직접 생성 |
| 검증 실패 | FastAPI가 자동으로 422 | `ValidationError`를 잡아서 화면에 400 |
| 업무 에러 | `HTTPException` → JSON 응답 | `HTTPException`을 잡아서 화면에 표시 |
| 성공 응답 | JSON (201 / 200) | 303 Redirect (PRG) |
| 수정 / 삭제 | PUT / DELETE | POST + 별도 주소 |
| 공통 | **같은 업무 로직 함수를 함께 사용** | |

## 7. 테스트 시나리오

### Postman (API)

- [x] 가입 → 201, 응답에 `password` 없음
- [x] 같은 번호로 재가입 → 409
- [x] 전화번호 `01012345678` → 422 (Pydantic 패턴 검증)
- [x] 목록·상세 조회 200 / 없는 id(999) → 404
- [x] 비밀번호 수정 : 틀린 비번 401 / 같은 비번 400 / 짧은 비번 422 / 성공 200
- [x] 탈퇴 200 → 다시 탈퇴 404
- [x] `SELECT * FROM user;` → password가 `$2b$12$...` 해시(60자)로 저장됨
- [x] `/api/users/1 OR 1=1` → int 변환 실패 422 (인젝션 차단)

### 브라우저 (HTML)

- [x] 가입 → 목록 이동 + "회원가입이 완료되었습니다."
- [x] 잘못된 번호 / 짧은 비번 → 에러 메시지 + 이름·번호 입력값 유지
- [x] 상세 → 비밀번호 변경(틀림 / 짧음 / 성공)
- [x] 탈퇴(틀린 비번 → 에러, 맞는 비번 → 목록 + 완료 메시지)
- [x] 가입 직후 F5 → 중복 전송되지 않음 (PRG 확인)

> DELETE 요청도 Postman에서 Body → raw → JSON으로 바디를 보내야 한다.

## 8. 새로 알게 된 점 · 막혔던 부분

- **AUTO_INCREMENT 번호 건너뜀** : 중복 가입(409)이 실패해도 번호는 소비된다. 다음 회원 id가 1 → 3이 될 수 있다.
  → id는 "순번"이 아니라 "고유 식별자"로 봐야 한다.
- **422 vs 400** : 같은 검증 실패라도 API는 FastAPI 기본값 422, HTML은 직접 처리해서 400을 돌려준다.
- **`with pymysql.connect() as conn`은 자동 commit을 하지 않는다** : 블록이 끝나면 연결을 닫을 뿐이므로 `commit()`은 직접 호출해야 한다.
- **bcrypt 72바이트 제한** : bcrypt 5.0부터 72바이트를 넘는 비밀번호는 `ValueError`가 발생한다.
  20자 제한이라 한글(3바이트 × 20 = 60)은 괜찮지만, 이모지 20자(4바이트 × 20 = 80)는 500 에러가 난다.
  → 글자 수가 아니라 **바이트 수** 검증이 필요할 수 있다.
- **`HTTPException`의 `detail`에 문자열 연결 실수** : 상세 조회 API를 아래처럼 작성했다가 코드 점검에서 발견했다.
  `{user_id}`는 문자열이 아니라 **set** 이라서 `set + str` → `TypeError`가 나고, 없는 회원을 조회하면 404 대신 500 에러가 된다.
  ```python
  # ❌ 잘못된 코드
  raise HTTPException(status_code=404, detail={user_id} + "회원을 찾을 수 없습니다.")
  # ✅ f-string 사용
  raise HTTPException(status_code=404, detail=f"{user_id}번 회원을 찾을 수 없습니다.")
  ```

## 9. 개선할 점 (다음 단계)

- DB 비밀번호를 코드에 직접 쓰지 않고 **환경 변수(`.env`)** 로 분리하기
- `main.py` 한 파일에 몰린 코드를 계층별(DB / 로직 / 라우터) 파일로 나누기
- 비밀번호 바이트 길이 검증 추가 (bcrypt 72바이트 제한 대응)
- 로그인·세션 등 인증 기능 추가
