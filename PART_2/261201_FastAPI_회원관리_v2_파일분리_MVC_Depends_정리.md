# 261201 FastAPI 회원 관리 v2 — 파일 분리 · MVC · Depends(get_db) 정리

> 어제(v1) `main.py` 한 파일로 만든 회원 관리를 **역할별 파일(실무형 구조)** 로 쪼갰다.
> 기능(가입·조회·비번 수정·탈퇴)과 API 주소·화면은 v1과 **똑같다.** 바뀐 것은 **코드의 위치와 연결 방식**뿐.
> 그리고 이 구조를 **MVC** 관점으로 보고, 서버(Uvicorn)가 뒤에서 무슨 일을 하는지도 봤다.

---

## 오늘의 키워드

| 키워드 | 한 줄 정리 |
| --- | --- |
| **파일 분리 + import** | 역할별 파일로 나누고 `from app.xxx import ...` 로 연결 |
| **import 방향** | 위 → 아래 **한 방향**만 (routers → services → crud → database → config) |
| **APIRouter** | 라우트를 파일별로 나누는 "작은 app" → `@router.get(...)` |
| **include_router** | main.py에서 각 router를 app에 합침 (main.py는 "조립"만) |
| **prefix / tags / summary** | 경로 앞부분 자동 부착 / `/docs` 그룹 / `/docs` 한글 제목 |
| **include_in_schema=False** | 화면용(HTML) 경로는 `/docs`에서 숨김 |
| **의존성 주입 (DI)** | 필요한 것을 직접 만들지 않고 **밖에서 받아** 씀 |
| **Depends(get_db)** | 요청마다 FastAPI가 conn 1개 만들어 넣어 주고, 응답 후 닫아 줌 |
| **yield vs return** | yield = 넘겨주고 **멈췄다가** 응답 후 이어서 실행 (finally에서 close) |
| **환경변수 os.getenv** | 비밀번호 등 설정을 코드와 분리 (없으면 기본값) |
| **with_db=False** | DB 생성 전에는 database 없이 접속 |
| **rollback()** | 실패한 트랜잭션 취소 → 연결을 깨끗하게 (v2는 conn 공유라 중요) |
| **get_user_or_404** | "조회 → 없으면 404" 반복을 한 함수로 |
| **MessageOut** | 수정·탈퇴 응답도 모델로 → `/docs`에 응답 형식 표시 |
| **MVC** | Controller(받기) · Model(처리) · View(보여주기) 역할 분리 |
| **ASGI** | 서버(Uvicorn) ↔ 앱(FastAPI) 사이 약속 `scope · receive · send` |
| **lifespan** | 서버 시작/종료 때 1번 실행되는 채널 (init_db) |
| **스레드풀** | `def` 라우트는 요청마다 스레드에서 실행 → 요청끼리 서로 안 막힘 |

---

## 1. v1 → v2 핵심 변화 3가지

| 구분 | v1 | v2 |
| --- | --- | --- |
| 파일 | `main.py` 한 파일 | 역할별 파일 + **import** 로 연결 |
| DB 연결 | 함수마다 `with get_connection()` 직접 열고 닫음 | `conn=Depends(get_db)` → FastAPI가 **요청마다 1개** 넣어 주고 닫아 줌 |
| 라우팅 | `@app.get(...)` | `router = APIRouter()` + `@router.get(...)` → `app.include_router()` |

v1의 STEP이 파일 하나씩으로 나뉘었다.

| v1 STEP | v2 파일 | 바뀐 점 |
| --- | --- | --- |
| STEP 1 `DB_CONFIG` | `app/config.py` | 환경변수로 읽기 |
| STEP 1·2 연결·init_db | `app/database.py` | `get_db` 추가, `with_db` 매개변수 |
| STEP 3 bcrypt | `app/security.py` | 그대로 |
| STEP 4 Pydantic | `app/schemas.py` | `MessageOut` 추가 |
| STEP 5 `db_xxx` 6개 | `app/crud.py` | `db_` 떼고 **conn을 인자로** |
| STEP 6 업무 로직 | `app/services.py` | `get_user_or_404`, `rollback` 추가 |
| STEP 7 JSON API | `app/routers/api_users.py` | APIRouter |
| STEP 8 HTML 화면 | `app/routers/pages.py` | APIRouter |
| 시작 | `main.py` | lifespan + include_router |

---

## 2. 폴더 구조와 import 방향

```
v2/
├── main.py                 ← 앱 생성 · lifespan · 라우터 등록 (조립만)
├── app/
│   ├── __init__.py         ← 비어 있음 (폴더를 패키지로 인식)
│   ├── config.py           ← DB 접속 정보 (환경변수)
│   ├── database.py         ← 연결 생성 · get_db · init_db
│   ├── schemas.py          ← Pydantic (요청 검증 / 응답 형식)
│   ├── security.py         ← bcrypt
│   ├── crud.py             ← SQL만
│   ├── services.py         ← 업무 규칙 (409·404·401·400)
│   └── routers/
│       ├── __init__.py
│       ├── api_users.py    ← JSON API
│       └── pages.py        ← HTML 화면
└── templates/              ← v1과 동일
```

```
main.py ── include_router ──┬─ routers/api_users.py ─┐
   └ lifespan: init_db()    └─ routers/pages.py ─────┤   Depends(get_db) → conn
                                                     ▼
                                               services.py  ──→ security.py
                                                     ▼
                                                  crud.py   (SQL만)
                                                     ▼
                              config.py → database.py → MySQL
              schemas.py : routers · services 가 함께 사용
```

- import는 **위 → 아래 한 방향**만 (crud가 services를 import하는 일은 없다 → 순환 import 방지)
- `conn`은 라우터에서 받아 **매개변수로** services → crud 로 전달
- 실행은 **반드시 v2 폴더에서** `uvicorn main:app --reload`
  (`from app...` 와 `templates/` 를 현재 폴더 기준으로 찾음 → 다른 곳에서 실행하면 `ModuleNotFoundError: No module named 'app'`)
- 이름 주의: `app` **폴더**(패키지) vs `main.py` 안의 `app = FastAPI()` **변수** → `main:app`의 app은 변수

---

## 3. MVC로 보기

| | 역할 | v2 파일 | 하지 않는 일 |
| --- | --- | --- | --- |
| **C** Controller | 요청 받기 → Model 호출 → View 선택 | `routers/pages.py`, `routers/api_users.py` | 직접 계산·DB 접근 X |
| **M** Model | 규칙 판단 · 데이터 처리 · DB 접근 | `services` · `crud` · `schemas` · `security` · `database` · `config` | 화면 모양 모름 |
| **V** View | 결과를 보여줄 모양 | `templates/*.html` (화면), `response_model` (JSON) | 규칙·저장 X |

- **식당 비유**: 홀 직원(C)이 주문 받고 → 주방(M: services 셰프, crud 창고 담당)이 만들고 → 접시(V)에 담아 낸다
- **입구는 둘, 주방은 하나**: 화면으로 가입해도, API로 가입해도 같은 `services.signup`이 일한다
- 왜 나누나: 고칠 곳이 바로 보임 / 규칙을 두 번 안 짬 / 나눠서 동시에 작업·테스트
- `schemas.py`는 Model로 분류했지만 `UserOut`처럼 **응답 모양**을 정하는 건 View에 가깝다

**발표 정리**
- 준영님: Controller = 사용자 데이터를 받아 **분배**, Model = **데이터 처리**, View = 사용자가 입력·요청하고 **결과를 확인**하는 부분
- 승준님: ① `return`이 아니라 **`yield`** 를 쓰는 이유 (→ 5번) ② `UserOut`에 **password가 없는** 이유 → 응답에서 비밀번호 해시가 절대 나가지 않게 (`response_model`이 자동 제거)

---

## 4. config.py — 설정 분리

- 비밀번호 같은 값은 코드에 직접 쓰지 않는 것이 실무 원칙 (Git에 올라가면 유출)
- `os.getenv("이름", "기본값")` → 환경변수가 있으면 그 값, 없으면 기본값
- 환경변수는 **항상 문자열** → 포트는 `int(...)`
- PowerShell: `$env:DB_PASSWORD="mypassword"` (그 터미널 창에서만 유효)
- 사용: `from app import config` → `config.DB_HOST`

---

## 5. database.py — get_db와 yield

```python
def get_db():
    conn = get_connection()   # ① 요청 도착 → 연결 1개 생성
    try:
        yield conn            # ② 연결을 넘겨주고 여기서 "멈춤" → 라우터·services·crud 실행
    finally:
        conn.close()          # ③ 응답이 끝나면 이어서 실행 → 성공이든 에러든 반드시 닫기
```

**get_db 생명주기 (요청 1번 = 연결 1개)**

```
요청 도착 → get_connection() → yield conn → router → services → crud (모두 같은 conn)
        → 응답 완료 (200 · 404 · 409 · 401 …) → finally: conn.close()
```

| | return | yield |
| --- | --- | --- |
| 동작 | 즉시 함수 끝 → finally 바로 실행 | 넘겨주고 멈춤 → 응답 후 finally |
| 결과 | **이미 닫힌 연결**이 라우터로 → `InterfaceError (0, '')` | 응답이 끝날 때까지 기다렸다가 닫음 ✅ |

- **연결 수**: v1 가입 API = 연결 2번 (INSERT 1 + 조회 1) → v2 = **1번**
- crud 안에서는 연결을 **열지도 닫지도 않는다** (get_db 몫)
- `with_db=False` → `database=None`으로 접속 (DB를 만들기 전에 사용)
- DB·테이블 **이름**은 `%s` 불가 (`%s`는 "값" 전용) → `init_db`의 CREATE DATABASE만 f-string (코드 속 설정값이라 안전)
- 중간 점검: `python -c "from app.database import init_db; init_db()"` → Workbench `SHOW TABLES;`

---

## 6. crud.py · services.py — SQL과 규칙 분리

**crud = 창고 담당 (SQL만, 판단 X)**

| v1 | v2 |
| --- | --- |
| `def db_get_user(user_id):` | `def get_user(conn, user_id):` |
| `with get_connection() as conn:` | (삭제) |

- 함수 이름에서 `db_` 제거 → 쓸 때 `crud.get_user(...)`처럼 파일 이름이 붙으니까
- 모든 함수 4단계: ① conn 받기 → ② `%s`로 SQL 실행 → ③ fetch / commit → ④ dict · id · None 반환
- INSERT/UPDATE/DELETE 후 `conn.commit()`은 그대로 필요

**services = 셰프 (crud가 준 사실 → 응답 코드 판단)**

| 사실 | 판단 |
| --- | --- |
| 전화번호 중복 (IntegrityError) | `rollback()` → 409 |
| 조회 결과 None | 404 |
| 비밀번호 해시 불일치 | 401 |
| 새 비번 = 현재 비번 | 400 |

- `rollback()`이 필요한 이유: MySQL은 실패한 INSERT 한 문장만 취소하고 **트랜잭션은 열어 둔다** → 나중에 commit하면 앞 작업까지 같이 저장될 수 있음. 연결을 공유하는 v2에서는 **습관으로** 넣는다
- `get_user_or_404`: API 상세와 HTML 상세에서 반복되던 "조회 → 없으면 404"를 하나로

---

## 7. routers — APIRouter + Depends

| 구분 | api_users.py (Postman · JSON) | pages.py (브라우저 · HTML) |
| --- | --- | --- |
| 라우터 | `APIRouter(prefix="/api/users", tags=["회원 API"])` | `APIRouter(include_in_schema=False)` |
| 메서드 | GET · POST · PUT · DELETE | GET · POST만 (form 한계) |
| 입력 | JSON 바디 → 자동 검증 (실패 422) | `Form(...)` → `UserCreate` 직접 생성 (실패 400) |
| 규칙 위반 | HTTPException 그대로 JSON | 같은 화면 + error (404만 그대로 raise) |
| 성공 | UserOut · MessageOut (201 · 200) | 303 Redirect (PRG) |
| `/docs` | 표시 | 숨김 |

- 모든 라우트 마지막 매개변수에 `conn=Depends(get_db)` (`page_signup_form`은 DB를 안 써서 제외)
- **자주 하는 실수**

| 실수 | 결과 |
| --- | --- |
| `@router.get("/")` | 실제 주소 `/api/users/` → `/api/users` 요청은 **307 리다이렉트** → `""` 로 작성 |
| `Depends(get_db())` | 함수 실행 결과(제너레이터)가 넘어감 → `TypeError ... is not a callable` → **괄호 없이** |
| prefix 붙이고 경로에도 `/api/users` | `/api/users/api/users` |

- 진행 팁: api_users.py → **main.py 먼저** 완성해 API부터 테스트 (pages.py는 router만 있으면 서버는 실행됨)

---

## 8. 서버 이야기 — Uvicorn · ASGI · lifespan · 스레드

> 원론적으로는 **서버를 먼저 이해하고** 백엔드 코드를 보는 게 맞다. `uvicorn main:app` 뒤에서 무슨 일이 일어나는지.

```
클라이언트 ──→ Uvicorn (연결·버퍼·오류·종료 관리) ──→ ASGI 앱 (FastAPI)
```

- **ASGI**: 앱은 `async def app(scope, receive, send)` 세 가지만 안다
  - `scope` = 이 연결이 뭔지 (method · path · headers) / `receive` = 들어오는 메시지 / `send` = 나가는 메시지
  - 응답은 두 번 보냄: `start`(상태·헤더) → `body`(본문)
  - WSGI(동기, 요청1→응답1) vs ASGI(비동기, 한 연결에서 메시지 여러 번 → WebSocket·긴 연결에 강함)
- **lifespan**: 요청과 별개로 서버 **시작·종료** 때 도는 채널 → 우리 코드의 `init_db()`가 여기
  - `--workers 4`면 startup도 **4번** (워커마다 따로)
  - MySQL이 꺼져 있으면 `init_db()`에서 서버가 시작되지 않는다
- **스레드**: `def`로 만든 라우트는 FastAPI가 **스레드풀**에서 요청마다 실행 → 한 요청이 DB를 기다려도 다른 요청은 따로 처리
  → 그래서 **요청마다 conn을 따로**(get_db) 쓰는 구조가 맞다
- **Server Behavior**
  - start 보내기 **전** 예외 → 500 / start **후** 예외 → 이미 200 보냄 (로그엔 에러, 클라이언트는 200)
  - `--limit-concurrency` 넘치면 즉시 503 / `--backlog` OS 대기열 / `--limit-max-requests` 프로세스 재시작
  - keep-alive 5초, graceful shutdown (진행 중 요청은 끝까지 처리)

---

## 9. 설계도가 먼저

- 객체지향 프로그래밍처럼, **결과(완성 모습)를 먼저 확인하고 조립**해 나간다
- **와이어프레임**(화면 설계)과 **설계도**(구조도·파일 역할·호출 흐름)를 보고 코딩
- 설계도는 **자세하고 세세할수록** 좋다 → 어느 파일이 무엇을 import하고, conn이 어디서 어디로 흘러가는지까지

---

## 10. 점검 & 주의

**테스트 순서**
1. `init_db()` 단독 실행 → `SHOW TABLES;`
2. `uvicorn main:app --reload` → `/docs`에 "회원 API" 그룹 + 한글 summary 5개, 화면 경로는 안 보임
3. Postman: 가입 201 / 중복 409 / 형식 422 / 상세 404 / 비번 401·400·200 / 탈퇴 401·200·404
4. 브라우저: 가입 → 에러 메시지·입력값 유지 → 상세 → 비번 변경 → 탈퇴

> ⚠️ **commit 누락이 v2에서는 숨는다**: v2는 같은 conn으로 다시 조회하니까 201이 정상으로 나온다.
> 그런데 연결이 닫히면서 롤백 → 다음 요청에서 404. **"에러가 안 난다 ≠ 저장됐다"** → DB에서 꼭 확인

| 에러 | 원인 |
| --- | --- |
| `ModuleNotFoundError: No module named 'app'` | v2 폴더가 아닌 곳에서 uvicorn 실행 |
| `InterfaceError (0, '')` | get_db에서 yield 대신 return |
| `TypeError: <generator object get_db ...>` | `Depends(get_db())` 괄호 |
| `/api/users` 307 | `@router.get("/")` → `""` 로 |
| `ImportError` | import 경로/방향 오류 |

---

## 11. 오늘 배운 전체 흐름 (v2 파일 한눈에 보기)

```python
# =====================================================================
#  회원 관리 v2 — v1을 역할별 파일로 분리 (MVC)
#  요청 → [C] routers → [M] services → crud → database → MySQL
#       ← [V] templates(HTML) / response_model(JSON)
#  conn 은 Depends(get_db) 로 요청마다 1개 → services → crud 로 전달
# =====================================================================


# ─────────────────────────────────────────────────────────────────────
# app/config.py  [M] — DB 접속 정보 (코드와 설정 분리)
# ─────────────────────────────────────────────────────────────────────
import os

DB_HOST = os.getenv("DB_HOST", "127.0.0.1")         # 환경변수 없으면 기본값
DB_PORT = int(os.getenv("DB_PORT", "3306"))         # 환경변수는 문자열 → int 변환
DB_USER = os.getenv("DB_USER", "root")
DB_PASSWORD = os.getenv("DB_PASSWORD", "본인비밀번호")  # 실무: 기본값에 실제 비번 X
DB_NAME = os.getenv("DB_NAME", "fastapi_db")


# ─────────────────────────────────────────────────────────────────────
# app/database.py  [M] — 연결 만들기 · 빌려주기(get_db) · 테이블 준비
# ─────────────────────────────────────────────────────────────────────
import pymysql
from app import config                              # 아래 → 위 import 없음 (한 방향)

CREATE_USER_TABLE = """
CREATE TABLE IF NOT EXISTS user (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(50)  NOT NULL,
    phone       VARCHAR(13)  NOT NULL UNIQUE,       -- 중복 가입 최종 방어선
    password    VARCHAR(255) NOT NULL,              -- bcrypt 해시
    created_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at  DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
)
"""


def get_connection(with_db: bool = True):
    # with_db=False → database 없이 접속 (DB를 만들기 전) — v1의 dict 컴프리헨션 대체
    return pymysql.connect(
        host=config.DB_HOST, port=config.DB_PORT, user=config.DB_USER,
        password=config.DB_PASSWORD,
        database=config.DB_NAME if with_db else None,
        charset="utf8mb4", cursorclass=pymysql.cursors.DictCursor,  # 결과를 dict로
    )


def get_db():
    # 의존성 함수: 라우터가 Depends(get_db)로 요청하면 FastAPI가 실행
    conn = get_connection()       # ① 요청마다 연결 1개
    try:
        yield conn                # ② 넘겨주고 멈춤 → 라우터·services·crud가 같은 conn 사용
    finally:
        conn.close()              # ③ 응답 후 이어서 실행 → 에러가 나도 반드시 닫힘
    # return conn 을 쓰면 finally가 즉시 실행 → 닫힌 연결이 넘어가 InterfaceError


def init_db():
    # ① DB 생성 (DB 이름은 식별자라 %s 불가 → 설정값이라 f-string 안전)
    with get_connection(with_db=False) as conn:
        with conn.cursor() as cur:
            cur.execute(f"CREATE DATABASE IF NOT EXISTS {config.DB_NAME} "
                        "DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci")
        conn.commit()
    # ② 테이블 생성 (IF NOT EXISTS → 여러 번 켜도 안전)
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(CREATE_USER_TABLE)
        conn.commit()


# ─────────────────────────────────────────────────────────────────────
# app/schemas.py  [M/V] — 들어오는 데이터 검증 · 나가는 데이터 모양
# ─────────────────────────────────────────────────────────────────────
from datetime import datetime
from pydantic import BaseModel, Field

PHONE_PATTERN = r"^010-\d{4}-\d{4}$"


class UserCreate(BaseModel):            # 가입 요청 (API는 틀리면 자동 422)
    name: str = Field(..., min_length=1, max_length=50)
    phone: str = Field(..., pattern=PHONE_PATTERN)
    password: str = Field(..., min_length=8, max_length=20)


class UserOut(BaseModel):               # 응답 — password 없음 → response_model이 자동 제거
    id: int
    name: str
    phone: str
    created_at: datetime


class PasswordUpdate(BaseModel):
    current_password: str
    new_password: str = Field(..., min_length=8, max_length=20)


class UserDelete(BaseModel):
    password: str                       # 탈퇴 전 본인 확인


class MessageOut(BaseModel):            # v2 신규: 수정·탈퇴 응답도 /docs에 문서화
    message: str


# ─────────────────────────────────────────────────────────────────────
# app/security.py  [M] — bcrypt (v1 그대로, 보안 함수는 여기 모음 → 나중에 JWT도)
# ─────────────────────────────────────────────────────────────────────
import bcrypt


def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode("utf-8"), bcrypt.gensalt()).decode("utf-8")


def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode("utf-8"), hashed.encode("utf-8"))


# ─────────────────────────────────────────────────────────────────────
# app/crud.py  [M] — SQL만 (판단 X, 연결 열고 닫기 X)
#   v1: db_get_user(user_id) + with get_connection()
#   v2: get_user(conn, user_id)  ← conn을 첫 인자로 받음
# ─────────────────────────────────────────────────────────────────────
def create_user(conn, name: str, phone: str, hashed_pw: str) -> int:
    with conn.cursor() as cur:                                   # ① 받은 conn으로 커서
        cur.execute("INSERT INTO user (name, phone, password) VALUES (%s, %s, %s)",
                    (name, phone, hashed_pw))                    # ② 값은 %s (인젝션 방지)
        new_id = cur.lastrowid                                   # ③ 새 id
    conn.commit()                                                # ④ 변경 확정 (close는 get_db 몫)
    return new_id


def get_users(conn) -> list:
    with conn.cursor() as cur:
        cur.execute("SELECT id, name, phone, created_at FROM user ORDER BY id DESC")
        return cur.fetchall()                                    # password는 SELECT 안 함


def get_user(conn, user_id: int):
    with conn.cursor() as cur:
        cur.execute("SELECT id, name, phone, created_at FROM user WHERE id = %s", (user_id,))
        return cur.fetchone()                                    # dict 또는 None


def get_password_hash(conn, user_id: int):
    with conn.cursor() as cur:                                   # 해시는 여기서만 꺼냄
        cur.execute("SELECT password FROM user WHERE id = %s", (user_id,))
        row = cur.fetchone()
        return row["password"] if row else None


def update_password(conn, user_id: int, hashed_pw: str) -> None:
    with conn.cursor() as cur:
        cur.execute("UPDATE user SET password = %s WHERE id = %s", (hashed_pw, user_id))
    conn.commit()


def delete_user(conn, user_id: int) -> None:
    with conn.cursor() as cur:
        cur.execute("DELETE FROM user WHERE id = %s", (user_id,))
    conn.commit()


# ─────────────────────────────────────────────────────────────────────
# app/services.py  [M] — 업무 규칙 (crud가 준 사실 → 409·404·401·400 판단)
#   API와 화면이 같은 함수를 씀 → 규칙은 이 파일만 고치면 됨
# ─────────────────────────────────────────────────────────────────────
import pymysql
from fastapi import HTTPException
from app import crud
from app.schemas import UserCreate
from app.security import hash_password, verify_password


def signup(conn, data: UserCreate) -> int:
    try:
        return crud.create_user(conn, data.name, data.phone, hash_password(data.password))
    except pymysql.err.IntegrityError:          # phone UNIQUE 위반
        conn.rollback()                         # 실패한 트랜잭션 취소 (conn 공유라 습관으로)
        raise HTTPException(status_code=409, detail="이미 가입된 휴대폰 번호입니다.")


def get_user_or_404(conn, user_id: int) -> dict:
    # v2 신규: API 상세 · HTML 상세에서 반복되던 "조회 → 없으면 404"
    user = crud.get_user(conn, user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="회원을 찾을 수 없습니다.")
    return user


def check_password(conn, user_id: int, password: str) -> None:
    hashed = crud.get_password_hash(conn, user_id)
    if hashed is None:
        raise HTTPException(status_code=404, detail="회원을 찾을 수 없습니다.")
    if not verify_password(password, hashed):
        raise HTTPException(status_code=401, detail="비밀번호가 일치하지 않습니다.")


def change_password(conn, user_id: int, current_pw: str, new_pw: str) -> None:
    check_password(conn, user_id, current_pw)            # 본인 확인 먼저
    if current_pw == new_pw:
        raise HTTPException(status_code=400, detail="새 비밀번호가 현재 비밀번호와 같습니다.")
    crud.update_password(conn, user_id, hash_password(new_pw))


def withdraw(conn, user_id: int, password: str) -> None:
    check_password(conn, user_id, password)
    crud.delete_user(conn, user_id)


# ─────────────────────────────────────────────────────────────────────
# app/routers/api_users.py  [C] — JSON API (Postman) → [V] response_model
# ─────────────────────────────────────────────────────────────────────
from typing import List
from fastapi import APIRouter, Depends
from app import crud, services
from app.database import get_db
from app.schemas import MessageOut, PasswordUpdate, UserCreate, UserDelete, UserOut

# prefix: 모든 경로 앞에 자동 부착 / tags: /docs 그룹
router = APIRouter(prefix="/api/users", tags=["회원 API"])


@router.post("", response_model=UserOut, status_code=201, summary="회원가입")   # "" ← "/" 아님!
def api_signup(user: UserCreate, conn=Depends(get_db)):     # Depends(get_db) ← 괄호 없이
    new_id = services.signup(conn, user)
    return crud.get_user(conn, new_id)                       # 같은 conn으로 조회 (연결 1번)


@router.get("", response_model=List[UserOut], summary="회원 목록")
def api_get_users(conn=Depends(get_db)):
    return crud.get_users(conn)


@router.get("/{user_id}", response_model=UserOut, summary="회원 상세")
def api_get_user(user_id: int, conn=Depends(get_db)):
    return services.get_user_or_404(conn, user_id)


@router.put("/{user_id}/password", response_model=MessageOut, summary="비밀번호 수정")
def api_change_password(user_id: int, body: PasswordUpdate, conn=Depends(get_db)):
    services.change_password(conn, user_id, body.current_password, body.new_password)
    return {"message": "비밀번호가 변경되었습니다."}


@router.delete("/{user_id}", response_model=MessageOut, summary="회원 탈퇴")
def api_withdraw(user_id: int, body: UserDelete, conn=Depends(get_db)):
    services.withdraw(conn, user_id, body.password)
    return {"message": "회원 탈퇴가 완료되었습니다."}


# ─────────────────────────────────────────────────────────────────────
# app/routers/pages.py  [C] — HTML 화면 (브라우저) → [V] templates
#   v1 화면 함수 + conn=Depends(get_db) / Form · PRG · 에러 처리는 v1과 동일
# ─────────────────────────────────────────────────────────────────────
from fastapi import APIRouter, Depends, Form, HTTPException, Request
from fastapi.responses import RedirectResponse
from fastapi.templating import Jinja2Templates
from pydantic import ValidationError
from app import crud, services
from app.database import get_db
from app.schemas import PasswordUpdate, UserCreate

router = APIRouter(include_in_schema=False)          # 화면 경로는 /docs에서 숨김
templates = Jinja2Templates(directory="templates")   # v2 폴더 기준 상대 경로

MESSAGES = {"signup": "회원가입이 완료되었습니다.",
            "deleted": "회원 탈퇴가 완료되었습니다.",
            "password": "비밀번호가 변경되었습니다."}
FIELD_ERRORS = {"name": "이름은 1~50자로 입력하세요.",
                "phone": "휴대폰 번호는 010-1234-5678 형식으로 입력하세요.",
                "password": "비밀번호는 8~20자로 입력하세요.",
                "new_password": "새 비밀번호는 8~20자로 입력하세요."}


def validation_message(e: ValidationError) -> str:
    return FIELD_ERRORS.get(e.errors()[0]["loc"][0], "입력값을 확인하세요.")


def render_detail(request: Request, conn, user_id: int, msg: str = "", error: str = "",
                  status_code: int = 200):
    # 상세 화면 공통: 상세 · 비번 실패 · 탈퇴 실패 3곳에서 재사용 (conn 추가)
    user = services.get_user_or_404(conn, user_id)
    return templates.TemplateResponse(request, "detail.html",
                                      {"user": user, "msg": msg, "error": error},
                                      status_code=status_code)


@router.get("/")
def page_index(request: Request, msg: str = "", conn=Depends(get_db)):
    return templates.TemplateResponse(request, "index.html",
                                      {"users": crud.get_users(conn), "msg": MESSAGES.get(msg, "")})


@router.get("/signup")
def page_signup_form(request: Request):              # DB 안 씀 → conn 없음
    return templates.TemplateResponse(request, "signup.html", {"error": "", "form": {}})


@router.post("/signup")
def page_signup(request: Request, name: str = Form(...), phone: str = Form(...),
                password: str = Form(...), conn=Depends(get_db)):
    form = {"name": name, "phone": phone}            # 에러 시 입력값 유지 (비번 제외)
    try:
        services.signup(conn, UserCreate(name=name, phone=phone, password=password))
    except ValidationError as e:                     # 형식 오류 → 같은 화면 400
        return templates.TemplateResponse(request, "signup.html",
                                          {"error": validation_message(e), "form": form}, status_code=400)
    except HTTPException as e:                       # 중복 409 → 같은 화면
        return templates.TemplateResponse(request, "signup.html",
                                          {"error": e.detail, "form": form}, status_code=e.status_code)
    return RedirectResponse("/?msg=signup", status_code=303)   # PRG → 브라우저가 GET / (새 요청 = 새 conn)


@router.get("/users/{user_id}")
def page_detail(request: Request, user_id: int, msg: str = "", conn=Depends(get_db)):
    return render_detail(request, conn, user_id, msg=MESSAGES.get(msg, ""))


@router.post("/users/{user_id}/password")           # form은 PUT 불가 → POST + 별도 주소
def page_change_password(request: Request, user_id: int,
                         current_password: str = Form(...), new_password: str = Form(...),
                         conn=Depends(get_db)):
    try:
        body = PasswordUpdate(current_password=current_password, new_password=new_password)
        services.change_password(conn, user_id, body.current_password, body.new_password)
    except ValidationError as e:
        return render_detail(request, conn, user_id, error=validation_message(e), status_code=400)
    except HTTPException as e:
        if e.status_code == 404:                     # 회원이 없으면 화면을 못 그림 → 그대로 404
            raise
        return render_detail(request, conn, user_id, error=e.detail, status_code=e.status_code)
    return RedirectResponse(f"/users/{user_id}?msg=password", status_code=303)


@router.post("/users/{user_id}/delete")             # form은 DELETE 불가 → POST + 별도 주소
def page_withdraw(request: Request, user_id: int, password: str = Form(...),
                  conn=Depends(get_db)):
    try:
        services.withdraw(conn, user_id, password)
    except HTTPException as e:
        if e.status_code == 404:
            raise
        return render_detail(request, conn, user_id, error=e.detail, status_code=e.status_code)
    return RedirectResponse("/?msg=deleted", status_code=303)


# ─────────────────────────────────────────────────────────────────────
# main.py — 가게 문 열기: 앱 생성 + lifespan + 라우터 조립 (가장 짧은 파일)
#   실행: v2 폴더에서  uvicorn main:app --reload
# ─────────────────────────────────────────────────────────────────────
from contextlib import asynccontextmanager
from fastapi import FastAPI
from app.database import init_db
from app.routers import api_users, pages


@asynccontextmanager
async def lifespan(app: FastAPI):
    init_db()       # yield 앞: 서버 시작 시 1번 (워커마다 1번) — MySQL 꺼져 있으면 여기서 실패
    yield           # 서버 동작 중 / yield 뒤: 종료 처리


app = FastAPI(title="회원 관리 v2", lifespan=lifespan)
app.include_router(api_users.router)    # /api/users ... (JSON, /docs 표시)
app.include_router(pages.router)        # / · /signup · /users/{id} (HTML, /docs 숨김)
```
