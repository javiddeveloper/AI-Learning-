---
title: "Session 16 — Python Packaging, Project Structure & Settings"
session: 16
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 16"
  - "Python Packaging, Project Structure & Settings"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_15_type_system_generics]]"
next: "[[Session_17_llm_api_model_interaction]]"
tags:
  - ai-learning
  - session
  - python
  - packaging
  - project-structure
  - uv
  - pydantic-settings
  - fastapi
---

# Session 16 — Python Packaging, Project Structure & Settings

## Learning Objectives

- درک دقیق مفاهیم [[Modules & Packages|Module]]، [[Modules & Packages|Package]]، `__init__.py` و `__pycache__`
- شناخت تفاوت [[Modules & Packages|Absolute Import]] و Relative Import و پیشگیری از Circular Import
- طراحی ساختار پروژه استاندارد برای [[FastAPI]] و [[AI Engineering]] با `src/` layout و جهت وابستگی تمیز (Dependency Direction)
- کار با `pyproject.toml`، [[uv]]، `uv.lock` و Virtual Environment
- درک نقش `__name__ == "__main__"` و `__package__`
- مدیریت پیکربندی و Secretها با [[pydantic-settings]] (`BaseSettings`، `SettingsConfigDict`، `SecretStr` و `@lru_cache`)

## Concepts

### 1. Module، Package، `__init__.py` و `__pycache__`

- **Module:** هر فایل `.py` (مثل `user.py`، `payment.py`، `llm.py`).
- **Package:** یک پوشه که ماژول‌های مرتبط را در کنار هم نگه می‌دارد.
- **`__init__.py`:** برای تعریف Package کلاسیک [[Python]] و در صورت نیاز re-export کردن کلاس‌ها (مثلاً `from .service import UserService` تا بتوان نوشت `from users import UserService`). هرچند Python مدرن Namespace Package بدون `__init__.py` هم دارد، در پروژه‌های معمول [[FastAPI]] وجود `__init__.py` ساختار را واضح‌تر و رفتار import را قابل‌پیش‌بینی‌تر می‌کند.
- **`__pycache__`:** کش bytecode تولیدشده توسط [[Python]] (فایل‌های `.pyc`). نباید وارد Git شود (`__pycache__/` و `*.py[cod]` در `.gitignore`).

### 2. Absolute Import در برابر Relative Import

- **Absolute Import:** مسیر از package اصلی نوشته می‌شود و در پروژه‌های بزرگ خواناتر و واضح‌تر است:
  ```python
  from app.core.config import Settings
  from app.services.llm import LLMService
  from app.models.chat import ChatRequest
  ```
- **Relative Import:** با `.` (package فعلی) و `..` (یک سطح بالاتر):
  ```python
  from .repository import UserRepository
  from ..core.config import Settings
  ```

### 3. Circular Import / Circular Dependency

وقتی دو ماژول به‌صورت دوطرفه یکدیگر را import کنند (`user.py` ← `payment.py` ← `user.py`)، هنگام اجرا معمولاً با خطایی مانند زیر روبه‌رو می‌شویم:

```text
ImportError: cannot import name 'UserService' from partially initialized module
```

مشکل Circular Import مشکل سینتکس Python نیست؛ مشکل طراحی **Dependency Graph** است. راه‌حل درست، اصلاح جهت وابستگی است (نه انتقال عجولانه import به داخل تابع):

```text
API → Service → Repository → Database
```

ابزار [[Pyright]] کمک‌کننده است، اما الزاماً همه Circular Importها را به‌وضوح گزارش نمی‌کند؛ کنترل معماری و جهت وابستگی اصل اصلی است.

### 4. ساختار پروژه واقعی و `src/` Layout

ساختار پیشنهادی برای سرویس [[FastAPI]] / AI:

```text
my-ai-service/
├── pyproject.toml
├── uv.lock
├── README.md
├── .gitignore
├── .env
├── Dockerfile
├── src/
│   └── app/
│       ├── __init__.py
│       ├── main.py
│       ├── api/
│       │   ├── __init__.py
│       │   └── chat.py
│       ├── models/
│       │   ├── __init__.py
│       │   └── chat.py
│       ├── services/
│       │   ├── __init__.py
│       │   └── llm.py
│       ├── repositories/
│       │   ├── __init__.py
│       │   └── conversation.py
│       └── core/
│           ├── __init__.py
│           └── config.py
└── tests/
    ├── __init__.py
    └── test_chat.py
```

- **`src/` Layout:** هیچ قابلیت جادویی در [[Python]] ندارد؛ یک convention برای جدا کردن کد اصلی برنامه (`src/app/`) از فایل‌های ریشه (`README.md`، `tests/`، `Dockerfile`، `pyproject.toml`) است تا پروژه مرتب‌تر باشد و برخی خطاهای import زودتر آشکار شوند.
- **لایه‌ها:**
  - `main.py`: نقطه ورود FastAPI و اتصال routerها (`app.include_router(chat_router)`).
  - `api/`: مدیریت HTTP Request/Validation و واگذاری کار به Service (منطق کسب‌وکار نباید داخل endpoint ریخته شود).
  - `services/`: منطق برنامه (`LLMService`، `EmbeddingService`، `RAGService`).
  - `repositories/`: دسترسی به منبع داده ([[PostgreSQL]]، [[Redis]]).
  - `models/`: مدل‌های [[Pydantic]] برای Request/Response (`ChatRequest`، `ChatResponse`).
  - `core/`: تنظیمات و زیرساخت عمومی (`config.py`، `security.py`، `logging.py`).

### 5. `pyproject.toml`، uv، `uv.lock` و Virtual Environment

- **`pyproject.toml`:** فایل متمرکز تنظیمات پروژه، metadata، dependencies و تنظیمات ابزارهایی مثل [[Ruff]] و [[Pyright]]:
  ```toml
  [project]
  name = "my-ai-service"
  version = "0.1.0"
  description = "AI backend service"
  requires-python = ">=3.12"
  dependencies = [
      "fastapi",
      "pydantic",
      "httpx",
  ]
  ```
- **[[uv]]:** ابزار سریع برای مدیریت پکیج، dependency و Virtual Environment:
  ```bash
  uv init
  uv add fastapi
  uv add httpx
  uv sync
  uv run uvicorn app.main:app --reload
  ```
- **`uv.lock`:** ثبت نسخه دقیق dependencyهای resolveشده برای داشتن محیط reproducible بین سیستم توسعه‌دهنده و CI/CD.
- **Virtual Environment:** ایزوله‌کردن dependencyهای پروژه‌های مختلف از یکدیگر.

### 6. `if __name__ == "__main__"` و `__package__`

```python
def main():
    print("Hello")


if __name__ == "__main__":
    main()
```

هنگام اجرای مستقیم (`python main.py`) مقدار `__name__` برابر `"__main__"` است، اما هنگام `import main` این شرط برقرار نیست. `__name__` و `__package__` به Python کمک می‌کنند جایگاه ماژول در پکیج را تشخیص دهد.

### 7. مدیریت Configuration با pydantic-settings (`BaseSettings`)

به‌جای hard-code کردن مقادیر حساس و تنظیمات در کد، از `BaseSettings` استفاده می‌کنیم تا مقادیر را از Environment Variables یا فایل `.env` بخواند، validate و parse کند (مثلاً تبدیل `"8000"` به `int`):

```python
from pydantic import Field, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str = Field(validation_alias="DB_URL")
    openai_api_key: SecretStr
    debug: bool = False
    app_name: str = "AI Service"
    port: int = 8000

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
    )
```

نکات کلیدی `BaseSettings`:
- فایل `.env` به‌صورت خودکار خوانده نمی‌شود؛ باید با `model_config = SettingsConfigDict(env_file=".env")` آن را مشخص کرد.
- تطبیق نام فیلدها با Environment Variables به‌طور پیش‌فرض case-insensitive است (`database_url` ← `DATABASE_URL`). برای نام متفاوت می‌توان از `Field(validation_alias="DB_URL")` استفاده کرد.
- فیلدهای بدون مقدار پیش‌فرض اجباری‌اند؛ اگر در محیط وجود نداشته باشند، برنامه در همان لحظه ساخت `Settings()` خطا می‌دهد (fail-fast).
- برای کلیدهای حساس از `SecretStr` استفاده کن تا در log و نمایش object لو نروند؛ برای خواندن مقدار واقعی از `.get_secret_value()` استفاده می‌شود.
- **کجا `settings = Settings()` صدا زده می‌شود؟** در یک فایل مرکزی مثل `src/app/core/config.py` یک بار ساخته می‌شود (یا با `@lru_cache` در تابع `get_settings() -> Settings`) و بقیه بخش‌ها (`llm.py`، `database.py`) همان `settings` را import می‌کنند.

```python
from functools import lru_cache


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

## Why It Matters

بدون ساختار پکیج منظم، جهت وابستگی مشخص و مدیریت صحیح Configuration، پروژه FastAPI با رشد سرویس‌های AI (مانند [[LLM]]، Embedding، [[RAG]]، Redis و PostgreSQL) به‌سرعت دچار Circular Import، نشت Secretها و وابستگی‌های شکننده می‌شود.

## Connection to Existing Knowledge

- `uv.lock` از نظر هدف (reproducible dependencies) شبیه `gradle.lockfile` در [[uv|Gradle]] است.
- ساختار پوشه‌بندی `src/app/` صرفاً یک convention است؛ مثل `app/`، `feature/`، `core/`، `build-logic/` در پروژه‌های [[Kotlin|Android]].
- جهت وابستگی `API → Service → Repository → Database` مشابه [[Dependency Injection|Clean Architecture]] در [[Kotlin|Android]] است و Circular Dependency شبیه چرخه معیوب `ViewModel A → UseCase B → Repository C → ViewModel A` است.

## Practical Examples

### فایل مرکزی `src/app/core/config.py` و استفاده در سرویس‌ها

```python
# src/app/core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str
    openai_api_key: str

    model_config = SettingsConfigDict(
        env_file=".env",
    )


settings = Settings()
```

```python
# src/app/services/llm.py
from app.core.config import settings


class LLMService:
    def call(self):
        api_key = settings.openai_api_key
```

### مثال ایجاد Circular Import

```python
# app/user.py
from app.payment import PaymentService


class UserService:
    def __init__(self):
        self.payment = PaymentService()
```

```python
# app/payment.py
from app.user import UserService


class PaymentService:
    def __init__(self):
        self.user = UserService()
```

اجرای `python main.py` که `UserService` را import می‌کند باعث خطای `ImportError: cannot import name 'UserService' from partially initialized module` می‌شود.

## Production Considerations

- هیچ Secretی (مانند `OPENAI_API_KEY`) نباید در سورس‌کد باشد.
- فایل `.env` و پوشه `__pycache__/` را حتماً در `.gitignore` قرار بده.
- `.env` برای توسعه محلی عالی است، اما در Production مقادیر باید از Environment Variables، Container Secrets یا Cloud Secret Manager تأمین شوند.
- تمام dependencyها باید در `pyproject.toml` و `uv.lock` ثبت باشند (نه نصب پراکنده با `pip install`).
- از Absolute Importهای شفاف (`from app.services.llm import LLMService`) و ساختار لایه‌ای یک‌طرفه استفاده کن.

## Common Mistakes

- فرض اینکه `BaseSettings` بدون تنظیم `SettingsConfigDict(env_file=".env")` به‌طور خودکار `.env` را می‌خواند.
- کامیت کردن `.env` یا `__pycache__/` در Git.
- ساختن `Settings()` به‌صورت پراکنده در هر فایل به‌جای تعریف متمرکز در `core/config.py` یا استفاده از `@lru_cache` / DI.
- ایجاد وابستگی دوطرفه بین سرویس‌ها (Circular Import) و تلاش برای پنهان‌کردن آن به‌جای اصلاح طراحی.
- تصور اینکه پوشه `src/` یک ویژگی خاص زبان Python است.

## Exercises

طراحی ساختار پروژه فرضی `AI Chat Service` با FastAPI:

```text
src/app/
├── main.py
├── api/
│   └── chat.py
├── services/
│   └── llm.py
├── models/
│   └── chat.py
└── core/
    └── config.py
```

با جهت وابستگی یک‌طرفه: `main.py → chat.py → llm.py → config.py` (لایه API نباید مستقیماً تنظیمات یا جزئیات پیاده‌سازی LLM را مدیریت کند).

## My Answers and Review

- کاربر خواست تمام مباحث Session 16 کامل و یکجا گفته شود و سپس روی سه موضوع پرسش پیگیری مطرح کرد:
  1. باز کردن کامل `BaseSettings` در `pydantic_settings`.
  2. توضیح ساده‌تر درباره `src/` layout.
  3. نحوه ایجاد و تشخیص Circular Dependency و محل فراخوانی `settings = Settings()`.
- منتور همه موارد را با مثال کد و مقایسه با [[Kotlin|Android]] پاسخ داد و تمرین ساختاری را نیز خودش تشریح کرد.
- **Status:** در این گفتگو هنوز `COMPLETED` نشد (قرار شد این ساختار در یک پروژه کوچک پیاده‌سازی و بررسی شود؛ Confidence هدف: 8/10).

## Key Takeaways

- هر فایل `.py` یک Module و پوشه حاوی ماژول‌ها (معمولاً با `__init__.py`) یک Package است.
- در پروژه‌های بزرگ از Absolute Import و جهت وابستگی یک‌طرفه (`API → Service → Repository → Database`) استفاده کن تا دچار Circular Import نشوی.
- `pyproject.toml` و `uv.lock` پایه مدیریت پروژه و محیط reproducible با uv هستند.
- `BaseSettings` از [[pydantic-settings]] مدل پیکربندی validateشده است و برای خواندن `.env` نیاز به `SettingsConfigDict(env_file=".env")` دارد؛ نمونه `settings` در `core/config.py` ساخته می‌شود.

## Review Questions

1. تفاوت Absolute Import و Relative Import چیست و چرا در پروژه‌های بزرگ معمولاً Absolute Import ترجیح داده می‌شود؟
2. چرا Circular Import رخ می‌دهد و راه‌حل اصولی آن چیست؟
3. هدف از `src/` layout چیست و آیا ویژگی خاص زبان Python محسوب می‌شود؟
4. چگونه با `BaseSettings` فایل `.env` را می‌خوانیم، Secretها را امن نگه می‌داریم و `settings = Settings()` را کجا قرار می‌دهیم؟
5. نقش `if __name__ == "__main__":` چیست؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_06_modules_packages_uv]]
- [[Session_15_type_system_generics]]
- [[Session_17_llm_api_model_interaction]]
