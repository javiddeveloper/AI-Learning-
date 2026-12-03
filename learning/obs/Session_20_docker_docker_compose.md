---
title: "Session 20 — Docker & Docker Compose"
session: 20
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 20"
  - "Docker & Docker Compose"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_19_code_quality_ruff_pyright_precommit]]"
next: "[[Session_21_ai_ready_backend]]"
tags:
  - ai-learning
  - session
  - docker
  - docker-compose
  - fastapi
  - postgresql
  - redis
  - infrastructure
---

# Session 20 — Docker & Docker Compose

## Learning Objectives

- درک تفاوت [[Docker|Docker Image]] و [[Docker|Docker Container]] و چرخه `Dockerfile → docker build → Image → docker run → Container`
- نوشتن `Dockerfile` بهینه برای [[FastAPI]] + [[uv]] با رعایت [[Docker|Docker Layer Cache]] و `.dockerignore`
- درک `--host 0.0.0.0` و Port Mapping (`-p 8000:8000`)
- حفظ داده‌های پایدار دیتابیس با Docker Volume
- درک Docker Network و Service Discovery داخلی بین کانتینرها (`postgres:5432` و `redis:6379` به‌جای `localhost`)
- اجرای همزمان [[FastAPI]] + [[PostgreSQL]] + [[Redis]] با [[Docker Compose]]، `healthcheck` و `depends_on` با `condition: service_healthy`

## Concepts

### 1. Docker، Image و Container

- **Docker:** اجرای اپلیکیشن و تمام dependencyهایش در یک محیط ایزوله و قابل انتقال.
- **Image:** قالب (Template) قابل اجرا شامل [[Python]]، وابستگی‌ها و سورس‌کد (`fastapi-app:1.0`).
- **Container:** یک نمونه (Running Instance) در حال اجرا از یک Image.

```text
Dockerfile → docker build → Docker Image → docker run → Container
```

### 2. `--host 0.0.0.0` و Port Mapping

- اگر [[FastAPI]] داخل Container روی `127.0.0.1` گوش دهد، فقط از داخل همان Container در دسترس است. برای دسترسی از بیرون باید روی `0.0.0.0` اجرا شود.
- با `docker run -p 8000:8000 my-api` پورت `8000` روی Host (`localhost:8000`) به پورت `8000` داخل Container نگاشت می‌شود.

### 3. Docker Volume (ماندگاری داده)

Containerها ذاتاً **ephemeral** (موقت) هستند؛ با حذف Container، فایل‌سیستم داخلی آن از بین می‌رود. برای [[PostgreSQL]] باید از **Named Volume** استفاده کرد تا داده خارج از چرخه عمر Container حفظ شود:

```yaml
volumes:
  postgres_data:
```

و در سرویس `postgres`:

```yaml
volumes:
  - postgres_data:/var/lib/postgresql/data
```

### 4. Docker Network و DNS داخلی

وقتی `api`، `postgres` و `redis` هر سه داخل [[Docker Compose]] اجرا می‌شوند، **نباید** از داخل کانتینر FastAPI برای اتصال به دیتابیس یا کش از `localhost` استفاده کرد؛ چون `localhost` داخل کانتینر API به خود کانتینر API اشاره دارد!

[[Docker Compose]] یک DNS داخلی با نام سرویس‌ها می‌سازد:
- [[PostgreSQL]]: `postgresql+asyncpg://app:password@postgres:5432/app`
- [[Redis]]: `redis://redis:6379`

### 5. Docker Layer Cache و `.dockerignore`

در `Dockerfile` ابتدا `pyproject.toml` و `uv.lock` را کپی و `uv sync --frozen` را اجرا می‌کنیم و *سپس* کد برنامه (`COPY app ./app`) را کپی می‌کنیم. به این ترتیب اگر فقط سورس‌کد تغییر کند، Docker از لایه کش‌شده dependencyها استفاده می‌کند و آن‌ها را دوباره نصب نمی‌کند.

فایل `.dockerignore` (مشابه `.gitignore`) مانع ورود فایل‌های اضافه و حساس (مخصوصاً `.env`، `.git`، `.venv`، `__pycache__`) به داخل Image می‌شود:

```text
.git
.github
.venv
__pycache__
.pytest_cache
.mypy_cache
.pyright
.ruff_cache
.env
*.pyc
```

### 6. `depends_on` در برابر `healthcheck` (Service Readiness)

نوشتن ساده `depends_on: [postgres]` فقط تضمین می‌کند کانتینر PostgreSQL زودتر *شروع* شود، نه اینکه واقعاً *آماده پذیرش اتصال* باشد (`Container Started ≠ Service Ready`).

برای اطمینان از آمادگی واقعی سرویس، `healthcheck` تعریف می‌کنیم و در `depends_on` شرط `service_healthy` می‌گذاریم:

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U app -d app"]
  interval: 5s
  timeout: 5s
  retries: 5
```

```yaml
depends_on:
  postgres:
    condition: service_healthy
```

### 7. دستورات پرکاربرد Docker Compose

```bash
docker compose build
docker compose up
docker compose up -d
docker compose ps
docker compose logs
docker compose logs api
docker compose down
docker compose down -v   # هشدار: Volumeها (و داده PostgreSQL) را هم حذف می‌کند!
```

## Why It Matters

اجرای محلی و تولیدی یک سرویس AI مدرن معمولاً حداقل به سه کامپوننت FastAPI + PostgreSQL + [[Redis]] نیاز دارد. Docker و Docker Compose تضمین می‌کنند که این پشته با یک دستور، بدون تعارض محیطی و با شبکه و ماندگاری استاندارد بالا بیاید.

```text
Client → FastAPI Container ──┬── PostgreSQL Container → postgres_data Volume
                             └── Redis Container
```

## Connection to Existing Knowledge

- `Image` به `Container` از نظر مدل ذهنی شبیه `Class` به `Object` است (البته نه معادل دقیق).
- جریان `Application → Docker Image → Container` را می‌توان به شکل مفهومی شبیه `Android App → APK/AAB → Runtime Environment` دید.

## Practical Examples

### `Dockerfile` (با uv و FastAPI)

```dockerfile
FROM python:3.13-slim

WORKDIR /app

RUN pip install uv

COPY pyproject.toml uv.lock ./

# مرحله ۱: نصب وابستگی‌ها بدون نصب خود پروژه (حفظ Layer Cache)
RUN uv sync --frozen --no-install-project --no-dev

COPY app ./app

# مرحله ۲: نصب خود پروژه پس از کپی شدن سورس‌کد
RUN uv sync --frozen --no-dev

EXPOSE 8000

CMD [
    "uv",
    "run",
    "fastapi",
    "run",
    "app/main.py",
    "--host",
    "0.0.0.0",
    "--port",
    "8000"
]
```

> **نکته Production:** در پروژه‌های قابل نصب (installable packages)، اجرای مستقیم `uv sync --frozen` پیش از `COPY app ./app` با خطا مواجه می‌شود چون سورس‌کد هنوز کپی نشده است. الگوی دو مرحله‌ای (`--no-install-project --no-dev` پیش از کپی سورس و `uv sync --frozen --no-dev` پس از آن) هم از این خطا جلوگیری می‌کند و هم Docker Layer Cache را برای وابستگی‌ها حفظ می‌کند.

### `compose.yaml` (FastAPI + PostgreSQL + Redis)

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql+asyncpg://app:password@postgres:5432/app
      REDIS_URL: redis://redis:6379
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:17
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7

volumes:
  postgres_data:
```

استفاده از `.env` در `compose.yaml` به‌جای hard-code کردن پسورد:

```yaml
environment:
  POSTGRES_USER: ${POSTGRES_USER}
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
  POSTGRES_DB: ${POSTGRES_DB}
```

## Production Considerations

- هرگز `.env` یا credentialها را وارد Docker Image نکن (در `.dockerignore` قرار بده) و در Production پسوردها را در `compose.yaml` hard-code نکن.
- برای سرویس‌های stateful مثل PostgreSQL همیشه از Named Volume استفاده کن و مراقب دستور مخرب `docker compose down -v` باش.
- همیشه به تفاوت `Container Started` و `Service Ready` توجه کن و از `healthcheck` + `service_healthy` و endpointهای `/health` و `/ready` استفاده کن.
- مفاهیم پیشرفته Orchestration (Kubernetes، Helm، Service Mesh، Docker Swarm، Autoscaling، Zero-downtime deployment) به درخواست کاربر به فاز بعدی (Production AI Engineering / Infrastructure Track) اضافه شدند تا در Phase 1 اضافه‌کاری ایجاد نکنند.

## Common Mistakes

- استفاده از `localhost:5432` یا `localhost:6379` درون کانتینر FastAPI به‌جای نام سرویس (`postgres:5432` و `redis:6379`).
- اجرا کردن FastAPI روی `127.0.0.1` داخل Container که مانع دسترسی از بیرون می‌شود.
- کپی کردن کل پروژه (`COPY . .`) پیش از نصب وابستگی‌ها که باعث از بین رفتن مزیت Docker Layer Cache می‌شود.
- اجرای `docker compose down -v` بدون توجه به اینکه کل دیتابیس ذخیره‌شده در Volume حذف می‌شود.
- فرض اینکه `depends_on` بدون `healthcheck` آماده بودن دیتابیس را تضمین می‌کند.

## Exercises

راه‌اندازی پروژه `FastAPI + PostgreSQL + Redis` با Docker Compose و endpoint `GET /health` با خروجی `{"status": "ok"}` در دسترس روی `http://localhost:8000/health`.

## My Answers and Review

- کاربر خواست مباحث پیشرفته Orchestration (`Kubernetes`، `Helm`، `Service Mesh`، `Docker Swarm` و...) به فاز بعدی اضافه و در Git ثبت شوند که منتور آن‌ها را در `ROADMAP.md`، `PROGRESS.md`، `CURRENT_STATE.md` و `SESSION_GUIDE.md` ثبت کرد.
- پس از یک اشتباه اولیه از سمت منتور (رفتن سراغ تغییر وضعیت Git پیش از حل تمرین و تذکر کاربر)، منتور تمرین کامل Session 20 را در `docs/learning/exercises/session-20-docker-compose/` (شامل `app/main.py` با `/health` و `/ready`، `Dockerfile`، `docker-compose.yml` با healthcheck برای PostgreSQL و Redis و Named Volume، `.dockerignore` و `README.md`) پیاده‌سازی کرد.
- همچنین به درخواست کاربر در همین گفتگو، Session 19 (`Code Quality`) نیز رسماً `COMPLETED` ثبت شد.
- **Status:** `COMPLETED` (Confidence: `8/10`).

## Key Takeaways

- `Image` قالب و `Container` نمونه در حال اجراست؛ `Volume` ماندگاری داده‌های PostgreSQL را تضمین می‌کند.
- در Docker Compose ارتباط بین سرویس‌ها با نام سرویس (`postgres`، `redis`) انجام می‌شود، نه `localhost`.
- ترتیب کپی فایل‌ها در `Dockerfile` (`pyproject.toml`/`uv.lock` قبل از سورس‌کد) سرعت build را با Layer Cache بالا می‌برد.
- `depends_on` با `healthcheck` و `condition: service_healthy` آمادگی واقعی سرویس‌ها را مدیریت می‌کند.

## Review Questions

1. تفاوت Docker Image و Docker Container چیست؟
2. چرا در Docker Compose اتصال از FastAPI به PostgreSQL باید با hostname `postgres` باشد نه `localhost`؟
3. چرا در `Dockerfile` ابتدا `pyproject.toml` و `uv.lock` را کپی می‌کنیم و سپس پوشه `app/` را؟
4. تفاوت `depends_on` ساده با `depends_on` همراه با `healthcheck` و `condition: service_healthy` چیست؟
5. دستور `docker compose down -v` چه تفاوتی با `docker compose down` دارد؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_14_redis_basics_caching]]
- [[Session_19_code_quality_ruff_pyright_precommit]]
- [[Session_21_ai_ready_backend]]
