# FastAPI와 쓰레드 — def vs async def 직접 측정하기

> **학습일** 2026-12-08 (과제)
> **키워드** `def 엔드포인트` `async def 엔드포인트` `AnyIO 워커 쓰레드` `이벤트 루프` `MainThread` `블로킹` `await asyncio.sleep` `httpx`
> **이전 글** [Queue — 생산자 · 소비자 패턴](2026-12-08-06-queue-producer-consumer.md)
> **다음 글** [종합 과제 — 한정 수량 주문 처리](2026-12-08-08-limited-stock-order-system.md)

## 1. 학습 목표

- 같은 "1초 대기"를 `def` / `async def + time.sleep` / `async def + await`로 만들고, 동시 요청 처리 시간을 **직접 측정**한다.
- 각 엔드포인트가 **어느 쓰레드에서** 실행되는지 확인한다.
- `async def` 안에서 블로킹 코드를 쓰면 왜 서버 전체가 막히는지 설명할 수 있다.

## 2. 실습 구성

```
07_fastapi_threadpool/
├── main.py      ← 엔드포인트 3개 (직접 작성)
└── client.py    ← 각 주소에 요청 5개를 "동시에" 보내고 시간·쓰레드 출력 (제공)
```

| 항목 | 내용 |
| --- | --- |
| 실행 | 터미널 1 : `uvicorn main:app` / 터미널 2 : `python client.py` |
| 사용 환경 | Python 3.11.9 · FastAPI 0.165 · uvicorn 0.54 · httpx 0.28 |
| client.py | 05에서 배운 `ThreadPoolExecutor(max_workers=5)`로 요청 5개를 동시에 보냄 |

## 3. 작성한 코드 (main.py)

```python
import asyncio, threading, time
from fastapi import FastAPI

app = FastAPI(title="쓰레드 실습 07")

def thread_name() -> str:
    """워커 쓰레드는 이름이 같아서 ID 끝자리를 붙여 구분"""
    t = threading.current_thread()
    return f"{t.name} #{t.ident % 10000}"

@app.get("/sync")
def sync_endpoint():                    # ① def
    # FastAPI가 쓰레드 풀(AnyIO worker thread)로 보내서 실행
    time.sleep(1)
    return {"type": "def + time.sleep", "thread": thread_name()}

@app.get("/async-block")
async def async_block_endpoint():       # ② async def + 동기 대기 ❌ (일부러 잘못 만든 코드)
    # 이벤트 루프(MainThread)에서 직접 실행 → time.sleep이 MainThread 자체를 1초간 멈춤
    time.sleep(1)
    return {"type": "async def + time.sleep", "thread": thread_name()}

@app.get("/async-ok")
async def async_ok_endpoint():          # ③ async def + 비동기 대기 ✅
    # 1초 기다리는 동안 이벤트 루프에 차례를 양보 → 그 사이 다른 요청을 받음
    await asyncio.sleep(1)
    return {"type": "async def + await asyncio.sleep", "thread": thread_name()}
```

## 4. 실행 결과 (내 PC에서 측정)

```
/sync         요청 5개 동시 → 1.69초   (서로 다른 쓰레드 5개)
              - AnyIO worker thread #1408
              - AnyIO worker thread #1552
              - AnyIO worker thread #1560
              - AnyIO worker thread #7104
              - AnyIO worker thread #8236

/async-block  요청 5개 동시 → 5.45초   (서로 다른 쓰레드 1개)
              - MainThread #360

/async-ok     요청 5개 동시 → 1.53초   (서로 다른 쓰레드 1개)
              - MainThread #360
```

| 엔드포인트 | 5개 처리 시간 | 처리한 쓰레드 | 왜? |
| --- | --- | --- | --- |
| `/sync` | **1.69초** | 서로 다른 **워커 쓰레드 5개** | 요청마다 다른 쓰레드에서 동시에 sleep → 1초 + α |
| `/async-block` | **5.45초** ❌ | **MainThread 1개** | 이벤트 루프 쓰레드가 1초씩 통째로 멈춤 → 5개가 한 줄로 처리 |
| `/async-ok` | **1.53초** | **MainThread 1개** | `await` 동안 양보 → 쓰레드 1개로 5개가 함께 기다림 |

- 교안 측정값(1.54초 / 5.52초 / 1.53초)과 거의 같게 나왔다.
- `/sync`가 정확히 1초가 아니라 1.69초인 건, 첫 요청이라 워커 쓰레드를 새로 만드는 시간과 클라이언트가 연결을 맺는 시간이 더해졌기 때문으로 보인다. 중요한 건 **5초가 아니라 1초대**라는 점이다.
- `/async-ok`는 쓰레드가 **1개뿐인데도** `/sync`(쓰레드 5개)만큼 빨랐다. 쓰레드를 늘린 게 아니라 **기다리는 틈을 번갈아 쓴** 결과다.

| 선언 | 실행 위치 | 안에서 해야 할 일 |
| --- | --- | --- |
| `def` | 쓰레드 풀 (워커 쓰레드, 기본 40개) | 동기 코드 OK (`time.sleep`, `requests`, 동기 DB Session) |
| `async def` | 이벤트 루프 (MainThread 1개) | **`await`가 붙는 비동기 코드만** |

## 5. 생각해 보기

**Q1. `/async-block`이 5초 걸리는 동안 브라우저로 `/async-ok`에 접속하면?**

→ **`/async-ok`도 같이 막혀서 바로 응답하지 못한다.**
직접 확인해 보려고 `/async-block` 요청 3개를 먼저 보내고 0.2초 뒤에 `/async-ok`를 1개 보냈다.

```
/async-ok while 3 async-block running: 4.33s
```

원래 1초면 끝나는 `/async-ok`가 **4.33초** 걸렸다. `/async-block` 3개가 MainThread를 차례로 1초씩(약 3초) 막고 있는 동안 이벤트 루프가 `/async-ok`를 시작조차 못 했고, 다 풀린 뒤에야 1초 대기를 시작했기 때문이다.
→ `async def` 하나를 잘못 쓰면 **그 엔드포인트만 느려지는 게 아니라, 같은 서버의 다른 `async def` 엔드포인트까지 전부** 느려진다.

**Q2. ORM 실습의 `create_user`를 `async def`로 바꾸면 어떤 문제가 생길까?**

→ **`db.commit()` 같은 동기 DB 호출이 이벤트 루프를 막아서 `/async-block`처럼 된다.**
SQLAlchemy 동기 `Session`의 `add` / `commit` / `query`는 DB 응답을 기다리는 **블로킹** 함수다. `async def` 안에서 부르면 `await`로 양보하지 못하고 MainThread를 그대로 멈춘다. 그동안 다른 사용자의 요청은 전부 기다리게 된다.
그래서 [SQLAlchemy ORM 실습](../fastapi/member-management/2026-12-02-database-orm.md)의 `get_db`와 `create_user`가 `def`였던 것이다. `def`로 두면 FastAPI가 워커 쓰레드로 보내 주므로, DB를 기다리는 동안 다른 요청은 다른 쓰레드에서 처리된다.

| 선택지 | 가능 여부 |
| --- | --- |
| 동기 Session + `def` | ✅ 지금 방식. 쓰레드 풀에서 실행 |
| 동기 Session + `async def` | ❌ 서버 전체가 막힘 |
| 비동기 엔진(`AsyncSession`, `asyncmy` 등) + `async def` + `await db.commit()` | ✅ 가능하지만 라이브러리를 바꿔야 함 |

**Q3. `/sync`의 쓰레드 이름이 모두 `AnyIO worker thread`인 이유는?**

→ **FastAPI(Starlette)가 `def` 함수를 AnyIO의 쓰레드 풀로 보내고, 그 풀이 자기 워커 쓰레드에 같은 이름을 붙이기 때문이다.**
05에서 `ThreadPoolExecutor(thread_name_prefix="pool")`로 만들면 쓰레드 이름이 `pool_0`, `pool_1`처럼 붙었던 것과 같은 원리다. AnyIO는 번호 없이 모두 같은 이름을 쓰기 때문에, `thread_name()`에서 쓰레드 ID(`ident`) 끝자리를 붙여 **서로 다른 쓰레드라는 것**을 확인했다. (#1408, #1552, #1560, #7104, #8236 → 5개 모두 다름)

## 6. 자주 하는 실수

| 실수 | 증상 | 해결 |
| --- | --- | --- |
| `async def` 안에서 `time.sleep` | 서버 전체가 1초씩 멈춤 | `await asyncio.sleep` 또는 `def`로 선언 |
| `async def` 안에서 `requests.get` | 외부 API를 기다리는 동안 서버 전체가 멈춤 | `httpx.AsyncClient` + `await`, 또는 `def` |
| `async def` 안에서 동기 DB Session | DB를 기다리는 동안 서버 전체가 멈춤 | `def`로 선언하거나 비동기 DB 드라이버 사용 |
| "`async`가 더 빠르다"며 무조건 `async def` | 위 문제들이 한꺼번에 발생 | 안에서 쓰는 라이브러리가 `await`를 지원할 때만 `async def` |
| `uvicorn main:app`을 다른 폴더에서 실행 | `Could not import module "main"` | `main.py`가 있는 폴더에서 실행 |

## 7. 새로 알게 된 점

- **엔드포인트를 무엇으로 선언할지는 "빠르냐"가 아니라 "안에서 무엇을 기다리느냐"로 정한다.** 기다리는 코드가 동기면 `def`, `await` 가능하면 `async def`.
- **`async def` 실수는 테스트에서 잘 안 보인다.** 요청을 하나씩 보내면 `/async-block`도 1초에 정상 응답한다. **동시에** 요청을 보내야 5초가 드러난다. 03에서 "테스트에서 맞게 나왔다 ≠ 안전하다"를 배운 것과 같은 교훈이다.
- 어제 배운 내용이 한 번에 이어졌다.

```
01 쓰레드      → /sync는 요청마다 다른 워커 쓰레드에서 실행된다
04 GIL         → sleep(=I/O 대기) 중에는 GIL을 놓으므로 쓰레드 5개가 동시에 기다릴 수 있다
05 쓰레드 풀    → 워커 쓰레드는 풀(기본 40개)에서 재사용된다 (client.py도 같은 풀로 요청을 보냄)
비동기          → /async-ok는 쓰레드 1개로 await 틈을 번갈아 쓴다, /async-block은 그 1개를 막는다
```

## 8. 다음 단계

- 쓰레드 풀 + Lock을 함께 쓰는 종합 과제 → [한정 수량 주문 처리](2026-12-08-08-limited-stock-order-system.md)
- 회원 관리 API에 `httpx.AsyncClient`로 외부 API를 부르는 `async def` 엔드포인트를 하나 추가해 보기
