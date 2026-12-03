---
title: "Session 02 — Python Data Model"
session: 2
phase: "Phase 1 — Python & Backend"
type: learning-session
status: practicing
aliases:
  - "Session 02"
  - "Python Data Model"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_01_Python_Fundamentals]]"
next: "[[Session_03_functions_and_modules]]"
tags:
  - ai-learning
  - session
  - python
  - data-model
  - collections
  - ai-engineering
  - session-02
---

# Session 02 — Python Data Model

> [[MOC_Phase_1_Python_Backend|Phase 1]] — [[Python]] & [[FastAPI]] Backend Foundation

## Learning Objectives

- شناخت ساختارهای داده‌ی اصلی در [[Python]]
- درک تفاوت [[Python|Mutable]] و Immutable
- انتخاب درست بین `list`، `tuple`، `dict` و `set`
- استفاده از [[Type Hints|Type Hint]] و نوشتن توابع ساده

## Concepts

### 1. Variables و Primitive Types

```python
age: int = 25
name: str = "Javid"
active: bool = True
```

`Type Hint` نوع مورد انتظار را مشخص می‌کند، اما به‌تنهایی داده را در زمان اجرا validate نمی‌کند.

مقایسه با [[Kotlin]]:

```kotlin
val age: Int = 25
```

### 2. list

`list` مجموعه‌ای مرتب و قابل تغییر (`Mutable`) است.

```python
skills = ["Python", "FastAPI"]
skills.append("Docker")
skills[0] = "Java"
```

### 3. tuple

`tuple` مجموعه‌ای مرتب و غیرقابل تغییر (`Immutable`) است.

```python
point = (10, 20)
```

تغییر عضو tuple خطا می‌دهد:

```python
point[0] = 30  # TypeError
```

> **نکته فنی (Shallow Immutability):** تغییرناپذیری `tuple` سطحی (shallow) است؛ یعنی ارجاع‌های (references) داخل `tuple` قابل بازنشانی نیستند، اما اگر یکی از اعضای آن خودش یک شیء `mutable` (مثل `list`) باشد، محتوای آن شیء داخلی همچنان می‌تواند درجا (in-place) تغییر کند:
> ```python
> t = ([1, 2], "a")
> t[0].append(3)  # مجاز است → ([1, 2, 3], 'a')
> ```

مثال‌های کاربردی:

```python
location = (35.6892, 51.3890)
color = (255, 0, 0)
resolution = (1920, 1080)
```

قانون انتخاب:
- داده‌ای که ممکن است تغییر کند: معمولاً `list`
- داده‌ی ثابت با ساختار مشخص: معمولاً `tuple`

### 4. dict

`dict` داده‌ها را به شکل `key -> value` نگه می‌دارد.

```python
user = {"name": "Javid", "age": 30, "active": True}
print(user["name"])
```

در [[AI Engineering|Backend]]، داده‌های [[JSON]] پس از parse شدن معمولاً به ساختارهایی شبیه `dict` تبدیل می‌شوند.

### 5. set

`set` فقط مقادیر یکتا را نگه می‌دارد.

```python
skills = {"Python", "FastAPI", "Python"}
```

`set` برای membership check و حذف تکراری‌ها مفید است، اما ترتیب عناصر را تضمین نمی‌کند.

حذف تکراری‌ها با حفظ ترتیب:

```python
skills = ["Python", "JavaScript", "Python", "Django"]
unique_skills = list(dict.fromkeys(skills))
```

### 6. Functions

```python
def add(a: int, b: int) -> int:
    return a + b
```

`a: int` و `b: int` نوع پارامترها و `-> int` نوع خروجی مورد انتظار را نشان می‌دهد.

```python
def print_user(name: str) -> None:
    print(name)
```

### 7. f-string

```python
name = "Javid"
print(f"Hello {name}")
```

مشابه String template در Kotlin:

```kotlin
"Hello $name"
```

## Why It Matters

این ساختارها پایه‌ی پردازش داده در [[FastAPI]] و [[AI Engineering]] هستند:
- آرایه‌ها و objectهای JSON به collectionهای Python تبدیل می‌شوند.
- `list` برای مجموعه‌ی نتایج و پیام‌ها کاربرد دارد.
- `dict` برای داده‌های key/value مناسب است.
- `set` برای یکتاسازی و membership check کاربرد دارد.
- `tuple` برای مقادیر ثابت و چندتایی مناسب است.

## Connection to Existing Knowledge

| Python | ارتباط تقریبی با Kotlin |
|---|---|
| `list` | `MutableList` |
| `tuple` | ساختار ثابت چندمقداری؛ تا حدی مشابه `Pair` |
| `dict` | `Map` |
| `set` | `Set` |
| `f-string` | String template |

این‌ها تطبیق مفهومی‌اند، نه معادل دقیق در همه‌ی جزئیات.

## Practical Example

کد تمرین نوشته‌شده و بررسی‌شده در این Session:

```python
from typing import Any

def print_user(user: dict[str, Any]) -> None:
    unique_skills = set(user["skills"])
    print(f"نام: {user['name']}")
    print(f"سن: {user['age']} سال")
    print(f"وضعیت: {'فعال' if user['active'] else 'غیرفعال'}")
    print(f"مهارت‌ها ({len(unique_skills)} مورد): {', '.join(unique_skills)}")
    print("-" * 40)

def add_skill(user: dict[str, Any], skill: str) -> None:
    if skill not in user["skills"]:
        user["skills"].append(skill)
        print(f"مهارت '{skill}' اضافه شد.")
    else:
        print(f"مهارت '{skill}' قبلاً وجود دارد.")

if __name__ == "__main__":
    user: dict[str, Any] = {
        "name": "علی رضایی",
        "age": 28,
        "skills": ["Python", "JavaScript", "Python", "Django", "JavaScript"],
        "active": True,
    }
    print_user(user)
    add_skill(user, "React")
    add_skill(user, "Python")
    print_user(user)
```

## Production Considerations

### Any و Type Safety

`dict[str, Any]` انعطاف‌پذیر است، اما قرارداد داده را ضعیف می‌کند. در ادامه [[Type Hints|TypedDict]] را برای type checking و [[Pydantic]] را برای runtime validation یاد می‌گیریم.

### حذف تکراری‌ها

```python
# ترتیب تضمین نمی‌شود
unique_skills = list(set(skills))

# ترتیب ورودی حفظ می‌شود
unique_skills = list(dict.fromkeys(skills))
```

در مثال تمرین، `set(user["skills"])` فقط خروجی نمایشی را یکتا می‌کند؛ لیست اصلی همچنان تکراری می‌ماند.

## Common Mistakes

- تصور اینکه Type Hint به‌تنهایی داده را در runtime اعتبارسنجی می‌کند.
- استفاده از `set` وقتی ترتیب عناصر مهم است.
- تصور اینکه ساختن `set` از یک list، خود list را تغییر می‌دهد.
- استفاده‌ی بیش از حد از `Any`.
- تصور اینکه `tuple` صرفاً `list` با پرانتز است؛ تفاوت اصلی در mutability است.

## Exercises

### انجام‌شده
- [x] ساخت و استفاده از `dict` برای اطلاعات کاربر
- [x] نمایش داده‌ها با `f-string`
- [x] حذف تکراری‌ها برای نمایش با `set`
- [x] جلوگیری از افزودن مهارت تکراری
- [x] توضیح تفاوت `list` و `tuple`

### نیازمند تمرین بیشتر
- [ ] انتخاب `tuple` در برابر `list` در سناریوهای مختلف
- [ ] حذف تکراری‌ها با حفظ ترتیب و توضیح تفاوت آن با `set`
- [ ] کاهش استفاده از `Any` و تعریف type دقیق‌تر
- [ ] بررسی رفتار کد در صورت نبودن کلیدهای مورد انتظار

## My Answers and Review

- پیاده‌سازی `print_user` و `add_skill` توسط من نوشته و بررسی شد.
- تفاوت `list` و `tuple` ابتدا نامفهوم بود؛ پس از توضیح `Mutable` و `Immutable` و مثال‌ها، اعلام کردم که مفهوم را یاد گرفته‌ام.
- نکته‌ی مهم review: `set` در تابع چاپ، داده‌ی اصلی را تغییر نمی‌دهد و ترتیب عناصر را تضمین نمی‌کند.

## Key Takeaways

- `list` مرتب و mutable است.
- `tuple` مرتب و immutable است.
- `dict` نگاشت key/value است.
- `set` مقادیر یکتا نگه می‌دارد، اما برای حفظ ترتیب مناسب نیست.
- `dict.fromkeys` می‌تواند تکراری‌ها را با حفظ ترتیب حذف کند.
- Type hints قرارداد توسعه را روشن می‌کنند، اما runtime validation نیستند.
- `Any` را فقط در صورت نیاز واقعی استفاده کن.

## Review Questions

1. اگر ترتیب مهارت‌ها باید حفظ شود، چرا `list(set(skills))` مناسب نیست؟
2. تفاوت `Mutable` و `Immutable` در رفتار کد چیست؟
3. چرا Type Hint جایگزین runtime validation نیست؟
4. در چه شرایطی `tuple` انتخاب مناسب‌تری از `list` است؟
5. چرا استفاده‌ی گسترده از `Any` کیفیت type checking را کاهش می‌دهد؟

## Learning Status

**Status: Practicing — core concepts were reviewed in the learning conversation, but open exercises remain before full completion.**

**Confidence: 9/10** بر اساس پیاده‌سازی بررسی‌شده و توضیح تفاوت `list` و `tuple`. این امتیاز به معنی تسلط کامل بر تمام موضوعات Pythonic Programming نیست.

## Related Notes

- [[Python]]
- [[Python|Python Data Model]]
- [[Python|Mutable]]
- [[Python|Immutable]]
- [[Type Hints|Type Hint]]
- [[Type Hints|TypedDict]]
- [[Pydantic]]
- [[FastAPI]]
- [[JSON]]
- [[Session_03_functions_and_modules]]

---

## Repository Consistency Note

در وضعیت فعلی مخزن، `PROGRESS.md` سشن ۲ را `Python Data Model / Core Collections` ثبت کرده، اما `SESSION_GUIDE.md` عنوان `Pythonic Programming` را برای Session 02 مشخص می‌کند. این یادداشت فقط محتوای واقعاً پوشش‌داده‌شده در گفت‌وگوی Session 2 را ثبت می‌کند و موضوعات comprehensions، iterators، generators، `yield`، `enumerate`، `zip`، `map`، `filter`، `any` و `all` را به‌اشتباه Completed اعلام نمی‌کند.
