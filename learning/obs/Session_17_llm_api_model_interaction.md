---
title: "Session 17 — LLM API & Model Interaction"
session: 17
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 17"
  - "LLM API & Model Interaction"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_16_packaging_project_structure]]"
next: "[[Session_18_fastapi_testing_pytest]]"
tags:
  - ai-learning
  - session
  - llm
  - openai
  - async
  - tenacity
  - rag
  - structured-output
  - backend
---

# Session 17 — LLM API & Model Interaction

## Learning Objectives

- درک معماری تعامل Backend با [[LLM]] از طریق SDK / HTTP Client (`FastAPI → AI Service → LLM Client → Provider → Model`)
- شناخت مفاهیم پایه مدل‌های زبانی: Messages (`system`، `user`، `assistant`)، [[Tokens]]، [[Context Window]]، `Temperature` و `Max Tokens`
- آشنایی با ۴ راهکار مدیریت Context: [[Context Window|Conversation Management]]، [[Context Window|Summarization]]، Truncation و [[RAG]]
- تفکیک سه الگوی کاربردی خروجی مدل: [[JSON|JSON Generation]]، [[Prompt Engineering|Classification]] و [[Prompt Engineering|Data Extraction]]
- پیاده‌سازی قابلیت اطمینان در سطح Production: `async`، Error Handling، Timeout، Retry با [[Retry & Backoff|Tenacity]]، [[Retry & Backoff|Exponential Backoff]] و [[Retry & Backoff|Jitter]]
- درک چرخه امن Production: `LLM Output → Validation → Grounding / Tools / RAG → Business Logic`
- شناخت [[Streaming & SSE|Streaming]]، Cost، Latency (از جمله [[Latency & Cost|TTFT]]) و Observability

## Concepts

### 1. معماری فراخوانی LLM API و Messages

اپلیکیشن مستقیماً در Endpoint به Provider وصل نمی‌شود؛ بلکه لایه‌بندی می‌شود:

```text
FastAPI Endpoint → AI Service → LLM Client → LLM Provider → Model
```

ورودی در APIهای مدرن به‌شکل Message با سه نقش اصلی است:
- **`system`:** قوانین و رفتار مورد انتظار مدل.
- **`user`:** درخواست کاربر.
- **`assistant`:** پاسخ قبلی مدل.

### 2. Tokens، Context Window، Temperature و Max Tokens

- **Token:** واحد پردازش متن در [[LLM]] (الزاماً برابر یک کلمه نیست؛ یک کلمه می‌تواند چند Token باشد). باید `Input Tokens`، `Output Tokens` و `Total Tokens` را پایش کرد چون روی Cost، Context Limit و Latency اثر دارند.
- **Context Window:** حداکثر تعداد Tokenهایی که مدل می‌تواند در یک درخواست (تاریخچه + ورودی فعلی + خروجی) پردازش کند.
- **Temperature:** میزان تنوع/تصادفی‌بودن خروجی. مقدار پایین برای کارهای deterministic (مثل JSON generation، classification، data extraction) و مقدار بالاتر برای نوشتار خلاقانه مناسب‌تر است. رفتار دقیق و بازه مجاز به مدل/Provider وابسته است.
- **Max Tokens:** محدودیت طول خروجی مدل؛ اگر کم انتخاب شود، پاسخ ممکن است ناقص قطع شود.

### 3. مدیریت Context: Conversation Management، Summarization، Truncation و RAG

چون نمی‌توانیم همیشه تمام ۵۰۰ پیام یک گفت‌وگوی طولانی را به مدل بفرستیم، از این چهار مفهوم استفاده می‌کنیم:
- **Conversation Management:** مدیریت ذخیره، انتخاب و چرخه عمر تاریخچه گفتگو (معمولاً در دیتابیس).
- **Summarization:** خلاصه‌کردن پیام‌های قدیمی و ارسال `System + Conversation Summary + Last N Messages + Current User Message` برای کاهش Token، Cost و Latency.
- **Truncation:** حذف بخشی از تاریخچه قدیمی (مثلاً `messages = messages[-20:]`).
- **[[RAG]] (Retrieval-Augmented Generation):** بازیابی اطلاعات مرتبط از منابع خارجی (PDF، Docs، FAQ، Knowledge Base) و قرار دادن آن در Context مدل؛ [[RAG]] جایگزین Conversation Management نیست بلکه مکمل آن است.

### 4. JSON Generation، Classification و Data Extraction

- **JSON Generation:** فرمت خروجی ساختاریافته برای پردازش مستقیم در کد (`LLM → JSON → Pydantic → Business Logic`).
- **Classification:** تشخیص دسته/برچسب ورودی (مثلاً `"پرداخت من انجام نشده"` ← `{"category": "payment_problem"}`).
- **Data Extraction:** استخراج فیلدهای مشخص از متن آزاد (مثلاً نام مشتری، محصول، قیمت و تاریخ از یک جمله).

می‌توان هر سه را همزمان با [[Pydantic]] ترکیب کرد:

```python
from typing import Literal
from pydantic import BaseModel


class PaymentIntent(BaseModel):
    category: Literal["payment", "refund", "support"]
    amount: float | None = None
```

### 5. قابلیت اطمینان: Async، Timeout، Error Handling، Tenacity، Backoff و Jitter

- **Async:** فراخوانی [[LLM]] یک عملیات شبکه‌ای I/O-bound است، پس با `async def` نوشته می‌شود تا CPU معطل نماند.
- **Timeout:** هیچ درخواست شبکه‌ای نباید بدون timeout (مثلاً 30 ثانیه) رها شود.
- **طبقه بندی خطاها و Retry Policy:**
  - `401 Unauthorized` / `400 Bad Request` ← **Retry نکن** (خطای دائمی).
  - `429 Rate Limit` / `500` / `503` / `Timeout` ← **قابل Retry** (خطای گذرا/transient).
- **Tenacity:** کتابخانه استاندارد [[Python]] برای پیاده‌سازی Retry Logic بدون نوشتن حلقه‌های دستی پیچیده.
- **Exponential Backoff + Jitter:** افزایش تصاعدی فاصله تلاش‌ها (`1s → 2s → 4s → 8s`) همراه با کمی تصادفی‌سازی (Jitter) تا ۱۰۰ instance همزمان پس از خطای `429` دوباره موج درخواست به سرور نزنند.

```python
from openai import (
    APIConnectionError,
    APITimeoutError,
    InternalServerError,
    RateLimitError,
)
from tenacity import (
    retry,
    retry_if_exception_type,
    stop_after_attempt,
    wait_random_exponential,
)

TRANSIENT_ERRORS = (
    RateLimitError,
    APITimeoutError,
    APIConnectionError,
    InternalServerError,
)


@retry(
    retry=retry_if_exception_type(TRANSIENT_ERRORS),
    stop=stop_after_attempt(5),
    wait=wait_random_exponential(multiplier=1, max=30),
)
async def call_llm():
    return await client.generate("Hello")
```

> **نکته:** بدون `retry=retry_if_exception_type(...)`، کتابخانه Tenacity به‌طور پیش‌فرض *همه* `Exception`ها را Retry می‌کند — از جمله خطاهای غیرقابل‌تکرار مثل `400 Bad Request` و `401 Unauthorized`.

### 6. Hallucination و زنجیره امن Production

مدل زبانی ممکن است اطلاعات نادرست ولی قانع‌کننده تولید کند (**[[Hallucination]]**). همچنین LLM جایگزین Database نیست. بنابراین هرگز نباید اعتماد کورکورانه (blind trust) به خروجی مدل داشت:

```text
LLM Output → Validation (Pydantic) → Grounding / Tools / RAG → Business Logic → Database
```

1. **Validation:** بررسی ساختار و نوع داده با [[Pydantic]] (تنها صحت ساختار را تضمین می‌کند، نه صحت واقعی داده را).
2. **Grounding:** اتصال پاسخ مدل به منبع واقعی (مثلاً چک‌کردن موجودی میز با Restaurant API واقعی).
3. **Tools ([[Tool Calling]]):** مدل فقط *درخواست* اجرای یک ابزار با آرگومان‌ها را می‌دهد؛ این Backend است که تصمیم می‌گیرد Tool را اجرا کند و نتیجه را برگرداند.
4. **RAG:** پاسخ‌دهی مبتنی بر اسناد واقعی شرکت.
5. **Business Logic:** قوانین حیاتی مثل احراز هویت، بررسی موجودی و سقف انتقال باید حتماً در کد Backend باشند، نه داخل LLM.

### 7. Streaming، Cost، Latency و Observability

- **Streaming:** ارسال تدریجی توکن‌ها با `FastAPI StreamingResponse` برای تجربه کاربری بهتر در Chat UI.
- **Cost:** تقریباً `Input Tokens × Input Price + Output Tokens × Output Price`.
- **Latency:** اندازه‌گیری `request latency`، **[[Latency & Cost|TTFT]]** (Time To First Token — بسیار مهم در Streaming)، `total generation time` و `tokens/sec`.
- **Observability:** ثبت `model`، `request id`، `latency`، `input/output/total tokens`، `status`، `error type` و `retry count` در لاگ‌ها و متریک‌ها (بدون ثبت secretها یا اطلاعات حساس کاربر).

## Why It Matters

تفاوت میان «صدا زدن ساده یک API مدل» و «ساخت سیستم AI قابل اعتماد در Production» دقیقاً در همین لایه‌هاست: مدیریت خطا و Rate Limit، کنترل هزینه و Context، اعتبارسنجی خروجی ساختاریافته، Grounding با Tools/RAG و حفظ Business Logic در Backend.

## Connection to Existing Knowledge

| Python | Kotlin / Android |
|---|---|
| `async def generate()` | `suspend fun generate()` |
| `httpx` | `OkHttp` / `Ktor Client` |
| Tenacity | Retry Policy / Retry Utility روی HTTP Client (مثل Interceptor در OkHttp یا Retry Plugin در Ktor Client) |
| `asyncio` | `Kotlin Coroutines` |
| [[Pydantic]] | `Kotlin Data Class` + Validation/Serialization |

## Practical Examples

### ساختار ساده `LLMClient`، `AIService` و FastAPI

```python
from openai import AsyncOpenAI


class LLMClient:
    def __init__(self, api_key: str):
        self.client = AsyncOpenAI(api_key=api_key)

    async def generate(self, prompt: str) -> str:
        response = await self.client.responses.create(
            model="YOUR_MODEL",
            input=prompt,
        )
        return response.output_text


class AIService:
    def __init__(self, llm: LLMClient):
        self.llm = llm

    async def answer(self, question: str) -> str:
        return await self.llm.generate(question)
```

```python
@app.post("/chat")
async def chat(request: ChatRequest):
    return await ai_service.answer(request.question)
```

### بررسی Business Logic در Backend (مثال انتقال وجه)

```python
if user.balance < amount:
    raise InsufficientBalance()

if amount > DAILY_LIMIT:
    raise DailyLimitExceeded()

await transfer_money(...)
```

### استفاده از Tenacity با Exponential Backoff

```python
from tenacity import (
    retry,
    retry_if_exception_type,
    stop_after_attempt,
    wait_exponential,
)


@retry(
    retry=retry_if_exception_type(TransientLLMError),  # بدون این شرط، خطاهای 400/401 هم Retry می‌شوند
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=1, max=10),
)
async def call_llm():
    return await client.generate("Hello")
```

## Production Considerations

- API Key هرگز نباید در سورس‌کد باشد؛ از Environment Variable و `BaseSettings` استفاده کن.
- **LLM نباید Source of Truth باشد:** مدل برای فهمیدن، تولید کردن و پیشنهاد دادن است؛ Database، API، Tools و Business Logic منبع حقیقت هستند.
- در Observability اطلاعات حساس کاربر و API Keyها را لاگ نکن.
- برای سرویس‌های توزیع‌شده (چند instance از [[FastAPI]])، حتماً Exponential Backoff را با Jitter ترکیب کن تا از موج همزمان Retry جلوگیری شود.

## Common Mistakes

- نوشتن `except Exception: return "error"` بدون تفکیک نوع خطاها و بدون Timeout.
- Retry کردن خطاهای غیرگذرا مثل `401 Unauthorized` یا `400 Bad Request`.
- Retry فوری بدون Backoff و Jitter.
- اعتماد مستقیم به خروجی LLM بدون Validation، Grounding یا اجرای قوانین Business Logic در Backend.
- اشتباه گرفتن RAG با Conversation Management، یا اشتباه گرفتن Tenacity با یک HTTP Client مثل OkHttp/httpx.

## Exercises

موارد عملی تعریف‌شده برای تکمیل واقعی Session 17 (در یک پروژه کوچک):
- ساخت `Settings`، نصب و استفاده از OpenAI SDK
- ساخت `LLMClient`، `AIService` و اتصال به [[FastAPI]]
- پیاده‌سازی Error Handling، Timeout، Retry، دریافت Token Usage و Streaming

## My Answers and Review

- کاربر درخواست مرور کامل و یکجای Session 17 را داد و سپس پرسش‌های دقیق و عمیقی درباره موارد زیر پرسید که منتور همه را با مثال باز کرد:
  1. توضیح `Conversation management`، `Summarization`، `Truncation` و `RAG`.
  2. توضیح `JSON generation`، `classification` و `data extraction`.
  3. معرفی Tenacity و نحوه کار Jitter با `wait_random_exponential`.
  4. باز کردن جریان `LLM output → Validation → Grounding / Tools / RAG → Business Logic`.
  5. مقایسه Tenacity با `Ktor` و `OkHttp` در [[Kotlin]]/[[Kotlin|Android]].
- **Status:** مفاهیم کامل پوشش داده شد؛ تمرین عملی در این گفتگو اجرا نشد (منتور تأکید کرد برای `COMPLETED` شدن باید پیاده‌سازی عملی انجام شود).

## Key Takeaways

- فراخوانی LLM را پشت لایه‌های `FastAPI → AI Service → LLM Client` ایزوله کن و به‌صورت `async` با Timeout، Retry (Tenacity + Backoff + Jitter) و Observability مدیریت کن.
- مدیریت Context شامل Conversation Management، Summarization، Truncation و RAG است.
- LLM منبع حقیقت نیست: همیشه خروجی مدل را با Pydantic validate کن، با Tools/RAG به داده واقعی متصل (Ground) کن و تصمیم‌های اصلی را در Business Logic نگه دار.

## Review Questions

1. تفاوت Truncation، Summarization و RAG در مدیریت Context چیست؟
2. چرا خطای `429` و `503` قابل Retry هستند اما `401` و `400` نه؟
3. Jitter در کنار Exponential Backoff چه مشکلی را در سیستم‌های چند-instance حل می‌کند؟
4. چرا Validation با Pydantic به‌تنهایی برای اعتماد به خروجی LLM کافی نیست و نقش Grounding و Business Logic چیست؟
5. [[Latency & Cost|TTFT]] چیست و چرا در Streaming اهمیت دارد؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_16_packaging_project_structure]]
- [[Session_18_fastapi_testing_pytest]]
- [[Session_21_ai_ready_backend]]
