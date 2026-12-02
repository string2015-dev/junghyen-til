# Session · Depends · get_db 동작 원리 정리

> 오늘의 관점 : **코드만 보지 말고 "개념 → 흐름 → 코드"를 같이 놓고 본다.**
> 어제는 DB 개념 ↔ ORM(파이썬)을 1:1로 매핑했고, 오늘은 그 ORM을 **요청 1건 안에서 누가·언제·어떻게** 쓰는지를 배웠다.

## 오늘의 키워드

| 키워드 | 한 줄 요약 |
|---|---|
| **PyMySQL** | 한마디로 **드라이버**. 파이썬 ↔ MySQL 실제 통신 담당 |
| **Engine** | `create_engine`이 만드는 연결 관리자 = DB 주소 + **커넥션 풀** + Dialect(DB별 SQL 번역) |
| **Session** | 파이썬과 DB 사이의 **작업 공간(장바구니)**. `add → commit / rollback → close` |
| **Connection vs Session** | 연결 = 물리적 통로(드라이버) / 세션 = 객체 변경을 추적하는 논리적 작업 공간 |
| **bind=engine** | 세션·metadata에 "어느 DB로 갈지" 목적지를 묶어줌 |
| **Base vs BaseModel** | Base = SQLAlchemy **테이블** 설계 / BaseModel = Pydantic **요청·응답 데이터** 검증 |
| **Base.metadata** | Base를 상속한 모든 모델의 테이블 설계도를 모아둔 **중앙 보관함** |
| **DI (의존성 주입)** | 필요한 객체를 직접 만들지 않고 **외부에서 받아 쓰는** 설계 |
| **Depends** | FastAPI의 DI 도구. "이 매개변수는 그 함수 결과로 채워 달라" |
| **get_db + yield** | 세션을 **만들고 → 빌려주고(yield) → 돌려받는(finally close)** 함수 |
| **sessionmaker** | 같은 설정의 세션을 찍어내는 **공장** `SessionLocal` |
| **IntegrityError** | `sqlalchemy.exc`(exc = Exceptions). unique·NOT NULL 등 규칙 위반 |
| **from_attributes** | Pydantic이 ORM 객체의 `.속성`을 읽어 응답으로 변환하게 허용 |
| **이벤트 루프 / 워커 스레드** | async 처리 = MainThread 1개 / `def` 함수 = AnyIO 워커 스레드(최대 40) |
| **context manager** | `with`처럼 **준비(enter) → 정리(exit)** 를 보장하는 관리자. FastAPI가 get_db를 이걸로 감쌈 |
| **세션 인증 vs JWT** | 로그인 유지 방식 2가지 (서버 저장 vs 토큰) |

---

## 1. 큰 그림 — 요청 1건이 DB에 저장되기까지

```
Client ──POST /users/──▶ FastAPI(create_user) ──Depends──▶ get_db ──▶ Session ──▶ MySQL
                            │                                  │
                            │ ① user : Pydantic 검증           │ ② db = Session 생성
                            │ ③ add → commit → refresh  ◀──────┘   yield로 빌려줌
                            │ ④ return → 응답
                            └──────────────────────────────▶ ⑤ finally: db.close() (반납)
```

| 층 | 담당 | 핵심 객체 |
|---|---|---|
| 인프라 준비 | 커넥션 풀 + ORM 규칙 | `engine`, `Base`, `User` |
| 입구 검증 | 들어온 JSON 검사 | `UserCreate(BaseModel)` |
| 작업 공간 대여 | 요청마다 세션 1개 | `get_db`, `Depends` |
| 트랜잭션 | 저장 확정 | `add → commit → refresh` |

---

## 2. Session — 작업 공간(장바구니)

```
add()      담기          (아직 DB에 없음)
commit()   확정 저장      (INSERT + COMMIT)
rollback() commit 전 취소
close()    다 쓰면 반납   ← 세션 종료이지, 커넥션(물리 연결) 종료가 아니다!
```

- **close()는 연결을 끊는 게 아니라 커넥션 풀에 반납** → 다음 요청이 즉시 재사용
- 세션은 생성 직후 연결을 점유하지 않음 → **SQL이 실제 필요한 순간(commit 등)에만** 연결을 빌림
- close 때 commit 안 된 작업은 **자동 rollback**

### Connection vs Session

| | Connection (연결) | Session (세션) |
|---|---|---|
| 성격 | 물리적 네트워크 통로 | 논리적 작업 공간 |
| 누가 | PyMySQL 드라이버 | SQLAlchemy ORM |
| 관리 | engine의 커넥션 풀 (기본 5 + overflow 10 = 15개) | 요청마다 1개 생성/종료 |

### Base vs BaseModel

| | `Base` (SQLAlchemy) | `BaseModel` (Pydantic) |
|---|---|---|
| 역할 | **DB 테이블** 설계 | **요청·응답 데이터** 검증 |
| 예시 | `class User(Base)` | `class UserCreate(BaseModel)` |
| 위치 | DB 쪽 | API 입구·출구 쪽 |

### Base.metadata / bind

```
[모델 클래스들] ──(상속 시 자동 등록)──▶ [Base.metadata] ──(create_all)──▶ [실제 DB]
 User, Product                          중앙 설계도 보관함                    MySQL
```

- `create_all(bind=engine)` : 보관함의 설계도 중 **DB에 없는 테이블만** CREATE
- `drop_all(bind=engine)` : 전부 DROP (테스트 초기화용)
- Alembic(마이그레이션 도구)도 이 metadata를 기준으로 실제 DB와 비교
- `bind=engine` : Session/metadata는 껍데기 → "이 engine을 통해 통신해라"라고 목적지 지정

---

## 3. Depends — 의존성 주입(DI)

**의존성** = A가 동작하려면 B가 필요한 관계 / **주입** = B를 A 안에서 만들지 않고 밖에서 넣어줌

```python
def create_user(user: UserCreate, db: Session = Depends(get_db)):
```

```
① FastAPI가 get_db() 먼저 실행 → ② yield로 나온 db 받기 → ③ create_user(db=…)에 주입 → ④ 응답 후 finally 실행
```

| 직접 호출 `db = get_db()` | `Depends(get_db)` |
|---|---|
| 닫기를 내가 관리 | 생성·주입·정리를 FastAPI가 |

**쓰는 이유** : 코드 중복 제거 / DB 설정 바뀌어도 get_db 하나만 수정 / 테스트 시 가짜(Mock) DB로 교체 쉬움
**다른 활용** : 인증 `Depends(get_current_user)`, 공통 쿼리 파라미터(페이지네이션)

---

## 4. get_db와 yield — 빌려주고, 기다렸다가, 돌려받는다

```python
def get_db():
    db = Session(bind=engine)   # ① 생성
    try:
        yield db                # ② 빌려주고 여기서 멈춤 → ③ create_user 실행
    finally:
        db.close()              # ④ 응답 끝나면 다시 깨어나 반납 (에러가 나도 실행)
```

| `return db` | `yield db` |
|---|---|
| 주고 끝 → 닫을 기회 없음 (**연결 누수**) | 주고 기다림 → finally로 **반드시 닫음** |

> 💡 프로세스 라이프사이클(생성 → 대기 → 종료·반납)과 같은 패턴. 차이는 **수명** : 프로세스는 서버 켜져 있는 동안, get_db는 **요청 1건** 동안.

---

## 5. 세션을 쓰는 3가지 방법 비교

| 실습 | 방식 | 특징 |
|---|---|---|
| 02 | `Session(bind=engine)` + get_db + Depends | 짧고 재사용 좋음. 대신 흐름이 숨겨짐 |
| 03 | `sessionmaker` 직접 사용 | create 함수 안에서 직접 `db.close()` → 흐름은 보이지만 길고, 에러 나면 close 건너뜀(누수) |
| 04 | **sessionmaker + get_db + Depends** | ✅ 실무 표준 |

```python
# 03 — 흐름은 보이지만 위험
@app.post("/users/")
def create_user(user: UserCreate):
    db = SessionLocal()
    db.add(...); db.commit()    # 여기서 에러 나면
    db.close()                  # ← 실행 안 됨!
```

```python
# 04 — 실무 표준
SessionLocal = sessionmaker(autoflush=False, bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

---

## 6. 심화 — 스레드 관점으로 본 요청 1건

uvicorn 프로세스 1개 안에 **두 종류의 스레드**가 일한다.

| 스레드 | 개수 | 하는 일 |
|---|---|---|
| **MainThread (이벤트 루프)** | 1 | 연결 수락, 라우팅, 바디 검증, 응답 전송 (async 코드) |
| **AnyIO 워커 스레드** | 최대 40 | `def`로 만든 get_db, create_user (동기 코드) |

### FastAPI가 get_db를 감싸는 방식 (소스)

```
def get_db (yield 있음)
  → contextmanager(get_db)          yield 앞 = __enter__ / 뒤 = __exit__
  → contextmanager_in_threadpool    enter/exit을 워커 스레드에서 실행   (concurrency.py)
  → AsyncExitStack 등록              요청 끝날 때 exit 예약              (routing.py / dependencies/utils.py)
```

- **routing.py** : 주소+메서드로 분기(라우팅) 관리
- **concurrency.py** : 동기 함수를 스레드풀로 넘기는 동시성 관리
- 이 enter/exit을 보장하는 구조가 **context manager**
- exit은 `CapacityLimiter(1)`로 따로 실행 → 40개가 꽉 차도 정리 단계가 막혀 교착(deadlock)되지 않게

### 타임라인

| 순서 | 스레드 | 하는 일 |
|---|---|---|
| 1 | MainThread | 요청 수신 · 라우팅 · UserCreate 검증 |
| 2 | 워커 | get_db yield 앞 (Session 생성) |
| 3 | MainThread | db를 매개변수에 주입 |
| 4 | 워커 | create_user (add · commit · refresh) |
| 5 | MainThread | dict → JSON · **응답 전송** |
| 6 | 워커 | get_db finally (**db.close**) — 응답이 나간 **뒤** |

- 워커가 일하는 동안 MainThread는 `await`로 비어 있음 → **다른 요청을 계속 받는다** (블로킹 X)
- `Depends(get_db, scope="request")`(기본) : 응답 먼저 → close 나중 (빠름)
  `scope="function"` : close 먼저 → 응답 나중

### 동시 요청과 한계

- 요청 3개 동시 → 워커 3개가 **병렬** 처리, 세션도 3개 (**세션은 요청끼리 공유 X**)
- 병목 : 동시 요청 100개 → 워커 40개 → **DB 커넥션 15개** → 나머지는 최대 30초 대기 후 TimeoutError
- `def` vs `async def`

| `def create_user` (이 실습) | `async def create_user` |
|---|---|
| 워커 스레드에서 실행 | MainThread에서 실행 |
| DB가 느려도 다른 요청 계속 받음 | 동기 `db.commit()`이 **이벤트 루프 전체를 멈춤** |
| 동기 Session엔 이게 정답 | → AsyncSession + 비동기 드라이버(aiomysql) 필요 |

---

## 7. 입력 + 조회 (실습 04 핵심)

```python
@app.post("/users/", response_model=UserOut, status_code=201)
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    new_user = User(username=user.username, email=user.email)
    db.add(new_user)
    try:
        db.commit()
    except IntegrityError:          # 중복 username
        db.rollback()               # 실패한 트랜잭션 취소
        raise HTTPException(409, "이미 존재하는 username입니다.")
    db.refresh(new_user)
    return new_user                 # ORM 객체 그대로 → UserOut (from_attributes 필요)
```

| 조회 | 코드 |
|---|---|
| 목록 | `db.query(User).order_by(User.id).offset(skip).limit(limit).all()` |
| 1건 | `db.query(User).filter(User.id == user_id).first()` |
| 조건 1건 | `db.query(User).filter_by(username=username).first()` |
| 부분 검색 | `db.query(Product).filter(Product.name.like(f"%{name}%")).all()` |

> ⚠️ **경로 선언 순서** : `/users/` → `/users/search` → `/users/{user_id}`
> search를 아래에 두면 "search"를 `user_id(int)`로 해석해서 422

> 💡 `from_attributes=True` : Pydantic은 기본적으로 dict(`user["name"]`)만 읽음 → ORM 객체(`user.name`)를 읽게 허용. 없으면 500.

---

## 8. 🤔 생각해 보기 정답 (실습 02)

| 질문 | 결과 | 이유 |
|---|---|---|
| 같은 요청 한 번 더 | **500** | `IntegrityError: Duplicate entry` (unique 위반) → 실습 04에서 rollback + 409로 해결 |
| `commit()` 삭제 | 응답 `id: null`, **DB엔 없음** | close 때 저장 안 된 작업은 rollback |
| `refresh()` 삭제 | `id: 1` **그대로 나옴** | commit 후 만료된 속성에 접근하면 SQLAlchemy가 자동으로 다시 SELECT |

추가 : 중복 실패 후 다른 username 입력 → id가 하나 건너뜀 (실패한 INSERT도 AUTO_INCREMENT 소모)

---

## 9. 과제 4 정리 — 모델에 `stock` 추가 후 재시작

| 질문 | 답 |
|---|---|
| 테이블에 stock이 생겼나? | ❌ `create_all`은 **없는 테이블만** 만들고 기존 테이블은 ALTER 하지 않음 |
| `/products/` 호출 결과 | **500** — ORM이 `SELECT ..., products.stock ...`을 만드는데 DB엔 컬럼이 없음 → `OperationalError (1054, Unknown column 'products.stock')` (POST의 INSERT도 같은 이유로 실패) |
| 해결 | 개발 중 : `DROP TABLE products;` 후 재시작 / 수동 : `ALTER TABLE products ADD COLUMN stock INT;` / 실무 : **Alembic** 마이그레이션 |

> 💡 서버 시작 코드에 ALTER를 넣는 방식은 매번 실행·이력 관리 문제가 생김 → 그 문제를 해결하려고 만든 게 Alembic.

---

## 10. (참고) 인증에서의 Session vs JWT

> ⚠️ 오늘 배운 DB Session과는 **이름만 같고 다른 개념**. HTTP는 Stateless(이전 요청을 기억 X)라 로그인 유지 방법이 필요하다.

| | Session 인증 | JWT |
|---|---|---|
| 저장 | **서버**(메모리/DB)에 사용자 정보, 클라이언트엔 Session ID(쿠키) | 사용자 정보+만료+서명을 **토큰**으로 클라이언트에 |
| 검증 | 서버 저장소와 대조 | 서버 비밀키로 서명만 검증 |
| 장점 | 강제 로그아웃·권한 변경 즉시 반영 | 서버 저장 X → 확장성(다중 서버, 모바일) |
| 단점 | 접속자 많을수록 메모리 부하, 다중 서버 공유 복잡 | 발급 후 강제 폐기 어려움, 탈취 위험 |
| 주 사용 | 금융권, 엄격한 통제 | 대규모 트래픽, MSA |

---

## 🔁 전체 흐름 한눈에 보기

```python
# =====================================================================
#  Session · Depends · get_db — 요청 1건의 일생 (실무 표준 형태)
#  사전 준비 : MySQL 에서 CREATE DATABASE fastapi_db;
#  실행     : uvicorn main:app --reload   →  http://127.0.0.1:8000/docs
# =====================================================================
from datetime import datetime
from typing import List

from fastapi import Depends, FastAPI, HTTPException
from pydantic import BaseModel, ConfigDict, Field
from sqlalchemy import Boolean, Column, DateTime, Integer, String, create_engine
from sqlalchemy.exc import IntegrityError          # exc = Exceptions(예외 모음)
from sqlalchemy.orm import Session, declarative_base, sessionmaker

# ---------------------------------------------------------------------
# [서버 시작 시 1번만 실행] uvicorn 이 main.py 를 위에서부터 읽음
# ---------------------------------------------------------------------
# ① engine : DB 주소 + 커넥션 풀(기본 5 + overflow 10 = 15개) + Dialect
#    - 실제 통신은 PyMySQL(드라이버)이 담당
#    - 이 시점엔 아직 접속 X
DATABASE_URL = "mysql+pymysql://root:1234@localhost:3306/fastapi_db"
engine = create_engine(DATABASE_URL)

# ② 세션 공장 : SessionLocal() 호출할 때마다 같은 설정의 새 세션
#    bind=engine → "이 세션은 저 engine 을 통해 DB 와 통신해라"
SessionLocal = sessionmaker(autoflush=False, bind=engine)

# ③ Base : SQLAlchemy 모델(테이블)의 부모.
#    상속한 클래스는 Base.metadata(중앙 설계도 보관함)에 자동 등록
Base = declarative_base()


# ④ DB 테이블 설계 (Base) — 클래스=테이블, 속성=컬럼, 인스턴스=행
class Product(Base):
    __tablename__ = "products"
    id          = Column(Integer, primary_key=True, index=True)
    name        = Column(String(100), nullable=False, index=True)
    price       = Column(Integer, nullable=False)
    is_sold_out = Column(Boolean, default=False)
    created_at  = Column(DateTime, default=datetime.now)   # 괄호 X → INSERT 마다 현재 시각
    # stock = Column(Integer, default=0)
    #   ↑ 나중에 추가하면 create_all 은 기존 테이블을 ALTER 하지 않음 → SELECT 시 500
    #     (DROP 후 재생성 / ALTER TABLE / Alembic)


# ⑤ 테이블 생성 : metadata 보관함을 읽어 "없는 테이블만" CREATE
#    여기서 처음으로 DB 에 실제 접속
Base.metadata.create_all(bind=engine)


# ⑥ 요청·응답 데이터 검증 (BaseModel) — Base 와 역할이 다르다!
class ProductCreate(BaseModel):                 # 입구 : 요청 바디 검증
    name: str = Field(..., min_length=1, max_length=100)
    price: int = Field(..., ge=0)               # 0 이상
    is_sold_out: bool = False                   # 실패 시 422, 함수는 실행조차 안 됨


class ProductOut(BaseModel):                    # 출구 : 응답 형식
    model_config = ConfigDict(from_attributes=True)   # ORM 객체의 .속성 을 읽게 허용
    id: int
    name: str
    price: int
    is_sold_out: bool
    created_at: datetime


# ⑦ 의존성 함수 : 세션을 만들고 → 빌려주고 → 돌려받는다
#    FastAPI 내부에서 contextmanager 로 감싸져
#    yield 앞 = __enter__ , finally = __exit__  →  둘 다 워커 스레드에서 실행
def get_db():
    db = SessionLocal()       # [워커 스레드] 요청 1건 = 세션 1개 (요청끼리 공유 X)
    try:
        yield db              # 여기서 멈춤 → db 가 엔드포인트의 매개변수로 주입됨
    finally:
        db.close()            # [워커 스레드] 응답 전송 '후' 실행 (scope="request" 기본)
                              # 연결을 끊는 게 아니라 커넥션 풀에 반납
                              # commit 안 된 작업은 자동 rollback


app = FastAPI(title="Session · Depends · get_db")


# ---------------------------------------------------------------------
# [요청마다 실행] POST /products/
#   MainThread  : 수신 → 라우팅(routing.py) → ProductCreate 검증
#   워커 스레드 : get_db 앞부분 → create_product 본문 (def 이므로)
#   MainThread  : 응답 JSON 전송
#   워커 스레드 : get_db finally (close)
# ---------------------------------------------------------------------
@app.post("/products/", response_model=ProductOut, status_code=201)
def create_product(product: ProductCreate,                 # Pydantic 검증 결과
                   db: Session = Depends(get_db)):         # DI : get_db 결과로 채워 달라
    new_product = Product(**product.model_dump())          # 검증된 값 그대로 ORM 객체로
    db.add(new_product)                                    # 장바구니에 담기 (아직 DB X)
    try:
        db.commit()                                        # 이 순간 커넥션을 빌려 INSERT + COMMIT
    except IntegrityError:                                 # unique / NOT NULL 등 위반
        db.rollback()                                      # 실패한 트랜잭션 취소
        raise HTTPException(status_code=409, detail="이미 존재하는 상품입니다.")
    db.refresh(new_product)                                # DB 가 만든 id, created_at 다시 읽기
    return new_product                                     # ORM 객체 → ProductOut 자동 변환


# ⚠️ 선언 순서 : 목록 → search → {product_id}  (반대면 "search" 를 int 로 해석해 422)
@app.get("/products/", response_model=List[ProductOut])
def read_products(skip: int = 0, limit: int = 10, db: Session = Depends(get_db)):
    return db.query(Product).order_by(Product.id).offset(skip).limit(limit).all()


@app.get("/products/search", response_model=List[ProductOut])
def search_products(name: str, db: Session = Depends(get_db)):
    return db.query(Product).filter(Product.name.like(f"%{name}%")).all()   # 부분 검색


@app.get("/products/{product_id}", response_model=ProductOut)
def read_product(product_id: int, db: Session = Depends(get_db)):
    product = db.query(Product).filter(Product.id == product_id).first()    # 없으면 None
    if product is None:
        raise HTTPException(status_code=404, detail="Product not found")
    return product

# 💡 def 로 선언했기 때문에 DB 작업이 느려도 이벤트 루프는 다른 요청을 계속 받는다.
#    async def 로 바꾸려면 AsyncSession + aiomysql 같은 비동기 드라이버가 필요.
# 확인 : SHOW CREATE TABLE products;  /  SELECT * FROM products;
```
