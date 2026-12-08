# 종합 과제 — 한정 수량 주문 처리 (쓰레드 풀 + Lock + Lock 범위 최적화)

> **학습일** 2026-12-08 (과제)
> **키워드** `ThreadPoolExecutor` `as_completed` `Lock` `임계 구역 최소화` `재고 예약` `선착순` `원자적 UPDATE`
> **이전 글** [FastAPI와 쓰레드 — def vs async def 실측](2026-12-08-07-fastapi-def-vs-async-def.md)
> **다음 글** [asyncio.Queue — 코루틴으로 만드는 생산자 · 소비자](2026-12-08-09-asyncio-queue-producer-consumer.md)

## 1. 과제 내용

한정판 상품 **재고 15개**에 **주문 20건**이 동시에 들어온다. 주문 1건의 결제 확인에는 **0.1~0.3초**가 걸린다.

| 요구사항 | 사용한 것 |
| --- | --- |
| 1) 20건을 동시에 처리 | `ThreadPoolExecutor(max_workers=5)` (실습 05) |
| 2) 재고 확인 → 차감은 Lock으로 보호, 재고가 음수가 되면 안 됨 | `threading.Lock` (실습 03) |
| 3) 주문별 결과 `(주문번호, "성공"/"품절", 쓰레드이름)`를 return → `as_completed`로 모아 출력 | `Future.result()` (실습 05) |
| 4) 성공 수 · 품절 수 · 남은 재고 · 걸린 시간 출력 | `time.perf_counter()` |
| 5) `use_lock=False`로도 실행해 비교 | 경쟁 상태 재현 |
| 6) (도전) 정확하면서 더 빠르게 — Lock 안에 무엇을 넣고 무엇을 뺄까? | **Lock 범위 최소화** |

파일 : `08_practice_order_system.py` · `random.seed(42)`로 세 방식 모두 **같은 결제 시간**을 사용해 공정하게 비교했다.

## 2. 작성한 코드

### 2-1. 기본 버전 — 결제 확인까지 Lock 안에

```python
class Store:
    def __init__(self, stock: int):
        self.stock = stock
        self.lock = threading.Lock()

    def order(self, order_id: int, delay: float, use_lock: bool = True) -> tuple:
        if use_lock:
            with self.lock:             # "확인 → 결제 → 차감" 전체를 한 쓰레드씩만 실행
                return self._process(order_id, delay)
        return self._process(order_id, delay)   # Lock 없음 → 여러 쓰레드가 동시에 재고 확인을 통과

    def _process(self, order_id: int, delay: float) -> tuple:
        name = threading.current_thread().name
        if self.stock > 0:              # ① 재고 확인
            time.sleep(delay)           # ② 결제 확인 — Lock이 없으면 이 틈에 다른 쓰레드가 끼어듦
            self.stock -= 1             # ③ 재고 차감
            return (order_id, "성공", name)
        return (order_id, "품절", name)
```

```python
def run(use_lock: bool) -> None:
    random.seed(42)
    delays = [random.uniform(0.1, 0.3) for _ in range(20)]
    store = Store(15)

    start = time.perf_counter()
    results = []
    with ThreadPoolExecutor(max_workers=5) as executor:
        # 주문번호는 1부터, delays 인덱스는 0부터라서 delays[i - 1]
        futures = [executor.submit(store.order, i, delays[i - 1], use_lock) for i in range(1, 21)]
        for future in as_completed(futures):    # 끝난 주문부터 결과 수집
            results.append(future.result())
    sec = time.perf_counter() - start
    print_summary(results, store.stock, sec)
```

- `run()`과 도전 과제 `run_fast()`에서 똑같은 출력 코드가 필요해서 `print_summary()` 함수로 **따로 빼서 재사용**했다.

### 2-2. 도전 버전 — Lock 안에는 "확인 + 예약"만

```python
def order_fast(self, order_id: int, delay: float) -> tuple:
    name = threading.current_thread().name
    with self.lock:                 # 아주 짧은 순간만 Lock을 잡는다
        if self.stock <= 0:
            return (order_id, "품절", name)
        self.stock -= 1             # 재고를 먼저 "예약" → 다른 쓰레드는 줄어든 재고를 보게 됨
    time.sleep(delay)               # 결제 확인은 Lock 밖에서 → 5개 쓰레드가 동시에 기다림
    return (order_id, "성공", name)
```

**핵심 아이디어** : 기본 버전은 "확인 → **결제(오래 걸림)** → 차감" 순서라서, 결제를 기다리는 동안 재고가 아직 안 줄어 있다. 그래서 결제까지 Lock 안에 둘 수밖에 없었다.
순서를 **"확인 → 차감(예약) → 결제"** 로 바꾸면, 공유 데이터(`stock`)를 건드리는 부분은 앞의 두 줄뿐이다. 그 두 줄만 Lock으로 감싸고, 오래 걸리는 결제는 Lock 밖에서 동시에 처리한다.

| 단계 | 공유 데이터를 건드리나? | Lock |
| --- | --- | --- |
| 재고 확인 | ✅ 읽기 | 안 |
| 재고 차감(예약) | ✅ 쓰기 | 안 |
| 결제 확인 (`sleep`) | ❌ 각자 자기 주문만 | **밖** |

> 실제 서비스라면 결제가 실패했을 때 `with self.lock: self.stock += 1`로 **예약을 되돌리는** 코드가 필요하다.

## 3. 실행 결과 (내 PC에서 측정)

| 방식 | 성공 | 품절 | 남은 재고 | 시간 |
| --- | --- | --- | --- | --- |
| [1] Lock 사용 (결제 확인까지 Lock 안) | 15 | 5 | 0 ✅ | **2.66초** (사실상 한 명씩) |
| [2] Lock 없음 | **19** | 1 | **-4** ❌ | 0.82초 |
| [3] 개선 (예약만 Lock 안, 결제는 밖) | 15 | 5 | 0 ✅ | **0.65초** ✅ |

교안의 강사용 결과(2.63초 / 0.82초 / 0.65초)와 거의 같게 나왔다.

**[1] Lock 사용 — 출력 일부**

```
  주문14: 성공 (ThreadPoolExecutor-0_3)
  주문19: 성공 (ThreadPoolExecutor-0_3)   ← 15번째 성공이 주문19!
  주문20: 품절 (ThreadPoolExecutor-0_3)
  주문17: 품절 (ThreadPoolExecutor-0_1)
  주문18: 품절 (ThreadPoolExecutor-0_2)
  주문15: 품절 (ThreadPoolExecutor-0_4)
  주문16: 품절 (ThreadPoolExecutor-0_0)
  ▶ 성공 15 · 품절 5 · 남은 재고 0 · ⏱ 2.66초
```

**[2] Lock 없음 — 출력 일부**

```
  주문17: 성공 (ThreadPoolExecutor-1_4)
  주문20: 품절 (ThreadPoolExecutor-1_4)
  주문16: 성공 (ThreadPoolExecutor-1_3)
  주문15: 성공 (ThreadPoolExecutor-1_2)
  주문18: 성공 (ThreadPoolExecutor-1_1)
  주문19: 성공 (ThreadPoolExecutor-1_0)
  ▶ 성공 19 · 품절 1 · 남은 재고 -4 · ⏱ 0.82초
```

## 4. 결과 분석

**① Lock 없음 : 재고 15개인데 19개가 팔렸다**

쓰레드 5개가 동시에 `if self.stock > 0`을 통과한 뒤 결제(`sleep`)를 기다리는 동안, 다른 쓰레드도 아직 줄지 않은 재고를 보고 통과했다. 03 통장 예제(-400원)와 **똑같은 구조**다. 쇼핑몰이었다면 **없는 상품 4개를 판** 것이다.

**② Lock 사용 : 정확하지만 2.66초 — 쓰레드 5개를 쓴 의미가 없다**

결제 확인까지 Lock 안에 있으니 한 쓰레드가 결제를 기다리는 동안 나머지 4개는 Lock 앞에서 줄을 선다. 결국 **한 명씩 순서대로** 처리하는 것과 같다. 실제로 성공 15건의 결제 시간(`delays`)을 다 더해 보니 **2.65초**로, 측정값 2.66초와 거의 같았다.

**③ 개선 : 정확하면서 0.65초 — Lock 없음보다도 빠르다**

| 비교 | 시간 | 이유 |
| --- | --- | --- |
| ② Lock 사용 → ③ 개선 | 2.66초 → **0.65초 (약 4배)** | Lock 안에는 순식간에 끝나는 두 줄만 있어서 줄 서는 시간이 거의 없음. 결제는 5개가 동시에 기다림 |
| Lock 없음 → ③ 개선 | 0.82초 → **0.65초** | Lock 없음은 19건 모두 결제(`sleep`)를 기다렸지만, 개선 버전은 품절 5건이 **결제 없이 바로** 끝남 |

> **Lock은 정확성을 보장하지만, 너무 넓게 걸면 쓰레드를 쓰는 의미가 사라진다.** 공유 데이터를 고치는 부분만 최소한으로 감싸는 것이 핵심이다. — 03에서 "Lock 범위는 정확성을 지키는 최소한으로"라고 적었던 것을 숫자로 확인했다.

## 5. 새로 알게 된 점 · 막혔던 부분

- **Lock은 "먼저 온 순서"를 보장하지 않는다.** [1] Lock 사용 결과에서 15번째로 성공한 주문은 15번이 아니라 **19번**이었고, 15 ~ 18번은 품절이 됐다. Lock이 풀릴 때 기다리던 쓰레드 중 누가 먼저 잡을지는 OS 스케줄러가 정하기 때문이다. Lock이 지켜 주는 건 **"재고가 음수가 되지 않는다"(정확성)** 이지 **"먼저 주문한 사람이 먼저 산다"(공정성)** 가 아니다. 진짜 선착순이 필요하면 06의 **Queue**처럼 순서가 있는 대기열로 받아야 한다.
- **코드 순서만 바꿔도 Lock 범위를 줄일 수 있다.** "확인 → 결제 → 차감"을 "확인 → 차감(예약) → 결제"로 바꾸자 오래 걸리는 작업이 Lock 밖으로 빠졌다. 실제 쇼핑몰의 **"재고 선점(장바구니 예약) 후 결제"** 방식이 왜 그런 구조인지 이해됐다.
- **`as_completed`를 쓰니 결과 출력 순서가 주문 번호 순이 아니었다.** 끝난 순서대로 모으기 때문이다. 주문 번호 순서로 보고 싶다면 `results.sort()`로 정렬하거나 `executor.map`을 쓰면 된다.
- **실제 서비스로 확장하면** : 서버가 여러 대(프로세스 여러 개)면 파이썬 `threading.Lock`은 다른 서버의 쓰레드를 막지 못한다. 그때는 DB에서 확인과 차감을 한 번에 하는 **원자적 UPDATE**로 처리해야 한다.

  ```sql
  UPDATE products SET stock = stock - 1 WHERE id = 1 AND stock > 0;
  -- 바뀐 행 수가 1이면 성공(예약), 0이면 품절
  ```

## 6. 쓰레드 시리즈 전체 정리 (12/07 ~ 12/08)

| 실습 | 주제 | 한 줄 정리 |
| --- | --- | --- |
| 01 | 쓰레드 기본 | `start()`로 맡기고 `join()`으로 기다린다 (3초 → 1초) |
| 02 | 인자 · 결과 · 데몬 | `Thread`는 return을 버린다 → 공유 객체에 기록, 배경 작업은 데몬 |
| 03 | 경쟁 상태와 Lock | "확인 → 수정" 사이 끼어들기 → `with lock:` (-400원 → 0원) |
| 04 | GIL | I/O는 쓰레드로 3.9배, CPU는 1.0배 → CPU는 프로세스 |
| 05 | ThreadPoolExecutor | 일꾼 수만큼 재사용, `Future`로 결과·예외 받기 |
| 06 | Queue | Lock 내장 대기열로 쓰레드끼리 일 주고받기, `task_done` + `join` |
| 07 | FastAPI | `def` → 쓰레드 풀 / `async def` → 이벤트 루프, 안에서 블로킹 금지 |
| 08 | 종합 과제 | Lock은 정확성, 범위는 최소한으로 (2.66초 → 0.65초) |

## 7. 다음 단계

- 결제 실패를 랜덤으로 섞어서, 실패 시 예약한 재고를 되돌리는(`stock += 1`) 코드까지 만들어 보기
- 이 주문 처리 로직을 FastAPI + SQLAlchemy로 옮기고, 원자적 UPDATE로 재고를 차감하는 API 만들어 보기
- 동시 요청 클라이언트(07의 `client.py`)로 그 API에 주문 20건을 동시에 보내 재고가 음수가 되지 않는지 검증하기
