# Open WebUI 설치 및 최신 버전 업그레이드 가이드 (uv + EDB EPAS/PostgreSQL + systemd)

Open WebUI를 **uv(uvx)** 로 설치하고, 백엔드 DB로 **PostgreSQL(EDB EPAS, pgvector)** 를 사용하며, **systemd 서비스**로 운영하는 구성을 설명합니다. 마지막 장에서는 같은 구성에서 **최신 버전으로 업그레이드하는 방법**과 롤백 방법을 다룹니다.

> 참고 원본: [edb-korea/OSS_Tech_Tip – OpenWebUI_Setup.md](https://github.com/edb-korea/OSS_Tech_Tip/blob/main/OpenWebUI_Setup.md)

---

## 0. 구성 요약

| 항목 | 값 (예시) |
|---|---|
| OS / 사용자 | RHEL 계열 / `ec2-user` |
| 설치 방식 | `uvx` (Python 3.11 고정) |
| DB | PostgreSQL(EPAS) `localhost:5444`, DB `openwebui`, 사용자 `openwebui` |
| 벡터 DB | pgvector (`VECTOR_DB=pgvector`) |
| 데이터 디렉터리 | `/home/ec2-user/OpenWebUI/.open-webui` |
| LLM 백엔드 | Ollama `http://localhost:11434` |
| 서비스 포트 | `8080` |

> **보안 주의**: 이 문서의 비밀번호와 `WEBUI_SECRET_KEY` 값은 모두 **예시(placeholder)** 입니다. 실제 값은 직접 생성해서 사용하고, 문서·저장소에 올리지 마세요.

---

## 1. PostgreSQL(EPAS) 준비

### 1-1. 사용자 / DB 생성

```bash
psql -p 5444 -U enterprisedb
```

```sql
CREATE USER openwebui WITH PASSWORD '<강력한_비밀번호>';
CREATE DATABASE openwebui OWNER openwebui;
GRANT ALL PRIVILEGES ON DATABASE openwebui TO openwebui;
```

### 1-2. pgvector 확장 및 datestyle 설정

```bash
psql -d openwebui -p 5444 -U enterprisedb
```

```sql
CREATE EXTENSION vector;
ALTER DATABASE openwebui SET datestyle TO 'ISO, MDY';
```

---

## 2. uv 설치

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

설치 후 새 셸을 열거나 `source ~/.bashrc`(또는 `source $HOME/.local/bin/env`)를 실행해 `uv`, `uvx`가 PATH에 잡히는지 확인합니다.

```bash
uv --version
```

---

## 3. WEBUI_SECRET_KEY 생성

세션 토큰 서명과 저장된 자격 증명 암호화에 쓰이는 키입니다. 안전한 랜덤 문자열을 생성합니다.

```bash
openssl rand -hex 32
```

> 한 번 정한 값은 **바꾸지 않고 계속 사용**해야 합니다. 바뀌면 기존 로그인 세션이 모두 무효화되고, 암호화되어 저장된 값을 복호화하지 못할 수 있습니다. 업그레이드할 때도 같은 값을 유지하세요.

---

## 4. Open WebUI 실행 (수동 테스트)

설치와 실행을 한 번에 합니다. 처음 실행하면 패키지를 내려받느라 몇 분 걸립니다.

```bash
export DATA_DIR=/home/ec2-user/OpenWebUI/.open-webui
export VECTOR_DB=pgvector
export DATABASE_URL="postgresql://openwebui:<강력한_비밀번호>@localhost:5444/openwebui"
export WEBUI_SECRET_KEY="<openssl rand -hex 32 로 생성한 값>"
export OLLAMA_BASE_URL="http://localhost:11434"

export HOST=0.0.0.0
export PORT=8080

uvx --python 3.11 --from "open-webui[postgres]" open-webui serve
```

### 정상 동작 확인

- 로그에 PostgreSQL 연결 메시지가 보이면 정상입니다.
- 테이블이 만들어졌는지 직접 확인할 수도 있습니다.

```bash
psql -h localhost -U openwebui -d openwebui -p 5444 -c "\dt"
```

`user`, `chat`, `auth`, `config` 등의 테이블이 보이면 Postgres를 백엔드로 쓰고 있는 것입니다.

---

## 5. systemd 서비스 등록

수동 테스트가 끝났으면 서비스로 등록합니다. `<...>` 부분은 실제 값으로 바꾸세요.

```bash
sudo tee /etc/systemd/system/open-webui.service <<'EOF'
[Unit]
Description=Open WebUI (uv, PostgreSQL backend)
After=network.target postgresql.service

[Service]
Type=simple
User=ec2-user
WorkingDirectory=/home/ec2-user/OpenWebUI
Environment="DATA_DIR=/home/ec2-user/OpenWebUI/.open-webui"
Environment="VECTOR_DB=pgvector"
Environment="DATABASE_URL=postgresql://openwebui:<강력한_비밀번호>@localhost:5444/openwebui"
Environment="WEBUI_SECRET_KEY=<openssl rand -hex 32 로 생성한 값>"
Environment="OLLAMA_BASE_URL=http://localhost:11434"
Environment="PATH=/home/ec2-user/.local/bin:/usr/bin:/bin"
Environment="HOST=0.0.0.0"
Environment="PORT=8080"

ExecStart=/home/ec2-user/.local/bin/uvx --python 3.11 --from "open-webui[postgres]" open-webui serve
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now open-webui
```

```bash
sudo journalctl -u open-webui -f     # 로그 확인
```

비밀번호와 키가 unit 파일에 평문으로 들어가므로 파일 권한을 제한하는 것을 권장합니다.

```bash
sudo chmod 600 /etc/systemd/system/open-webui.service
```

### 접속

```
http://<Public-IP>:8080
```

처음 접속하면 관리자 계정을 만드는 화면이 나옵니다. EC2 보안 그룹에서 8080 포트 인바운드가 열려 있어야 합니다.

---

## 6. 최신 버전으로 업그레이드

### 6-1. 왜 `restart`만으로는 업그레이드가 안 되나

`uvx`는 처음 실행할 때 만든 임시 가상환경을 **캐시**해 두고, 요구사항(`open-webui[postgres]`)이 만족되면 그것을 재사용합니다. 그래서 서비스를 재시작해도 새 버전을 받지 않습니다. 업그레이드하려면 캐시를 무시하고 새로 해석(`--refresh`)해야 합니다.

### 6-2. 사전 점검

**① 현재 버전 확인**

```bash
curl -s http://localhost:8080/api/version
```

예: `{"version":"0.x.y"}`

**② PyPI의 최신 버전 확인**

```bash
curl -s https://pypi.org/pypi/open-webui/json | python3 -c "import sys,json; print(json.load(sys.stdin)['info']['version'])"
```

**③ 릴리스 노트 확인**

업그레이드 전에 [Open WebUI Releases](https://github.com/open-webui/open-webui/releases)에서 현재 버전과 최신 버전 사이의 **Breaking Changes**(환경변수 변경, 필요 Python 버전, DB 마이그레이션 등)를 읽어 보세요. 특히 아래 두 가지를 봅니다.

- 요구 Python 버전이 바뀌었는지. 이 가이드는 `--python 3.11`로 고정했으므로, 최신 버전이 3.11을 지원하지 않으면 값을 바꿔야 합니다.
- 임베딩이나 벡터 DB 관련 변경이 있는지. 있으면 업그레이드 후 문서 재인덱싱이 필요할 수 있습니다.

### 6-3. 백업 (필수)

Open WebUI는 시작할 때 DB 스키마를 자동으로 마이그레이션합니다(Alembic). **다운그레이드용 마이그레이션은 지원되지 않으므로**, 문제가 생기면 백업으로 되돌려야 합니다.

```bash
# 백업 디렉터리
mkdir -p ~/backup/openwebui && cd ~/backup/openwebui
TS=$(date +%Y%m%d_%H%M%S)

# 1) PostgreSQL 덤프 (pgvector 데이터 포함)
pg_dump -h localhost -p 5444 -U openwebui -Fc openwebui > openwebui_${TS}.dump

# 2) 데이터 디렉터리 (업로드 파일, 캐시 등)
tar czf data_${TS}.tar.gz -C /home/ec2-user/OpenWebUI .open-webui
```

### 6-4. 업그레이드 실행

**① 서비스 중지**

```bash
sudo systemctl stop open-webui
```

**② 최신 버전 내려받기 (캐시 무시)**

```bash
uvx --refresh --python 3.11 --from "open-webui[postgres]" open-webui --help
```

`--refresh`가 PyPI 메타데이터를 다시 받아 최신 버전으로 환경을 만들고, `--help`는 서버를 띄우지 않고 환경 준비만 끝냅니다.

**③ 서비스 시작**

```bash
sudo systemctl start open-webui
sudo journalctl -u open-webui -f
```

첫 기동 때 DB 마이그레이션이 실행되어 시간이 걸릴 수 있습니다. 로그에서 마이그레이션이 끝나고 서버가 올라올 때까지 기다리세요. **여러 인스턴스를 운영한다면 하나만 먼저 띄워 마이그레이션을 마친 뒤** 나머지를 시작해야 합니다.

**④ 버전 확인**

```bash
curl -s http://localhost:8080/api/version
```

브라우저에서도 로그인해 채팅, 모델 목록, 문서 업로드(RAG)가 정상인지 확인하세요.

### 6-5. 버전 고정 방식 (운영 환경 권장)

위 방식은 `--refresh`를 실행한 시점의 최신 버전이 쓰이기 때문에, 어떤 버전이 운영 중인지 추적하기 어렵습니다. 운영 환경에서는 버전을 명시해 두면 재현과 롤백이 쉽습니다.

```bash
# unit 파일의 ExecStart를 아래처럼 변경
ExecStart=/home/ec2-user/.local/bin/uvx --python 3.11 --from "open-webui[postgres]==0.x.y" open-webui serve
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart open-webui
```

이후 업그레이드는 `==` 뒤의 버전 번호만 바꾸고 6-3(백업) → 재시작 순서로 진행하면 됩니다. uvx는 해당 버전 환경이 캐시에 없으면 새로 만듭니다.

### 6-6. 대안: `uv tool install`로 관리

`uvx`의 캐시 동작이 번거롭다면 uv의 도구 설치 방식을 쓸 수 있습니다. 도구가 영구 설치되고, 업그레이드 명령이 명확합니다.

```bash
# 최초 설치
uv tool install --python 3.11 "open-webui[postgres]"

# 업그레이드
sudo systemctl stop open-webui
uv tool upgrade open-webui
sudo systemctl start open-webui
```

이 방식을 쓰려면 unit 파일의 ExecStart를 설치된 실행 파일로 바꿔야 합니다.

```
ExecStart=/home/ec2-user/.local/bin/open-webui serve
```

---

## 7. 롤백

업그레이드 후 문제가 생기면 백업한 DB와 데이터 디렉터리로 되돌린 뒤, 이전 버전을 지정해서 실행합니다.

```bash
sudo systemctl stop open-webui

# 1) DB 복구 (기존 DB를 지우고 다시 만든 뒤 복원)
psql -p 5444 -U enterprisedb -c "DROP DATABASE openwebui;"
psql -p 5444 -U enterprisedb -c "CREATE DATABASE openwebui OWNER openwebui;"
psql -p 5444 -U enterprisedb -d openwebui -c "CREATE EXTENSION vector;"
psql -p 5444 -U enterprisedb -c "ALTER DATABASE openwebui SET datestyle TO 'ISO, MDY';"
pg_restore -h localhost -p 5444 -U openwebui -d openwebui --no-owner ~/backup/openwebui/openwebui_<TS>.dump

# 2) 데이터 디렉터리 복구
rm -rf /home/ec2-user/OpenWebUI/.open-webui
tar xzf ~/backup/openwebui/data_<TS>.tar.gz -C /home/ec2-user/OpenWebUI

# 3) unit 파일 ExecStart를 이전 버전으로 고정 (6-5 참고) 후 시작
sudo systemctl daemon-reload
sudo systemctl start open-webui
```

복원 중 `pg_restore`가 확장이나 소유자 관련 경고를 낼 수 있으니, 끝난 뒤 `\dt`와 `/api/version`으로 상태를 확인하세요.

---

## 8. 자주 만나는 문제

| 증상 | 원인 / 조치 |
|---|---|
| 재시작했는데 버전이 그대로 | uvx 캐시 때문입니다. 6-4의 `--refresh` 단계를 실행하세요. |
| 업그레이드 후 로그인 세션이 모두 풀림 | `WEBUI_SECRET_KEY`가 바뀌었는지 확인하세요. 같은 값을 써야 합니다. |
| 기동 시 마이그레이션 오류 | 로그에서 오류를 확인하고, 해결이 안 되면 7장대로 백업에서 복구한 뒤 릴리스 노트를 다시 확인하세요. |
| `requires-python` 관련 설치 오류 | 최신 버전이 요구하는 Python 범위를 확인하고 `--python` 값을 맞추세요. |
| 포트 8080 접속 불가 | `systemctl status open-webui`로 기동 여부를 보고, EC2 보안 그룹과 `HOST=0.0.0.0` 설정을 확인하세요. |
| RAG 검색 결과가 이상함 | 릴리스 노트에 임베딩 변경이 있는지 확인하고, 필요하면 관리자 설정에서 재인덱싱하세요. |

---

## 9. 참고 링크

- Open WebUI GitHub: <https://github.com/open-webui/open-webui>
- Open WebUI Releases: <https://github.com/open-webui/open-webui/releases>
- Open WebUI Docs: <https://docs.openwebui.com>
- uv 문서: <https://docs.astral.sh/uv/>

