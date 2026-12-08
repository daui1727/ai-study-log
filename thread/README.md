# 쓰레드 · 비동기 학습 기록

FastAPI가 `def`와 `async def` 엔드포인트를 어떻게 다르게 실행하는지 이해하기 위해, 비동기(asyncio)와 파이썬 쓰레드(threading)를 단계별 실습으로 공부한 과정을 정리합니다.

## 학습 흐름

```
비동기      기다리는 시간에 다른 일을 한다 (이벤트 루프, 쓰레드 1개)
 ↓
프로세스·쓰레드  메모리 구조와 상태 전이 — 쓰레드는 Code·Data·Heap을 공유한다
 ↓
쓰레드 기본    start · join · 인자 · 결과 받기 · 데몬          (실습 01 · 02)
 ↓
경쟁 상태      공유 데이터 "확인 → 수정" 사이 끼어들기 → Lock    (실습 03)
 ↓
GIL · 쓰레드 풀  I/O는 빨라지고 CPU는 그대로 → ThreadPoolExecutor (실습 04 · 05)
 ↓
Queue         Lock 내장 대기열로 쓰레드끼리 일 주고받기          (실습 06)
 ↓
FastAPI       def → 쓰레드 풀(40개) / async def → 이벤트 루프   (실습 07)
 ↓
종합 과제      쓰레드 풀 + Lock, Lock 범위 최소화               (실습 08)
 ↓
asyncio.Queue  코루틴끼리 일 주고받기, maxsize · cancel()      (실습 10)
```

## 학습 목록

| 순서 | 날짜 | 주제 | 핵심 키워드 | 문서 |
|---|---|---|---|---|
| 1 | 2026-12-07 | 비동기(async) 기초 — 기다리는 시간을 낭비하지 않는 방법 | 동시성 vs 병렬성, 코루틴, `await`, 이벤트 루프, `gather`, `create_task` | [정리 보기](2026-12-07-01-async-await-basics.md) |
| 2 | 2026-12-07 | 프로세스와 쓰레드 — 메모리 구조와 상태 전이 | Code·Data·Heap·Stack, 메모리 공유, 상태 전이 | [정리 보기](2026-12-07-02-process-vs-thread.md) |
| 3 | 2026-12-07 | 쓰레드 기본 — start · join · 인자 · 클래스 쓰레드 · 데몬 | `Thread`, `start()` vs `run()`, `join()`, `daemon=True` | [정리 보기](2026-12-07-03-thread-basics.md) |
| 4 | 2026-12-07 | 경쟁 상태와 Lock — 잔액 100원 통장에서 -400원이 나온 이유 | Race Condition, 임계 구역, `with lock:`, Lock 범위 | [정리 보기](2026-12-07-04-race-condition-lock.md) |
| 5 | 2026-12-07 | GIL과 ThreadPoolExecutor — 쓰레드가 빨라지는 일과 아닌 일 | GIL, I/O vs CPU, `ProcessPoolExecutor`, `Future`, `as_completed`, `map` | [정리 보기](2026-12-07-05-gil-threadpool-executor.md) |
| 6 | 2026-12-08 | Queue — 생산자 · 소비자 패턴 (과제) | `queue.Queue`, `put` / `get`, `task_done` + `join`, 종료 신호 | [정리 보기](2026-12-08-06-queue-producer-consumer.md) |
| 7 | 2026-12-08 | FastAPI와 쓰레드 — def vs async def 직접 측정 (과제) | AnyIO 워커 쓰레드, 이벤트 루프, 블로킹 | [정리 보기](2026-12-08-07-fastapi-def-vs-async-def.md) |
| 8 | 2026-12-08 | 종합 과제 — 한정 수량 주문 처리 (과제) | 쓰레드 풀 + Lock, 재고 예약, Lock 범위 최소화 | [정리 보기](2026-12-08-08-limited-stock-order-system.md) |
| 9 | 2026-12-08 | asyncio.Queue — 코루틴으로 만드는 생산자 · 소비자 | `asyncio.Queue(maxsize)`, `create_task`, `cancel()`, `gather(return_exceptions=True)` | [정리 보기](2026-12-08-09-asyncio-queue-producer-consumer.md) |

## 실습 결과 요약

| 실습 | 비교 | 결과 |
|---|---|---|
| 01 | 1초 다운로드 3개 : 순차 vs 쓰레드 | 3.00초 → **1.00초** |
| 03 | 잔액 100원, 5명 동시 출금 : Lock 없음 vs Lock | 잔액 **-400원** → 0원 |
| 04 | I/O 작업 4개 : 순차 vs 쓰레드 | 2.00초 → **0.51초 (3.9배)** |
| 04 | CPU 작업 4개 : 순차 / 쓰레드 / 프로세스 | 1.71초 / 1.71초 (1.0배) / **1.01초 (1.7배)** |
| 05 | 0.5초 작업 10개, `max_workers=3` | **2.00초** (3개씩 4회) |
| 06 | 주문 9개, 요리사(소비자) 3명, 0.3초씩 | **0.90초** (3명이 3개씩) |
| 07 | 1초 대기 요청 5개 동시 : `def` / `async def + time.sleep` / `async def + await` | 1.69초 / **5.45초** / 1.53초 |
| 08 | 재고 15개 · 주문 20건 : Lock 넓게 / Lock 없음 / Lock 좁게 | 2.66초 · 재고 0 / 0.82초 · 재고 **-4** / **0.65초 · 재고 0** |
| 10 | 메일 6통, 워커(코루틴) 3개, 0.3초씩 : `await asyncio.sleep` vs `time.sleep` | **0.61초** (쓰레드 1개) / 1.80초 |

## 사용 환경

| 구분 | 내용 |
|---|---|
| 언어 | Python 3.10+ |
| 라이브러리 | `threading`, `queue`, `asyncio`, `concurrent.futures` (모두 기본 라이브러리) |
| 실습 07 | FastAPI 0.165, uvicorn 0.54, httpx 0.28 |

## 연결된 학습

- [컴퓨터 구조 · 운영체제 10장 — 프로세스와 스레드](../computer-architecture-os/2026-10-01-ch10-process.md) : 메모리 구조와 상태 전이의 이론
- [FastAPI SQLAlchemy ORM 기초](../fastapi/member-management/2026-12-02-database-orm.md) : 동기 Session을 쓰는 `get_db`가 `def`인 이유

## 학습 원칙

- 단순히 코드를 복사하지 않고, 각 코드가 필요한 이유를 내 말로 설명한다.
- "결과가 맞게 나왔다"가 아니라 "항상 맞게 나오는가"를 기준으로 판단한다.
- 실행 결과(시간, 출력 순서)를 직접 측정해서 기록한다.
