# FastAPI 회원 관리 v2 — 실무형 프로젝트 구조로 나누기

> **학습일** 2026-12-01
> **키워드** `프로젝트 구조` `계층 분리` `환경변수` `의존성 주입(Depends)` `yield 의존성` `APIRouter` `트랜잭션(rollback)`
> **이전 글** [회원 관리 v1 — MySQL · bcrypt · Jinja2](2026-12-01-member-management-v1.md)

## 1. 학습 목표

v1에서 `main.py` 한 파일로 만든 회원 관리를 **역할별 파일로 나눈다.**
기능(가입·조회·비밀번호 수정·탈퇴), API 주소, 화면은 v1과 똑같다. 바뀌는 것은 **코드의 위치와 연결 방식**이다.

## 2. v1 → v2 무엇이 왜 바뀌었나

| 항목 | v1 | v2 | 바꾼 이유 |
| --- | --- | --- | --- |
| 파일 구성 | `main.py` 한 파일 | 역할별 파일 + `import`로 연결 | 코드가 길어져도 어디를 고칠지 바로 찾을 수 있다 |
| DB 접속 정보 | 코드에 직접 작성 | `config.py` + 환경변수 | 비밀번호가 Git에 올라가지 않게 하려고 |
| DB 연결 | 함수마다 `with get_connection()`으로 열고 닫음 | `Depends(get_db)`로 **요청마다 1개** 받아서 사용 | 연결 관리를 한 곳에 모으고, 한 요청 안에서 같은 연결을 공유 |
| 라우팅 | `@app.get(...)` | `APIRouter` + `@router.get(...)` → `include_router()` | API와 화면 라우트를 파일별로 관리 |
| SQL 함수 | `db_get_user(user_id)` | `crud.get_user(conn, user_id)` | 연결을 밖에서 받아 SQL만 담당 |
| 404 처리 | API·화면에서 각각 `if user is None` | `services.get_user_or_404()` 하나로 재사용 | 같은 코드 반복 제거 |
| 중복 가입 처리 | 409만 반환 | `conn.rollback()` 후 409 | 연결을 공유하므로 실패한 트랜잭션을 정리해야 함 |
| 수정·탈퇴 응답 | dict 반환 | `response_model=MessageOut` | `/docs`에 응답 형식이 문서화됨 |

## 3. 폴더 구조

```
v2/
├── main.py                 ⑨ 앱 생성 + 라우터 등록 (조립만 담당)
├── app/
│   ├── __init__.py         폴더를 패키지로 인식
│   ├── config.py           ① DB 접속 정보 (환경변수)
│   ├── database.py         ② 연결 생성, get_db 의존성, 테이블 생성
│   ├── schemas.py          ③ Pydantic 모델 (+ MessageOut)
│   ├── security.py         ④ bcrypt 해시
│   ├── crud.py             ⑤ SQL 실행만
│   ├── services.py         ⑥ 업무 규칙 (중복·본인 확인·404)
│   └── routers/
│       ├── __init__.py
│       ├── api_users.py    ⑦ JSON API
│       └── pages.py        ⑧ HTML 화면
└── templates/              v1과 동일
```

## 4. 계층과 import 방향

```
main.py ── include_router ──┬─ routers/api_users.py ─┐
   │                        └─ routers/pages.py ─────┤  Depends(get_db) → conn
   └ lifespan: init_db()                             ▼
                                               services.py   (규칙 판단)
                                                 │      └→ security.py (bcrypt)
                                                 ▼
                                               crud.py       (SQL만)
                                                 ▼
                       config.py → database.py → MySQL
              schemas.py : 라우터·services가 함께 사용
```

- import는 **위 → 아래 한 방향**으로만 한다. (crud가 services를 import하는 일은 없다)
- 연결(`conn`)은 라우터에서 받아 **services → crud로 매개변수로 전달**한다.

## 5. 파일별 핵심 정리

### 5-1. `config.py` — 설정을 코드에서 분리

```python
import os

DB_HOST = os.getenv("DB_HOST", "127.0.0.1")
DB_PORT = int(os.getenv("DB_PORT", "3306"))   # 환경변수는 항상 문자열 → int 변환
DB_USER = os.getenv("DB_USER", "root")
DB_PASSWORD = os.getenv("DB_PASSWORD", "********")
DB_NAME = os.getenv("DB_NAME", "fastapi_db")
```

- `os.getenv("이름", "기본값")` : 환경변수가 있으면 그 값, 없으면 기본값을 쓴다.
- PowerShell에서 설정 : `$env:DB_PASSWORD="mypassword"` (그 터미널 창에서만 유효)
- 사용하는 쪽에서는 `from app import config` → `config.DB_HOST`

### 5-2. `database.py` — 연결 / `get_db` 의존성 / 테이블 생성

```python
def get_connection(with_db: bool = True):
    return pymysql.connect(
        host=config.DB_HOST, port=config.DB_PORT, user=config.DB_USER,
        password=config.DB_PASSWORD,
        database=config.DB_NAME if with_db else None,   # DB 생성 전에는 None으로 접속
        charset="utf8mb4", cursorclass=pymysql.cursors.DictCursor,
    )

def get_db():
    conn = get_connection()
    try:
        yield conn          # 연결을 라우터에 넘겨주고 여기서 잠시 멈춤
    finally:
        conn.close()        # 응답이 끝나면(성공이든 에러든) 반드시 닫기
```

- **`with_db` 매개변수** : v1의 `{k: v for ... if k != "database"}` 컴프리헨션을 매개변수 하나로 대체했다.
- **`yield` vs `return`**
  - `yield conn` : 연결을 넘겨주고 멈췄다가, **요청 처리가 끝나면** 이어서 `finally`를 실행한다.
  - `return conn`을 쓰면 `finally`가 **바로** 실행되어 이미 닫힌 연결이 라우터로 넘어간다 → `InterfaceError (0, '')`
- **DB 이름은 `%s`로 넣을 수 없다** : `%s`는 "값" 전용이다. DB·테이블 이름 같은 **식별자**는 f-string으로 넣는다. (코드 안의 설정값이라 외부 입력이 아니므로 안전)
  ```python
  cur.execute(f"CREATE DATABASE IF NOT EXISTS {config.DB_NAME} "
              "DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci")
  ```

### 5-3. `schemas.py` · `security.py` — 그대로 옮기기 + `MessageOut`

```python
class MessageOut(BaseModel):
    message: str
```

- v1의 모델 4개(`UserCreate`, `UserOut`, `PasswordUpdate`, `UserDelete`)와 bcrypt 함수 2개는 그대로 옮겼다.
- 수정·탈퇴 API의 응답도 모델로 정의해서 `/docs`에 응답 형식이 표시되게 했다.
- 보안 함수를 `security.py`에 모아 두면 나중에 JWT 같은 인증 기능도 이 파일에 추가할 수 있다.

### 5-4. `crud.py` — 연결을 매개변수로 받아 SQL만 실행

| v1 | v2 |
| --- | --- |
| `def db_get_user(user_id):` | `def get_user(conn, user_id):` |
| `with get_connection() as conn:` | (삭제 — 연결은 `get_db`가 열고 닫음) |
| `with conn.cursor() as cur:` | `with conn.cursor() as cur:` |

```python
def create_user(conn, name: str, phone: str, hashed_pw: str) -> int:
    with conn.cursor() as cur:
        cur.execute("INSERT INTO user (name, phone, password) VALUES (%s, %s, %s)",
                    (name, phone, hashed_pw))
        new_id = cur.lastrowid
    conn.commit()           # INSERT/UPDATE/DELETE 후 commit은 그대로 필요
    return new_id
```

- 함수 이름에서 `db_`를 뺐다. 사용할 때 `crud.get_user(...)`처럼 파일 이름이 앞에 붙기 때문이다.
- crud 안에서 연결을 **닫으면 안 된다.** 같은 요청의 다음 작업에서 그 연결을 계속 쓴다.

### 5-5. `services.py` — 업무 규칙 + `rollback` + `get_user_or_404`

```python
def signup(conn, data: UserCreate) -> int:
    try:
        return crud.create_user(conn, data.name, data.phone, hash_password(data.password))
    except pymysql.err.IntegrityError:          # phone UNIQUE 위반 = 중복 가입
        conn.rollback()                          # 실패한 트랜잭션 정리
        raise HTTPException(status_code=409, detail="이미 가입된 휴대폰 번호입니다.")

def get_user_or_404(conn, user_id: int) -> dict:
    user = crud.get_user(conn, user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="회원을 찾을 수 없습니다.")
    return user
```

- **역할 분리** : crud는 "SQL만", services는 "규칙 판단(중복, 본인 확인, 404)"만 담당한다.
- **`get_user_or_404`** : "조회 → 없으면 404"가 API 상세와 HTML 상세에서 반복되어 함수 하나로 묶었다.
- `check_password`, `change_password`, `withdraw`는 첫 매개변수로 `conn`을 받아 crud에 넘기는 것만 바뀌었다.

### 5-6. `routers/api_users.py` — `APIRouter` + `Depends`

```python
router = APIRouter(prefix="/api/users", tags=["회원 API"])

@router.post("", response_model=UserOut, status_code=201, summary="회원가입")
def api_signup(user: UserCreate, conn=Depends(get_db)):
    new_id = services.signup(conn, user)
    return crud.get_user(conn, new_id)

@router.get("/{user_id}", response_model=UserOut, summary="회원 상세")
def api_get_user(user_id: int, conn=Depends(get_db)):
    return services.get_user_or_404(conn, user_id)

@router.delete("/{user_id}", response_model=MessageOut, summary="회원 탈퇴")
def api_withdraw(user_id: int, body: UserDelete, conn=Depends(get_db)):
    services.withdraw(conn, user_id, body.password)
    return {"message": "회원 탈퇴가 완료되었습니다."}
```

- **`APIRouter`** : 라우트를 파일별로 나누는 "작은 app"
  - `prefix="/api/users"` : 모든 경로 앞에 자동으로 붙는다 → `@router.get("")` = `GET /api/users`
  - `tags` : `/docs`에서 그룹으로 묶어 표시, `summary` : `/docs`에 한글 제목 표시
- **의존성 주입(DI)** : 함수가 필요한 것(연결)을 직접 만들지 않고 **밖에서 받아 쓰는** 방식.
  `conn=Depends(get_db)`라고 쓰면 FastAPI가 요청마다 `get_db()`를 실행해 연결을 넣어 주고, 응답 후 닫아 준다.

### 5-7. `routers/pages.py` — HTML 화면

```python
router = APIRouter(include_in_schema=False)     # 화면 경로는 /docs에서 숨김

def render_detail(request: Request, conn, user_id: int, msg: str = "", error: str = "", status_code: int = 200):
    user = services.get_user_or_404(conn, user_id)
    return templates.TemplateResponse(
        request, "detail.html", {"user": user, "msg": msg, "error": error}, status_code=status_code
    )
```

- v1의 화면 함수 7개를 옮기면서 `@app` → `@router`, 매개변수 끝에 `conn=Depends(get_db)`를 추가했다.
- DB를 쓰지 않는 `page_signup_form`(가입 폼 화면)에는 `conn`을 넣지 않았다.
- Form 처리, PRG(303 리다이렉트), `ValidationError` / `HTTPException` 처리 방식은 v1과 같다.

### 5-8. `main.py` — 조립만 담당

```python
from app.database import init_db
from app.routers import api_users, pages

@asynccontextmanager
async def lifespan(app: FastAPI):
    init_db()
    yield

app = FastAPI(title="회원 관리 v2", lifespan=lifespan)
app.include_router(api_users.router)
app.include_router(pages.router)
```

- v1에서 400줄 넘던 `main.py`가 앱 생성과 라우터 등록만 하는 짧은 파일이 되었다.
- `uvicorn main:app`의 `app`은 `app/` **폴더가 아니라** `main.py` 안의 `app = FastAPI()` **변수**다.

## 6. 요청 하나가 처리되는 흐름 (회원 탈퇴 예시)

```
DELETE /api/users/3  {"password": "..."}
 1. FastAPI가 get_db() 실행 → 연결 생성 → yield로 conn 전달
 2. api_withdraw(user_id=3, body, conn)
 3. services.withdraw(conn, 3, password)
      → check_password : crud.get_password_hash(conn, 3) + bcrypt 비교 (실패 시 404/401)
      → crud.delete_user(conn, 3) → commit
 4. {"message": "회원 탈퇴가 완료되었습니다."} 응답 (MessageOut 형식)
 5. get_db의 finally 실행 → conn.close()
```

한 요청이 처음부터 끝까지 **연결 1개**를 공유하고, 에러가 나도 5번이 실행되어 연결이 남지 않는다.

## 7. 테스트 결과

| 시나리오 | 결과 |
| --- | --- |
| 환경변수 `DB_NAME` 반영, `DB_PORT` int 변환 | ✅ |
| `with_db=False` 접속 → DB 생성 → 테이블 생성 | ✅ |
| `python -c "from app.database import init_db; init_db()"` 단독 실행 | ✅ |
| API : 가입 201·409·422 / 상세 200·404 / 비번 수정 401·400·200 / 탈퇴 401·200·404 | ✅ v1과 동일 |
| HTML : 303 리다이렉트, 에러 메시지, 입력값 유지 | ✅ v1과 동일 |
| 에러를 포함한 요청 24회 후 **열린 연결 26 = 닫힌 연결 26** (`get_db`의 `finally` 동작) | ✅ |
| `/docs` : `/api/users` 경로만 표시, 한글 summary·tags 표시, 화면 경로 숨김 | ✅ |
| `pages.py`가 미완성이어도 서버 실행·API 동작 | ✅ |

## 8. 새로 알게 된 점 · 막혔던 부분

- **commit 누락이 v2에서는 숨어 버린다**
  v1에서는 commit을 빼면 다른 연결로 조회해서 데이터가 없으니 `ResponseValidationError`(500)가 났다.
  v2는 **같은 연결로** 다시 조회하기 때문에 201 정상 응답이 나온다. 하지만 연결이 닫히면서 롤백되어 다음 요청에서 조회하면 404.
  → "에러가 안 난다 ≠ 저장됐다." DB에서 직접 확인하는 습관이 필요하다.
- **rollback이 필요한 이유**
  MySQL은 실패한 INSERT 한 문장만 취소하고 트랜잭션은 계속 열어 둔다. rollback 없이 나중에 commit하면 **그 앞에서 한 작업까지 같이 저장**된다.
  지금 `signup`은 앞선 작업이 없어서 당장 문제는 없지만, 연결을 공유하는 구조에서는 습관으로 넣는다.
- **요청당 연결 수** : v1 회원가입 API는 연결을 2번 열었다(INSERT 1번 + 조회 1번). v2는 요청당 1번이다.
- **`%s` vs f-string** : 값은 `%s`, DB·테이블 이름(식별자)은 `%s`로 넣을 수 없어 f-string을 쓴다.
- **`Depends(get_db)` vs `Depends(get_db())`** : 괄호를 붙이면 함수가 아니라 실행 결과(제너레이터)가 넘어가서 서버 시작 시
  `TypeError: <generator object get_db ...> is not a callable object`가 난다. → 함수 **자체**를 넘겨야 한다.
- **`@router.get("/")`의 함정** : prefix와 합쳐져 주소가 `/api/users/`(끝 슬래시)가 되고, `/api/users` 요청은 307 리다이렉트된다. → 빈 문자열 `""`로 작성한다.
- **prefix 중복** : prefix를 붙였는데 경로에도 `/api/users`를 또 쓰면 `/api/users/api/users`가 된다.
- **`ModuleNotFoundError: No module named 'app'`** : v2 폴더가 아닌 곳에서 uvicorn을 실행하면 난다. `from app...` import와 `templates/` 경로 모두 v2 폴더 기준이다.

## 9. v1에서 적었던 개선할 점, v2에서 얼마나 해결했나

| v1 노트의 개선할 점 | v2 | 비고 |
| --- | --- | --- |
| DB 비밀번호를 환경변수로 분리 | ✅ `config.py` + `os.getenv` | 기본값에 실제 비밀번호를 쓰면 결국 코드에 남는다 → `.env` 파일 도입 필요 |
| `main.py`를 계층별 파일로 나누기 | ✅ config / database / crud / services / routers | |
| 비밀번호 바이트 길이 검증 (bcrypt 72바이트) | ⬜ | 아직 글자 수(8~20자)만 검사 |
| 로그인·인증 기능 | ⬜ | `security.py`에 JWT 추가 예정 |

**다음 단계** : SQL을 직접 쓰는 대신 ORM(SQLAlchemy)으로 DB를 다뤄 보고, v2 구조와 비교하기
