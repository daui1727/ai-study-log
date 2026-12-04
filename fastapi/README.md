# FastAPI 학습 기록

FastAPI로 회원 관리 기능을 직접 만들면서, SQL을 직접 작성하는 방식에서 실무형 계층 구조와 SQLAlchemy ORM으로 개선해 나간 과정을 정리합니다.

## 학습 흐름

```
v1  SQL 직접 작성 (PyMySQL) — 한 파일에 기능 구현
 ↓
v2  실무형 프로젝트 구조 — 계층 분리, 환경변수, 의존성 주입
 ↓
ORM SQLAlchemy — SQL 대신 객체로 DB 다루기
```

## 학습 목록

| 날짜 | 주제 | 핵심 키워드 | 문서 |
|---|---|---|---|
| 2026-12-01 | 회원 관리 v1 — MySQL · bcrypt · Jinja2 | PyMySQL, SQL 직접 작성, bcrypt, Pydantic, REST API, PRG 패턴 | [정리 보기](member-management/2026-12-01-member-management-v1.md) |
| 2026-12-01 | 회원 관리 v2 — 실무형 프로젝트 구조로 나누기 | 계층 분리, 환경변수, `Depends`, `APIRouter`, 트랜잭션 | [정리 보기](member-management/2026-12-01-member-management-v2.md) |
| 2026-12-02 | SQLAlchemy ORM 기초 — SQL 대신 객체로 DB 다루기 | `create_engine`, `Session`, `sessionmaker`, `flush` / `commit` / `refresh` | [정리 보기](member-management/2026-12-02-database-orm.md) |

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 웹 프레임워크 | FastAPI, Uvicorn |
| 데이터베이스 | MySQL 8, PyMySQL, SQLAlchemy |
| 검증 · 보안 | Pydantic, bcrypt |
| 화면 | Jinja2, python-multipart |
| 테스트 | Postman, 브라우저 |

## 학습 원칙

- 단순히 코드를 복사하지 않고, 각 코드가 필요한 이유를 내 말로 설명한다.
- 이전 버전과 비교해 무엇이 왜 바뀌었는지 기록한다.
- 실행 결과와 막혔던 부분도 함께 남긴다.
