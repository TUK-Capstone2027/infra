# infra

로컬 개발에 쓰는 PostgreSQL(pgvector)과 Redis를 Docker Compose로 띄웁니다.

| 서비스 | 이미지 | 주소 |
| --- | --- | --- |
| PostgreSQL | `pgvector/pgvector:pg17` | `localhost:5432` |
| Redis | `redis:7-alpine` | `localhost:6379` |

## 필요한 것

- Docker Desktop을 설치하고 실행해 둡니다.
- 설치 확인: `docker --version`, `docker compose version`

## 처음 한 번

infra 폴더에서 실행합니다. PowerShell과 Git Bash 모두 같은 명령입니다.

```powershell
cp .env.example .env
```

- `.env`는 Git에 올라가지 않습니다. 로컬에서는 값을 바꾸지 않고 그대로 써도 됩니다.
- `.env`가 없으면 Postgres가 비밀번호 없이 뜨다가 바로 종료됩니다. 실행이 안 되면 `.env`부터 확인합니다.

## 실행과 확인

```powershell
docker compose up -d --wait
docker compose ps
```

- `--wait`는 컨테이너가 준비될 때까지 기다립니다. 처음에는 이미지를 받느라 1~2분 걸릴 수 있습니다.
- `docker compose ps`에서 postgres가 `Up (healthy)`, redis가 `Up`이면 정상입니다.

```powershell
docker compose exec postgres psql -U capstone -d capstone -c "select version();"
docker compose exec redis redis-cli ping
```

- 첫 명령은 PostgreSQL 17 버전을, 두 번째 명령은 `PONG`을 출력합니다.
- `.env`에서 DB 이름이나 사용자를 바꿨다면 `-U`, `-d` 값도 바꿉니다.

## 접속 정보 (기본값)

| 항목 | 값 | `.env` 변수 |
| --- | --- | --- |
| Postgres 포트 | `5432` | `POSTGRES_PORT` |
| DB 이름 | `capstone` | `POSTGRES_DB` |
| 사용자 | `capstone` | `POSTGRES_USER` |
| 비밀번호 | `change-me` | `POSTGRES_PASSWORD` |
| Redis 포트 | `6379` (비밀번호 없음) | `REDIS_PORT` |

- JDBC URL: `jdbc:postgresql://localhost:5432/capstone`
- IntelliJ나 DBeaver 같은 DB 도구로도 위 정보로 접속할 수 있습니다.

## 중지와 초기화

| 명령 | 하는 일 |
| --- | --- |
| `docker compose stop` | 컨테이너만 멈춥니다. `docker compose start`로 다시 켭니다 |
| `docker compose down` | 컨테이너를 지웁니다. DB 데이터는 남습니다 |
| `docker compose down -v` | 컨테이너와 DB 데이터를 모두 지웁니다. 처음 상태로 돌아갑니다 |

- `.env`의 DB 이름, 사용자, 비밀번호는 DB를 처음 만들 때만 적용됩니다. 바꾼 뒤에는 `docker compose down -v`로 지우고 다시 `up` 합니다.

## 문제가 생기면

| 증상 | 원인과 해결 |
| --- | --- |
| `failed to connect to the docker API` | Docker Desktop이 꺼져 있습니다. 실행한 뒤 다시 시도합니다 |
| `port is already allocated`, `ports are not available` | PC에 설치된 PostgreSQL이나 Redis가 같은 포트를 쓰고 있습니다. `.env`에서 `POSTGRES_PORT=5433`처럼 바꾸고 다시 `up` 합니다. gateway-server 설정의 포트도 같이 맞춥니다 |
| postgres가 바로 `Exited`가 됨 | `.env`가 없거나 비밀번호가 비어 있습니다. `docker compose logs postgres`로 확인합니다 |

## 팀 공유 DB (Neon)

- 팀이 함께 쓰는 DB는 Neon(us-east-1)에 있습니다. 이 레포는 각자 PC에서 쓰는 로컬 DB만 띄웁니다.
- Neon 접속 정보는 Git에 올리지 않고 각자의 `.env`에만 둡니다.
- infra는 빈 DB만 띄웁니다. 테이블과 pgvector 확장(`CREATE EXTENSION vector`)은 gateway-server의 Flyway 마이그레이션에서 만듭니다.

## CI

PR과 main push마다 GitHub Actions가 compose 문법을 검사하고, 컨테이너를 실제로 띄워 Postgres와 Redis가 응답하는지 확인합니다. 설정은 `.github/workflows/ci.yml`에 있습니다.
