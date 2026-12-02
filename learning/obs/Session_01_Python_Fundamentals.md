---
title: "Session 01 — [[Python|Python]] Fundamentals"
session: 1
type: learning-session
tags:
  - ai-learning
  - session
  - [[Python|python]]
---

# [[Session 01 — Python Fundamentals]]

> هدف این جلسه آشنایی عملی با مبانی [[Python|Python]] موردنیاز برای [[Backend Engineering|Backend]] و [[AI Engineering|AI Engineering]] و مقایسه آن‌ها با [[Kotlin|Kotlin]]/[[Java|Java]] بود.

## [[Learning Objectives]]

- شناخت متغیرها و انواع داده در [[Python|Python]]
- کار با `list`، `tuple`، `set` و `dict`
- استفاده از شرط‌ها و حلقه‌ها
- تعریف تابع و استفاده از [[[[Type Hints|Type Hint]]s|[[Type Hints|type hint]]s]]
- مدیریت خطاها با [[[[Python [[Python Exceptions|Exceptions]]|Exception]] Handling|[[Python [[Python Exceptions|Exceptions]]|exception]] handling]]
- شناخت تفاوت [[Dynamic Typing|Dynamic Typing]] با [[Static Typing|Static Typing]]
- درک اهمیت مدیریت صحیح خطا در سرویس [[Production Engineering|Production]]

## [[Python Fundamentals]]

### [[Variables and Data Types]]

در [[Python|Python]] نیازی به اعلام نوع متغیر هنگام تعریف نیست:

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

### [[Python Collections]]

چهار [[Python Collections|Collection]] اصلی:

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

| Type | رفتار | مقایسه تقریبی با [[Kotlin|Kotlin]] |
|---|---|---|
| `list` | مرتب و قابل تغییر | `MutableList` |
| `tuple` | مرتب و غیرقابل تغییر | ساختار immutable؛ معادل دقیق مستقیم ندارد |
| `set` | اعضای یکتا | `Set` / `MutableSet` |
| `dict` | نگاشت key/value | `Map` / `MutableMap` |

نکته: `dict` در [[Backend Engineering|Backend]] اهمیت زیادی دارد، چون داده‌های [[JSON|JSON]] پس از parsing معمولاً به ساختارهای مشابه dictionary تبدیل می‌شوند.

### [[Conditions]]

```python
if age >= 18:
    print("Adult")
elif age >= 13:
    print("Teenager")
else:
    print("Child")
```

عملگرهای منطقی:

| [[Python|Python]] | [[Kotlin|Kotlin]] |
|---|---|
| `and` | `&&` |
| `or` | `||` |
| `not` | `!` |

### [[Loops]]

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

### [[Python Functions]]

```python
def greet(name: str) -> str:
    return f"Hello {name}"

message = greet("Javid")
```

- `def` تابع را تعریف می‌کند.
- `name: str` یک [[Type Hints|type hint]] برای ورودی است.
- `-> str` نوع مورد انتظار خروجی را نشان می‌دهد.
- `f"..."` برای ساختن formatted string استفاده می‌شود.

[[Python|Python]] می‌تواند چند مقدار را برگرداند؛ این مقادیر عملاً در قالب یک tuple برگردانده می‌شوند:

```python
def get_user():
    return 1, "Javid"

user_id, username = get_user()
```

### [[Python Exceptions]]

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

می‌توان چند نوع [[Python [[Python Exceptions|Exceptions]]|exception]] را جداگانه مدیریت کرد:

```python
try:
    value = int("not-a-number")
except ValueError:
    print("Invalid number")
except TypeError:
    print("Invalid type")
```

## [[Why It Matters for AI Engineering]]

- داده‌های ورودی و خروجی APIها معمولاً با string، number، boolean، list و dictionary سروکار دارند.
- خروجی‌های [[JSON|JSON]] مدل‌های زبانی باید parse و validate شوند.
- پردازش مجموعه‌ای از اسناد، chunkها، درخواست‌ها و نتایج [[Retrieval|Retrieval]] به [[Python Collections|Collection]]ها وابسته است.
- توابع، منطق پردازش درخواست را از لایه API جدا می‌کنند.
- مدیریت درست [[Python [[Python Exceptions|Exceptions]]|exception]] برای کنترل خطاهای Provider، [[Timeout|timeout]]، ورودی نامعتبر و شکست سرویس ضروری است.

## [[Connection to Kotlin and Java]]

### [[Dynamic Typing vs Static Typing]]

[[Python|Python]] در زمان اجرا نوع مقدار را نگه می‌دارد، اما اجازه می‌دهد یک نام متغیر در طول اجرا به مقادیر با نوع‌های متفاوت اشاره کند:

```python
age = 30
age = "Javid"
```

در [[Kotlin|Kotlin]]، نوع متغیر پس از تعریف قابل تغییر نیست:

```kotlin
var age: Int = 30
age = "Javid" // Compile error
```

### [[Type Hints and Pyright]]

[[Type Hints|Type hint]] نوع مورد انتظار را مستند می‌کند و ابزارهایی مثل [[Pyright|Pyright]] می‌توانند آن را به‌صورت [[Static Analysis|Static Analysis]] بررسی کنند:

```python
def calculate_total(price: float, quantity: int) -> float:
    return price * quantity
```

نکته مهم: [[[[Type Hints|Type Hint]]s|[[Type Hints|Type hint]]s]] به‌تنهایی در Runtime نوع ورودی را enforce نمی‌کنند. برای اعتبارسنجی Runtime به ابزارهایی مانند [[Pydantic|Pydantic]] نیاز داریم.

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

## [[Practical Examples]]

### [[Request Processing Example]]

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

این مثال صرفاً برای نمایش ترکیب `dict`، شرط و تابع است. در پروژه واقعی، ساختار ورودی بهتر است با مدل typed یا [[Pydantic|Pydantic]] اعتبارسنجی شود.

## [[Production Considerations]]

### [[Exception Handling in Production]]

الگوی نامناسب:

```python
try:
    response = call_llm()
except Exception:
    pass
```

این کار می‌تواند [[Timeout|timeout]]، خطای شبکه، API key نامعتبر، [[Rate Limiting|rate limit]]، خطای سرور و حتی bug برنامه را مخفی کند.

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
- فقط زمانی [[Python [[Python Exceptions|Exceptions]]|exception]] را catch کن که تصمیم مشخصی برای مدیریت آن داری.
- تا حد ممکن [[Python [[Python Exceptions|Exceptions]]|exception]] مشخص را بگیر.
- خطا را بی‌صدا حذف نکن.
- در صورت تبدیل [[Python [[Python Exceptions|Exceptions]]|exception]]، علت اصلی را با `raise ... from exc` حفظ کن.
- اطلاعات حساس مانند API key و داده خصوصی کاربر را در log ثبت نکن.

## [[Common Python Mistakes]]

- تصور اینکه [[[[Type Hints|Type Hint]]s|[[Type Hints|Type hint]]s]] به‌تنهایی [[Runtime Validation|Runtime validation]] انجام می‌دهند.
- استفاده از `except Exception: pass` و پنهان کردن خطاها.
- اشتباه گرفتن `tuple` و `list` از نظر mutability.
- فرض اینکه اعضای `set` ترتیب قابل اتکایی دارند.
- فرض وجود یک key در `dict` بدون اعتبارسنجی ورودی.
- استفاده از mutable data مشترک بدون درک اثر تغییر آن.

## [[Session 01 Exercise]]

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

### [[Exercise Status]]

تمرین تعریف شده است، اما در محتوای این جلسه پیاده‌سازی و نتیجه تستی از طرف یادگیرنده ثبت نشده است؛ بنابراین این فایل ادعای انجام یا تأیید تمرین را ندارد.

## [[Answers and Review]]

در این جلسه پاسخ یا پیاده‌سازی قابل ارزیابی برای تمرین ثبت نشده است. موارد زیر برای Review باقی مانده‌اند:

- پیاده‌سازی دو تابع اصلی
- رفتار `find_request` در حالت نبودن شناسه
- تست حالت inactive و token limit
- بررسی خروجی برای هر سه درخواست

## [[Key Takeaways]]

- [[Python|Python]] از [[Dynamic Typing|Dynamic Typing]] استفاده می‌کند.
- [[[[Type Hints|Type Hint]]s|[[Type Hints|Type hint]]s]] خوانایی و امکان [[Static Analysis|Static Analysis]] را افزایش می‌دهند، اما [[Runtime Validation|Runtime validation]] نیستند.
- `list`، `tuple`، `set` و `dict` رفتارهای متفاوتی دارند.
- توابع مرز مناسبی برای جداسازی منطق پردازش ایجاد می‌کنند.
- [[[[Python [[Python Exceptions|Exceptions]]|Exception]] Handling|[[Python [[Python Exceptions|Exceptions]]|Exception]] handling]] باید هدفمند باشد و خطاها نباید بی‌صدا حذف شوند.
- در [[AI Engineering|AI Engineering]]، ورودی و خروجی نامطمئن باید پیش از اجرای منطق حساس اعتبارسنجی شود.

## [[Review Questions]]

1. تفاوت `list` و `tuple` از نظر mutability چیست؟
2. چه زمانی `set` انتخاب مناسبی است؟
3. چرا `dict` در پردازش [[JSON|JSON]] کاربرد زیادی دارد؟
4. آیا [[[[Type Hints|Type Hint]]s|[[Type Hints|Type hint]]s]] جلوی ورود مقدار با نوع اشتباه را در Runtime می‌گیرند؟
5. نقش [[Pyright|Pyright]] چیست؟
6. چرا `except Exception: pass` در سرویس [[Production Engineering|Production]] خطرناک است؟
7. چه زمانی بهتر است [[Python [[Python Exceptions|Exceptions]]|exception]] را log کنیم و دوباره raise کنیم؟

## [[Related Notes]]

- [[Session_02_Pythonic_Programming]]
- [[Session_04_Type_Hints_and_Pyright]]
- [[Session_07_Exceptions_Context_Managers_Decorators]]
