---
title: "Session 12 — Pydantic Advanced"
session: 12
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 12"
  - "Pydantic Advanced"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_11_pydantic_validation]]"
next: "[[Session_13_dataclasses_domain_models]]"
tags:
  - ai-learning
  - session
  - python
  - pydantic
  - fastapi
  - serialization
  - backend
---

# Session 12 — Pydantic Advanced

## Learning Objectives

- مدل‌سازی ساختارهای تودرتو با **Nested Models** در [[Pydantic]]
- تعریف مقدارهای پیش‌فرض (**Field Defaults**) در مدل‌های API
- تبدیل مدل‌های Pydantic به `dict` و [[JSON]] با `model_dump()` و `model_dump_json()`
- تفکیک **Request Model** از **Response Model** و کنترل خروجی API با `response_model` به‌عنوان Security Boundary
- شناخت نقش لایه **Application / Service** بین FastAPI Endpoint و سرویس‌های خارجی مانند [[LLM]]

## Concepts

### 1. Nested Models (مدل‌های تودرتو)

در APIهای واقعی معمولاً Request ساختار تودرتو دارد:

```json
{
    "message": "Hello",
    "user": {
        "id": 123,
        "name": "Javid"
    }
}
```

در [[Pydantic]] می‌توان مدل داخلی (`User`) را به عنوان نوع فیلد در مدل بیرونی (`ChatRequest`) استفاده کرد تا [[FastAPI]] کل ساختار تودرتو را خودکار validate کند:

```python
from pydantic import BaseModel


class User(BaseModel):
    id: int
    name: str


class ChatRequest(BaseModel):
    message: str
    user: User
```

### 2. Field Defaults

```python
class ChatRequest(BaseModel):
    message: str
    temperature: float = 0.7
    max_tokens: int = 1000
```

اگر کلاینت فقط `{"message": "Hello"}` بفرستد، Pydantic به‌صورت خودکار مقادیر `temperature=0.7` و `max_tokens=1000` را قرار می‌دهد. این الگو در AI APIها بسیار رایج است.

### 3. Serialization: `model_dump()` و `model_dump_json()`

- تبدیل مدل Pydantic به `dict` پایتون:

```python
request = ChatRequest(message="Hello", temperature=0.7)
data = request.model_dump()
# {'message': 'Hello', 'temperature': 0.7, 'max_tokens': 1000}
```

- تبدیل مدل Pydantic به رشته [[JSON]]:

```python
json_data = request.model_dump_json()
```

### 4. Response Model و Security Boundary

ممکن است مدل داخلی Backend شامل داده‌های حساس مثل `password` باشد:

```python
class User(BaseModel):
    id: int
    name: str
    email: str
    password: str


class UserResponse(BaseModel):
    id: int
    name: str
    email: str
```

با تعیین `response_model=UserResponse` در Endpoint، [[FastAPI]] خروجی را مطابق `UserResponse` فیلتر می‌کند و `password` هرگز به کلاینت ارسال نمی‌شود:

```python
@app.get("/users/{user_id}", response_model=UserResponse)
def get_user(user_id: int):
    return User(
        id=user_id,
        name="Javid",
        email="javid@example.com",
        password="secret",
    )
```

خروجی واقعی ارسال‌شده به کلاینت:

```json
{
    "id": 123,
    "name": "Javid",
    "email": "javid@example.com"
}
```

### 5. لایه Application / Service

بین لایه API و سرویس‌های خارجی (مثل [[LLM]] Provider)، منطق اصلی برنامه (ساخت prompt، بررسی محدودیت‌ها، فراخوانی LLM) در یک Service قرار می‌گیرد:

```python
@app.post("/chat")
def chat(request: ChatRequest):
    return chat_service.send_message(request)


class ChatService:
    def send_message(self, request: ChatRequest):
        # ساخت prompt، بررسی محدودیت‌ها و صدا زدن LLM
        return llm.generate(request.message)
```

## Why It Matters

تفکیک Request Model، Service Layer و Response Model پایه معماری [[AI Engineering]] برای [[LLM]] API، Structured Output و [[Tool Calling]] است:

```text
HTTP Request
     ↓
Pydantic Request Model
     ↓
Application / Service
     ↓
LLM Provider
     ↓
Pydantic Response Model
     ↓
HTTP Response
```

## Connection to Existing Knowledge

- `model_dump()` از نظر کاربرد شبیه تبدیل `data class` در [[Kotlin]] به ساختار قابل ارسال است.
- معماری لایه‌ای با `Application / Service` شبیه الگوی رایج در [[Kotlin|Android]] است:

```text
FastAPI Endpoint  ≈  UI / Controller
ChatService       ≈  ViewModel / UseCase
Repository / LLM  ≈  Repository / API
```

## Practical Examples

### تمرین حل‌شده Session 12 — Nested `POST /chat` با `response_model`

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class User(BaseModel):
    id: int
    name: str


class ChatRequest(BaseModel):
    message: str
    user: User
    temperature: float = 0.7
    max_tokens: int = 1000


class ChatResponse(BaseModel):
    message: str
    user_name: str
    temperature: float


@app.post("/chat", response_model=ChatResponse)
def chat(request: ChatRequest):
    return ChatResponse(
        message=f"Received: {request.message}",
        user_name=request.user.name,
        temperature=request.temperature,
    )
```

نمونه Request ارسالی از کلاینت:

```json
{
    "message": "Explain async Python",
    "user": {
        "id": 10,
        "name": "Javid"
    },
    "temperature": 0.7
}
```

جریان پردازش:

```text
Client JSON → FastAPI → ChatRequest (Nested validation روی request.user) → Business Logic → ChatResponse → JSON Response
```

## Production Considerations

- همیشه از `response_model` جداگانه استفاده کن تا فیلدهای داخلی یا حساس (مثل `password`، tokenها یا متادیتای داخلی) به‌اشتباه در خروجی API نشت نکنند؛ این یک **Security Boundary** است.
- در [[FastAPI]] استفاده از Service Layer اجباری نیست، اما در سیستم‌های Production برای تفکیک منطق کسب‌وکار از لایه HTTP و سهولت تست و تزریق وابستگی ([[Dependency Injection]]) بسیار مفید است.

## Common Mistakes

- برگرداندن مستقیم مدل داخلی کاربر یا دیتابیس از Endpoint بدون تعریف `response_model` و افشای ناخواسته فیلدهای حساس مثل `password`.
- قرار دادن کل منطق ساخت prompt، محدودیت‌ها و فراخوانی سرویس‌های خارجی داخل تابع Endpoint به‌جای جداسازی در لایه Service.

## Exercises

طراحی Endpoint `POST /chat` شامل Nested Model (`User` داخل `ChatRequest`)، مقدارهای پیش‌فرض (`temperature = 0.7`، `max_tokens = 1000`) و مدل خروجی مجزا (`ChatResponse`) با `response_model=ChatResponse`.

## My Answers and Review

- طبق قانون جلسه قبل، تمرین توسط منتور حل و توضیح داده شد.
- کاربر درباره مفهوم و نقش `Application / Service` در نمودار معماری سؤال پرسید که با مثال `ChatService` و مقایسه با `ViewModel / UseCase / Repository` در [[Kotlin|Android]] توضیح داده شد.
- **Status:** `COMPLETED` (پوشش کامل Nested Models، Defaults، Serialization، `model_dump()`، `model_dump_json()`، Request/Response Models و `response_model`).

## Key Takeaways

- Nested Models اعتبارسنجی ساختارهای JSON پیچیده و تودرتو را خودکار می‌کنند.
- `model_dump()` مدل را به `dict` و `model_dump_json()` آن را به رشته JSON تبدیل می‌کند.
- `response_model` در FastAPI خروجی API را فیلتر می‌کند و به‌عنوان Security Boundary عمل می‌کند.
- لایه `Application / Service` منطق اصلی برنامه را از جزئیات HTTP جدا می‌کند.

## Review Questions

1. چگونه یک مدل تودرتو (Nested Model) در Pydantic تعریف می‌شود؟
2. تفاوت `model_dump()` و `model_dump_json()` چیست؟
3. چرا استفاده از `response_model` در FastAPI یک Security Boundary محسوب می‌شود؟
4. نقش لایه `Application / Service` بین FastAPI Endpoint و LLM Provider چیست؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_11_pydantic_validation]]
- [[Session_13_dataclasses_domain_models]]
