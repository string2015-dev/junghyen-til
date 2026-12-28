# 261228 Node.js 서버 — 라우터 · 쿼리/JSON · 라우트 맵 · 블로킹 측정 · Express · 미들웨어 정리

> 흐름: OK 서버 → 라우터 → 쿼리 · JSON → 라우트 맵(405 · 500) → 블로킹 측정(k6) → Express → 미들웨어
> **한 줄 요약**: 요청의 경로와 값을 보고 알맞은 상태 코드로 응답하는 서버를 직접 만든 뒤, 같은 일을 Express로 짧게 줄였다.

---

## 오늘 배운 키워드

| 키워드 | 한 줄 설명 |
|---|---|
| HTTP | 클라이언트와 서버가 요청 · 응답을 주고받는 규칙 |
| Stateless | 서버가 이전 요청을 기억하지 않음. 로그인 유지는 쿠키 · 토큰으로 |
| REST | 자원은 URL, 할 일은 메서드, 결과는 상태 코드로 나타내는 설계 방식 |
| 라우팅 | 요청의 경로를 보고 어떤 응답을 할지 고르는 일 |
| `new URL(주소, 기준)` | 주소를 경로 · 쿼리 등으로 나눠 주는 표준 API |
| 쿼리 스트링 | `?` 뒤의 `키=값`. 여러 개는 `&` 로 연결 |
| `??` | 왼쪽이 `null` · `undefined` 일 때만 오른쪽 값을 사용 |
| 처리 함수(handler) | 요청 하나를 처리하는 함수 `(req, res, url)` |
| 라우트 맵 | 경로를 키, 처리 함수를 값으로 가진 객체 |
| 블로킹 / 논블로킹 | 메인 스레드를 붙잡음 / 맡겨 두고 다른 요청을 처리 |
| `Promise.all` | 여러 작업을 함께 기다림. 가장 늦은 작업이 전체 시간을 정함 |
| p(95) | 요청의 95%가 이 시간 안에 끝났다는 값 |
| Express | 라우팅 · 쿼리 해석 · JSON 응답을 대신 해 주는 프레임워크 |
| 미들웨어 | 요청과 응답 사이에서 차례로 실행되는 함수 `(req, res, next)` |
| `next()` | 다음 함수로 넘기라는 신호 |
| AOP | 핵심 코드를 고치지 않고 공통 기능을 끼워 넣는 프로그래밍 방식 |

---

## 1. 서버의 기본 구조

```js
import http from 'node:http';
const PORT = process.env.PORT ?? 3000;              // 환경변수가 없으면 3000

const server = http.createServer((req, res) => {    // 요청마다 실행
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  res.end('OK');                                    // 전송하고 응답 종료
});
server.listen(PORT, () => console.log('서버 시작')); // 시작할 때 한 번 실행
```

- 응답은 **상태 코드 → 헤더 → 본문** 순서다.
- `res.end()` 를 빠뜨리면 브라우저가 계속 로딩한다. 서버가 멈춘 것은 아니다.
- 브라우저는 탭 아이콘을 얻으려고 `/favicon.ico` 를 자동으로 한 번 더 요청한다.

| 상태 코드 | 의미 | 오늘 쓴 상황 |
|---|---|---|
| 200 | 성공 | 정상 응답 |
| 204 | 성공, 본문 없음 | favicon 요청 |
| 400 | 보낸 **값**이 잘못됨 | `age=abc`, 없는 메뉴 |
| 404 | **경로**가 없음 | `/nothing` |
| 405 | **메서드**를 지원하지 않음 | `POST /user` |
| 500 | 서버 코드에서 오류 | 처리 함수가 throw |

---

## 2. 라우터와 동적 응답

```text
요청 주소    http://localhost:3000/user?name=mike#top
req.url      /user?name=mike       ← #top 은 브라우저만 쓰고 서버로 보내지 않음
pathname     /user                 ← 경로 비교는 이 값으로
searchParams name=mike
```

```js
const { pathname, searchParams } = new URL(req.url, 'http://' + req.headers.host);

if (pathname === '/api/user') {
  const age = Number(searchParams.get('age') ?? '0');     // 변환
  if (Number.isNaN(age)) {
    return sendJSON(res, 400, { error: 'age 는 숫자여야 합니다' });   // 검사 → 거절
  }
  return sendJSON(res, 200, { name: searchParams.get('name') ?? 'guest', age });
}
sendJSON(res, 404, { error: 'Not Found' });               // 맞는 경로가 없을 때
```

- 쿼리 값은 **항상 문자열**이고, 없는 키는 `null` 이다. 같은 키가 여러 개면 `getAll()` 로 모두 받는다.
- 객체는 그대로 보낼 수 없어서 `JSON.stringify` 로 바꾸고 `application/json` 으로 알린다.
- `return` 을 빠뜨리면 아래 404 코드까지 실행되어 응답을 두 번 보내는 오류가 난다.

| Content-Type | 브라우저가 보여 주는 방식 |
|---|---|
| `text/plain` | 태그도 글자 그대로 |
| `text/html` | 태그를 해석해 화면으로 그림 |

> ⚠️ 쿼리 값을 `text/html` 로 그대로 내보내면 `<script>` 가 실행될 수 있다(XSS).
> ⚠️ "1 이상의 정수" 는 `isNaN` 으로 부족하다. `1.5` 도 통과하므로 `Number.isInteger(값) && 값 >= 1` 로 검사한다.

---

## 3. 라우트 맵으로 리팩터링

경로가 늘면 `if / else if` 가 계속 길어진다. **경로 → 함수** 표로 바꾸면 한 줄만 추가하면 된다.

```js
const routes = { '/': home, '/user': user, '/feed': feed };   // home() 이 아니라 home
```

```text
요청 → GET 인가? ─아니오→ 405 + Allow: GET
          │예
       routes 에 있나? ─아니오→ 404
          │예
       try { handler(req, res, url) } ─오류→ 500
          │정상
         200
```

- `Object.hasOwn(routes, 경로)` 는 내가 직접 넣은 키만 인정한다.
- 오류의 자세한 내용은 **서버 콘솔에**, 클라이언트에는 **간단한 안내만** 보낸다.
- `setTimeout` 콜백에서 난 오류는 `try` 가 끝난 뒤 발생하므로 잡지 못한다. `async / await` 로 쓰고 `try` 안에서 `await` 한다.

---

## 4. 성능 측정: 블로킹 vs 논블로킹

| | `/wait` | `/block` |
|---|---|---|
| 코드 | `await sleep(100)` | `while (Date.now() - start < 100) {}` |
| 메인 스레드 | 비어 있음 | 100ms 동안 독차지 |
| 다른 요청 | 바로 받음 | 끝날 때까지 기다림 |

k6 결과 (가상 사용자 20명, 각 10초, 모두 200 응답)

| 지표 | `/wait` | `/block` | 차이 |
|---|---|---|---|
| 처리한 요청 | 1,820건 | 119건 | 약 15.3배 |
| 평균 응답 시간 | 109.56ms | 1.84s | 약 16.8배 |
| p(95) | 116.89ms | 2.00s | 약 17.1배 |

**해석**: 같은 100ms라도 `/block` 은 한 건씩 처리하므로 20명이 줄을 서면 20 × 100ms = 약 2초가 된다.

```bash
node 05_blocking_benchmark.mjs --serve    # 터미널 1 : 서버 켜기
k6 run k6_load_test.js                    # 터미널 2 : 부하 주기
```

> ⚠️ `async` 만 붙인다고 논블로킹이 되지 않는다. 내가 쓴 JS 계산은 libuv로 자동으로 넘어가지 않으므로, 무거운 계산은 `worker_threads` 나 작업 큐로 분리한다.

---

## 5. Express

```bash
npm install express
```

| 하는 일 | node:http | Express |
|---|---|---|
| 경로 · 메서드 구분 | `if` 또는 라우트 맵 | `app.get('/user', 함수)` |
| 쿼리 읽기 | `new URL(…).searchParams` | `req.query` |
| JSON 응답 | 헤더 + `JSON.stringify` | `res.json(객체)` |
| 상태 코드 | `res.statusCode = 404` | `res.status(404)` |
| 처리 함수 오류 | 직접 `try / catch` | 오류 처리 미들웨어로 전달 |

```js
app.get('/api/user', (req, res) => {
  const { name = 'guest', age = '0' } = req.query;
  res.json({ name, age: Number(age) });
});
app.use((req, res) => res.status(404).json({ error: 'Not Found' }));   // 라우트 아래
app.use((err, req, res, next) => res.status(500).json({ error: '서버 오류' }));   // 맨 끝
```

- Express는 **등록한 순서대로** 찾는다. 404를 맨 위에 두면 모든 요청이 404가 된다.
- `res.send(문자열)` 의 기본 형식은 `text/html` 이다.
- 메서드만 다른 요청을 405로 바꿔 주지는 않는다. 위 코드에서는 404가 된다.

---

## 6. 미들웨어

```text
요청 → [로그] ─next()→ [인증] ─next()→ [라우트] → 응답
                          │                 └─오류→ [오류 처리 (인자 4개)]
                          └─ 직접 응답하면 여기서 끝
```

| 핵심 원리 | 쉽게 말하면 |
|---|---|
| 라우트 매칭 필터 | 경로와 메서드를 보고 이 함수를 실행할지 건너뛸지 정한다 |
| 컨텍스트 객체 변이 | 모두 **같은** `req` · `res` 를 받으므로 앞에서 넣은 값을 뒤에서 쓴다 |
| 실행 체인 제어권 | `next()` 를 불러야 다음으로 간다. 응답도 `next()` 도 없으면 요청이 멈춘다 |

| | 미들웨어 | AOP |
|---|---|---|
| 끼어드는 곳 | HTTP 요청과 응답 사이 | 메서드 호출 시점 |
| 기준 | URL 경로, HTTP 메서드 | 클래스, 메서드 |
| 공통점 | 로그 · 인증 같은 공통 기능을 핵심 코드에서 분리 | 왼쪽과 같음 |

**🤔 생각해 보기**

1. `/block` 을 처리하는 동안 다른 사람이 `/wait` 를 요청하면 바로 응답받을까?
2. `/user` 에서 GET은 조회, POST는 등록으로 나누려면 라우트 맵을 어떻게 바꿀까?

<details>
<summary>답 보기</summary>

1. 아니다. `/wait` 의 콜백도 같은 메인 스레드에서 시작하므로 `while` 이 끝나야 타이머를 등록할 수 있다.
2. `'/user': { GET: 조회, POST: 등록 }` 처럼 한 단계 더 나눈다. 경로가 없으면 404, 메서드만 없으면 405로 구분하기도 쉽다.

</details>

---

## 7. 오늘 배운 전체 흐름 한눈에 보기

`flow.mjs` 로 저장하고 `npm install express` 후 `node flow.mjs` 로 실행한다. 3000 · 3001번 포트를 쓰므로 켜 둔 서버는 먼저 끈다.

```js
import http from 'node:http';                                    // Node 내장 모듈
import { setTimeout as sleep } from 'node:timers/promises';      // await 로 기다리는 타이머
import express from 'express';                                   // npm install express 필요

const PORT = Number(process.env.PORT ?? 3000);                   // 환경변수가 없으면 3000
const MENUS = [
  { id: 'americano', price: 3000 },
  { id: 'latte', price: 4000 },
];

// [1] 주문 계산 : 변환 → 검사 → 거절(400) → 처리(200). 두 서버가 함께 쓴다
function makeOrder(menuId, countText) {
  const count = Number(countText);                               // 쿼리 값은 항상 문자열
  const menu = MENUS.find(m => m.id === menuId);                 // 없으면 undefined
  if (!menu) return { status: 400, data: { error: '없는 메뉴입니다' } };
  if (!Number.isInteger(count) || count < 1) {                   // abc, 0, 1.5 를 모두 거절
    return { status: 400, data: { error: 'count 는 1 이상의 정수여야 합니다' } };
  }
  return { status: 200, data: { menu: menuId, count, total: menu.price * count } };
}

// ───────────── A. node:http 로 직접 만든 서버 ─────────────

// [2] 응답 함수 : 상태 코드 → 헤더 → 본문 순서를 한 곳에 묶는다
const sendJSON = (res, status, data) => {
  res.writeHead(status, { 'Content-Type': 'application/json; charset=utf-8' });
  res.end(JSON.stringify(data));                                 // 객체 → 문자열, 응답 종료
};

// [3] 처리 함수(handler) : 모두 (req, res, url) 로 모양이 같다
const order = (req, res, url) => {
  const { status, data } = makeOrder(
    url.searchParams.get('menu') ?? 'americano',                 // 없으면 null → 기본값
    url.searchParams.get('count') ?? '1');
  sendJSON(res, status, data);
};
const wait = async (req, res) => {
  await sleep(100);                                              // 논블로킹 : 메인 스레드를 양보
  sendJSON(res, 200, 'waited');
};
const block = (req, res) => {
  const start = Date.now();
  while (Date.now() - start < 100) {}                            // 블로킹 : 메인 스레드를 독차지
  sendJSON(res, 200, 'blocked');
};
const boom = () => { throw new Error('일부러 낸 오류'); };

// [4] 라우트 맵 : 경로 → 함수. 괄호 없이 함수 자체를 넣는다
const routes = { '/api/order': order, '/wait': wait, '/block': block, '/error': boom };

// [5] 요청마다 실행 : 405 검사 → 함수 찾기 → 404 → 실행 → 오류면 500
const server = http.createServer(async (req, res) => {
  const url = new URL(req.url, 'http://' + req.headers.host);    // 경로와 쿼리를 분리
  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');                               // 쓸 수 있는 메서드 안내
    return sendJSON(res, 405, { error: 'Method Not Allowed' });
  }
  const handler = Object.hasOwn(routes, url.pathname) ? routes[url.pathname] : null;
  if (!handler) return sendJSON(res, 404, { error: 'Not Found' });
  try {
    await handler(req, res, url);                                // await 해야 async 오류도 잡힌다
  } catch (err) {
    console.error('[http 오류 기록] ' + err.message);            // 자세한 내용은 서버에만
    sendJSON(res, 500, { error: '서버 오류' });                  // 클라이언트에는 간단히
  }
});

// ───────────── B. 같은 일을 Express 로 ─────────────
const app = express();

// [6] 미들웨어 : 모든 요청이 먼저 지나간다. next() 로 다음 함수에 넘긴다
app.use((req, res, next) => {
  res.on('finish', () => console.log(`[로그] ${req.method} ${req.path} → ${res.statusCode}`));
  next();                                                        // 빠뜨리면 요청이 여기서 멈춘다
});

// [7] 라우트 : 메서드 + 경로 + 함수. new URL, JSON.stringify 가 필요 없다
app.get('/api/order', (req, res) => {
  const { menu = 'americano', count = '1' } = req.query;         // 구조 분해 기본값
  const { status, data } = makeOrder(menu, count);
  res.status(status).json(data);
});
app.get('/error', () => { throw new Error('일부러 낸 오류'); }); // try/catch 없이도 [9] 로 간다

// [8] 위에서 아무도 응답하지 않은 요청 → 404 (라우트보다 아래에 등록)
app.use((req, res) => res.status(404).json({ error: 'Not Found' }));

// [9] 오류 처리 미들웨어 : 인자가 반드시 4개, 맨 마지막에 등록
app.use((err, req, res, next) => {
  console.error('[Express 오류 기록] ' + err.message);
  res.status(500).json({ error: '서버 오류' });
});

// ───────────── C. 두 서버를 켜고 직접 요청해 보기 ─────────────
await new Promise(resolve => server.listen(PORT, resolve));      // 포트가 열릴 때까지 대기
const appServer = app.listen(PORT + 1);
await new Promise(resolve => appServer.on('listening', resolve));

const show = async (port, path, method = 'GET') => {
  const res = await fetch(`http://localhost:${port}${path}`, { method });
  console.log(`${method} ${path} → ${res.status} ${await res.text()}`);
};

console.log('--- A. node:http ---');
await show(PORT, '/api/order?menu=latte&count=2');               // 200
await show(PORT, '/api/order?count=1.5');                        // 400 값이 잘못됨
await show(PORT, '/nothing');                                    // 404 경로가 없음
await show(PORT, '/api/order', 'POST');                          // 405 메서드가 안 됨
await show(PORT, '/error');                                      // 500 서버 코드 오류

console.log('--- B. Express ---');
await show(PORT + 1, '/api/order?menu=latte&count=2');
await show(PORT + 1, '/nothing');
await show(PORT + 1, '/error');

// [10] 동시 요청 20개 : fetch 를 모두 시작한 뒤 Promise.all 로 한꺼번에 기다린다
const bench = async path => {
  const start = performance.now();
  await Promise.all(Array.from({ length: 20 }, () =>
    fetch(`http://localhost:${PORT}${path}`).then(r => r.text())));
  return Math.round(performance.now() - start);
};
console.log('--- C. 20개 동시 요청 ---');
console.log('/wait  :', await bench('/wait'), 'ms');             // 함께 기다림
console.log('/block :', await bench('/block'), 'ms');            // 한 줄로 처리

server.close();                                                  // 서버를 닫으면 프로그램 종료
appServer.close();
```

실행 결과 (시간은 컴퓨터마다 조금 다르다):

```text
--- A. node:http ---
GET /api/order?menu=latte&count=2 → 200 {"menu":"latte","count":2,"total":8000}
GET /api/order?count=1.5 → 400 {"error":"count 는 1 이상의 정수여야 합니다"}
GET /nothing → 404 {"error":"Not Found"}
POST /api/order → 405 {"error":"Method Not Allowed"}
[http 오류 기록] 일부러 낸 오류
GET /error → 500 {"error":"서버 오류"}
--- B. Express ---
[로그] GET /api/order → 200
GET /api/order?menu=latte&count=2 → 200 {"menu":"latte","count":2,"total":8000}
[로그] GET /nothing → 404
GET /nothing → 404 {"error":"Not Found"}
[Express 오류 기록] 일부러 낸 오류
[로그] GET /error → 500
GET /error → 500 {"error":"서버 오류"}
--- C. 20개 동시 요청 ---
/wait  : 124 ms
/block : 2008 ms
```
