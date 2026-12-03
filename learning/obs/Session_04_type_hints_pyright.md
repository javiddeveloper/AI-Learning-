---
title: "Session 04 — Type Hints & Pyright"
session: 4
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 04"
  - "Type Hints & Pyright"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_03_functions_and_modules]]"
next: "[[Session_05_dataclasses_pydantic_orm]]"
tags:
  - ai-learning
  - session
  - python
  - typing
  - pyright
  - static-analysis
  - backend
---

# Session 04 — Type Hints & Pyright

## Learning Objectives

- استفاده از Type Annotations برای مشخص‌کردن قرارداد ورودی و خروجی توابع
- شناخت nullable types، collection generics و `TypeVar`
- تعریف مقادیر محدود با `Literal` و ساختار Dictionary با `TypedDict`
- تعریف قرارداد تابع با `Callable` و قرارداد رفتاری با `Protocol`
- تفکیک Static Type Checking از Runtime Validation
- آشنایی عملی با [[Pyright]] و تنظیم آن در `pyproject.toml`

## Concepts

### 1. Type Annotations

در [[Python]] می‌توان نوع مورد انتظار پارامترها و مقدار بازگشتی را مشخص کرد:

```python
def add(a: int, b: int) -> int:
    return a + b
```

`a: int` و `b: int` نوع پارامترها و `-> int` نوع خروجی را annotation می‌کنند. برخلاف [[Kotlin]]، این annotationها به‌تنهایی در Runtime نوع ورودی را enforce نمی‌کنند.

### 2. Nullable Types و Union

```python
def find_user(user_id: int) -> str | None:
    if user_id == 1:
        return "Javid"
    return None
```

`str | None` یعنی خروجی یا رشته است یا `None`. از نظر ذهنی به `String?` در Kotlin نزدیک است. `A | B` نیز برای Union چند نوع استفاده می‌شود.

### 3. Collection Generics

```python
names: list[str] = ["Javid", "Ali"]
users: dict[int, str] = {1: "Javid", 2: "Ali"}
```

نوع اعضای collection مشخص می‌شود؛ مشابه `List<String>` و `Map<Int, String>` در Kotlin. در کد جدید، syntax مدرن `list[T]` و `dict[K, V]` به `List[T]` و `Dict[K, V]` قدیمی ترجیح دارد.

### 4. Generic و TypeVar

Generic اجازه می‌دهد نوع ورودی و خروجی تابع به هم وابسته بمانند:

```python
from typing import TypeVar

T = TypeVar("T")

def first(items: list[T]) -> T:
    if not items:
        raise ValueError("لیست خالی است!")
    return items[0]
```

اگر ورودی `list[int]` باشد، خروجی `int` است؛ اگر ورودی `list[str]` باشد، خروجی `str` خواهد بود. `T` یک نوع ثابت از پیش تعیین‌شده نیست؛ Type Checker آن را از محل استفاده استنباط می‌کند.

این پیاده‌سازی برای لیست خالی `ValueError` می‌دهد؛ بنابراین قرارداد تابع این است که یا لیست غیرخالی دریافت کند یا خطای مشخص‌شده را مدیریت کند.

### 5. Literal

`Literal` دامنه مقادیر مجاز را محدود می‌کند:

```python
from typing import Literal

PaymentStatus = Literal["pending", "success", "failed"]

status: PaymentStatus = "success"
```

مقدارهایی مانند `"cancelled"` با این قرارداد سازگار نیستند و Pyright باید آن‌ها را گزارش کند.

### 6. TypedDict

`TypedDict` شکل مورد انتظار یک Dictionary را برای Static Type Checker تعریف می‌کند:

```python
from typing import TypedDict

class User(TypedDict):
    id: int
    name: str
    active: bool

user: User = {"id": 10, "name": "Javid", "active": True}
```

دسترسی به کلید تعریف‌نشده یا مقداردهی با نوع ناسازگار، خطای قابل تشخیص برای Pyright است. اما `TypedDict` در زمان اجرا اعتبارسنجی ورودی انجام نمی‌دهد.

### 7. Callable

برای مشخص‌کردن امضای تابعی که به تابع دیگری پاس داده می‌شود:

```python
from collections.abc import Callable

def run_operation(
    operation: Callable[[float, float], float],
    a: float,
    b: float,
) -> float:
    return operation(a, b)
```

این قرارداد می‌گوید `operation` دو `float` می‌گیرد و یک `float` برمی‌گرداند. در تمرین، عملیات `add`، `multiply` و `divide` با این قرارداد استفاده شدند.

### 8. Protocol و Structural Typing

`Protocol` یک قرارداد رفتاری تعریف می‌کند. در Kotlin به interface شباهت دارد، اما سازگاری با آن بر اساس داشتن اعضای موردنیاز سنجیده می‌شود و الزاماً inheritance صریح لازم نیست.

```python
from typing import Protocol

class PaymentProcessor(Protocol):
    def process(self) -> bool:
        ...

class CardPayment:
    def process(self) -> bool:
        return True

class CashPayment:
    def process(self) -> bool:
        return True

def process_payment(processor: PaymentProcessor) -> bool:
    return processor.process()
```

هر دو کلاس بدون ارث‌بری مستقیم از `PaymentProcessor` با قرارداد سازگارند. کلاسی که فقط `pay()` داشته باشد و `process()` نداشته باشد، برای این پارامتر سازگار نیست.

### 9. Static Type Checking در برابر Runtime Validation

- **Pyright:** کد را بدون اجرای برنامه تحلیل می‌کند و ناسازگاری‌های type را هنگام توسعه پیدا می‌کند.
- **[[Pydantic]]:** داده را در زمان اجرای برنامه validate و در صورت نیاز parse می‌کند؛ برای مثال در مرز دریافت [[JSON]] از Client.
- این دو مکمل‌اند، نه جایگزین یکدیگر. Type Annotation به‌تنهایی ورودی نامعتبر شبکه را امن نمی‌کند.

جریان ذهنی:

```text
Development:
Source Code → Pyright → Static Type Diagnostics

Runtime:
Client JSON → Pydantic Validation → Application Logic
```

## Why It Matters

Type contracts خطاهای ناشی از فرض اشتباه درباره ورودی، خروجی و وابستگی‌ها را زودتر آشکار می‌کنند. این موضوع در Backend و AI services مهم است؛ به‌خصوص وقتی داده از API، مدل زبانی یا سرویس خارجی وارد سیستم می‌شود. با این حال، داده خارجی همچنان به Runtime Validation نیاز دارد.

## Connection to Existing Knowledge

| Python | نزدیک‌ترین مفهوم در Kotlin/Java |
|---|---|
| `str \| None` | `String?` |
| `list[str]` | `List<String>` |
| `dict[int, str]` | `Map<Int, String>` |
| `TypeVar` | Generic type parameter |
| `Callable` | Function type |
| `Protocol` | Interface با سازگاری structural |
| Pyright | بخشی از تضمین‌های type در زمان توسعه؛ نه معادل کامل Kotlin Compiler |

## Practical Examples

### تمرین پیاده‌سازی‌شده

کاربر یک فایل `main.py` ارائه کرد که شامل این بخش‌ها بود:

1. `User(TypedDict)` با فیلدهای `id: int`، `name: str` و `active: bool`.
2. `PaymentStatus = Literal["pending", "success", "failed"]`.
3. تابع Generic به نام `first(items)` با `TypeVar` و مدیریت لیست خالی از طریق `ValueError`.
4. تابع `run_operation` با `Callable[[float, float], float]` و عملیات جمع، ضرب و تقسیم.
5. `PaymentProcessor(Protocol)` با متد `process() -> bool`.
6. دو implementation به نام‌های `CardPayment` و `CashPayment` بدون inheritance صریح از [[Protocol]].
7. تابع `process_payment(processor: PaymentProcessor)` و مثال ترکیبی از کاربران و پرداخت‌ها.

نمونه استفاده از Generic:

```python
first_num = first([10, 20, 30])
first_str = first(["apple", "banana", "cherry"])
```

نوع خروجی به‌ترتیب `int` و `str` است.

## Production Considerations

- [[Type Hints]] را قرارداد کد بدان، نه جایگزین اعتبارسنجی داده خارجی.
- در مرز API از ابزار Runtime Validation مانند Pydantic استفاده کن.
- از `Protocol` برای وابستگی به قابلیت موردنیاز به‌جای کلاس concrete استفاده کن؛ این کار تست با fake implementation را ساده‌تر می‌کند.
- برای کد جدید از built-in generics مانند `list[T]` استفاده کن.
- در کد مالی واقعی، برای مبلغ از `Decimal` استفاده کن؛ `float` برای محاسبات دقیق پولی مناسب نیست. مقدارهای float در این تمرین صرفاً برای نمایش Callable بودند.
- اگر تابع Generic روی collection خالی رفتار خاصی دارد، آن رفتار باید بخشی از قرارداد تابع باشد؛ در این تمرین `first` با `ValueError` شکست می‌خورد.
- در مثال ترکیبی، فراخوانی `first([...])` پیش از بررسی نتیجه انجام می‌شود؛ شرط بعدی نمی‌تواند خالی‌بودن لیست را مدیریت کند، چون در آن حالت تابع قبلاً exception داده است.

## Common Mistakes

- تصور اینکه Type Annotation در Python به‌تنهایی Runtime Validation انجام می‌دهد.
- استفاده از `str` عمومی برای مقادیری که دامنه مجاز محدودی دارند؛ در این حالت `Literal` دقیق‌تر است.
- فرض اینکه `TypedDict` داده ورودی را در Runtime validate می‌کند.
- اشتباه‌گرفتن `Protocol` با inheritance اجباری.
- تصور اینکه صرفاً comment کردن خطای عمدی باعث می‌شود Pyright آن را بررسی کند؛ کد comment شده اصلاً تحلیل نمی‌شود.
- تنظیم مسیر اشتباه در Pyright: در تمرین، فایل `main.py` در ریشه بود، اما `include = ["src"]` فقط مسیر `src` را هدف می‌گرفت.

## Exercises

تمرین Session شامل ساخت `TypedDict`، `Literal`، Generic `first`، تابع پذیرنده `Callable` و دو پیاده‌سازی `Protocol` بود. کاربر همه این بخش‌ها را در کد ارسالی پیاده‌سازی کرد و شش خطای عمدی را به‌صورت comment در نظر گرفت.

برای اجرای واقعی diagnostics باید خطاها موقتاً از comment خارج شوند؛ سپس پس از مشاهده خطا دوباره اصلاح یا غیرفعال شوند.

دستورهای ارائه‌شده در جلسه:

```bash
uv add --dev pyright
uv run pyright main.py
```

## My Answers and Review

**Implementation:** کاربر پیاده‌سازی کامل `main.py` را در گفتگو ارائه کرد. این کد شامل تمام پنج الزام اصلی تمرین و مثال‌های ترکیبی بود.

**Review نتیجه:**
- `TypedDict`: ساختار و فیلدها درست تعریف شده بودند.
- `Literal`: وضعیت‌های مجاز درست محدود شده بودند.
- `Generic / TypeVar`: ارتباط type ورودی و خروجی حفظ شده بود.
- `Callable`: امضای تابع درست تعریف شده بود؛ نسخه تمرین از `float` استفاده کرد، در حالی که صورت تمرین اولیه `int` بود.
- `Protocol`: هر دو کلاس بدون inheritance صریح با قرارداد سازگار بودند.
- خطاهای Pyright در نسخه ارسالی comment شده بودند؛ بنابراین خروجی diagnostics درج‌شده در پیام کاربر به‌صورت مستقل از اجرای فایل قابل تأیید نبود.
- تنظیم `include = ["src"]` با ساختار `session_04/main.py` هم‌خوان نبود. اجرای مستقیم `uv run pyright main.py` یا تنظیم include متناسب با مسیر واقعی مناسب‌تر است.

**Verification status:** کد پیاده‌سازی و review شد. اجرای مستقل برنامه و Pyright در محیط این جلسه تأیید نشد؛ خروجی Pyright در یادداشت به‌عنوان نتیجه مستقل و verified ثبت نمی‌شود.

## Key Takeaways

- Type Hints قرارداد type را برای ابزارها و خواننده کد روشن می‌کنند، اما به‌تنهایی type را در Runtime enforce نمی‌کنند.
- `TypeVar` رابطه نوع ورودی و خروجی Generic را حفظ می‌کند.
- `Literal` دامنه مقادیر را محدود می‌کند.
- `TypedDict` شکل Dictionary را برای Static Analysis مشخص می‌کند.
- `Callable` امضای تابع قابل‌پاس‌دادن را تعریف می‌کند.
- `Protocol` قرارداد رفتاری مبتنی بر Structural Typing است.
- Pyright و Pydantic دو لایه متفاوت از کنترل کیفیت type هستند: Static Checking و Runtime Validation.

## Review Questions

1. چرا Type Annotation در Python جلوی دریافت JSON با نوع اشتباه را به‌تنهایی نمی‌گیرد؟
2. تفاوت `TypedDict` و Pydantic `BaseModel` چیست؟
3. `TypeVar` چگونه باعث می‌شود `first(list[int])` خروجی `int` و `first(list[str])` خروجی `str` داشته باشد؟
4. چرا یک کلاس می‌تواند بدون ارث‌بری صریح با یک `Protocol` سازگار باشد؟
5. چرا خطاهای comment شده در Pyright ظاهر نمی‌شوند؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_03_functions_and_modules]]
- [[Session_05_dataclasses_pydantic_orm]]
