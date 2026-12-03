---
title: "Session 29 — Reliable Tool-Using AI"
session: 29
phase: "Phase 3 — Structured Outputs & Tool Calling"
type: learning-session
status: completed
aliases:
  - "Session 29"
  - "Reliable Tool-Using AI"
moc: "[[MOC_Phase_3_Structured_Outputs_Tools]]"
prev: "[[Session_28_function_tool_calling]]"
next: "[[Session_30_embeddings_semantic_representation]]"
tags:
  - ai-learning
  - session
  - tool-calling
  - reliability
  - idempotency
  - race-condition
  - postgresql
  - pydantic
  - phase-3
---

# Session 29 — Reliable Tool-Using AI

## Learning Objectives

- امن، قابل‌اعتماد و قابل‌کنترل کردن اجرای ابزارها در سیستم‌های [[Tool Calling]]
- شناخت سه مشکل اصلی اجرای ابزارها: شکست سرویس بیرونی، ورودی نامعتبر مدل و عملیات حساس
- درک عمیق [[Idempotency]] (هم‌توانی) در عملیات مالی و چرایی ناکافی بودن حافظه (`dict` در [[Python]]) در برابر [[Idempotency|Race Condition]]
- استفاده از قید `UNIQUE` در [[PostgreSQL]]، تراکنش‌ها و ارسال `idempotency_key` به سرویس پرداخت بیرونی
- اعتبارسنجی یکسان بودن پارامترها هنگام استفاده مجدد از یک `idempotency_key` و تست آن با [[pytest]]

## Concepts

### 1. سه مشکل اصلی در اجرای ابزارها

مدل فقط اجرای ابزار را **پیشنهاد** می‌کند و Application تصمیم می‌گیرد آیا اجرا مجاز است یا نه (مشابه تفاوت دریافت درخواست HTTP با اجرای واقعی پس از Authentication و Authorization):
1. **ابزار شکست می‌خورد** (مثلاً قطعی موقت دیتابیس): مدیریت خطا و Retry محدود فقط برای خطاهای موقت.
2. **مدل ورودی نامعتبر می‌فرستد** (مثلاً `{"order_id": -10}`): اعتبارسنجی با [[Pydantic]] (مثل `Field(gt=0)`) پیش از اجرا.
3. **ابزار عملیات حساس انجام می‌دهد** (مثلاً بازپرداخت وجه `refund_order`): بررسی [[Authentication & Authorization|Authorization]] در Application و در صورت نیاز تأیید انسانی؛ خروجی مدل به‌تنهایی مجوز اجرا نیست.

### 2. Idempotency (هم‌توانی) در عملیات مالی

اگر مدل یا شبکه یک درخواست بازپرداخت را دو بار ارسال کند، **Application و لایه اجرای ابزار** مسئولند تضمین کنند تکرار درخواست، اثر مالی جدیدی ایجاد نمی‌کند:
- درخواست اول با `idempotency_key="refund-123"` اجرا و نتیجه ذخیره می‌شود.
- درخواست دوم با همان کلید و همان پارامترها، نتیجه ثبت‌شده قبلی را برمی‌گرداند بدون اینکه بازپرداخت دومی انجام شود.
- **قانون حیاتی پارامترها:** اگر همان `idempotency_key` با پارامترهای متفاوت ارسال شود (مثلاً اول مبلغ `500` و بعد مبلغ `800`)، درخواست دوم باید **رد شود** (`ValueError` / خطای تعارض).

### 3. Race Condition و چرایی ناکافی بودن `dict` در حافظه

بررسی `if idempotency_key in refund_results:` در حافظه (یا حتی الگوی ساده `find_refund` سپس `create_refund` بدون قید دیتابیس) در برابر درخواست‌های هم‌زمان امن نیست:
- درخواست A کلید را بررسی می‌کند ← وجود ندارد.
- درخواست B پیش از ثبت نتیجه A، کلید را بررسی می‌کند ← چیزی پیدا نمی‌کند.
- هر دو درخواست `process_refund()` را اجرا می‌کنند ← **دو بار پول برگردانده می‌شود!** ([[Idempotency|Race Condition]]).
- علاوه بر این، حافظه با Restart سرور پاک می‌شود.

### 4. راهکار Production برای Idempotency

1. **Database (`UNIQUE` Constraint):** تعریف قید `UNIQUE` روی ستون `idempotency_key` در [[PostgreSQL]] تضمین می‌کند در درخواست‌های هم‌زمان فقط یک رکورد ذخیره شود و دومی خطای نقض یکتایی بگیرد. در صورت تکراری بودن و یکسان بودن پارامترها (`order_id`, `amount`)، نتیجه درخواست اول برگردانده می‌شود.
2. **ذخیره پارامترهای درخواست اولیه:** نگهداری `idempotency_key`, `order_id`, `amount`, `status`, `response` تا مشخص شود درخواست تکراری دقیقاً همان درخواست قبلی است.
3. **Transaction:** مدیریت هماهنگ ثبت کلید و تغییر وضعیت عملیات.
4. **External Payment API:** ارسال همان `idempotency_key` به درگاه/سرویس پرداخت بیرونی؛ زیرا جلوگیری از تکرار در دیتابیس داخلی به‌تنهایی جلوی تکرار عملیات در سرویس خارجی (مثلاً در صورت خاموش شدن سرور پس از پرداخت و قبل از ثبت در دیتابیس) را نمی‌گیرد.

### 5. جدول ملاحظات Production در Tool Calling

| مسئله | راهکار |
| --- | --- |
| ابزار ناشناخته | Allowlist ابزارهای مجاز |
| ورودی نامعتبر | [[Pydantic]] Validation |
| خطای موقت سرویس | Retry محدود با Backoff |
| اجرای تکراری عملیات مالی | Idempotency Key + `UNIQUE` + مقایسه پارامترها |
| درخواست غیرمجاز | [[Authentication & Authorization\|Authorization]] مستقل از مدل |
| اجرای طولانی | Timeout و محدودیت منابع |
| خطای ابزار | خطای کنترل‌شده و ثبت Log |

همچنین نباید هر خطایی را بی‌قیدوشرط به مدل برگردانیم و اجازه دهیم بی‌نهایت تلاش کند؛ تعداد مراحل، هزینه و زمان کل Workflow باید محدود باشد.

## Why It Matters

در ابزارهای مالی یا تغییردهنده (مثل `refund_order`)، حتی یک خطای هم‌زمانی یا Retry بی‌احتیاط می‌تواند منجر به ضرر مالی مستقیم (بازپرداخت دوگانه) شود. ترکیب Validation، Authorization، قید `UNIQUE` در دیتابیس، بررسی تطابق پارامترها و Idempotency در سرویس بیرونی، اجرای ابزار را به سطح Production می‌رساند.

## Connection to Existing Knowledge

- این جلسه مستقیماً مفاهیم [[Session_28_function_tool_calling]] (Dispatcher و Allowlist)، [[Session_27_structured_outputs_schema_validation]] (`Pydantic` و `pytest.raises`) و پایگاه داده [[PostgreSQL]] (`UNIQUE` و Transaction) را به هم وصل می‌کند.
- استفاده از `Decimal` برای مبالغ مالی ادامه‌ی نکته Production در [[Session_26_llm_reliability_cost_latency]] است.

## Practical Examples

### اعتبارسنجی ورودی و Allowlist ابزار

```python
from pydantic import BaseModel, Field


class OrderStatusInput(BaseModel):
    order_id: int = Field(gt=0)


def get_order_status(order_id: int) -> dict[str, str]:
    return {
        "status": "shipped",
        "message": f"Order {order_id} is shipped",
    }


TOOLS = {
    "get_order_status": get_order_status,
}


def execute_tool(name: str, arguments: dict) -> dict:
    tool = TOOLS.get(name)

    if tool is None:
        raise ValueError("Unknown tool")

    if name == "get_order_status":
        validated = OrderStatusInput.model_validate(arguments)
        return tool(order_id=validated.order_id)

    raise ValueError("Unsupported tool")
```

### پیاده‌سازی آموزشی `refund_order` با Idempotency و بررسی تطابق پارامترها

```python
from decimal import Decimal

refund_results: dict[str, dict] = {}


def refund_order(
    order_id: int,
    amount: Decimal,
    idempotency_key: str,
) -> dict:
    existing = refund_results.get(idempotency_key)

    if existing:
        if (
            existing["order_id"] != order_id
            or existing["amount"] != str(amount)
        ):
            raise ValueError(
                "Idempotency key reused with different parameters"
            )

        return existing["response"]

    response = {
        "order_id": order_id,
        "amount": str(amount),
        "status": "refunded",
    }

    refund_results[idempotency_key] = {
        "order_id": order_id,
        "amount": str(amount),
        "response": response,
    }

    return response
```

### تست pytest برای رد کردن کلید تکراری با مبلغ متفاوت

```python
from decimal import Decimal
import pytest


def test_rejects_same_key_with_different_amount():
    refund_order(
        order_id=10,
        amount=Decimal("500"),
        idempotency_key="refund-123",
    )

    with pytest.raises(ValueError):
        refund_order(
            order_id=10,
            amount=Decimal("800"),
            idempotency_key="refund-123",
        )
```

> نکته تست: این تست به وضعیت مشترک `refund_results` وابسته است؛ برای تست‌های مستقل باید داده تست را جدا کرد یا از `fixture` استفاده کرد.

## Production Considerations

- هیچ‌گاه در Production برای Idempotency به `dict` درون حافظه تکیه نکن (هم با Restart پاک می‌شود و هم در برابر Race Condition آسیب‌پذیر است).
- الگوی `find_refund` سپس `create_refund` بدون قید `UNIQUE` در دیتابیس همچنان در معرض Race Condition است.
- علاوه بر قید `UNIQUE` روی `idempotency_key`، مقایسه پارامترهای اصلی (`order_id`, `amount`) برای رد کردن سوءاستفاده یا خطای استفاده مجدد از کلید ضروری است.
- برای عملیات مالی که سرویس پرداخت بیرونی را صدا می‌زنند، کلید Idempotency باید به سرویس بیرونی هم ارسال شود تا در صورت Crash سرور بین پرداخت و ذخیره در دیتابیس، تکرار رخ ندهد.

## Common Mistakes

- انتظار اینکه خود [[LLM]] یا [[Pydantic]] جلوی اجرای تکراری عملیات مالی را بگیرد.
- تکیه به `dict` در حافظه یا بررسی غیرتراکنشی (`find` سپس `create`) برای جلوگیری از اجرای تکراری هم‌زمان.
- برگرداندن نتیجه بازپرداخت قبلی بدون چک کردن اینکه آیا پارامترهای درخواست دوم (مثل مبلغ) با درخواست اول یکسان است یا نه.
- اجازه دادن به مدل برای Retry نامحدود هنگام خطای ابزار.

## Exercises

طراحی و پیاده‌سازی ابزار `refund_order` با الزامات:
- `order_id` مثبت و مبلغ (`Decimal`) بیشتر از صفر
- بررسی مجوز کاربر قبل از اجرا
- تضمین Idempotency با `idempotency_key`، قید `UNIQUE` و رد درخواست در صورت تفاوت پارامترها
- مدیریت کنترل‌شده خطاها و نوشتن تست‌های مستقل با [[pytest]]

## My Answers and Review

کاربر در این جلسه به ۴ Checkpoint پی‌درپی پاسخ درست داد:
1. **Checkpoint 1 (کدام لایه جلوی بازپرداخت تکراری را می‌گیرد؟):**
   - پاسخ کاربر: «Application و لایه اجرای ابزار باید تکراری بودن عملیات را تضمین کنند.»
   - بازخورد منتور: **درست است. ✅** (توضیح تفاوت Idempotency با صرفاً اجرا نشدن تابع).
2. **Checkpoint 2 (آیا `dict` پایتون در دو درخواست هم‌زمان با یک `idempotency_key` امنیت را تضمین می‌کند؟):**
   - پاسخ کاربر: «نه اصلاً»
   - بازخورد منتور: **درست است.** توضیح دقیق Race Condition و راهکار Production (`UNIQUE` در PostgreSQL، Transaction و ارسال کلید به External Payment API).
3. **Checkpoint 3 (قید `UNIQUE` روی ستون `idempotency_key` در PostgreSQL چه تضمینی می‌دهد؟):**
   - پاسخ کاربر: «که فقط یکی ذخیره می‌شود و دومی خطا می‌گیرد»
   - بازخورد منتور: **دقیقاً درست است. ✅** (با نکته مهم که خطای درخواست دوم در صورت تکرار معتبر باید به بازگرداندن نتیجه درخواست اول تبدیل شود).
4. **Checkpoint 4 (اگر کلید `refund-123` اول با مبلغ `500` و بعد با مبلغ `800` فرستاده شود چه باید کرد؟):**
   - پاسخ کاربر: «ج» (رد درخواست چون کلید قبلاً برای مبلغ متفاوت استفاده شده است).
   - بازخورد منتور: **درست است.** توضیح ضرورت ذخیره و مقایسه پارامترها همراه با کد آموزشی و تست [[pytest]].
- **Checkpoint باز مانده در انتهای چت:** اگر سرور بعد از انجام بازپرداخت واقعی و قبل از ذخیره نتیجه در دیتابیس خاموش شود، چرا ذخیره کردن نتیجه در دیتابیس به‌تنهایی این مشکل را حل نمی‌کند؟
- **Status:** `IN_PROGRESS` — مفاهیم اصلی و ۴ Checkpoint اول با موفقیت گذرانده شده‌اند؛ پاسخ Checkpoint آخر و پیاده‌سازی نهایی با دیتابیس و تست‌های کامل باقی مانده است.

## Key Takeaways

- در [[Tool Calling]]، مدل فقط پیشنهاد می‌دهد؛ Application با Allowlist، Pydantic، [[Authentication & Authorization|Authorization]] و Idempotency امنیت و قابلیت اعتماد را تضمین می‌کند.
- Idempotency در سطح Production نیازمند ترکیب قید `UNIQUE` در PostgreSQL، مقایسه تطابق پارامترهای درخواست اولیه، مدیریت تراکنشی و ارسال همان `idempotency_key` به سرویس پرداخت بیرونی است.
- استفاده مجدد از یک `idempotency_key` با پارامترهای متفاوت (مثلاً مبلغ متفاوت) باید صراحتاً رد شود.

## Review Questions

1. چرا `dict` در حافظه (و حتی الگوی `find_refund` سپس `create_refund` بدون قید `UNIQUE`) در برابر درخواست‌های هم‌زمان دچار Race Condition می‌شود؟
2. چرا قید `UNIQUE` روی `idempotency_key` به‌تنهایی کافی نیست و باید پارامترهای درخواست اولیه (`order_id`, `amount`) را هم مقایسه کنیم؟
3. اگر سرور پس از انجام بازپرداخت واقعی در درگاه پرداخت و پیش از ذخیره نتیجه در دیتابیس خاموش شود، چرا ذخیره در دیتابیس به‌تنهایی از بازپرداخت مجدد جلوگیری نمی‌کند؟
4. چرا نباید به [[LLM]] اجازه دهیم هنگام شکست ابزار بی‌نهایت بار Retry کند؟

## Related Notes

- [[MOC_Phase_3_Structured_Outputs_Tools]]

- [[Session_26_llm_reliability_cost_latency]]
- [[Session_27_structured_outputs_schema_validation]]
- [[Session_28_function_tool_calling]]
