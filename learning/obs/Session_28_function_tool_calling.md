---
title: "Session 28 — Function & Tool Calling"
session: 28
phase: "Phase 3 — Structured Outputs & Tool Calling"
type: learning-session
status: in-progress
aliases:
  - "Session 28"
  - "Function & Tool Calling"
moc: "[[MOC_Phase_3_Structured_Outputs_Tools]]"
prev: "[[Session_27_structured_outputs_schema_validation]]"
next: "[[Session_29_tool_calling_reliability]]"
tags:
  - ai-learning
  - session
  - tool-calling
  - function-calling
  - pydantic
  - dispatcher
  - authorization
  - phase-3
---

# Session 28 — Function & Tool Calling

## Learning Objectives

- ورود به Phase 3 (Structured AI & Tool Calling) و درک نحوه تعامل [[LLM]] با قابلیت‌های واقعی برنامه
- تعریف [[Tool Calling|Tool Schema]] با [[Pydantic]] برای مشخص کردن قرارداد ورودی ابزارها
- شناخت چرخه ۵ مرحله‌ای [[Tool Calling]] و مرز مسئولیت بین مدل و Application
- پیاده‌سازی [[Tool Calling|Dispatcher]] امن با Allowlist ابزارها (`TOOLS: dict[str, Callable[..., Any]]`)
- درک تفاوت ذخیره مرجع تابع (`get_order_status`) با اجرای فوری تابع (`get_order_status()`) در [[Python]]
- شناخت ریسک‌های Production در Tool Calling (ورودی نامعتبر، ابزار ناشناخته، Authorization، Idempotency و Timeout)

## Concepts

### 1. Tool Calling چیست و مرز مسئولیت کجاست؟

مدل زبانی به دیتابیس یا سرویس‌های داخلی برنامه (مثل موجودی حساب یا وضعیت سفارش) دسترسی مستقیم ندارد. برای پاسخ دقیق، مدل می‌تواند درخواست اجرای یک ابزار (Tool) را مطرح کند:

```text
User ("موجودی حساب من چقدر است؟")
  ↓
LLM (درخواست اجرای ابزار get_balance)
  ↓
Application / Tool (اعتبارسنجی، بررسی دسترسی و خواندن از دیتابیس)
  ↓
LLM Response (توضیح نتیجه به زبان طبیعی)
```

**اصل کلیدی:** مدل فقط ابزار را انتخاب یا درخواست می‌کند؛ **کد برنامه مسئول اعتبارسنجی، بررسی مجوز و اجرای واقعی آن است.** مدل هرگز نباید صرفاً با ادعای خودش به اطلاعات حساس دسترسی پیدا کند.

### 2. چرخه ۵ مرحله‌ای Tool Calling

1. **تعریف ابزارها:** نام، توضیح و Tool Schema ورودی به مدل معرفی می‌شود.
2. **انتخاب ابزار توسط مدل:** مدل درخواست فراخوانی یک ابزار با آرگومان‌های مشخص برمی‌گرداند.
3. **اعتبارسنجی و مجوزدهی:** برنامه ساختار ورودی (با [[Pydantic]])، هویت کاربر و مجاز بودن عملیات ([[Authentication & Authorization|Authorization]]) را بررسی می‌کند.
4. **اجرای ابزار:** کد Python تابع مربوطه را اجرا کرده و خطاهای آن را به‌صورت کنترل‌شده مدیریت می‌کند.
5. **ارسال نتیجه به مدل:** نتیجه معتبر ابزار به مدل برمی‌گردد تا پاسخ نهایی تولید شود (یا در صورت نیاز ابزار دیگری فراخوانی شود).

### 3. Dispatcher و `dict[str, Callable[..., Any]]`

برای جلوگیری از اجرای توابع دلخواه توسط مدل، یک **Allowlist** از ابزارهای مجاز در یک دیکشنری تعریف می‌کنیم:
- `dict[str, ...]` یعنی کلیدها رشته (نام ابزار) هستند.
- `Callable[..., Any]` یعنی مقدار دیکشنری یک شیء قابل فراخوانی (مثل تابع) با هر امضای پارامتر (`...`) و هر نوع خروجی (`Any`) است.
- **نکته مهم:** `Callable[..., Any]` فقط یک Type Hint است و در زمان اجرا اعتبارسنجی پارامترها را انجام نمی‌دهد؛ اعتبارسنجی واقعی باید برای هر ابزار با [[Pydantic]] انجام شود.
- **مرجع تابع در برابر اجرای تابع:**
  - `get_order_status` (بدون پرانتز) → ذخیره خود تابع (Function Reference) برای اجرای بعدی
  - `get_order_status()` (با پرانتز) → اجرای فوری تابع هنگام ساخت دیکشنری و ذخیره مقدار بازگشتی آن

### 4. ریسک‌ها و راهکارهای Production

| ریسک | راهکار |
| --- | --- |
| آرگومان نامعتبر | اعتبارسنجی با Pydantic برای هر ابزار |
| ابزار ناشناخته | Allowlist ابزارهای مجاز |
| دسترسی غیرمجاز | بررسی [[Authentication & Authorization\|Authorization]] در سمت سرور |
| اجرای تکراری عملیات تغییردهنده | [[Idempotency\|Idempotency Key]] (مثلاً برای `cancel_order`) |
| خطای ابزار | خروجی خطای کنترل‌شده (جلوگیری از شکست کل درخواست) |
| طولانی شدن اجرا | Timeout و محدودیت منابع |
| درخواست مخرب مدل | محدودسازی ورودی و دسترسی ابزار |

تفاوت مهم ابزارها: `get_order_status` صرفاً خواندنی (Read-only) است، اما `cancel_order` عملیات تغییردهنده (Mutating) انجام می‌دهد و نیازمند کنترل مجوز و سیاست جلوگیری از اجرای تکراری است.

## Why It Matters

Tool Calling پل ارتباطی بین یک چت‌بات متنی و یک AI Assistant واقعی است که می‌تواند داده زنده بخواند یا اقدام واقعی انجام دهد. بدون مرزبندی دقیق (Allowlist، Validation، Authorization و کنترل خطا)، یک مدل خطاکار یا یک [[Prompt Injection]] می‌تواند به داده‌های غیرمجاز دسترسی پیدا کند یا عملیات مخرب انجام دهد.

## Connection to Existing Knowledge

- ذخیره مرجع تابع در دیکشنری [[Python]] معادل Function Reference در [[Kotlin]] است:
  ```kotlin
  val tools: Map<String, (String) -> String> = mapOf(
      "get_order_status" to ::getOrderStatus
  )
  ```
  `::getOrderStatus` در Kotlin دقیقاً همان نقش `get_order_status` بدون پرانتز در Python را دارد.
- اعتبارسنجی آرگومان‌های ابزار ادامه‌ی مستقیم مهارت [[Session_27_structured_outputs_schema_validation]] با Pydantic است.

## Practical Examples

### تعریف Tool Schema، ابزار و Dispatcher ساده

```python
from typing import Any, Callable
from pydantic import BaseModel, Field


class OrderStatusInput(BaseModel):
    order_id: str = Field(min_length=1, max_length=50)


def get_order_status(order_id: str) -> dict[str, str]:
    # Simulated result
    return {
        "order_id": order_id,
        "status": "shipped",
    }


TOOLS: dict[str, Callable[..., Any]] = {
    "get_order_status": get_order_status,
}


def execute_tool(tool_name: str, arguments: dict[str, Any]) -> Any:
    tool = TOOLS.get(tool_name)

    if tool is None:
        raise ValueError("Unknown tool")

    validated = OrderStatusInput.model_validate(arguments)

    return tool(**validated.model_dump())
```

> محدودیت نمونه آموزشی بالا: فقط برای یک ابزار (`OrderStatusInput`) نوشته شده است؛ در سیستم چندابزاری، هر ابزار باید Schema اعتبارسنجی، مدیریت خطا و سیاست Authorization مخصوص به خود را داشته باشد.

### تفاوت ذخیره مرجع تابع با اجرای فوری آن

```python
# حالت اول: ذخیره مرجع تابع (درست برای Dispatcher)
TOOLS = {
    "status": get_order_status,
}
result = TOOLS["status"]("ORD-123")

# حالت دوم: اجرای فوری تابع (اشتباه برای Dispatcher)
TOOLS = {
    "status": get_order_status(),  # نتیجه تابع ذخیره می‌شود، نه خود تابع!
}
```

## Production Considerations

- هر ابزار باید Schema اعتبارسنجی اختصاصی خود را داشته باشد؛ تکیه به `Callable[..., Any]` هیچ تضمینی روی صحت آرگومان‌ها در Runtime نمی‌دهد.
- بررسی مجوز ([[Authentication & Authorization|Authorization]]) باید پیش از اجرای ابزار انجام شود، نه بعد از خواندن یا تغییر داده.
- خطاهای اجرای ابزار باید به‌صورت کنترل‌شده مدیریت شوند تا کل جریان مکالمه کرش نکند و اطلاعات حساس نشت نکند.

## Common Mistakes

- گذاشتن پرانتز `()` جلوی نام تابع هنگام ثبت آن در دیکشنری `TOOLS`.
- تصور اینکه مدل زبانی مستقیماً تابع Python را اجرا می‌کند یا اعتبارسنجی [[JSON]] به‌تنهایی برای امنیت کافی است.
- عدم بررسی Authorization قبل از اجرای ابزارهای حساس یا تغییردهنده (مثل `cancel_order`).
- یکسان دیدن ابزارهای Read-only با ابزارهای Mutating و نداشتن [[Idempotency|Idempotency Key]].

## Exercises

پروژه تمرینی پیشنهادی در مسیر `docs/learning/exercises/session-28-tool-calling/`:
- تعریف دو ابزار `get_order_status` و `cancel_order`
- تعریف Schema جداگانه با Pydantic برای هر ابزار
- پیاده‌سازی Dispatcher با Allowlist
- مدیریت ابزار ناشناخته، ورودی نامعتبر و جلوگیری از لغو سفارش تکراری
- نوشتن تست‌های [[pytest]]

## My Answers and Review

- **سؤال کاربر درباره سینتکس Python:** کاربر پرسید `TOOLS: dict[str, Callable[..., Any]] = {"get_order_status": get_order_status}` در پایتون چیست؟ ← منتور تکه‌تکه (`dict[str, ...]`، `Callable[..., Any]`، مرجع تابع بدون پرانتز و معادل `::getOrderStatus` در Kotlin) را توضیح داد.
- **پاسخ کاربر به Checkpoint سشن ۲۸ (ترتیب اجرا برای `cancel_order`):**
  - پاسخ کاربر: «برنامه درخواست را اعتبارسنجی و مجوز را بررسی می‌کند، سپس تابع را اجرا می‌کند.»
  - بازخورد منتور: ترتیب `Validation → Authorization → Tool Execution` **درست است**. منتور دو نکته تکمیلی اضافه کرد (اعتبارسنجی آرگومان‌های مدل با Schema + مدیریت کنترل‌شده خطا و نتیجه ابزار) و یک سؤال تکمیلی پرسید (اگر ورودی معتبر باشد ولی کاربر مجوز نداشته باشد، آیا اجرا باید قبل از دسترسی به اطلاعات متوقف شود و چرا؟).
- **پاسخ کاربر به سؤال `Callable` (تفاوت `get_order_status()` با `get_order_status`):**
  - پاسخ کاربر: «تابع همان لحظه اجرا می‌شود و نتیجه‌اش ذخیره می‌شود.»
  - بازخورد منتور: **درست است (گزینه b). ✅** و سؤال بعدی درباره محدودیت `Callable[..., Any]` در تضمین صحت آرگومان‌ها مطرح شد.
- **Status:** `IN_PROGRESS` — پیاده‌سازی عملی تمرین `session-28-tool-calling` در Git و پاسخ دو سؤال تکمیلی باقی مانده است.

## Key Takeaways

- در Tool Calling مدل فقط درخواست اجرای ابزار را پیشنهاد می‌دهد؛ برنامه با ترتیب `Allowlist → Pydantic Validation → Authorization → Controlled Execution` مسئول اجرای امن آن است.
- در Dispatcher باید **مرجع تابع** (بدون پرانتز) را در دیکشنری ذخیره کرد تا در زمان فراخوانی با آرگومان‌های اعتبارسنجی‌شده اجرا شود.
- `Callable[..., Any]` فقط Type Hint است و اعتبارسنجی Runtime هر ابزار باید با Schema جداگانه Pydantic انجام شود.

## Review Questions

1. اگر مدل درخواست اجرای `get_order_status` را با ورودی معتبر بدهد اما کاربر اجازه دسترسی به آن سفارش را نداشته باشد، چرا اجرای ابزار باید قبل از دسترسی به اطلاعات متوقف شود؟
2. چرا `Callable[..., Any]` انعطاف‌پذیر است اما به‌تنهایی صحت آرگومان‌های ارسالی به هر ابزار را تضمین نمی‌کند؟
3. چه تفاوتی بین ثبت `get_order_status` و `get_order_status()` در دیکشنری `TOOLS` وجود دارد؟
4. چرا ابزارهایی مثل `cancel_order` نیازمند محافظت‌های بیشتری نسبت به `get_order_status` هستند؟

## Related Notes

- [[MOC_Phase_3_Structured_Outputs_Tools]]

- [[Session_27_structured_outputs_schema_validation]]
- [[Session_29_tool_calling_reliability]]
