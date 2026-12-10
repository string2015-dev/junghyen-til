# 데이터베이스와 ORM (SQLAlchemy) 정리

## 오늘의 키워드

| 키워드 | 한 줄 요약 |
|---|---|
| **ORM** | SQL 대신 파이썬 클래스·객체로 DB를 다루는 기법 |
| **SQLAlchemy** | 파이썬 대표 ORM 라이브러리 |
| **PyMySQL** | SQLAlchemy가 MySQL과 실제로 통신할 때 쓰는 드라이버 |
| **create_engine** | DB 연결 정보 + 커넥션 풀을 관리하는 `engine` 생성 |
| **declarative_base** | 모든 모델(테이블 클래스)의 부모 클래스 `Base` 생성 |
| **`__tablename__`** | 실제 DB 테이블 이름 (빠뜨리면 `InvalidRequestError`) |
| **Column** | 테이블의 컬럼 = `Column(타입, 옵션...)` |
| **create_all** | 없는 테이블만 생성, 있는 테이블은 건드리지 않음 |
| **Session** | DB 작업 바구니 : `add → commit → refresh → close` |
| **sessionmaker** | 같은 설정의 세션을 찍어내는 공장(factory) `SessionLocal` |
| **get_db + Depends** | 요청마다 세션 자동 생성·종료 (실무 권장) |
| **flush / commit** | DB로 전송(미확정) / 영구 확정 (commit이 flush 포함) |
| **IntegrityError** | unique 중복 등 제약조건 위반 → `rollback()` + 409로 처리 |
| **from_attributes** | Pydantic이 ORM 객체 속성(`user.id`)을 읽게 해주는 설정 |

---

## 1. ORM이란?

SQL 쿼리 대신 **파이썬 클래스와 객체**로 데이터베이스를 다루는 기법

| DB | ORM (파이썬) |
|---|---|
| 테이블 | 클래스 (모델) |
| 컬럼 | 클래스 속성 (`Column`) |
| 행(레코드) | 클래스 인스턴스 (객체) |

> (참고) 물리적으로 접근할 때 → **레코드**, 논리적으로 접근할 때 → **row**

```python
# PyMySQL — SQL을 직접 작성
cur.execute("INSERT INTO users (username, email) VALUES (%s, %s)", ("kim", "kim@x.com"))
conn.commit()

# SQLAlchemy ORM — 객체로 작성
db.add(User(username="kim", email="kim@x.com"))
db.commit()
```

- 장점 : 가독성·유지보수 ↑, DB 종류(MySQL/PostgreSQL/SQLite)가 바뀌어도 코드 대부분 그대로
- 단점 : 내부에서 어떤 SQL이 실행되는지 모르고 쓰기 쉬움 → **SQL 기초는 필수**

---

## 2. 준비 : 설치 & DB 만들기

```bash
pip install sqlalchemy pymysql cryptography
```

| 패키지 | 역할 |
|---|---|
| sqlalchemy | ORM 라이브러리 |
| pymysql | MySQL 통신 드라이버 |
| cryptography | MySQL 8 기본 인증 방식 접속에 필요 |

> ⚠️ **SQLAlchemy는 테이블은 만들어 주지만, 데이터베이스(스키마)는 만들어 주지 않는다.**
> MySQL에서 먼저 실행 : `CREATE DATABASE db_name;`

---

## 3. DB 연결 — create_engine

```python
DATABASE_URL = "mysql+pymysql://root:1234@localhost:3306/db_name"
engine = create_engine(DATABASE_URL)
```

```
mysql+pymysql :// root : 1234 @ localhost : 3306 / db_name
└DB┘ └드라이버┘   └계정┘ └비번┘  └─호스트─┘  └포트┘  └DB 이름┘
```

- `create_engine` 시점엔 아직 접속 X → **첫 DB 작업(create_all 등) 때 실제 접속**
- 비밀번호에 `@ : /` 같은 특수문자가 있으면 `urllib.parse.quote_plus("p@ss")`로 변환

---

## 4. 모델 정의 — Base + Column

```python
Base = declarative_base()           # 이 클래스를 상속해야 테이블로 인식

class User(Base):
    __tablename__ = "users"         # 필수!
    id       = Column(Integer, primary_key=True, index=True)
    username = Column(String(50), unique=True, index=True)
    email    = Column(String(120))
```

### Column 타입 / 옵션 → MySQL

| 파이썬 | MySQL |
|---|---|
| `Integer` / `String(50)` / `Boolean` / `Float` / `DateTime` | INT / VARCHAR(50) / TINYINT(1) / FLOAT / DATETIME |
| `primary_key=True` | PRIMARY KEY |
| `index=True` | KEY `ix_테이블_컬럼` |
| `unique=True` | UNIQUE |
| `nullable=False` | NOT NULL |
| `default=값` | (DB가 아니라 **파이썬이 INSERT 시** 값 채움) |
| `autoincrement=True` | AUTO_INCREMENT |
| `ForeignKey("parents.id")` | FOREIGN KEY |
| `comment="..."` | COMMENT '...' |

> ⚠️ MySQL은 `String`에 **길이 필수** → `Column(String)`만 쓰면 `CompileError`
> 💡 Integer 기본 키는 `autoincrement` 안 써도 자동으로 AUTO_INCREMENT
> 💡 `unique=True, index=True` 같이 쓰면 `ix_users_username` UNIQUE 인덱스 하나로 생성

### default 함정 : 괄호 유무

```python
created_at = Column(DateTime, default=datetime.now)    # ✅ INSERT할 때마다 실행
created_at = Column(DateTime, default=datetime.now())  # ❌ 서버 시작 시각으로 고정
```

### ForeignKey는 참조 대상 모델이 있어야 함

`ForeignKey("parents.id")`를 쓰려면 `Parent` 모델(`__tablename__="parents"`)도 정의 → 없으면 `NoReferencedTableError`

---

## 5. 테이블 생성 — create_all

```python
Base.metadata.create_all(bind=engine)
```

| 상황 | 동작 |
|---|---|
| 테이블 없음 | 새로 생성 |
| 테이블 이미 있음 | 아무것도 안 함 (에러 X) |
| 모델에 컬럼 추가 | ⚠️ **반영 안 됨** (기존 테이블 수정 X) |

- 🤔 서버를 껐다 켜도 에러가 안 나는 이유 → 이미 있는 테이블은 건너뛰기 때문
- 🤔 `phone` 컬럼을 추가하고 재시작하면? → **안 생김**. 개발 중엔 `DROP TABLE` 후 재생성, 실무에선 **Alembic**(마이그레이션 도구)

---

## 6. 세션(Session) — DB 작업 바구니

```
db.add(객체)      → 바구니에 담기 (아직 DB에 없음)
db.commit()       → DB에 확정 저장 (INSERT + COMMIT)
db.refresh(객체)  → DB가 만든 값(id, default 등)을 객체에 다시 채움
db.close()        → 세션 종료 (연결 반납)
```

| 메서드 | 하는 일 | 트랜잭션 |
|---|---|---|
| `flush()` | 변경 사항을 DB로 전송 (SQL 실행) | 열려 있음 → rollback 가능 |
| `commit()` | flush + 확정 | 종료 |
| `refresh(obj)` | DB 최신 값으로 객체 갱신 | - |

- `autoflush=True`(기본) : commit 전이라도 query 직전에 자동 flush → 조회됨
- `autoflush=False` : commit 전 query → 못 찾음(None)

객체 상태 변화 : `Transient`(생성) → `Pending`(add) → `Persistent`(commit) → `Detached`(close)

---

## 7. 세션 쓰는 두 가지 방법

### ① Depends + get_db

```python
def get_db():
    db = Session(bind=engine)
    try:
        yield db          # 라우터 함수에 세션 빌려줌
    finally:
        db.close()        # 에러가 나도 반드시 닫힘

@app.post("/users/")
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    ...
```

### ② sessionmaker 직접

```python
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

@app.post("/users/")
def create_user(user: UserCreate):
    db = SessionLocal()
    ...
    db.commit()           # 여기서 에러 나면
    db.close()            # ← 실행 안 됨 → 세션 누수!
```

| 항목 | ① Depends + get_db | ② sessionmaker 직접 |
|---|---|---|
| 세션 관리 | FastAPI가 자동 생성·종료 | 함수 안에서 직접 |
| 재사용 | get_db 하나로 모든 API | 함수마다 반복 |
| 에러 시 | finally에서 반드시 닫힘 | close() 건너뜀 |

> ⚠️ SQLAlchemy 2.0에선 `autocommit=True` 불가 (ArgumentError)

### ✅ 실무 표준 = 둘을 합친 형태

```python
SessionLocal = sessionmaker(autoflush=False, bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

---

## 8. 조회 문법

| 코드 | SQL (개념) | 결과 |
|---|---|---|
| `db.query(User).all()` | `SELECT * FROM users` | 리스트 |
| `db.query(User).offset(1).limit(10).all()` | `LIMIT 10 OFFSET 1` | 리스트 |
| `db.query(User).filter(User.id == 1).first()` | `WHERE id = 1 LIMIT 1` | 객체 or None |
| `db.query(User).filter_by(username="kim").first()` | `WHERE username='kim'` | 객체 or None |
| `db.get(User, 1)` | 기본 키로 1건 | 객체 or None |

- 부분 검색 : `filter(Product.name.like(f"%{name}%"))`
- 2.0 스타일 : `db.scalars(select(User)).all()`
- ORM 객체를 그대로 응답하려면 Pydantic에 `model_config = {"from_attributes": True}` (v1의 `orm_mode`)

> 💡 중복으로 실패한 INSERT도 AUTO_INCREMENT 번호를 하나 소모 → 다음 id가 건너뛰어도 정상

---

## 9. 자주 나는 에러

| 에러 | 원인 | 해결 |
|---|---|---|
| `InvalidRequestError ... __tablename__` | `__tablename__` 누락 | 선언 |
| `CompileError: VARCHAR requires a length` | String 길이 누락 | `String(50)` |
| `NoReferencedTableError` | FK 대상 모델 없음 | 참조 모델 정의 |
| `IntegrityError (1062, Duplicate entry)` → 500 | unique 중복 | `try/except` + `rollback()` + 409 |
| `OperationalError (1049, Unknown database)` | DB 미생성 | `CREATE DATABASE` |
| `OperationalError (1045, Access denied)` | 계정/비번 틀림 | URL 확인 |
| `OperationalError (2003, Can't connect)` | MySQL 서버 꺼짐 | 서비스 시작 |
| `ArgumentError: autocommit=True` | 2.0에서 제거 | 옵션 삭제 |
| `MovedIn20Warning` | 옛 import 경로 | `from sqlalchemy.orm import declarative_base` |

---

## 10. 실습 정리

| 실습 | 파일 | 핵심 |
|---|---|---|
| 01 | `main.py` | engine → Base → User 모델 → create_all → `GET /` (`uvicorn main:app --reload`) |
| 01-2 | `models_example.py` | 다양한 Column 옵션 + Parent/Member(FK) + Session으로 직접 INSERT 후 기본값 확인 (`python models_example.py`) |
| 02 | Depends + get_db | 요청마다 세션 주입 |
| 03 | sessionmaker | 직접 열고 닫기, 에러 시 누수 문제 |
| 04 | 실무 표준 | 입력(409 처리) + 목록/1건 조회 |
| 05 | 종합 과제 | Product 모델 + CRUD + 검색 |

확인 SQL : `USE db_name; SHOW TABLES; SHOW CREATE TABLE users; SELECT * FROM users;`

---

## 🔁 전체 흐름 한눈에 보기

```python
# =====================================================================
#  FastAPI + SQLAlchemy ORM 전체 흐름 (실무 표준 형태)
#  사전 준비 : MySQL 에서 CREATE DATABASE fastapi_db;  ← DB는 직접 만들어야 함!
#  실행     : uvicorn main:app --reload   →  http://127.0.0.1:8000/docs
# =====================================================================
from datetime import datetime
from typing import List

from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel
from sqlalchemy import (Column, Integer, String, Boolean, DateTime,
                        ForeignKey, create_engine)
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session, declarative_base, sessionmaker

# ---------------------------------------------------------------------
# ① DB 연결 : "DB종류+드라이버://계정:비번@호스트:포트/DB이름"
#    - engine = 연결 정보 + 커넥션 풀. 이 시점엔 아직 접속 X
# ---------------------------------------------------------------------
DATABASE_URL = "mysql+pymysql://root:1234@localhost:3306/fastapi_db"
engine = create_engine(DATABASE_URL)

# ---------------------------------------------------------------------
# ② 세션 공장 : SessionLocal() 을 호출할 때마다 같은 설정의 새 세션 생성
#    - autoflush=False : commit 전 query 시 자동 flush 안 함
#    - autocommit 옵션은 2.0 에서 False 만 가능 → 생략
# ---------------------------------------------------------------------
SessionLocal = sessionmaker(autoflush=False, bind=engine)

# ---------------------------------------------------------------------
# ③ 모델의 부모 클래스 : 이걸 상속한 클래스는 Base.metadata 에 자동 등록됨
# ---------------------------------------------------------------------
Base = declarative_base()


# ---------------------------------------------------------------------
# ④ 모델(테이블) 정의 : 클래스 = 테이블, 속성 = 컬럼, 인스턴스 = 행
# ---------------------------------------------------------------------
class Parent(Base):
    __tablename__ = "parents"                       # 빠뜨리면 InvalidRequestError
    id   = Column(Integer, primary_key=True)        # Integer PK → 자동 AUTO_INCREMENT
    name = Column(String(50), nullable=False)       # NOT NULL


class User(Base):
    __tablename__ = "users"
    id         = Column(Integer, primary_key=True, index=True, comment="기본 키")
    username   = Column(String(50), unique=True, nullable=False, index=True)  # 중복 불가
    email      = Column(String(120), nullable=False)   # MySQL 은 String 길이 필수!
    is_active  = Column(Boolean, default=True)          # INSERT 시 파이썬이 True 채움
    created_at = Column(DateTime, default=datetime.now) # 괄호 X → INSERT 마다 현재 시각
    parent_id  = Column(Integer, ForeignKey("parents.id"))  # parents 모델이 있어야 함


# ---------------------------------------------------------------------
# ⑤ 테이블 생성 : 여기서 처음으로 DB 에 실제 접속
#    - 없으면 CREATE TABLE / 있으면 아무것도 안 함
#    - 모델에 컬럼을 추가해도 기존 테이블은 안 바뀜 (DROP 후 재생성 or Alembic)
# ---------------------------------------------------------------------
Base.metadata.create_all(bind=engine)


# ---------------------------------------------------------------------
# ⑥ Pydantic 모델 : 요청 검증(UserCreate) / 응답 형식(UserOut)
# ---------------------------------------------------------------------
class UserCreate(BaseModel):
    username: str
    email: str


class UserOut(BaseModel):
    model_config = {"from_attributes": True}   # ORM 객체 속성(user.id)을 읽어 응답 생성
    id: int
    username: str
    email: str
    is_active: bool


# ---------------------------------------------------------------------
# ⑦ 의존성 함수 : 요청마다 세션을 빌려주고, 응답 후 반드시 닫음
# ---------------------------------------------------------------------
def get_db():
    db = SessionLocal()       # 세션 생성
    try:
        yield db              # 라우터 함수의 db 매개변수로 전달
    finally:
        db.close()            # 에러가 나도 실행 → 세션 누수 방지


app = FastAPI()


# ---------------------------------------------------------------------
# ⑧ 입력 (Create) : add → commit → refresh
# ---------------------------------------------------------------------
@app.post("/users/", response_model=UserOut, status_code=201)
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    new_user = User(username=user.username, email=user.email)  # 객체(행) 생성 - Transient
    db.add(new_user)                                            # 바구니에 담기 - Pending
    try:
        db.commit()                                             # INSERT + 확정 - Persistent
    except IntegrityError:                                      # username 중복 (1062)
        db.rollback()                                           # 실패한 트랜잭션 취소
        raise HTTPException(status_code=409, detail="이미 존재하는 username입니다.")
    db.refresh(new_user)                 # DB 가 만든 id, created_at 등을 객체에 다시 채움
    return new_user                      # ORM 객체 → UserOut 으로 자동 변환


# ---------------------------------------------------------------------
# ⑨ 목록 조회 : offset/limit 로 페이지 처리  (SELECT ... LIMIT ? OFFSET ?)
# ---------------------------------------------------------------------
@app.get("/users/", response_model=List[UserOut])
def read_users(skip: int = 0, limit: int = 10, db: Session = Depends(get_db)):
    return db.query(User).offset(skip).limit(limit).all()


# ---------------------------------------------------------------------
# ⑩ 1건 조회 : filter().first() → 없으면 None → 404
# ---------------------------------------------------------------------
@app.get("/users/{user_id}", response_model=UserOut)
def read_user(user_id: int, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()   # 또는 db.get(User, user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="User not found")
    return user

# 확인 : MySQL → USE fastapi_db; SHOW CREATE TABLE users; SELECT * FROM users;
```
