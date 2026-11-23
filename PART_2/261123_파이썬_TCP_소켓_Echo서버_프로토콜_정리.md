# 261123 Python TCP 소켓 프로그래밍 — 소켓 개념 · Echo 서버 · 프로토콜

> 목표: `requests.post()` 한 줄 뒤에서 일어나는 일을 **socket 모듈로 직접 구현**하기
> 흐름: 소켓 개념(LAB1) → Echo 서버(LAB2) → 프로토콜·명령어 서버(LAB3) → 실무 예제(아침 헬스체크)
> 외부 패키지 없음 (`socket`, `struct` 표준 라이브러리만) · Python 3.11+ (`str | None` 문법)

---

## 📌 오늘의 키워드

| 키워드 | 한 줄 정리 |
|---|---|
| **소켓(Socket)** | 네트워크 통신의 **Endpoint**. 프로그램이 네트워크로 데이터를 주고받는 연결부 |
| **socket API** | 응용 계층(우리 .py)과 OS(전송 계층 이하) 사이의 **창구** |
| **소켓 = IP + 포트** | IP = 건물(컴퓨터), 포트 = 호수(프로그램). 연결 하나는 **소켓 쌍**으로 구분 |
| **임시 포트** | 클라이언트 포트는 OS가 자동 배정 (그래서 클라이언트엔 `bind()` 없음) |
| **127.0.0.1 / 사설 IP / 0.0.0.0** | 나 자신 / 같은 망의 다른 PC가 찾는 주소 / 모든 랜카드에서 접속 허용 |
| **AF_INET + SOCK_STREAM** | IPv4 + TCP (`SOCK_DGRAM` = UDP) |
| **connect()** | 이 순간 **3-way Handshake** (SYN → SYN+ACK → ACK) |
| **bind → listen → accept** | 서버: 주소 등록 → 대기 시작 → 손님 받기 |
| **리스닝 소켓 vs 연결 소켓** | `server_sock`은 접속만 받음 / `accept()`가 손님마다 **새 소켓 `conn`** 반환 |
| **blocking** | `accept()`, `recv()`는 올 때까지 멈춰서 기다림 |
| **`recv()` == `b''`** | 상대가 연결을 끊음 (EOF) |
| **send vs sendall** | 일부만 보낼 수 있음 / 끝까지 다 보냄 (기본은 `sendall`) |
| **netstat 상태** | `LISTENING`(대기) · `ESTABLISHED`(대화 중) · `TIME_WAIT`(먼저 끊은 쪽 잠깐 대기) |
| **str ↔ bytes (UTF-8)** | 네트워크엔 bytes만. 한글 1글자 = **3바이트** |
| **스트림(Stream)** | TCP는 바이트의 물줄기 → **메시지 경계가 없다** (보낸 횟수 ≠ 받은 횟수) |
| **프로토콜** | 메시지를 나누고 요청/응답 형식을 정한 **약속** |
| **구분자 방식 / 길이 헤더 방식** | 끝에 `\n` 붙이기 / 앞에 4바이트 길이 붙이기 (`struct.Struct("!I")`) |
| **디스패치(dispatch)** | 약속된 명령 → 정해진 처리 → 정해진 응답 (command 패턴) |
| **`eval()` 금지** | 받은 문자열을 실행하면 원격에서 아무 코드나 실행됨 → 직접 파싱 |

---

## 1. 소켓 개념

### socket API는 어디에 있나 (TCP/IP 4계층)

```
응용 계층          HTTP · DNS · 우리 프로그램(.py)   ← 우리는 '데이터'만 만든다
───────────── socket API ─────────────              ← 오늘 다루는 경계 (OS에 일을 맡기는 창구)
전송 계층          TCP · UDP   → 포트 번호
인터넷 계층        IP          → IP 주소
네트워크 접근 계층  Ethernet · Wi-Fi → MAC 주소
```
- `sock.send(b'hi')` 한 번이면 **TCP 헤더 → IP 헤더 → MAC 헤더**를 OS가 붙여서 전송 (캡슐화)

### 소켓 = IP + 포트, 클라이언트 vs 서버

- **서버**: 정해진 포트에서 **기다린다** (LISTENING) → 반드시 **서버가 먼저 떠 있어야** 함
- **클라이언트**: 서버 주소를 알고 **먼저 연결**한다 → 내 포트는 OS가 고른 **임시 포트**
- 연결 = **소켓 쌍** `(192.168.0.15:51234) ⇄ (93.184.216.34:443)`
- 서비스마다 포트를 다르게 정해 둬야 서비스끼리 섞이지 않음
- 파이썬에선 주소를 항상 **튜플 `(ip, port)`** 로 넘긴다

| bind 주소 | 누가 접속 가능? |
|---|---|
| `127.0.0.1` | 나만 (혼자 실습) |
| `192.168.x.x` | 그 랜카드로 들어오는 접속만 |
| `0.0.0.0` | 모든 랜카드 허용 |

### `requests.post()` 한 줄 뒤에서 일어나는 일

```
① DNS 조회        'example.com' → IP          gethostbyname()
② TCP 연결        SYN → SYN+ACK → ACK          connect()     ← 3-way Handshake
③ 요청 전송        HTTP 메시지 → 패킷들           sendall()
④ 응답 수신        HTTP/1.1 200 OK              recv()  (여러 조각으로 옴 → 반복)
⑤ 연결 종료        FIN ... (4-way)              close()
```

### socket 모듈 기본 함수

| 함수 | 하는 일 |
|---|---|
| `gethostbyname(host)` | 도메인 → IP (DNS) |
| `socket(AF_INET, SOCK_STREAM)` | IPv4 TCP 소켓 생성 |
| `connect((ip, port))` | 서버에 연결 (Handshake) |
| `sendall(bytes)` | bytes를 끝까지 전송 (`str` 넣으면 `TypeError`) |
| `recv(n)` | **최대** n바이트 수신, `b''`면 상대 종료 |
| `getsockname()` / `getpeername()` | 내 쪽 / 상대 쪽 `(IP, 포트)` |
| `settimeout(5)` | 무한 대기 방지 |
| `close()` | 연결 종료 (`with` 문 쓰면 자동) |

### LAB 1 핵심 코드

**내 IP 찾기 (`my_network_info.py`)** — UDP는 `connect()`해도 패킷을 안 보냄, OS가 "어느 랜카드로 나갈지"만 정해 줌
```python
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
    s.connect(("8.8.8.8", 80))
    ip = s.getsockname()[0]          # (내 IP, 임시포트)[0]

a, b, *_ = map(int, ip.split("."))   # 앞 2개만 쓰고 나머지는 버림 → 사설 IP 판별
```

**소켓으로 직접 HTTP 요청 (`raw_http_client.py`)**
```python
request = (
    f"GET {path} HTTP/1.1\r\n"       # 요청 줄 (메서드, 경로, 버전)
    f"Host: {host}\r\n"              # 헤더: 키: 값
    f"Connection: close\r\n"         # 응답 후 서버가 끊게 → recv가 b''를 받아 반복 종료
    f"\r\n"                          # 빈 줄 = 헤더 끝 (필수!)
)
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
    sock.settimeout(5)
    sock.connect((ip, 80))           # ★ 3-way Handshake
    sock.sendall(request.encode("utf-8"))
    chunks = []
    while True:                      # 응답은 '한 번에' 오지 않는다 (패킷 조각)
        data = sock.recv(4096)
        if not data: break           # b'' = 서버가 연결 끊음
        chunks.append(data)
response = b"".join(chunks).decode("utf-8", errors="replace")
```
> ⚠️ `f"GET {path}/ ..."` 처럼 쓰면 `//`가 되어 404가 날 수 있음 → `{path}`만 쓰기
> 💡 `Connection: close`를 지우면? HTTP/1.1 기본값 Keep-Alive → 서버가 안 끊음 → `recv()`가 `b''`를 못 받고 **timeout까지 대기**

---

## 2. Echo 서버 — 서버 소켓의 생애 주기

### 서버 / 클라이언트 함수 호출 순서

```
서버                                클라이언트
socket()                           socket()
bind(('127.0.0.1', 9000))
listen()                 ← LISTEN
accept()  … 대기(blocking)  ◀───── connect(('127.0.0.1', 9000))   ← 3-way Handshake
recv()                     ◀───── sendall(b'hi')
sendall()                  ─────▶ recv()
close()                    ◀───── close()                          ← FIN (4-way)
```

### 리스닝 소켓 vs 연결 소켓

- `server_sock` : 포트를 차지하고 **접속만 받는** 소켓 (LISTEN :9000)
- `conn, addr = server_sock.accept()` : 손님과 **대화하는 새 소켓** (ESTABLISHED)
- `recv/send`는 항상 **`conn`** 으로, `addr` = 손님의 `(IP, 임시 포트)`

### Echo 서버 핵심 (`echo_server.py`)
```python
srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)   # 껐다 켤 때 '포트 사용 중' 방지
srv.bind(("127.0.0.1", 9000))
srv.listen()
while True:                          # 바깥 while = 손님을 계속 받기 (serve_forever)
    conn, addr = srv.accept()        # 손님 올 때까지 대기
    with conn:
        while True:                  # 안쪽 while = 한 손님과 계속 대화
            data = conn.recv(1024)
            if not data: break       # b'' → 상대가 끊음
            conn.sendall(data)       # 그대로 돌려주기
```
- 클라이언트는 더 단순: `socket → connect → sendall(msg.encode()) → recv → decode → close` (**bind/listen 없음**)
- 이 버전은 **한 번에 한 명**만 처리 → 두 번째 클라이언트는 첫 번째가 끝날 때까지 대기 (다중 접속은 다음 수업 스레드)

### netstat으로 확인

```bash
netstat -ano | findstr 9000      # Windows  (mac/linux: netstat -an | grep 9000)
TCP 127.0.0.1:9000   0.0.0.0:0          LISTENING     ← 서버 리스닝 소켓
TCP 127.0.0.1:9000   127.0.0.1:51234    ESTABLISHED   ← 서버 쪽 conn
TCP 127.0.0.1:51234  127.0.0.1:9000     ESTABLISHED   ← 클라이언트 쪽 (같은 연결이 2줄)
TCP 127.0.0.1:51230  127.0.0.1:9000     TIME_WAIT     ← 먼저 끊은 쪽이 잠시 대기
```

### 자주 만나는 오류

| 오류 | Win 코드 | 원인 → 해결 |
|---|---|---|
| `ConnectionRefusedError` | 10061 | 그 포트에 LISTEN 중인 프로그램 없음 → **서버 먼저 실행** |
| `OSError: Address already in use` | 10048 | 포트 사용 중 → `netstat -ano`로 PID → `taskkill /PID`, `SO_REUSEADDR` |
| `socket.timeout` | 10060 | 응답 없음 → 주소·방화벽 확인 |
| `ConnectionResetError` | 10054 | 상대가 강제로 끊음(RST) → 예외 처리 |
| `TypeError: a bytes-like object is required` | - | str을 그대로 send → `.encode()` |

---

## 3. 프로토콜 — 메시지를 정확히 나누는 규칙

### str ↔ bytes, UTF-8

```python
"안녕".encode("utf-8")   # b'\xec\x95\x88\xeb\x85\x95'  → 6바이트 (한글 1자 = 3바이트)
len("안녕")              # 2  (글자 수)
len("안녕".encode())     # 6  (바이트 수)
```
- `recv(1024)`의 1024는 **바이트 수** → 한글 중간에서 잘리면 decode 오류 → `errors="replace"`
- 보내는 쪽·받는 쪽 인코딩이 다르면 글자가 깨짐

### TCP는 스트림 → 메시지 경계가 없다

```
send("안녕\n")  send("하세요\n")  send("반갑습니다\n")
          ↓ TCP 스트림 (바이트 물줄기)
recv() 결과는 그때그때 다름:  '안녕\n하세요\n반갑…'  /  '안' + '녕\n하세…'  / ...
```
- `stream_demo.py`: send 3번 → recv 1번 하면 **한 덩어리로 붙어서** 도착 / LineReader로 읽으면 3줄로 정확히 나뉨
- 그래서 **"메시지가 어디서 끝나는지" 표시하는 규칙(프로토콜)** 이 필요

### 방법 1. 구분자 방식 (`\n`) — 단순, 사람이 읽기 쉬움 / 본문에 `\n` 있으면 곤란
```python
def send_line(sock, text):
    sock.sendall((text.replace("\n", " ") + "\n").encode("utf-8"))

class LineReader:                    # recv 조각을 버퍼에 쌓다가 \n에서 자르기
    def __init__(self, sock):
        self.sock, self.buffer = sock, b""
    def read_line(self):
        while b"\n" not in self.buffer:
            data = self.sock.recv(1024)
            if not data: return None             # 연결 종료
            self.buffer += data
        line, self.buffer = self.buffer.split(b"\n", 1)   # 남은 조각은 다음 recv와 합쳐짐
        return line.decode("utf-8").rstrip("\r")
```

### 방법 2. 길이 헤더 방식 — `[4바이트 길이][본문]`, 바이너리·줄바꿈 OK
```python
HEADER = struct.Struct("!I")         # ! = 네트워크 바이트 순서(빅엔디안), I = 4바이트 부호 없는 정수
HEADER.pack(6)                       # b'\x00\x00\x00\x06'

def send_msg(sock, text):
    body = text.encode("utf-8")
    sock.sendall(HEADER.pack(len(body)) + body)

def recv_msg(sock):
    header = recv_exact(sock, HEADER.size)       # (1) 4바이트 읽기
    (length,) = HEADER.unpack(header)            # (2) 길이 알아내기
    return recv_exact(sock, length).decode()     # (3) 정확히 그 길이만큼 읽기 (recv 반복)
```
> 💡 실무: 길이에 40억 같은 가짜 값을 보내는 공격 대비 → `if length > MAX_SIZE` 상한 검사

### 명령어 프로토콜 설계 (`command_server.py`, 포트 9001)

| 요청 | 응답 |
|---|---|
| `HELP` | `OK 사용 가능한 명령: HELP, TIME, ECHO, UPPER, CALC, QUIT` |
| `TIME` | `OK 2026-11-23 14:05:09` |
| `ECHO 안녕` / `UPPER hi` | `OK 안녕` / `OK HI` |
| `CALC 3 + 5` / `CALC 10 / 4` | `OK 8` / `OK 2.5` |
| `CALC 1 / 0` / `CALC 3 ^ 2` | `ERR 0으로 나눌 수 없습니다` / `ERR 지원하지 않는 연산자: ^` |
| `QUIT` | `OK BYE` → 서버가 `close()` |
| 그 외 | `ERR 알 수 없는 명령: ...` |

```python
def dispatch(self, line):                        # 네트워크와 무관한 순수 함수 → 테스트 쉬움
    command, _, arg = line.strip().partition(" ")   # "ECHO 안녕" → "ECHO", " ", "안녕"
    command = command.upper()
    if command == "TIME": return "OK " + datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    if command == "CALC": return "OK " + self.calc(arg)   # calc는 split()으로 직접 파싱 (eval 금지!)
    ...
    return f"ERR 알 수 없는 명령: {command}"

def handle_client(self, conn, addr):             # 읽기 → 디스패치 → 응답 반복
    with conn:
        reader = LineReader(conn)
        while (line := reader.read_line()) is not None:
            reply = self.dispatch(line)
            send_line(conn, reply)
            if reply == "OK BYE": break
```
- 클라이언트: `socket.create_connection((host, port), timeout=5)` = socket + connect 한 번에 → `send_line` 후 `read_line`

---

## 4. 실무 예제 — 사내 웹서버 아침 헬스체크 (`homework/work1/health_check.py`)

> 상황: `requests` 설치 금지 서버에서 **socket만으로** 서버 목록의 상태 코드·응답 시간 점검

| 판정 | 조건 |
|---|---|
| **UP** | 상태 코드 200~399 |
| **WARN** | 400~599 (서버는 살아 있지만 페이지 오류) |
| **DOWN** | DNS 실패 / 연결 거부 / 시간 초과 (응답 자체를 못 받음) |

```python
# 응답 첫 줄만 읽기 = LineReader와 같은 원리 (구분자만 \r\n)
buffer = b""
while b"\r\n" not in buffer:
    data = sock.recv(1024)
    if not data: raise ConnectionError
    buffer += data
status_line = buffer.split(b"\r\n", 1)[0].decode()   # "HTTP/1.0 200 OK"
code = int(status_line.split(" ", 2)[1])              # 200

# 예외 처리 순서: 자식 예외 먼저, OSError는 맨 마지막 (gaierror/timeout/Refused 모두 OSError의 자식)
except socket.gaierror:         note = "DNS 실패"
except ConnectionRefusedError:  note = "연결 거부 (서버 꺼짐/포트 닫힘)"
except socket.timeout:          note = "시간 초과"
except (OSError, ValueError) as e: note = "오류: " + str(e)
```
- 테스트: 다른 터미널에서 `python -m http.server 8080` 띄운 뒤 실행 → `time.perf_counter()`로 ms 측정

---

## ✅ 확인 질문 정답

| 질문 | 답 |
|---|---|
| `SOCK_STREAM`은 TCP? UDP? | **TCP** (UDP는 `SOCK_DGRAM`) |
| `recv()`가 `b''`를 돌려주면? | 상대가 **연결을 끊음** |
| 혼자 실습할 때 서버 주소는? | `127.0.0.1` (localhost) |
| 클라이언트에 `bind()`가 없는 이유? | OS가 **임시 포트를 자동 배정** |
| 같은 포트로 서버 2개 띄우면? | `Address already in use` 오류 |
| 두 번째 클라이언트가 기다리는 이유? | 서버가 첫 손님의 `handle_client` 루프 안에 있어서 `accept()`를 못 함 |
| `len("네트워크".encode())` | **12** (4글자 × 3바이트) |
| `recv(5)`로 한글을 받으면? | 글자 중간에서 잘려 **decode 오류** |
| HTTP는 어느 방식? | 헤더는 **구분자**(`\r\n`, 빈 줄로 헤더 끝) + 본문은 **길이**(`Content-Length`) — 둘 다 사용 |

---

## 🧭 전체 흐름 한눈에 보기

```python
# =====================================================================
# 오늘 배운 전체 흐름: "소켓 한 줄 → Echo 서버 → 나만의 프로토콜 명령어 서버"
#   실행: python flow.py   (서버를 스레드로 띄우고 클라이언트가 바로 접속해 테스트)
#   외부 패키지 없음 — socket, struct, threading(데모용), datetime 만 사용
# =====================================================================
import socket
import struct
import threading
from datetime import datetime

HOST, PORT = "127.0.0.1", 9001   # 127.0.0.1 = 나 자신(루프백) / 다른 PC 허용은 "0.0.0.0"
ENCODING = "utf-8"               # 네트워크엔 bytes 만! str ↔ bytes 는 UTF-8 로 변환
HEADER = struct.Struct("!I")     # 길이 헤더: ! = 빅엔디안(네트워크 순서), I = 4바이트 부호 없는 정수


# ---------------------------------------------------------------------
# [1] 내 네트워크 정보 — 소켓 = IP + 포트
# ---------------------------------------------------------------------
def get_local_ip() -> str:
    """UDP 소켓으로 8.8.8.8 에 connect() 만 하면 OS가 '나갈 랜카드(IP)'를 정해 준다.
    UDP 는 connect() 해도 실제 패킷을 보내지 않음 → getsockname()[0] 이 내 IP"""
    try:
        with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
            s.connect(("8.8.8.8", 80))
            return s.getsockname()[0]          # (내 IP, 임시 포트) 중 IP
    except OSError:                            # 인터넷 없으면 루프백
        return "127.0.0.1"


def is_private_ip(ip: str) -> bool:
    """RFC 1918 사설 대역 판별 — 앞 두 옥텟만 필요하므로 나머지는 *_ 로 버림"""
    a, b, *_ = map(int, ip.split("."))
    return a == 10 or (a == 172 and 16 <= b <= 31) or (a == 192 and b == 168)


# ---------------------------------------------------------------------
# [2] requests.get() 뒤에서 일어나는 일 — DNS → connect → sendall → recv → close
# ---------------------------------------------------------------------
def raw_http_get(host: str, path: str = "/", port: int = 80) -> str:
    ip = socket.gethostbyname(host)                          # ① DNS: 도메인 → IP
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:   # IPv4 + TCP
        sock.settimeout(5)                                   # 무한 대기 방지
        sock.connect((ip, port))                             # ② 3-way Handshake (주소는 튜플!)
        request = (                                          # ③ HTTP 요청 = 그냥 문자열
            f"GET {path} HTTP/1.1\r\n"                       #    요청 줄 (path 는 "/" 로 시작)
            f"Host: {host}\r\n"                              #    헤더 (키: 값)
            f"Connection: close\r\n"                         #    응답 후 서버가 끊도록 → recv 가 b'' 받음
            f"\r\n"                                          #    빈 줄 = 헤더 끝
        )
        sock.sendall(request.encode(ENCODING))               #    str → bytes, 끝까지 전송
        chunks = []
        while True:                                          # ④ 응답은 여러 조각으로 옴 → 반복 수신
            data = sock.recv(4096)
            if not data:                                     #    b'' = 상대가 연결 종료(EOF)
                break
            chunks.append(data)
    return b"".join(chunks).decode(ENCODING, errors="replace")   # ⑤ with 끝 → close()


# ---------------------------------------------------------------------
# [3] 프로토콜 — TCP 는 스트림(경계 없음) → 메시지 끝을 표시하는 규칙이 필요
# ---------------------------------------------------------------------
# 방법 1) 구분자(\n): 단순·사람이 읽기 쉬움 / 본문에 \n 있으면 곤란
def send_line(sock: socket.socket, text: str) -> None:
    sock.sendall((text.replace("\n", " ") + "\n").encode(ENCODING))   # 본문 속 \n 은 공백으로


class LineReader:
    """recv() 조각을 buffer 에 쌓다가 \n 이 나오면 한 줄씩 잘라 준다. 남은 조각은 다음 recv 와 합침"""

    def __init__(self, sock: socket.socket, bufsize: int = 1024):
        self.sock, self.bufsize, self.buffer = sock, bufsize, b""

    def read_line(self) -> str | None:
        while b"\n" not in self.buffer:
            data = self.sock.recv(self.bufsize)
            if not data:                                     # 연결 종료
                return None
            self.buffer += data
        line, self.buffer = self.buffer.split(b"\n", 1)      # 첫 \n 기준으로 둘로
        return line.decode(ENCODING, errors="replace").rstrip("\r")


# 방법 2) 길이 헤더: [4바이트 길이][본문] — 본문에 \n·바이너리가 있어도 OK
def send_msg(sock: socket.socket, text: str) -> None:
    body = text.encode(ENCODING)
    sock.sendall(HEADER.pack(len(body)) + body)              # pack(6) → b'\x00\x00\x00\x06'


def recv_exact(sock: socket.socket, n: int) -> bytes | None:
    buf = b""
    while len(buf) < n:                                      # 정확히 n 바이트 모일 때까지 반복
        chunk = sock.recv(n - len(buf))
        if not chunk:
            return None
        buf += chunk
    return buf


def recv_msg(sock: socket.socket) -> str | None:
    header = recv_exact(sock, HEADER.size)                   # (1) 4바이트 읽기
    if header is None:
        return None
    (length,) = HEADER.unpack(header)                        # (2) 길이 알아내기
    body = recv_exact(sock, length)                          # (3) 그 길이만큼 읽기
    return None if body is None else body.decode(ENCODING, errors="replace")


# ---------------------------------------------------------------------
# [4] 명령어 서버 — socket → bind → listen → accept → (read → dispatch → send) → close
# ---------------------------------------------------------------------
class CommandServer:
    COMMANDS = ("HELP", "TIME", "ECHO", "UPPER", "CALC", "QUIT")

    def __init__(self, host: str = HOST, port: int = PORT):
        self.host, self.port = host, port
        self.ready = threading.Event()                       # (데모용) 서버 준비 신호

    def calc(self, expr: str) -> str:
        """'3 + 5' 를 직접 파싱해서 계산. ★ 받은 문자열을 eval() 하면 원격 코드 실행 위험!"""
        parts = expr.split()
        if len(parts) != 3:
            raise ValueError("형식: CALC 숫자 연산자 숫자")
        a, op, b = float(parts[0]), parts[1], float(parts[2])
        ops = {"+": a + b, "-": a - b, "*": a * b}
        if op == "/":
            result = a / b                                   # b == 0 → ZeroDivisionError
        elif op in ops:
            result = ops[op]
        else:
            raise ValueError(f"지원하지 않는 연산자: {op}")
        return str(int(result)) if result == int(result) else str(round(result, 6))

    def dispatch(self, line: str) -> str:
        """디스패치: 약속된 명령 → 정해진 처리 → 정해진 응답. 네트워크와 무관한 순수 함수(테스트 쉬움)"""
        command, _, arg = line.strip().partition(" ")       # "ECHO 안녕" → ("ECHO", " ", "안녕")
        command = command.upper()
        if command == "HELP":
            return "OK 사용 가능한 명령: " + ", ".join(self.COMMANDS)
        if command == "TIME":
            return "OK " + datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        if command == "ECHO":
            return "OK " + arg
        if command == "UPPER":
            return "OK " + arg.upper()
        if command == "CALC":
            try:
                return "OK " + self.calc(arg)
            except ZeroDivisionError:
                return "ERR 0으로 나눌 수 없습니다"
            except ValueError as e:
                return f"ERR {e}"
        if command == "QUIT":
            return "OK BYE"
        return f"ERR 알 수 없는 명령: {command}"

    def handle_client(self, conn: socket.socket, addr: tuple) -> None:
        """conn = accept() 가 돌려준 '손님 전용' 연결 소켓. 대화는 항상 conn 으로"""
        print(f"[접속] {addr[0]}:{addr[1]}")                 # addr = 손님의 (IP, 임시 포트)
        with conn:                                           # 끝나면 자동 close
            reader = LineReader(conn)
            while True:                                      # 안쪽 while = 한 손님과 계속 대화
                line = reader.read_line()
                if line is None:                             # 클라이언트가 끊음
                    break
                reply = self.dispatch(line)
                print(f"  {line!r:<16} → {reply!r}")
                send_line(conn, reply)
                if reply == "OK BYE":                        # QUIT → 서버가 먼저 끊기
                    break
        print(f"[종료] {addr[0]}:{addr[1]}")

    def serve_forever(self, max_clients: int | None = None) -> None:
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as server:   # 리스닝 소켓
            server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)    # 재시작 시 '포트 사용 중' 방지
            server.bind((self.host, self.port))              # 이 IP:포트를 쓰겠다고 OS 에 등록
            server.listen()                                  # LISTENING 시작 (netstat 으로 확인)
            print(f"[서버] {self.host}:{self.port} 대기 중")
            self.ready.set()
            served = 0
            while max_clients is None or served < max_clients:   # 바깥 while = 손님을 계속 받기
                conn, addr = server.accept()                 # ★ blocking: 손님 올 때까지 멈춤
                self.handle_client(conn, addr)               # 한 번에 한 명만 처리 (다중 접속은 스레드로)
                served += 1


# ---------------------------------------------------------------------
# [5] 명령어 클라이언트 — socket → connect → (send_line → read_line) → close
# ---------------------------------------------------------------------
class CommandClient:
    def __init__(self, host: str = HOST, port: int = PORT):
        self.sock = socket.create_connection((host, port), timeout=5)   # socket() + connect() 한 번에
        self.reader = LineReader(self.sock)
        print(f"[연결] 내 임시 포트 {self.sock.getsockname()[1]} → {host}:{port}")  # bind 없음 → OS 가 자동 배정

    def request(self, line: str) -> str | None:
        send_line(self.sock, line)                           # 요청 한 줄 (\n 으로 끝)
        return self.reader.read_line()                       # 응답 한 줄

    def close(self) -> None:
        self.sock.close()                                    # 4-way 종료 시작


# ---------------------------------------------------------------------
# [6] 실행 데모 — 서버를 스레드로 띄우고 클라이언트로 테스트 케이스 확인
#     (실제 수업: 터미널 A 서버 / 터미널 B 클라이언트 / 터미널 C netstat -an | findstr 9001)
# ---------------------------------------------------------------------
if __name__ == "__main__":
    ip = get_local_ip()
    print(f"내 IP: {ip}  사설 IP? {is_private_ip(ip)}  → 소켓 예시 {ip}:{PORT}\n")

    print(f"'안녕' 글자 수 {len('안녕')} / 바이트 수 {len('안녕'.encode())}  (한글 1자 = UTF-8 3바이트)")
    print(f"길이 헤더 예: HEADER.pack(6) = {HEADER.pack(6)!r}\n")

    srv = CommandServer()
    t = threading.Thread(target=srv.serve_forever, kwargs={"max_clients": 1}, daemon=True)
    t.start()
    srv.ready.wait()                                         # 서버가 먼저 떠 있어야 connect 가능

    client = CommandClient()
    for cmd in ["HELP", "TIME", "ECHO 안녕", "UPPER hello",
                "CALC 10 / 4", "CALC 1 / 0", "CALC 3 ^ 2", "hello", "QUIT"]:
        print(f"> {cmd:<12} ⇒ {client.request(cmd)}")
    client.close()
    t.join()

    # raw_http_get("example.com") 은 인터넷이 될 때 직접 실행해 보기:
    # header, _, body = raw_http_get("example.com").partition("\r\n\r\n")
    # print(header)    # HTTP/1.1 200 OK ... Content-Length ...
```
