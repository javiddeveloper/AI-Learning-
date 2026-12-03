---
title: "Session 23 — Direct LLM APIs"
session: 23
phase: "Phase 2 — LLM Engineering"
type: learning-session
status: in-progress
aliases:
  - "Session 23"
  - "Direct LLM APIs"
moc: "[[MOC_Phase_2_LLM_Engineering]]"
prev: "[[Session_22_llm_mental_model]]"
next: "[[Session_24_streaming_conversation_state]]"
tags:
  - ai-learning
  - session
  - llm
  - openai
  - fastapi
  - protocol
  - dependency-injection
  - adapter-pattern
  - error-handling
  - pytest
---

# Session 23 — Direct LLM APIs

## Learning Objectives

- درک [[LLM|LLM API]] به‌عنوان یک HTTP API و چرخه کامل Request / Response
- پیاده‌سازی مرز [[Protocol|LLMClient]] با [[Protocol]] و الگوی [[Protocol|Adapter Pattern]] (`OpenAIClient`، `MockLLMClient` و قابلیت افزودن `GeminiClient`)
- اتصال واقعی [[FastAPI]] به [[LLM|OpenAI]] Responses API با `AsyncOpenAI` و `responses.create()`
- مدیریت تنظیمات و API Key با [[pydantic-settings]] بدون Hardcode کردن Secret
- پیاده‌سازی [[Exception Handling|Error Normalization]] برای تبدیل خطاهای اختصاصی Provider به خطاهای داخلی پروژه (`LLMError` hierarchy)
- پیاده‌سازی [[Dependency Injection]] و [[Dependency Injection|Composition Root]] در [[FastAPI]] (`Depends`, `lru_cache`) و تست بدون API Key با `dependency_overrides` و [[pytest]]

## Concepts

### 1. معماری Direct LLM API

Business Logic (`ChatService`) باید به abstraction (`LLMClient`) وابسته باشد، نه به SDK یک Provider خاص:

```text
                    ┌──────────────┐
                    │ ChatService  │
                    └──────┬───────┘
                           │
                     depends on
                           ↓
                    ┌──────────────┐
                    │  LLMClient   │
                    │  Protocol    │
                    └──────┬───────┘
                           │
                ┌──────────┼──────────┐
                ↓          ↓           ↓
          OpenAIClient  GeminiClient  MockClient
                │
                ↓
           Provider API
```

چرا قبل از [[AI Engineering|LangChain]] / [[AI Engineering|LangGraph]] باید Direct API را یاد بگیریم؟ تا ابتدا بفهمیم دقیقاً چگونه `Application → LLM abstraction → Provider API` کار می‌کند و به یک Provider یا Framework خاص قفل نشویم.

### 2. قرارداد LLMClient با Protocol

در `app/llm/client.py`:
- هر کلاسی که متد `async def generate(self, message: str) -> str` را پیاده‌سازی کند، با قرارداد `LLMClient` سازگار است (`OpenAIClient` و `MockLLMClient`).
- علامت `...` (Ellipsis) نشان می‌دهد این متد فقط قرارداد است و بدنه پیاده‌سازی ندارد.

### 3. Adapter Pattern در `OpenAIClient`

در `app/llm/openai_client.py`:
- استفاده از `AsyncOpenAI` برای انجام HTTP I/O ناهمگام بدون block کردن Event Loop.
- فراخوانی `await self._client.responses.create(model=self._model, input=message)` (OpenAI Responses API).
- **خاموش کردن retry داخلی SDK (`max_retries=0`):** عمداً retry داخلی SDK غیرفعال می‌شود تا Retry Policy را خودمان آگاهانه (مثلاً با [[Retry & Backoff|Tenacity]]) کنترل کنیم:
  - `429` → Retry + Backoff
  - `401` → No Retry
  - `Invalid Request` → No Retry
  - `Timeout` → Potential Retry
- **تبدیل Response:** به جای پاس دادن `OpenAIResponse` به `ChatService`، فقط `response.output_text` (`str`) برگردانده می‌شود تا Service هیچ شناختی از OpenAI نداشته باشد.

### 4. Error Normalization

در `app/llm/errors.py` یک سلسله‌مراتب خطای مستقل از Provider تعریف می‌کنیم:

```text
LLMError
├── LLMRateLimitError
├── LLMTimeoutError
├── LLMAuthenticationError
└── LLMProviderError
```

خطای اختصاصی SDK (مثل `RateLimitError` از OpenAI) در مرز `OpenAIClient` گرفته شده و با `raise LLMRateLimitError(...) from exc` به خطای داخلی پروژه تبدیل می‌شود. در لایه [[FastAPI]] می‌توان این خطاها را به کدهای HTTP نگاشت داد:
- `LLMRateLimitError` → `HTTP 429`
- `LLMTimeoutError` → `HTTP 504`
- `LLMAuthenticationError` → `HTTP 502/500`

### 5. مدیریت تنظیمات با pydantic-settings

در `app/config.py` مقادیر `OPENAI_API_KEY`، `OPENAI_MODEL` و `OPENAI_TIMEOUT_SECONDS` از Environment خوانده می‌شوند (`Environment → Settings → OpenAIClient`). هرگز API Key را داخل کد Hardcode نمی‌کنیم تا از نشت به Git/CI جلوگیری شود و Secret Rotation ساده بماند.

### 6. Composition Root و Dependency Injection در FastAPI

- `ChatService` در `__init__` فقط `llm: LLMClient` می‌گیرد و هیچ اشاره‌ای به OpenAI، HTTP، API Key یا SDK ندارد (**Separation of Concerns**).
- در `app/api/deps.py`:
  - `get_llm_client()` با `@lru_cache` نقش **Composition Root** را دارد؛ تنها جایی که پیاده‌سازی واقعی (`OpenAIClient` یا `GeminiClient` بر اساس `settings.llm_provider`) انتخاب می‌شود.
  - `get_chat_service(llm: LLMClient = Depends(get_llm_client))` سرویس را می‌سازد.
- در `app/api/routes.py`:
  - ورودی با `ChatRequest` و `Field(min_length=1, max_length=20_000)` اعتبارسنجی می‌شود و خروجی با `ChatResponse(response=...)` برمی‌گردد.

### 7. تست بدون API Key با `MockLLMClient`

با `app.dependency_overrides[get_llm_client] = MockLLMClient` در [[pytest]]، تمام مسیر `POST /chat → ChatService → MockLLMClient` بدون اینترنت، بدون API Key و بدون هزینه توکن تست می‌شود.

## Why It Matters

بدون مرز `LLMClient` و Error Normalization، با تغییر Provider (مثلاً از OpenAI به Gemini) یا افزودن Retry/Fallback/Logging، مجبور به بازنویسی Business Logic می‌شویم. این معماری پایه تمام قابلیت‌های بعدی (Conversation Management، Prompt Construction، Validation، [[RAG]] و [[Tool Calling]]) است.

## Connection to Existing Knowledge

- معادل مستقیم **Clean Architecture** و **Dependency Inversion** در [[Kotlin]] / [[Kotlin|Android]]:
  - `class LLMClient(Protocol)` معادل `interface LLMClient { suspend fun generate(message: String): String }`
  - `await self._client.responses.create(...)` از نظر مفهومی معادل فراخوانی یک تابع `suspend` در [[Asyncio|Kotlin Coroutines]] است.

## Practical Examples

### ساختار پروژه تمرین Session 23

مسیر در مخزن: `docs/learning/exercises/session-23-direct-llm-apis/`

```text
session-23-direct-llm-apis/
├── app/
│   ├── api/
│   │   ├── deps.py
│   │   └── routes.py
│   ├── llm/
│   │   ├── client.py
│   │   ├── errors.py
│   │   ├── mock.py
│   │   └── openai_client.py
│   ├── services/
│   │   └── chat.py
│   ├── config.py
│   └── main.py
├── tests/
│   └── test_chat.py
├── .env.example
├── .gitignore
├── pyproject.toml
└── README.md
```

### کدهای کلیدی لایه‌ها

```python
# app/llm/client.py
from typing import Protocol


class LLMClient(Protocol):
    async def generate(self, message: str) -> str:
        ...
```

```python
# app/config.py
class Settings(BaseSettings):
    openai_api_key: str = ""
    openai_model: str = "gpt-5.5"
    openai_timeout_seconds: float = 20.0
```

```python
# app/llm/openai_client.py (بخش‌های کلیدی)
from openai import AsyncOpenAI

class OpenAIClient:
    def __init__(self, settings: Settings) -> None:
        self._model = settings.openai_model
        self._client = AsyncOpenAI(
            api_key=settings.openai_api_key,
            timeout=settings.openai_timeout_seconds,
            max_retries=0,
        )

    async def generate(self, message: str) -> str:
        # فراخوانی OpenAI Responses API و تبدیل خطاها به LLMError
        response = await self._client.responses.create(
            model=self._model,
            input=message,
        )
        return response.output_text
```

```python
# app/llm/errors.py
class LLMError(Exception):
    pass

class LLMRateLimitError(LLMError):
    pass
```

```python
# app/services/chat.py
class ChatService:
    def __init__(self, llm: LLMClient) -> None:
        self._llm = llm

    async def chat(self, message: str) -> str:
        return await self._llm.generate(message)
```

```python
# app/api/deps.py
@lru_cache
def get_llm_client() -> LLMClient:
    settings = get_settings()
    return OpenAIClient(settings)


def get_chat_service(
    llm: LLMClient = Depends(get_llm_client),
) -> ChatService:
    return ChatService(llm=llm)
```

```python
# app/llm/mock.py و تست در tests/test_chat.py
class MockLLMClient:
    async def generate(self, message: str) -> str:
        return f"Mock response to: {message}"

# override در pytest
app.dependency_overrides[get_llm_client] = MockLLMClient
response = client.post("/chat", json={"message": "Explain RAG"})
```

### دستورات اجرا و تست

```bash
cd AI-Learning-/docs/learning/exercises/session-23-direct-llm-apis
uv sync
cp .env.example .env
uv run uvicorn app.main:app --reload
uv run pytest
```

تنظیمات نمونه `.env`:

```env
OPENAI_API_KEY=your-api-key
OPENAI_MODEL=gpt-5.5
OPENAI_TIMEOUT_SECONDS=20
```

نمونه درخواست و پاسخ `POST /chat`:

```json
// Request
{
  "message": "Explain RAG in two sentences."
}

// Response
{
  "response": "..."
}
```

## Production Considerations

- تنظیم `timeout` و `max_retries=0` در کلاینت SDK و مدیریت صریح Retry/Backoff (مثلاً با Tenacity) فقط روی خطاهای retryable (`429`، `Timeout`) و نه روی `401` یا `Invalid Request`.
- جداسازی کامل خطاهای SDK از لایه Service با [[Exception Handling|Error Normalization]].
- اعتبارسنجی ورودی در مرز HTTP (`Field(min_length=1, max_length=20_000)`) برای جلوگیری از پیام خالی یا بیش‌ازحد بزرگ.
- در این جلسه عمداً از LangChain، LangGraph، RAG، [[Embeddings]]، Vector DB، Agent، Tool Calling و [[Streaming & SSE|Streaming]] استفاده نشد تا هسته Direct API کاملاً شفاف باشد.

## Common Mistakes

- Hardcode کردن `api_key = "sk-..."` داخل کلاس `OpenAIClient`.
- ساخت مستقیم `self._llm = OpenAIClient(...)` داخل `ChatService` به جای تزریق وابستگی.
- نشت دادن آبجکت پاسخ SDK (`OpenAIResponse`) یا exception اختصاصی SDK (`RateLimitError`) به لایه Business Logic.
- اجرای تست‌های واحد با فراخوانی واقعی OpenAI به جای `MockLLMClient` و `dependency_overrides`.

## Exercises

پروژه عملی در `docs/learning/exercises/session-23-direct-llm-apis/`:
- اجرای `uv sync` و `uv run pytest` (بررسی پاسخ پیام معتبر، رد پیام خالی با `422`، عدم ارسال درخواست به Provider واقعی).
- تست یک درخواست واقعی به OpenAI و بررسی رفتار در خطاهای `401`، `429` و `Timeout`.
- افزودن Provider دوم (`GeminiClient`) و تعویض آن از طریق متغیر محیطی `LLM_PROVIDER`.

## My Answers and Review

- کاربر ابتدا پرسید چه بخش‌هایی از Session 23 باقی مانده است و سپس درخواست پیاده‌سازی تمرین در Git و توضیح خط‌به‌خط («نعل به نعل») آن را داد.
- منتور پروژه `docs/learning/exercises/session-23-direct-llm-apis/` را ایجاد کرد و تمام لایه‌ها از `LLMClient` و `OpenAIClient` تا `ChatService`، `deps.py`، `routes.py`، `MockLLMClient` و `test_chat.py` را گام‌به‌گام تشریح کرد.
- **Status:** پیاده‌سازی اولیه کدها و تست‌ها در Git ثبت شده، اما اجرای واقعی `pytest`، آزمایش با API Key واقعی و پیاده‌سازی Providerهای دوم (Gemini/Anthropic) در این گفتگو هنوز انجام و تأیید نشده بود.

## Key Takeaways

- Business Logic (`ChatService`) فقط به `LLMClient(Protocol)` وابسته است و Provider در Composition Root (`get_llm_client`) انتخاب می‌شود.
- `OpenAIClient` به‌عنوان Adapter Pattern دو کار حیاتی انجام می‌دهد: تبدیل `OpenAIResponse` به `str` و تبدیل خطاهای SDK به `LLMError`.
- با `app.dependency_overrides[get_llm_client] = MockLLMClient` می‌توان کل جریان API را سریع، رایگان و آفلاین با [[pytest]] تست کرد.

## Review Questions

1. چرا در `AsyncOpenAI` مقدار `max_retries=0` تنظیم شد و کدام خطاها نباید Retry شوند؟
2. چرا `OpenAIClient` به جای برگرداندن `response` کامل، فقط `response.output_text` را برمی‌گرداند و خطاهای SDK را به `LLMError` تبدیل می‌کند؟
3. نقش `get_llm_client()` به‌عنوان Composition Root چیست و چگونه تعویض OpenAI با Gemini را بدون تغییر `ChatService` ممکن می‌کند؟
4. چگونه در pytest بدون نیاز به API Key، endpoint `/chat` را تست می‌کنیم؟

## Related Notes

- [[MOC_Phase_2_LLM_Engineering]]

- [[Session_21_ai_ready_backend]]
- [[Session_22_llm_mental_model]]
- [[Session_24_streaming_conversation_state]]
