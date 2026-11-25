# 261125 FastAPI 시작 — 웹 서비스 기초 · 마이크로 프레임워크 · LAB 0 라우팅 · LAB 1 DB(ORM)

> 목표: 어제까지 만든 **소켓 서버(bind → listen → accept)** 를 이제 **uvicorn + FastAPI** 가 대신 해 주는 웹 서버로 옮기고, 메모 앱을 DB 와 연결한다
> 흐름: LAB 4→5 복습 → 웹의 역사 · 프론트/백 → 인터넷 · URL · HTTP → 브라우저 저장(쿠키 · 세션) → 프레임워크 · FastAPI · REST → LAB 0 (라우팅 · 템플릿 · 매개변수) → LAB 1 (ORM · 모델/스키마, STEP 2 까지)
> 파일: `labs/student/lab0_start/main.py` · `templates/home.html` · `labs/student/lab1_db/main.py`
> 실행: `uvicorn main:app --reload` → `http://127.0.0.1:8000/docs`

---

## 📌 오늘의 키워드

| 키워드 | 한 줄 정리 |
|---|---|
| **클라이언트 / 서버** | 요청하는 쪽(주로 웹 브라우저) / 요청을 받아 처리·응답하는 쪽 (웹 서버: NGINX, Apache) |
| **URL → DNS → IP → 포트** | 주소에서 도메인 추출 → DNS 가 IP 를 알려 줌 → 그 컴퓨터의 **문 번호(포트)** 로 들어감 (HTTP 80, HTTPS 443) |
| **HTTP** | 웹에서 데이터를 주고받는 규칙. **요청(Request) ↔ 응답(Response)** |
| **프론트엔드 / 백엔드** | 캐셔(입력 받아 요청, 결과 보여주기) / 바리스타(요청대로 데이터 처리, 결과 응답) |
| **쿠키 · 웹 스토리지 · 세션** | 브라우저에 저장(4KB, 요청마다 자동 전송) / 브라우저에 저장(~10MB, 자동 전송 X) / **서버**가 사용자 상태를 기억 |
| **프레임워크** | 라우팅·DB·템플릿 같은 반복 기능을 미리 만들어 둔 뼈대 = **밀키트** |
| **풀스택 vs 마이크로** | Django·Spring(풀옵션 아파트) vs **Flask·FastAPI**(원룸 + 내가 고른 가구) |
| **FastAPI** | Starlette(비동기) + Pydantic(검증) 기반 고성능 파이썬 API 프레임워크 |
| **uvicorn** | 실제로 **TCP 8000 포트를 열고** HTTP 요청을 받아 FastAPI 에 넘겨주는 **ASGI 서버** |
| **ASGI** | 서버(uvicorn)와 앱(FastAPI)이 **비동기**로 대화하는 표준 규격 (콘센트 규격) |
| **비동기(async)** | 기다리는 동안 다른 요청 처리 → LLM 처럼 응답이 느린 AI 서비스에서 중요 |
| **REST / RESTful** | 주소는 **명사(자원)**, 행위는 **HTTP 메서드**(GET·POST·PUT·DELETE) / 그 원칙을 잘 지킨 상태 |
| **라우팅 · 데코레이터** | `@app.get("/about")` = "GET /about 요청이 오면 이 함수 실행" |
| **자동 문서화** | 타입 힌트 + 데코레이터를 읽어 `/docs`(Swagger UI) · `/redoc` 자동 생성 |
| **Jinja2 템플릿** | HTML 의 `{{ 변수 }}` 자리를 파이썬 값으로 채움 (`{{ }}` = 머스태시(Mustache, 콧수염) 표기법) |
| **경로 / 쿼리 매개변수** | `/hello/{name}` 의 name / `?age=20` 의 age |
| **422** | 타입 힌트·스키마 검증 실패 → **함수 실행 전에** 거절 |
| **보일러플레이트** | 기능과 상관없이 매번 똑같이 쓰는 기본 틀 코드 → 프레임워크가 줄여 줌 |
| **ORM** | 클래스 ↔ 테이블을 연결해 **SQL 없이** 파이썬 객체로 DB 를 다룸 (SQLAlchemy) |
| **모델 vs 스키마** | 모델 = **DB 에 저장되는 모양** (SQLAlchemy) / 스키마 = **HTTP 로 오가는 JSON 모양** (Pydantic) |
| **engine · SessionLocal · Base** | DB 연결 풀 / 요청마다 세션 찍어내는 공장 / 모든 모델의 부모 |
| **Depends(get_db)** | 의존성 주입 — "필요한 걸 선언하면 FastAPI 가 준비해 줌" (요청마다 세션 열고 닫기) |

---

## 1. 복습 — LAB 4 → LAB 5 무엇이 바뀌었나 (코드 비교)

> 한 줄 요약: **"스레드끼리 서로 모르는 1:1 서버" → "스레드끼리 접속자 목록을 공유해 서로에게 말을 전하는 1:N 서버"**

| # | 비교 | LAB 4 `threaded_echo_server.py` | LAB 5 `chat_server.py` |
|---|---|---|---|
| ① | bind 주소 | `127.0.0.1` (나만) | `0.0.0.0` + `get_local_ip()` (교실 다른 PC) |
| ② | 공유 자원 | `self.active = 0` (숫자) | `self.clients = {conn: 닉네임}` (dict) |
| ③ | Lock 쓰는 곳 | `_change_active` 1곳 | `register` · `remove` · `nicknames` · `broadcast`(복사) |
| ④ | 데이터 단위 | `recv(1024)` bytes 그대로 | `read_line()` / `send_line()` → 명령어(`/list`, `/quit`) 해석 |
| ⑤ | 보내는 대상 | `conn.sendall(data)` → **나에게만** | `for conn in targets` → **전원** |
| ⑥ | 접속 절차 | 없음 (바로 echo) | `NICK?` → `OK`/`ERR` → 입장 알림 |
| ⑦ | 종료 정리 | `close()` + `active -1` | `remove()` + 퇴장 broadcast + send 실패 손님도 `remove` |
| ⑧ | idle timeout | `conn.settimeout(60)` | 없음 (채팅은 가만히 있어도 유지) |
| ⑨ | 클라이언트 | 보내고 → 받기 (스레드 1개) | 메인 `input→send` + 수신 스레드 `recv→print` + `Event` |

```python
# LAB 4: 받은 걸 '보낸 사람'에게만                # LAB 5: 공유 목록을 복사해 '전원'에게
data = conn.recv(1024)                            with self.lock:
conn.sendall(data)                                    targets = list(self.clients)   # lock 은 복사할 때만
                                                  for c in targets:                  # send 는 lock 밖
                                                      send_line(c, text)
```

**핵심 차이 3가지**
1. **공유 자원이 "숫자" → "연결 목록"** : 목록이 있어야 남의 소켓을 찾아 보낼 수 있다 = broadcast 의 전제
2. **응답 방향이 "나에게" → "모두에게"** : 내 스레드가 **남의 소켓에 send** → Lock 이 더 많이 필요
3. **요청-응답 → 푸시(push)** : 내가 안 보내도 메시지가 오므로 클라이언트에 **수신 전용 스레드** 필요

> 🔗 오늘과의 연결: 이 `bind → listen → accept → 스레드` 를 **uvicorn 이 대신** 해 주고, 우리는 "어떤 URL → 어떤 함수" 만 쓴다

---

## 2. 웹 서비스는 어떻게 바뀌어 왔나

```
CGI (요청마다 프로세스)  →  스레드(일꾼)를 붙인 서버  →  2007 스마트폰 → 모바일 폭발
   →  앱용 · 웹용 서버를 따로 개발  →  "API(인터페이스) 하나로 기능을 만들고 웹·앱 각각의 주소에 뿌리자"
   →  프론트엔드 / 백엔드 분리  →  지금: Agent 등장으로 경계가 허물어지는 중
```

| 역할 | 카페 비유 | 하는 일 |
|---|---|---|
| **프론트엔드** | 캐셔 | 사용자에게 입력을 받아 **백엔드에 요청** → 받은 결과를 **사용자에게 출력** |
| **백엔드** | 바리스타 | 요청 내용에 따라 **데이터 처리** (DB 등) → 결과를 **프론트엔드에 응답** |

- 처음엔 주인 혼자(한 서버가 다) → 손님이 몰리자 역할 분리
- 앞으로는 프론트·백을 **모두** 알아야 하고, 코드 실력만큼 **도메인(업무) 이해**가 중요하다

---

## 3. 인터넷 · 서버 · HTTP

```
브라우저에 URL 입력  https://www.naver.com:443/path
  ① 도메인 추출 → ② DNS 에 질문 → IP 주소 받음 (전화번호·회사 주소 같은 것)
  ③ IP 로 서버 찾아감 → ④ 포트(문 번호)로 입장 (HTTP 80 · HTTPS 443 · FTP 21, 기본 포트는 생략 가능)
  ⑤ HTTP 요청 → 서버 처리 → HTTP 응답
```

- **인터넷** = 전 세계 컴퓨터를 연결한 네트워크 (친구 집에 안 가고 파일을 받아오는 시스템)
- 하드웨어가 아니라 **역할**로 구분: 요청하면 클라이언트, 응답하면 서버
- **웹 서버**(NGINX, Apache): 정적 데이터(이미지·HTML) 담당 / **WAS·앱 서버**: 동적 처리(DB 조회 등) — 오늘 만드는 FastAPI 가 이쪽

---

## 4. 데이터는 어디에 저장하나 — 쿠키 · 웹 스토리지 · 세션

> 서버와 통신하는 이유 = **여러 클라이언트가 공유할 데이터가 서버에 있기 때문**. 나만 쓸 데이터는 브라우저에 저장해도 된다

| | 쿠키 | 로컬 스토리지 | 세션 스토리지 | 서버 세션 |
|---|---|---|---|---|
| 저장 위치 | 브라우저 | 브라우저 | 브라우저 | **서버** |
| 용량 | ~4KB | ~10MB | ~10MB | 서버 메모리/DB |
| 요청 시 자동 전송 | **O** | X | X | 쿠키(세션 ID)로 식별 |
| 수명 | 만료 시간 지정 | 지울 때까지 | **탭 닫으면 삭제** | 로그아웃·만료 |
| 예시 | "오늘 하루 안 보기" | 설정값 | 임시 입력 | 로그인 상태 |

- 쿠키 보안 옵션: **HttpOnly**(JS 접근 차단 → XSS 방지) · **Secure**(HTTPS 에서만 전송)
- **세션이 나온 이유**: HTTP 는 상태를 기억 못함(Stateless) → 쿠키에 정보를 넣었더니 **노출 문제** → 서버가 세션을 만들고 브라우저엔 **식별용 문자열만** 줌
- **세션 트래킹**: 그 세션이 계속 유지되고 있는지 추적·확인하는 것 (LAB 2 로그인에서 사용)

---

## 5. 프레임워크 — 풀스택 vs 마이크로

| 구분 | 풀스택 프레임워크 | 마이크로 프레임워크 |
|---|---|---|
| 비유 | 풀옵션 아파트 | 원룸 + 내가 고른 가구 |
| 대표 | Django, Spring | **Flask, FastAPI** |
| 제공 범위 | 웹 개발 기능 전부 | 요청·응답 처리 핵심만 (나머지는 라이브러리로 조립) |
| 학습 난이도 | 높음 | **낮음** (빠르게 시작) |
| 문제 해결 | 내부가 커서 원인 찾기 어려움 | 대부분 내 코드라 찾기 쉬움 |

> ⚠️ "풀스택 프레임워크"의 풀스택 = **기능을 다 갖췄다**는 뜻 (프론트+백 다 하는 "풀스택 개발자"와 다름)

- **AI 서비스에 Flask·FastAPI 를 쓰는 가장 큰 이유**: OpenAI, LangChain 같은 **파이썬 라이브러리를 구조 변경 없이 바로** 불러 쓸 수 있다
- 실무: MSA(마이크로서비스), 빠른 시제품(프로토타입)에 활용

```python
# Flask (python app.py → :5000)                # FastAPI (uvicorn main:app --reload → :8000)
from flask import Flask                         from fastapi import FastAPI
app = Flask(__name__)                           app = FastAPI()

@app.route("/hello")                            @app.get("/hello")          # 메서드가 데코레이터 이름에
def hello():                                    def hello():
    return {"message": "안녕하세요!"}               return {"message": "안녕하세요!"}
app.run(debug=True)                             # → /docs 에 API 문서 자동 생성
```

---

## 6. FastAPI · ASGI · RESTful

### FastAPI 5가지 특징

| 특징 | 핵심 | 비유 |
|---|---|---|
| 높은 성능 | Starlette + Uvicorn **비동기** | 음식 기다리는 동안 다른 테이블 주문 받는 직원 |
| 간편한 문법 | 데코레이터 `@app.get` | 함수 위에 붙이는 "이 주소 담당" 명찰 |
| 자동 문서화 | Swagger UI(`/docs`), ReDoc(`/redoc`) | 요리하면 메뉴판이 저절로 인쇄 |
| 타입 검증 | **Pydantic** 이 요청 데이터 검사·변환 | 입구의 신분증 확인 요원 |
| 확장 | DB·인증·배포를 라이브러리로 연결 | 꽂아 쓰는 확장 부품 |

- **ASGI**: uvicorn(서버) ↔ FastAPI(앱) 비동기 대화 규격. 내부적으로 `scope`(봉투 겉면 정보: 경로·메서드·헤더) · `receive`(편지 꺼내 읽기) · `send`(답장 보내기) 3가지로 통신 → 이것을 감싼 것이 `Request` 객체
- **AI 서비스에서 비동기가 중요한 이유**: LLM API 는 응답에 몇 초씩 걸림 → 그동안 다른 사용자 요청을 받아야 서비스가 **멈춘 것처럼 보이지 않는다**

### RESTful API

> 정의: 클라이언트와 서버가 **정해진 규칙**에 따라 데이터를 주고받는 방식 (식당 메뉴판 형식대로 주문하기)

| ❌ 주소에 행동 | ✅ RESTful (명사 주소 + 메서드) | CRUD |
|---|---|---|
| `/createMemo` | `POST /memos/` | Create |
| `/getMemos` | `GET /memos/` | Read |
| `/updateMemo?id=1` | `PUT /memos/1` | Update |
| `/deleteMemo?id=1` | `DELETE /memos/1` | Delete |

- 항상 확인할 3가지: **메서드 · 경로 · 상태 코드** → `200 OK` 성공 / `404` 없음 / `422` 검증 실패 / `401` 인증 필요
- **무상태성(Stateless)**: 서버는 이전 요청을 기억하지 않음 → 각 요청이 독립적

### 이번 과정 패키지

| 패키지 | 역할 |
|---|---|
| `fastapi` | 웹 API 프레임워크 |
| `uvicorn[standard]` | ASGI 서버 (실제 실행기) |
| `jinja2` | HTML 템플릿 엔진 |
| `sqlalchemy` | ORM |
| `pymysql` · `cryptography` | MySQL 드라이버 · MySQL 8 인증 처리 |
| `passlib[bcrypt]` · `bcrypt` | 비밀번호 해싱 (LAB 2) |
| `itsdangerous` | 세션 쿠키 서명·위조 검증 (LAB 2) |
| `httpx` | 비동기 HTTP 클라이언트 (외부 API 호출·테스트) |

> 선택 기준: **비동기 성능** + **검증된 호환성** (uvicorn = FastAPI 공식 기본, httpx = 비동기에서 안 멈춤)

---

## 7. 앱 전체 구조 (LAB 0 ~ 5 로 완성할 그림)

```
브라우저 (home.html · fetch)
   │  HTTP 요청 / HTML·JSON 응답          ← 어제까지의 TCP 소켓 위에서 HTTP 가 오감
   ▼
uvicorn :8000  (TCP LISTEN = 우리가 짰던 bind·listen·accept)
   ▼
FastAPI app  ── 라우팅 · 검증(Pydantic) · Depends · Jinja2
   ▼
SQLAlchemy (ORM 모델)
   ▼  SQL (TCP 3306)
MySQL  my_memo_app
```

| LAB | 주제 | 오늘 |
|---|---|---|
| 0 | 라우팅 · 템플릿 · 매개변수 | ✅ |
| 1 | DB 연결 · 메모 CRUD | STEP 2 까지 |
| 2 | 회원가입 · 로그인 · 세션 | |
| 3 | 내 메모만 보기 (외래 키) | |
| 4 | 화면 붙이기 (fetch) | |
| 5 | 예외 처리 · 마무리 | |

---

## 8. LAB 0 — FastAPI 시작하기 (`lab0_start`)

> 학습 목표: `uvicorn main:app --reload` 로 실행 / **JSON API vs HTML 페이지** 구분 / 경로·쿼리 매개변수를 타입 힌트로 받기

```bash
uvicorn main:app --reload
#        main = main.py 파일,  app = 그 안의 FastAPI 객체,  --reload = 저장하면 자동 재시작(개발용)
# http://127.0.0.1:8000/  /about  /hello/네트?age=20  /docs
python check_lab.py
```

**요청 하나가 함수까지 가는 길**
```
브라우저 GET /about → uvicorn → FastAPI 라우팅 표(/ → read_root, /about → about, /hello/{name} → hello)
  → about() 실행 → return dict → JSON 변환 → 200 OK (application/json)
  ※ read_root 는 TemplateResponse → HTML (text/html)
```

| STEP | 경로 | 반환 | 포인트 |
|---|---|---|---|
| 1 | `GET /about` | `{"message": ...}` | dict 를 return 하면 **자동 JSON** |
| 2 | `GET /` | `TemplateResponse(request, "home.html", {"app_name": ...})` | dict 의 **키 = HTML 의 `{{ 변수 }}`**, `request` 필수 |
| 3 | `GET /hello/{name}?age=20` | `{"greeting": ..., "age": 20}` | `{name}` = 경로, 나머지 매개변수 = 쿼리, `int` 아니면 **422** |
| 도전 | `GET /health` | `{"status": "ok"}` | 헬스 체크 |

```
http://  127.0.0.1  :8000  /hello/네트  ?age=20
프로토콜   호스트(IP)   포트    경로{name}   쿼리 매개변수
```

---

## 9. LAB 1 — DB 연결과 메모 CRUD (`lab1_db`, STEP 2 까지 진행)

> 학습 목표: **모델(테이블)과 스키마(요청/응답 모양)를 구분** / `Depends(get_db)` 로 요청마다 세션 열고 닫기 / CRUD ↔ HTTP 메서드

### DB 접속 URL
```
mysql+pymysql :// hyundai:hyundai @ localhost:3306 / my_memo_app ?charset=utf8mb4
DB 종류+드라이버    계정:비번          서버:포트         DB 이름        한글·이모지
```
- 처음 한 번: `mysql -u root -p < setup_mysql.sql` (DB · 계정 생성)
- `engine`(연결 풀, `pool_pre_ping` = 끊긴 연결 자동 복구) → `SessionLocal`(세션 공장) → `Base`(모델의 부모)

### ORM — 클래스 1개 = 테이블 1개
```
class Memo(Base)                  memo 테이블
  __tablename__ = "memo"          ┌────┬────────┬──────────┐
  id      Column(Integer, PK)  →  │ id │ title  │ content  │   객체 1개 = 행 1개
  title   Column(String(100))     │ 1  │ 장보기 │ 우유,계란 │   속성 = 컬럼
  content Column(String(1000))    └────┴────────┴──────────┘
                     Base.metadata.create_all() 이 테이블 생성
```
- 등장 배경: 코드 안에 SQL 문자열을 섞으면 오타를 실행 전까지 모르고, DB 를 바꾸면 쿼리를 전부 고쳐야 함(패러다임 불일치) + **SQL 인젝션 기본 방어**
- 참고: SQLAlchemy 2.0 최신 문법은 `class Base(DeclarativeBase): pass` (수업 코드는 `declarative_base()`)

### 모델 vs 스키마 — 둘은 다르다!

```
요청 JSON ─▶ MemoCreate ─▶ Memo(...) ─▶ DB 행 ─(refresh: id 채움)─▶ MemoOut ─▶ 응답 JSON
{"title","content"}  Pydantic 검증   ORM 모델    INSERT/commit        response_model   {"id","title",...}
└────── HTTP 세계 (스키마 = 입출구 검문소) ──────┘└── DB 세계 (모델) ──┘
          content 누락 → 422
```

| 스키마 | 용도 | 필드 |
|---|---|---|
| `MemoCreate` | 생성 요청 | `title: str`, `content: str` (둘 다 필수) |
| `MemoUpdate` | 수정 요청 | `str \| None = None` (일부만 보내도 됨) |
| `MemoOut` | 응답 | `id, title, content` + `from_attributes=True` (ORM 객체 → JSON) |

### 다음 시간 (STEP 3 ~ 7) 미리 보기

| STEP | 내용 |
|---|---|
| 3 | `get_db()` : `db = SessionLocal()` → `try: yield db` → `finally: db.close()` |
| 4 | `POST /memos/` : `db.add` → `commit` → `refresh` (id 채움) |
| 5 | `GET /memos/` : `db.query(Memo).all()` |
| 6 | `PUT /memos/{id}` : 없으면 **404**, None 아닌 값만 수정 → commit |
| 7 | `DELETE /memos/{id}` : 없으면 **404**, `db.delete` → commit |

---

## 10. 내 코드 체크 포인트

| 파일 | 문제 | 수정 |
|---|---|---|
| `lab0_start/main.py` STEP 3 | `{"greeting": f"안녕하세요 {name}님!, 'age': {age}"}` → age 가 **문자열 안에** 들어가 키가 하나뿐 → `check_lab` 실패 (쉼표 위치도 다름) | `{"greeting": f"안녕하세요, {name}님!", "age": age}` |
| `lab0_start/main.py` | `from datetime import datetime` 이 **파일 맨 아래** — 요청 시점엔 이미 import 돼서 동작은 하지만 읽기 어렵고 위험 | 파일 **맨 위** import 로 이동 |
| `lab1_db/main.py` | STEP 3~7 `raise NotImplementedError` 그대로 → `/memos/` 호출 시 500 | 다음 시간 완성 (위 표 참고) |
| `lab1_db/templates/home.html` | LAB 0 에서 추가한 `{{ time_now }}` · `/health` 는 LAB 1 폴더엔 없음 | 폴더마다 독립이므로 필요하면 다시 추가 |

---

## ✅ 확인 질문

| 질문 | 답 |
|---|---|
| uvicorn 과 FastAPI 의 역할 차이? | uvicorn = 포트 열고 요청 받는 **서버** / FastAPI = URL 을 함수에 연결하는 **앱(프레임워크)** |
| `/hello/네트?age=abc` 를 호출하면? | `age: int` 검증 실패 → 함수 실행 **전에** **422** |
| `/docs` 는 누가 만들었나? | 타입 힌트 · 데코레이터를 읽어 FastAPI 가 **자동 생성** |
| 템플릿에 값을 넘길 때 이름 규칙? | `TemplateResponse` 의 dict **키 이름 = HTML 의 `{{ 변수 }}` 이름** |
| 모델과 스키마를 왜 나누나? | DB 에 저장할 모양 ≠ HTTP 로 주고받을 모양 (예: 비밀번호 해시는 저장하되 응답엔 절대 X) |
| `from_attributes=True` 가 없으면? | ORM 객체를 응답으로 변환 못해 `ResponseValidationError` |
| `/deleteUser` 가 RESTful 하지 않은 이유? | 주소에 동사 → `DELETE /users/1` 처럼 **명사 주소 + 메서드** |

---

## 🧭 전체 흐름 한눈에 보기

> `main.py` + `templates/home.html` 로 LAB 0 → LAB 1 전체 실행 (STEP 3~7 은 다음 시간 미리 보기 포함)
> SQLite 로 바꿔 실행 확인 완료: `DATABASE_URL=sqlite:///./test.db uvicorn main:app --reload`

```python
# =====================================================================
# 오늘 배운 전체 흐름: LAB 0 (라우팅 · 템플릿 · 매개변수) → LAB 1 (DB 연결 · 모델 · 스키마 · CRUD)
#   실행 : uvicorn main:app --reload      (main = main.py,  app = 아래 FastAPI 객체)
#   확인 : http://127.0.0.1:8000/docs     (Swagger UI 자동 문서 → Try it out 으로 직접 호출)
#   필요 : pip install fastapi uvicorn jinja2 sqlalchemy pymysql cryptography
#          templates/home.html  (같은 폴더 안 templates 폴더)
# =====================================================================
import os
from datetime import datetime

from fastapi import Depends, FastAPI, HTTPException, Request
from fastapi.templating import Jinja2Templates
from pydantic import BaseModel, ConfigDict
from sqlalchemy import Column, Integer, String, create_engine
from sqlalchemy.orm import Session, declarative_base, sessionmaker

# ---------------------------------------------------------------------
# [0] 앱 준비 — 미리 만들어 두는 두 가지 환경
#   uvicorn 이 TCP 8000 포트를 열고(bind → listen → accept 를 대신 해 줌)
#   들어온 HTTP 요청을 이 app 객체에 넘긴다 (ASGI 규격으로 비동기 대화)
# ---------------------------------------------------------------------
app = FastAPI(title="마이 메모 앱")                      # 경로(URL)들을 등록할 웹 앱 객체
templates = Jinja2Templates(directory="templates")       # templates/ 의 HTML 에 {{ 변수 }} 를 채워 주는 도우미


# =====================================================================
# LAB 0 — 라우팅: "어떤 메서드 + 어떤 URL 이면 → 어떤 함수"
# =====================================================================

# [STEP 1] JSON API — dict 를 return 하면 FastAPI 가 JSON 으로 바꿔 200 OK 로 보낸다
@app.get("/about")                                       # GET /about 요청이 오면 아래 함수 실행 (데코레이터 = "이 주소 담당" 명찰)
async def about():
    return {"message": "이것은 마이 메모 앱의 소개 페이지입니다."}


# [STEP 2] HTML 페이지 — TemplateResponse(request, 파일, {넘길 값}) → text/html
@app.get("/")
async def read_root(request: Request):                   # Request: 요청 정보(주소·헤더·쿠키…)를 담은 객체, 템플릿 렌더링에 필수
    return templates.TemplateResponse(
        request,
        "home.html",
        {
            "app_name": "마이 메모 앱",                    # dict 의 '키 이름' = HTML 의 {{ app_name }}
            "time_now": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),   # (도전) 현재 시간 넘기기
        },
    )


# [STEP 3] 경로 매개변수 {name} + 쿼리 매개변수 ?age=20
#   /hello/네트?age=20  →  name="네트" (경로에서),  age=20 (쿼리 문자열에서)
#   타입 힌트(int)로 자동 변환·검증 → ?age=abc 면 함수 실행 전에 422 로 거절
@app.get("/hello/{name}")
async def hello(name: str, age: int | None = None):      # 경로에 없는 매개변수 = 쿼리 매개변수, 기본값 None = 선택
    return {"greeting": f"안녕하세요, {name}님!", "age": age}   # ★ age 는 문자열 안이 아니라 '별도 키'로


# (도전) 헬스 체크 — 서버가 살아 있는지 확인하는 가장 작은 API
@app.get("/health")
async def health():
    return {"status": "ok"}


# =====================================================================
# LAB 1 — DB 연결 (SQLAlchemy ORM)
#   URL 구조:  mysql+pymysql :// 계정:비번 @ 호스트:포트 / DB이름 ?charset=utf8mb4
#              (DB 종류+드라이버)                                  (한글·이모지 저장)
# =====================================================================
DATABASE_URL = os.getenv(                                # 환경 변수가 있으면 그것, 없으면 기본값
    "DATABASE_URL",
    "mysql+pymysql://hyundai:hyundai@localhost:3306/my_memo_app?charset=utf8mb4",
)
engine = create_engine(DATABASE_URL, pool_pre_ping=True) # DB 와 실제로 통신하는 객체 (연결 풀) · 끊긴 연결 자동 복구
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)   # 요청마다 '작업 단위(세션)'를 찍어내는 공장
Base = declarative_base()                                # 모든 모델의 부모 — 상속하면 클래스가 테이블이 된다


# [STEP 1] 모델 = "DB 에 저장되는 모양"  (클래스 1개 = 테이블 1개, 객체 1개 = 행 1개, 속성 = 컬럼)
class Memo(Base):
    __tablename__ = "memo"                               # 실제 테이블 이름
    id = Column(Integer, primary_key=True, index=True)   # 기본 키 (AUTO_INCREMENT 로 DB 가 채움)
    title = Column(String(100))
    content = Column(String(1000))


# [STEP 2] 스키마(Pydantic) = "HTTP 로 오가는 JSON 의 모양" — 입출구 검문소
class MemoCreate(BaseModel):                             # 생성 요청: 둘 다 필수 → 빠지면 422
    title: str
    content: str


class MemoUpdate(BaseModel):                             # 수정 요청: 일부만 보내도 됨 (선택)
    title: str | None = None
    content: str | None = None


class MemoOut(BaseModel):                                # 응답: 내보낼 필드만
    model_config = ConfigDict(from_attributes=True)      # ORM 객체(memo.title …)를 그대로 넘겨도 JSON 으로 변환
    id: int
    title: str
    content: str


Base.metadata.create_all(bind=engine)                    # 모델대로 테이블 생성 (이미 있으면 그대로 둠)


# ---------------------------------------------------------------------
# ▼▼▼ 여기부터 다음 시간 (LAB 1 STEP 3~7) — 미리 보기 ▼▼▼
# ---------------------------------------------------------------------

# [STEP 3] DB 세션 의존성 — 요청마다 세션을 열어 빌려주고(yield), 응답 후 반드시 닫는다(finally)
def get_db():
    db = SessionLocal()
    try:
        yield db                                         # 라우트 함수에 db 를 빌려줌 → 응답이 끝나면 여기로 돌아옴
    finally:
        db.close()                                       # 예외가 나도 실행 → 연결이 새지 않음


def find_memo_or_404(db: Session, memo_id: int) -> Memo:
    memo = db.query(Memo).filter(Memo.id == memo_id).first()   # SELECT * FROM memo WHERE id = ? LIMIT 1
    if memo is None:
        raise HTTPException(status_code=404, detail="메모를 찾을 수 없습니다")   # 상태 코드로 실패를 알림
    return memo


# CRUD ↔ HTTP 메서드 (RESTful: 주소는 명사 /memos, 행위는 메서드로)
# [STEP 4] Create — POST /memos/
@app.post("/memos/", response_model=MemoOut)             # response_model: 응답을 MemoOut 모양으로 걸러 JSON 변환
def create_memo(memo: MemoCreate, db: Session = Depends(get_db)):   # body 는 MemoCreate 가 검증, db 는 Depends 가 주입
    new_memo = Memo(title=memo.title, content=memo.content)  # 스키마 → 모델 객체
    db.add(new_memo)                                     # INSERT 예약
    db.commit()                                          # 실제 반영
    db.refresh(new_memo)                                 # DB 가 만든 id 를 다시 읽어 옴
    return new_memo


# [STEP 5] Read — GET /memos/
@app.get("/memos/", response_model=list[MemoOut])
def list_memos(db: Session = Depends(get_db)):
    return db.query(Memo).all()                          # SELECT * FROM memo


# [STEP 6] Update — PUT /memos/{memo_id}  (없으면 404)
@app.put("/memos/{memo_id}", response_model=MemoOut)
def update_memo(memo_id: int, memo: MemoUpdate, db: Session = Depends(get_db)):
    db_memo = find_memo_or_404(db, memo_id)
    if memo.title is not None:                           # 보낸 값만 바꾼다
        db_memo.title = memo.title
    if memo.content is not None:
        db_memo.content = memo.content
    db.commit()                                          # 속성 변경 → commit = UPDATE
    db.refresh(db_memo)
    return db_memo


# [STEP 7] Delete — DELETE /memos/{memo_id}  (없으면 404)
@app.delete("/memos/{memo_id}")
def delete_memo(memo_id: int, db: Session = Depends(get_db)):
    db.delete(find_memo_or_404(db, memo_id))             # DELETE FROM memo WHERE id = ?
    db.commit()
    return {"message": "메모가 삭제되었습니다"}
```

```html
<!-- templates/home.html -->
<!DOCTYPE html>
<html lang="ko"><head><meta charset="UTF-8"><title>{{ app_name }}</title></head>
<body><h1>{{ app_name }}에 오신 것을 환영합니다!</h1><p>현재 시간은 {{ time_now }}입니다.</p></body></html>
```
