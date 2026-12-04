# FastAPI + SQLAlchemy ORM 기초 — SQL 대신 객체로 DB 다루기

> **학습일** 2026-12-02
> **키워드** `ORM` `SQLAlchemy` `create_engine` `declarative_base` `create_all` `Session` `sessionmaker` `flush / commit / refresh` `from_attributes`
> **이전 글** [회원 관리 v2 — 실무형 프로젝트 구조로 나누기](2026-12-01-member-management-v2.md)

## 1. 학습 목표

- ORM이 무엇이고, SQL을 직접 쓰는 방식(PyMySQL)과 무엇이 다른지 설명할 수 있다.
- SQLAlchemy로 모델(테이블)을 정의하고 `create_all`로 테이블을 만들 수 있다.
- 세션(Session)의 역할과 `add` → `commit` → `refresh` 흐름을 이해한다.
- `Depends(get_db)` 방식과 `sessionmaker` 방식의 차이를 설명할 수 있다.

## 2. 실습 구성

| 실습 | 내용 | 핵심 |
| --- | --- | --- |
| 01 | 모델 정의 + `create_all` | `create_engine`, `declarative_base`, `Column` |
| 01-2 | 다양한 Column 옵션 모델 | `nullable`, `default`, `ForeignKey`, `comment` |
| 02 | 데이터 입력 ① `Depends` + `get_db` | `Session(bind=engine)`, `yield` |
| 03 | 데이터 입력 ② `sessionmaker` 직접 사용 | 세션 공장, `autoflush` 실험 |
| 04 | 입력 + 조회 (실무 표준 형태) | `sessionmaker` + `get_db`, `rollback`, `query` |
| 05 | 종합 과제 — 상품(Product) 관리 | 진행 중 |

사용 버전 : SQLAlchemy 2.0, FastAPI 0.162, PyMySQL, MySQL 8

## 3. ORM이란?

**ORM(Object-Relational Mapping)** : SQL 대신 **파이썬 클래스와 객체**로 데이터베이스를 다루는 기법

| DB 개념 | ORM(파이썬) |
| --- | --- |
| 테이블 | 클래스 (모델) |
| 컬럼 | 클래스 속성 (`Column`) |
| 행(레코드) | 클래스의 인스턴스(객체) |

```python
# PyMySQL — SQL을 직접 작성 (회원 관리 v1·v2에서 사용한 방식)
cur.execute("INSERT INTO users (username, email) VALUES (%s, %s)", ("kim", "kim@x.com"))
conn.commit()

# SQLAlchemy ORM — 객체로 작성
db.add(User(username="kim", email="kim@x.com"))
db.commit()
```

- **장점** : 코드 가독성·유지보수성 향상. DB 종류(MySQL, PostgreSQL, SQLite)가 바뀌어도 코드 대부분을 그대로 쓸 수 있다.
- **단점** : 내부에서 어떤 SQL이 실행되는지 모르고 쓰기 쉽다. → **SQL 기초는 반드시 알고 있어야 한다.**

## 4. 핵심 정리

### 4-1. DB 연결 — `create_engine`

```python
from sqlalchemy import create_engine

DATABASE_URL = "mysql+pymysql://root:********@localhost:3306/fastapi_db"
engine = create_engine(DATABASE_URL)
```

```
mysql+pymysql :// root : 비밀번호 @ localhost : 3306 / fastapi_db
└DB┘ └드라이버┘   └계정┘ └─비번─┘  └─호스트─┘ └포트┘ └─DB 이름─┘
```

- `engine` : DB와 실제로 연결을 맺고 SQL을 보내는 "연결 관리자"
- 이 줄에서 바로 접속하지 않는다(Lazy). 처음 SQL을 실행할 때(`create_all` 등) 접속한다.
- `create_engine(URL, echo=True)`로 만들면 실행되는 SQL이 터미널에 출력되어 공부할 때 유용하다.
- 비밀번호에 `@`, `:`, `/` 같은 특수문자가 있으면 URL이 깨진다 → `urllib.parse.quote_plus()`로 변환
- SQLAlchemy는 **테이블은 만들어 주지만 데이터베이스는 만들어 주지 않는다.** `CREATE DATABASE`는 MySQL에서 먼저 실행한다.

### 4-2. 모델 정의 — `declarative_base` + `Column`

```python
from sqlalchemy import Column, Integer, String
from sqlalchemy.orm import declarative_base

Base = declarative_base()        # 모든 모델의 부모 클래스

class User(Base):
    __tablename__ = "users"      # 실제 테이블 이름 (빠뜨리면 InvalidRequestError)
    id = Column(Integer, primary_key=True, index=True)
    username = Column(String(50), unique=True, index=True)
    email = Column(String(120))
```

- `Base`를 상속한 클래스는 `Base.metadata`에 테이블 정보로 자동 등록된다.
- **MySQL에서는 `String`에 길이가 필수**다. `Column(String)`만 쓰면 `CompileError: VARCHAR requires a length`.
- `Integer` 기본 키는 `autoincrement`를 쓰지 않아도 `AUTO_INCREMENT`가 붙는다.

**자주 쓴 Column 옵션**

| 옵션 | 예 | 생성되는 MySQL |
| --- | --- | --- |
| `primary_key=True` | `Column(Integer, primary_key=True)` | `PRIMARY KEY` (+ `AUTO_INCREMENT`) |
| `unique=True` | `Column(String(120), unique=True)` | `UNIQUE` |
| `index=True` | `Column(String(50), index=True)` | `KEY ix_테이블_컬럼` |
| `nullable=False` | `Column(String(50), nullable=False)` | `NOT NULL` |
| `default=값` | `Column(Boolean, default=True)` | (파이썬이 INSERT 시 값을 채움) |
| `ForeignKey("테이블.컬럼")` | `Column(Integer, ForeignKey("parents.id"))` | `FOREIGN KEY` |
| `comment="..."` | `Column(Integer, comment="기본 키")` | `COMMENT '...'` |

**`default=datetime.now` vs `default=datetime.now()`**

```python
created_at = Column(DateTime, default=datetime.now)     # ✅ 함수 자체 → INSERT할 때마다 실행
created_at = Column(DateTime, default=datetime.now())   # ❌ 서버 시작 시각으로 고정됨
```

실습 01-2에서 `username`, `email`만 넣고 저장했더니 `is_active=True`, `created_at=현재 시각`, `parent_id=None`이 자동으로 채워진 것을 확인했다.

### 4-3. 테이블 생성 — `create_all`

```python
Base.metadata.create_all(bind=engine)
```

| 상황 | 동작 |
| --- | --- |
| 테이블이 없을 때 | 새로 생성 |
| 테이블이 이미 있을 때 | **아무것도 안 함** (에러 없음) → 서버를 재시작해도 안전 |
| 모델에 컬럼을 추가했을 때 | ⚠️ **반영 안 됨** — 기존 테이블을 비교·수정(ALTER)하지 않는다 |

컬럼을 추가하려면 ① `ALTER TABLE ... ADD COLUMN` 직접 실행, ② 테이블 DROP 후 재생성(데이터 삭제됨), ③ **Alembic** 같은 마이그레이션 도구 사용 중 하나를 쓴다.

실제로 만들어진 테이블 : `unique=True, index=True`를 함께 쓰면 `ix_users_username`이라는 **UNIQUE 인덱스 하나**로 만들어진다.

```sql
CREATE TABLE `users` (
  `id` int NOT NULL AUTO_INCREMENT,
  `username` varchar(50) DEFAULT NULL,
  `email` varchar(120) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `ix_users_username` (`username`),
  KEY `ix_users_id` (`id`)
)
```

### 4-4. 세션(Session) — DB 작업 바구니

```
db.add(객체)      → 바구니에 담기 (아직 DB에 없음)
db.commit()       → 바구니 내용을 DB에 확정 저장
db.refresh(객체)  → DB에서 최신 값(자동 생성된 id 등)을 다시 읽어오기
db.close()        → 세션 종료 (연결 반납)
```

```python
@app.post("/users/")
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    new_user = User(username=user.username, email=user.email)   # ① 객체(행) 생성
    db.add(new_user)                                            # ② 세션에 추가
    db.commit()                                                 # ③ DB에 확정 저장
    db.refresh(new_user)                                        # ④ DB가 만든 id 다시 읽기
    return {"id": new_user.id, "username": new_user.username, "email": new_user.email}
```

- `User`(SQLAlchemy 모델, DB 테이블)와 `UserCreate`(Pydantic 모델, 요청 데이터)는 **다른 역할**이다.

### 4-5. 세션을 관리하는 세 가지 방식

```python
# ① 실습 02 — Depends + get_db
def get_db():
    db = Session(bind=engine)
    try:
        yield db
    finally:
        db.close()          # 에러가 나도 반드시 닫힘

# ② 실습 03 — sessionmaker로 만든 세션을 함수 안에서 직접 관리
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)   # 세션 공장

@app.post("/users/")
def create_user(user: UserCreate):
    db = SessionLocal()
    ...
    db.commit()             # 여기서 중복 에러가 나면
    db.close()              # ← 이 줄은 실행되지 않는다 (리소스 누수)

# ③ 실습 04 — 실무 표준: 두 방식의 장점을 합침
SessionLocal = sessionmaker(autoflush=False, bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

| 항목 | ① Depends + get_db | ② sessionmaker 직접 |
| --- | --- | --- |
| 세션 관리 | FastAPI가 요청마다 자동 생성·종료 | 함수 안에서 직접 생성·`close()` |
| 재사용성 | `get_db`를 모든 API에서 재사용 | 함수마다 생성·종료 코드 반복 |
| 명시성 | 세션 흐름이 숨겨져 있음 | 생성·종료가 눈에 보임 |
| 에러 시 | `finally`에서 반드시 닫힘 | 에러가 나면 `close()`를 건너뜀 |

- **팩토리(factory)** : 객체를 만들어 주는 함수/객체. `SessionLocal()`을 호출할 때마다 같은 설정의 새 세션이 만들어진다.
- `autocommit` 옵션은 SQLAlchemy 2.0에서 **False만 가능**하다. (True는 `ArgumentError`)

### 4-6. `flush` / `commit` / `refresh`

| 메서드 | 하는 일 | 트랜잭션 |
| --- | --- | --- |
| `flush()` | 변경 사항을 DB로 **보냄** (INSERT/UPDATE SQL 실행) | 아직 열려 있음 → rollback 가능 |
| `commit()` | flush + 트랜잭션 **확정** (영구 저장) | 종료 |
| `refresh(obj)` | DB의 최신 값으로 객체를 **다시 읽음** | — |

`commit()`은 내부에서 `flush()`를 먼저 호출하므로 보통은 flush를 직접 부를 필요가 없다.

**autoflush 실험 (실습 03)** : commit하기 전에 `add`한 객체를 조회해 보면

```python
db.add(User(username="__autoflush_test__", email="test@example.com"))   # commit 안 함
found = db.query(User).filter_by(username="__autoflush_test__").first()
db.rollback()                                                           # 저장하지 않고 취소
```

| 설정 | commit 전 조회 결과 |
| --- | --- |
| `autoflush=True` (기본값) | 찾음 — 쿼리 직전에 자동 flush |
| `autoflush=False` | 못 찾음 (`None`) — flush가 안 됐으므로 |

### 4-7. 조회 + 중복 처리 (실습 04)

```python
from sqlalchemy.exc import IntegrityError

class UserOut(BaseModel):
    model_config = {"from_attributes": True}   # ORM 객체의 속성을 읽어 응답 생성
    id: int
    username: str
    email: str

@app.post("/users/", response_model=UserOut, status_code=201)
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    new_user = User(username=user.username, email=user.email)
    db.add(new_user)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()                          # 실패한 트랜잭션 취소
        raise HTTPException(status_code=409, detail="이미 존재하는 사용자 입니다.")
    db.refresh(new_user)
    return new_user                            # dict로 바꾸지 않고 ORM 객체 그대로 반환

@app.get("/users/", response_model=List[UserOut])
def read_users(skip: int = 0, limit: int = 10, db: Session = Depends(get_db)):
    return db.query(User).order_by(User.id).offset(skip).limit(limit).all()

@app.get("/users/search", response_model=UserOut)       # ⚠️ /{user_id}보다 먼저 선언
def search_user(username: str, db: Session = Depends(get_db)):
    user = db.query(User).filter_by(username=username).first()
    if user is None:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@app.get("/users/{user_id}", response_model=UserOut)
def read_user(user_id: int, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()   # 또는 db.get(User, user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="User not found")
    return user
```

**조회 문법**

| 코드 | 실행되는 SQL (개념) | 결과 |
| --- | --- | --- |
| `db.query(User).all()` | `SELECT * FROM users` | 리스트 |
| `db.query(User).offset(1).limit(10).all()` | `... LIMIT 10 OFFSET 1` | 리스트 |
| `db.query(User).filter(User.id == 1).first()` | `... WHERE id = 1 LIMIT 1` | 객체 또는 `None` |
| `db.query(User).filter_by(username="kim").first()` | `... WHERE username = 'kim' LIMIT 1` | 객체 또는 `None` |
| `db.get(User, 1)` | 기본 키로 1건 조회 | 객체 또는 `None` |

- **`from_attributes=True`** : Pydantic은 기본적으로 dict만 읽는다. 이 설정이 있어야 `user.id`처럼 **객체의 속성**을 읽어 응답을 만들 수 있다. (없으면 ORM 객체를 반환할 때 500)
- **라우트 선언 순서** : `/users/search`를 `/users/{user_id}` 아래에 두면 `"search"`를 `user_id(int)`로 해석해서 422가 난다.
- SQLAlchemy 2.0 스타일인 `db.scalars(select(User)).all()`도 같은 결과를 낸다.

## 5. PyMySQL(회원 관리 v2)과 비교

| 항목 | PyMySQL (v2) | SQLAlchemy ORM |
| --- | --- | --- |
| 연결 단위 | `pymysql.connect()` → `conn` | `engine` + `Session` |
| 의존성 | `get_db`가 `conn`을 `yield` | `get_db`가 `db`(세션)를 `yield` — **같은 패턴** |
| 테이블 생성 | `CREATE TABLE IF NOT EXISTS` SQL 직접 작성 | 클래스 정의 + `create_all` |
| 데이터 입력 | `cur.execute("INSERT ... %s", (...))` | `db.add(User(...))` |
| 조회 결과 | `DictCursor` → dict | 모델 객체 → `from_attributes`로 응답 변환 |
| 새 id | `cur.lastrowid` | `db.refresh(obj)` 후 `obj.id` |
| 중복 에러 | `pymysql.err.IntegrityError` | `sqlalchemy.exc.IntegrityError` |
| 공통 | commit은 직접, 실패하면 rollback 후 409 | |

v2에서 배운 `yield` 의존성, `rollback`, 요청당 연결 하나라는 개념이 ORM에서도 그대로 쓰인다는 점이 반가웠다.

## 6. 테스트 결과 (실습 04, 빈 테이블에서 시작)

| 요청 | 응답 |
| --- | --- |
| `POST /users/` `{"username": "newuser", ...}` | `201` `{"id": 1, ...}` |
| 같은 요청 반복 | `409` 중복 에러 |
| `POST /users/` `{"username": "user2", ...}` | `201` `{"id": 3, ...}` |
| `GET /users/` | `200` id 1, 3 두 명 |
| `GET /users/?skip=1&limit=1` | `200` id 3 한 명 |
| `GET /users/search?username=newuser` | `200` 1명 |
| `GET /users/99` | `404` `User not found` |

> `user2`의 id가 2가 아니라 3인 이유 : 중복으로 실패한 INSERT도 AUTO_INCREMENT 번호를 하나 소비한다. (회원 관리 v1에서 본 것과 같은 현상)

## 7. 자주 나는 에러

| 에러 | 원인 | 해결 |
| --- | --- | --- |
| `InvalidRequestError: ... does not have a __table__ or __tablename__` | `__tablename__` 누락 | 항상 선언 |
| `CompileError: VARCHAR requires a length on dialect mysql` | `String` 길이 누락 | `String(50)` |
| `NoReferencedTableError: could not find table 'parents'` | ForeignKey가 가리키는 모델이 없음 | 참조 테이블 모델을 먼저 정의 |
| `IntegrityError: (1062, "Duplicate entry ...")` → 500 | unique 컬럼 중복 | `try/except` + `rollback()` + 409 |
| `OperationalError: (1049, "Unknown database ...")` | DB 미생성 | `CREATE DATABASE` 먼저 실행 |
| `OperationalError: (1045, "Access denied ...")` | 계정/비밀번호 틀림 | `DATABASE_URL` 확인 |
| `OperationalError: (2003, "Can't connect ...")` | MySQL 서버 꺼짐 | MySQL 서비스 시작 |
| `ArgumentError: autocommit=True is no longer supported` | SQLAlchemy 2.0 | `autocommit` 옵션 제거 |
| `MovedIn20Warning: declarative_base() ...` | 옛 import 경로 | `from sqlalchemy.orm import declarative_base` |

## 8. 새로 알게 된 점 · 막혔던 부분

- **`create_all`은 테이블을 "고치지" 않는다** : 모델에 컬럼을 추가하고 서버를 재시작해도 테이블은 그대로다. 운영 중인 DB라면 마이그레이션 도구(Alembic)가 필요한 이유를 알게 됐다.
- **commit을 빼면 에러 없이 저장만 안 된다** : 응답은 정상으로 오는데 `SELECT`로 확인하면 데이터가 없다. PyMySQL 때와 마찬가지로 "에러가 안 난다 ≠ 저장됐다".
- **`Column` 옵션은 타입 다음에 키워드로** : 실습 05에서 아래처럼 잘못 써서, 서버가 시작되기도 전에 모델 정의 단계에서 에러가 났다.
  ```python
  is_sold_out = Column(Boolean = False)            # ❌ TypeError: Additional arguments should be named <dialectname>_<argument>, got 'Boolean'
  is_sold_out = Column(Boolean, default=False)     # ✅ 타입은 첫 번째 인자, 기본값은 default=
  created_at  = Column(DateTime, default=datetime.now)
  ```
- **같은 경로의 라우트를 두 번 정의하면 먼저 등록된 것만 동작한다** : 실습 02에서 `POST /users/` 함수를 두 번 작성했는데, 두 번째 함수는 `db.commit`처럼 **괄호 없이** 써서 실제로는 commit을 호출하지 않는 코드였다.
  FastAPI는 먼저 등록된 라우트로 요청을 보내기 때문에 겉으로는 정상 동작했지만, 순서가 바뀌었다면 "응답은 오는데 저장은 안 되는" 버그가 됐을 것이다. → 중복 코드는 바로 지우고, 메서드는 `()`로 호출했는지 확인하기.

## 9. 다음 단계

- 실습 05 상품(Product) 관리 API 완성 — 입력 / 목록 / 1개 조회 / `like` 부분 검색
- 과제 4 : `stock` 컬럼을 추가했을 때 테이블에 반영되지 않는 이유 정리 + `ALTER TABLE` / Alembic으로 해결해 보기
- SQLAlchemy 2.0 스타일(`select()`, `db.scalars()`)로 조회 코드 바꿔 보기
- 회원 관리 v2의 `crud.py`를 PyMySQL 대신 ORM으로 바꿔 보고 코드량·가독성 비교하기
