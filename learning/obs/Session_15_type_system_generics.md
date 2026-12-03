---
title: "Session 15 — Python Type System & Generics"
session: 15
phase: "Phase 1 — Python & Backend"
type: learning-session
status: practicing
aliases:
  - "Session 15"
  - "Python Type System & Generics"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_14_redis_basics_caching]]"
next: "[[Session_16_packaging_project_structure]]"
tags:
  - ai-learning
  - session
  - python
  - typing
  - generics
  - pydantic
  - fastapi
  - dataclasses
---

# Session 15 — Python Type System & Generics

## Learning Objectives

- درک عمیق [[Generics|TypeVar]] و [[Generics|Generic]] برای نوشتن کلاس‌ها و توابع قابل استفاده مجدد با Typeهای مختلف
- ساخت مدل Generic `Result[T]` هم با [[Dataclasses|dataclass]] و هم با [[Pydantic]] `BaseModel`
- تفکیک دقیق کاربرد `dataclass` از `BaseModel` در طراحی Generic Models برای [[FastAPI]]
- درک دقیق تفاوت `self` و `cls` و کاربرد `@classmethod` در [[Python]]
- شناخت ضعف طراحی `Result(data, error)` و بهبود آن با جداسازی `Success[T]` و `Failure` با `Literal`

## Concepts

### 1. TypeVar و توابع Generic

در [[Python]]، با [[Generics|TypeVar]] یک متغیر نوع (Type Variable) تعریف می‌کنیم که مثل یک placeholder برای Type عمل می‌کند و توسط [[Pyright]] از روی ورودی استنباط (infer) می‌شود:

```python
from typing import TypeVar

T = TypeVar("T")


def first(items: list[T]) -> T:
    return items[0]
```

- `first([1, 2, 3])` ← خروجی از نوع `int`
- `first(["a", "b", "c"])` ← خروجی از نوع `str`

### 2. کلاس‌های Generic (`Generic[T]`)

برای ساخت یک کلاس Generic که Type آن از بیرون مشخص می‌شود:

```python
from typing import Generic, TypeVar

T = TypeVar("T")


class ApiResponse(Generic[T]):
    def __init__(self, data: T):
        self.data = data
```

استفاده: `ApiResponse[str]("success")` یا `ApiResponse[int](200)`.

### 3. کالبدشکافی خط‌به‌خط `Result[T]` با `dataclass`

```python
from dataclasses import dataclass
from typing import Generic, TypeVar

T = TypeVar("T")


@dataclass
class Result(Generic[T]):
    data: T | None = None
    error: str | None = None

    @classmethod
    def success(cls, data: T) -> "Result[T]":
        return cls(data=data)

    @classmethod
    def failure(cls, error: str) -> "Result[T]":
        return cls(error=error)
```

خلاصه سینتکس‌ها:
- `@dataclass`: دکوراتوری که boilerplate کلاس داده (`__init__` و...) را خودکار تولید می‌کند.
- `T = TypeVar("T")`: ساخت متغیر نوع به نام `T`.
- `class Result(Generic[T])`: کلاس `Result` یک Generic Type وابسته به `T` است.
- `data: T | None = None`: فیلد `data` از نوع Unionِ `T` یا `None` با مقدار پیش‌فرض `None`.
- `@classmethod`: متد متعلق به خود کلاس است (نه یک instance خاص) و پارامتر اول آن `cls` است.
- `-> "Result[T]"`: Forward Reference (داخل رشته) چون در زمان تعریف متد، کلاس `Result` هنوز به‌طور کامل در scope در دسترس نیست.
- `return cls(data=data)`: ساخت instance جدید از کلاس (`cls` یعنی `Result` یا هر subclass آن).

### 4. تفاوت `self` و `cls`

| ویژگی | `self` | `cls` |
|---|---|---|
| اشاره به | Instance فعلی (شیء) | خود Class |
| معادل در [[Kotlin]] | `this` | خود `ClassName` در بافت class-level/static |
| استفاده معمول | Instance method | `@classmethod` |
| دسترسی به | `self.name` | `cls.count` |
| ساخت instance (Factory) | معمولاً نه | بله (`cls(...)`) |

مثال:

```python
class User:
    count = 0

    def __init__(self, name: str):
        self.name = name
        User.count += 1

    def instance_method(self):
        print(self.name)

    @classmethod
    def get_count(cls):
        return cls.count
```

چرا `cls(...)` بهتر از `User(...)` در `@classmethod` است؟ چون اگر کلاس `Admin(User)` از `User` ارث ببرد و `Admin.create_default()` را صدا بزنیم، `cls` برابر `Admin` خواهد بود و یک `Admin` ساخته می‌شود، نه `User`.

> نکته: `self` و `cls` کلمات رزروشده [[Python]] نیستند، بلکه قرارداد رایج و استاندارد هستند.

### 5. `dataclass` در برابر Pydantic `BaseModel` برای Generic

- **`@dataclass` + `Generic[T]`:** مناسب برای ساختار داده داخلی (Domain / Internal Data Structure)؛ validation جدی در Runtime انجام نمی‌دهد.
- **`BaseModel` + `Generic[T]`:** مدل معتبرسازی‌شده با قابلیت Validation، Parsing، Serialization، تولید [[JSON]] و سازگاری کامل با [[FastAPI]] و OpenAPI.

در [[Pydantic]] v2 برای ساخت Generic Model نیازی به `GenericModel` قدیمی نیست؛ همین `class Result(BaseModel, Generic[T]):` روش مدرن است.

```python
from typing import Generic, TypeVar
from pydantic import BaseModel

T = TypeVar("T")


class User(BaseModel):
    id: int
    name: str


class Result(BaseModel, Generic[T]):
    data: T | None = None
    error: str | None = None

    @classmethod
    def success(cls, data: T) -> "Result[T]":
        return cls(data=data)

    @classmethod
    def failure(cls, error: str) -> "Result[T]":
        return cls(error=error)
```

در این حالت [[Pydantic]] حتی برای ساختارهای تودرتو مانند `Result[list[User]]` تمام `dict`های ورودی را به `User` تبدیل و validate می‌کند:

```python
users = Result[list[User]](
    data=[
        {"id": 1, "name": "Javid"},
        {"id": 2, "name": "Ali"},
    ]
)
```

### 6. بهبود طراحی `Result` برای Production (`Success[T]` و `Failure`)

مدل تک‌کلاسه `Result(data: T | None = None, error: str | None = None)` یک ضعف طراحی دارد: اجازه می‌دهد همزمان هم `data` و هم `error` مقدار داشته باشند (`Result(data=user, error="something")`) یا هر دو `None` باشند (`Result()`).

راه‌حل دقیق‌تر برای Production جداسازی دو حالت با `Literal` است (نزدیک به Algebraic Data Types / Discriminated Unions):

```python
from typing import Generic, Literal, TypeVar
from pydantic import BaseModel

T = TypeVar("T")


class Success(BaseModel, Generic[T]):
    ok: Literal[True] = True
    data: T


class Failure(BaseModel):
    ok: Literal[False] = False
    error: str
```

## Why It Matters

در Backend و [[AI Engineering]] پاسخ‌های متنوعی داریم (`User`، `ChatResponse`، `EmbeddingResponse`، `ToolResult`، `Document`). با Genericها یک wrapper عمومی مثل `Result[ChatResponse]` یا `ApiResponse[LLMResponse]` می‌سازیم و بدون تکرار کد، Type Safety و Validation را برای همه آن‌ها حفظ می‌کنیم.

## Connection to Existing Knowledge

- `def first(items: list[T]) -> T` در Python معادل `fun <T> first(items: List<T>): T` در [[Kotlin]] است.
- `class Result(Generic[T])` شبیه `class Result<T>(val data: T?)` در [[Kotlin]] است.
- `self` ≈ `this` در Kotlin و `cls` ≈ خود کلاس در بافت static/class-level.
- برخلاف Kotlin، Type Annotationها در Python به‌تنهایی در Runtime جلوی ارسال مقدار اشتباه را نمی‌گیرند؛ این کار یا با Static Analysis ([[Pyright]]) انجام می‌شود یا در Runtime با Pydantic.

## Practical Examples

### استفاده از `Result[User]` در FastAPI

```python
from typing import Generic, TypeVar
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

T = TypeVar("T")


class Result(BaseModel, Generic[T]):
    data: T | None = None
    error: str | None = None


class User(BaseModel):
    id: int
    name: str


@app.get(
    "/users/{user_id}",
    response_model=Result[User],
)
async def get_user(user_id: int):
    user = User(
        id=user_id,
        name="Javid",
    )

    return Result[User](data=user)
```

خروجی API:

```json
{
  "data": {
    "id": 1,
    "name": "Javid"
  },
  "error": null
}
```

### مثال برای AI Backend

```python
class ChatResponse(BaseModel):
    answer: str
    tokens: int

# استفاده: Result[ChatResponse]
```

## Production Considerations

- اگر `Result[T]` قرار است بخشی از API Contract (مثلاً `response_model` در [[FastAPI]]) باشد، استفاده از `BaseModel, Generic[T]` بر `dataclass` ارجح است.
- برای جلوگیری از وضعیت‌های مبهم (داشتن همزمان `data` و `error` یا نبودن هیچ‌کدام)، مدل‌های جداگانه `Success[T]` و `Failure` با فیلد تمیزدهنده (`ok: Literal[True]` / `Literal[False]`) طراحی کن.
- در `@classmethod`های Factory همیشه از `cls(...)` به‌جای نام مستقیم کلاس استفاده کن تا با ارث‌بری (subclassing) درست کار کند.

## Common Mistakes

- قاطی‌کردن سه مفهوم `T` (Type)، `self` (Instance) و `cls` (Class).
- استفاده از `GenericModel` قدیمی در Pydantic v2 به‌جای ارث‌بری مستقیم از `(BaseModel, Generic[T])`.
- فرض اینکه `dataclass` مثل `BaseModel` در زمان اجرا ورودی‌ها را validate و parse می‌کند.
- اجازه دادن به وضعیت نامعتبر در `Result` (هم `data` و هم `error` همزمان مقدار بگیرند).

## Exercises

ساخت یک کلاس Generic به نام `Result[T]` که بتواند نتیجه موفق یا خطادار یک عملیات (`Result[int]`، `Result[str]`، `Result[Payment]`) را نگه دارد، حداقل با API زیر:
- `Result.success(data)`
- `Result.failure(error)`
و بررسی استنباط Typeها با [[Pyright]].

## My Answers and Review

- کاربر از منتور خواست تمرین را حل کند، سپس درباره خط‌به‌خط سینتکس کد، علت استفاده از `dataclass` به‌جای `BaseModel`، و تفاوت `self` و `cls` سؤال پرسید.
- سپس کاربر خواست کل مبحث دوباره با Pydantic `BaseModel` آموزش داده شود که منتور آن را با مثال‌های `User`، `Result[list[User]]`، FastAPI `response_model` و `Success`/`Failure` توضیح داد.
- **Status:** `PRACTICING` (طبق نظر منتور در پایان جلسه، هنوز `COMPLETED` نیست و نیاز به یک مرحله عملی با Generic + Pydantic + FastAPI + Literal + Union/Discriminated Union دارد).

## Key Takeaways

- `T = TypeVar("T")` و `class Result(Generic[T])` اجازه می‌دهند یک کلاس را برای Typeهای مختلف بنویسیم.
- `T` یعنی Type، `self` یعنی Instance فعلی، و `cls` یعنی خود Class در `@classmethod`.
- در Pydantic v2 از `class Result(BaseModel, Generic[T]):` استفاده می‌شود و برای API Contractها در FastAPI مناسب‌تر از `dataclass` است.
- جداسازی `Success[T]` و `Failure` با `Literal` از حالت‌های نامعتبر جلوگیری می‌کند.

## Review Questions

1. تفاوت دقیق `T`، `self` و `cls` در `class Result(BaseModel, Generic[T])` چیست؟
2. چرا استفاده از `return cls(data=data)` در `@classmethod` بهتر از `return Result(data=data)` است؟
3. چه زمانی برای یک کلاس Generic از `dataclass` و چه زمانی از Pydantic `BaseModel` استفاده می‌کنیم؟
4. طراحی `Result(data: T | None = None, error: str | None = None)` چه ضعفی دارد و چگونه با `Success[T]` و `Failure` حل می‌شود؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_04_type_hints_pyright]]
- [[Session_13_dataclasses_domain_models]]
- [[Session_14_redis_basics_caching]]
- [[Session_16_packaging_project_structure]]
