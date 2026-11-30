# 261130 FastAPI + MySQL 회원 관리 (PyMySQL 직접 연결, v1) 정리

> SQLAlchemy 없이 **PyMySQL로 파이썬과 MySQL을 바로 연결**해서 SQL을 직접 쓰고,
> 회원가입 / 조회 / 비밀번호 수정 / 탈퇴(CRUD)를 **JSON API + HTML 화면** 두 가지로 만들었다.
> 오늘은 **v1 (main.py 한 파일)** 까지 진행했다.

---

## 오늘의 키워드

| 키워드 | 한 줄 정리 |
| --- | --- |
| **PyMySQL** | 파이썬 ↔ MySQL 직접 연결 라이브러리 (SQL을 손으로 작성) |
| **DB_CONFIG / get_connection** | 접속 정보 딕셔너리 → `pymysql.connect(**DB_CONFIG)` |
| **Connection / Cursor** | conn = 전화선, cur = 수화기 (SQL 보내고 결과 받기) |
| **DictCursor** | 결과를 튜플 대신 `dict`로 받기 → `row["name"]` |
| **commit()** | INSERT / UPDATE / DELETE를 DB에 확정 저장 |
| **lifespan / init_db** | 서버 켜질 때 1번 DB·테이블 자동 생성 |
| **%s 파라미터 바인딩** | SQL 인젝션 방지 — 값을 "명령어"가 아닌 "글자"로 처리 |
| **해시 vs 암호화** | 해시 = 단방향(복원 불가), 암호화 = 양방향(복호화 가능) |
| **bcrypt / salt** | `hashpw`로 저장, `checkpw`로 비교 / salt로 같은 비번도 해시가 매번 다름 |
| **정규표현식** | `^010-\d{4}-\d{4}$` 휴대폰 형식 검증 |
| **Pydantic BaseModel = 스키마** | 요청·응답 데이터 형태/검증 설계도 (DB 테이블 모델 아님) |
| **response_model** | 응답에서 password 같은 필드 자동 제거 |
| **DAO** | Data Access Object — DB(SQL)만 다루는 함수/계층 |
| **IntegrityError → 409** | UNIQUE 위반 = 중복 가입 |
| **HTTPException** | 404 / 401 / 400 / 409 에러 응답 |
| **Form(...)** | HTML `<form>` 데이터 받기 (python-multipart 필요) |
| **PRG 패턴** | POST 처리 후 303 Redirect → GET (새로고침 중복 전송 방지) |
| **Jinja2** | `{% %}` 제어문 / `{{ }}` 출력 / `{# #}` 주석 |
| **파라미터 자동 수집** | FastAPI가 경로·쿼리·바디·폼 값을 함수 매개변수에 자동으로 넣어 줌 |

---

## 1. 환경 준비

```bash
pip install fastapi uvicorn pymysql cryptography bcrypt python-multipart jinja2
```

| 패키지 | 용도 |
| --- | --- |
| `pymysql` | 파이썬 ↔ MySQL 연결 |
| `cryptography` | MySQL 8 기본 인증(caching_sha2_password) 접속에 필요 |
| `bcrypt` | 비밀번호 해시 |
| `python-multipart` | HTML 폼 데이터(Form) 받기 |
| `jinja2` | HTML 템플릿 |

**체크리스트**
- MySQL 서버가 켜져 있는지 (Windows 서비스 `MySQL80`)
- 데이터베이스 공간(스키마)이 있는지 → 없으면 `init_db()`가 자동 생성
- 접속 정보에는 **host와 port가 꼭 필요** (`127.0.0.1`, `3306`)
- **시간대**: 외부 DB는 보통 GMT(UTC) 기준 → 한국 시간(+09:00)으로 맞춰야 `created_at` 등이 맞게 찍힌다
  ```python
  # 필요할 때 DB_CONFIG에 추가 (접속할 때마다 세션 시간대 설정)
  "init_command": "SET time_zone = '+09:00'",
  ```

---

## 2. PyMySQL 기본 흐름

```
connect → cursor → execute(sql, 값) → fetchone / fetchall → commit
```

| 메서드 | 의미 |
| --- | --- |
| `cur.execute(sql, 값튜플)` | SQL 실행 |
| `cur.fetchone()` | 1행 (없으면 `None`) |
| `cur.fetchall()` | 전체 (리스트) |
| `cur.lastrowid` | 방금 INSERT한 행의 id |
| `conn.commit()` | 변경 확정 (INSERT/UPDATE/DELETE) |

**공통 패턴 (모든 DB 함수가 이 모양)**

```python
with get_connection() as conn:          # 끝나면 연결 자동 종료
    with conn.cursor() as cur:
        cur.execute("SQL ... %s", (값,))  # 값은 반드시 %s
        result = cur.fetchone()
    conn.commit()                       # 변경 SQL일 때만
```

이 패턴이 필요한 3가지 이유
1. **연결 누수 방지** — `with`가 에러가 나도 연결을 닫아 줌 (안 닫으면 연결 수가 꽉 차서 서비스 먹통)
2. **해킹 방어** — `%s` 바인딩으로 SQL 인젝션 차단
3. **데이터 유실 방지** — `commit()` 안 하면 에러 없이 실행되지만 DB엔 저장 안 됨

> ⚠️ 값이 1개면 `(user_id,)` — **쉼표 필수**. `(user_id)`는 그냥 숫자다.

---

## 3. SQL 인젝션과 `%s`

```python
# ❌ f-string: 입력값이 SQL 코드로 합쳐짐
cur.execute(f"SELECT * FROM user WHERE name = '{name}'")
# name = "admin' OR '1'='1"  →  WHERE name = 'admin' OR '1'='1'  → 전원 조회!

# ✅ %s: 쿼리 틀과 값을 분리해서 전달
cur.execute("SELECT * FROM user WHERE name = %s", (name,))
# DB는 틀을 먼저 확정 → 값은 따옴표까지 전부 "그냥 글자"로 검색 → 없으니 실패
```

> 한 줄 요약: `%s`를 쓰면 입력값이 **코드로 실행되지 않고 글자 데이터로만 갇힌다.**
> 숫자여도 `%s`를 쓴다.

---

## 4. 비밀번호: 해시 · salt · bcrypt

| 구분 | 암호화 | 해시 |
| --- | --- | --- |
| 방향 | 양방향 (복호화 가능) | **단방향** (복원 불가) |
| 목적 | 저장했다가 다시 꺼내 보기 | 원본 없이 **일치 여부만 확인** |
| 사용처 | 주민번호, 계좌, HTTPS | **비밀번호 저장**, 파일 위변조 확인 |

- **salt** — `gensalt()`가 무작위 값을 섞음 → 같은 `"1234"`도 해시가 매번 다름
- salt는 해시 문자열 앞부분에 같이 저장됨 → `checkpw`가 그 salt를 꺼내 다시 해시해서 비교
- 그래서 `==` 비교는 불가능, **반드시 `checkpw`**
- bcrypt는 `bytes`만 다룸 → `.encode("utf-8")` / 결과 문자열은 `.decode("utf-8")`
  (`checkpw`는 결과가 True/False라 decode 없음)
- bcrypt는 72바이트 초과 시 에러 → 비밀번호 최대 20자 제한

```python
hashed = bcrypt.hashpw("pass1234".encode("utf-8"), bcrypt.gensalt()).decode("utf-8")
bcrypt.checkpw("pass1234".encode("utf-8"), hashed.encode("utf-8"))  # True
```

---

## 5. Pydantic 모델 = 스키마

`BaseModel` 상속 = **요청·응답 데이터의 형태와 검증 규칙(스키마)**. DB 테이블 모델이 아니다.
(PyMySQL 생쿼리 방식에서는 DB 모델 클래스 없이 스키마만 사용)

| 모델 | 용도 | 핵심 |
| --- | --- | --- |
| `UserCreate` | 가입 요청 | name 1~50 / phone 정규식 / password 8~20 |
| `UserOut` | 응답 | **password 없음** → `response_model`로 자동 숨김 |
| `PasswordUpdate` | 비번 수정 요청 | current_password, new_password(8~20) |
| `UserDelete` | 탈퇴 요청 | password (본인 확인) |

**휴대폰 정규식** `^010-\d{4}-\d{4}$` → `^`/`$` 시작·끝, `\d{4}` 숫자 4개
서버(Pydantic `pattern`) + 브라우저(HTML `pattern`) **이중 검증** — Postman은 브라우저를 안 거치므로 서버 검증 필수.

---

## 6. 계층 분리 (DAO 개념)

v1은 한 파일이지만, 함수들을 **역할별로 나눠서** 작성했다. 파일로만 쪼개면 v2(실무 구조)가 된다.

```
[요청] Postman / 브라우저
   │
   ▼
STEP 7·8  라우터 (JSON API / HTML 화면)   ← 요청 받고 응답 만들기
   │
   ▼
STEP 6    업무 로직 (signup, check_password …) ← 규칙 판단 → HTTPException
   │
   ▼
STEP 5    DAO (db_create_user …)          ← SQL만 담당
   │
   ▼
PyMySQL → MySQL
```

- **DAO (Data Access Object)**: DB에 붙어서 SQL로 데이터를 다루는 함수들 (STEP 5)
- **업무 로직**: API와 HTML이 **같이** 재사용 → 중복 코드 없음
- 조회 SQL은 `SELECT *` 대신 **password 뺀 컬럼만**, 해시는 `db_get_password_hash`에서만 꺼냄
- 중복 가입은 SELECT로 미리 확인하지 않고 **UNIQUE + IntegrityError**로 처리 (동시 가입에도 안전)

**상태 코드 정리**

| 상황 | 코드 |
| --- | --- |
| 형식 오류 (Pydantic) | 422 (API) / 400 (HTML) |
| 휴대폰 중복 | 409 |
| 비밀번호 불일치 | 401 |
| 새 비번 = 현재 비번 | 400 |
| 없는 회원 | 404 |

---

## 7. 파라미터 자동 수집 — 오늘 코드에서 어디?

FastAPI가 요청에서 값을 꺼내 **타입 변환·검증까지 해서** 매개변수에 넣어 준다.

| 종류 | 오늘 코드 | 들어오는 값 |
| --- | --- | --- |
| 경로(Path) | `def api_get_user(user_id: int)` | `/api/users/5` → `user_id=5` (int 변환) |
| 쿼리(Query) | `def page_index(request, msg: str = "")` | `/?msg=signup` → `msg="signup"` |
| 바디(JSON) | `def api_signup(user: UserCreate)` | JSON → UserCreate 객체 + 검증 |
| 폼(Form) | `name: str = Form(...)` | `<input name="name">` 값 |
| Request | `request: Request` | 요청 객체 자체 (템플릿에 필요) |

---

## 8. JSON API vs HTML 화면

| 기능 | JSON API | HTML 화면 |
| --- | --- | --- |
| 가입 | `POST /api/users` | `GET /signup` → `POST /signup` |
| 목록 | `GET /api/users` | `GET /` |
| 상세 | `GET /api/users/{id}` | `GET /users/{id}` |
| 비번 수정 | `PUT /api/users/{id}/password` | `POST /users/{id}/password` |
| 탈퇴 | `DELETE /api/users/{id}` | `POST /users/{id}/delete` |

- HTML `<form>`은 **GET/POST만** 가능 → 수정·삭제도 POST + 별도 주소
- 화면 핵심 패턴 3가지
  1. `Form(...)` — input의 `name` = 매개변수 이름
  2. `UserCreate(...)` 직접 생성 → 검증 실행 → `ValidationError` 잡아 한글 메시지
  3. **PRG**: 성공 시 `RedirectResponse(주소, status_code=303)` → 새로고침해도 중복 가입 X

---

## 9. Jinja2 템플릿 문법

HTML은 시작 태그와 끝 태그 **사이의 글자**를 화면에 해석해서 보여 준다. Jinja2는 그 안에 파이썬 같은 로직을 넣는다.

| 기호 | 용도 | 예 |
| --- | --- | --- |
| `{% %}` | 제어문 | `{% extends "base.html" %}`, `{% block %}`, `{% for %}`, `{% if %}` |
| `{{ }}` | 값 출력 | `{{ user.name }}` |
| `{# #}` | 주석 (브라우저에 안 보임) | `{# 설명 #}` |

| 템플릿 | 받는 값 |
| --- | --- |
| `base.html` | 공통 레이아웃 + msg/error 박스 |
| `index.html` | users, msg |
| `signup.html` | error, form (입력값 유지) |
| `detail.html` | user, msg, error |

---

## 10. 테스트 & DB 확인

- 실행: `uvicorn main:app --reload` (main.py 있는 폴더에서)
- Postman: Body → raw → JSON, 가입 → 목록 → 상세 → 비번 수정 → 탈퇴 순
- 매 단계마다 DB에서 확인

| 시점 | SQL | 확인 |
| --- | --- | --- |
| 가입 후 | `SELECT * FROM user;` | password가 `$2b$12$...` 해시 |
| 비번 수정 후 | `SELECT id, password, updated_at FROM user WHERE id=1;` | 해시·`updated_at`만 변경 |
| 탈퇴 후 | `SELECT COUNT(*) FROM user WHERE id=1;` | 0 |

> AUTO_INCREMENT 번호가 건너뛰는 건 정상 (실패한 INSERT도 번호를 소비)

**자주 나는 에러**

| 에러 | 해결 |
| --- | --- |
| `1045 Access denied` | DB 비밀번호 확인 |
| `2003 Can't connect` | MySQL 서버 켜기 |
| `'cryptography' package is required` | `pip install cryptography` |
| `Form data requires "python-multipart"` | `pip install python-multipart` |
| 가입 성공인데 DB에 없음 | `commit()` 누락 |
| `tuple indices must be integers` | DictCursor 누락 |
| `TemplateNotFound` | main.py 있는 폴더에서 실행 |

---

## 11. 오늘 배운 전체 흐름 (v1 main.py 한눈에 보기)

```python
# =====================================================================
#  회원 관리 v1 — FastAPI + PyMySQL(SQL 직접) + bcrypt + Jinja2
#  흐름: 요청 → 라우터(STEP7·8) → 업무로직(STEP6) → DAO(STEP5) → MySQL
# =====================================================================
from contextlib import asynccontextmanager
from datetime import datetime
from typing import List

import bcrypt
import pymysql
from fastapi import FastAPI, Form, HTTPException, Request
from fastapi.responses import RedirectResponse
from fastapi.templating import Jinja2Templates
from pydantic import BaseModel, Field, ValidationError


# ---------------------------------------------------------------------
# STEP 1. DB 접속 정보 — host/port 필수, DictCursor로 결과를 dict로
# ---------------------------------------------------------------------
DB_CONFIG = {
    "host": "127.0.0.1",
    "port": 3306,
    "user": "root",
    "password": "mysql1234",           # 본인 MySQL 비밀번호
    "database": "fastapi_db",
    "charset": "utf8mb4",              # 한글·이모지
    "cursorclass": pymysql.cursors.DictCursor,  # row["name"]으로 접근
    # "init_command": "SET time_zone = '+09:00'",  # 필요 시 한국 시간대
}


def get_connection():
    # ** : 딕셔너리를 키=값 인자로 풀어서 전달
    return pymysql.connect(**DB_CONFIG)


# ---------------------------------------------------------------------
# STEP 2. DB·테이블 자동 생성 (서버 시작 시 1번)
# ---------------------------------------------------------------------
CREATE_USER_TABLE = """
CREATE TABLE IF NOT EXISTS user (
    id          INT AUTO_INCREMENT PRIMARY KEY,      -- 자동 증가 번호
    name        VARCHAR(50)  NOT NULL,
    phone       VARCHAR(13)  NOT NULL UNIQUE,        -- 중복 가입 방지 → IntegrityError
    password    VARCHAR(255) NOT NULL,               -- 평문 X, bcrypt 해시(60자)
    created_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at  DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP  -- 수정 시 자동 갱신
)
"""


def init_db():
    # ① DB가 아직 없을 수 있으므로 database 키를 뺀 설정으로 접속 → DB 생성
    config = {k: v for k, v in DB_CONFIG.items() if k != "database"}
    with pymysql.connect(**config) as conn:
        with conn.cursor() as cur:
            cur.execute(
                f"CREATE DATABASE IF NOT EXISTS {DB_CONFIG['database']} "
                "DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"
            )
        conn.commit()
    # ② 만든 DB에 접속 → 테이블 생성 (문자열 SQL이 MySQL에서 명령으로 실행됨)
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(CREATE_USER_TABLE)
        conn.commit()


@asynccontextmanager
async def lifespan(app: FastAPI):
    init_db()   # yield 앞: 서버 켜질 때 1번 실행
    yield       # 여기서 서버가 동작 / yield 뒤: 서버 꺼질 때 실행


app = FastAPI(title="회원 관리 v1", lifespan=lifespan)
templates = Jinja2Templates(directory="templates")


# ---------------------------------------------------------------------
# STEP 3. bcrypt — 해시(단방향) + salt(매번 다른 결과)
# ---------------------------------------------------------------------
def hash_password(plain: str) -> str:
    # str → bytes(encode) → 해시 → bytes → str(decode)해서 DB에 저장
    return bcrypt.hashpw(plain.encode("utf-8"), bcrypt.gensalt()).decode("utf-8")


def verify_password(plain: str, hashed: str) -> bool:
    # 저장된 해시 속 salt를 꺼내 다시 해시해서 비교 → True/False (== 비교 불가)
    return bcrypt.checkpw(plain.encode("utf-8"), hashed.encode("utf-8"))


# ---------------------------------------------------------------------
# STEP 4. Pydantic 스키마 — 요청 검증 / 응답 형식
# ---------------------------------------------------------------------
PHONE_PATTERN = r"^010-\d{4}-\d{4}$"


class UserCreate(BaseModel):          # 가입 요청 (위반 시 422)
    name: str = Field(..., min_length=1, max_length=50)
    phone: str = Field(..., pattern=PHONE_PATTERN)
    password: str = Field(..., min_length=8, max_length=20)  # bcrypt 72바이트 제한 대비


class UserOut(BaseModel):             # 응답 — password 필드 없음 → 자동으로 숨겨짐
    id: int
    name: str
    phone: str
    created_at: datetime


class PasswordUpdate(BaseModel):
    current_password: str
    new_password: str = Field(..., min_length=8, max_length=20)


class UserDelete(BaseModel):
    password: str                     # 탈퇴 전 본인 확인


# ---------------------------------------------------------------------
# STEP 5. DAO — SQL만 담당 (값은 항상 %s + 튜플 → SQL 인젝션 방지)
# ---------------------------------------------------------------------
def db_create_user(name: str, phone: str, hashed_pw: str) -> int:
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(
                "INSERT INTO user (name, phone, password) VALUES (%s, %s, %s)",
                (name, phone, hashed_pw),
            )
            new_id = cur.lastrowid        # 방금 생성된 id
        conn.commit()                     # 변경 SQL → commit 필수
    return new_id


def db_get_users() -> list:
    with get_connection() as conn:
        with conn.cursor() as cur:
            # password는 SELECT 하지 않음
            cur.execute("SELECT id, name, phone, created_at FROM user ORDER BY id DESC")
            return cur.fetchall()         # [dict, dict, ...]


def db_get_user(user_id: int):
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT id, name, phone, created_at FROM user WHERE id = %s", (user_id,))
            return cur.fetchone()         # dict 또는 None


def db_get_password_hash(user_id: int):
    # 해시는 본인 확인용으로 이 함수에서만 꺼낸다
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT password FROM user WHERE id = %s", (user_id,))
            row = cur.fetchone()
            return row["password"] if row else None


def db_update_password(user_id: int, hashed_pw: str) -> None:
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute("UPDATE user SET password = %s WHERE id = %s", (hashed_pw, user_id))
        conn.commit()                     # updated_at 자동 갱신


def db_delete_user(user_id: int) -> None:
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute("DELETE FROM user WHERE id = %s", (user_id,))
        conn.commit()


# ---------------------------------------------------------------------
# STEP 6. 업무 로직 — API와 HTML이 같이 사용, 문제 있으면 HTTPException
# ---------------------------------------------------------------------
def signup(data: UserCreate) -> int:
    try:
        return db_create_user(data.name, data.phone, hash_password(data.password))
    except pymysql.err.IntegrityError:    # phone UNIQUE 위반 = 중복 가입
        raise HTTPException(status_code=409, detail="이미 가입된 휴대폰 번호입니다.")


def check_password(user_id: int, password: str) -> None:
    hashed = db_get_password_hash(user_id)
    if hashed is None:
        raise HTTPException(status_code=404, detail="회원을 찾을 수 없습니다.")
    if not verify_password(password, hashed):
        raise HTTPException(status_code=401, detail="비밀번호가 일치하지 않습니다.")


def change_password(user_id: int, current_pw: str, new_pw: str) -> None:
    check_password(user_id, current_pw)                 # 본인 확인 먼저
    if current_pw == new_pw:
        raise HTTPException(status_code=400, detail="새 비밀번호가 현재 비밀번호와 같습니다.")
    db_update_password(user_id, hash_password(new_pw))  # 새 비번도 해시해서 저장


def withdraw(user_id: int, password: str) -> None:
    check_password(user_id, password)
    db_delete_user(user_id)


# ---------------------------------------------------------------------
# STEP 7. JSON API (Postman) — 파라미터 자동 수집: 경로/바디
# ---------------------------------------------------------------------
@app.post("/api/users", response_model=UserOut, status_code=201)
def api_signup(user: UserCreate):          # JSON 바디 → UserCreate 자동 변환·검증
    new_id = signup(user)
    return db_get_user(new_id)             # response_model이 응답 형식 정리


@app.get("/api/users", response_model=List[UserOut])
def api_get_users():
    return db_get_users()


@app.get("/api/users/{user_id}", response_model=UserOut)
def api_get_user(user_id: int):            # 경로 /api/users/5 → user_id=5 (int)
    user = db_get_user(user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="회원을 찾을 수 없습니다.")
    return user


@app.put("/api/users/{user_id}/password")
def api_change_password(user_id: int, body: PasswordUpdate):
    change_password(user_id, body.current_password, body.new_password)
    return {"message": "비밀번호가 변경되었습니다."}


@app.delete("/api/users/{user_id}")
def api_withdraw(user_id: int, body: UserDelete):   # DELETE도 JSON 바디 가능
    withdraw(user_id, body.password)
    return {"message": "회원 탈퇴가 완료되었습니다."}


# ---------------------------------------------------------------------
# STEP 8. HTML 화면 — form은 GET/POST만 / Form(...) / PRG(303)
# ---------------------------------------------------------------------
MESSAGES = {"signup": "회원가입이 완료되었습니다.",
            "deleted": "회원 탈퇴가 완료되었습니다.",
            "password": "비밀번호가 변경되었습니다."}

FIELD_ERRORS = {"name": "이름은 1~50자로 입력하세요.",
                "phone": "휴대폰 번호는 010-1234-5678 형식으로 입력하세요.",
                "password": "비밀번호는 8~20자로 입력하세요.",
                "new_password": "새 비밀번호는 8~20자로 입력하세요."}


def validation_message(e: ValidationError) -> str:
    field = e.errors()[0]["loc"][0]        # 첫 번째로 틀린 필드 이름
    return FIELD_ERRORS.get(field, "입력값을 확인하세요.")


@app.get("/")
def page_index(request: Request, msg: str = ""):   # 쿼리 /?msg=signup → msg 자동 수집
    return templates.TemplateResponse(
        request, "index.html", {"users": db_get_users(), "msg": MESSAGES.get(msg, "")}
    )


@app.get("/signup")
def page_signup_form(request: Request):
    return templates.TemplateResponse(request, "signup.html", {"error": "", "form": {}})


@app.post("/signup")
def page_signup(request: Request,
                name: str = Form(...),       # <input name="name">
                phone: str = Form(...),
                password: str = Form(...)):
    form = {"name": name, "phone": phone}    # 에러 시 입력값 유지 (비번 제외)
    try:
        signup(UserCreate(name=name, phone=phone, password=password))  # 여기서 검증 실행
    except ValidationError as e:             # 형식 오류 → 한글 메시지
        return templates.TemplateResponse(
            request, "signup.html", {"error": validation_message(e), "form": form}, status_code=400)
    except HTTPException as e:               # 중복 가입 409
        return templates.TemplateResponse(
            request, "signup.html", {"error": e.detail, "form": form}, status_code=e.status_code)
    return RedirectResponse("/?msg=signup", status_code=303)   # PRG: POST → GET


def render_detail(request: Request, user_id: int, msg: str = "", error: str = "", status_code: int = 200):
    # 상세 화면 공통 함수 (정상 / 에러 모두 이 화면을 다시 그림)
    user = db_get_user(user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="회원을 찾을 수 없습니다.")
    return templates.TemplateResponse(
        request, "detail.html", {"user": user, "msg": msg, "error": error}, status_code=status_code)


@app.get("/users/{user_id}")
def page_detail(request: Request, user_id: int, msg: str = ""):
    return render_detail(request, user_id, msg=MESSAGES.get(msg, ""))


@app.post("/users/{user_id}/password")      # PUT 대신 POST + 별도 주소
def page_change_password(request: Request, user_id: int,
                         current_password: str = Form(...),
                         new_password: str = Form(...)):
    try:
        body = PasswordUpdate(current_password=current_password, new_password=new_password)
        change_password(user_id, body.current_password, body.new_password)
    except ValidationError as e:
        return render_detail(request, user_id, error=validation_message(e), status_code=400)
    except HTTPException as e:
        if e.status_code == 404:             # 없는 회원은 화면을 그릴 수 없으니 그대로 404
            raise
        return render_detail(request, user_id, error=e.detail, status_code=e.status_code)
    return RedirectResponse(f"/users/{user_id}?msg=password", status_code=303)


@app.post("/users/{user_id}/delete")        # DELETE 대신 POST + 별도 주소
def page_withdraw(request: Request, user_id: int, password: str = Form(...)):
    try:
        withdraw(user_id, password)
    except HTTPException as e:
        if e.status_code == 404:
            raise
        return render_detail(request, user_id, error=e.detail, status_code=e.status_code)
    return RedirectResponse("/?msg=deleted", status_code=303)
```
