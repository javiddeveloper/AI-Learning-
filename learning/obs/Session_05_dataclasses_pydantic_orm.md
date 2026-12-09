---
title: "Session 05 — Dataclasses, Pydantic & ORM Models"
session: 5
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 05"
  - "Dataclasses, Pydantic & ORM Models"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_04_type_hints_pyright]]"
next: "[[Session_06_modules_packages_uv]]"
tags:
  - ai-learning
  - session
  - python
  - dataclasses
  - pydantic
  - sqlalchemy
  - orm
  - backend
---

# Session 05 — Dataclasses, Pydantic & ORM Models

## Learning Objectives

- تفکیک دقیق سه مدل رایج در [[Python]] Backend: [[Dataclasses|dataclass]]، [[Pydantic]] `BaseModel` و [[SQLAlchemy]] ORM Model
- درک مسئولیت هر مدل در معماری لایه‌ای (API Boundary، Domain / Business Logic و Database Persistence)
- طراحی جریان تبدیل داده از ورودی [[JSON]] به مدل اعتبارسنجی‌شده، مدل دامنه و مدل دیتابیس
- شناخت تفاوت API قدیمی و جدید در Pydantic (`@validator` در برابر `field_validator`) و SQLAlchemy (`declarative_base` در برابر `DeclarativeBase` و `Mapped`)

## Concepts

### 1. تفکیک سه ابزار اصلی

| ابزار | مسئولیت اصلی | معادل ذهنی تقریبی |
|---|---|---|
| `dataclass` | نگهداری داده در Python | ساده‌تر از Kotlin `data class` |
| `Pydantic BaseModel` | Validation + Serialization | `data class` + validation boundary |
| `SQLAlchemy ORM Model` | Persistence در Database | Entity / ORM Model |

قانون ساده برای تفکیک مسئولیت‌ها:
- **[[Pydantic]]:** داده‌ای که وارد یا خارج سیستم می‌شود.
- **[[Dataclasses|Dataclass]]:** داده‌ای که داخل Python application می‌چرخد.
- **[[SQLAlchemy]] Model:** داده‌ای که با Database ارتباط دارد.

### 2. Dataclass

`dataclass` برای ساختن objectهای داده‌ای با boilerplate کمتر است. Python خودش `__init__`، `__repr__`، `__eq__` و موارد دیگر را تولید می‌کند:

```python
from dataclasses import dataclass


@dataclass
class User:
    id: int
    name: str
    age: int

user = User(
    id=1,
    name="Javid",
    age=30,
)

print(user)
```

خروجی:

```text
User(id=1, name='Javid', age=30)
```

نکته مهم: `dataclass` خودش Runtime Validation انجام نمی‌دهد. کد زیر ممکن است برای Type Checker خطا داشته باشد، اما Python در زمان اجرا لزوماً جلوی آن را نمی‌گیرد:

```python
user = User(
    id="hello",
    name=123,
    age="wrong",
)
```

### 3. Pydantic BaseModel

`BaseModel` داده را در زمان اجرا (Runtime) بررسی و validate می‌کند:

```python
from pydantic import BaseModel


class User(BaseModel):
    id: int
    name: str
    age: int

user = User(
    id=1,
    name="Javid",
    age=30,
)
```

در صورت ارسال مقدار نامعتبر مانند `age="abc"`، [[Pydantic]] خطای Validation برمی‌گرداند:

```python
User(
    id=1,
    name="Javid",
    age="abc",
)
```

نکته: `BaseModel` در حالت پیش‌فرض **mutable** است (نه immutable)، مگر اینکه تنظیمات مربوطه (`frozen=True`) فعال شود.

### 4. SQLAlchemy ORM Model

برای Database Persistence در [[SQLAlchemy]] 2.x از `DeclarativeBase`، `Mapped` و `mapped_column` استفاده می‌شود:

```python
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]
    age: Mapped[int]
```

مسیر تبدیل داده به دیتابیس:

```text
Python Object
      ↓
SQLAlchemy
      ↓
PostgreSQL
```

### 5. جریان داده در معماری Production-Oriented

وقتی API یک JSON مانند `{"name": "Javid", "age": 30}` دریافت می‌کند:

```text
HTTP Request
     ↓
Pydantic Model
     ↓
Validation
     ↓
Domain / Application Logic (Dataclass)
     ↓
SQLAlchemy ORM Model
     ↓
PostgreSQL
```

## Why It Matters

در Backend و به‌خصوص [[FastAPI]]، یکی‌فرض‌کردن مدل API، مدل دامنه و مدل دیتابیس باعث coupling شدید و آسیب‌پذیری در مرز ورود داده می‌شود. در [[AI Engineering]] نیز خروجی [[LLM]] می‌تواند غیرقابل‌اعتماد باشد و باید پیش از ورود به Business Logic از مرز اعتبارسنجی Pydantic عبور کند:

```text
LLM
 ↓
JSON
 ↓
Pydantic Model
 ↓
Business Logic
```

## Connection to Existing Knowledge

- **`dataclass` در Python** از نظر ذهنی به `data class` در [[Kotlin]] نزدیک است:

```kotlin
data class User(
    val id: Int,
    val name: String,
    val age: Int
)
```

- **`Pydantic BaseModel`** شبیه `data class` به‌همراه یک لایه Runtime Validation Boundary است.
- **`SQLAlchemy ORM Model`** معادل Entity / ORM Model در اکوسیستم Java/Kotlin است.

## Practical Examples

در تمرین این جلسه یک سیستم پرداخت با جریان سه لایه طراحی شد:

```text
PaymentRequest (Pydantic)
      ↓
   validate
      ↓
Payment (Dataclass)
      ↓
PaymentModel (SQLAlchemy ORM)
      ↓
Database (SQLite in-memory simulation)
```

نمونه ورودی معتبر و نامعتبر در `main.py`:

```python
valid_request_data = {
    "amount": 250000.0,
    "currency": "irr",
    "description": "خرید کتاب از فروشگاه"
}

invalid_request_data = {
    "amount": -1000.0,
    "currency": "EUR",
    "description": "تست خطا"
}
```

## Production Considerations

- از **Pydantic v2** (`field_validator`) به‌جای API قدیمی v1 (`@validator`) استفاده کن.
- از **SQLAlchemy 2.x** (`DeclarativeBase`، `Mapped[T]` و `mapped_column()`) به‌جای `declarative_base()` و `Column()` قدیمی استفاده کن.
- برای مبلغ در سیستم‌های مالی و پرداخت، `float` مناسب نیست (خطای دقت اعشاری مانند `0.1 + 0.2`)؛ باید از `Decimal` یا ذخیره به‌صورت `int` در کوچک‌ترین واحد پول (مثلاً `250000 IRR`) استفاده کرد.
- قرار دادن متدهای تبدیل مثل `PaymentRequest.to_payment()` روی خود مدل‌ها برای پروژه آموزشی قابل قبول است، اما در Production بهتر است تبدیل بین لایه‌ها در یک **Service / Mapper** جداگانه انجام شود تا با رشد تعداد requestها و domain objectها، coupling مدل‌ها بالا نرود.

## Common Mistakes

- تصور اینکه `dataclass` در زمان اجرا type validation انجام می‌دهد.
- تصور اینکه `Pydantic BaseModel` به‌صورت پیش‌فرض immutable است؛ در حالت پیش‌فرض می‌توان فیلدهای آن را تغییر داد (`request.amount = 200`).
- استفاده از `@validator` (Pydantic v1) و `from sqlalchemy.ext.declarative import declarative_base` (SQLAlchemy قدیمی) در پروژه‌های جدید.
- استفاده از `Float` برای ذخیره مبلغ پرداخت در دیتابیس.

## Exercises

ساخت پروژه `session_05/` با فایل‌های `main.py`، `models.py` و `requirements.txt` (بدون FastAPI):
1. تعریف `Payment` به شکل `dataclass` با فیلدهای `id`، `amount`، `currency` و `status`.
2. تعریف `PaymentRequest` به شکل `Pydantic BaseModel` با فیلدهای `amount` (مثبت) و `currency` (فقط `IRR` یا `USD`).
3. تعریف `PaymentModel` به شکل `SQLAlchemy ORM Model`.
4. پیاده‌سازی flow تبدیل `PaymentRequest → Payment → PaymentModel` در `main.py` و چاپ هر سه object.

**تمرین اصلاحی پس از Review:**
اصلاح `models.py` با استفاده از:
- Pydantic v2 (`field_validator`)
- SQLAlchemy 2.x (`DeclarativeBase`, `Mapped`, `mapped_column`)
- `Decimal` برای `amount`

## My Answers and Review

**Implementation:** کاربر هر دو فایل `models.py` و `main.py` را نوشت و ارسال کرد. در کد ارسالی:
- `Payment` به‌صورت `dataclass` با متدهای دامنه‌ای (`__post_init__`، `get_display_amount`، `is_payable`، `mark_as_completed`، `mark_as_failed`) پیاده‌سازی شد.
- `PaymentRequest` با `BaseModel`، `Field(gt=0)`، validator برای `currency` و `amount` و متد `to_payment` نوشته شد.
- `PaymentModel` با `PaymentStatus(PyEnum)` و متدهای `from_payment` و `to_payment` ساخته شد و ذخیره و بازیابی آن با `sqlite:///:memory:` در `main.py` شبیه‌سازی شد.

**نقاط قوت در Review:**
- تفکیک درست سه لایه `Payment`، `PaymentRequest` و `PaymentModel`.
- درک صحیح جریان داده `JSON → Pydantic → Domain Object → ORM Model → Database`.
- استفاده درست از `__post_init__` و business behavior در `dataclass` و تست persistence با SQLite in-memory.

**چهار ایراد مهم برای اصلاح:**
1. کامنت `immutable (غیرقابل تغییر)` برای `BaseModel` نادرست است؛ در حالت پیش‌فرض mutable است.
2. استفاده از `@validator` که متعلق به Pydantic v1 است؛ باید با `field_validator` در Pydantic v2 جایگزین شود.
3. استفاده از `float` و `Column(Float)` برای مبلغ پرداخت؛ باید از `Decimal` یا integer در کوچک‌ترین واحد پول استفاده شود.
4. استفاده از syntax قدیمی SQLAlchemy (`declarative_base` و `Column`) به‌جای سبک 2.x (`DeclarativeBase`، `Mapped`، `mapped_column`).

**Status (در زمان چت اولیه):** `PRACTICING — 8.5/10` (نیازمند ارسال نسخه اصلاح‌شده `models.py` با Pydantic v2، SQLAlchemy 2.x و `Decimal` پیش از ثبت `COMPLETED`).

**Synced Status (`PROGRESS.md`):** `COMPLETED` (confidence `8.8/10`) — پیاده‌سازی و Review جریان پرداخت با Dataclass، Pydantic v2 و SQLAlchemy 2.x تکمیل شد.

## Key Takeaways

- `dataclass` برای مدل‌های داخلی دامنه و منطق برنامه مناسب است و validation خودکار ندارد.
- `Pydantic BaseModel` مرز ورود و خروج داده است و Runtime Validation و Serialization انجام می‌دهد.
- `SQLAlchemy ORM Model` مسئول نگاشت و ذخیره‌سازی داده در دیتابیس است.
- در سیستم‌های مالی از `Decimal` یا integer به‌جای `float` استفاده کن.
- برای پروژه‌های مدرن Python، استاندارد مسیر ما **Pydantic v2** و **SQLAlchemy 2.x** است.

## Review Questions

1. چرا نباید یک کلاس واحد را هم‌زمان برای API Request، منطق دامنه و جدول دیتابیس استفاده کرد؟
2. تفاوت اصلی `dataclass` و `Pydantic BaseModel` در زمان اجرا چیست؟
3. آیا `Pydantic BaseModel` به‌صورت پیش‌فرض immutable است؟
4. چرا استفاده از `float` برای مبلغ در سیستم پرداخت خطرناک است؟
5. چرا در معماری Production بهتر است تبدیل `PaymentRequest → Payment` در یک Mapper یا Service جداگانه باشد؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_04_type_hints_pyright]]
- [[Session_06_modules_packages_uv]]
- [[Session_11_pydantic_validation]]
- [[Session_13_dataclasses_domain_models]]
