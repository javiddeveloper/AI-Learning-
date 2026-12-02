---
title: "Session 01 — Python Fundamentals"
session: 1
type: learning-session
tags:
  - ai-learning
  - session
  - python
---

# Session 01 — Python Fundamentals

> هدف این جلسه آشنایی عملی با مبانی Python موردنیاز برای Backend و AI Engineering و مقایسه آن‌ها با Kotlin/Java بود.

## 1. Learning Objectives

- شناخت متغیرها و انواع داده در Python
- کار با `list`، `tuple`، `set` و `dict`
- استفاده از شرط‌ها و حلقه‌ها
- تعریف تابع و استفاده از type hints
- مدیریت خطاها با exception handling
- شناخت تفاوت Dynamic Typing با Static Typing
- درک اهمیت مدیریت صحیح خطا در سرویس Production

## 2. Concepts

### 2.1 Variables and Data Types

در Python نیازی به اعلام نوع متغیر هنگام تعریف نیست:

```python
name = "Javid"
age = 30
is_active = True
score = 10.5
nothing = None

print(type(name))
print(isinstance(age, int))
```

انواع مهمی که در این مثال استفاده شدند:

- `str`: رشته
- `int`: عدد صحیح
- `float`: عدد اعشاری
- `bool`: مقدار منطقی
- `None`: نبود مقدار

### 2.2 Collections

چهار Collection اصلی:

```python
users = ["Javid", "Ali", "Reza"]  # list: ordered, mutable
point = (10, 20)                  # tuple: ordered, immutable
tags = {"ai", "python", "backend"} # set: unique values
user = {                          # dict: key/value
    "id": 1,
    "name": "Javid",
    "is_active": True,
}
```

| Type | رفتار | مقایسه تقریبی با Kotlin |
|---|---|---|
| `list` | مرتب و قابل تغییر | `MutableList` |
| `tuple` | مرتب و غیرقابل تغییر | ساختار immutable؛ معادل دقیق مستقیم ندارد |
| `set` | اعضای یکتا | `Set` / `MutableSet` |
| `dict` | نگاشت key/value | `Map` / `MutableMap` |

نکته: `dict` در Backend اهمیت زیادی دارد، چون داده‌های JSON پس از parsing معمولاً به ساختارهای مشابه dictionary تبدیل می‌شوند.

### 2.3 Conditions

```python
if age >= 18:
    print("Adult")
elif age >= 13:
    print("Teenager")
else:
    print("Child")
```

عملگرهای منطقی:

| Python | Kotlin |
|---|---|
| `and` | `&&` |
| `or` | `||` |
| `not` | `!` |

### 2.4 Loops

```python
for user in users:
    print(user)

for index in range(3):
    print(index)

count = 0
while count < 3:
    count += 1
```

- `for` برای پیمایش iterableها استفاده می‌شود.
- `range(n)` اعداد صفر تا قبل از `n` را تولید می‌کند.
- `while` تا زمانی اجرا می‌شود که شرط آن برقرار باشد.
- `break` حلقه را متوقف می‌کند.
- `continue` اجرای iteration فعلی را متوقف و به iteration بعدی منتقل می‌کند.

### 2.5 Functions

```python
def greet(name: str) -> str:
    return f"Hello {name}"

message = greet("Javid")
```

- `def` تابع را تعریف می‌کند.
- `name: str` یک type hint برای ورودی است.
- `-> str` نوع مورد انتظار خروجی را نشان می‌دهد.
- `f"..."` برای ساختن formatted string استفاده می‌شود.

Python می‌تواند چند مقدار را برگرداند؛ این مقادیر عملاً در قالب یک tuple برگردانده می‌شوند:

```python
def get_user():
    return 1, "Javid"

user_id, username = get_user()
```

### 2.6 Exceptions

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
finally:
    print("Finished")
```

- کد مستعد خطا در `try` قرار می‌گیرد.
- `except` خطای مشخص را مدیریت می‌کند.
- `finally` در پایان اجرای این ساختار اجرا می‌شود؛ چه خطا رخ داده باشد و چه نه.

می‌توان چند نوع exception را جداگانه مدیریت کرد:

```python
try:
    value = int("not-a-number")
except ValueError:
    print("Invalid number")
except TypeError:
    print("Invalid type")
```

## 3. Why It Matters for AI Engineering

- داده‌های ورودی و خروجی APIها معمولاً با string، number، boolean، list و dictionary سروکار دارند.
- خروجی‌های JSON مدل‌های زبانی باید parse و validate شوند.
- پردازش مجموعه‌ای از اسناد، chunkها، درخواست‌ها و نتایج Retrieval به Collectionها وابسته است.
- توابع، منطق پردازش درخواست را از لایه API جدا می‌کنند.
- مدیریت درست exception برای کنترل خطاهای Provider، timeout، ورودی نامعتبر و شکست سرویس ضروری است.

## 4. Connection to My Existing Knowledge

### Dynamic Typing در برابر Static Typing

Python در زمان اجرا نوع مقدار را نگه می‌دارد، اما اجازه می‌دهد یک نام متغیر در طول اجرا به مقادیر با نوع‌های متفاوت اشاره کند:

```python
age = 30
age = "Javid"
```

در Kotlin، نوع متغیر پس از تعریف قابل تغییر نیست:

```kotlin
var age: Int = 30
age = "Javid" // Compile error
```

### Type Hints و Pyright

Type hint نوع مورد انتظار را مستند می‌کند و ابزارهایی مثل Pyright می‌توانند آن را به‌صورت Static Analysis بررسی کنند:

```python
def calculate_total(price: float, quantity: int) -> float:
    return price * quantity
```

نکته مهم: Type hints به‌تنهایی در Runtime نوع ورودی را enforce نمی‌کنند. برای اعتبارسنجی Runtime به ابزارهایی مانند Pydantic نیاز داریم.

Mental model:

```text
Dynamic typing at runtime
        +
Type hints
        +
Pyright static analysis
        =
Better type safety during development
```

## 5. Practical Examples

### مثال پردازش درخواست

```python
request = {
    "id": 1,
    "message": "Explain RAG",
    "tokens": 150,
    "active": True,
}

def process_request(request: dict) -> str:
    if not request["active"]:
        return "Request is inactive"

    if request["tokens"] > 180:
        return "Token limit exceeded"

    return "Request processed successfully"

print(process_request(request))
```

این مثال صرفاً برای نمایش ترکیب `dict`، شرط و تابع است. در پروژه واقعی، ساختار ورودی بهتر است با مدل typed یا Pydantic اعتبارسنجی شود.

## 6. Production Considerations

### Exception را بی‌دلیل نبلع

الگوی نامناسب:

```python
try:
    response = call_llm()
except Exception:
    pass
```

این کار می‌تواند timeout، خطای شبکه، API key نامعتبر، rate limit، خطای سرور و حتی bug برنامه را مخفی کند.

الگوی بهتر برای ثبت خطا و حفظ مسیر انتشار آن:

```python
try:
    response = call_llm()
except Exception:
    logger.exception("LLM request failed")
    raise
```

یا اگر خطای مشخصی قابل مدیریت است، همان را بگیر و به خطای معنادار دامنه تبدیل کن:

```python
try:
    response = call_llm()
except TimeoutError as exc:
    raise LLMServiceUnavailable("LLM provider timeout") from exc
```

اصول:
- فقط زمانی exception را catch کن که تصمیم مشخصی برای مدیریت آن داری.
- تا حد ممکن exception مشخص را بگیر.
- خطا را بی‌صدا حذف نکن.
- در صورت تبدیل exception، علت اصلی را با `raise ... from exc` حفظ کن.
- اطلاعات حساس مانند API key و داده خصوصی کاربر را در log ثبت نکن.

## 7. Common Mistakes

- تصور اینکه Type hints به‌تنهایی Runtime validation انجام می‌دهند.
- استفاده از `except Exception: pass` و پنهان کردن خطاها.
- اشتباه گرفتن `tuple` و `list` از نظر mutability.
- فرض اینکه اعضای `set` ترتیب قابل اتکایی دارند.
- فرض وجود یک key در `dict` بدون اعتبارسنجی ورودی.
- استفاده از mutable data مشترک بدون درک اثر تغییر آن.

## 8. Exercise

فایل `session_01.py` بساز و داده زیر را در آن قرار بده:

```python
requests = [
    {
        "id": 1,
        "user": "Javid",
        "message": "Explain Python",
        "tokens": 100,
        "active": True,
    },
    {
        "id": 2,
        "user": "Ali",
        "message": "Explain FastAPI",
        "tokens": 200,
        "active": False,
    },
    {
        "id": 3,
        "user": "Reza",
        "message": "Explain RAG",
        "tokens": 150,
        "active": True,
    },
]
```

وظایف:

1. تابع `process_request(request)` را پیاده‌سازی کن:
   - اگر درخواست inactive بود، `Request is inactive` برگرداند.
   - اگر مقدار `tokens` بیشتر از 180 بود، `Token limit exceeded` برگرداند.
   - در غیر این صورت، `Request processed successfully` برگرداند.
2. تابع `find_request(requests, request_id)` را بساز.
   - اگر درخواست پیدا نشد، `raise ValueError("Request not found")` اجرا شود.
3. با loop همه درخواست‌ها را پردازش کن.
4. Bonus: تابع `get_active_requests(requests)` را بنویس که فقط درخواست‌های فعال را برگرداند.

### وضعیت تمرین در این جلسه

تمرین تعریف شده است، اما در محتوای این جلسه پیاده‌سازی و نتیجه تستی از طرف یادگیرنده ثبت نشده است؛ بنابراین این فایل ادعای انجام یا تأیید تمرین را ندارد.

## 9. My Answers and Review

در این جلسه پاسخ یا پیاده‌سازی قابل ارزیابی برای تمرین ثبت نشده است. موارد زیر برای Review باقی مانده‌اند:

- پیاده‌سازی دو تابع اصلی
- رفتار `find_request` در حالت نبودن شناسه
- تست حالت inactive و token limit
- بررسی خروجی برای هر سه درخواست

## 10. Key Takeaways

- Python از Dynamic Typing استفاده می‌کند.
- Type hints خوانایی و امکان Static Analysis را افزایش می‌دهند، اما Runtime validation نیستند.
- `list`، `tuple`، `set` و `dict` رفتارهای متفاوتی دارند.
- توابع مرز مناسبی برای جداسازی منطق پردازش ایجاد می‌کنند.
- Exception handling باید هدفمند باشد و خطاها نباید بی‌صدا حذف شوند.
- در AI Engineering، ورودی و خروجی نامطمئن باید پیش از اجرای منطق حساس اعتبارسنجی شود.

## 11. Review Questions

1. تفاوت `list` و `tuple` از نظر mutability چیست؟
2. چه زمانی `set` انتخاب مناسبی است؟
3. چرا `dict` در پردازش JSON کاربرد زیادی دارد؟
4. آیا Type hints جلوی ورود مقدار با نوع اشتباه را در Runtime می‌گیرند؟
5. نقش Pyright چیست؟
6. چرا `except Exception: pass` در سرویس Production خطرناک است؟
7. چه زمانی بهتر است exception را log کنیم و دوباره raise کنیم؟

## 12. Related Notes

- [[Session_02_Pythonic_Programming]]
- [[Session_04_Type_Hints_and_Pyright]]
- [[Session_07_Exceptions_Context_Managers_Decorators]]
