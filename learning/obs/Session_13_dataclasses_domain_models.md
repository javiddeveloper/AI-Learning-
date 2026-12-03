---
title: "Session 13 — Python dataclass & Domain Models"
session: 13
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 13"
  - "Python dataclass & Domain Models"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_12_pydantic_advanced]]"
next: "[[Session_14_redis_basics_caching]]"
tags:
  - ai-learning
  - session
  - python
  - dataclasses
  - domain-models
  - pydantic
  - backend
---

# Session 13 — Python dataclass & Domain Models

## Learning Objectives

- درک کاربرد [[Dataclasses|dataclass]] برای ساخت مدل‌های دامنه (Domain Models) در [[Python]]
- شناخت Dunder Methods پایه‌ای که `dataclass` تولید می‌کند (`__init__`، `__repr__`، `__eq__`)
- ساخت مدل‌های غیرقابل تغییر با `@dataclass(frozen=True)`
- مدیریت امن مقدار پیش‌فرض mutable با `field(default_factory=list)`
- تفکیک دقیق کاربرد `dataclass` از [[Pydantic]] `BaseModel` در Backend و [[AI Engineering]]

## Concepts

### 1. `dataclass` چیست و Dunder Methods چه هستند؟

`@dataclass` قابلیت داخلی [[Python]] برای ساخت کلاس‌های نگه‌دارنده داده (Data Container) بدون boilerplate است. به‌جای نوشتن دستی `__init__`:

```python
from dataclasses import dataclass


@dataclass
class User:
    id: int
    name: str
    age: int
```

Python به‌صورت خودکار متدهای خاص موسوم به **Dunder Methods** (Double Underscore) را تولید می‌کند:
- **`__init__`:** هنگام ساخت object اجرا می‌شود و فیلدها را مقداردهی می‌کند (`User("Javid", 30)`).
- **`__repr__`:** نمایش خوانا از object تولید می‌کند (`User(name='Javid', age=30)`) به‌جای نمایش پیش‌فرض غیرمفید `<__main__.User object at 0x...>`. این موضوع برای debugging و logging بسیار مفید است.
- **`__eq__`:** مقایسه برابری دو object (`user1 == user2`) را ممکن می‌کند.

### 2. Default Values و `frozen=True` (Immutability)

مقدار پیش‌فرض ساده:

```python
@dataclass
class User:
    name: str
    age: int = 18
```

مدل غیرقابل تغییر (Immutable):

```python
@dataclass(frozen=True)
class Money:
    amount: int
    currency: str
```

پس از ساخت `money = Money(amount=100, currency="USD")`, تغییر فیلد (`money.amount = 200`) مجاز نیست.

### 3. Mutable Defaults با `field(default_factory=...)`

برای فیلدهایی که مقدار پیش‌فرض mutable دارند (مثل `list`) نباید نوشت `items: list[str] = []`؛ بلکه باید از `field(default_factory=list)` استفاده کرد:

```python
from dataclasses import dataclass, field


@dataclass
class ShoppingCart:
    items: list[str] = field(default_factory=list)
```

### 4. مقایسه `dataclass` در برابر `Pydantic`

| ویژگی | `dataclass` | `Pydantic` |
|---|---|---|
| Data container | ✅ | ✅ |
| Runtime validation | ❌ | ✅ |
| JSON parsing | ❌ | ✅ |
| API Request/Response | معمولاً ❌ | ✅ |
| Serialization | محدودتر | عالی |
| Type checking | با [[Pyright]] | با [[Pyright]] |
| سبک و ساده | ✅ | کمی سنگین‌تر |
| Domain objects | ✅ | ممکن است |
| External input | معمولاً نه | ✅ |

مثال تفاوت در زمان اجرا: برای ورودی `{"name": "Javid", "age": "30"}`، [[Pydantic]] مقدار `"30"` را به `int` تبدیل/اعتبارسنجی می‌کند؛ اما در `dataclass` اگر `User(name="Javid", age="30")` بسازیم، Python در Runtime جلوی آن را نمی‌گیرد و Type Hint فقط به ابزارهای Static Analysis مثل [[Pyright]] کمک می‌کند.

## Why It Matters

در سیستم‌های Backend و [[AI Engineering]]، [[Pydantic]] برای مرز سیستم (API، [[JSON]]، ورودی خارجی) ایده‌آل است؛ اما درون Business Logic همیشه به سربار Validation مربوط به HTTP و JSON نیاز نداریم. در این لایه `dataclass` سبک‌تر، ساده‌تر و مناسب‌تر برای Domain Model است:

```text
HTTP JSON
   ↓
Pydantic (Validation / External Data)
   ↓
Validated Data
   ↓
Dataclass (Domain / Internal Data)
   ↓
Business Logic
```

## Connection to Existing Knowledge

- `@dataclass` در [[Python]] از نظر هدف و مفهوم به `data class` در [[Kotlin]] نزدیک است (البته جایگزین کامل آن نیست).
- `@dataclass(frozen=True)` نزدیک به `data class` با فیلدهای `val` در [[Kotlin]] است:

```kotlin
data class Money(
    val amount: Int,
    val currency: String
)
```

## Practical Examples

### مثال تفکیک API Model و Domain Model (سفارش غذا)

```python
from dataclasses import dataclass
from pydantic import BaseModel


class CreateOrderRequest(BaseModel):
    restaurant_id: int
    amount: int


@dataclass
class Order:
    restaurant_id: int
    amount: int
```

### حل تمرین Session 13 — سیستم ساده Payment

```python
from dataclasses import dataclass
from pydantic import BaseModel


class CreatePaymentRequest(BaseModel):
    amount: int
    currency: str


@dataclass(frozen=True)
class Money:
    amount: int
    currency: str


@dataclass
class Payment:
    amount: int
    currency: str
    status: str = "pending"


def create_payment(request: CreatePaymentRequest) -> Payment:
    money = Money(
        amount=request.amount,
        currency=request.currency,
    )

    return Payment(
        amount=money.amount,
        currency=money.currency,
    )
```

خروجی نمونه (برای `amount=100`, `currency="USD"`):

```text
Payment(amount=100, currency='USD', status='pending')
```

## Production Considerations

- از Pydantic در مرزهای ورود و خروج سیستم (HTTP Request/Response، خروجی [[LLM]]، ورودی‌های خارجی) و از `dataclass` برای مدل‌های سبک داخلی در Business Logic استفاده کن (به‌عنوان قاعده عملی، نه قانون مطلق).
- برای Value Objectهایی مانند `Money` که نباید پس از ساخت تغییر کنند، از `@dataclass(frozen=True)` استفاده کن.
- برای فیلدهای مجموعه‌ای با مقدار پیش‌فرض، همیشه از `field(default_factory=...)` استفاده کن.

## Common Mistakes

- استفاده از مقدار پیش‌فرض mutable مستقیم مانند `items: list[str] = []` در `dataclass` به‌جای `field(default_factory=list)`.
- انتظار Runtime Validation از `dataclass` صرفاً به خاطر داشتن [[Type Hints]].
- استفاده از `dataclass` به‌طور مستقیم به‌جای `Pydantic` برای دریافت داده خام از API خارجی.

## Exercises

طراحی یک سیستم ساده Payment شامل:
1. مدل ورودی Pydantic با نام `CreatePaymentRequest` (`amount: int`، `currency: str`)
2. مدل دامنه `Payment` با `dataclass` (`amount`، `currency`، `status = "pending"`)
3. مدل غیرقابل تغییر `Money` با `@dataclass(frozen=True)` (`amount`، `currency`)
4. تابع `create_payment(request: CreatePaymentRequest) -> Payment` برای تبدیل مدل API به مدل دامنه

## My Answers and Review

- کاربر درباره معنای `__init__` و `__repr__` سؤال پرسید و منتور مفهوم Dunder Methods (`__init__`، `__repr__`، `__eq__`) را توضیح داد.
- سپس کاربر خواست تمرین توسط منتور حل شود و جلسه `COMPLETED` ثبت شود.
- **Status:** `COMPLETED` (پوشش `dataclass`، `frozen=True`، `field(default_factory=...)`، `__init__`/`__repr__`، مقایسه با Pydantic و تبدیل API Model به Domain Model).

## Key Takeaways

- `@dataclass` ساخت Data Object را ساده می‌کند و `__init__` و `__repr__` را خودکار تولید می‌کند.
- `@dataclass(frozen=True)` مدل Immutable می‌سازد.
- `field(default_factory=list)` روش امن برای mutable default است.
- قاعده عملی: داده خارجی ← Pydantic ← منطق دامنه ← `dataclass`.

## Review Questions

1. `__init__` و `__repr__` در یک کلاس `dataclass` چه نقشی دارند؟
2. چرا در `dataclass` نباید `items: list[str] = []` نوشت و راه درست چیست؟
3. `@dataclass(frozen=True)` چه رفتاری ایجاد می‌کند و چه زمانی مفید است؟
4. اگر به یک `dataclass` با فیلد `age: int` مقدار `"30"` بدهیم، در زمان اجرا چه اتفاقی می‌افتد؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_05_dataclasses_pydantic_orm]]
- [[Session_12_pydantic_advanced]]
