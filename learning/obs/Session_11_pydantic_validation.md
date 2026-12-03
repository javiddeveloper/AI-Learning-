---
title: "Session 11 — Pydantic & Request Validation"
session: 11
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 11"
  - "Pydantic & Request Validation"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_10_fastapi_fundamentals]]"
next: "[[Session_12_pydantic_advanced]]"
tags:
  - ai-learning
  - session
  - python
  - pydantic
  - fastapi
  - validation
  - backend
---

# Session 11 — Pydantic & Request Validation

## Learning Objectives

- درک نقش [[Pydantic]] به‌عنوان لایه اعتبارسنجی ورودی (Request Validation) در [[FastAPI]]
- استفاده از `BaseModel` و `Field` برای اعمال قیود عددی (`gt`، `ge`، `le`)
- تعریف فیلدهای اختیاری و مقدار پیش‌فرض با `str | None = None`
- درک نحوه تبدیل Type Annotation در پارامترهای FastAPI به رفتار زمان اجرا (Runtime Behavior)

## Concepts

### 1. Pydantic چیست؟

[[Pydantic]] کتابخانه‌ای برای تعریف مدل داده و اعتبارسنجی (Validation) در [[Python]] است. اگر ورودی [[JSON]] با نوع فیلدها سازگار نباشد (مثلاً `"age": "abc"` برای `age: int`)، [[FastAPI]] پیش از رسیدن درخواست به منطق Endpoint آن را reject می‌کند.

### 2. Validation با `Field`

با `Field` می‌توان قیود عددی و محدوده‌ها را مستقیم روی فیلد تعریف کرد:

```python
from pydantic import BaseModel, Field


class CreateUserRequest(BaseModel):
    name: str
    age: int = Field(gt=0)
```

- `gt=0`: بزرگ‌تر از صفر (`age > 0`)
- `ge=0, le=2`: بین ۰ تا ۲ (`0 <= temperature <= 2`)

نمونه ورودی معتبر (`age: 30`) پذیرفته می‌شود و ورودی نامعتبر (`age: -5`) رد می‌شود.

### 3. Optional و Default

```python
class CreateUserRequest(BaseModel):
    name: str
    age: int
    email: str | None = None
```

- `email: str | None = None`: فیلد اختیاری است و می‌تواند در JSON ارسال نشود.
- `email: str`: فیلد اجباری است.

### 4. استفاده در FastAPI و نقش Runtime از Type Hints

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()


class CreateUserRequest(BaseModel):
    name: str
    age: int = Field(gt=0)


@app.post("/users")
def create_user(request: CreateUserRequest):
    return {
        "name": request.name,
        "age": request.age,
    }
```

در Python نوشتن `request: CreateUserRequest` صرفاً یک Type Annotation است، اما FastAPI از همین annotation در **Runtime** استفاده می‌کند تا بفهمد Request Body باید با `CreateUserRequest` parse و validate شود:

```text
JSON → Pydantic → CreateUserRequest → Endpoint
```

## Why It Matters

در سیستم‌های [[AI Engineering]] نباید اجازه داد هر داده خامی مستقیم وارد pipeline مربوط به [[LLM]]، [[RAG]] یا [[AI Engineering|Agent]] شود. Validation یکی از اولین لایه‌های Reliability در سرویس‌های AI است:

```text
Mobile App
    ↓
FastAPI
    ↓
Pydantic Validation
    ↓
LLM / RAG / Agent
```

نمونه واقعی یک Chat Request:

```json
{
    "message": "Explain Kotlin Coroutines",
    "temperature": 0.7
}
```

## Connection to Existing Knowledge

در [[Kotlin]] برای مدل‌سازی داده از `data class` استفاده می‌شود:

```kotlin
data class CreateUserRequest(
    val name: String,
    val age: Int
)
```

در [[Python]]/[[FastAPI]] معادل آن `BaseModel` در [[Pydantic]] است، با این تفاوت کلیدی که علاوه بر نگهداری داده، اعتبارسنجی خودکار ورودی را هم در مرز API انجام می‌دهد و FastAPI از Type Hint آن در Runtime برای parse کردن Request Body استفاده می‌کند.

## Practical Examples

### حل تمرین Session 11 — AI Chat Request API

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()


class ChatRequest(BaseModel):
    message: str
    temperature: float = Field(ge=0, le=2)
    max_tokens: int = Field(gt=0)


@app.post("/chat")
def chat(request: ChatRequest):
    return {
        "message": request.message,
        "temperature": request.temperature,
        "max_tokens": request.max_tokens,
    }
```

ورودی معتبر برای `POST /chat`:

```json
{
    "message": "Explain Event Loop",
    "temperature": 0.7,
    "max_tokens": 500
}
```

ورودی نامعتبر (توسط Pydantic رد می‌شود چون `temperature > 2`):

```json
{
  "message": "Explain Event Loop",
  "temperature": 5,
  "max_tokens": 500
}
```

## Production Considerations

انجام Validation در لایه مرز HTTP باعث تمیز ماندن Business Logic می‌شود:

```text
HTTP Request
     ↓
Pydantic Validation
     ↓
Business Logic
     ↓
LLM / Database / External API
```

در نتیجه لایه Business Logic مجبور نیست دائماً شرط‌های تکراری مثل `if temperature < 0:` را چک کند، چون داده پیش از ورود به آن لایه اعتبارسنجی شده است.

## Common Mistakes

- انجام اعتبارسنجی‌های اولیه ورودی (مثل منفی نبودن `max_tokens` یا بازه `temperature`) به‌صورت دستی داخل Business Logic به‌جای تعریف آن‌ها در مدل Pydantic.
- تصور اینکه Type Annotation در FastAPI هیچ نقشی در زمان اجرا ندارد؛ در حالی که FastAPI دقیقاً بر اساس همین annotation بدنه درخواست را به مدل Pydantic تبدیل می‌کند.

## Exercises

طراحی Endpoint `POST /chat` با مدل `ChatRequest` و قوانین زیر:
- `message`: رشته و اجباری
- `temperature`: عدد اعشاری بین `0` و `2` (`ge=0, le=2`)
- `max_tokens`: عدد صحیح بزرگ‌تر از `0` (`gt=0`)

## My Answers and Review

- در این جلسه کاربر قانون جدیدی برای روند تمرین‌ها تعیین کرد: «قانون جدید تمرین هارو خودت حل کن».
- بر همین اساس، تمرین `ChatRequest` و `POST /chat` توسط منتور پیاده‌سازی و خط‌به‌خط توضیح داده شد.
- **Status:** `COMPLETED` (جلسه روی سطح مقدماتی Pydantic Request Validation به پایان رسید و آماده ورود به Pydantic پیشرفته شد).

## Key Takeaways

- Pydantic `BaseModel` و `Field` ورودی‌های نامعتبر را پیش از رسیدن به منطق Endpoint رد می‌کنند.
- فیلدهای اختیاری با `T | None = None` تعریف می‌شوند.
- در FastAPI، Type Hint پارامتر Endpoint (`request: ChatRequest`) مستقیماً رفتار Runtime برای parsing و validation را مشخص می‌کند.
- قرار دادن Validation در مرز API، Business Logic را تمیز و قابل‌اعتماد نگه می‌دارد.

## Review Questions

1. تفاوت `Field(gt=0)` با `Field(ge=0)` چیست؟
2. چگونه یک فیلد را در Pydantic اختیاری تعریف می‌کنیم؟
3. چرا در FastAPI نوشتن `request: ChatRequest` فقط یک راهنمای استاتیک نیست و در Runtime اثر می‌گذارد؟
4. چرا اعتبارسنجی `temperature` و `max_tokens` پیش از فراخوانی LLM در Production اهمیت دارد؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_05_dataclasses_pydantic_orm]]
- [[Session_10_fastapi_fundamentals]]
- [[Session_12_pydantic_advanced]]
