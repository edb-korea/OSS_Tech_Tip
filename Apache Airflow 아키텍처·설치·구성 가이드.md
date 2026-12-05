# Apache Airflow 아키텍처·설치·구성 가이드

> Apache Airflow 3.x 기준 아키텍처, 설치, 구성, 사용 예시와 함께 Python DB 커넥터, NiFi 제어용 `nipyapi`, Airflow MCP 서버(`mcp-server-apache-airflow`) 설치·구성 방법을 정리한 문서입니다.

| 항목 | 기준 버전 (2026-12 PyPI/공식 문서 확인) |
|---|---|
| Apache Airflow | **3.4.0** (Python 3.11 ~ 3.14 지원) |
| 메타데이터 DB | PostgreSQL 14~18, MySQL 8.0/8.4 (MariaDB 미지원, SQLite는 개발용) |
| nipyapi | 1.9.0 (Python ≥ 3.11) |
| mcp-server-apache-airflow | 0.2.11 (Python ≥ 3.10) |
| apache-airflow-client | MCP 서버가 `>=2.7.0,<3` 로 고정 → **Airflow 2.x(REST API v1)용** |

> ⚠️ **먼저 알아둘 것 — MCP 서버와 Airflow 버전 호환성**
> `mcp-server-apache-airflow`는 `/api/v1` REST API를 호출합니다. Airflow 3.x는 `/api/v1`을 제거하고 `/api/v2`만 제공하므로, 3.x에서는 일부/전체 도구가 실패할 수 있습니다 (저장소에 Airflow 3 호환 PR #53 등이 아직 open 상태). 현재 CI도 Airflow 2.10.5 기준으로 통과 검증합니다. → [7장](#7-airflow-mcp-서버-mcp-server-apache-airflow)의 "버전 호환성 전략"을 참고하세요.

---

## 목차

1. [Airflow 아키텍처](#1-airflow-아키텍처)
2. [설치](#2-설치)
3. [구성](#3-구성)
4. [사용 예시](#4-사용-예시)
5. [Python 전용 DB 커넥터 설치·구성](#5-python-전용-db-커넥터-설치구성)
6. [NiFi 제어: nipyapi](#6-nifi-제어-nipyapi)
7. [Airflow MCP 서버 (mcp-server-apache-airflow)](#7-airflow-mcp-서버-mcp-server-apache-airflow)
8. [종합 예시: Airflow ↔ NiFi ↔ DB 파이프라인](#8-종합-예시-airflow--nifi--db-파이프라인)
9. [트러블슈팅 체크리스트](#9-트러블슈팅-체크리스트)
10. [참고 링크](#10-참고-링크)

---

## 1. Airflow 아키텍처

### 1.1 Airflow란

Airflow는 **Python 코드로 워크플로를 정의·스케줄링·모니터링**하는 오케스트레이터입니다.

- **Dag** (Directed Acyclic Graph): 작업(Task)과 의존성을 정의한 워크플로. 3.x 공식 문서는 "DAG" 대신 "Dag"로 표기합니다.
- **Task**: 실행 단위. Operator(미리 만들어진 작업), `@task`(Python 함수), Sensor(조건 대기)로 만듭니다.
- **Dag Run / Task Instance**: Dag의 1회 실행 / 그 안의 Task 1회 실행.
- **Asset** (2.x의 Dataset): 데이터 산출물. Asset 업데이트를 트리거로 Dag를 실행할 수 있습니다.
- **Connection / Variable / XCom**: 외부 시스템 접속정보 / 전역 설정값 / Task 간 소량 데이터 전달.

> Airflow는 **오케스트레이터**이지 데이터 처리 엔진이 아닙니다. 대용량 처리는 DB·Spark·NiFi 등 외부 시스템에 맡기고, Airflow는 "언제, 어떤 순서로, 실패 시 어떻게"를 제어하는 용도로 쓰는 것이 정석입니다.

### 1.2 구성 요소 (Airflow 3.x)

```
                    ┌──────────────────────────────────────────────┐
  사용자/CLI/MCP ──▶│  API Server  (REST API v2 + Web UI + Execution API) │
                    └───────▲───────────────────────▲──────────────┘
                            │ Execution API (JWT)   │ SQL
                            │ (상태 보고, 연결/변수 조회) │
┌────────────┐   파싱·직렬화  ┌──────────┐   ┌───────┴────────┐
│ Dag Bundle │──────────────▶│Dag       │──▶│  Metadata DB   │◀── Scheduler
│ (git/local)│               │Processor │   │ (PostgreSQL 등)│     │ Executor 설정
└─────▲──────┘               └──────────┘   └────────────────┘     ▼
      │ Dag 파일 동기화                                      ┌─────────────┐
      └──────────────────────────────────────────────────────│   Workers   │
                                                              │(Local/Celery│
        ┌───────────┐                                         │ /K8s Pod)   │
        │ Triggerer │ (deferrable 작업용 asyncio 이벤트 루프)   └─────────────┘
        └───────────┘
```

| 구성 요소 | 필수 | 역할 |
|---|---|---|
| **Scheduler** | 필수 | Dag 스케줄 판단, Task를 Executor에 제출. Executor는 Scheduler의 설정값이며 별도 프로세스가 아님 |
| **Dag Processor** | 필수 | Dag Bundle의 Dag 파일을 파싱해 메타DB에 직렬화 저장. **Scheduler와 분리**되어 Scheduler가 Dag 작성자의 코드를 직접 실행하지 않음 (보안) |
| **Dag Bundle** | 필수 | Dag 파일의 출처. 기본은 로컬 폴더, Git bundle 등으로 버전 관리 가능 |
| **API Server** | 필수 | REST API, Web UI, 그리고 Task가 상태를 보고하는 **Execution API** 제공 |
| **Metadata DB** | 필수 | Task/Dag/Variable 상태 저장 (PostgreSQL·MySQL 권장) |
| **Worker** | 선택 | Task 실제 실행. LocalExecutor는 Scheduler 내부, Celery는 상시 프로세스, K8s는 Pod |
| **Triggerer** | 선택 | Deferrable Operator(비동기 대기) 처리 |
| **Plugins 폴더** | 선택 | 기능 확장 |

### 1.3 Airflow 3에서 달라진 점 (2.x 대비)

| 영역 | 2.x | 3.x |
|---|---|---|
| Task 실행 | Worker가 메타DB에 직접 접근 | **Task SDK + Execution API** 경유 (Worker가 DB 직접 접근 안 함) |
| 웹 서버 | `airflow webserver` | `airflow api-server` |
| Dag 파싱 | Scheduler 내부 | **독립 `dag-processor`** 필수 |
| Dag 소스 | 로컬 `dags_folder` | **Dag Bundles** (local/git 등) |
| REST API | `/api/v1` | `/api/v2` (v1 제거), JWT 인증 |
| 인증 | FAB 기본 (Flask-AppBuilder) | **Auth Manager** 플러그인 구조. 기본 `SimpleAuthManager`, FAB는 `apache-airflow-providers-fab` 로 선택 |
| Dataset | `Dataset` | `Asset` (`from airflow.sdk import Asset`) |
| 기본 Operator | `airflow.operators.*` | `apache-airflow-providers-standard` (`airflow.providers.standard.*`) |
| DAG 작성 import | `from airflow import DAG` | `from airflow.sdk import DAG, dag, task` |
| 기본 `catchup` | True | **False** |
| DB 마이그레이션 | `airflow db init/upgrade` | `airflow db migrate` |

### 1.4 Executor 선택

| Executor | 특징 | 용도 |
|---|---|---|
| `LocalExecutor` | Scheduler 노드에서 프로세스로 실행. 설치 간단 | 단일 서버, 소규모 |
| `CeleryExecutor` | Redis/RabbitMQ 브로커 + 상시 Worker. 수평 확장 | 온프레미스 VM 다중 노드 |
| `KubernetesExecutor` | Task당 Pod 생성. 격리·탄력적 | K8s 환경 |
| Edge/기타 | 원격·엣지 Worker 등 | 특수 환경 |

> 3.x는 `executor = LocalExecutor,CeleryExecutor`처럼 **복수 Executor** 설정도 지원합니다 (Dag/Task 단위로 선택).

### 1.5 배포 토폴로지

- **개발**: `airflow standalone` (SQLite, 전 컴포넌트 단일 프로세스) — 운영 금지
- **소규모 운영**: 1대 VM + PostgreSQL + LocalExecutor (scheduler, dag-processor, api-server, triggerer를 systemd로 분리 기동)
- **중대규모 온프레미스**: PostgreSQL(HA) + Redis + CeleryExecutor, Worker N대, 공유 Dag 배포(Git bundle)
- **K8s**: 공식 Helm Chart + KubernetesExecutor (공식 문서가 운영 환경에서 권장)

---

## 2. 설치

### 2.1 공통 원칙

- **반드시 가상환경(venv/uv) + constraints 파일**로 설치합니다. Airflow는 라이브러리이면서 애플리케이션이라 의존성 충돌이 잦기 때문입니다.
- 공식 지원 설치 도구는 **pip, uv** 뿐입니다 (poetry, pip-tools는 미지원).
- 운영 환경은 **Linux(Debian Bookworm 등)** 만 지원합니다. Windows는 WSL2.
- 메모리 최소 4GB 권장.

### 2.2 로컬 개발: `airflow standalone`

```bash
# uv 사용 (권장)
uv venv --python 3.12
source .venv/bin/activate

AIRFLOW_VERSION=3.4.0
PYTHON_VERSION="$(python -c 'import sys; print(f"{sys.version_info.major}.{sys.version_info.minor}")')"
CONSTRAINT_URL="https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PYTHON_VERSION}.txt"

uv pip install "apache-airflow==${AIRFLOW_VERSION}" --constraint "${CONSTRAINT_URL}"
```

```bash
# pip 사용
python3 -m venv .venv && source .venv/bin/activate
pip install --upgrade pip
pip install "apache-airflow==${AIRFLOW_VERSION}" --constraint "${CONSTRAINT_URL}"
```

```bash
# 한 번에 기동 (scheduler + dag-processor + triggerer + api-server, SQLite)
export AIRFLOW_HOME=~/airflow      # 기본값
airflow standalone
```

- 최초 실행 시 `~/airflow/airflow.cfg`와 SQLite DB가 생성되고, **admin 비밀번호가 출력에 표시**됩니다 (SimpleAuthManager 사용).
- UI: http://localhost:8080
- "SimpleAuthManager is active but the deployment shape looks like production" 경고는 로컬에서는 정상입니다.

### 2.3 단일 서버 운영형 (PostgreSQL + LocalExecutor + systemd)

#### (1) 메타데이터 DB 준비 (PostgreSQL)

```sql
CREATE DATABASE airflow_db;
CREATE USER airflow_user WITH PASSWORD '<강력한-비밀번호>';
GRANT ALL PRIVILEGES ON DATABASE airflow_db TO airflow_user;
\c airflow_db
GRANT ALL ON SCHEMA public TO airflow_user;   -- PostgreSQL 15+ 필수
```

#### (2) 전용 계정·가상환경·설치

```bash
sudo useradd -m -s /bin/bash airflow
sudo -iu airflow

export AIRFLOW_HOME=/opt/airflow       # 사전 생성 및 소유권 설정 필요
python3.12 -m venv $AIRFLOW_HOME/venv
source $AIRFLOW_HOME/venv/bin/activate

AIRFLOW_VERSION=3.4.0
PYTHON_VERSION=3.12
CONSTRAINT_URL="https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PYTHON_VERSION}.txt"

# postgres 프로바이더(+psycopg 드라이버 포함) 함께 설치
pip install "apache-airflow[postgres]==${AIRFLOW_VERSION}" --constraint "${CONSTRAINT_URL}"
```

#### (3) 설정 (환경변수 또는 `airflow.cfg`)

```bash
cat >> $AIRFLOW_HOME/airflow.env <<'EOF'
AIRFLOW_HOME=/opt/airflow
AIRFLOW__CORE__EXECUTOR=LocalExecutor
AIRFLOW__CORE__LOAD_EXAMPLES=False
AIRFLOW__DATABASE__SQL_ALCHEMY_CONN=postgresql+psycopg2://airflow_user:<비밀번호>@127.0.0.1:5432/airflow_db
# 아래 두 값은 반드시 직접 생성해서 고정 (다중 컴포넌트가 같은 값을 공유해야 함)
AIRFLOW__CORE__FERNET_KEY=<fernet-key>
AIRFLOW__API_AUTH__JWT_SECRET=<랜덤-문자열>
AIRFLOW__API__BASE_URL=http://<서버주소>:8080
EOF
chmod 600 $AIRFLOW_HOME/airflow.env

# Fernet 키 생성
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
# JWT secret 생성
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

> `psycopg2`/`psycopg`(v3) 둘 다 postgres 프로바이더에 포함됩니다. 연결 문자열 스킴은 `postgresql+psycopg2://` 또는 `postgresql+psycopg://` 를 사용합니다.

#### (4) DB 마이그레이션 및 관리자 계정

```bash
set -a; source $AIRFLOW_HOME/airflow.env; set +a
airflow db migrate
```

기본 SimpleAuthManager는 사용자·비밀번호를 설정으로 관리합니다 (3.3절 참고). FAB 인증(사용자 DB, RBAC, LDAP/OAuth)을 쓰려면:

```bash
pip install "apache-airflow-providers-fab" --constraint "${CONSTRAINT_URL}"   # 또는 apache-airflow[fab]
export AIRFLOW__CORE__AUTH_MANAGER=airflow.providers.fab.auth_manager.fab_auth_manager.FabAuthManager
airflow db migrate
airflow users create --username admin --firstname Admin --lastname User \
  --role Admin --email admin@example.com        # 비밀번호는 프롬프트로 입력
```

#### (5) systemd 서비스 (예: scheduler)

`/etc/systemd/system/airflow-scheduler.service`

```ini
[Unit]
Description=Airflow scheduler
After=network.target postgresql.service

[Service]
User=airflow
Group=airflow
EnvironmentFile=/opt/airflow/airflow.env
ExecStart=/opt/airflow/venv/bin/airflow scheduler
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

같은 형식으로 아래 3개를 더 만듭니다 (`ExecStart`만 다름).

| 서비스 | ExecStart |
|---|---|
| `airflow-dag-processor` | `airflow dag-processor` |
| `airflow-api-server` | `airflow api-server --port 8080` |
| `airflow-triggerer` | `airflow triggerer` |

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now airflow-scheduler airflow-dag-processor airflow-api-server airflow-triggerer
```

### 2.4 다중 노드: CeleryExecutor

```bash
pip install "apache-airflow[postgres,celery]==3.4.0" --constraint "${CONSTRAINT_URL}"
```

```bash
AIRFLOW__CORE__EXECUTOR=CeleryExecutor
AIRFLOW__CELERY__BROKER_URL=redis://:<redis-pw>@<redis-host>:6379/0
AIRFLOW__CELERY__RESULT_BACKEND=db+postgresql://airflow_user:<pw>@<db-host>/airflow_db
```

- 모든 노드(api-server/scheduler/dag-processor/worker)가 **동일한 Fernet 키, JWT secret, Dag 파일(Dag Bundle), 설치 패키지/프로바이더**를 가져야 합니다.
- Worker 노드는 `airflow celery worker`로 기동합니다. Worker는 Execution API(`[core] execution_api_server_url`)로 API Server에 접근해야 합니다.

### 2.5 Docker Compose (학습·PoC용)

공식 문서는 Compose 파일을 "학습/탐색용"으로만 권장하며, 운영은 Helm Chart를 권장합니다.

```bash
mkdir airflow-docker && cd airflow-docker
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/3.4.0/docker-compose.yaml'
mkdir -p ./dags ./logs ./plugins ./config
echo "AIRFLOW_UID=$(id -u)" > .env        # Linux에서 파일 소유권 문제 방지

docker compose up airflow-init            # DB 마이그레이션 + 관리자 생성
docker compose up -d
```

- 포함 서비스: `airflow-apiserver`(8080), `airflow-scheduler`, `airflow-dag-processor`, `airflow-worker`(Celery), `airflow-triggerer`, `postgres`, `redis` (+ 선택 `flower`: `--profile flower`)
- 기본 로그인: **airflow / airflow** (`_AIRFLOW_WWW_USER_USERNAME/PASSWORD`로 변경, FabAuthManager 사용)
- Docker Desktop 메모리 **최소 4GB (권장 8GB)**.
- 추가 패키지(DB 드라이버, nipyapi 등)는 **커스텀 이미지로 빌드**하세요.

```dockerfile
# Dockerfile
FROM apache/airflow:3.4.0
RUN pip install --no-cache-dir \
    apache-airflow-providers-postgres \
    apache-airflow-providers-mysql \
    clickhouse-connect \
    nipyapi
```

```yaml
# docker-compose.yaml 에서 image 줄을 주석 처리하고 build 활성화
# image: ${AIRFLOW_IMAGE_NAME:-apache/airflow:3.4.0}
build: .
```

> 이미지 내 `pip install` 시 **`apache-airflow==3.4.0`을 함께 명시**하거나 constraints를 사용해 Airflow 본체가 의도치 않게 업/다운그레이드되지 않게 하세요.

### 2.6 Kubernetes (Helm)

```bash
helm repo add apache-airflow https://airflow.apache.org
helm repo update
helm upgrade --install airflow apache-airflow/airflow \
  --namespace airflow --create-namespace \
  --set executor=KubernetesExecutor
```

운영 시에는 `values.yaml`로 외부 PostgreSQL, Git bundle, Secret, Ingress, 리소스 한도를 설정합니다.

### 2.7 설치 확인

```bash
airflow version
airflow config list | head
airflow providers list                  # 설치된 프로바이더
airflow db check                        # DB 연결 확인
airflow dags list
airflow dags list-import-errors         # Dag 파싱 에러 확인 (3.x)
```

---

## 3. 구성

### 3.1 설정 방식 우선순위

1. 환경변수 `AIRFLOW__{SECTION}__{KEY}` (가장 우선)
2. `airflow.cfg` (`$AIRFLOW_HOME/airflow.cfg`)
3. 기본값

```bash
airflow config get-value core executor
airflow config list --defaults | less        # 전체 기본값 참조
```

### 3.2 핵심 설정 항목

| 섹션/키 | 설명 | 예시 |
|---|---|---|
| `[core] executor` | Executor 종류 | `LocalExecutor`, `CeleryExecutor` |
| `[core] dags_folder` | 기본 Dag 폴더 (local bundle) | `/opt/airflow/dags` |
| `[core] load_examples` | 예제 Dag 로드 | `False` (운영) |
| `[core] fernet_key` | Connection 비밀번호 등 암호화 키 | 고정 필수 |
| `[core] auth_manager` | 인증 관리자 클래스 | 기본 SimpleAuthManager / FAB |
| `[core] execution_api_server_url` | Worker → API Server 주소 | `http://apiserver:8080/execution/` |
| `[database] sql_alchemy_conn` | 메타DB 연결 | `postgresql+psycopg2://…` |
| `[api] base_url` | 외부 접근 URL | `https://airflow.example.com` |
| `[api_auth] jwt_secret` | JWT 서명 키 (전 컴포넌트 동일) | 랜덤 문자열 |
| `[dag_processor] dag_bundle_config_list` | Dag Bundle 정의(JSON) | 아래 예시 |
| `[scheduler] …` | 스케줄러 튜닝 | |
| `[logging] base_log_folder` / `remote_logging` | 로그 저장 위치/원격 로그 | |
| `[celery] broker_url`, `worker_concurrency` | Celery 설정 | |

### 3.3 인증(Auth Manager)

**SimpleAuthManager (3.x 기본)** — 간단한 사용자 정의용, 운영 환경에서는 비권장:

```bash
# user:role 쉼표 구분. role = viewer / user / op / admin
AIRFLOW__CORE__SIMPLE_AUTH_MANAGER_USERS="admin:admin,ops:op,guest:viewer"
# 비밀번호는 JSON 파일에 저장 (미설정 시 첫 기동 때 생성·출력)
AIRFLOW__CORE__SIMPLE_AUTH_MANAGER_PASSWORDS_FILE=/opt/airflow/simple_auth_passwords.json
```

**FabAuthManager** — 사용자 DB, RBAC, LDAP/OAuth 연동이 필요한 운영 환경:

```bash
pip install apache-airflow-providers-fab
AIRFLOW__CORE__AUTH_MANAGER=airflow.providers.fab.auth_manager.fab_auth_manager.FabAuthManager
```

**JWT 토큰 발급 (REST API v2 / MCP 서버 연동용)**

```bash
curl -s -X POST http://localhost:8080/auth/token \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<비밀번호>"}'
# → {"access_token":"eyJ..."}
```

### 3.4 Dag Bundle (Git 연동 예)

```bash
AIRFLOW__DAG_PROCESSOR__DAG_BUNDLE_CONFIG_LIST='[
  {
    "name": "my_dags",
    "classpath": "airflow.providers.git.bundles.git.GitDagBundle",
    "kwargs": {
      "tracking_ref": "main",
      "subdir": "dags",
      "git_conn_id": "my_git_conn"
    }
  }
]'
```

```bash
pip install apache-airflow-providers-git --constraint "${CONSTRAINT_URL}"
```

> 로컬 폴더를 쓰는 기본 bundle은 별도 설정 없이 `dags_folder`를 사용합니다. Git bundle은 Dag 버전 관리(실행 시점의 Dag 버전 고정)가 가능합니다. 설정 키는 `airflow config list`와 공식 Dag Bundles 문서로 최종 확인하세요.

### 3.5 Connection / Variable 관리

**방법 1: CLI**

```bash
airflow connections add my_pg \
  --conn-type postgres --conn-host db.example.com --conn-port 5432 \
  --conn-login etl_user --conn-password '<pw>' --conn-schema mydb

airflow connections list
airflow connections get my_pg
airflow connections test my_pg          # 연결 테스트 (기본 비활성일 수 있음, 아래 참고)

airflow variables set env prod
airflow variables get env
```

> `connections test`는 보안상 기본 비활성입니다. 개발 환경에서만 `AIRFLOW__CORE__TEST_CONNECTION=Enabled` 로 켜세요.

**방법 2: 환경변수 (URI / JSON)**

```bash
export AIRFLOW_CONN_MY_PG='postgresql://etl_user:pw@db.example.com:5432/mydb'
export AIRFLOW_CONN_MY_CH='{"conn_type":"generic","host":"ch.example.com","port":8123,"login":"default","password":"pw","extra":{"secure":false}}'
export AIRFLOW_VAR_ENV=prod
```

> 비밀번호에 `@ : / %` 등 특수문자가 있으면 URI 인코딩(`urllib.parse.quote`)이 필요합니다. JSON 형식이 안전합니다.

**방법 3: Secrets Backend (운영 권장)** — HashiCorp Vault, AWS Secrets Manager 등에서 Connection/Variable을 조회합니다 (`[secrets] backend=…`).

**방법 4: UI** — Admin → Connections / Variables.

### 3.6 로깅

```bash
AIRFLOW__LOGGING__BASE_LOG_FOLDER=/opt/airflow/logs
# 원격 로그 예 (S3 호환)
# AIRFLOW__LOGGING__REMOTE_LOGGING=True
# AIRFLOW__LOGGING__REMOTE_BASE_LOG_FOLDER=s3://bucket/airflow-logs
```

다중 노드 Celery 환경에서는 Worker 로컬 로그를 API Server가 조회할 수 있도록 **원격 로그** 또는 공유 스토리지를 구성하는 것이 안정적입니다.

### 3.7 운영 보안 체크리스트

- [ ] SQLite·`standalone` 사용 금지, PostgreSQL/MySQL 사용
- [ ] `fernet_key`, `jwt_secret` 고정 및 전 컴포넌트 동일값 공유, 외부 노출 금지
- [ ] FabAuthManager + RBAC (또는 SSO), 기본 계정 비밀번호 변경
- [ ] API Server 앞단 HTTPS 리버스 프록시, 요청 payload 크기 제한
- [ ] `load_examples=False`, `test_connection` 비활성
- [ ] Dag Processor를 Scheduler와 분리 (3.x 기본 구조 유지)
- [ ] Connection/Variable은 Secrets Backend로 관리
- [ ] 메타DB 정기 백업, `airflow db clean`으로 오래된 이력 정리

---

## 4. 사용 예시

### 4.1 기본 Dag (TaskFlow API)

`$AIRFLOW_HOME/dags/hello_etl.py`

```python
from datetime import datetime, timedelta

from airflow.sdk import dag, task


@dag(
    dag_id="hello_etl",
    schedule="0 2 * * *",                 # 매일 02:00
    start_date=datetime(2026, 1, 1),
    catchup=False,
    default_args={"retries": 2, "retry_delay": timedelta(minutes=5)},
    tags=["example", "etl"],
)
def hello_etl():
    @task
    def extract() -> list[dict]:
        return [{"id": 1, "v": 10}, {"id": 2, "v": 20}]

    @task
    def transform(rows: list[dict]) -> int:
        return sum(r["v"] for r in rows)

    @task
    def load(total: int) -> None:
        print(f"total = {total}")

    load(transform(extract()))


hello_etl()
```

> 2.x 스타일(`from airflow import DAG`, `from airflow.decorators import dag, task`)은 3.x에서 deprecated 경고 또는 제거 대상입니다. 3.x에서는 `airflow.sdk`를 사용하세요.

### 4.2 Operator 사용 (BashOperator, 의존성)

```python
from datetime import datetime
from airflow.sdk import DAG
from airflow.providers.standard.operators.bash import BashOperator
from airflow.providers.standard.operators.empty import EmptyOperator

with DAG("bash_example", schedule=None, start_date=datetime(2026, 1, 1), catchup=False):
    start = EmptyOperator(task_id="start")
    hello = BashOperator(task_id="hello", bash_command="echo 'run date: {{ ds }}'")
    done = BashOperator(task_id="done", bash_command="echo finished")

    start >> hello >> done
```

### 4.3 동적 Task 매핑 (Dynamic Task Mapping)

```python
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule=None, start_date=datetime(2026, 1, 1), catchup=False)
def mapped_example():
    @task
    def list_tables() -> list[str]:
        return ["orders", "customers", "items"]

    @task
    def process(table: str):
        print(f"processing {table}")

    process.expand(table=list_tables())     # 테이블 수만큼 병렬 Task 생성

mapped_example()
```

### 4.4 Asset 기반 스케줄링 (데이터 의존)

```python
from datetime import datetime
from airflow.sdk import Asset, dag, task

raw_orders = Asset("s3://lake/raw/orders")

@dag(schedule=None, start_date=datetime(2026, 1, 1), catchup=False)
def producer():
    @task(outlets=[raw_orders])
    def make_orders():
        ...
    make_orders()

@dag(schedule=[raw_orders], start_date=datetime(2026, 1, 1), catchup=False)
def consumer():
    @task
    def use_orders():
        ...
    use_orders()

producer(); consumer()
```

### 4.5 Sensor + Deferrable 개념

```python
from airflow.providers.standard.sensors.filesystem import FileSensor
# 파일이 나타날 때까지 대기 (mode="reschedule"로 Worker 슬롯 점유 최소화)
FileSensor(task_id="wait_file", filepath="/data/in/done.flag", poke_interval=60, mode="reschedule")
```

대기 시간이 긴 외부 이벤트는 Deferrable Operator(Triggerer 사용)를 쓰면 Worker 슬롯을 점유하지 않습니다.

### 4.6 자주 쓰는 CLI

```bash
airflow dags list
airflow dags trigger hello_etl                          # 수동 실행
airflow dags trigger hello_etl --conf '{"date":"2026-12-01"}'
airflow dags pause hello_etl
airflow dags unpause hello_etl
airflow dags test hello_etl 2026-12-01                  # 스케줄러 없이 로컬 테스트
airflow tasks test hello_etl extract 2026-12-01         # 단일 Task 테스트
airflow dags list-runs hello_etl
airflow dags reserialize                                # 재직렬화
airflow db clean --clean-before-timestamp "2026-06-01" --yes   # 오래된 이력 정리
```

### 4.7 REST API v2 호출 (JWT)

```bash
BASE=http://localhost:8080
TOKEN=$(curl -s -X POST $BASE/auth/token -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<pw>"}' | python3 -c 'import sys,json;print(json.load(sys.stdin)["access_token"])')

curl -s -H "Authorization: Bearer $TOKEN" $BASE/api/v2/dags | head -c 600
curl -s -H "Authorization: Bearer $TOKEN" $BASE/api/v2/monitor/health
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  $BASE/api/v2/dags/hello_etl/dagRuns -d '{"logical_date": null}'
```

> 엔드포인트 스키마는 `http://<host>:8080/docs` (Swagger/OpenAPI)에서 실제 버전 기준으로 확인하세요.

---

## 5. Python 전용 DB 커넥터 설치·구성

Airflow에서 DB에 접속하는 방법은 두 가지입니다.

1. **Provider 패키지 + Connection + Hook/Operator** (권장) — 접속정보를 Connection으로 중앙 관리, 재시도/로깅/Secrets Backend 활용
2. **Task 안에서 Python 드라이버를 직접 사용** — 프로바이더가 없거나 세밀한 제어가 필요할 때

### 5.1 설치 원칙

```bash
# 이미 설치된 Airflow 버전을 고정하고 constraints로 프로바이더 추가
AIRFLOW_VERSION=3.4.0
PYTHON_VERSION="$(python -c 'import sys; print(f"{sys.version_info.major}.{sys.version_info.minor}")')"
CONSTRAINT_URL="https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PYTHON_VERSION}.txt"

pip install "apache-airflow==${AIRFLOW_VERSION}" \
  apache-airflow-providers-postgres \
  --constraint "${CONSTRAINT_URL}"
```

- 프로바이더 설치 후 **Scheduler / Dag Processor / API Server / Worker / Triggerer를 모두 재시작**해야 새 Connection 타입이 UI에 나타납니다.
- **모든 Worker 노드에 동일 패키지**를 설치해야 합니다 (Celery 다중 노드).
- 환경 분리가 필요하면 `PythonVirtualenvOperator`, `ExternalPythonOperator`, `@task.virtualenv`를 사용하세요.

### 5.2 DB별 Provider / 드라이버 매트릭스

| DB | Provider 패키지 | 내부/필요 드라이버 | Connection Type |
|---|---|---|---|
| PostgreSQL / EDB | `apache-airflow-providers-postgres` | `psycopg`(v3) + `psycopg2-binary` 포함 | `postgres` |
| MySQL | `apache-airflow-providers-mysql` | `mysqlclient`(macOS 제외) / `mysql-connector-python` / `pymysql` | `mysql` |
| Oracle | `apache-airflow-providers-oracle` | `oracledb` (Thin 모드는 Oracle Client 불필요) | `oracle` |
| SQL Server | `apache-airflow-providers-microsoft-mssql` | `pymssql` | `mssql` |
| ODBC 범용 | `apache-airflow-providers-odbc` | `pyodbc` + 시스템 ODBC 드라이버 | `odbc` |
| JDBC 범용 | `apache-airflow-providers-jdbc` | `jaydebeapi` + Java/JDBC jar | `jdbc` |
| MongoDB | `apache-airflow-providers-mongo` | `pymongo` | `mongo` |
| Redis | `apache-airflow-providers-redis` | `redis` | `redis` |
| Snowflake | `apache-airflow-providers-snowflake` | `snowflake-connector-python` | `snowflake` |
| Trino / Presto | `apache-airflow-providers-trino` / `-presto` | `trino` | `trino` |
| Elasticsearch | `apache-airflow-providers-elasticsearch` | `elasticsearch` | `elasticsearch` |
| Teradata / Vertica | `apache-airflow-providers-teradata` / `-vertica` | 각 드라이버 | |
| HTTP/REST | `apache-airflow-providers-http` | `requests` | `http` |
| SSH/SFTP | `apache-airflow-providers-ssh` / `-sftp` | `paramiko` | `ssh` / `sftp` |
| **ClickHouse** | (커뮤니티) `airflow-clickhouse-plugin` | `clickhouse-driver` | 전용 타입 없음 — SQLite 등 임의 SQL 타입 사용 (아래 5.5) |
| 범용 SQL 공통 | `apache-airflow-providers-common-sql` | — | `SQLExecuteQueryOperator` 기반 |

한 번에 설치 예:

```bash
pip install "apache-airflow==${AIRFLOW_VERSION}" \
  apache-airflow-providers-postgres \
  apache-airflow-providers-mysql \
  apache-airflow-providers-oracle \
  apache-airflow-providers-microsoft-mssql \
  apache-airflow-providers-mongo \
  apache-airflow-providers-common-sql \
  --constraint "${CONSTRAINT_URL}"
```

> 시스템 라이브러리가 필요한 경우: `mysqlclient`는 `libmysqlclient-dev`/`default-libmysqlclient-dev` + `pkg-config`, `pyodbc`는 `unixodbc-dev` 및 벤더 ODBC 드라이버(Microsoft ODBC Driver 등), `jaydebeapi`는 JRE와 JDBC jar가 필요합니다.

### 5.3 Provider 기반 사용 예

**Connection 등록 (Postgres 예)**

```bash
airflow connections add pg_dw --conn-type postgres \
  --conn-host db.example.com --conn-port 5432 \
  --conn-login etl --conn-password '<pw>' --conn-schema dw
```

**SQL 실행: `SQLExecuteQueryOperator` (common-sql, DB 공통)**

```python
from datetime import datetime
from airflow.sdk import DAG
from airflow.providers.common.sql.operators.sql import SQLExecuteQueryOperator

with DAG("sql_example", schedule="@daily", start_date=datetime(2026, 1, 1), catchup=False):
    create = SQLExecuteQueryOperator(
        task_id="create_table",
        conn_id="pg_dw",
        sql="""
            CREATE TABLE IF NOT EXISTS daily_sales(
                d date PRIMARY KEY, amount numeric
            );
        """,
    )
    load = SQLExecuteQueryOperator(
        task_id="upsert",
        conn_id="pg_dw",
        sql="""
            INSERT INTO daily_sales(d, amount)
            SELECT '{{ ds }}'::date, sum(price) FROM orders WHERE order_date = '{{ ds }}'
            ON CONFLICT (d) DO UPDATE SET amount = EXCLUDED.amount;
        """,
    )
    create >> load
```

> MySQL, Oracle, MSSQL 등도 `conn_id`만 바꾸면 같은 Operator로 실행됩니다 (SQL 문법은 해당 DB 기준).

**Hook으로 조회 후 Python 처리**

```python
from airflow.sdk import task
from airflow.providers.postgres.hooks.postgres import PostgresHook

@task
def report():
    hook = PostgresHook(postgres_conn_id="pg_dw")
    rows = hook.get_records("SELECT d, amount FROM daily_sales ORDER BY d DESC LIMIT 7")
    df = hook.get_df("SELECT * FROM daily_sales")     # pandas 필요: provider[pandas] 설치
    return [(str(d), float(a)) for d, a in rows]
```

**MySQL / Oracle / MSSQL / MongoDB Hook**

```python
from airflow.providers.mysql.hooks.mysql import MySqlHook
from airflow.providers.oracle.hooks.oracle import OracleHook
from airflow.providers.microsoft.mssql.hooks.mssql import MsSqlHook
from airflow.providers.mongo.hooks.mongo import MongoHook

MySqlHook(mysql_conn_id="my_mysql").get_records("SELECT 1")
OracleHook(oracle_conn_id="my_ora").get_records("SELECT 1 FROM dual")
MsSqlHook(mssql_conn_id="my_mssql").get_records("SELECT 1")
coll = MongoHook(mongo_conn_id="my_mongo").get_collection("orders", mongo_db="shop")
```

### 5.4 Task 안에서 Python 드라이버 직접 사용

Connection에서 정보를 받아 순수 드라이버로 접속하는 패턴입니다 (Task SDK 사용).

```python
from airflow.sdk import task, Connection

@task
def psycopg_direct():
    import psycopg                                     # psycopg v3
    c = Connection.get("pg_dw")
    with psycopg.connect(
        host=c.host, port=c.port or 5432, dbname=c.schema,
        user=c.login, password=c.password,
    ) as conn, conn.cursor() as cur:
        cur.execute("SELECT version()")
        return cur.fetchone()[0]
```

```python
@task
def pymysql_direct():
    import pymysql
    from airflow.sdk import Connection
    c = Connection.get("my_mysql")
    with pymysql.connect(host=c.host, port=c.port or 3306, user=c.login,
                         password=c.password, database=c.schema) as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT NOW()")
            return str(cur.fetchone()[0])
```

> 2.x 코드에서 쓰던 `BaseHook.get_connection("id")`는 3.x에서도 동작하지만, Task 안에서는 SDK의 `Connection.get()` 사용을 권장합니다. 접속 라이브러리별 psycopg2 vs psycopg3 차이는 별도 문서(`psycopg2-vs-psycopg3.md`)를 참고하세요.

### 5.5 ClickHouse 연동 (2가지 방식)

**방식 A. 커뮤니티 플러그인 `airflow-clickhouse-plugin`** (Airflow ≥ 2.3, 플러그인 1.9.0은 Airflow `<3.5.0`, Python ~3.11)

```bash
pip install "apache-airflow==${AIRFLOW_VERSION}" "airflow-clickhouse-plugin[common.sql]" \
  --constraint "${CONSTRAINT_URL}"
```

```bash
# 플러그인 README: 전용 ClickHouse Connection Type이 없으므로 SQLite 등 아무 SQL 타입을 선택
# 기본 conn_id는 clickhouse_default, 플러그인은 clickhouse-driver(Native 프로토콜 9000/9440)를 사용
# 보안 접속이면 --conn-extra '{"secure": true}' (extra는 clickhouse_driver.Client로 그대로 전달)
airflow connections add clickhouse_default --conn-type sqlite \
  --conn-host ch.example.com --conn-port 9000 \
  --conn-login default --conn-password '<pw>' --conn-schema default
```

```python
from airflow_clickhouse_plugin.operators.clickhouse import ClickHouseOperator
from airflow_clickhouse_plugin.hooks.clickhouse import ClickHouseHook

ClickHouseOperator(
    task_id="ch_insert",
    clickhouse_conn_id="clickhouse_default",
    sql="INSERT INTO dw.daily_sales SELECT today(), sum(price) FROM dw.orders",
)

rows = ClickHouseHook(clickhouse_conn_id="clickhouse_default").execute("SELECT count() FROM dw.orders")
```

**방식 B. 공식 Python 클라이언트 `clickhouse-connect` (HTTP/HTTPS 8123/8443)** — 플러그인 없이 `@task`에서 직접 사용. 권장 (Airflow 버전 종속이 없음)

```bash
pip install clickhouse-connect
```

```python
from airflow.sdk import task, Connection

@task
def ch_query():
    import clickhouse_connect
    c = Connection.get("ch_http")                       # generic 타입, host/port/login/password
    client = clickhouse_connect.get_client(
        host=c.host, port=c.port or 8123,
        username=c.login, password=c.password,
        secure=bool((c.extra_dejson or {}).get("secure", False)),
    )
    return client.query("SELECT count() FROM dw.orders").result_rows[0][0]
```

> 두 방식 모두 Worker 노드에 패키지가 설치되어 있어야 합니다. 플러그인은 Airflow 3.x 지원 범위를 릴리스 표에서 확인한 뒤 도입하세요.

### 5.6 DB 접속 테스트용 Dag (연결 점검)

```python
from datetime import datetime
from airflow.sdk import dag, task

@dag(schedule=None, start_date=datetime(2026, 1, 1), catchup=False, tags=["healthcheck"])
def db_healthcheck():
    @task
    def pg():
        from airflow.providers.postgres.hooks.postgres import PostgresHook
        return PostgresHook(postgres_conn_id="pg_dw").get_first("SELECT 1")[0]

    @task
    def mysql():
        from airflow.providers.mysql.hooks.mysql import MySqlHook
        return MySqlHook(mysql_conn_id="my_mysql").get_first("SELECT 1")[0]

    pg(); mysql()

db_healthcheck()
```

---

## 6. NiFi 제어: nipyapi

`nipyapi`(NiPyAPI)는 Apache NiFi / NiFi Registry용 Python SDK입니다. 캔버스·프로세서·Process Group 제어, 파라미터, 버전 관리, 템플릿/플로우 import·export, CI/CD 배포 명령을 제공합니다.

### 6.1 설치

```bash
# 기본 SDK
pip install nipyapi

# CLI(셸 스크립트·CI/CD) 포함
pip install "nipyapi[cli]"
```

- 요구사항: Python ≥ 3.11. 핵심 의존성은 `requests`, `urllib3`, `PyYAML` 등입니다.
- Airflow에 설치할 때는 **Airflow 본체를 고정**해 의존성 충돌(특히 `urllib3`, `certifi`, `requests`)을 방지하세요.

```bash
pip install "apache-airflow==${AIRFLOW_VERSION}" nipyapi --constraint "${CONSTRAINT_URL}"
```

> constraints 파일과 nipyapi의 최신 의존성 요구(`urllib3>=2.8`, `certifi>=2026.10`, `requests>=2.33` 등) 버전이 충돌하면 설치가 실패할 수 있습니다. 이 경우 (1) nipyapi를 별도 가상환경에 설치하고 `@task.virtualenv`/`ExternalPythonOperator`로 호출하거나, (2) 이전 nipyapi 버전을 선택하세요.

### 6.2 접속 구성

**방법 A. 프로파일 파일 (권장)** `~/.nipyapi/profiles.yml`

```yaml
my-nifi:
  nifi_url: https://nifi.example.com:8443/nifi-api
  registry_url: http://registry.example.com:18080/nifi-registry-api
  nifi_user: nifi_admin
  nifi_pass: <password>
  nifi_verify_ssl: true        # 자체 서명 인증서면 CA 번들 지정 또는 테스트 한정 false
```

```python
import nipyapi

nipyapi.config.default_profiles_file = "~/.nipyapi/profiles.yml"
nipyapi.profiles.switch("my-nifi")

print(nipyapi.system.get_nifi_version_info())
```

**방법 B. 코드로 직접 설정**

```python
import nipyapi
from nipyapi import config, utils

config.nifi_config.host = "https://nifi.example.com:8443/nifi-api"
config.registry_config.host = "http://registry.example.com:18080/nifi-registry-api"
utils.set_endpoint(config.nifi_config.host, ssl=True, login=True,
                   username="nifi_admin", password="<password>")
```

> 인증 방식: Basic(단일 사용자/LDAP), mTLS, OIDC/OAuth2 지원. NiFi 2.x/1.x 모두 `nifi-api` 경로 기준으로 접속합니다.

### 6.3 주요 기능 사용 예

```python
import nipyapi

# 캔버스 조회
root_pg_id = nipyapi.canvas.get_root_pg_id()
all_pgs = nipyapi.canvas.list_all_process_groups()
pg = nipyapi.canvas.get_process_group("ingest_orders", identifier_type="name")

# Process Group 스케줄링 (시작/중지)
nipyapi.canvas.schedule_process_group(pg.id, scheduled=True)     # RUNNING
nipyapi.canvas.schedule_process_group(pg.id, scheduled=False)    # STOPPED

# 상태 확인
status = nipyapi.canvas.get_process_group_status(pg.id, detail="names")

# 프로세서 목록
procs = nipyapi.canvas.list_all_processors(pg.id)
for p in procs:
    print(p.component.name, p.status.run_status)

# 큐/커넥션 비우기, 중지 후 정리
nipyapi.canvas.purge_process_group(pg, stop=True)
```

> 함수 시그니처는 nipyapi 버전에 따라 달라질 수 있으므로 `help(nipyapi.canvas.schedule_process_group)` 또는 공식 문서(https://nipyapi.readthedocs.io)로 확인하세요.

### 6.4 CLI 사용

```bash
nipyapi --help
nipyapi system get_nifi_version_info
nipyapi canvas list_all_process_groups
```

환경변수로 접속 정보를 주입할 수도 있습니다 (CI/CD에 적합, 구체 변수명은 공식 문서의 profiles/environment 절 참고).

### 6.5 Airflow에서 NiFi 호출: Dag 예시

NiFi를 Airflow가 "트리거 → 완료 대기 → 후속 작업"으로 오케스트레이션하는 패턴입니다. 접속 정보는 Airflow Connection(`generic` 타입)에 저장합니다.

```bash
airflow connections add nifi_prod --conn-type generic \
  --conn-host https://nifi.example.com:8443/nifi-api \
  --conn-login nifi_admin --conn-password '<pw>' \
  --conn-extra '{"verify_ssl": true}'
```

```python
from datetime import datetime, timedelta
from airflow.sdk import dag, task, Connection


def _connect_nifi():
    import nipyapi
    from nipyapi import config, utils
    c = Connection.get("nifi_prod")
    config.nifi_config.host = c.host
    utils.set_endpoint(c.host, ssl=True, login=True, username=c.login, password=c.password)
    return nipyapi


@dag(schedule="0 1 * * *", start_date=datetime(2026, 1, 1), catchup=False,
     default_args={"retries": 1, "retry_delay": timedelta(minutes=3)}, tags=["nifi"])
def nifi_orchestration():

    @task
    def start_flow(pg_name: str) -> str:
        nipyapi = _connect_nifi()
        pg = nipyapi.canvas.get_process_group(pg_name, identifier_type="name")
        nipyapi.canvas.schedule_process_group(pg.id, scheduled=True)
        return pg.id

    @task
    def wait_until_drained(pg_id: str, timeout_sec: int = 1800):
        import time
        nipyapi = _connect_nifi()
        deadline = time.time() + timeout_sec
        while time.time() < deadline:
            st = nipyapi.canvas.get_process_group_status(pg_id, detail="all")
            queued = st.process_group_status.aggregate_snapshot.flow_files_queued
            if queued == 0:
                return
            time.sleep(15)
        raise TimeoutError("NiFi queue did not drain in time")

    @task
    def stop_flow(pg_id: str):
        nipyapi = _connect_nifi()
        nipyapi.canvas.schedule_process_group(pg_id, scheduled=False)

    pg_id = start_flow("ingest_orders")
    wait_until_drained(pg_id) >> stop_flow(pg_id)

nifi_orchestration()
```

> 위는 패턴 예시입니다. 상태 필드명 등은 NiFi/nipyapi 버전에 따라 다를 수 있어 실제 환경에서 반환 객체를 확인한 뒤 조정하세요. 장시간 대기는 Worker 점유를 줄이기 위해 Sensor(`@task.sensor`, `mode="reschedule"`)로 분리하는 것을 권장합니다.

---

## 7. Airflow MCP 서버 (mcp-server-apache-airflow)

- 저장소: https://github.com/yangkyeongmo/mcp-server-apache-airflow
- PyPI: `mcp-server-apache-airflow` (0.2.11), 라이선스 MIT
- 역할: Airflow REST API를 **MCP(Model Context Protocol) 도구**로 노출하여, Claude Desktop/Claude Code 등 MCP 클라이언트가 자연어로 Dag 조회·실행·로그 확인 등을 수행하게 합니다.
- 제공 도구: DAG 관리, DAG Run, Task Instance(+로그), Variables, Connections, Pools, XCom, Datasets, Monitoring(health), Config, Plugins, Providers, Event Logs, Import Errors, Version 등 (README의 기능 표 참고)

### 7.1 버전 호환성 전략 (중요)

| 구분 | 내용 |
|---|---|
| 의존성 | `apache-airflow-client>=2.7.0,<3` → `/api/v1` 호출 |
| Airflow 2.x (2.10.x) | CI에서 계약·통합 테스트 통과 (정식 검증 대상) |
| Airflow 3.x | `/api/v1` 제거로 오류 발생 가능 (`"/api/v1 has been removed in Airflow 3…"` 이슈 #31). Airflow 3 호환 PR(#53 `/v2/` 지원, #60·#88 로그 처리)은 **미병합(open)**. CI의 3.4.0 통합 테스트는 allowed-failure |

**선택지**

1. **MCP 연동 대상 Airflow를 2.10.x로 운영** (가장 안정적). 아래 7.7절에 2.10.5용 Compose 예시.
2. **Airflow 3.x를 유지**하고 MCP는 읽기 전용 위주로 시험 — `AIRFLOW_API_VERSION=v2` 설정이 가능하나, 클라이언트 라이브러리가 2.x용이라 일부 도구(특히 로그 조회, 모델 스키마 차이)가 실패할 수 있음. 반드시 사전 검증하세요.
3. 업스트림 PR 병합 이후 버전 사용, 또는 Airflow 3 REST API v2를 직접 호출하는 자체 MCP/스크립트 작성.

> 도입 전 `https://github.com/yangkyeongmo/mcp-server-apache-airflow/issues` 에서 Airflow 3 지원 현황을 먼저 확인하세요.

### 7.2 사전 준비

- Python ≥ 3.10, [`uv`](https://docs.astral.sh/uv/) (`uvx` 사용)
- 접근 가능한 Airflow REST API 엔드포인트 + 인증 정보
  - **Airflow 2.x**: Basic 인증 (`AIRFLOW__API__AUTH_BACKENDS=airflow.api.auth.backend.basic_auth,airflow.api.auth.backend.session` 필요)
  - **Airflow 3.x**: JWT (`POST /auth/token`)

```bash
# uv 설치 (macOS)
brew install uv
# 또는
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 7.3 환경변수

| 변수 | 기본값 | 설명 |
|---|---|---|
| `AIRFLOW_HOST` | `http://localhost:8080` | Airflow 주소 (경로 부분은 제거됨) |
| `AIRFLOW_API_VERSION` | `v1` | API 버전 (`v1`/`v2`) |
| `AIRFLOW_USERNAME` / `AIRFLOW_PASSWORD` | — | Basic 인증 |
| `AIRFLOW_JWT_TOKEN` | — | JWT 인증 (**Basic과 동시 지정 시 JWT 우선**) |
| `READ_ONLY` | `false` | `true`면 GET 계열 도구만 노출 (CRUD·트리거 제외) |

### 7.4 설치·실행 방법

**방법 A. `uvx`로 즉시 실행 (권장, 설치 불필요)**

```bash
export AIRFLOW_HOST=http://localhost:8080
export AIRFLOW_USERNAME=admin
export AIRFLOW_PASSWORD='<pw>'
uvx mcp-server-apache-airflow                 # stdio 모드
```

**방법 B. pip 설치**

```bash
python3 -m venv ~/venvs/airflow-mcp && source ~/venvs/airflow-mcp/bin/activate
pip install mcp-server-apache-airflow
mcp-server-apache-airflow --help
```

**방법 C. 소스 clone (개발/커스터마이징)**

```bash
git clone https://github.com/yangkyeongmo/mcp-server-apache-airflow.git
cd mcp-server-apache-airflow
uv sync --dev
uv run mcp-server-apache-airflow --read-only
```

**방법 D. Smithery**

```bash
npx -y @smithery/cli install @yangkyeongmo/mcp-server-apache-airflow --client claude
```

### 7.5 CLI 옵션

| 옵션 | 설명 |
|---|---|
| `--transport [stdio\|sse\|http]` | 전송 방식 (기본 `stdio`, SSE는 향후 deprecated 예정) |
| `--mcp-host` | SSE/HTTP 모드 바인드 주소 (기본 `0.0.0.0`) |
| `--mcp-port` | SSE/HTTP 모드 포트 (기본 `8000`) |
| `--apis <group>` (반복 가능) | 노출할 API 그룹 선택. 기본 전체 |
| `--read-only` | 읽기 전용 도구만 노출 |

`--apis` 허용 값: `config`, `connections`, `dag`, `dagrun`, `dagstats`, `dataset`, `eventlog`, `importerror`, `monitoring`, `plugin`, `pool`, `provider`, `taskinstance`, `variable`, `xcom`

```bash
# Dag/DagRun 조회·실행 도구만, 읽기 전용
uvx mcp-server-apache-airflow --read-only --apis dag --apis dagrun --apis taskinstance

# 원격 접속용 HTTP 모드
uvx mcp-server-apache-airflow --transport http --mcp-host 127.0.0.1 --mcp-port 8000
```

> HTTP/SSE 모드는 인증이 없는 MCP 엔드포인트를 노출합니다. 반드시 `127.0.0.1` 바인드 또는 사내망·리버스 프록시(인증) 뒤에서 사용하세요. 기본값 `0.0.0.0`을 그대로 쓰지 마세요.

### 7.6 MCP 클라이언트 설정

**① Claude Desktop** — `claude_desktop_config.json`
(macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`)

Basic 인증 + 읽기 전용(권장 시작점):

```json
{
  "mcpServers": {
    "mcp-server-apache-airflow": {
      "command": "uvx",
      "args": ["mcp-server-apache-airflow"],
      "env": {
        "AIRFLOW_HOST": "https://your-airflow-host",
        "AIRFLOW_USERNAME": "your-username",
        "AIRFLOW_PASSWORD": "your-password",
        "READ_ONLY": "true"
      }
    }
  }
}
```

JWT 인증:

```json
{
  "mcpServers": {
    "mcp-server-apache-airflow": {
      "command": "uvx",
      "args": ["mcp-server-apache-airflow", "--read-only"],
      "env": {
        "AIRFLOW_HOST": "https://your-airflow-host",
        "AIRFLOW_JWT_TOKEN": "your-jwt-token"
      }
    }
  }
}
```

소스 clone 사용 시:

```json
{
  "mcpServers": {
    "mcp-server-apache-airflow": {
      "command": "uv",
      "args": ["--directory", "/path/to/mcp-server-apache-airflow", "run", "mcp-server-apache-airflow"],
      "env": {
        "AIRFLOW_HOST": "https://your-airflow-host",
        "AIRFLOW_USERNAME": "your-username",
        "AIRFLOW_PASSWORD": "your-password"
      }
    }
  }
}
```

설정 후 Claude Desktop을 **완전히 재시작**하면 도구 목록에 나타납니다.

**② Claude Code (CLI)**

```bash
claude mcp add airflow \
  --env AIRFLOW_HOST=http://localhost:8080 \
  --env AIRFLOW_USERNAME=admin \
  --env AIRFLOW_PASSWORD='<pw>' \
  --env READ_ONLY=true \
  -- uvx mcp-server-apache-airflow

claude mcp list
```

프로젝트 공유용 `.mcp.json` (비밀번호는 환경변수 확장으로 분리):

```json
{
  "mcpServers": {
    "airflow": {
      "command": "uvx",
      "args": ["mcp-server-apache-airflow", "--read-only"],
      "env": {
        "AIRFLOW_HOST": "${AIRFLOW_HOST}",
        "AIRFLOW_USERNAME": "${AIRFLOW_USERNAME}",
        "AIRFLOW_PASSWORD": "${AIRFLOW_PASSWORD}"
      }
    }
  }
}
```

**③ 원격 HTTP 모드 사용 시 (클라이언트가 URL 지원하는 경우)**

```bash
claude mcp add --transport http airflow http://127.0.0.1:8000/mcp
```

> HTTP 경로는 서버 버전(fastmcp)에 따라 다를 수 있으니 기동 로그의 URL을 확인하세요.

### 7.7 테스트용 Airflow 2.10.5 환경 (MCP 검증용)

Airflow 2.x 공식 Compose 파일로 MCP 서버를 안정적으로 검증할 수 있습니다.

```bash
mkdir airflow-2105 && cd airflow-2105
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/2.10.5/docker-compose.yaml'
mkdir -p dags logs plugins config && echo "AIRFLOW_UID=$(id -u)" > .env
docker compose up airflow-init && docker compose up -d
# 2.10.x Compose 기본값: Basic 인증 backend 활성, 계정 airflow / airflow, 포트 8080
```

```bash
# 연결 확인 (v1 API)
curl -s -u airflow:airflow http://localhost:8080/api/v1/health
```

그 후 7.6절 설정에서 `AIRFLOW_HOST=http://localhost:8080`, `AIRFLOW_USERNAME=airflow`, `AIRFLOW_PASSWORD=airflow`를 사용합니다.

### 7.8 동작 확인 및 사용 프롬프트 예시

MCP 클라이언트에서 아래와 같이 요청합니다.

- "Airflow의 모든 Dag 목록과 일시정지 여부를 보여줘"
- "`hello_etl` Dag의 최근 5개 실행 상태를 알려줘"
- "`hello_etl`의 가장 최근 실패한 Task 로그를 보여줘"
- "Import Error가 있는 Dag 파일이 있는지 확인해줘"
- "Airflow health 상태와 버전을 알려줘"
- (쓰기 모드) "`hello_etl`을 `{"date":"2026-12-01"}` conf로 실행해줘"

### 7.9 보안 권고

- **처음에는 `READ_ONLY=true`** 로 시작하고, 필요한 경우에만 쓰기 권한을 허용하세요. 쓰기 모드는 Dag 삭제, Variable/Connection 변경, Dag Run 트리거가 가능합니다.
- `--apis`로 필요한 그룹만 노출하세요 (예: `connections`, `variable` 그룹은 민감정보 접근 가능).
- **전용 최소권한 계정**(예: Viewer/Op 역할)을 만들어 사용하세요. Admin 계정 사용 금지.
- 비밀번호/JWT를 설정 파일에 평문으로 두지 말고 환경변수·키체인·시크릿 매니저를 사용하세요. JWT는 만료되므로 장기 운영에는 Basic(2.x) 또는 토큰 갱신 방식이 필요합니다.
- HTTP/SSE 모드는 로컬 바인드 또는 인증 프록시 뒤에서만 사용하세요.
- MCP 도구 출력(로그, 설정)은 LLM 컨텍스트로 전달됩니다. 로그에 포함된 비밀정보·개인정보 노출에 유의하세요.

---

## 8. 종합 예시: Airflow ↔ NiFi ↔ DB 파이프라인

```
[Airflow Dag: daily_ingest]
   ├─ ① NiFi Process Group 시작 (nipyapi)       ← 외부 파일/API 수집
   ├─ ② NiFi 큐 소진 대기 (Sensor/reschedule)
   ├─ ③ NiFi 정지
   ├─ ④ 적재 검증 (PostgresHook / clickhouse-connect 로 row count)
   ├─ ⑤ 집계 SQL (SQLExecuteQueryOperator)
   └─ ⑥ 실패 시 알림 (on_failure_callback)
        ▲
   MCP 서버(read-only) → Claude에서 "오늘 daily_ingest 실행 결과와 실패 로그 알려줘"
```

```python
from datetime import datetime, timedelta
from airflow.sdk import dag, task
from airflow.providers.common.sql.operators.sql import SQLExecuteQueryOperator


@dag(schedule="0 1 * * *", start_date=datetime(2026, 1, 1), catchup=False,
     default_args={"retries": 1, "retry_delay": timedelta(minutes=5)}, tags=["pipeline"])
def daily_ingest():

    @task
    def run_nifi() -> str:
        ...  # 6.5절의 start_flow + wait_until_drained + stop_flow 로직

    @task
    def verify_rows(pg_id: str):
        from airflow.providers.postgres.hooks.postgres import PostgresHook
        n = PostgresHook(postgres_conn_id="pg_dw").get_first(
            "SELECT count(*) FROM stg_orders WHERE load_date = current_date")[0]
        if n == 0:
            raise ValueError("no rows loaded")

    aggregate = SQLExecuteQueryOperator(
        task_id="aggregate", conn_id="pg_dw",
        sql="INSERT INTO daily_sales SELECT current_date, sum(price) FROM stg_orders WHERE load_date = current_date",
    )

    verify_rows(run_nifi()) >> aggregate

daily_ingest()
```

---

## 9. 트러블슈팅 체크리스트

| 증상 | 확인/조치 |
|---|---|
| 설치 시 constraints URL 404 | 해당 Airflow 버전이 지원하지 않는 Python 버전 (3.11~3.14 사용) |
| Dag가 UI에 안 보임 | `airflow dags list-import-errors`, Dag Processor 실행 여부, Dag Bundle/`dags_folder` 경로, `airflow dags reserialize` |
| Task가 `queued`에서 멈춤 | Scheduler/Executor 상태, Worker 기동 여부, Pool 슬롯, `parallelism` 설정 |
| Worker가 Execution API 접속 실패 | `[core] execution_api_server_url`, `jwt_secret` 노드 간 동일 여부, 방화벽 |
| Connection 타입이 목록에 없음 | Provider 설치 후 **모든 컴포넌트 재시작** |
| `psycopg2` 빌드 실패 | `psycopg2-binary`/`psycopg[binary]` 사용 (프로바이더에 포함됨), 또는 `libpq-dev` 설치 |
| `mysqlclient` 빌드 실패 | `default-libmysqlclient-dev`, `pkg-config`, `build-essential` 설치 |
| Fernet 오류 (`InvalidToken`) | `fernet_key`가 노드마다 다름/변경됨 → 동일 키 사용 |
| MCP에서 `/api/v1 has been removed` | Airflow 3.x 대상 → 7.1절 호환성 전략 적용 |
| MCP 401/403 | 계정 권한/인증 방식(Basic backend 활성화 여부, JWT 만료) 확인 |
| MCP 로그 조회 실패(Airflow 3) | 알려진 이슈(#50, #60, #88). Airflow 2.10.x 사용 또는 업스트림 패치 대기 |
| nipyapi SSL 오류 | `nifi_verify_ssl`/CA 번들 설정, NiFi 인증서 SAN 확인 |
| nipyapi 설치 시 의존성 충돌 | 별도 venv + `@task.virtualenv`/`ExternalPythonOperator` 사용 |

---

## 10. 참고 링크

- Airflow 공식 문서: https://airflow.apache.org/docs/apache-airflow/stable/
  - Quick Start / Installation from PyPI / Architecture Overview / Docker Compose / Dag Bundles
- Airflow Providers 목록: https://airflow.apache.org/docs/#providers-packages-docs-apache-airflow-providers-index-html
- Airflow constraints: https://github.com/apache/airflow (브랜치 `constraints-<버전>`)
- Airflow 3 업그레이드 가이드: 공식 문서 "Upgrading to Airflow 3"
- nipyapi: https://github.com/Chaffelson/nipyapi / https://nipyapi.readthedocs.io
- airflow-clickhouse-plugin: https://github.com/whisklabs/airflow-clickhouse-plugin
- clickhouse-connect: https://github.com/ClickHouse/clickhouse-connect
- mcp-server-apache-airflow: https://github.com/yangkyeongmo/mcp-server-apache-airflow
- Model Context Protocol: https://modelcontextprotocol.io

---

*작성 기준: 2026-12-05. 버전·설정 키·API는 변경될 수 있으므로 실제 적용 전 해당 버전의 공식 문서와 `airflow config list`, Swagger(`/docs`) 로 재확인하세요. 본 문서의 Dag/nipyapi 코드는 패턴 예시이며 실환경에서 반환 객체·필드명을 검증해야 합니다.*
