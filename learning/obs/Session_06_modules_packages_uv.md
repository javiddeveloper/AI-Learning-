---
title: "Session 06 — Modules, Packages & uv"
session: 6
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 06"
  - "Modules, Packages & uv"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_05_dataclasses_pydantic_orm]]"
next: "[[Session_07_exceptions_context_managers_decorators_config]]"
tags:
  - ai-learning
  - session
  - python
  - modules
  - packages
  - uv
  - pyproject
  - backend
---

# Session 06 — Modules, Packages & uv

## Learning Objectives

- سازمان‌دهی پروژه [[Python]] با ساختار استاندارد `src` layout
- درک تفاوت [[Modules & Packages|Module]] و [[Modules & Packages|Package]] و نقش `__init__.py` و `__all__`
- استفاده درست از Absolute Import و Relative Import و جلوگیری از Circular Dependency
- تسلط بر workflow مدرن مدیریت محیط و وابستگی با [[uv]]، `pyproject.toml` و `uv.lock`
- درک دقیق تفاوت `pip + requirements.txt` با `uv + pyproject.toml + uv.lock`

## Concepts

### 1. Modules، Packages و `src` Layout

در ساختار پروژه این جلسه:

```text
session_06/
├── pyproject.toml
├── README.md
├── uv.lock
└── src/
    └── payment_app/
        ├── __init__.py
        ├── main.py
        ├── models/
        │   ├── __init__.py
        │   └── payment.py
        └── services/
            ├── __init__.py
            └── payment_service.py
```

- **Module:** هر فایل `.py` یک ماژول است (`payment.py`، `payment_service.py`، `main.py`).
- **Package:** پوشه‌هایی که ماژول‌ها را گروه‌بندی می‌کنند (`payment_app/`، `models/`، `services/`).
- **`__init__.py`:** برای پکیج‌ها استفاده می‌شود و می‌تواند API سطح پکیج را با `__all__` کنترل کند. اگر نیازی به export در سطح root پکیج نباشد، بهتر است importها explicit بمانند.

### 2. Absolute Import در برابر Relative Import

- **Absolute Import** (برای import بین پکیج‌ها، مثل داخل `payment_service.py`):

```python
from payment_app.models.payment import Payment
```

- **Relative Import** (منطقی برای داخل همان پکیج، مثل `models/__init__.py`):

```python
from .payment import Payment

__all__ = ["Payment"]
```

### 3. Circular Dependency

جهت وابستگی باید یک‌طرفه بماند:

```text
main
 ├── models
 └── services
       ↓
     models
```

`payment_service` به `Payment` وابسته است، اما `Payment` هیچ وابستگی به `payment_service` ندارد؛ بنابراین Circular Dependency رخ نمی‌دهد.

### 4. `pyproject.toml`، `uv.lock` و `uv`

- **`pyproject.toml`:** مرکز تعریف metadata پروژه، نسخه Python، dependencyها، dev dependencyها (`[dependency-groups]`)، تنظیمات build و تنظیمات ابزارها. می‌گوید: *چه چیزی می‌خواهم؟*
- **`uv.lock`:** نسخه‌های دقیق کل dependency graph (شامل transitive dependencies) را ثبت می‌کند. می‌گوید: *دقیقاً چه نسخه‌هایی resolve شده‌اند؟*
- **`uv`:** ابزار یکپارچه برای مدیریت کل workflow:
  - Python version management
  - Virtual environment (`.venv`)
  - Dependency management & resolution
  - Locking (`uv.lock`)
  - Package installation (`uv add`, `uv sync`)
  - Running commands (`uv run`)

### 5. مقایسه `pip + requirements.txt` با `uv + pyproject.toml + uv.lock`

نکته کلیدی: `uv` و `requirements.txt` در دو سطح متفاوت هستند؛ مقایسه درست `pip + requirements.txt` در برابر `uv + pyproject.toml + uv.lock` است.

| موضوع | `pip + requirements.txt` | `uv + pyproject.toml` |
|---|---|---|
| نصب package | `pip install` | `uv add` / `uv sync` |
| Virtual Environment | `python -m venv` | `uv` |
| تعریف پروژه | محدود | `pyproject.toml` |
| Dependency declaration | `requirements.txt` | `pyproject.toml` |
| Locking | workflow جداگانه | `uv.lock` |
| اجرای پروژه | `python` | `uv run` |
| مدیریت Python | جدا | `uv` |
| سرعت | معمولی | بسیار سریع |
| Dev dependencies | معمولاً فایل/روش جدا | `dependency-groups` |
| Modern Python workflow | قدیمی‌تر | مدرن‌تر |

مشکل `requirements.txt`: معمولاً فقط dependencyهای مستقیم (یا خروجی `pip freeze`) را نگه می‌دارد و مدیریت کامل dependency graph و reproducibility به workflowهای جداگانه نیاز دارد. برای نمونه، `fastapi` خودش وابسته به `starlette`، `pydantic` و `typing-extensions` است و `httpx` به `httpcore` و `certifi` وابسته است.

## Why It Matters

در پروژه‌های Backend، [[FastAPI]]، [[PostgreSQL]] و [[Docker]]، داشتن ساختار ماژولار بدون Circular Dependency و محیط reproducible با `pyproject.toml` + `uv.lock` پایه اصلی توسعه تیمی و استقرار مطمئن در Production است.

## Connection to Existing Knowledge

تشبیه به [[Kotlin|Android]] و Gradle (از نظر mental model):

```text
Android:
build.gradle.kts → Dependencies → Gradle resolves versions → Gradle build

Modern Python:
pyproject.toml → Dependencies → uv resolves versions → uv.lock → uv sync / uv run
```

## Practical Examples

### `pyproject.toml`

```toml
[project]
name = "payment-app"
version = "0.1.0"
description = "Session 6 - Modules, Packages and uv"
requires-python = ">=3.12"
dependencies = []

[dependency-groups]
dev = [
    "pytest>=8.0",
    "ruff>=0.12",
    "pyright>=1.1",
]

[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[tool.setuptools.packages.find]
where = ["src"]
```

### `src/payment_app/models/payment.py`

```python
"""Payment domain model."""

from dataclasses import dataclass


@dataclass(frozen=True)
class Payment:
    """Represents a payment."""

    id: int
    amount: float
    currency: str

    def __post_init__(self) -> None:
        if self.amount <= 0:
            raise ValueError("Payment amount must be greater than zero.")

        if self.currency not in {"IRR", "USD", "EUR"}:
            raise ValueError("Unsupported currency.")
```

### `src/payment_app/services/payment_service.py`

```python
"""Payment-related business services."""

from payment_app.models.payment import Payment


def calculate_fee(payment: Payment) -> float:
    """Calculate a 2% payment fee."""
    return payment.amount * 0.02


def calculate_discount(
    payment: Payment,
    discount_percent: float = 5.0,
) -> float:
    """Calculate discount amount."""
    if not 0 <= discount_percent <= 100:
        raise ValueError("Discount must be between 0 and 100.")

    return payment.amount * (discount_percent / 100)
```

### `src/payment_app/main.py`

```python
"""Application entry point."""

from payment_app.models.payment import Payment
from payment_app.services.payment_service import (
    calculate_discount,
    calculate_fee,
)


def main() -> None:
    """Run the payment application."""
    payment = Payment(
        id=1,
        amount=1000.0,
        currency="IRR",
    )

    fee = calculate_fee(payment)
    discount = calculate_discount(payment, 10)

    final_amount = payment.amount + fee - discount

    print(f"Payment ID: {payment.id}")
    print(f"Amount: {payment.amount:.2f} {payment.currency}")
    print(f"Fee: {fee:.2f} {payment.currency}")
    print(f"Discount: {discount:.2f} {payment.currency}")
    print(f"Final amount: {final_amount:.2f} {payment.currency}")


if __name__ == "__main__":
    main()
```

### اجرای پروژه با `uv`

```bash
uv sync
uv run python -m payment_app.main
```

خروجی:

```text
Payment ID: 1
Amount: 1000.00 IRR
Fee: 20.00 IRR
Discount: 100.00 IRR
Final amount: 920.00 IRR
```

### مقایسه دستورات workflow قدیم و جدید

روش `pip`:

```bash
python -m venv .venv
source .venv/bin/activate
pip install fastapi httpx
pip freeze > requirements.txt
pip install -r requirements.txt
```

روش `uv`:

```bash
uv init
uv add fastapi
uv add httpx
uv sync
uv run python main.py
```

## Production Considerations

- استفاده از `src` layout برای جلوگیری از import تصادفی فایل‌های root پروژه و شبیه‌سازی بهتر محیط نصب‌شده.
- نگه‌داشتن `uv.lock` در پروژه و اجرای `uv sync` برای ساختن محیط کاملاً قابل تکرار (reproducible).
- انتخاب `Ruff` به عنوان ابزار اصلی lint/format در `dev` dependencies به‌جای اضافه کردن `black`.
- استفاده از `set` (`{"IRR", "USD", "EUR"}`) به‌جای `list` وقتی فقط membership check داریم.
- استفاده از `uv` همچنان سازگاری با پروژه‌های قدیمی دارای `requirements.txt` را حفظ می‌کند، اما برای پروژه‌های جدید استاندارد ما `pyproject.toml + uv.lock + uv` است.

## Common Mistakes

- مقایسه اشتباه `uv` با `requirements.txt` به‌عنوان دو رقیب مستقیم، در حالی که مقایسه درست `pip + requirements.txt` در برابر `uv + pyproject.toml + uv.lock` است.
- export کردن بی‌دلیل همه کلاس‌ها و توابع در `__init__.py` سطح root پکیج که باعث پیچیدگی import و ریسک Circular Dependency می‌شود.
- فراموش کردن `uv.lock` و تکیه صرف به rangeهای نسخه در `pyproject.toml` (مثل `httpx>=0.28`) که reproducibility را به خطر می‌اندازد.

## Exercises

بازنویسی و بررسی تمرین Session 6 به شکل production-oriented با `src` layout (`payment_app` شامل `models`، `services`، `main`)، `pyproject.toml`، `uv.lock` و اجرای آن با `uv sync` و `uv run python -m payment_app.main`.

## My Answers and Review

- در این گفتگو، کاربر درخواست کرد تمرین Session 6 یک بار دیگر از صفر با رویکرد production-oriented حل شود و همچنین مقایسه کامل `uv` با `requirements.txt` توضیح داده شود.
- نسخه قبلی کاربر از نظر یادگیری درست بود و نسخه جدید چند بهبود عملی داشت: استفاده از `uv sync` و `uv.lock`، نگه داشتن importهای explicit در `payment_app/__init__.py` و استفاده از `set` برای چک کردن `currency`.
- **Status:** `COMPLETED` — Confidence: `9/10` (ثبت‌شده در GitHub در پایان جلسه).

## Key Takeaways

- `requirements.txt` = لیست dependencyها برای نصب.
- `pyproject.toml` = تعریف پروژه + dependency requirements + configuration.
- `uv.lock` = نسخه‌های دقیق کل dependency graph.
- `uv` = ابزار مدیریت کل workflow (`pyproject.toml` + `uv.lock` + `.venv`).
- جهت وابستگی بین لایه‌ها باید یک‌طرفه بماند تا Circular Dependency ایجاد نشود.

## Review Questions

1. تفاوت `pyproject.toml` و `uv.lock` در مدیریت وابستگی‌ها چیست؟
2. چرا مقایسه `uv` با `requirements.txt` به‌تنهایی دقیق نیست؟
3. چه زمانی استفاده از Relative Import منطقی است و چه زمانی Absolute Import بهتر است؟
4. چرا `src` layout در پروژه‌های Production ترجیح داده می‌شود؟
5. چگونه از ایجاد Circular Dependency بین `models` و `services` جلوگیری کنیم؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_05_dataclasses_pydantic_orm]]
- [[Session_07_exceptions_context_managers_decorators_config]]
