---
title: "Session 21 — AI-Ready Backend Architecture"
session: 21
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 21"
  - "AI-Ready Backend Architecture"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_20_docker_docker_compose]]"
next: "[[Session_22_llm_mental_model]]"
tags:
  - ai-learning
  - session
  - backend
  - architecture
  - fastapi
  - protocol
  - dependency-injection
  - llm
---

# Session 21 — AI-Ready Backend Architecture

## Learning Objectives

- طراحی معماری تمیز و نهایی Phase 1 برای یک Backend آماده اتصال به [[LLM]] بدون وابستگی مستقیم Business Logic به Provider خاص
- تعریف مرز `LLMClient` با استفاده از [[Protocol]] و درک [[Protocol|Structural Typing]] (Implicit Implementation) و کاربرد `...` (Ellipsis) در [[Python]]
- جداسازی لایه‌ها: Route (`POST /chat`)، مدل‌های [[Pydantic]]، `ChatService`، `LLMClient` Protocol و `MockLLMClient`
- اتصال لایه‌ها با [[FastAPI]] [[Dependency Injection]] (`Depends`) و محافظت از endpoint با [[Authentication & Authorization|JWT]] Authentication
- شناخت مدل داده پایه برای تاریخچه گفتگو (`users → conversations → messages`)
- درک نگرانی‌های Production که پشت لایه Abstraction LLMClient مدیریت می‌شوند

## Concepts

### 1. معماری کامل Request تا LLM

هدف Session 21 جمع‌بندی Phase 1 و ساخت زیرساختی است که بعداً بتوانیم بدون تغییر در Business Logic، مدل‌های واقعی (OpenAI، Gemini، Anthropic یا Local LLM)، [[RAG]]، [[Tool Calling]] و Agentها را به آن متصل کنیم:

```text
Client (Android / Mobile)
    ↓
FastAPI Endpoint (POST /chat)
    ↓
JWT Authentication (Depends(get_current_user))
    ↓
Pydantic Validation (ChatRequest)
    ↓
Dependency Injection (Depends(get_chat_service))
    ↓
ChatService (Business Logic)
    ↓
LLMClient (Protocol / Boundary)
    ↓
MockLLMClient / OpenAIClient / GeminiClient / LocalLLMClient
    ↓
ChatResponse
```

### 2. LLMClient Boundary با Protocol

اصل معماری کلیدی این جلسه: **`ChatService` (Business Logic) نباید مستقیماً به OpenAI/Gemini/Anthropic وابسته باشد.**

به‌جای فراخوانی مستقیم `openai_client.chat(...)` داخل سرویس، یک قرارداد با `Protocol` تعریف می‌کنیم:

```python
from typing import Protocol


class LLMClient(Protocol):
    async def generate(
        self,
        message: str,
    ) -> str:
        ...
```

- **`...` (Ellipsis):** در [[Python]] به معنای «این متد فقط قرارداد/امضا تعریف کرده و اینجا پیاده‌سازی ندارد» است (مشابه بدنه خالی متد در `interface` کاتلین). با `pass` دقیقاً یکی نیست اما در `Protocol` قرارداد رایج استفاده از `...` است.

### 3. `MockLLMClient` و Structural Typing

تا پیش از اتصال به API واقعی (Session 23)، یک پیاده‌سازی آزمایشی می‌سازیم:

```python
class MockLLMClient:
    async def generate(self, message: str) -> str:
        return f"AI response for: {message}"
```

نکته بسیار مهم: `MockLLMClient` صراحتاً از `LLMClient` ارث نمی‌برد (`class MockLLMClient(LLMClient):` ننوشته‌ایم). با این حال چون متد `async def generate(self, message: str) -> str` را دارد، [[Pyright]] بر اساس **Structural Typing / Duck Typing** آن را با `LLMClient` سازگار می‌داند.

```text
              LLMClient (Protocol)
                       ↑
     ┌─────────────────┼─────────────────┬─────────────────┐
MockLLMClient    OpenAILLMClient   GeminiLLMClient   LocalLLMClient
```

### 4. جداسازی Route، Schema و Service با Dependency Injection

- **Schemas (`Pydantic`):** `ChatRequest` و `ChatResponse`
- **Service:** `ChatService` فقط به `LLMClient` وابسته است و از پیاده‌سازی پشت آن بی‌خبر است.
- **Dependency Injection:** با `Depends(get_chat_service)` پیاده‌سازی را تزریق می‌کنیم تا هنگام تعویض `MockLLMClient` با `OpenAIClient` یا در تست‌ها، `ChatService` دست‌نخورده بماند.

### 5. Authentication و Database پایه برای Chat

- **Authentication:** endpoint `/chat` نباید عمومی باشد؛ با جریان `POST /auth/login → JWT → Authorization: Bearer <token> → Depends(get_current_user)` محافظت می‌شود.
- **Database Schema مفهومی:** حداقل ساختار موردنیاز برای تاریخچه گفتگو:
  ```text
  users → conversations → messages (User message / Assistant message)
  ```
  این ساختار پایه کارهای بعدی مثل Conversation Management، [[Context Window]]، Summarization و Truncation است.

### 6. چیزهایی که در این مرحله عمداً ساخته نمی‌شوند

در Session 21 عمداً وارد `RAG`، `Embeddings`، `Vector DB`، `LangChain`، `LangGraph`، `Agent`، `Tool Calling` و `Prompt Engineering` نمی‌شویم تا ابتدا پایه معماری Backend کاملاً تمیز و محکم باشد.

## Why It Matters

لایه Abstraction برای LLMClient فقط برای زیبایی کد نیست؛ در Production تمام قابلیت‌های حیاتی زیر به همین مرز وابسته‌اند:
- Retry، Timeout و Rate Limit
- Logging و Token Tracking
- Provider Fallback و تغییر مدل یا Provider بدون دست زدن به Business Logic
- Mock کردن راحت در تست‌ها
- Evaluation

## Connection to Existing Knowledge

- این الگو دقیقاً معادل الگوی `Repository / DataSource / interface` در [[Android]] است.
- تفاوت اصلی [[Python]] `Protocol` با `interface` در [[Kotlin]]:
  - در [[Kotlin]] پیاده‌سازی صریح است (`class MockLLMClient : LLMClient` با `override suspend fun generate(...)`).
  - در Python با `Protocol` پیاده‌سازی ضمنی (Structural Typing) است؛ کافی است کلاس ساختار و امضای متد موردنیاز را داشته باشد.

## Practical Examples

### مدل‌ها، سرویس، Mock و Endpoint با `Depends`

```python
from typing import Protocol
from fastapi import Depends, FastAPI
from pydantic import BaseModel

app = FastAPI()


class LLMClient(Protocol):
    async def generate(self, message: str) -> str:
        ...


class MockLLMClient:
    async def generate(self, message: str) -> str:
        return f"AI response for: {message}"


class ChatRequest(BaseModel):
    message: str


class ChatResponse(BaseModel):
    message: str


class ChatService:
    def __init__(self, llm_client: LLMClient):
        self.llm_client = llm_client

    async def chat(self, message: str) -> str:
        return await self.llm_client.generate(message)


def get_chat_service() -> ChatService:
    return ChatService(MockLLMClient())


@app.post("/chat")
async def chat(
    request: ChatRequest,
    service: ChatService = Depends(get_chat_service),
):
    result = await service.chat(request.message)
    return ChatResponse(message=result)
```

نمونه Request و Response:

```json
// POST /chat Request
{
  "message": "What is RAG?"
}

// Response
{
  "message": "RAG stands for Retrieval-Augmented Generation..."
}
```

### ساختار پیشنهادی پروژه AI-Ready Backend

```text
app/
├── main.py
├── api/
│   └── chat.py
├── schemas/
│   └── chat.py
├── services/
│   └── chat.py
├── llm/
│   ├── client.py
│   └── mock.py
├── auth/
│   └── ...
├── db/
│   └── ...
└── core/
    └── config.py
```

## Production Considerations

- در طراحی نهایی، تمام پایه‌های جلسات قبل باید در نظر گرفته شوند: [[PostgreSQL]]، [[SQLAlchemy]] 2.x، Alembic، [[Redis]]، [[Docker Compose]]، Async، Timeout، Error Handling، Logging، Retry و Tests.
- هرگز SDK یک Provider (مانند `openai.chat(...)`) را مستقیماً داخل `ChatService` یا Route صدا نزن.

## Common Mistakes

- وابسته‌کردن مستقیم `ChatService` به یک Provider خاص (مثل OpenAI) که تعویض مدل، Fallback و تست‌نویسی را سخت می‌کند.
- عمومی گذاشتن endpoint `/chat` بدون JWT Authentication.
- تصور اینکه کلاس پیاده‌ساز در Python حتماً باید از `Protocol` ارث‌بری صریح کند (در حالی که با Structural Typing کار می‌کند).
- قاطی‌کردن مباحث Phase 2 (مانند RAG، Agent و [[Prompt Engineering]]) با معماری پایه Phase 1.

## Exercises

تمرین یکپارچه‌سازی (Integration Exercise) برای ساخت ساختار `app/` بالا و پیاده‌سازی جریان کامل:

```text
POST /chat → JWT Authentication → ChatRequest validation → ChatService → LLMClient Protocol → MockLLMClient → ChatResponse
```

معیار تکمیل: توانایی توضیح کامل جریان از Request تا Response و پاسخ به سؤال کلیدی «چرا `ChatService` نباید مستقیماً به OpenAI/Gemini وابسته باشد؟».

## My Answers and Review

- این یادداشت حاصل ترکیب دو گفت‌وگوی مرتبط به Session 21 (`Backend معماری LLM` و `Session 21 Backend Architecture`) است.
- در گفت‌وگوی اول، کاربر دو سؤال دقیق درباره `MockLLMClient` پرسید:
  1. «الان این چیو ایمپلیمنت کرده؟ اینترفیس داره؟» ← منتور مفهوم `Protocol` و Structural Typing (پیاده‌سازی ضمنی در برابر `implements` صریح در Kotlin) را توضیح داد.
  2. «`...` زیر `async def generate(...)` چیه؟» ← منتور مفهوم **Ellipsis** به‌عنوان placeholder برای تعریف Contract بدون بدنه را توضیح داد.
- در گفت‌وگوی دوم، منتور کل معماری Session 21، مقایسه با Repository/DataSource در Android و لیست کامل Production Concerns (Retry، Timeout، Rate Limit، Logging، Token tracking، Provider fallback، Mock در تست، تغییر مدل/provider، Evaluation) را جمع‌بندی کرد.
- **Status (در زمان چت اولیه):** طبق جمع‌بندی گفت‌وگوی دوم، «تقریباً تکمیل شده» و گام بعدی در roadmap، **Real LLM API Integration** (حرکت از `MockLLMClient` به Real LLM Provider) است.
- **Synced Status (`PROGRESS.md`):** `COMPLETED` (confidence `8/10`).

## Key Takeaways

- Business Logic (`ChatService`) باید به قرارداد `LLMClient(Protocol)` وابسته باشد، نه به SDK یک Provider خاص.
- با Protocol در Python، سازگاری به‌صورت Structural Typing بررسی می‌شود و `...` (Ellipsis) نشان‌دهنده متد بدون پیاده‌سازی در قرارداد است.
- ترکیب `FastAPI + JWT + Pydantic + Depends + ChatService + LLMClient` یک Backend آماده Production و آماده ورود به Phase 2 (LLM Engineering) می‌سازد.

## Review Questions

1. چرا `ChatService` نباید مستقیماً به `OpenAI` یا `Gemini` وابسته باشد و این Abstraction در Production چه قابلیت‌هایی را ممکن می‌کند؟
2. چرا `MockLLMClient` بدون ارث‌بری صریح از `LLMClient(Protocol)` با آن سازگار است؟
3. علامت `...` (Ellipsis) در بدنه متدهای یک `Protocol` چه معنایی دارد؟
4. جریان کامل یک درخواست `POST /chat` از Client تا پاسخ نهایی شامل چه لایه‌هایی است؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_04_type_hints_pyright]]
- [[Session_17_llm_api_model_interaction]]
- [[Session_20_docker_docker_compose]]
