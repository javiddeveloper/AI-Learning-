---
title: "Session 07 — Exceptions, Context Managers, Decorators & Configuration"
session: 7
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 07"
  - "Exceptions, Context Managers, Decorators & Configuration"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_06_modules_packages_uv]]"
next: "[[Session_08_async_python_asyncio]]"
tags:
  - ai-learning
  - session
  - python
  - exceptions
  - context-managers
  - decorators
  - pydantic-settings
  - backend
---

# Session 07 — Exceptions, Context Managers, Decorators & Configuration

## Learning Objectives

- طراحی سلسله‌مراتب [[Exception Handling|Custom Exceptions]] به‌جای استفاده از `Exception` عمومی
- استفاده دقیق از ساختار `try / except / else / finally`
- درک مفهومی و عملی [[Context Managers]] (`with`، `@contextmanager` و `yield`)
- درک مفهومی و عملی [[Decorators]] (`wrapper`، `*args`، `**kwargs` و `functools.wraps`)
- مدیریت [[pydantic-settings|Configuration]] و فایل `.env` با `pydantic-settings`

## Concepts

### 1. تفکیک مسئولیت ابزارهای Session 7

| ابزار | مسئولیت |
|---|---|
| `Exception` | مدل کردن failure |
| `try / except` | مدیریت failure |
| `Context Manager` | مدیریت lifecycle و cleanup منابع |
| `Decorator` | اضافه کردن behavior به function بدون تغییر منطق اصلی |
| `pydantic-settings` | مدیریت و type-parsing تنظیمات (`.env`) |

### 2. Custom Exception Hierarchy

به‌جای پرتاب کردن `Exception` عمومی در همه جا، یک سلسله‌مراتب معنادار می‌سازیم:

```text
Exception
   └── PaymentError
        ├── InvalidAmountError
        └── InsufficientBalanceError
```

### 3. Configuration با `.env` و `pydantic-settings`

با `BaseSettings` از `pydantic-settings`، مقادیر رشته‌ای فایل `.env` به‌صورت خودکار به نوع مناسب تبدیل می‌شوند (`"30" → int 30` و `"true" → bool True`) و دیگر نیازی به `os.getenv()` و parsing دستی نیست.

### 4. Decorator و `functools.wraps`

نوشتن:

```python
@log_execution
def process_payment():
    print("Processing payment")
```

از نظر عملکرد معادل است با:

```python
def process_payment():
    print("Processing payment")

process_payment = log_execution(process_payment)
```

یعنی تابع اصلی به `log_execution` داده می‌شود و یک تابع جدید (`wrapper`) جایگزین آن می‌شود تا بدون تغییر دادن کد اصلی تابع، رفتارهای جانبی مثل Logging، Metrics، Authentication، Retry، Timing یا Tracing قبل و بعد از اجرا اضافه شوند.

- **چرا `*args` و `**kwargs`؟** چون Decorator نمی‌داند تابع اصلی چه تعداد و چه نوع پارامتری دارد؛ `wrapper(*args, **kwargs)` هر ورودی را می‌گیرد و به `func(*args, **kwargs)` منتقل می‌کند.
- **چرا `@wraps(func)`؟** بدون `@wraps`، ویژگی‌هایی مثل `process_payment.__name__` به `"wrapper"` تبدیل می‌شوند. با `@wraps(func)`، metadata تابع اصلی (`__name__`، `__doc__`) حفظ می‌شود که برای Logging، Debugging و Frameworkها ضروری است.

### 5. Context Manager (`with` و `yield`)

وقتی منبعی داریم که چرخه `Open → Use → Close` دارد (مثل File، Database Session یا HTTP Connection)، باید تضمین شود که حتی هنگام بروز خطا نیز cleanup انجام می‌شود:

```python
with open("data.txt") as file:
    content = file.read()
```

در `@contextmanager`، کلید درک جریان اجرا کلمه کلیدی `yield` است:

```text
قبل از yield  → شروع Context (setup / BEGIN)
yield         → اجرای کد داخل بلوک with
بعد از yield  → پایان Context (COMMIT / ROLLBACK / CLOSE)
```

جریان در حالت موفقیت و خطا برای `transaction()`:

```text
with transaction()
       │
       ▼
     BEGIN
       │
       ▼
    execute
       │
   ┌───┴────┐
   │        │
 success   error
   │        │
 COMMIT   ROLLBACK
   │        │
   └───┬────┘
       ▼
      CLOSE
```

در حالت خطا، پس از `ROLLBACK` و `CLOSE`، خطا با `raise` دوباره به بیرون منتقل می‌شود تا پنهان نماند.

## Why It Matters

در سرویس‌های Backend و [[AI Engineering]] به‌طور مداوم با این چهار الگو سروکار داریم:
- خطاهای [[LLM]] API (Timeout، Rate Limit، API Error) نیازمند Exception Handling و Retry/Resilience هستند.
- Database Session، HTTP Connection و Fileها باید با Context Manager به‌شکل امن باز و بسته شوند.
- تنظیمات حساس و محیطی (`.env` شامل `LLM_API_KEY`، `DATABASE_URL`، `REDIS_URL`، `MODEL_NAME`) باید با `pydantic-settings` مدیریت شوند.
- Logging، Timing و Tracing با Decorator از منطق اصلی جدا می‌شوند.

## Connection to Existing Knowledge

الگوی مدیریت resource در [[Kotlin]] با `try / finally`:

```kotlin
val connection = connect()

try {
    connection.execute()
} finally {
    connection.close()
}
```

در [[Python]]، همین تضمین cleanup به‌صورت تمیزتر با `with` و [[Context Managers]] پیاده‌سازی می‌شود:

```python
with something:
    do_something()
```

## Practical Examples

ساختار پروژه `session_07`:

```text
session_07/
├── pyproject.toml
├── .env
└── src/
    └── payment_app/
        ├── __init__.py
        ├── main.py
        ├── config.py
        ├── exceptions.py
        ├── decorators.py
        └── transaction.py
```

### `exceptions.py`

```python
class PaymentError(Exception):
    """Base exception for payment errors."""


class InvalidAmountError(PaymentError):
    """Raised when payment amount is invalid."""


class InsufficientBalanceError(PaymentError):
    """Raised when balance is insufficient."""
```

### `.env` و `config.py`

```env
APP_NAME=Payment Service
ENVIRONMENT=development
PAYMENT_TIMEOUT=30
DEBUG=true
```

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    app_name: str = "Payment Service"
    environment: str = "development"
    payment_timeout: int = 30
    debug: bool = False

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
    )


settings = Settings()
```

### `decorators.py`

```python
from functools import wraps
from typing import Any, Callable


def log_execution(func: Callable[..., Any]) -> Callable[..., Any]:
    @wraps(func)
    def wrapper(*args: Any, **kwargs: Any) -> Any:
        print(f"[START] {func.__name__}")

        try:
            result = func(*args, **kwargs)
            print(f"[SUCCESS] {func.__name__}")
            return result

        except Exception as error:
            print(f"[ERROR] {func.__name__}: {error}")
            raise

    return wrapper
```

### `transaction.py`

```python
from contextlib import contextmanager
from collections.abc import Generator


@contextmanager
def transaction() -> Generator[None, None, None]:
    print("[TRANSACTION] BEGIN")

    try:
        yield

    except Exception:
        print("[TRANSACTION] ROLLBACK")
        raise

    else:
        print("[TRANSACTION] COMMIT")

    finally:
        print("[TRANSACTION] CLOSE")
```

### `main.py`

```python
from payment_app.config import settings
from payment_app.decorators import log_execution
from payment_app.exceptions import (
    InsufficientBalanceError,
    InvalidAmountError,
)
from payment_app.transaction import transaction


@log_execution
def process_payment(balance: float, amount: float) -> float:
    if amount <= 0:
        raise InvalidAmountError(
            "Payment amount must be greater than zero."
        )

    if amount > balance:
        raise InsufficientBalanceError(
            f"Insufficient balance: {balance}"
        )

    with transaction():
        print(f"Processing payment: {amount}")
        print(f"Timeout: {settings.payment_timeout}s")

        return balance - amount


def main() -> None:
    balance = 1000.0
    payments = [200.0, 0.0, 1500.0]

    for amount in payments:
        try:
            new_balance = process_payment(balance, amount)

        except InvalidAmountError as error:
            print(f"Invalid payment: {error}")

        except InsufficientBalanceError as error:
            print(f"Payment rejected: {error}")

        else:
            balance = new_balance
            print(f"New balance: {balance}")

        finally:
            print("-" * 40)


if __name__ == "__main__":
    main()
```

### خروجی اجرای برنامه

پرداخت موفق:

```text
[START] process_payment
[TRANSACTION] BEGIN
Processing payment: 200.0
Timeout: 30s
[TRANSACTION] COMMIT
[TRANSACTION] CLOSE
[SUCCESS] process_payment
New balance: 800.0
----------------------------------------
```

مبلغ نامعتبر:

```text
[START] process_payment
[ERROR] process_payment: Payment amount must be greater than zero.
Invalid payment: Payment amount must be greater than zero.
----------------------------------------
```

موجودی ناکافی:

```text
[START] process_payment
[ERROR] process_payment: Insufficient balance: 800.0
Payment rejected: Insufficient balance: 800.0
----------------------------------------
```

## Production Considerations

- همیشه پس از لاگ کردن خطا داخل Decorator یا انجام `ROLLBACK` داخل Context Manager، خطا را با `raise` دوباره منتشر کن تا failure به شکل خاموش بلعیده نشود.
- از `extra="ignore"` در `SettingsConfigDict` برای نادیده گرفتن متغیرهای محیطی اضافی در محیط‌های استقرار استفاده کن.
- تمام کلیدهای API و تنظیمات محیطی را در `.env` / Environment Variables نگه دار، نه داخل کد.

## Common Mistakes

- استفاده از `Exception` عمومی به‌جای تعریف سلسله‌مراتب Custom Exception.
- فراموش کردن `@wraps(func)` در Decorator که باعث از بین رفتن `__name__` و `__doc__` تابع اصلی می‌شود.
- بلعیدن خطا در بلوک `except` داخل Decorator یا Context Manager بدون `raise` مجدد.
- parsing دستی متغیرهای محیطی با `os.getenv()` به‌جای استفاده از `pydantic-settings`.

## Exercises

پروژه کوچک **Payment Service** با پوشش هم‌زمان Custom Exceptions، `try / except / else / finally`، Context Manager (`transaction`)، Decorator (`log_execution` با `functools.wraps`) و تنظیمات با `.env` و `pydantic-settings`.

قدم بعدی پیشنهادی برای تثبیت مفهوم Context Manager: پیاده‌سازی یک Context Manager ساده بدون `@contextmanager` و فقط با متدهای `__enter__` و `__exit__`.

## My Answers and Review

- در این گفتگو ابتدا تمرین کامل توسط منتور طراحی و حل شد.
- سپس کاربر اعلام کرد که کد Decorator (`log_execution`) و مفهوم Context Manager را عمیقاً متوجه نشده است؛ بنابراین هر دو مفهوم قدم‌به‌قدم (نحوه جایگزینی تابع با `wrapper`، دلیل `*args`/`**kwargs`، نقش `@wraps`، مقایسه با `try/finally` در Kotlin و نقش `yield` در `@contextmanager`) باز و توضیح داده شدند.
- **Status (در زمان چت اولیه):** `PRACTICING — 7/10` (نیازمند تمرین/مرور بیشتر روی Decorator و ساخت Context Manager با `__enter__` و `__exit__` پیش از `COMPLETED`).
- **Synced Status (`PROGRESS.md`):** `COMPLETED` (confidence `8/10`).

## Key Takeaways

- Decorator یعنی گرفتن یک تابع و چسباندن رفتار اضافه به آن بدون تغییر منطق اصلی.
- Context Manager یعنی شروع resource → استفاده → پایان و cleanup تضمین‌شده.
- `yield` در `@contextmanager` مرز بین setup و cleanup است.
- `pydantic-settings` مدیریت و تبدیل نوع متغیرهای `.env` را تمیز و امن می‌کند.

## Review Questions

1. اگر در Decorator از `@wraps(func)` استفاده نکنیم چه مشکلی پیش می‌آید؟
2. چرا در `wrapper` از `*args` و `**kwargs` استفاده می‌کنیم؟
3. در `@contextmanager`، کد قبل از `yield` و کد بعد از `yield` هرکدام چه زمانی اجرا می‌شوند؟
4. چرا در بلوک `except` مربوط به `transaction()` بعد از `ROLLBACK` دستور `raise` می‌نویسیم؟
5. تفاوت `os.getenv()` با `pydantic-settings` در مدیریت تنظیمات پروژه چیست؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_06_modules_packages_uv]]
- [[Session_08_async_python_asyncio]]
