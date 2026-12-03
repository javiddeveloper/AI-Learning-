---
title: "Session 27 — Structured Outputs & Schema Validation"
session: 27
phase: "Phase 3 — Structured Outputs & Tool Calling"
type: learning-session
status: practicing
aliases:
  - "Session 27"
  - "Structured Outputs & Schema Validation"
moc: "[[MOC_Phase_3_Structured_Outputs_Tools]]"
prev: "[[Session_26_llm_reliability_cost_latency]]"
next: "[[Session_28_function_tool_calling]]"
tags:
  - ai-learning
  - session
  - structured-outputs
  - pydantic
  - schema-validation
  - pytest
  - llm
---

# Session 27 — Structured Outputs & Schema Validation

## Learning Objectives

- تبدیل خروجی غیرقابل‌پیش‌بینی [[LLM]] به داده ساختاریافته، معتبر و قابل استفاده در Backend با [[Pydantic]]
- درک تفاوت [[JSON|JSON Mode]]، [[Structured Outputs]] و اعتبارسنجی سمت برنامه با [[Pydantic]]
- استفاده از `model_validate()` و `model_validate_json()` همراه با `Literal` و `Field(ge=..., le=...)`
- طراحی مسیر مدیریت خروجی نامعتبر (Retry محدود، Fallback یا ترکیب هر دو) پیش از ورود به Business Logic
- تسلط بر ۷ مفهوم کلیدی [[Python]] و [[pytest]] برای تست سیستم‌های AI (`pytest.raises`، `pytest.mark.parametrize`، `pytest.approx`، `nonlocal` و Closure، `str.replace` و f-string، `Callable` و `TypeVar`)

## Concepts

### 1. مسئله خروجی غیرقابل‌پیش‌بینی LLM

در یک API با [[FastAPI]]، وقتی از مدل می‌خواهیم اطلاعاتی مانند دسته‌بندی تیکت (`category`, `priority`, `requires_human`) را استخراج کند، مدل ممکن است:
- متن معمولی به‌جای JSON تولید کند
- مقدار نامعتبر برای `priority` (مثلاً `5` یا رشته) برگرداند
- فیلدهای ضروری را حذف کند
- مقادیر خارج از محدوده مجاز بدهد

راهکار: تعریف قرارداد با [[Pydantic|Schema]] و اعتبارسنجی خروجی پیش از ورود به Business Logic:

```text
User Request → LLM + Output Schema → Pydantic Validation
                                         ├── Valid   → Business Logic
                                         └── Invalid → Controlled Error / Limited Retry
```

### 2. تفاوت JSON Mode، Structured Outputs و Pydantic

| مکانیزم | نقش و سطح تضمین |
| --- | --- |
| [[JSON\|JSON Mode]] | مدل را به تولید JSON معتبر هدایت می‌کند، اما ساختار و فیلدهای مورد انتظار را به‌تنهایی تضمین نمی‌کند |
| [[Structured Outputs]] | در APIهایی که پشتیبانی می‌کنند، مدل را ملزم به پیروی از Schema مشخص می‌کند |
| Pydantic | داده دریافتی را در سمت برنامه (Runtime) اعتبارسنجی می‌کند (`model_validate` برای دیکشنری/آبجکت Python و `model_validate_json` برای JSON خام) |

حتی هنگام استفاده از [[Structured Outputs]] هم باید خطاهای API، پاسخ ناقص، محدودیت‌های Schema و خطاهای اجرایی را در برنامه مدیریت کرد.

### 3. هفت مفهوم کلیدی Python و pytest در تست‌های AI (Sessions 26 & 27)

1. **ساختار تست (`def test_...` + `assert`):** [[pytest]] توابعی را که با `test_` شروع می‌شوند اجرا می‌کند و `assert` قابلیت داخلی [[Python]] است.
2. **`pytest.raises` (Context Manager با `with`):** بررسی می‌کند که خطای مورد انتظار دقیقاً رخ دهد؛ اگر خطا رخ ندهد یا خطای دیگری بیفتد، تست Fail می‌شود.
3. **`@pytest.mark.parametrize`:** [[Decorators|Decorator]] برای اجرای یک تابع تست با چند ورودی مجزا که هر ورودی به‌عنوان یک تست مستقل گزارش می‌شود.
4. **`pytest.approx`:** مقایسه امن اعداد اعشاری (`float`) با حاشیه خطای مجاز (جلوگیری از خطای دقت ممیز شناور مثل `0.30000000000000004` در تست Cost و Latency).
5. **`nonlocal` و [[Python|Closure]]:** امکان تغییر متغیر شمارنده تعریف‌شده در تابع بیرونی از داخل تابع داخلی (مثلاً شمارش `provider_calls` برای اطمینان از اینکه Cost Guard قبل از فراخوانی Provider درخواست را رد کرده است).
6. **`str.replace` و `f-string`:** ساخت رشته‌های تستی جدید (چون `str` در Python تغییرناپذیر است)؛ در `f-string` برای تولید آکولاد واقعی JSON از `{{` و `}}` استفاده می‌شود (هرچند در پروژه واقعی `json.dumps()` مطمئن‌تر است).
7. **`TypeVar` و `Callable[[], T]`:** تعریف Generic برای تابعی بدون آرگومان با خروجی نوع `T`. نکته مهم: Type Hintها در Runtime نوع داده را enforce نمی‌کنند و برای اعتبارسنجی Runtime به Pydantic نیاز داریم.

## Why It Matters

در سیستم‌های مالی، پشتیبانی یا AI Agentها نمی‌توان مستقیماً به متن خروجی [[LLM]] اعتماد کرد. اعتبارسنجی با Pydantic مرز ایمنی بین خروجی غیرقطعی مدل و Business Logic قطعی Backend را ایجاد می‌کند. همچنین تسلط بر ابزارهای [[pytest]] برای تست Failure Pathها (JSON خراب، مقدار خارج از بازه، رد درخواست پرهزینه) در AI Engineering حیاتی است.

## Connection to Existing Knowledge

- مقایسه‌های [[Kotlin]] / JUnit برای تست‌های pytest:
  - `def test_...` + `assert` ↔ `@Test` + `assertEquals(...)`
  - `with pytest.raises(InvalidModelOutputError):` ↔ `assertThrows<InvalidModelOutputException> { ... }`
  - `@pytest.mark.parametrize("priority", [0, 4, -1])` ↔ `@ParameterizedTest` + `@ValueSource(ints = [0, 4, -1])`
  - `TypeVar("T")` و `Callable[[], T]` ↔ Generics و Function Types در [[Kotlin]]
  - نکته: `@` در Python یک **Decorator** است که از نظر سازوکار دقیقاً با Annotation در Kotlin یکی نیست.

## Practical Examples

### تعریف Schema و اعتبارسنجی با Pydantic

```python
from typing import Literal
from pydantic import BaseModel, Field


class TicketClassification(BaseModel):
    category: Literal["billing", "technical", "account"]
    priority: int = Field(ge=1, le=3)
    requires_human: bool


raw_output = {
    "category": "billing",
    "priority": 2,
    "requires_human": True,
}

ticket = TicketClassification.model_validate(raw_output)
print(ticket.category)
print(ticket.priority)
```

### نمونه‌های تست pytest (Sessions 26 & 27)

```python
# 1. تست ساده
def test_valid_json_is_parsed_and_validated():
    ticket = parse_ticket_output(VALID_JSON)
    assert ticket.priority == 3


# 2. تست خطا با pytest.raises
def test_non_json_output_is_rejected():
    with pytest.raises(InvalidModelOutputError):
        parse_ticket_output("This is not JSON")


# 3. تست پارامتری با pytest.mark.parametrize
@pytest.mark.parametrize("priority", [0, 4, -1])
def test_priority_outside_allowed_range_is_rejected(priority):
    raw = VALID_JSON.replace('"priority": 3', f'"priority": {priority}')
    with pytest.raises(InvalidModelOutputError):
        parse_ticket_output(raw)


# 4. مقایسه اعداد اعشاری با pytest.approx
def test_latency_in_milliseconds():
    assert latency_ms(10.0, 10.25) == pytest.approx(250.0)


# 5. تست Cost Guard با nonlocal و Closure
def test_cost_guard_prevents_provider_call_when_over_budget():
    provider_calls = 0

    def provider_call():
        nonlocal provider_calls
        provider_calls += 1
        return "response"

    with pytest.raises(ValueError):
        run_with_cost_guard(
            estimated_cost=0.05,
            max_cost=0.01,
            provider_call=provider_call,
        )

    assert provider_calls == 0
```

### نمونه Generic با `TypeVar` و `Callable`

```python
from collections.abc import Callable
from typing import TypeVar

T = TypeVar("T")


def run_with_cost_guard(
    estimated_cost: float,
    max_cost: float,
    provider_call: Callable[[], T],
) -> T:
    ...
```

## Production Considerations

- خروجی مدل را همیشه قبل از اجرای عملیات حساس اعتبارسنجی کن.
- برای مقادیر حساس مانند مبلغ، شناسه کاربر و وضعیت تراکنش، قواعد تجاری (Business Rules) جداگانه از اعتبارسنجی ساختاری داشته باش.
- برای خروجی نامعتبر، Retry نامحدود قرار نده؛ تعداد تلاش‌ها و هزینه را محدود کن و مسیر Fallback کنترل‌شده داشته باش.
- خطاهای اعتبارسنجی را لاگ کن، اما اطلاعات محرمانه و داده‌های حساس کاربر را در Log قرار نده.

## Common Mistakes

- تصور اینکه [[JSON|JSON Mode]] به‌تنهایی رعایت Schema و محدوده مقادیر را تضمین می‌کند.
- تصور اینکه Type Hintهای Python در Runtime از ورود داده نامعتبر جلوگیری می‌کنند.
- مقایسه مستقیم اعداد اعشاری (`==`) در تست‌ها به جای `pytest.approx`.
- گذاشتن Retry نامحدود هنگام شکست Validation خروجی مدل.

## Exercises

پروژه تمرین در مخزن: `docs/learning/exercises/session-27-structured-outputs/` (`main.py`، `test_main.py`، `README.md`) شامل:
- تعریف Schema با Pydantic و اعتبارسنجی نوع، محدوده و مقادیر
- مدیریت JSON نامعتبر و جلوگیری از ورود خروجی نامعتبر به Business Logic
- تست خروجی معتبر، مقدار خارج از محدوده، دسته‌بندی نامعتبر و فیلد مفقود با Mock (بدون API Key)

## My Answers and Review

- کاربر JSON آزمایشی زیر را ارسال کرد:
  ```json
  {
    "category": "billing",
    "priority": 3,
    "requires_human": true
  }
  ```
  ← منتور تأیید کرد که از نظر ساختاری با `TicketClassification` معتبر است (`category="billing"`, `priority=3` در بازه ۱ تا ۳، `requires_human=true`).
- کاربر از منتور خواست تمرین‌های Session 26 و 27 را پیاده‌سازی و تکمیل کند:
  - منتور **Session 26** را با ۲۳ تست موفق در Git ثبت و `COMPLETED` کرد.
  - منتور **Session 27** را با ۱۱ تست موفق در Git پیاده‌سازی کرد و روی وضعیت `PRACTICING` نگه داشت (تا کاربر بتواند دلیل مهندسی اعتبارسنجی خروجی LLM و سیاست برخورد با خروجی نامعتبر را با زبان خودش توضیح دهد).
- کاربر پرسید: «بخش test ها رو توضیح میدی بعضی چیزا هستن که من نخوندمشون توی پایتون» ← منتور هر ۷ مفهوم تست و پایتون (`test_`, `pytest.raises`, `parametrize`, `approx`, `nonlocal`, `replace`/`f-string`, `Callable`/`TypeVar`) را با معادل‌های [[Kotlin]] و JUnit توضیح داد و یک آزمون کوتاه ۳ سؤالی مطرح کرد (پاسخ آزمون در این چت ثبت نشده است).
- **Status:** `PRACTICING` — کد و ۱۱ تست پیاده‌سازی شده، اما توضیح مفهومی کاربر و پاسخ تمرین کوتاه تست‌ها باقی مانده است.

## Key Takeaways

- Pydantic (`model_validate` / `model_validate_json`) لایه اعتبارسنجی Runtime برای محافظت از Business Logic در برابر خروجی‌های نامعتبر [[LLM]] است.
- JSON Mode فقط JSON معتبر می‌دهد؛ Structured Outputs خروجی را به Schema محدود می‌کند؛ اما در هر حالت Validation و مدیریت خطا در برنامه ضروری است.
- ابزارهای `pytest.raises`، `@pytest.mark.parametrize`، `pytest.approx` و الگوی `nonlocal` برای نوشتن تست‌های دقیق و بدون هزینه در سیستم‌های AI کلیدی هستند.

## Review Questions

1. تفاوت JSON Mode، Structured Outputs و اعتبارسنجی Pydantic چیست؟
2. اگر خروجی مدل نامعتبر باشد (مثلاً `priority = 5`)، در Production کدام استراتژی را انتخاب می‌کنی (Retry محدود، Fallback یا ترکیبی) و چرا؟
3. اگر داخل بلوک `with pytest.raises(ValueError):` هیچ خطایی رخ ندهد، نتیجه تست چه می‌شود؟
4. چرا در تست Cost Guard از `nonlocal provider_calls` استفاده می‌کنیم و بررسی `provider_calls == 0` چه چیزی را اثبات می‌کند؟

## Related Notes

- [[MOC_Phase_3_Structured_Outputs_Tools]]

- [[Session_25_prompt_engineering]]
- [[Session_26_llm_reliability_cost_latency]]
- [[Session_28_function_tool_calling]]
