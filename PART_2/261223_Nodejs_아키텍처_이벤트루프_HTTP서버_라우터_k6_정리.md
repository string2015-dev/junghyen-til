# 261223 Node.js — 탄생 배경 · 아키텍처 · 이벤트 루프 · HTTP 서버 · 라우터 정리

> 흐름: 왜 Node.js인가(C10K) → 내부 구조(V8 + libuv) → 비동기 실행 순서 → 웹 서버 → 부하 테스트(k6) → 라우터
> **한 줄 요약**: Node.js는 기다리는 일을 커널과 스레드 풀에 맡기고, 메인 스레드 하나로 많은 요청을 처리한다.

---

## 오늘 배운 키워드

| 키워드 | 한 줄 설명 |
|---|---|
| Node.js | 비동기 · 이벤트 기반의 JavaScript **런타임** |
| 런타임 | 코드가 실제로 실행되는 환경 (또는 실행 중인 시간) |
| 동시성 / 병렬성 | 번갈아 처리해 동시처럼 보임 / 여러 코어가 실제로 동시에 처리 |
| C10K 문제 | 동시 접속 1만 명을 서버 한 대가 감당하기 어려웠던 문제 |
| 블로킹 / 논블로킹 | 끝날 때까지 멈춤 / 맡겨 두고 다른 일을 함 |
| 유휴 시간(idle time) | 할 일 없이 대기하는 시간 |
| I/O 멀티플렉싱 | 많은 연결 중 데이터가 온 것만 커널이 알려 주는 기술 (epoll · kqueue · IOCP) |
| 데드락 | 서로 상대의 자원을 기다리며 영원히 멈춘 상태 |
| V8 | JS를 실행하는 엔진 (이그니션 + 터보팬) |
| JIT 컴파일 | 실행하면서 자주 쓰는 코드만 기계어로 컴파일 |
| libuv | 이벤트 루프와 비동기 I/O를 제공하는 C 라이브러리 |
| 콜 스택 | 실행 중인 함수가 쌓이는 곳 (LIFO, 1개) |
| 이벤트 루프 | 콜 스택이 비면 대기 중인 콜백을 꺼내 실행 |
| 마이크로태스크 | 다음 콜백보다 먼저 처리되는 작업 (`Promise.then` 등) |
| `process.nextTick` | Promise보다도 먼저 처리되는 Node 전용 큐 |
| `http.createServer` | 웹 서버 만들기 |
| k6 | 가상 사용자로 서버에 부하를 주는 테스트 도구 (Grafana) |
| 라우터 | URL 경로에 따라 처리를 나누는 기능 |

---

## 1. Node.js가 나온 이유

### 1-1. C10K 문제

전통적인 웹 서버(아파치 등)는 **연결마다 프로세스나 스레드를 하나씩** 배정했다. 접속자가 늘면 세 가지가 문제가 된다.

| 문제 | 내용 |
|---|---|
| 메모리 고갈 | 스레드마다 메모리가 필요해 1만 개면 감당하기 어렵다 |
| 컨텍스트 스위칭 | CPU가 스레드를 바꾸는 데 힘을 다 쓴다 |
| I/O 블로킹 | DB · 파일 · 네트워크 응답을 기다리는 동안 스레드가 논다 |

**해결**: 스레드를 늘리지 않고, 소수의 스레드가 **이벤트가 발생한 연결만** 처리한다. 이를 위해 커널의 I/O 멀티플렉싱을 쓴다.

### 1-2. 왜 JavaScript였나?

- 표준 I/O가 없어서, 라이언 달이 처음부터 **모두 비동기로** 설계할 수 있었다.
- 브라우저에서 이미 이벤트 방식으로 쓰이고 있었다.
- 2008년 구글이 빠른 V8 엔진을 공개했다.

```text
V8(JS 실행) + libev(이벤트 루프) + libeio(비동기 I/O) = 초기 Node.js
             └────── 지금은 libuv가 담당 ──────┘
```

> 사용자가 직접 거는 lock이 거의 없어서 **데드락 걱정 없이** 개발할 수 있다.

---

## 2. Node.js 아키텍처

```text
내 애플리케이션 (app.js)
Node.js API (http, fs, crypto ...)
바인딩 (JS ↔ C/C++ 연결)
V8 (JS 실행)  |  libuv (이벤트 루프, 비동기 I/O)
운영체제 (파일, 네트워크, 스레드)
```

### 2-1. V8이 코드를 실행하는 과정

```text
JS 소스 → 파서 → AST(추상 구문 트리) → 이그니션(바이트코드 실행)
                                        │ 자주 실행됨  ↑ 가정이 깨지면 최적화 해제
                                        ↓              │
                                      터보팬(최적화된 기계어)
```

| | 이그니션 (인터프리터) | 터보팬 (컴파일러) |
|---|---|---|
| 결과물 | 바이트코드 | 기계어 |
| 강점 | 바로 시작 | 반복 실행이 빠름 |

AST는 **Abstract Syntax Tree**의 약자로, 코드를 문법 구조에 따라 나눈 트리다. 이그니션과 터보팬을 합친 방식이 **JIT(Just-In-Time) 컴파일**이다. 빠르지만 메모리를 더 쓴다.

> "가정이 깨진다"의 예: 계속 숫자만 받던 함수에 갑자기 문자열이 들어온 경우

### 2-2. libuv와 요청의 흐름

```text
1 호출   내 코드(V8) → Node.js API
2 등록   → 이벤트 루프(libuv)
3 위임   → 커널 또는 스레드 풀
4 완료   → 이벤트 루프에 알림
5 콜백   → 콜 스택이 비면
6 실행   → V8이 콜백 실행
```

| 맡기는 곳 | 작업 |
|---|---|
| **운영체제 커널** | 네트워크 소켓 |
| **스레드 풀** (기본 4개) | 파일, 암호화, 압축, `dns.lookup` |

> "싱글 스레드"는 **JS를 실행하는 메인 스레드가 하나**라는 뜻이다. 보조 스레드는 따로 있다.

---

## 3. 비동기 실행 순서

커피숍 비유: 점원 = 메인 스레드, 커피 머신 = 커널 · 스레드 풀, 진동벨 = 콜백

### 3-1. 우선순위

```text
동기 코드 → process.nextTick → Promise → 이벤트 루프의 각 단계
                                         (timers → poll → check → 반복)
```

| 단계 | 처리하는 것 |
|---|---|
| timers | `setTimeout`, `setInterval` |
| poll | 파일 · 네트워크 I/O 콜백 |
| check | `setImmediate` |

콜백 **하나가 끝날 때마다** nextTick 큐와 Promise 큐를 먼저 비운 뒤 다음 콜백으로 간다.

### 3-2. 실습 01: 적힌 순서 ≠ 출력 순서

```js
import { readFile } from 'node:fs';

console.log('A 동기 시작');

setTimeout(() => {
  console.log('D 타이머');
  console.log('E 콜백 안의 동기 코드');
  Promise.resolve().then(() => console.log('G Promise.then'));
  process.nextTick(() => console.log('F process.nextTick'));   // G보다 먼저

  readFile(import.meta.filename, () => {
    console.log('H 파일 읽기 완료');
    setTimeout(() => console.log('J setTimeout 0'), 0);
    setImmediate(() => console.log('I setImmediate'));         // J보다 먼저
  });
}, 0);

Promise.resolve().then(() => console.log('C Promise.then'));
console.log('B 동기 끝');
// 출력 : A → B → C → D → E → F → G → H → I → J
```

| 구간 | 이유 |
|---|---|
| A, B → C → D | 동기 코드 → 마이크로태스크 → 타이머 |
| F → G | nextTick이 Promise보다 먼저 |
| I → J | I/O 콜백은 poll 단계라서 바로 다음이 check 단계 |

**🤔 생각해 보기** (답을 보기 전에 먼저 예상해 보기)

1. `setTimeout(콜백, 0)` 의 0은 "0ms 뒤에 반드시 실행"이라는 뜻일까?
2. 위 파일(`.mjs`)의 최상위, `B 동기 끝` 아래에 `process.nextTick(() => console.log('nextTick'))` 을 추가하면 `C Promise.then` 보다 먼저 출력될까?

<details>
<summary>답 보기</summary>

1. 아니다. "0ms 뒤 정확히"가 아니라 **"최소 그만큼 뒤"** 다. 콜 스택이 비어야 실행되므로 앞의 코드가 길면 더 늦어진다.
2. 아니다. `.mjs` 파일의 **최상위**에서는 Promise가 먼저 나온다(C → nextTick). 최상위 코드 자체가 Promise 작업 안에서 실행되기 때문이다. `.cjs` 나 콜백 안에서는 nextTick이 먼저다(F → G).

</details>

---

## 4. HTTP 서버와 부하 테스트

### 4-1. 3초 뒤에 응답하는 서버 (`hello.cjs`)

```js
const http = require('http');

const server = http.createServer((req, res) => {   // 요청마다 실행
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.write('hello~ my first node code!\n');       // 일부를 먼저 보냄
  setTimeout(() => res.end('Node.js!!!'), 3000);   // 3초 뒤 응답 마무리
});

server.listen(8000, () => console.log('start'));
```

| 코드 | 역할 |
|---|---|
| `req` / `res` | 들어온 요청 정보 / 보낼 응답 |
| `res.write()` | 응답 일부 전송 (여러 번 가능) |
| `res.end()` | 응답 종료. **빠뜨리면 브라우저가 계속 기다린다** |
| `listen(포트)` | 해당 포트에서 요청 대기 |

`ok_server.js` (8001번)는 같은 구조에서 기다림 없이 바로 `Ok!` 를 응답한다.

### 4-2. k6로 부하 주기 (`test_hello.js`)

```js
import http from 'k6/http';

export const options = { vus: 100, duration: '10s' };   // 가상 사용자 100명, 10초

export default function () {
  http.get('http://localhost:8000');                    // 각 사용자가 반복할 일
}
```

실행: 서버를 켠 뒤 다른 터미널에서 `k6 run test_hello.js`

| 결과 항목 | 값 | 의미 |
|---|---|---|
| `http_reqs` | 400 | 처리한 총 요청 수 (초당 약 32.8개) |
| `http_req_duration` avg | 3.03s | 평균 응답 시간 |
| p(95) | 3.1s | 95%의 요청이 이 시간 안에 끝남 |
| `http_req_failed` | 0.00% | 실패 없음 |

**해석**: 한 요청이 3초이므로 400개를 하나씩 처리하면 1,200초가 걸린다. 실제로는 **12.2초**에 끝났다. 3초를 기다리는 동안 메인 스레드가 다른 요청을 받았기 때문이다.

> ⚠️ `setTimeout` 대신 `while` 로 3초를 버티면 메인 스레드가 막혀 모든 요청이 한 줄로 기다린다.
> ⚠️ 올린 `test_hello.js` 의 주소는 8001(`ok_server`)이다. 캡처는 응답이 3초라서 8000(`hello`)을 테스트한 결과로 보인다.

---

## 5. URL과 라우터

### 5-1. URL 구조

```text
http://www.naver.com:80/path/to/file.html?key=value
```

| 부분 | 이름 | 설명 |
|---|---|---|
| `http` | 프로토콜 | 통신 규칙 |
| `www.naver.com` | 도메인(또는 IP) | 어느 서버인지 |
| `:80` | 포트 | 기본 포트는 생략 가능 (http 80, https 443) |
| `/path/to/file.html` | 경로(path) | 서버 안의 **어떤 자원**인지 |
| `?key=value` | 쿼리 스트링 | 서버에 전달하는 값. 여러 개는 `&` 로 연결 |

> **`/path/to` 는 무엇인가?** 원래는 웹 서버 안의 실제 폴더 위치였다(`path/to` 폴더의 `file.html`). 지금은 실제 파일이 없어도 되고, **라우터가 이 문자열을 보고 어떤 코드를 실행할지** 정한다.

### 5-2. 라우터 (`router.cjs`)

```js
http.createServer((req, res) => {
  const { pathname } = new URL(req.url, 'http://localhost:3000');   // 경로만 추출
  res.setHeader('Content-Type', 'text/html; charset=utf-8');        // 한글 깨짐 방지

  if (pathname === '/user') {
    res.end('[user] name : liam');
  } else if (pathname === '/feed') {
    res.end('<ul><li>아메리카노</li><li>라떼</li></ul>');
  } else {
    res.statusCode = 404;                                           // 없는 경로
    res.end('404 page not found!');
  }
}).listen(3000);
```

> `/user?key=value` 로 접속해도 `pathname` 은 `/user` 라서 분기가 정확하다. `req.url` 을 그대로 비교하면 쿼리가 붙었을 때 404가 된다.

---

## 6. 오늘 배운 전체 흐름 한눈에 보기

`flow.cjs` 로 저장하고 `node flow.cjs` 로 실행한다. (router.cjs가 켜져 있으면 포트가 겹치므로 먼저 끈다)

```js
// [1] 내장 모듈 불러오기 (.cjs = CommonJS → require 사용)
const http = require('http');       // 웹 서버를 만드는 모듈
const fs = require('fs');           // 파일을 읽는 모듈

// [2] 실행 순서 확인 : 적힌 순서와 출력 순서가 다르다!
console.log('1. 동기 시작');                                      // 동기 → 바로 실행

setTimeout(() => {                                                // 타이머에 등록만 하고 다음 줄로
  console.log('5. 타이머 콜백');

  fs.readFile(__filename, () => {                                 // 파일 읽기는 스레드 풀에 위임
    console.log('6. 파일 읽기 완료 (I/O 콜백, poll 단계)');
    setTimeout(() => console.log('8. setTimeout (다음 바퀴 timers 단계)'), 0);
    setImmediate(() => console.log('7. setImmediate (바로 다음 check 단계)'));
  });
}, 0);                                                            // 0이어도 콜 스택이 빈 뒤에 실행

Promise.resolve().then(() => console.log('4. Promise.then'));     // Promise 큐로
process.nextTick(() => console.log('3. process.nextTick'));       // nextTick 큐로 (Promise보다 먼저)

console.log('2. 동기 끝');                                        // 동기 → 바로 실행

// [3] 웹 서버 만들기
let count = 0;                                                    // 지금까지 받은 요청 수

const server = http.createServer((req, res) => {                  // 요청이 올 때마다 실행되는 콜백
  count += 1;
  console.log(`요청 ${count}번째 : ${req.url}`);

  // [4] URL에서 경로만 꺼내기 : '/user?key=value' → '/user'
  const { pathname } = new URL(req.url, 'http://localhost:3000');

  // 응답이 HTML이고 utf-8이라는 것을 브라우저에 알려 준다 (한글 깨짐 방지)
  res.setHeader('Content-Type', 'text/html; charset=utf-8');

  // [5] 라우터 : 경로에 따라 다른 응답을 보낸다
  if (pathname === '/user') {
    res.end('[user] name : liam');                                // end() = 응답을 보내고 마무리

  } else if (pathname === '/feed') {
    res.end('<ul><li>아메리카노</li><li>라떼</li></ul>');

  } else if (pathname === '/slow') {
    // [6] 논블로킹 : 3초를 기다리는 동안에도 다른 요청을 계속 받는다
    setTimeout(() => res.end('3초 뒤 응답'), 3000);

  } else {
    res.statusCode = 404;                                         // 없는 경로
    res.end('404 page not found!');
  }
});

// [7] 3000번 포트에서 요청 대기 시작 → 끄려면 Ctrl + C
//     '서버 시작' 은 1 ~ 8 사이에 끼어서 출력된다 (listen의 콜백도 비동기)
server.listen(3000, () => console.log('서버 시작 : http://localhost:3000'));
```
