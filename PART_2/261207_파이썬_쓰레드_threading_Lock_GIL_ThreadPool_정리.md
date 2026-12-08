# 파이썬 쓰레드 — threading · Lock · GIL · ThreadPoolExecutor 정리 (01 ~ 05)

> **이 수업을 왜 배우나?**
> FastAPI는 `def` 엔드포인트를 **쓰레드 풀**에서 실행합니다. 그래서 `get_db`, `create_user`를 왜 `def`로 썼는지, 동시에 요청이 여러 개 오면 서버 안에서 무슨 일이 생기는지 이해하려면 쓰레드를 알아야 합니다.
> 이번 수업은 **실행하기(01·02) → 안전하게(03) → 언제 빨라지나(04) → 실무 도구(05)** 순서로 진행했습니다. (06 Queue · 07 FastAPI · 08 종합 과제는 다음 시간)

---

## 📌 오늘의 키워드

| 키워드 | 한 줄 설명 |
| --- | --- |
| **프로세스** | 실행 중인 프로그램 하나. 메모리를 프로세스마다 **따로** 가짐 |
| **쓰레드** | 프로세스 안의 실행 흐름. Stack만 따로 갖고 Code·Data·Heap은 **공유** |
| **MainThread** | 프로그램이 시작될 때 자동으로 생기는 첫 쓰레드 |
| `threading.Thread` | 쓰레드 생성. `target=함수` (**괄호 X**), `args=(값,)` |
| `start()` / `join()` | 시작(기다리지 않음) / 끝날 때까지 기다림 |
| `args` / `kwargs` | 위치 인자는 **튜플**, 키워드 인자는 **dict** |
| `run()` 오버라이드 | `Thread`를 상속해서 쓰레드가 할 일을 클래스로 정의 |
| **데몬 쓰레드** | `daemon=True` → 메인이 끝나면 함께 강제 종료되는 배경 작업 |
| **경쟁 상태 (Race Condition)** | 확인 → 수정 사이에 다른 쓰레드가 끼어들어 결과가 꼬임 |
| `Lock` / `with lock:` | 한 번에 한 쓰레드만 들어가게 잠금 |
| **GIL** | CPython에서 한 순간에 한 쓰레드만 파이썬 코드를 실행하게 하는 잠금 |
| **I/O 바운드 vs CPU 바운드** | 기다리는 일 → 쓰레드로 빨라짐 / 계산하는 일 → 프로세스 필요 |
| `ThreadPoolExecutor` | 정해진 개수(`max_workers`)의 쓰레드를 **재사용**하는 풀 |
| `ProcessPoolExecutor` | 같은 사용법의 **프로세스** 풀 (CPU 작업용) |
| `submit` / `Future` / `result()` | 일 맡기기 / 교환권 / 결과 받기(예외도 여기서 다시 발생) |
| `as_completed` vs `map` | **끝난 순서** vs **요청한 순서** |

---

## 1. 프로세스와 쓰레드 — 모든 것의 출발점

### 1-1. 프로세스의 메모리 구조

프로그램을 실행하면 OS가 프로세스에 4가지 메모리 영역을 줍니다.

| 영역 | 들어있는 것 |
| --- | --- |
| **Code (Text)** | 작성한 코드(기계어) |
| **Data** | 전역 변수, static 변수 |
| **Heap** | 실행 중에 동적으로 만든 객체 (파이썬의 list · dict · 객체 대부분) |
| **Stack** | 함수 호출 시 생기는 지역 변수, 돌아갈 위치. 함수가 끝나면 사라짐 |

### 1-2. 쓰레드는 무엇을 공유하나

```
┌──────────────── Process ────────────────┐
│   Code     Data     Heap   ← 모두 공유   │
│  ┌─Thread1─┐          ┌─Thread2─┐       │
│  │  Stack  │          │  Stack  │ ← 각자 │
│  └─────────┘          └─────────┘       │
└─────────────────────────────────────────┘
```

- 쓰레드는 **Stack만 따로** 받고 나머지는 같은 프로세스의 쓰레드끼리 **공유**합니다.
- 👍 장점: 전역 변수 · dict 같은 데이터를 쓰레드끼리 쉽게 주고받음 (02의 `results` dict)
- 👎 단점: 같은 데이터를 동시에 고치면 꼬임 → **03 경쟁 상태**의 원인

|  | 프로세스 | 쓰레드 |
| --- | --- | --- |
| 메모리 | 프로세스마다 따로 | Stack만 따로, 나머지는 **공유** |
| 만드는 비용 | 큼 | 작음 |
| 예 | `python main.py`를 2번 실행 | 한 프로그램에서 다운로드 3개를 동시에 |

### 1-3. 쓰레드(프로세스)의 상태 — "기다리는 동안 CPU를 내놓는다"

```
NEW ──start()──▶ READY(RUNNABLE) ◀──dispatch/interrupt──▶ RUNNING ──끝──▶ TERMINATED
                        ▲                                    │
                        └──── I/O 끝남 ◀── BLOCKED(WAITING) ◀─┘ I/O 요청 (sleep·네트워크·파일·DB)
```

| 상태 | 뜻 |
| --- | --- |
| NEW | `Thread(...)`로 만들기만 하고 `start()` 전 |
| RUNNABLE (Ready) | 실행할 준비 완료, CPU 차례를 기다림 |
| RUNNING | 지금 CPU에서 실행 중 |
| BLOCKED (Waiting) | I/O 등을 기다리는 중 → **CPU를 쓰지 않음** |
| TERMINATED | 실행 끝 |

> 💡 **핵심 연결고리**: 쓰레드가 `time.sleep()`, 네트워크·DB 응답 대기 같은 **I/O로 BLOCKED 상태가 되면 CPU를 내려놓고**, 그 사이 다른 쓰레드가 실행됩니다. 이것이 01에서 3초 걸리던 일이 1초로 줄어드는 이유이고, 04 GIL 내용과도 이어집니다.

> 📝 **동시성 vs 병렬성**: 동시성은 여러 일을 **번갈아** 진행해서 동시에 하는 것처럼 보이는 것이고, 병렬성은 여러 코어에서 **정말 동시에** 실행하는 것입니다. 파이썬 쓰레드는 GIL 때문에 기본적으로 동시성 쪽입니다(04).

---

## 2. 쓰레드 기본 — 만들기 · 시작 · 기다리기 (01)

```python
import threading, time

def download(name, seconds):
    print(f"{name} 시작 ({threading.current_thread().name})")
    time.sleep(seconds)                      # 파일 다운로드 흉내 (I/O 대기)

threads = []
for name in ["파일A", "파일B", "파일C"]:
    t = threading.Thread(target=download, args=(name, 1), name=f"worker-{name}")
    t.start()                                # 시작만 시키고 바로 다음 줄로
    threads.append(t)

for t in threads:
    t.join()                                 # 3개 모두 끝날 때까지 기다림
```

| 방식 | 걸린 시간 | 이유 |
| --- | --- | --- |
| 순차 실행 | **3.00초** | 1초짜리를 하나 끝내고 다음 걸 시작 |
| 쓰레드 3개 | **1.00초** | 3개가 동시에 기다림 → 가장 긴 1초 |

### start()와 join()의 흐름

```
MainThread ──start(A)──start(B)──start(C)────────── join() 대기 ──▶ 다음 코드
                │         │         │                    ▲
Thread-1        └──download(A) 1초──────────────────────┤
Thread-2                  └──download(B) 1초────────────┤
Thread-3                            └──download(C) 1초──┘
```

- `start()` : 새 쓰레드를 시작하고 메인은 **기다리지 않고** 다음 줄로 감
- `join()` : 그 쓰레드가 끝날 때까지 메인이 기다림 → **결과를 읽거나 시간을 재기 전에 필수**

### ⚠️ 가장 흔한 실수 — `target=download()`

```python
threading.Thread(target=download, args=("A", 1))   # ✅ 함수를 '넘김' → 새 쓰레드가 실행
threading.Thread(target=download("A", 1))          # ❌ 괄호 때문에 메인이 지금 바로 실행
                                                   #    → 반환값 None 이 target → 쓰레드는 할 일 없음
```

실측: 0.3초 작업 3개 → 올바르게 쓰면 0.30초, 괄호를 붙이면 **0.90초**(순차와 같음)

### 🤔 생각해 보기 답

1. **[2]에서 join()을 지우면?** → 거의 **0.00초**. 쓰레드를 시작만 하고 끝나기를 기다리지 않은 채 시간을 쟀기 때문입니다. 실제 다운로드는 그 뒤에 끝납니다.
2. **`target=download()`이면?** → 위 설명처럼 메인에서 순차 실행됩니다.
3. **"완료" 메시지 순서가 매번 같을까?** → **아닙니다.** 어떤 쓰레드가 먼저 깨어날지는 OS 스케줄러가 정하므로 실행할 때마다 달라질 수 있습니다. 쓰레드 프로그램은 **순서를 가정하면 안 됩니다.**

---

## 3. 인자 · 결과 · 클래스 · 데몬 (02)

### ① 인자 전달 — `args`는 **튜플**

```python
t = threading.Thread(target=greet, args=("철수",), kwargs={"times": 2, "mark": "~"})
```

| 코드 | 실제로 넘어가는 것 |
| --- | --- |
| `args=("철수",)` ✅ | 튜플 → `greet("철수")` |
| `args=("철수")` ❌ | 괄호만 있는 그냥 문자열 → 한 글자씩 펼쳐져 `greet("철", "수")` → `TypeError` |

### ② 결과 받기 — Thread는 return 값을 돌려주지 않는다

```python
def square(n, results):
    results[n] = n * n           # 쓰레드마다 '다른 칸(key)'에 기록 → 서로 겹치지 않음

results = {}
threads = [threading.Thread(target=square, args=(n, results)) for n in range(1, 6)]
for t in threads: t.start()
for t in threads: t.join()       # join 전에 출력하면 비어 있을 수 있음!
print(results)                   # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

- `results` dict는 Heap에 있으므로 모든 쓰레드가 **공유**합니다(1-2).
- return 값을 바로 받고 싶다면 → **05의 `ThreadPoolExecutor` + `Future.result()`**

### ③ 클래스 쓰레드 — `run()` 오버라이드

```python
class Counter(threading.Thread):
    def __init__(self, label, n):
        super().__init__(name=f"counter-{label}")   # 부모 초기화 필수 (안 하면 start 시 에러)
        self.n, self.total = n, 0

    def run(self):                                   # 쓰레드에서 실행될 내용
        for i in range(1, self.n + 1):
            self.total += i
            time.sleep(0.01)

c1, c2 = Counter("A", 10), Counter("B", 100)
c1.start(); c2.start()        # ✅ start() → 새 쓰레드에서 run() 실행
c1.join();  c2.join()         # 끝난 뒤에 total 읽기 → 55 / 5050
```

| 호출 | 결과 |
| --- | --- |
| `c.start()` ✅ | 새 쓰레드가 만들어지고 그 안에서 `run()` 실행 |
| `c.run()` ❌ | 그냥 메서드 호출 → **MainThread**에서 순차 실행 |

### ④ 데몬 쓰레드 — 메인이 끝나면 함께 종료

```python
hb = threading.Thread(target=heartbeat, daemon=True)   # 무한 반복하는 배경 작업
hb.start()
time.sleep(1)
print("메인 종료")   # 여기서 프로그램 종료 → heartbeat도 함께 강제 종료
```

|  | 일반 쓰레드 | 데몬 쓰레드 |
| --- | --- | --- |
| 메인이 끝나면 | 쓰레드가 끝날 때까지 프로그램 유지 | **함께 강제 종료** |
| 용도 | 끝까지 해야 하는 일 (파일 저장, DB 기록) | 배경 작업 (상태 체크, heartbeat, 로그 감시) |

> ⚠️ `daemon=False`(기본값)로 무한 반복 쓰레드를 만들면 **프로그램이 끝나지 않습니다** (Ctrl+C로 종료).

### 🤔 생각해 보기 답

1. **모든 쓰레드가 `results["total"]` 같은 칸에 더한다면?** → `results["total"] += x`는 "읽기 → 더하기 → 쓰기" 3단계라서 중간에 다른 쓰레드가 끼어들면 값을 잃을 수 있습니다 → **03 경쟁 상태**, Lock이 필요합니다.
2. **데몬은 어디에 쓰면 안 될까?** → **파일 저장·DB 기록**처럼 반드시 끝나야 하는 일. 메인이 먼저 끝나면 중간에 잘려서 파일이 깨질 수 있습니다.

---

## 4. 경쟁 상태와 Lock (03) ★ 가장 중요

### 시나리오: 잔액 100원 통장에서 5명이 동시에 100원 출금

```python
def withdraw_unsafe(self, amount):
    if self.balance >= amount:      # ① 확인 — 5명 모두 "100원 있음"을 봄
        time.sleep(0.01)            # ② 처리 시간 — 이 사이에 다른 쓰레드들이 ①을 통과
        self.balance -= amount      # ③ 수정 — 5명 모두 출금
        return True
    return False
```

```
고객1: [① 100원 있음 ✓] [② 처리중...] [③ 잔액 0원]
고객2:   [① 100원 있음 ✓] [② 처리중...] [③ 잔액 -100원]
고객3:     [① 100원 있음 ✓] [② 처리중...] [③ 잔액 -200원]
 ...                                       → 성공 5명, 잔액 -400원 ❌
```

**경쟁 상태(Race Condition)**: 여러 쓰레드가 같은 데이터를 **확인 → 수정**하는 사이에 다른 쓰레드가 끼어들어 결과가 꼬이는 현상. **가끔만 틀려서** 재현이 어렵다는 것이 진짜 무서운 점입니다.

### 해결: `with lock:` 으로 "확인 ~ 수정"을 한 덩어리로

```python
self.lock = threading.Lock()

def withdraw_safe(self, amount):
    with self.lock:                 # 들어갈 때 acquire, 나올 때 release (에러가 나도 자동 해제)
        if self.balance >= amount:
            time.sleep(0.01)
            self.balance -= amount
            return True
        return False
```

```
고객1: [🔒 확인·출금 → 0원]
고객2: [lock 대기....][🔒 잔액 0 → 실패]
고객3: [lock 대기.............][🔒 실패]   → 성공 1명, 잔액 0원 ✅
```

| | 출금 성공 | 최종 잔액 |
| --- | --- | --- |
| Lock 없음 | **5명** | **-400원** ❌ |
| Lock 사용 | 1명 | 0원 ✅ |

> 💡 `with lock:`을 쓰는 이유: `lock.acquire()` / `lock.release()`를 직접 쓰면, 중간에 예외가 날 때 release를 못 해서 **다른 쓰레드가 영원히 기다리는 상황(데드락)**이 생길 수 있습니다. `with`는 이를 자동으로 막아 줍니다.

### `counter += 1`은 안전할까?

```python
counter = 0
counter_lock = threading.Lock()

def add_million():
    global counter
    for _ in range(1_000_000):
        with counter_lock:          # 짧게, 고치는 부분만 보호
            counter += 1
```

- `counter += 1`은 내부적으로 **LOAD(읽기) → ADD(+1) → STORE(저장)** 3단계입니다. 단계 사이에 쓰레드가 바뀌면 값을 잃을 수 있습니다.
- Python 3.10+에서는 Lock 없이도 4,000,000이 자주 나오지만, 그건 **우연**이지 언어가 보장하는 동작이 아닙니다. 버전·환경이 바뀌면 틀릴 수 있으니 **공유 데이터를 고치면 Lock**이 원칙입니다.

### 🤔 생각해 보기 답

1. **`time.sleep(0.01)`을 지우면?** → 끼어들 틈이 거의 없어서 대부분 1명만 성공합니다. 하지만 **"틈이 좁아졌을 뿐" 안전한 코드는 아닙니다.** 실제 서비스에서는 DB·네트워크 대기가 이 sleep 역할을 합니다.
2. **4,000,000이 나와도 Lock이 필요한 이유** → 위에서 설명한 대로 보장된 동작이 아니기 때문입니다.
3. **Lock을 for 전체에 걸면?** → 결과는 정확하지만, 한 쓰레드가 100만 번을 다 끝낼 때까지 나머지는 대기 → **사실상 순차 실행**. Lock은 **필요한 부분만 짧게**가 원칙입니다 (08 종합 과제에서 2.63초 vs 0.65초로 실측 예정).

---

## 5. GIL — 쓰레드가 빨라지는 일 vs 안 빨라지는 일 (04)

### GIL(Global Interpreter Lock)이란?

- 일반 파이썬(CPython)에는 **실행권이 1개**뿐이라, 한 순간에 **한 쓰레드만** 파이썬 코드를 실행합니다.
- 단, 쓰레드가 **기다리는 동안**(sleep · 네트워크 · 파일 · DB)에는 GIL을 **내려놓습니다** → 다른 쓰레드가 실행됨 (1-3의 BLOCKED 상태와 같은 이야기)

```
I/O 작업 (sleep 0.5 × 4)            CPU 작업 (제곱합 × 4)
Thread-1 [~~~~ 대기 ~~~~]           Thread-1 [█]   [█]   [█]   [█]
Thread-2 [~~~~ 대기 ~~~~]           Thread-2   [█]   [█]   [█]   [█]
Thread-3 [~~~~ 대기 ~~~~]           Thread-3     [█]   [█]   [█]   [█]
Thread-4 [~~~~ 대기 ~~~~]           Thread-4       [█]   [█]   [█]   [█]
→ 4개가 동시에 기다림 (0.5초)        → GIL을 번갈아 받아 조금씩 실행 → 전체 시간 그대로
```

### 실측 결과 (작업 4개, 2코어)

| 작업 | 순차 | 쓰레드 | 프로세스 |
| --- | --- | --- | --- |
| I/O (`sleep` 0.5초) | 2.00초 | **0.50초 (4배)** | — |
| CPU (제곱합 계산) | 1.35초 | 1.33초 **(1.0배)** | 0.96초 (1.4배) |

- 프로세스는 **프로세스마다 GIL이 따로** 있어서 CPU 작업이 진짜 병렬로 실행됩니다. (배수는 코어 수에 따라 달라짐)

### 코드 — 쓰레드 풀과 프로세스 풀은 사용법이 같다

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

def io_task(_):  time.sleep(0.5)                                  # 기다리는 일
def cpu_task(_): return sum(i * i for i in range(8_000_000))      # 계산하는 일

if __name__ == "__main__":                       # ⚠️ 프로세스 풀은 반드시 이 안에서
    with ThreadPoolExecutor(max_workers=4) as ex:
        list(ex.map(io_task, range(4)))          # list()로 감싸야 끝까지 기다림
    with ProcessPoolExecutor(max_workers=4) as ex:
        list(ex.map(cpu_task, range(4)))
```

| 작업 종류 | 예 | 해결 방법 |
| --- | --- | --- |
| **I/O 바운드** (기다리는 일) | DB 쿼리, API 호출, 파일 읽기 | **쓰레드** (또는 async) |
| **CPU 바운드** (계산하는 일) | 이미지 처리, 대량 계산 | **프로세스** (`ProcessPoolExecutor`) |

### 🤔 생각해 보기 답

1. **웹 서버가 DB 응답을 기다리는 일은?** → **I/O 작업**. 그래서 FastAPI가 `def` 함수를 쓰레드 풀에서 실행하는 것이 효과가 있습니다 (07에서 실측 예정).
2. **`if __name__ == "__main__":`을 지우고 Windows에서 실행하면?** → Windows는 새 프로세스를 만들 때 **파일을 처음부터 다시 import**합니다. 보호 블록이 없으면 자식 프로세스가 또 프로세스 풀을 만들려 해서 `RuntimeError`가 나거나 무한히 생성됩니다.

---

## 6. ThreadPoolExecutor — 쓰레드를 "풀"로 관리하기 (05)

쓰레드를 매번 직접 만들지 않고, **정해진 개수(`max_workers`)만 만들어 재사용**합니다. 실무에서는 대부분 이 방식을 씁니다.
(`with` 블록을 빠져나올 때 모든 작업이 끝날 때까지 자동으로 기다립니다 = `shutdown(wait=True)`)

### ① 작업 10개를 쓰레드 3개로

```python
with ThreadPoolExecutor(max_workers=3, thread_name_prefix="pool") as executor:
    futures = [executor.submit(time.sleep, 0.5) for _ in range(10)]
    for f in futures:
        f.result()                  # 끝날 때까지 기다림
# → 약 2.00초 (3개씩 처리: 3+3+3+1 = 4라운드 × 0.5초)
```

```
pool_0: [작업1][작업4][작업7][작업10]
pool_1: [작업2][작업5][작업8]
pool_2: [작업3][작업6][작업9]
        0     0.5    1.0   1.5    2.0초
```

### ② Future — "나중에 결과를 받을 교환권"

```
submit(fn, x) → Future(pending, 대기열) → running(쓰레드가 실행) → done(값 또는 예외 저장) → result()
```

- `submit()`은 기다리지 않고 **바로 Future를 돌려줌**
- `future.result()`는 끝날 때까지 기다렸다가 **return 값**을 줌 → 02에서 dict로 받던 불편함 해결

### ③ `as_completed` vs `map`

```python
# 끝난 순서대로 — page-3(1초)이 맨 마지막
future_to_page = {executor.submit(fetch, p): p for p in [3, 1, 2, 4, 5]}
for future in as_completed(future_to_page):
    print(future.result())

# 요청한 순서대로 — 3, 1, 2, 4, 5 그대로 (page-3이 끝날 때까지 나머지도 기다렸다 출력)
for result in executor.map(fetch, [3, 1, 2, 4, 5]):
    print(result)
```

| | 결과 순서 | 언제 쓰나 |
| --- | --- | --- |
| `as_completed` | **끝난 순서** | 빨리 끝난 것부터 처리하고 싶을 때 (진행률 표시, 먼저 온 응답 사용) |
| `map` | **요청한 순서** | 입력과 결과의 순서를 맞춰야 할 때 |

> 💡 `as_completed`에 dict(`{future: page}`)를 넘기는 이유: 끝난 순서가 뒤죽박죽이므로 **"이 future가 몇 번 작업이었는지"**를 찾기 위해서입니다.

### ④ 예외 처리 — 쓰레드 안의 예외는 `result()`에서 다시 발생

```python
futures = {executor.submit(risky, n): n for n in range(1, 5)}
for future in as_completed(futures):
    n = futures[future]
    try:
        print(f"{n}번 성공: {future.result()}")
    except ValueError as e:                     # 쓰레드에서 난 예외가 여기서 다시 터짐
        print(f"{n}번 에러 처리 - {e}")
# → 2번만 '에러 처리', 나머지는 성공
```

- 쓰레드 안에서 난 예외는 그 자리에서 프로그램을 죽이지 않고 **Future 안에 조용히 저장**됩니다. `result()`를 부르지 않으면 에러가 난 줄도 모를 수 있습니다.

### 🤔 생각해 보기 답

1. **max_workers를 10으로 바꾸면?** → 10개가 한 번에 실행 → **약 0.5초**. **1000으로 바꾸면?** → 작업이 10개뿐이라 그대로 0.5초. 쓰레드가 많을수록 만들고 전환하는 비용과 메모리가 늘어서 무작정 늘리는 건 손해입니다. (기본값은 `min(32, CPU 코어 수 + 4)`)
2. **as_completed vs map** → 위 표 참고.
3. **FastAPI 쓰레드 풀(40개)에 동시 요청 100개가 오면?** → 40개는 바로 처리되고 나머지 **60개는 빈 쓰레드가 생길 때까지 대기**합니다 (05 [1]의 대기열과 같은 구조).

---

## 7. 내 실습 코드 체크 포인트

| 파일 | 현재 코드 | 문제 / 수정 |
| --- | --- | --- |
| 01 TODO 3 | `#t.join()` 주석 처리 | 출력 순서 확인용으로는 OK. 마지막에 `t.join()`을 살려야 TODO 완성 |
| 02 [3] Counter | `print(f"... i = {i>3} ...")` | `{i>3}`는 True/False가 찍힘 → `{i}` |
| 02 [3] Counter | 반복마다 `print(self.total)` | 디버깅용 출력이 너무 많음 → 삭제 |
| 02 [3] | `# c1.join(); c2.join()` 주석 처리 | join 없이 total을 읽어서 **55 / 5050이 아닌 중간값**이 나옴, 시간도 0초대 → join 살리기 |
| 02 [4] | `daemon=False` | heartbeat가 무한 반복이라 **프로그램이 안 끝남** → `daemon=True` |
| 03 TODO 3 | `counter += 1`에 Lock 없음 | `with counter_lock:` 안에 넣기 (들여쓰기도 정리) |
| 05 | 들여쓰기 3칸 | 동작은 하지만 파이썬 관례는 **4칸** |

---

## 8. 자주 하는 실수 (01 ~ 05)

| 실수 | 증상 | 해결 |
| --- | --- | --- |
| `target=func()` | 쓰레드가 아니라 메인에서 순차 실행 | `target=func` |
| `args=("철수")` | 문자열이 한 글자씩 인자로 나뉘어 에러 | `args=("철수",)` |
| `join()` 누락 | 결과가 비어 있음 · 시간 측정이 0초 | 결과를 읽기 전에 `join()` |
| `run()` 직접 호출 | 새 쓰레드가 아니라 메인에서 실행 | `start()` |
| 공유 데이터에 Lock 없음 | 가끔만 틀림 (재현 어려움) | `with lock:` |
| Lock을 너무 넓게 | 정확하지만 사실상 순차 실행 | 고치는 부분만 짧게 |
| CPU 작업에 쓰레드 | 전혀 빨라지지 않음 (GIL) | `ProcessPoolExecutor` |
| Windows에서 프로세스 풀 | 무한 생성 · `RuntimeError` | `if __name__ == "__main__":` |
| `ex.map(...)`을 `list()`로 안 감쌈 | 결과를 안 꺼내면 예외를 놓침 | `list(ex.map(...))` 또는 for로 순회 |
| `future.result()` 안 부름 | 쓰레드 안의 에러를 모르고 지나감 | `result()` + `try/except` |

---

## 9. 오늘 배운 전체 흐름 한눈에 보기

```python
# =====================================================================
#  파이썬 쓰레드 01 ~ 05 전체 흐름
#  실행하기(Thread) → 결과 다루기 → 안전하게(Lock) → 언제 빨라지나(GIL) → 실무 도구(Pool)
# =====================================================================
import threading
import time
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor, as_completed


# ---------------------------------------------------------------------
# [01] 쓰레드 기본 : Thread 생성 → start() → join()
# ---------------------------------------------------------------------
def download(name: str, seconds: float) -> None:
    # current_thread().name : 지금 이 코드를 실행 중인 쓰레드 이름
    print(f"  ▶ {name} 시작 ({threading.current_thread().name})")
    time.sleep(seconds)      # I/O 대기 → 쓰레드는 BLOCKED, CPU(GIL)를 내려놓음
    print(f"  ■ {name} 완료")


def step01_basic() -> None:
    start = time.perf_counter()
    threads = []
    for name in ["파일A", "파일B", "파일C"]:
        # target 에는 함수 '이름'만! download() 처럼 괄호를 붙이면 메인에서 바로 실행됨
        # args 는 튜플 → 값이 하나면 ("A",) 처럼 쉼표 필수
        t = threading.Thread(target=download, args=(name, 1), name=f"worker-{name}")
        t.start()            # 새 쓰레드 시작, 메인은 기다리지 않고 다음 줄로
        threads.append(t)
    for t in threads:
        t.join()             # 모두 끝날 때까지 대기 (안 하면 시간이 0초로 찍힘)
    print(f"  [01] {time.perf_counter() - start:.2f}초 (순차라면 3초)\n")


# ---------------------------------------------------------------------
# [02] 결과 받기 · 클래스 쓰레드 · 데몬
# ---------------------------------------------------------------------
def square(n: int, results: dict) -> None:
    results[n] = n * n       # Thread 는 return 을 못 돌려줌 → 공유 dict 의 '각자 다른 칸'에 기록


class Counter(threading.Thread):        # Thread 상속
    def __init__(self, label: str, n: int):
        super().__init__(name=f"counter-{label}")   # 부모 초기화 필수
        self.n, self.total = n, 0

    def run(self) -> None:              # start() 하면 새 쓰레드에서 이 run() 이 실행됨
        for i in range(1, self.n + 1):
            self.total += i


def heartbeat() -> None:
    while True:                         # 무한 반복 배경 작업
        print("  ♥ heartbeat")
        time.sleep(0.3)


def step02_result_class_daemon() -> None:
    results = {}
    ts = [threading.Thread(target=square, args=(n, results)) for n in range(1, 6)]
    for t in ts: t.start()
    for t in ts: t.join()               # join 한 '뒤에' 읽어야 다 채워져 있음
    print(f"  [02] 결과: {dict(sorted(results.items()))}")

    c = Counter("A", 10)
    c.start()                           # ✅ start() (run() 을 직접 부르면 메인에서 실행됨)
    c.join()
    print(f"  [02] {c.name}: {c.total}")

    # daemon=True → 메인이 끝나면 함께 강제 종료 (False 면 무한 반복이라 프로그램이 안 끝남)
    threading.Thread(target=heartbeat, daemon=True).start()
    time.sleep(0.7)
    print()


# ---------------------------------------------------------------------
# [03] 경쟁 상태와 Lock ★
#   확인(if) → 처리 시간 → 수정(-=) 사이에 다른 쓰레드가 끼어들면 결과가 꼬인다
# ---------------------------------------------------------------------
class BankAccount:
    def __init__(self, balance: int):
        self.balance = balance
        self.lock = threading.Lock()    # 계좌마다 자물쇠 1개

    def withdraw_unsafe(self, amount: int) -> bool:
        if self.balance >= amount:      # ① 5명 모두 "100원 있음"을 봄
            time.sleep(0.01)            # ② 이 사이에 다른 쓰레드들이 ①을 통과
            self.balance -= amount      # ③ 5명 모두 출금 → -400원
            return True
        return False

    def withdraw_safe(self, amount: int) -> bool:
        with self.lock:                 # 한 번에 한 쓰레드만 입장 (나올 때 자동 해제, 에러가 나도)
            if self.balance >= amount:  # 확인 ~ 수정을 '한 덩어리'로 묶음
                time.sleep(0.01)
                self.balance -= amount
                return True
            return False


def step03_race_lock() -> None:
    for method in ["withdraw_unsafe", "withdraw_safe"]:
        account, success = BankAccount(100), []

        def customer(name: str) -> None:
            if getattr(account, method)(100):   # 메서드 이름(문자열)으로 호출
                success.append(name)

        ts = [threading.Thread(target=customer, args=(f"고객{i}",)) for i in range(1, 6)]
        for t in ts: t.start()
        for t in ts: t.join()
        print(f"  [03] {method}: 성공 {len(success)}명, 잔액 {account.balance}원")
    # 결과: unsafe → 5명 / -400원 ❌ ,  safe → 1명 / 0원 ✅
    # counter += 1 도 LOAD→ADD→STORE 3단계 → 공유 변수를 고치면 Lock 으로 짧게 보호
    print()


# ---------------------------------------------------------------------
# [04] GIL : I/O 는 쓰레드로 빨라지고, CPU 는 프로세스가 필요
# ---------------------------------------------------------------------
def io_task(_: int) -> None:
    time.sleep(0.5)                     # 기다리는 동안 GIL 을 내려놓음 → 4개가 동시에 대기


def cpu_task(_: int) -> int:
    return sum(i * i for i in range(8_000_000))   # 계속 GIL 이 필요 → 쓰레드끼리 번갈아 실행


def measure(label: str, func, pool_cls=None) -> float:
    start = time.perf_counter()
    if pool_cls is None:                # 순차
        for i in range(4):
            func(i)
    else:                               # ThreadPoolExecutor / ProcessPoolExecutor : 사용법 동일
        with pool_cls(max_workers=4) as ex:
            list(ex.map(func, range(4)))   # list() 로 감싸야 결과를 다 받을 때까지 기다림
    sec = time.perf_counter() - start
    print(f"  [04] {label:<12}: {sec:.2f}초")
    return sec


def step04_gil() -> None:
    measure("I/O 순차", io_task)                          # 2.0초
    measure("I/O 쓰레드", io_task, ThreadPoolExecutor)    # 0.5초 (4배)
    measure("CPU 순차", cpu_task)
    measure("CPU 쓰레드", cpu_task, ThreadPoolExecutor)   # 거의 그대로 (GIL)
    measure("CPU 프로세스", cpu_task, ProcessPoolExecutor) # 빨라짐 (프로세스마다 GIL 이 따로)
    print()


# ---------------------------------------------------------------------
# [05] ThreadPoolExecutor : 쓰레드 재사용 · Future · as_completed / map · 예외
# ---------------------------------------------------------------------
def fetch(page: int) -> str:
    time.sleep(0.5 if page != 3 else 1.0)          # 3번 페이지만 1초
    return f"page-{page} ({threading.current_thread().name})"


def risky(n: int) -> int:
    if n == 2:
        raise ValueError(f"{n}번 작업 실패")
    return n * 10


def step05_pool() -> None:
    with ThreadPoolExecutor(max_workers=5, thread_name_prefix="pool") as executor:
        # submit → 바로 Future(교환권) 반환. dict 로 "어떤 future 가 몇 번 페이지인지" 기억
        future_to_page = {executor.submit(fetch, p): p for p in [3, 1, 2, 4, 5]}
        for future in as_completed(future_to_page):     # 끝난 순서 → page-3 이 맨 마지막
            print(f"  [05] as_completed: {future.result()}")

        for result in executor.map(fetch, [3, 1, 2, 4, 5]):   # 요청한 순서 그대로
            print(f"  [05] map         : {result}")

        futures = {executor.submit(risky, n): n for n in range(1, 5)}
        for future in as_completed(futures):
            try:
                print(f"  [05] {futures[future]}번 성공: {future.result()}")
            except ValueError as e:     # 쓰레드 안의 예외는 result() 를 부를 때 다시 발생
                print(f"  [05] 에러 처리 - {e}")
    # with 블록을 나오면 모든 작업이 끝날 때까지 자동으로 기다림 (shutdown(wait=True))
    # 👉 FastAPI 도 def 엔드포인트를 이런 쓰레드 풀(기본 40개)에서 실행 → 41번째 요청부터 대기


# ⚠️ ProcessPoolExecutor 때문에 실행 코드는 반드시 이 블록 안에 (Windows 는 자식이 파일을 다시 import)
if __name__ == "__main__":
    step01_basic()
    step02_result_class_daemon()
    step03_race_lock()
    step04_gil()
    step05_pool()
```

> **다음 수업 예고**: 06 Queue(생산자 · 소비자) → 07 FastAPI `def` vs `async def` 실측 → 08 종합 과제(한정 수량 주문, Lock 범위에 따른 속도 차이)
