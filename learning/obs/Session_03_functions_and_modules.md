---
title: "Session 03 — Functions & Modules"
session: 3
phase: "Phase 1 — Python & Backend"
type: learning-session
status: practicing
aliases:
  - "Session 03"
  - "Functions & Modules"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_02_python_data_model]]"
next: "[[Session_04_type_hints_pyright]]"
tags:
  - ai-learning
  - session
  - python
  - functions
  - modules
  - scope
  - type-hints
  - pydantic
---

# Session 03 — Functions & Modules

> **وضعیت:** بخش Functions & Modules پیاده‌سازی و بازبینی شده است. این یادداشت به معنی تکمیل کل Session 03 در نقشه راه نیست؛ مباحث OOP شامل Class، Method، `classmethod`، `staticmethod`، Composition، Inheritance، ABC و [[Protocol]] هنوز در این مرحله پوشش داده نشده‌اند.

## Learning Objectives

- تعریف Function با پارامترها و Type Hint
- کار با Return Value، Default Parameter و Keyword Argument
- دریافت چند خروجی با Tuple و Tuple Unpacking
- درک Local Scope و Function Scope
- تقسیم کد بین Moduleهای مستقل و Import کردن آن‌ها
- استفاده از Docstring و الگوی اجرای مستقیم ماژول
- آشنایی عملی اولیه با Pydantic `BaseModel` بدون ادعای تسلط بر آن

## Concepts

### 1. Function

تابع یک واحد قابل فراخوانی از کد است که ورودی می‌گیرد، عملیاتی انجام می‌دهد و می‌تواند خروجی برگرداند.

```python
def add(a: float, b: float) -> float:
    return a + b
```

- `def` تابع را تعریف می‌کند.
- `a` و `b` پارامترهای تابع‌اند.
- `float` نوع مورد انتظار ورودی‌ها را مستند می‌کند.
- `-> float` نوع مورد انتظار خروجی را مشخص می‌کند.
- `return` نتیجه را به محل فراخوانی برمی‌گرداند.

Type Hint به‌تنهایی در زمان اجرا نوع ورودی را enforce نمی‌کند؛ برای بررسی ایستا می‌توان از ابزارهایی مانند [[Pyright]] استفاده کرد.

### 2. Default Parameters

اگر برای پارامتری مقدار پیش‌فرض تعریف شود، فراخواننده می‌تواند آن آرگومان را ارسال نکند.

```python
def power(base: float, exponent: float = 2) -> float:
    return base ** exponent

power(3)                 # 9
power(3, 4)              # 81
power(base=5, exponent=3) # 125
```

در مثال بالا مقدار پیش‌فرض `exponent` برابر ۲ است.

### 3. Keyword Arguments

با نام پارامتر می‌توان مقدار آن را مشخص کرد:

```python
power(base=5, exponent=3)
```

این روش خوانایی فراخوانی را بهتر می‌کند؛ مخصوصاً وقتی تابع چند پارامتر هم‌نوع یا اختیاری دارد.

### 4. Multiple Return Values و Tuple Unpacking

تابع زیر یک Tuple شامل دو مقدار برمی‌گرداند:

```python
def calculate_sum_and_product(
    a: float,
    b: float,
) -> tuple[float, float]:
    return a + b, a * b

sum_result, product_result = calculate_sum_and_product(10, 5)
```

Python در این حالت دو مقدار Tuple را به‌ترتیب در دو متغیر قرار می‌دهد. این کار Tuple Unpacking نام دارد.

### 5. Scope

Scope محدوده‌ای است که در آن یک نام قابل دسترسی است.

```python
def main() -> None:
    x = 10
    y = 5
    print(x + y)
```

متغیرهای `x` و `y` داخل تابع `main` تعریف شده‌اند و Local Variableهای همان تابع‌اند. تابع دیگری نمی‌تواند صرفاً با نام `x` به آن‌ها دسترسی داشته باشد:

```python
def main() -> None:
    x = 10

def calculate() -> int:
    return x  # NameError: x در این Scope تعریف نشده است
```

پارامترهای یک تابع نیز در Scope همان تابع قرار می‌گیرند. در مثال زیر `a` و `b` متعلق به `calculate_sum_and_product` هستند.

### 6. Module و Import

هر فایل Python یک Module است. می‌توان Functionها و کلاس‌های آن را در فایل دیگری Import کرد.

ساختار تمرین:

```text
session3/
├── main.py
├── models.py
├── math_service.py
└── user_service.py
```

نمونه:

```python
# math_service.py
def add(a: float, b: float) -> float:
    return a + b
```

```python
# main.py
from math_service import add

print(add(2, 5))
```

دو سبک رایج:

```python
from math_service import add
# یا
import math_service

math_service.add(2, 5)
```

از `from module import *` پرهیز می‌کنیم؛ چون مشخص نیست چه نام‌هایی وارد Scope شده‌اند و احتمال برخورد نام‌ها بیشتر می‌شود.

### 7. Docstring

Docstring توضیحی است که در ابتدای Module، Class یا Function قرار می‌گیرد و برای مستندسازی و ابزارهای توسعه قابل دسترسی است.

```python
def add(a: float, b: float) -> float:
    """دو عدد را جمع می‌کند.

    Args:
        a: عدد اول
        b: عدد دوم

    Returns:
        حاصل جمع دو عدد
    """
    return a + b
```

### 8. Entry Point

الگوی زیر باعث می‌شود تابع اصلی فقط هنگام اجرای مستقیم فایل اجرا شود، نه وقتی آن فایل به‌عنوان Module در جای دیگری Import می‌شود.

```python
def main() -> None:
    print("Application started")

if __name__ == "__main__":
    main()
```

## Why It Matters

- Functionها منطق را به واحدهای کوچک و قابل استفاده مجدد تقسیم می‌کنند.
- Moduleها مرزهای اولیه‌ای برای سازمان‌دهی کد ایجاد می‌کنند.
- جداسازی ورودی/خروجی برنامه از منطق سرویس، تست و نگهداری را ساده‌تر می‌کند.
- Type Hint و Docstring قرارداد تابع را برای توسعه‌دهندگان و ابزارها روشن‌تر می‌کنند.
- این مهارت‌ها پایه ساخت سرویس‌های [[FastAPI]] و لایه‌های مستقل در برنامه‌های AI هستند.

## Connection to Existing Knowledge

| Kotlin / Java | Python |
|---|---|
| `fun` | `def` |
| Top-level function در Kotlin | Function در سطح Module |
| Package / کلاس‌های سازمان‌دهنده | Module و Package پایتون |
| `import` | `import` |
| Default argument در Kotlin | Default parameter |
| `Pair` یا چند فیلد خروجی | معمولاً Tuple |
| KDoc | Docstring |
| محدوده محلی تابع | Function Scope |

در Python برای تعریف Functionهای مستقل، الزاماً نیازی به ساخت Utility Class نیست؛ می‌توان آن‌ها را مستقیماً در Module قرار داد.

## Practical Examples

### مثال ۱: عملیات ریاضی و مدیریت خطا

پیاده‌سازی واقعی تمرین در `math_service.py` شامل این توابع بود:

- `add(a, b)`
- `subtract(a, b)`
- `multiply(a, b)`
- `divide(a, b)`
- `power(base, exponent=2)`

تمام توابع دارای Type Hint و Docstring بودند. تابع تقسیم نیز ورودی صفر را صریحاً بررسی می‌کرد:

```python
def divide(a: float, b: float) -> float:
    if b == 0:
        raise ZeroDivisionError("تقسیم بر صفر مجاز نیست!")
    return a / b
```

این مثال نشان می‌دهد تابع می‌تواند در شرایط نامعتبر Exception مشخصی ایجاد کند تا مسئولیت مدیریت آن در لایه فراخواننده باشد.

### مثال ۲: حذف تکراری‌ها با حفظ ترتیب

در `user_service.py` مهارت‌های تکراری کاربر حذف شدند:

```python
unique_skills = list(dict.fromkeys(skills))
```

برخلاف `list(set(skills))`، این روش ترتیب اولین occurrence هر مقدار را حفظ می‌کند.

مثال:

```python
skills = ["Python", "Java", "Python", "Django"]
unique_skills = list(dict.fromkeys(skills))

# ["Python", "Java", "Django"]
```

### مثال ۳: مدل کاربر با Pydantic

در تمرین از Pydantic برای مدل داده استفاده شد:

```python
from pydantic import BaseModel
from typing import List

class User(BaseModel):
    """مدل کاربر با فیلدهای مشخص."""
    name: str
    age: int
    skills: List[str]
    active: bool = True
```

این فقط آشنایی عملی اولیه با `BaseModel` بود. مقایسه عمیق Dataclass، Pydantic و [[SQLAlchemy]] ORM در مبحث جداگانه انجام می‌شود.

### مثال ۴: تغییر وضعیت و افزودن مهارت

```python
def add_skill(user: User, skill: str) -> None:
    if skill not in user.skills:
        user.skills.append(skill)

def toggle_active(user: User) -> None:
    user.active = not user.active
```

این توابع شیء User را دریافت و همان شیء را تغییر می‌دهند. بنابراین تغییرات از طریق reference همان شیء برای فراخواننده نیز قابل مشاهده‌اند.

### مثال ۵: Tuple Unpacking برای آمار کاربر

```python
def get_user_stats(user: User) -> tuple[str, int, list[str]]:
    return user.name, user.age, user.skills

name, age, skills = get_user_stats(user1)
```

در نسخه ارسالی تمرین، از `typing.List` و `typing.Tuple` استفاده شده بود؛ این‌ها برای آن کد معتبرند. در مثال‌های مدرن Python می‌توان از `list[str]` و `tuple[str, int]` استفاده کرد.

## Production Considerations

- Type Hint قرارداد و ابزار مستندسازی/تحلیل ایستا است؛ اعتبارسنجی Runtime موضوع جداگانه‌ای است.
- برای جلوگیری از وابستگی‌های نامشخص، از Wildcard Import استفاده نکن.
- Functionهای مستقل را در Module مناسب قرار بده، نه داخل `main()`، مگر آنکه واقعاً فقط همان‌جا استفاده شوند.
- ترتیب داده‌ها بخشی از رفتار سیستم است؛ تبدیل به `set` ممکن است ترتیب را از بین ببرد.
- برای خطاهای قابل پیش‌بینی، رفتار خطا را صریح تعریف کن؛ مانند `ZeroDivisionError`.
- Functionهایی که ورودی mutable می‌گیرند ممکن است همان شیء را تغییر دهند؛ این رفتار باید آگاهانه باشد.
- `main()` را به هماهنگ‌کننده اجرای برنامه محدود نگه دار و منطق سرویس را در Moduleهای جدا قرار بده.

## Common Mistakes

1. استفاده از `list(set(items))` وقتی حفظ ترتیب مهم است.
2. تصور اینکه Type Hint به‌تنهایی نوع ورودی را در Runtime کنترل می‌کند.
3. قرار دادن Functionهای مستقل داخل `main()` بدون نیاز واقعی.
4. استفاده از `import *` و مبهم کردن نام‌های موجود در Scope.
5. فراموش کردن Import نوع‌هایی که در Annotation استفاده شده‌اند؛ در کد اولیه `List` در `main.py` استفاده شده بود و باید Import می‌شد.
6. تصور اینکه متغیر Local یک تابع از تابع دیگر قابل دسترسی مستقیم است.
7. تصور اینکه بازگرداندن چند مقدار، قابلیت خاصی جدا از Tuple و Unpacking است.

## Exercises

### تمرین اصلی انجام‌شده

پروژه چندفایلی با چهار فایل ساخته شد:

- `models.py`: تعریف مدل `User` با Pydantic
- `math_service.py`: عملیات جمع، تفریق، ضرب، تقسیم و توان
- `user_service.py`: ساخت کاربر، چاپ اطلاعات، افزودن مهارت و تغییر وضعیت
- `main.py`: اجرای سناریو و اتصال Moduleها

در `main.py` دو کاربر ساخته شدند، عملیات ریاضی اجرا شد، Default Parameter و Keyword Argument استفاده شد و خروجی‌های Tuple با Unpacking دریافت شدند.

### تمرین‌های تکمیلی باقی‌مانده

- [ ] تمرین مستقل روی Scope و تفاوت Local و Global
- [ ] بررسی رفتار تغییر یک List در تابع و مشاهده اثر آن در فراخواننده
- [ ] توضیح اجرای `if __name__ == "__main__"` هنگام اجرای مستقیم و Import شدن فایل
- [ ] مباحث OOP در ادامه Session 03 طبق Session Guide

## My Answers and Review

### پیاده‌سازی کاربر

کاربر کد کامل چهار Module را ارسال کرد. سپس اصلاحات زیر را اعمال کرد:

- تابع `power` از `main.py` به `math_service.py` منتقل شد.
- حذف مهارت‌های تکراری از `set` به `dict.fromkeys` تغییر کرد تا ترتیب حفظ شود.
- تابع `get_user_stats` به سطح Module منتقل شد.
- Importهای `List` و `Tuple` در `main.py` اضافه شدند.
- در نسخه اصلاح‌شده، `power` با positional و keyword arguments فراخوانی شد.

### بازبینی

**نقاط قوت:**
- تفکیک مناسب Functionها در Moduleهای مختلف
- استفاده از Type Hint و Docstring
- مدیریت صریح تقسیم بر صفر
- استفاده صحیح از Default Parameter، Keyword Argument و Tuple Unpacking
- حفظ ترتیب مهارت‌ها هنگام حذف موارد تکراری
- استفاده از Entry Point برای اجرای برنامه

**نکات اصلاح‌شده یا قابل توجه:**
- `List` و `Tuple` از `typing` در نسخه اصلاح‌شده Import شده بودند.
- در Python مدرن، `list[str]` و `tuple[...]` معمولاً خواناترند.
- در `print_user` نمایش مهارت‌ها با `sorted` انجام شده است؛ بنابراین ترتیب نمایش الفبایی است، نه ترتیب اصلی ورودی.
- در `create_user` مقدار `active=True` صریحاً ارسال شده، درحالی‌که مدل خودش Default دارد؛ می‌توان آن را حذف کرد تا مقدار پیش‌فرض مدل اعمال شود.
- تست خودکار با [[pytest]] در این تمرین نوشته یا اجرا نشد؛ اجرای دستی برنامه به معنی تست خودکار نیست.

**Confidence ثبت‌شده در گفتگو:** 8.5/10 برای بخش Functions & Modules. این امتیاز، تکمیل کل OOP Session را نشان نمی‌دهد.

## Key Takeaways

- Functionها واحدهای مستقل منطق و رفتارند.
- Module در ساده‌ترین شکل یک فایل Python است.
- Scope تعیین می‌کند نام‌ها در کجا قابل دسترسی‌اند.
- Type Hint قرارداد خوانا و قابل تحلیل ایجاد می‌کند، نه اعتبارسنجی خودکار Runtime.
- Tuple Unpacking راهی روشن برای دریافت چند مقدار است.
- `if __name__ == "__main__"` اجرای مستقیم را از Import جدا می‌کند.
- نگهداری ترتیب داده‌ها باید آگاهانه باشد.
- Pydantic در این تمرین صرفاً معرفی شد و هنوز موضوع مستقلی برای یادگیری است.

## Review Questions

1. تفاوت Parameter و Argument چیست؟
2. تفاوت فراخوانی `power(5, 3)` با `power(base=5, exponent=3)` چیست؟
3. چرا Type Hint به‌تنهایی جلوی ارسال مقدار نامعتبر در Runtime را نمی‌گیرد؟
4. چرا `list(dict.fromkeys(items))` در این سناریو از `list(set(items))` مناسب‌تر است؟
5. اگر یک List به تابع ارسال و داخل تابع تغییر داده شود، فراخواننده چه چیزی مشاهده می‌کند؟
6. چرا Import کردن یک Module نباید باعث اجرای ناخواسته برنامه اصلی شود؟
7. چرا بهتر است `power` در `math_service.py` باشد، نه داخل `main()`؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Python|Python Fundamentals]]
- [[Session_02_python_data_model]]
- [[Modules & Packages|Functions & Modules]]
- [[Pydantic]]
