---
title: "Session 10 — FastAPI Fundamentals"
session: 10
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 10"
  - "FastAPI Fundamentals"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_09_http_rest]]"
next: "[[Session_11_pydantic_validation]]"
tags:
  - ai-learning
  - session
  - python
  - fastapi
  - rest-api
  - pydantic
  - swagger
  - backend
---

# Session 10 — FastAPI Fundamentals

## Learning Objectives

- درک جایگاه [[FastAPI]] در معماری Backend و [[AI Engineering]]
- ساخت یک [[FastAPI]] Application پایه و اجرای آن با [[uv]]
- کار با Path Operations (`GET`، `POST`، `PUT`، `DELETE`)
- دریافت و اعتبارسنجی Path Parameter، Query Parameter و Request Body با [[Pydantic]]
- تست تعاملی API با [[HTTP & REST|Swagger]] / [[HTTP & REST|OpenAPI]] در مسیر `/docs`

## Concepts

### 1. FastAPI چیست و چرا برای AI مهم است؟

[[FastAPI]] یک Web Framework در [[Python]] برای ساخت APIهای مدرن و production-oriented است. در مسیر [[AI Engineering]] نقش لایه expose کردن قابلیت‌های AI (مثل [[LLM]]، [[RAG]]، [[AI Engineering|Agent]] و Embedding) به کلاینت‌ها را دارد:

```text
LLM / Model
    ↓
Python
    ↓
FastAPI
    ↓
REST API
    ↓
Android / Web / Backend
```

### 2. ساختار یک FastAPI Application

```text
session_10/
├── pyproject.toml
└── src/
    └── main.py
```

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def root():
    return {"message": "Hello AI Engineering"}
```

اجرا با [[uv]]:

```bash
uv run fastapi dev src/main.py
```

- `app = FastAPI()`: نمونه اصلی Application را می‌سازد.
- `@app.get("/")`: یک Decorator است که به FastAPI می‌گوید هر درخواست `GET /` را به تابع `root()` هدایت کند.
- `return {"message": "Hello AI Engineering"}`: یک `dict` در Python است که FastAPI آن را خودکار به [[JSON]] تبدیل می‌کند.

```text
GET / → root() → JSON Response
```

### 3. Path Parameter

```python
@app.get("/restaurants/{restaurant_id}")
def get_restaurant(restaurant_id: int):
    return {
        "id": restaurant_id,
        "name": "Restaurant A",
    }
```

- `{restaurant_id}` از URL خوانده می‌شود.
- با annotation `restaurant_id: int`، درخواست `/restaurants/42` معتبر است ولی `/restaurants/abc` به‌صورت خودکار Validation Error برمی‌گرداند.

### 4. Query Parameter

```python
@app.get("/restaurants")
def get_restaurants(city: str):
    return {
        "city": city,
    }
```

برای درخواست `GET /restaurants?city=tehran`، FastAPI پارامتر `city` را از Query String استخراج می‌کند.

### 5. Request Body با Pydantic

```python
from pydantic import BaseModel


class CreateRestaurantRequest(BaseModel):
    name: str
    city: str


@app.post("/restaurants")
def create_restaurant(request: CreateRestaurantRequest):
    return {
        "name": request.name,
        "city": request.city,
    }
```

مسیر پردازش در FastAPI + Pydantic:

```text
JSON → Validation → Python Object → Function
```

### 6. Swagger / OpenAPI

پس از اجرای سرور، مسیر `http://127.0.0.1:8000/docs` به‌صورت خودکار [[HTTP & REST|Swagger]] UI تولید می‌کند و اجازه تست مستقیم `GET`، `POST`، `PUT` و `DELETE` را بدون نیاز به نوشتن کلاینت جداگانه می‌دهد.

## Why It Matters

در سرویس‌های Backend و AI، تقریباً تمام قابلیت‌های پایتونی (مدل‌ها، RAG، Agentها) باید از طریق یک API استاندارد، سریع و دارای قرارداد دقیق در دسترس اپلیکیشن‌های موبایل، وب یا سرویس‌های دیگر قرار گیرند. FastAPI ترکیب [[Type Hints]]، اعتبارسنجی خودکار با [[Pydantic]] و مستندسازی خودکار OpenAPI را به‌شکل آماده فراهم می‌کند.

## Connection to Existing Knowledge

- **Spring Boot → FastAPI:** جایگاه FastAPI در پایتون مشابه Spring Boot در اکوسیستم Java/Kotlin است.
- **`CreateRestaurantRequest(BaseModel)`** از نظر ذهنی به `data class` در [[Kotlin]] نزدیک است، با این تفاوت که Pydantic علاوه بر data modeling، validation و serialization نیز انجام می‌دهد:

```kotlin
data class CreateRestaurantRequest(
    val name: String,
    val city: String,
)
```

## Practical Examples

نمونه Endpoint بازگرداندن لیست:

```python
@app.get("/restaurants")
def get_restaurants():
    return [
        {"id": 1, "name": "Restaurant A"},
        {"id": 2, "name": "Restaurant B"},
    ]
```

خروجی `GET /restaurants`:

```json
[
  {
    "id": 1,
    "name": "Restaurant A"
  },
  {
    "id": 2,
    "name": "Restaurant B"
  }
]
```

نمونه Request Body برای `POST /restaurants`:

```json
{
  "name": "Pizza House",
  "city": "Tehran"
}
```

## Production Considerations

- استفاده از Type Hints دقیق در Path/Query Parameters و مدل‌های Pydantic برای جلوگیری از ورود داده نامعتبر به Handlerها.
- تست سریع قراردادهای API از طریق `/docs` در مرحله توسعه با `uv run fastapi dev`.
- برای سرویس‌های واقعی باید مباحث تکمیلی مانند `response_model`، HTTP Status Codes و [[Dependency Injection]] نیز به این پایه اضافه شوند.

## Common Mistakes

- ارسال مقدار ناسازگار با نوع تعریف‌شده در Path Parameter (مثلاً `/restaurants/abc` برای `int`) بدون در نظر گرفتن خطای Validation خودکار FastAPI.
- اشتباه گرفتن Query Parameter با Path Parameter در تعریف مسیر Endpoint.

## Exercises

طراحی یک API برای سیستم **Appointment** (بدون دیتابیس و با یک لیست ساده `appointments = []`) شامل:
1. `GET /appointments` — دریافت لیست نوبت‌ها
2. `GET /appointments/{appointment_id}` — دریافت یک نوبت
3. `POST /appointments` — ساخت نوبت با Request Body زیر:

```json
{
  "customer_name": "Ali",
  "doctor_name": "Dr. Ahmadi",
  "date": "2026-09-10",
  "time": "14:30"
}
```

4. `DELETE /appointments/{appointment_id}` — حذف نوبت

## My Answers and Review

- کاربر اعلام کرد که روی این مفاهیم پایه FastAPI تسلط دارد («کامپلت کن بلدم اینا رو») و کدی برای تمرین Appointment ارسال نشد.
- **Status:** `COMPLETED` — Confidence: `9/10` (بر اساس خوداظهاری کاربر در جلسه و ثبت در `PROGRESS.md`).

## Key Takeaways

- `app = FastAPI()` و Decoratorهایی مثل `@app.get` و `@app.post` مسیرهای API را به توابع Python متصل می‌کنند.
- FastAPI با تکیه بر Type Hints و [[Pydantic]]، Path Parameter، Query Parameter و Request Body را خودکار parse و validate می‌کند.
- مسیر `/docs` به‌صورت خودکار Swagger UI برای تست API فراهم می‌کند.

## Review Questions

1. وقتی در `@app.get("/restaurants/{restaurant_id}")` نوع پارامتر `int` باشد و کلاینت `/restaurants/abc` بفرستد چه اتفاقی می‌افتد؟
2. FastAPI چگونه تشخیص می‌دهد یک پارامتر تابع باید از Path، Query یا Request Body خوانده شود؟
3. مسیر `/docs` در FastAPI چه کاربردی دارد؟
4. چرا FastAPI برای expose کردن سرویس‌های AI و LLM انتخاب رایجی است؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_09_http_rest]]
- [[Session_11_pydantic_validation]]
