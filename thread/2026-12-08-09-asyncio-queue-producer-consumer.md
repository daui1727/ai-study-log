# asyncio.Queue — 코루틴으로 만드는 생산자 · 소비자 (메일 발송 워커)

> **학습일** 2026-12-08
> **키워드** `asyncio.Queue` `maxsize` `await put` / `await get` `task_done` `create_task` `cancel()` `gather(return_exceptions=True)` `이벤트 루프`
> **이전 글** [종합 과제 — 한정 수량 주문 처리](2026-12-08-08-limited-stock-order-system.md)
> **함께 보기** [Queue — 생산자 · 소비자 패턴 (쓰레드 버전)](2026-12-08-06-queue-producer-consumer.md) · [비동기(async) 기초](2026-12-07-01-async-await-basics.md)

[06](2026-12-08-06-queue-producer-consumer.md)에서는 쓰레드 여러 개가 `queue.Queue`로 일을 주고받았다.
이번에는 **쓰레드 1개 위의 이벤트 루프**에서 코루틴끼리 `asyncio.Queue`로 일을 주고받는 버전을 만들고, 코드가 실행되는 순서를 STEP 1~9로 따라간다.

## 1. 학습 목표

- `asyncio.Queue`로 코루틴 생산자 · 소비자를 구현할 수 있다.
- `create_task()`로 만든 워커가 **언제 실제로 실행되는지** 설명할 수 있다.
- `maxsize`가 생산자를 기다리게 만들어 속도를 조절하는 원리를 설명할 수 있다.
- 무한 반복하는 워커를 `cancel()` + `gather(return_exceptions=True)`로 끝낼 수 있다.

## 2. 실습 구성

| 항목 | 내용 |
| --- | --- |
| 파일 | `10_corutine.py` |
| 상황 | 생산자가 메일 6통을 큐에 넣고, 발송 워커 3개가 꺼내서 발송 |
| 발송 시간 | 메일 1통당 0.3초 (`asyncio.sleep`으로 I/O 흉내) |
| 큐 크기 | `maxsize=5` — 최대 5통까지만 쌓임 |
| 결과 | 메일 6통 · 워커 3개 → **0.61초** |

```
┌─ 이벤트 루프 · MainThread (쓰레드 1개) ─────────────────────────────────┐
│                                                                        │
│  [producer]  ──put──▶  [ asyncio.Queue(maxsize=5) ]  ──get──▶ [워커1]  │
│  await q.put()          최대 5통까지만 쌓임                 ──▶ [워커2]  │
│                         (가득 차면 put이 기다림)            ──▶ [워커3]  │
└────────────────────────────────────────────────────────────────────────┘
  main · producer · 워커 3개가 모두 이 루프 하나에서 번갈아 실행된다
```

## 3. 사용한 API

`put` · `get` · `task_done` · `join`의 의미(미완료 개수를 세는 방식)는 [06의 핵심 용어](2026-12-08-06-queue-producer-consumer.md)와 같다. 여기서는 **비동기 버전에서 달라지는 점**만 정리한다.

| API | `await` | 설명 |
| --- | --- | --- |
| `asyncio.Queue(maxsize=5)` | — | 코루틴끼리 쓰는 대기열. `maxsize`를 넘으면 `put`이 기다린다 (0이면 제한 없음) |
| `await q.put(item)` | **필요** | 자리가 있으면 바로 넣고, 가득 차 있으면 **양보하며** 자리가 날 때까지 대기 |
| `await q.get()` | **필요** | 꺼낼 게 있으면 바로 꺼내고, 비어 있으면 **양보하며** 들어올 때까지 대기 |
| `q.task_done()` | **붙이면 안 됨** | 일반 함수다. `await q.task_done()`이라고 쓰면 `TypeError` |
| `await q.join()` | **필요** | 미완료 개수가 0이 될 때까지 양보하며 대기 |
| `asyncio.create_task(coro)` | — | 코루틴을 이벤트 루프에 **실행 예약**하고 `Task`를 돌려준다. 바로 실행되지 않는다 |
| `task.cancel()` | — | 해당 Task가 멈춰 있는 `await` 지점에 `CancelledError`를 일으키도록 요청 |
| `await asyncio.gather(*tasks, return_exceptions=True)` | **필요** | 모든 Task가 끝날 때까지 대기. 예외도 결과 리스트로 받고 넘어간다 |

> `await`가 붙는 메서드는 전부 "기다릴 수도 있는" 메서드다. 기다리는 동안 이벤트 루프가 다른 코루틴을 실행한다. 쓰레드 버전의 `get()`이 쓰레드를 **재우는** 것과 달리, 코루틴은 스스로 **양보한다.**

## 4. 코드 (실행 순서 번호 표시)

```python
import asyncio
import time

# 생산자: 메일을 만들어 Queue에 넣는 역할
async def producer(q: asyncio.Queue, n: int) -> None:
    for i in range(1, n + 1):
        await q.put(f"메일{i}")       # STEP 2 · 3 · 5 : 가득 차 있으면 자리가 생길 때까지 대기

# 소비자: Queue에서 메일을 꺼내 발송하는 역할
async def consumer(q: asyncio.Queue, name: str) -> None:
    while True:                       # 계속해서 새로운 메일을 기다림
        item = await q.get()          # STEP 4 : 비어 있으면 양보하며 대기
        await asyncio.sleep(0.3)      # STEP 4 : 발송 중 — 이 동안 다른 코루틴이 실행됨
        print(f"  {name}: {item} 발송")
        q.task_done()                 # STEP 6 · 7 : 처리 완료 알림 (await 아님)

async def main() -> None:
    q: asyncio.Queue = asyncio.Queue(maxsize=5)        # STEP 1 : 최대 5통
    workers = [                                        # STEP 1 : 워커 3개 "실행 예약"
        asyncio.create_task(consumer(q, f"워커{i}"))
        for i in range(1, 4)
    ]
    start = time.perf_counter()
    await producer(q, 6)              # STEP 2 ~ 5 : 메일 6통을 다 넣을 때까지
    await q.join()                    # STEP 5 ~ 8 : 모든 메일 처리가 끝날 때까지
    for w in workers:
        w.cancel()                    # STEP 8 : 무한 반복 워커 취소 요청
    await asyncio.gather(*workers, return_exceptions=True)   # STEP 9 : 취소 완료 확인
    print(f"  메일 6통 · 워커 3개 → {time.perf_counter() - start:.2f}초")

asyncio.run(main())                   # 이벤트 루프 생성 → main() 실행
```

## 5. 동작 흐름 — STEP 1 ~ 9

| STEP | 시간 | 지금 실행 중 | 일어나는 일 | 큐 안 | 미완료 |
| --- | --- | --- | --- | --- | --- |
| 1 | 0초 | `main` | `asyncio.run()`이 이벤트 루프를 만들고 `main()` 실행. `Queue(maxsize=5)` 생성, `create_task()`로 워커 3개를 **예약만** 함 | 비어 있음 | 0 |
| 2 | 0초 | `producer` | 메일1~5 `put()` — 자리가 있어서 **양보 없이** 바로 들어감 | 메일1~5 (5) | 5 |
| 3 | 0초 | `producer` | 메일6 `put()` — **가득 참** → producer(와 이를 기다리는 main)가 양보하고 대기 | 메일1~5 (5) | 5 |
| 4 | 0초 | 워커 1 → 2 → 3 | 이제야 워커 차례. 예약된 순서대로 메일 1 · 2 · 3을 꺼내고 `sleep(0.3)`에서 양보 | 메일4~5 (2) | 5 |
| 5 | 0초 | `producer` → `main` | 자리가 생겨 메일6을 넣고 producer 종료. main은 `q.join()`에서 대기 | 메일4~6 (3) | 6 |
| 6 | 0.3초 | 워커 1 → 2 → 3 | 메일 1 · 2 · 3 "발송" 출력 → `task_done()` → 바로 메일 4 · 5 · 6을 꺼내 다시 `sleep` | 비어 있음 | 3 |
| 7 | 0.6초 | 워커 1 → 2 → 3 | 메일 4 · 5 · 6 "발송" 출력 → `task_done()` → 다음 `get()`에서 대기 | 비어 있음 | **0** |
| 8 | 0.6초 | `main` | `q.join()` 통과 → `w.cancel()` × 3 → 워커가 멈춰 있던 `await q.get()`에서 `CancelledError` 발생 | 비어 있음 | 0 |
| 9 | 0.6초 | `main` | `gather(..., return_exceptions=True)`로 워커 3개 종료 확인 → 걸린 시간 출력 | — | — |

### 시간축으로 보기

```
          0초           0.3초          0.6초
producer  메일1~5 put ▶ 메일6 대기 ▶ put (STEP 2~5, 거의 0초)
워커1     [   메일1    ][   메일4    ]
워커2     [   메일2    ][   메일5    ]
워커3     [   메일3    ][   메일6    ]
main      ─── q.join() 대기 ─────────┘ 통과 → cancel × 3 → gather → 출력
→ 6통 ÷ 워커 3개 = 2라운드 × 0.3초 ≈ 0.6초  (워커 1개였다면 1.8초)
```

### 흐름에서 눈여겨볼 점

- **`create_task()`는 "지금 실행"이 아니라 "실행 예약"이다.** STEP 1~3 동안 워커는 한 줄도 실행되지 않았다. main이 `await`로 **양보한 순간(STEP 3)** 에 비로소 이벤트 루프가 워커를 돌린다.
- **`maxsize=5`가 생산자를 기다리게 한다.** 6번째 메일은 워커가 하나를 꺼내 자리가 날 때까지 기다렸다. 생산이 소비보다 훨씬 빠를 때 큐가 무한히 커지지 않게 막는 장치다.
- **쓰레드는 1개뿐인데도 시간이 줄어든다.** `await asyncio.sleep(0.3)` 동안 루프가 다른 워커를 실행하기 때문이다. [비동기 기초](2026-12-07-01-async-await-basics.md)의 "기다리는 시간에 다른 일을 한다"와 같은 원리다.

### 계측으로 확인하기

STEP 표가 실제와 맞는지, 각 시점의 `qsize()`와 미완료 개수를 출력하는 코드를 덧붙여 실행했다.

```
0.0s  producer put 메일1~5     qsize=1→5  미완료=1→5
0.0s  워커1 get 메일1          qsize=4    미완료=5    ← STEP 3에서 producer가 양보한 뒤에야 워커 실행
0.0s  워커2 get 메일2          qsize=3    미완료=5
0.0s  워커3 get 메일3          qsize=2    미완료=5
0.0s  producer put 메일6       qsize=3    미완료=6
0.0s  main: q.join() 시작      qsize=3    미완료=6
0.3s  워커1 done 메일1 → get 메일4   ...  워커3 done 메일3 → get 메일6   미완료=3
0.6s  워커1·2·3 done 메일4·5·6       qsize=0    미완료=0
0.6s  main: join 통과 → gather 결과 [CancelledError, CancelledError, CancelledError]
```

## 6. 실행 결과 (내 PC에서 측정)

```
  워커1: 메일1 발송
  워커2: 메일2 발송
  워커3: 메일3 발송
  워커1: 메일4 발송
  워커2: 메일5 발송
  워커3: 메일6 발송
  메일 6통 · 워커 3개 → 0.61초
```

- 두 번 실행해도 **출력 순서가 똑같았다** (0.61초 / 0.63초).
- 이벤트 루프는 예약된 순서대로 실행하고, 코루틴은 `await`에서만 양보하기 때문이다. OS가 아무 때나 끼어드는 쓰레드 버전(06)은 실행할 때마다 순서가 달랐다.

### 조건을 바꿔서 측정

| 바꾼 조건 | 결과 | 이유 |
| --- | --- | --- |
| 기본 (워커 3 · `maxsize=5`) | **0.60초** | 6통 ÷ 3 = 2라운드 |
| `maxsize` 제한 없음 | 0.61초 | 총 시간은 같다. `maxsize`는 속도가 아니라 **쌓이는 양**을 제한한다 |
| 워커 2개 | 0.91초 | 6통 ÷ 2 = 3라운드 |
| `await asyncio.sleep` → `time.sleep` | **1.80초** | 양보하지 않아서 루프 전체가 멈추고, 6통이 한 줄로 처리됨 |

## 7. 왜 `None` 신호가 아니라 `cancel()`로 끝낼까?

06에서는 요리사 수만큼 `None`을 넣어 **스스로** 반복문을 빠져나오게 했다. 비동기 버전은 밖에서 취소한다.

| | 쓰레드 (06) | 코루틴 (10) |
| --- | --- | --- |
| 밖에서 강제로 멈추기 | **불가능** (파이썬은 쓰레드를 강제 종료하는 공식 방법이 없음) | **가능** (`task.cancel()`) |
| 종료 방법 | 약속된 값 `None`을 넣어 스스로 `break` | 멈춰 있는 `await` 지점에 `CancelledError`를 일으킴 |

- 코루틴은 `await`에서만 멈추기 때문에, 그 지점에서 취소해도 작업이 **어중간하게 끊기지 않는다.** 이 예제에서는 STEP 7에서 워커가 모두 `await q.get()`에서 쉬고 있을 때 취소했다.
- `cancel()`은 **요청**일 뿐이다. 실제로 끝났는지는 `gather()`로 기다려서 확인해야 한다.
- `return_exceptions=True`를 빼면 `gather()`가 `CancelledError`를 main에 다시 던져서, 마지막 `print`까지 가지 못하고 멈춘다. 취소는 **의도한 종료**이므로 예외를 결과로 받기만 하고 넘어간다.

## 8. 쓰레드 버전(06)과 비교

| 구분 | `queue.Queue` (06) | `asyncio.Queue` (10) |
| --- | --- | --- |
| 일꾼 | OS가 관리하는 쓰레드 여러 개 | 쓰레드 1개 위의 코루틴 Task 여러 개 |
| 비어 있을 때 `get()` | 쓰레드가 **잠듦** → OS가 깨움 | `await`로 **양보** → 이벤트 루프가 다시 실행 |
| 안전장치 | 내부 Lock — 여러 쓰레드가 동시에 접근해도 안전 | Lock 불필요 (한 번에 하나만 실행) · **다른 쓰레드에서 쓰면 안 됨** |
| 실행 순서 | OS 스케줄러가 정함 → 매번 다름 | 예약 순서대로 → 항상 같음 |
| 종료 | 종료 신호 `None` × 일꾼 수 | `cancel()` + `gather(return_exceptions=True)` |
| 공통점 | `put` · `get` · `task_done` · `join`의 의미와 "미완료 개수" 동작은 같다 | |

## 9. 자주 하는 실수

`task_done()` 누락처럼 06과 같은 실수는 [06의 자주 하는 실수](2026-12-08-06-queue-producer-consumer.md)를 참고한다. 아래는 비동기 버전에서 새로 생기는 실수다.

| 실수 | 증상 (직접 확인) | 해결 |
| --- | --- | --- |
| 워커 안에서 `time.sleep(0.3)` | 0.6초 → **1.80초**, 그동안 다른 코루틴 모두 정지 | `await asyncio.sleep()` 또는 `await` 가능한 라이브러리 사용 |
| `await q.task_done()` | 워커가 `TypeError: object NoneType can't be used in 'await' expression`로 죽고, `q.join()`이 **영원히 대기** | `task_done()`은 일반 함수 → `await` 없이 호출 |
| `gather()`에 `return_exceptions=True` 생략 | main이 `CancelledError`로 중단 | 취소한 Task를 모을 때는 `return_exceptions=True` |
| `create_task()` 후 바로 실행된다고 착각 | 실행 순서를 잘못 예측 | 워커는 main이 `await`로 양보해야 시작된다 |
| `asyncio.Queue`를 여러 쓰레드에서 사용 | 쓰레드 안전하지 않아 꼬일 수 있음 | 쓰레드끼리는 `queue.Queue` 사용 |

> `await q.task_done()` 실수가 특히 위험하다. 워커는 예외로 죽었는데 main은 에러 없이 `join()`에서 멈춰 있기만 해서, **프로그램이 그냥 멈춘 것처럼** 보인다.

## 10. 새로 알게 된 점

- 비동기 코드에서는 **"어디서 양보하는가"가 실행 순서를 결정한다.** `create_task()` 직후 워커가 바로 실행될 거라 생각했지만, main이 `await`로 양보할 때까지 시작조차 하지 않았다.
- `await`가 붙어 있다고 항상 양보하는 것은 아니다. `put()`은 자리가 있을 때, `get()`은 꺼낼 게 있을 때 **양보 없이 바로 끝난다.** 기다려야 할 때만 양보한다.
- `maxsize`는 속도를 높이는 설정이 아니라, **생산자를 기다리게 해서 메모리에 쌓이는 양을 제한하는 장치**다. 제한을 없애도 총 시간은 같았다.
- 쓰레드는 밖에서 멈출 수 없어서 약속된 종료 신호가 필요했지만, 코루틴은 `await` 지점에서 안전하게 **취소**할 수 있다.
- 비동기의 효과는 **`await`로 기다릴 때만** 나온다. `time.sleep` 한 줄로 0.6초가 1.8초가 되는 것을 직접 확인했다. [07](2026-12-08-07-fastapi-def-vs-async-def.md)에서 `async def` 안의 `time.sleep`이 서버 전체를 멈춘 것과 같은 원인이다.

## 11. 다음 단계

- `cancel()` 대신 06처럼 종료 신호 `None`을 넣는 방식으로 바꿔 보고 두 방식 비교하기
- 생산자를 여러 개로 늘려 `maxsize`에 걸려 기다리는 장면을 출력으로 확인하기
- FastAPI의 `BackgroundTasks`나 비동기 작업 큐에서 이 구조가 어떻게 쓰이는지 찾아보기
