# Node.js 3 — HTTP 서버, API 호출, 부하 테스트

> **학습일** 2026-12-23
> **키워드** `http.createServer` `req` `res` `라우팅` `상태 코드` `fetch` `res.ok` `AbortSignal` `재시도` `k6` `VU` `p95`

> 💡 **이 단원의 핵심** : Node.js 서버는 **요청마다 콜백을 실행**한다. 그 콜백이 콜 스택을 오래 붙잡지 않으면, 응답이 늦어도 다른 요청을 계속 받는다.

## 1. 학습 목표

- 요청이 들어와 응답이 나가기까지의 흐름을 따라간다.
- `fetch`의 성공 · 실패 기준을 구분한다.
- 부하 테스트 결과에서 처리량 · 지연 · 실패율을 읽는다.

## 2. 요청과 응답의 흐름

```text
클라이언트 ── GET /user ──▶ 서버(포트 3000)
                              │ createServer 콜백 (req, res)
                              │   req.url → 경로 확인 → 분기
                              │   res.statusCode · setHeader
클라이언트 ◀── 200 + 본문 ──── res.end(본문)
```

```js
const http = require('http');

const server = http.createServer((req, res) => {
  const { pathname } = new URL(req.url, 'http://localhost');
  res.setHeader('Content-Type', 'text/plain; charset=utf-8');

  if (pathname === '/user') {
    res.end('[user] name : kimbab');
  } else {
    res.statusCode = 404;
    res.end('404 page not found!');
  }
});

server.listen(3000, () => console.log('server start'));   // 종료는 Ctrl + C
```

| 코드 | 의미 |
|---|---|
| `req.url` | 요청한 경로와 쿼리 |
| `res.setHeader` | 본문의 형식 · 인코딩 지정 (한글은 `charset=utf-8`) |
| `res.end(본문)` | 응답 전송. 빠뜨리면 클라이언트가 계속 기다림 |

경로 분석에 `url.parse()`를 쓰면 Node.js 26에서 `DeprecationWarning`이 뜬다. `new URL()`을 쓴다.

## 3. 늦은 응답과 논블로킹

```js
http.createServer((req, res) => {
  setTimeout(() => res.end('Node.js!!!'), 3000);   // DB 조회처럼 오래 기다리는 일
}).listen(8000);
```

`setTimeout`은 예약만 하고 콜백이 끝나므로, 3초를 기다리는 동안 다른 요청을 받는다.

같은 100ms를 기다려도 방법에 따라 결과가 크게 다르다. (요청 20개를 동시에 보낸 실행 예)

| 처리 방식 | 전체 시간 |
|---|---|
| `setTimeout(() => res.end(), 100)` | 약 0.16초 (함께 기다림) |
| `while`로 100ms 점유 후 `res.end()` | 약 2초 (한 줄로 섬) |

## 4. fetch로 API 호출

```text
fetch(url) ──▶ Response ──▶ res.ok 확인 ──▶ await res.json() ──▶ 데이터 가공(map · slice)
    │                          └─ false : 직접 throw
    └─ 연결 실패 · 시간 초과 : 거부(reject)
```

```js
async function getJSON(url) {
  const res = await fetch(url, { signal: AbortSignal.timeout(3000) });
  if (!res.ok) throw new Error('HTTP ' + res.status);
  return res.json();
}

const [movies, notice] = await Promise.all([getJSON(moviesUrl), getJSON(noticeUrl)]);
```

- `fetch`는 **404 · 500에도 성공(이행)** 한다. `res.ok`를 직접 확인해야 한다.
- 시간 초과는 `err.name === 'TimeoutError'`로 구분한다.

## 5. 회원가입 처리 흐름

```text
입력 검증 ──▶ DB 저장 ──▶ allSettled ┬─ 메일 발송 (실패하면 재시도) ──┬──▶ 결과 객체
   │             │                   └─ 쿠폰 지급 ─────────────────┘
   └─ 실패하면 즉시 중단
```

```js
async function retry(task, { retries = 3, wait = 50 } = {}) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await task();                       // await가 있어야 catch로 잡힌다
    } catch (err) {
      if (attempt >= retries) throw err;
      await sleep(wait * 2 ** (attempt - 1));    // 50 → 100 → 200ms (지수 백오프)
    }
  }
}

const [mail, coupon] = await Promise.allSettled([
  retry(() => sendEmail(user)),                  // 함수를 넘겨야 다시 실행할 수 있다
  issueCoupon(user),
]);
```

| 작업 | 실패하면 |
|---|---|
| 검증 · DB 저장 | 전체 중단 |
| 메일 발송 | 잠시 기다렸다 재시도 |
| 쿠폰 지급 | 실패로 기록하고 가입은 유지 |

## 6. k6 부하 테스트

`k6`는 가상 사용자(VU)를 만들어 서버에 요청을 반복해 보내는 도구다. 스크립트는 `node`가 아니라 `k6`로 실행한다.

```js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: 100,            // 동시에 요청하는 가상 사용자 수
  duration: '10s',
  thresholds: {        // 합격 기준
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(95)<4000'],
  },
};

export default function () {       // VU마다 반복 실행
  const res = http.get('http://localhost:8000');
  check(res, { '상태 코드 200': r => r.status === 200 });
}
```

```text
터미널 1 : node server.js      (요청을 받는 쪽)
터미널 2 : k6 run test.js      (요청을 보내는 쪽)
```

| 결과 항목 | 읽는 법 |
|---|---|
| `http_reqs` | 총 요청 수와 초당 처리량 |
| `http_req_duration` `p(95)` | 요청의 95%가 이 시간 안에 끝남 |
| `http_req_failed` | 실패 비율 |
| `checks` | 응답 내용 검사 통과 비율 |

### 실행 예 (Windows 한 대에서 측정. 환경마다 다름)

| 서버 | 부하 | 요청 수 | p95 | 실패율 |
|---|---|---|---|---|
| 3초 뒤 응답 | 100 VU · 10초 | 400 | 3.05초 | 0% |
| 바로 응답 | 500 VU · 20초 | 465,187 (초당 약 23,000) | 27.63ms | 0.30% |

- VU는 **응답을 받아야 다음 요청**을 보낸다. 그래서 3초 서버에서는 VU당 4번, 총 400건에 그친다.
- 두 번째 실행에서 실패한 1,405건은 서버의 요청 카운터에 포함되지 않았다. 평균 응답 시간만 보지 말고 실패율과 서버 로그를 함께 확인한다.

## 7. 주의할 점

| 상황 | 내용 |
|---|---|
| `EADDRINUSE` | 같은 포트를 쓰는 서버가 이미 켜져 있음 |
| `connection refused` | 서버를 켜지 않았거나 포트가 다름 |
| 부하 테스트 대상 | 내 컴퓨터나 허락받은 서버에만 실행 |

## 8. 예측하고 확인할 질문

<details>
<summary>서버가 500을 응답하면 <code>fetch</code>의 <code>catch</code>가 실행될까?</summary>

아니다. 응답을 받았으므로 이행된다. `res.ok`가 `false`일 때 직접 `throw`해야 `catch`로 간다.

</details>

<details>
<summary><code>retry(sendEmail(user))</code>처럼 넘기면 왜 재시도가 안 될까?</summary>

이미 실행된 Promise를 넘긴 것이라 다시 시작할 방법이 없다. `() => sendEmail(user)`처럼 함수를 넘긴다.

</details>

<details>
<summary>VU를 2배로 늘리면 처리량도 2배가 될까?</summary>

서버나 테스트하는 PC가 한계에 닿으면 늘지 않고, 지연이나 실패가 늘어난다. 측정해서 확인해야 한다.

</details>

## 9. 다음 단계

- DOM에서 배운 화면 조작과 `fetch`를 연결하기
- 메모리 배열 대신 실제 API(FastAPI) 호출하기

### 참고 자료

- [Node.js — HTTP](https://nodejs.org/api/http.html)
- [MDN — Fetch API 사용하기](https://developer.mozilla.org/ko/docs/Web/API/Fetch_API/Using_Fetch)
- [Grafana k6 문서](https://grafana.com/docs/k6/latest/)
