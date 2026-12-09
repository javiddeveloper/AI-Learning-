---
title: "Session 26 — LLM Reliability, Cost & Latency"
session: 26
phase: "Phase 2 — LLM Engineering"
type: learning-session
status: completed
aliases:
  - "Session 26"
  - "LLM Reliability, Cost & Latency"
moc: "[[MOC_Phase_2_LLM_Engineering]]"
prev: "[[Session_25_prompt_engineering]]"
next: "[[Session_27_structured_outputs_schema_validation]]"
tags:
  - ai-learning
  - session
  - reliability
  - cost
  - latency
  - ttft
  - rate-limit
  - retry
  - fallback
  - llm
---

# Session 26 — LLM Reliability, Cost & Latency

## Learning Objectives

- تبدیل فراخوانی ساده [[LLM]] به یک سرویس قابل‌اعتماد، قابل‌اندازه‌گیری و مناسب Production
- محاسبه [[Tokens|Token Usage]] و هزینه درخواست‌ها بر اساس تفکیک Input Tokens و Output Tokens
- درک دقیق [[Latency & Cost|Latency]]، تفکیک [[Latency & Cost|TTFT]] (Time to First Token) از [[Latency & Cost|Total Latency]] و اهمیت صدک‌های `p50`، `p95` و `p99`
- تمایز میان [[Retry & Backoff|Rate Limit]]، [[Retry & Backoff|Timeout]] و [[Retry & Backoff|Retry]] و طراحی سیاست Retry امن (Exponential Backoff، `Jitter`، `Retry-After`، `max_attempts` و `Deadline`)
- طراحی Fallback و [[LLM|Model Selection]] بر اساس کیفیت، هزینه، Latency، ظرفیت و قابلیت‌های مدل

## Concepts

### 1. Token Usage و محاسبه هزینه (Cost Calculation)

هر درخواست [[LLM]] معمولاً دو نوع مصرف دارد:
- **Input Tokens:** پیام‌ها، دستورالعمل‌ها، تاریخچه و Context ارسالی به مدل.
- **Output Tokens:** توکن‌هایی که مدل برای تولید پاسخ مصرف می‌کند.

چون قیمت Input و Output معمولاً متفاوت است، هزینه جداگانه محاسبه می‌شود:

$$\text{Cost} = \frac{\text{input\_tokens} \times \text{input\_price\_per\_million}}{1{,}000{,}000} + \frac{\text{output\_tokens} \times \text{output\_price\_per\_million}}{1{,}000{,}000}$$

مثال آموزشی: با `2,000` توکن ورودی (\$2 به ازای هر میلیون) و `500` توکن خروجی (\$8 به ازای هر میلیون)، هزینه درخواست برابر `$0.008` است.

### 2. Latency؛ تفکیک TTFT و Total Latency

Latency مدت‌زمانی است که یک عملیات از لحظه شروع تا لحظه موردنظر طول می‌کشد (شامل زمان شبکه رفت‌وبرگشت، پردازش Backend، صف انتظار Provider و زمان تولید پاسخ توسط مدل).

دو معیار اصلی در سرویس‌های LLM:
- **TTFT (Time to First Token):** زمان از شروع درخواست تا رسیدن اولین بخش پاسخ؛ در تجربه [[Streaming & SSE|Streaming]] حیاتی است.
- **Total Latency:** زمان کل از شروع درخواست تا دریافت کامل پاسخ؛ برای درخواست‌های معمولی و پردازش‌های Backend مهم است.

```text
Timeline یک درخواست LLM:
0 ms     → درخواست ارسال می‌شود
400 ms   → اولین بخش پاسخ می‌رسد (TTFT = 400 ms)
3000 ms  → کل پاسخ دریافت می‌شود (Total Latency = 3000 ms)
```

**چرا میانگین (Average) کافی نیست؟**
اگر از ۱۰۰۰ درخواست، بیشتر آن‌ها ۵۰۰ms و تعداد کمی ۸ ثانیه طول بکشند، میانگین مشکل کاربران کندشانس را پنهان می‌کند؛ بنابراین از **Percentile**ها استفاده می‌کنیم:
- **`p50`:** ۵۰٪ درخواست‌ها در این زمان یا کمتر تمام شده‌اند.
- **`p95`:** ۹۵٪ درخواست‌ها در این زمان یا کمتر تمام شده‌اند.
- **`p99`:** ۹۹٪ درخواست‌ها در این زمان یا کمتر تمام شده‌اند.

### 3. Rate Limit، Timeout و Retry

این سه مفهوم مجزا هستند و نباید یکسان مدیریت شوند:

- **Rate Limit:** محدودیت تعداد درخواست یا توکن سمت Provider (مثلاً `429 Too Many Requests`). باید `Retry-After` را رعایت کرد، از Exponential Backoff و سقف تلاش استفاده کرد و با **Concurrency Limit** مانع از عبور خودساخته از محدودیت شد.
- **Timeout:** عبور عملیات از مهلت تعیین‌شده. نکته حیاتی: `asyncio.wait_for` یا Timeout سمت کلاینت تضمین نمی‌کند که عملیات سمت Provider متوقف شده باشد؛ ممکن است مدل پاسخ را تولید کرده و **هزینه ایجاد شده باشد** ولی پاسخ به دست ما نرسیده باشد.
- **Retry:** فقط برای خطاهای موقت است، نه همه خطاها:

| وضعیت | سیاست پیشنهادی |
| --- | --- |
| `400` | عدم Retry؛ درخواست باید اصلاح شود |
| `401`, `403` | بررسی API Key / دسترسی؛ عدم Retry خودکار مکرر |
| `429` | رعایت `Retry-After` و Retry محدود با Backoff |
| `500`, `502`, `503`, `504` | Retry محدود با Backoff در صورت مناسب بودن شرایط |
| `Timeout` | بررسی ماهیت عملیات، هزینه و تکرار؛ Retry با احتیاط |
| قطع ارتباط هنگام Streaming | مدیریت جداگانه؛ ادامه از نقطه قطع‌شده تضمین‌شده نیست |

- **Exponential Backoff:** افزایش نمایی فاصله میان تلاش‌ها (مثلاً با پایه `0.5s`: `0.5s → 1s → 2s → 4s`) برای جلوگیری از فشار مضاعف روی سرویس مشکل‌دار.
- **اجزای کامل Retry در Production:** `max_attempts`، رعایت `Retry-After`، افزودن `Jitter` (تصادفی‌سازی تأخیر برای جلوگیری از هم‌زمانی Retryها)، `Deadline` (محدودیت کل زمان عملیات) و ثبت تعداد Retryها و خطاهای نهایی.

### 4. Fallback و Model Selection

```text
User Request
    ↓
Primary Model (کیفیت بالاتر / مدل پیش‌فرض)
    ↓
Success? ── Yes → Return Response
    │
    No (خطای موقت پس از Retry محدود و رعایت Deadline)
    ↓
Fallback Model
    ↓
Success? ── Yes → Return Response
    │
    No
    ↓
Controlled Error
```

معیارهای انتخاب مدل جایگزین:
1. **Quality:** آیا کیفیت پاسخ برای آن وظیفه کافی است؟ (مثلاً مدل کوچک برای Classification مناسب است ولی برای تحلیل پیچیده نه)
2. **Cost:** هزینه ورودی و خروجی در محدوده مجاز باشد
3. **Latency:** سرعت پاسخ‌دهی قابل قبول باشد
4. **Capacity & Rate Limit**
5. **Feature Compatibility:** پشتیبانی از Streaming یا [[Structured Outputs]]
6. **Privacy & Data Retention Policies**

**قانون مهم:** برای خطاهای احراز هویت (`401`/`403`)، ورودی نامعتبر (`400`) یا خطاهای منطقی نباید سراغ Fallback رفت.

## Why It Matters

در محیط Production، مدل‌ها کند می‌شوند، Rate Limit می‌دهند، Timeout می‌شوند و هزینه ایجاد می‌کنند. بدون اندازه‌گیری دقیق Cost و Latency و بدون سیاست کنترل‌شده برای Retry، Timeout و Fallback، یک اختلال ساده می‌تواند باعث انفجار هزینه، افزایش شدید تأخیر و از کار افتادن کل سرویس شود.

## Connection to Existing Knowledge

- در [[Android]]، زمان انتظار کاربر پس از کلیک روی دکمه Login تا دریافت پاسخ API دقیقاً همان مفهوم Latency است.
- این جلسه مستقیماً روی زیرساخت [[Session_23_direct_llm_apis]] (`OpenAIClient` با `max_retries=0` و `LLMError`) و [[Session_24_streaming_conversation_state]] (Streaming و TTFT) سوار می‌شود.

## Practical Examples

### مدل‌های داده و محاسبه هزینه (`main.py` تمرین)

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class TokenUsage:
    input_tokens: int
    output_tokens: int


@dataclass(frozen=True)
class ModelPricing:
    input_per_million: float
    output_per_million: float


def calculate_cost(
    usage: TokenUsage,
    pricing: ModelPricing,
) -> float:
    input_cost = (
        usage.input_tokens
        * pricing.input_per_million
        / 1_000_000
    )
    output_cost = (
        usage.output_tokens
        * pricing.output_per_million
        / 1_000_000
    )
    return input_cost + output_cost


usage = TokenUsage(input_tokens=2_000, output_tokens=500)
pricing = ModelPricing(input_per_million=2.0, output_per_million=8.0)
cost = calculate_cost(usage, pricing)
print(cost)  # 0.008
```

### اندازه‌گیری Latency با `time.perf_counter()`

```python
import time


def latency_ms(started_at: float, finished_at: float) -> float:
    if finished_at < started_at:
        raise ValueError("finished_at cannot be earlier than started_at")
    return (finished_at - started_at) * 1_000


started_at = time.perf_counter()
# response = await llm.generate("What is AI?")
finished_at = time.perf_counter()

elapsed_ms = latency_ms(started_at, finished_at)
print(f"Latency: {elapsed_ms:.2f} ms")
```

> نکته: برای اندازه‌گیری مدت‌زمان از `time.perf_counter()` استفاده کن نه ساعت تقویمی سیستم. کد بالا `Total Latency` را می‌سنجد؛ برای `TTFT` باید زمان رسیدن اولین chunk در Streaming ثبت شود.

### مدیریت Timeout با `asyncio.wait_for`

```python
import asyncio


async def call_llm() -> str:
    await asyncio.sleep(10)
    return "AI response"


async def main() -> None:
    try:
        response = await asyncio.wait_for(call_llm(), timeout=3)
        print(response)
    except TimeoutError:
        print("LLM request timed out")


asyncio.run(main())
```

### تصمیم اولیه برای Retry بر اساس وضعیت HTTP

```python
def should_retry_status(status_code: int) -> bool:
    return status_code in {429, 500, 502, 503, 504}
```

## Production Considerations

- برای محاسبات مالی دقیق به‌جای `float` از `Decimal` استفاده کن، قیمت‌ها را برای هر مدل/Provider جداگانه نگه دار و تعداد توکن واقعی را از فیلد `usage` پاسخ Provider بخوان (نه تخمین با تعداد کاراکتر).
- برخی مدل‌ها هزینه‌های جداگانه مثل `Cached Input` یا ابزارهای جانبی دارند؛ همچنین در درخواست‌های شکست‌خورده در صورت گزارش Usage توسط Provider باید هزینه آن را ثبت کرد.
- Retry یا Fallback پس از Timeout می‌تواند هزینه دوم ایجاد کند و پاسخ تولیدی دوم الزاماً با پاسخ اول یکسان نیست؛ پس باید برای کل زمان (Deadline)، تعداد تلاش‌ها و هزینه سقف مشخص تعریف کرد.
- Timeout را در کد واقعی روی درخواست HTTP یا SDK هم تنظیم کن، نه صرفاً با `asyncio.wait_for`.

## Common Mistakes

- استفاده از میانگین Latency به‌تنهایی و نادیده گرفتن `p95` و `p99`.
- استفاده از ساعت تقویمی سیستم به‌جای `time.perf_counter()` برای سنجش مدت اجرا.
- Retry کردن خطاهای غیرقابل‌تکرار مانند `400`، `401` و `403` یا سوییچ بی‌قیدوشرط به Fallback روی آن‌ها.
- فرض کردن اینکه Timeout یا خطای HTTP به معنای صفر بودن هزینه سمت Provider است.
- Retry بدون `Jitter`، بدون احترام به `Retry-After` و بدون `Deadline` کلی.

## Exercises

مسیر تمرین در مخزن: `docs/learning/exercises/session-26-llm-reliability-cost-latency/` (`main.py`، `test_main.py`، `README.md`)

دستور اجرای تست‌ها:

```bash
cd docs/learning/exercises/session-26-llm-reliability-cost-latency
uv run pytest -q
```

چک‌لیست و تمرین‌های مطرح‌شده در جلسه:
1. اجرای تست‌های فعلی با `uv run pytest -q` و بررسی نتیجه.
2. پاسخ مفهومی: چرا برای هر درخواست LLM باید Cost و Latency را ثبت کنیم؟
3. بررسی محدودیت‌های `should_retry_status` و افزودن `max_attempts`، `Jitter`، پشتیبانی از `Retry-After` و `Deadline`.
4. **محافظت از هزینه (Cost Guard):** افزودن سقف هزینه برای هر درخواست تا اگر هزینه تخمینی از بودجه بیشتر شد، درخواست قبل از ارسال رد شود + نوشتن تست برای تأیید عدم ارسال درخواست به Provider.
5. تست Failure Pathها (`429`، `503`، `Timeout`، پایان Deadline) و پیاده‌سازی Fallback فقط برای خطاهای مناسب با رعایت سقف هزینه.

## My Answers and Review

- این یادداشت حاصل ترکیب سه گفت‌وگوی Session 26 (`Session 26 Reliability`، `Session 26 Summary (Oct 17)` و `Session 26 Summary (Oct 18)`) است.
- در گفت‌وگوی ۱۸ اکتبر، کاربر صراحتاً پرسید: «بخش latency رو متوجه نشدم بیشتر بازش کن» ← منتور Latency را از پایه با مثال چت‌بات و مقایسه با Login در [[Android]]، Timeline مقایسه TTFT و Total Latency، توضیح خط‌به‌خط `time.perf_counter()` و مفهوم Percentileها (`p50`, `p95`, `p99`) شرح داد.
- در انتهای توضیح Latency یک سؤال چهارگزینه‌ای مطرح شد (اولین بخش پس از `300ms` و کل پاسخ پس از `2.5s` ← کدام مقدار TTFT و کدام Total Latency است؟) که پاسخی از سوی کاربر در این چت ثبت نشده است.
- **Status (در زمان چت اولیه):** `IN_PROGRESS` — فایل‌های اولیه تمرین در Git ثبت شده‌اند، اما اجرای تست‌ها، تکمیل چک‌لیست Production و Review نهایی باقی مانده بود.
- **Synced Status (`PROGRESS.md` / `CURRENT_STATE.md`):** `COMPLETED` (confidence `8/10`) — Cost Guard پیش از فراخوانی Provider پیاده‌سازی شد و ۲۳ تست pytest در ارزیابی ایزوله پاس شدند.

## Key Takeaways

- هزینه LLM باید با تفکیک Input/Output و از روی Usage واقعی Provider محاسبه و پیش از ارسال با سقف بودجه محافظت شود.
- TTFT معیار تجربه کاربری در Streaming است و Total Latency معیار زمان کل؛ برای ارزیابی واقعی باید `p50`، `p95` و `p99` را پایش کرد.
- Retry امن نیازمند تفکیک خطاهای retryable، رعایت `Retry-After`، Exponential Backoff با `Jitter`، `max_attempts` و `Deadline` است؛ و Fallback باید آگاه به کیفیت، هزینه و نوع خطا باشد.

## Review Questions

1. یک چت‌بات Streaming اولین بخش پاسخ را بعد از `300 ms` و کل پاسخ را بعد از `2.5 s` تحویل می‌دهد؛ مقدار TTFT و Total Latency چقدر است؟
2. چرا در محیط Production برای پایش Latency به جای میانگین، از صدک‌های `p50`، `p95` و `p99` استفاده می‌کنیم؟
3. چرا `Timeout` به معنای صفر بودن هزینه سمت Provider نیست و هنگام Retry یا Fallback چه ریسکی ایجاد می‌کند؟
4. چرا برای خطاهای `400`، `401` و `403` نباید Retry یا Fallback انجام داد؟

## Related Notes

- [[MOC_Phase_2_LLM_Engineering]]

- [[Session_23_direct_llm_apis]]
- [[Session_24_streaming_conversation_state]]
- [[Session_25_prompt_engineering]]
- [[Session_27_structured_outputs_schema_validation]]
