# Psycopg 2 vs Psycopg 3 비교

Psycopg는 Python에서 가장 널리 쓰이는 PostgreSQL 어댑터입니다. Psycopg 3(패키지명 `psycopg`)는 Psycopg 2(패키지명 `psycopg2`)를 처음부터 다시 설계한 후속 버전이며, 단순한 업그레이드가 아니라 **별도 패키지**입니다. 두 버전은 한 환경에 동시에 설치할 수 있습니다.

---

## 1. 한눈에 보는 요약

| 항목 | Psycopg 2 | Psycopg 3 |
|---|---|---|
| 패키지명 / import | `psycopg2` / `import psycopg2` | `psycopg` / `import psycopg` |
| 현재 상태 | 유지보수 모드 (버그/호환성 수정 위주) | 활발히 개발 중 (신규 기능 추가) |
| 파라미터 바인딩 | **클라이언트 측** (문자열로 치환 후 전송) | **서버 측** (기본값, Extended Query Protocol) |
| Async 지원 | 제한적 (비동기 모드 + 외부 라이브러리 필요) | **네이티브** (`AsyncConnection`, `AsyncCursor`) |
| COPY | `copy_from`, `copy_to`, `copy_expert` | `cursor.copy()` 컨텍스트 매니저, `write_row()`, 바이너리 COPY |
| Prepared Statement | 수동 (`PREPARE`/`EXECUTE`) | 자동 (기본 5회 실행 후 자동 prepare) |
| Pipeline 모드 | 없음 | 지원 (libpq 14+) |
| Type hint | 없음 | 전체 타입 어노테이션 제공 |
| 커넥션 풀 | 내장 (`psycopg2.pool`) | 별도 패키지 (`psycopg_pool`, 동기/비동기 모두) |
| Row 변환 | `RealDictCursor`, `NamedTupleCursor` | `row_factory` (`dict_row`, `namedtuple_row`, `class_row` 등) |
| 타입 어댑테이션 | `register_adapter`, `register_type` | `Dumper` / `Loader` 클래스, `adapters` 맵 |
| `with conn:` 의미 | 트랜잭션 commit/rollback만 (**연결은 닫지 않음**) | commit/rollback **후 연결을 닫음** |
| 설치 | `pip install psycopg2-binary` | `pip install "psycopg[binary]"` |

---

## 2. 설치

### Psycopg 2

```bash
# 빌드 없이 설치 (개발/테스트용 권장)
pip install psycopg2-binary

# 소스 빌드 (운영 환경 권장, libpq-dev / pg_config 필요)
pip install psycopg2
```

### Psycopg 3

```bash
# 사전 빌드된 C 구현 포함 (가장 간편)
pip install "psycopg[binary]"

# 로컬 libpq를 사용해 C 확장 빌드
pip install "psycopg[c]"

# 순수 Python 구현 (libpq 필요)
pip install psycopg

# 커넥션 풀 포함
pip install "psycopg[binary,pool]"
```

Psycopg 3는 세 가지 구현을 제공합니다.

| 구현 | 설명 |
|---|---|
| `psycopg[binary]` | 사전 컴파일된 C 확장 + 번들 libpq. 설치가 가장 쉬움 |
| `psycopg[c]` | 시스템 libpq에 맞춰 직접 빌드. 성능 좋음 |
| `psycopg` (pure Python) | `ctypes`로 libpq 호출. 컴파일러 불필요, 상대적으로 느림 |

---

## 3. 가장 큰 차이: 파라미터 바인딩 방식

### Psycopg 2 — 클라이언트 측 바인딩

파라미터를 Python 쪽에서 SQL 문자열에 **이스케이프하여 직접 끼워 넣은 뒤** 서버로 전송합니다. 서버는 이미 값이 들어간 완성된 SQL 문자열만 받습니다.

```python
cur.execute("SELECT * FROM users WHERE id = %s", (10,))
# 서버로 전송되는 것: SELECT * FROM users WHERE id = 10
```

### Psycopg 3 — 서버 측 바인딩

쿼리와 파라미터를 **분리해서** 서버로 보냅니다 (`$1`, `$2` 형태). SQL 인젝션 방어가 더 구조적이고, prepared statement 재사용이 가능합니다.

```python
cur.execute("SELECT * FROM users WHERE id = %s", (10,))
# 서버로 전송되는 것: 쿼리 "SELECT * FROM users WHERE id = $1" + 파라미터 [10]
```

### 이로 인해 생기는 호환성 이슈

| 상황 | Psycopg 2 | Psycopg 3 (서버 측 바인딩) | 해결 방법 |
|---|---|---|---|
| `SET`, `CREATE TABLE`, `NOTIFY` 등 DDL/유틸리티 문에 파라미터 사용 | 동작 | **에러** (서버가 `$1`을 허용하지 않음) | `psycopg.sql` 사용 또는 `ClientCursor` 사용 |
| 테이블/컬럼명을 파라미터로 전달 | 불가 (문자열 포맷팅 필요) | 불가 | `psycopg.sql.Identifier` 사용 |
| `IN %s` + tuple | 동작 (tuple을 `(1,2,3)`으로 변환) | **불가** | `= ANY(%s)` + list 사용 |
| 타입이 모호한 파라미터 (`SELECT %s + 1`) | 리터럴로 치환되어 추론됨 | 서버가 타입을 못 정해 에러 날 수 있음 | `%s::int` 처럼 명시적 캐스팅 |
| Python `int` 전달 | 숫자 리터럴 | 값 크기에 따라 `int2`/`int4`/`int8`/`numeric`으로 전송 | 필요하면 캐스팅 |
| 리터럴 `%` 사용 | `%%` | `%%` | 동일 |

> 클라이언트 측 바인딩이 꼭 필요하면 Psycopg 3에서도 `ClientCursor`를 쓸 수 있습니다.
>
> ```python
> import psycopg
> conn = psycopg.connect(dsn, cursor_factory=psycopg.ClientCursor)
> ```

---

## 4. 연결과 트랜잭션

### 컨텍스트 매니저 동작 차이 (마이그레이션 시 가장 흔한 함정)

```python
# Psycopg 2
with psycopg2.connect(dsn) as conn:        # 블록 종료 시 commit/rollback만 수행
    with conn.cursor() as cur:             # 블록 종료 시 cursor close
        cur.execute("INSERT ...")
conn.close()                               # 연결은 직접 닫아야 함

# Psycopg 3
with psycopg.connect(dsn) as conn:         # 블록 종료 시 commit/rollback 후 연결 close
    with conn.cursor() as cur:
        cur.execute("INSERT ...")
# 여기서는 이미 연결이 닫혀 있음
```

### 트랜잭션 블록

```python
# Psycopg 3: 명시적 트랜잭션 블록 (중첩 시 SAVEPOINT 사용)
with conn.transaction():
    cur.execute("INSERT ...")
    with conn.transaction():   # SAVEPOINT
        cur.execute("INSERT ...")
```

### autocommit

```python
# Psycopg 2
conn = psycopg2.connect(dsn)
conn.autocommit = True

# Psycopg 3 (connect 인자로도 지정 가능)
conn = psycopg.connect(dsn, autocommit=True)
```

---

## 5. 비동기(Async) 지원

### Psycopg 2
- 기본적으로 동기 API 전용입니다.
- 비동기 모드(`async_=True`)와 `poll()`이 있지만 사용이 번거롭고, 일반적으로 `aiopg` 같은 래퍼 라이브러리를 사용했습니다.

### Psycopg 3
- `asyncio` 네이티브 지원이 내장되어 있습니다.

```python
import asyncio
import psycopg

async def main():
    async with await psycopg.AsyncConnection.connect(dsn) as conn:
        async with conn.cursor() as cur:
            await cur.execute("SELECT now()")
            print(await cur.fetchone())

asyncio.run(main())
```

- 동기/비동기 API가 거의 동일한 구조라서 코드 이식이 쉽습니다.
- FastAPI, Starlette 같은 async 웹 프레임워크와 함께 쓰기에 적합합니다.

---

## 6. COPY (대량 적재)

### Psycopg 2

```python
import io
buf = io.StringIO("1,Alice\n2,Bob\n")
cur.copy_expert("COPY users (id, name) FROM STDIN WITH CSV", buf)
```

### Psycopg 3

```python
# 행 단위 쓰기: 타입 변환 자동 처리
with cur.copy("COPY users (id, name) FROM STDIN") as copy:
    for row in [(1, "Alice"), (2, "Bob")]:
        copy.write_row(row)

# 읽기 (COPY TO)
with cur.copy("COPY users TO STDOUT") as copy:
    for data in copy:
        process(data)

# 바이너리 COPY
with cur.copy("COPY users FROM STDIN (FORMAT BINARY)") as copy:
    copy.set_types(["int4", "text"])
    copy.write_row((1, "Alice"))
```

| 항목 | Psycopg 2 | Psycopg 3 |
|---|---|---|
| API 형태 | 파일 객체 기반 | 컨텍스트 매니저 + 이터레이터 |
| Python 객체 → COPY | 직접 문자열 포맷 필요 | `write_row()`가 자동 변환 |
| 바이너리 COPY | 수동 처리 | 공식 지원 |
| async COPY | 불가 | 지원 |

---

## 7. 배치 실행 / 성능

### Psycopg 2

```python
from psycopg2.extras import execute_values, execute_batch

execute_values(cur, "INSERT INTO t (a, b) VALUES %s", rows)
execute_batch(cur, "INSERT INTO t (a, b) VALUES (%s, %s)", rows)
```

`executemany()` 자체는 단순 반복이라 느려서 `extras`의 헬퍼를 쓰는 것이 관례였습니다.

### Psycopg 3

```python
# executemany가 내부적으로 Pipeline 모드를 사용해 최적화됨
cur.executemany("INSERT INTO t (a, b) VALUES (%s, %s)", rows)

# 명시적 Pipeline 모드
with conn.pipeline():
    for r in rows:
        cur.execute("INSERT INTO t (a, b) VALUES (%s, %s)", r)
```

- `execute_values`, `execute_batch`는 **Psycopg 3에 없습니다**. `executemany()` 또는 `COPY`로 대체합니다.
- Pipeline 모드는 왕복(round-trip)을 줄여 지연이 큰 환경에서 효과가 큽니다.
- 같은 쿼리를 반복 실행하면 자동 prepared statement로 파싱/플래닝 비용이 줄어듭니다 (`prepare_threshold`로 조정, 기본 5).

---

## 8. Row 형태 (Dict / NamedTuple / 객체)

### Psycopg 2

```python
from psycopg2.extras import RealDictCursor
cur = conn.cursor(cursor_factory=RealDictCursor)
```

### Psycopg 3

```python
from psycopg.rows import dict_row, namedtuple_row, class_row
from dataclasses import dataclass

conn = psycopg.connect(dsn, row_factory=dict_row)

@dataclass
class User:
    id: int
    name: str

cur = conn.cursor(row_factory=class_row(User))
cur.execute("SELECT id, name FROM users")
users: list[User] = cur.fetchall()   # 타입 힌트와 함께 사용 가능
```

`row_factory`는 connection/cursor 어느 단계에서든 지정할 수 있고, 타입 체커(mypy 등)와 잘 맞물립니다.

---

## 9. 타입 어댑테이션 (Python ↔ PostgreSQL)

| 항목 | Psycopg 2 | Psycopg 3 |
|---|---|---|
| 커스텀 변환 등록 | `register_adapter()`, `register_type()` | `Dumper` / `Loader` 서브클래스 + `conn.adapters.register_dumper/loader` |
| 변환 범위 | 전역 또는 connection | 전역 / connection / cursor 단위로 세밀하게 제어 |
| JSON/JSONB | `Json` 래퍼 | `Json`, `Jsonb` 래퍼 (`psycopg.types.json`) |
| 배열 | list ↔ ARRAY 자동 변환 | 동일 + 바이너리/타입 정확도 향상 |
| Range / Multirange | Range 지원 | Range + Multirange(PG 14+) 지원 |
| UUID | `register_uuid()` 필요 | 기본 지원 |
| 바이너리 포맷 | 제한적 | 파라미터/결과 모두 바이너리 포맷 선택 가능 |
| Enum / Composite | 수동 등록 | `TypeInfo`, `register_enum`, `register_composite` 등 제공 |

---

## 10. 동적 SQL 작성 (`psycopg.sql`)

두 버전 모두 `sql` 모듈로 식별자/리터럴을 안전하게 조합할 수 있습니다.

```python
# Psycopg 2
from psycopg2 import sql

# Psycopg 3
from psycopg import sql

query = sql.SQL("SELECT {cols} FROM {tbl} WHERE id = %s").format(
    cols=sql.SQL(", ").join(map(sql.Identifier, ["id", "name"])),
    tbl=sql.Identifier("users"),
)
cur.execute(query, (10,))
```

서버 측 바인딩에서는 DDL 등에 파라미터를 쓸 수 없으므로 Psycopg 3에서 `sql` 모듈의 중요성이 더 커집니다.

---

## 11. 커넥션 풀

### Psycopg 2 (내장)

```python
from psycopg2.pool import SimpleConnectionPool, ThreadedConnectionPool

pool = ThreadedConnectionPool(1, 10, dsn)
conn = pool.getconn()
pool.putconn(conn)
```

### Psycopg 3 (`psycopg_pool` 별도 설치)

```python
from psycopg_pool import ConnectionPool, AsyncConnectionPool

with ConnectionPool(dsn, min_size=2, max_size=10) as pool:
    with pool.connection() as conn:     # 블록 종료 시 풀에 반환
        conn.execute("SELECT 1")
```

Psycopg 3 풀은 헬스 체크, 최대 수명(`max_lifetime`), 대기 타임아웃, 통계, 비동기 풀 등을 지원해 더 운영 친화적입니다.

---

## 12. 서버 사이드 커서

```python
# Psycopg 2: name을 주면 서버 사이드 커서
cur = conn.cursor(name="my_cursor")

# Psycopg 3: 동일하게 name 사용 (ServerCursor)
cur = conn.cursor(name="my_cursor")
cur.execute("SELECT * FROM big_table")
for row in cur:      # 서버에서 배치 단위로 가져옴
    ...

# Psycopg 3: 클라이언트 커서에서 결과를 스트리밍 (서버 사이드 커서 없이)
for row in conn.cursor().stream("SELECT * FROM big_table"):
    ...
```

Psycopg 3의 `cursor.stream()`은 결과를 한 행씩 받아 메모리 사용을 줄여 줍니다 (단, 연결이 스트리밍 중에는 점유됩니다).

---

## 13. 프레임워크 / 생태계 지원

| 프레임워크 | Psycopg 2 | Psycopg 3 |
|---|---|---|
| Django | 전 버전 지원 | 4.2부터 지원 |
| SQLAlchemy | `postgresql+psycopg2://` (오랜 기본값) | 2.0부터 `postgresql+psycopg://` (sync/async 모두) |
| 기타 라이브러리 | 레거시 코드/예제 풍부 | 신규 프로젝트에서 점점 표준화 |

> 라이브러리별 지원 여부와 최소 버전은 사용하는 버전의 공식 문서에서 확인하세요.

---

## 14. 마이그레이션 체크리스트 (2 → 3)

1. **패키지 교체**: `psycopg2` / `psycopg2-binary` → `psycopg[binary]` (필요 시 `[pool]`).
2. **import 변경**: `import psycopg2` → `import psycopg`.
3. **`with conn:` 동작 점검**: 블록 종료 시 연결이 닫힙니다. 연결을 재사용하는 코드가 있다면 수정합니다.
4. **`execute_values` / `execute_batch` 제거**: `executemany()` 또는 `COPY`로 변경합니다.
5. **`copy_from` / `copy_to` / `copy_expert`** → `cursor.copy()`로 변경합니다.
6. **`IN %s` + tuple** → `= ANY(%s)` + list로 변경합니다.
7. **DDL/`SET` 등에 파라미터를 쓰던 코드**: `psycopg.sql`로 바꾸거나 `ClientCursor`를 사용합니다.
8. **타입이 모호한 파라미터**: 명시적 캐스트(`%s::type`)를 추가합니다.
9. **`RealDictCursor` 등** → `row_factory=dict_row` 등으로 변경합니다.
10. **`register_adapter` 등 커스텀 타입 코드** → `Dumper`/`Loader` 방식으로 재작성합니다.
11. **커넥션 풀**: `psycopg2.pool` → `psycopg_pool`로 변경합니다.
12. **`cursor.mogrify()` 사용 시**: `ClientCursor`에서만 지원됩니다.
13. **ORM 사용 시**: 드라이버 URL(`postgresql+psycopg://`)과 버전 호환성을 확인합니다.
14. **테스트**: 특히 날짜/시간, `numeric`, JSON, 배열 컬럼의 입출력 타입이 이전과 동일한지 확인합니다.

---

## 15. 어떤 것을 선택할까?

### Psycopg 3를 권장하는 경우
- 신규 프로젝트
- `asyncio` 기반 애플리케이션 (FastAPI 등)
- 대량 적재(COPY), 배치 INSERT 성능이 중요한 경우
- 타입 힌트, `dataclass` 기반 row 매핑을 활용하고 싶은 경우
- 서버 측 바인딩 / prepared statement의 이점(보안, 반복 쿼리 성능)이 필요한 경우

### Psycopg 2를 유지할 수 있는 경우
- 안정적으로 동작 중인 레거시 시스템이고 마이그레이션 비용 대비 이점이 작은 경우
- 사용 중인 프레임워크/라이브러리가 아직 Psycopg 3를 지원하지 않는 경우
- 클라이언트 측 바인딩에 의존하는 코드가 많은 경우
- PostgreSQL 호환 DB(예: Greenplum 계열 등 포크/MPP 제품)에서 Extended Query Protocol, prepared statement 동작에 제약이 있을 수 있는 경우. 이 경우 Psycopg 3 도입 전에 **대상 DB에서의 호환성을 반드시 테스트**하세요.

---

## 16. 참고 자료

- Psycopg 3 공식 문서: <https://www.psycopg.org/psycopg3/docs/>
- Psycopg 2 공식 문서: <https://www.psycopg.org/docs/>
- Psycopg 2 → 3 차이점 가이드: <https://www.psycopg.org/psycopg3/docs/basic/from_pg2.html>
- 소스 저장소: <https://github.com/psycopg/psycopg>

> 이 문서는 일반적인 특성 위주의 비교입니다. 세부 버전별 지원 범위(Python/PostgreSQL 최소 버전, 신규 기능)는 사용하려는 릴리스의 공식 문서와 릴리스 노트를 확인하세요.
