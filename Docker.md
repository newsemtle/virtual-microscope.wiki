# Docker

- 직접 서버를 구축하는 방법은 [[여기로|서버-설정-가이드]]

## Docker 설치

Docker Engine, Compose 2가지를 설치해야 합니다.  
자신의 환경에 맞게 설치를 진행합니다.

- [Install Docker Engine](https://docs.docker.com/engine/install/)
- [Install Docker Compose](https://docs.docker.com/compose/install/)

Docker Desktop을 이용해 설치해도 괜찮습니다.

## 기본 설정

### 1. 권한 부여

현재 작업하고 있는 user을 docker 그룹에 추가하여 docker 작업 권한을 부여합니다.

```bash
sudo usermod -aG docker ${USER}
```

docker 그룹이 없어 추가가 안되는 경우, 아래의 docker 명령어 앞에 `sudo`를 붙여 실행하면 되므로 안되더라도 괜찮습니다.

### 2. `.env` 생성 및 설정

프로젝트 root에 `.env` 파일을 생성합니다.

[[직접 서버를 설정|서버-설정-가이드]]하는 경우와 파일을 공유하며, 설정값에는 조금 차이가 있습니다.

```dotenv
NGINX_SERVER_NAME=localhost
NGINX_HTTP_PORT=80
NGINX_HTTPS_PORT=443

DJANGO_HOST=django
DJANGO_PORT=8000
DJANGO_SETTINGS_MODULE=config.settings.docker
DJANGO_SECRET_KEY='<secret_key>'
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
DJANGO_CSRF_TRUSTED_ORIGINS="https://localhost,https://127.0.0.1"

POSTGRES_HOST=postgresql
POSTGRES_PORT=5432
POSTGRES_DB=mydb
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword

REDIS_HOST=redis
REDIS_PORT=6379

RABBITMQ_HOST=rabbitmq
RABBITMQ_PORT=5672
RABBITMQ_USER=guest
RABBITMQ_PASSWORD=guest
```

- `DJANGO_SECRET_KEY`: 아래의 가이드를 따라 키를 생성해 넣어주시면 됩니다.
- `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS`: 여러개를 포함할 시 `,`로 구분하여 적어주세요.
- `*_HOST`: `docker-compose.yaml`에 정의된 서비스 이름이 들어가면 됩니다.
- `*_PORT`: 위의 값은 기본값입니다. 값을 변경하시면 포트가 변경됩니다. (현재는 django를 제외한 다른 서버는 외부포트가 막혀있으므로, docker 내부 포트만 변경됩니다.)
- `DB`, `USER`, `PASSWORD`: 설정하고자 하는 값을 입력해주시면 됩니다.

> **`DJANGO_SECRET_KEY` 생성 방법:**  
> 아래 Python 코드를 실행하여 생성된 키를 `<secret_key>` 부분에 넣어주세요.
>
> ```python
> from django.core.management.utils import get_random_secret_key
> 
> print(get_random_secret_key())
> ```

### 3. NGINX SSL 연결을 위한 보안키 생성

`nginx` 폴더 내부의 `ssl_create.sh`을 실행하여 보안 키를 생성합니다.

보안키는 `certs` 폴더 안에 위치시키면 됩니다.

## 서버 구동

사용하고자 하는 설정파일을 아래와 같이 모든 명령어에 추가해주세요.

`-f docker-compose.dev.yaml`

```bash
docker compose -f docker-compose.dev.yaml build
```

### 1. 서버 최초 실행

```bash
cd django

# Start Docker
docker compose build
docker compose up -d

# Migration
docker compose exec django python manage.py makemigrations
docker compose exec django python manage.py migrate

# Static Files
docker compose exec django python manage.py collectstatic --noinput

# Translation
docker compose exec django python manage.py compilemessage

# Superuser
docker compose exec django python manage.py createsuperuser
```

static 파일들은 `static` 폴더로 모입니다.

### 2. 서버 완전 종료 및 재시작

```bash
docker compose down

docker compose up -d
```

### 3. 서버 시작/중단

```bash
# 시작
docker compose start

# 중단
docker compose stop

# 재시작
docker compose restart
```

### !Tip

- `build`, `start` 등의 뒤에 서비스 이름을 붙이면 특정 컨테이너만 조정할 수 있습니다.
- 서버의 파일 내용을 변경한 경우, 변경사항을 적용하기 위해 서비스를 재시작 해야합니다.
- static 파일을 변경한 경우, collectstatic을 실행해야 적용됩니다.
    - `docker compose exec django python manage.py collectstatic --noinput`
- docker를 초기화 하려면 `docker system prune -a -f --volumes`를 사용하세요.