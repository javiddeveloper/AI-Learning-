---
title: "Session 09 — HTTP & REST"
session: 9
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 09"
  - "HTTP & REST"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_08_async_python_asyncio]]"
next: "[[Session_10_fastapi_fundamentals]]"
tags:
  - ai-learning
  - session
  - http
  - rest
  - fastapi
  - pydantic
  - idempotency
  - rate-limiting
  - backend
---

# Session 09 — HTTP & REST

## Learning Objectives

- درک چرخه کامل [[HTTP & REST|HTTP]] Request و Response از دید Backend و Production
- طراحی [[HTTP & REST|REST]] API حول Resourceها با انتخاب دقیق HTTP Methods، Path/Query Parameters، Headers و Status Codes
- تفکیک دقیق [[Authentication & Authorization|Authentication]] (`401`) و [[Authentication & Authorization|Authorization]] (`403`)
- شناخت الگوهای قابلیت اطمینان شبکه در Production: **Timeout**، **Retry + [[Retry & Backoff|Exponential Backoff]]**، **Rate Limiting** و **[[Idempotency]]**
- درک نقش دوگانه [[FastAPI]] به‌عنوان Server (در برابر کلاینت) و Client (در برابر سرویس‌های بیرونی با [[HTTP & REST|httpx]])
- پیاده‌سازی یک REST API کامل با [[FastAPI]] و [[Pydantic]] (`Restaurant API`)

## Concepts

### 1. ساختار HTTP Request و Response

یک HTTP Request چهار بخش اصلی دارد: **Method**، **URL (Path + Query Parameters)**، **Headers** و **Body**:

```http
POST /doctors/7/appointments?notify=true HTTP/1.1
Authorization: Bearer abc123
Content-Type: application/json
Accept: application/json

{
    "customer_id": 42,
    "time": "10:30"
}
```

- **Path Parameter:** مشخص می‌کند دقیقاً کدام resource هدف است (`GET /doctors/7`).
- **Query Parameter:** برای filtering، searching، sorting، pagination و رفتار اختیاری استفاده می‌شود (`GET /doctors?specialty=cardiology&city=tehran`).
- **REST Resource Design:** مسیرها حول اسم Resource طراحی می‌شوند (`/users`، `/orders`، `/restaurants`) نه فعل (`/getAllUsers`، `/deleteUserById`).

### 2. HTTP Methods

| Method | مفهوم |
|---|---|
| `GET` | دریافت resource |
| `POST` | ایجاد resource یا اجرای عملیات |
| `PUT` | جایگزینی کامل resource |
| `PATCH` | تغییر بخشی از resource (Partial Update) |
| `DELETE` | حذف resource |

### 3. HTTP Status Codes

- **موفقیت:** `200 OK`، `201 Created` (ساخت resource جدید)، `204 No Content` (موفق بدون Body، مثل `DELETE`).
- **خطای Client:**
  - `400 Bad Request`: مشکل syntax/structure درخواست
  - `401 Unauthorized`: مشکل [[Authentication & Authorization|Authentication]] (هویت نامشخص یا token نامعتبر)
  - `403 Forbidden`: مشکل Authorization (هویت مشخص است ولی permission ندارد)
  - `404 Not Found`: resource پیدا نشد
  - `409 Conflict`: تعارض با state فعلی (مثلاً نوبت تکراری)
  - `422 Unprocessable Entity`: خطای Validation (پاسخ استاندارد FastAPI برای خطای Pydantic)
  - `429 Too Many Requests`: عبور از محدودیت Rate Limit
- **خطای Server:** `500 Internal Server Error`، `502 Bad Gateway`، `503 Service Unavailable`، `504 Gateway Timeout`.

### 4. الگوهای Production: Timeout، Retry، Rate Limiting و Idempotency

- **Timeout:** تعیین سقف انتظار (مثل `connect timeout = 2s` و `read timeout = 5s`). نکته مهم: Timeout به معنی شکست قطعی سرویس نیست؛ فقط یعنی کلاینت دیگر منتظر نمی‌ماند.
- **Retry و Exponential Backoff:** فقط خطاهای موقت (مثل `408`، `429`، `502`، `503`، `504`) ممکن است قابل retry باشند؛ خطاهای `400`، `401`، `403`، `404` معمولاً نباید retry شوند. برای جلوگیری از تشدید فشار روی سرور از **Exponential Backoff** (`1s → 2s → 4s`) به‌همراه کمی **jitter** استفاده می‌شود.
- **Rate Limiting:** محدود کردن تعداد درخواست در بازه زمانی (مثلاً `100 requests / minute`) و برگرداندن `429 Too Many Requests` برای جلوگیری از abuse و کنترل هزینه [[LLM]] API.
- **[[Idempotency]]:** اگر یک `POST /orders` یا `POST /payments` روی سرور موفق شود ولی response در شبکه گم شود و کلاینت پس از Timeout دوباره retry کند، بدون Idempotency سفارش/پرداخت تکراری ثبت می‌شود. با ارسال هدر `Idempotency-Key: abc-123`، سرور درخواست تکراری را تشخیص داده و نتیجه قبلی را برمی‌گرداند:

```text
Network retry ≠ duplicate business operation
```

### 5. نقش Server و Client در FastAPI

[[FastAPI]] نسبت به اپلیکیشن موبایل ([[Kotlin|Android]]) نقش **Server** دارد و درخواست‌ها را دریافت می‌کند؛ اما وقتی خودش برای تکمیل کار به سرویس‌های بیرونی (مثل Weather API یا [[LLM]] API) درخواست می‌زند، نقش **Client** پیدا می‌کند و از کتابخانه‌هایی مثل httpx استفاده می‌کند:

```text
                 ┌──────────────┐
Android ────────►│   FastAPI    │──────► Weather API / AI API (via httpx)
  (Client)       │   (Server)   │──────► Database
                 └──────────────┘
```

### 6. آشنایی با بخش‌های اصلی FastAPI در این جلسه

- **Routing:** اتصال مسیر و Method به تابع با Decorator (`@app.get`، `@app.post`، `@app.patch`، `@app.delete`).
- **Request / Response Model:** تفکیک مدل ورودی (`CreateRestaurantRequest`) از مدل خروجی (`RestaurantResponse`) و اعمال قرارداد خروجی با `response_model` برای جلوگیری از نشت فیلدهای داخلی.
- **[[Dependency Injection]] (`Depends`):** تزریق وابستگی‌های مشترک مثل `get_current_user` در سطح هر Request.
- **Middleware:** اجرای منطق مشترک قبل و بعد از Endpoint (مثل Logging، Request ID، CORS، Metrics، Timing).
- **OpenAPI:** تولید خودکار schema و مستندات تعاملی API از روی [[Type Hints]].

## Why It Matters

در [[AI Engineering]] سرویس‌های Backend دائماً با [[LLM]] APIها و سرویس‌های بیرونی ارتباط HTTP دارند که ممکن است `503`، `429` یا Timeout بدهند و هزینه‌بر باشند. درک دقیق Timeout، Retry با Backoff، Rate Limiting و Idempotency مرز بین یک API آزمایشی و یک سرویس Production قابل‌اعتماد است.

## Connection to Existing Knowledge

نگاشت ذهنی از [[Kotlin|Android]] / [[Kotlin]] به FastAPI:

| Android / Kotlin | Python / FastAPI |
|---|---|
| `data class` | `Pydantic BaseModel` |
| Retrofit (سمت Client) | FastAPI (سمت Server) / `httpx` (سمت Client) |
| `@POST("orders")` | `@app.post("/orders")` |
| `@Body request` | پارامتر تابع با نوع `BaseModel` |
| Gson / Moshi | Pydantic validation & serialization |
| `suspend fun` | `async def` |
| Hilt DI (Dependency Graph) | `Depends(...)` (Request-level Dependency Resolution) |

## Practical Examples

### تمرین نهایی حل‌شده — Restaurant API (`restaurant_api/main.py`)

```python
from fastapi import FastAPI, HTTPException, Query, status
from pydantic import BaseModel, Field

app = FastAPI(title="Restaurant API")


class CreateRestaurantRequest(BaseModel):
    name: str = Field(min_length=2)
    city: str = Field(min_length=2)


class UpdateRestaurantRequest(BaseModel):
    name: str | None = Field(default=None, min_length=2)
    city: str | None = Field(default=None, min_length=2)


class RestaurantResponse(BaseModel):
    id: int
    name: str
    city: str


restaurants: dict[int, RestaurantResponse] = {
    1: RestaurantResponse(id=1, name="Pizza House", city="Tehran"),
    2: RestaurantResponse(id=2, name="Burger Land", city="Shiraz"),
}


@app.get(
    "/restaurants",
    response_model=list[RestaurantResponse],
)
async def get_restaurants(
    city: str | None = None,
    limit: int = Query(default=10, ge=1, le=100),
):
    result = list(restaurants.values())

    if city is not None:
        result = [
            restaurant
            for restaurant in result
            if restaurant.city.lower() == city.lower()
        ]

    return result[:limit]


@app.get(
    "/restaurants/{restaurant_id}",
    response_model=RestaurantResponse,
)
async def get_restaurant(restaurant_id: int):
    restaurant = restaurants.get(restaurant_id)

    if restaurant is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Restaurant not found",
        )

    return restaurant


@app.post(
    "/restaurants",
    response_model=RestaurantResponse,
    status_code=status.HTTP_201_CREATED,
)
async def create_restaurant(request: CreateRestaurantRequest):
    new_id = max(restaurants.keys(), default=0) + 1
    restaurant = RestaurantResponse(
        id=new_id,
        name=request.name,
        city=request.city,
    )
    restaurants[new_id] = restaurant
    return restaurant


@app.patch(
    "/restaurants/{restaurant_id}",
    response_model=RestaurantResponse,
)
async def update_restaurant(
    restaurant_id: int,
    request: UpdateRestaurantRequest,
):
    restaurant = restaurants.get(restaurant_id)

    if restaurant is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Restaurant not found",
        )

    updated_restaurant = RestaurantResponse(
        id=restaurant.id,
        name=request.name if request.name is not None else restaurant.name,
        city=request.city if request.city is not None else restaurant.city,
    )
    restaurants[restaurant_id] = updated_restaurant
    return updated_restaurant


@app.delete(
    "/restaurants/{restaurant_id}",
    status_code=status.HTTP_204_NO_CONTENT,
)
async def delete_restaurant(restaurant_id: int):
    if restaurant_id not in restaurants:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Restaurant not found",
        )

    del restaurants[restaurant_id]
```

### نکات خط‌به‌خط `get_restaurants`

- `response_model=list[RestaurantResponse]`: خروجی API لیستی از `RestaurantResponse` است.
- `city: str | None = None`: پارامتر Query اختیاری برای فیلتر (مقایسه case-insensitive با `.lower()`).
- `limit: int = Query(default=10, ge=1, le=100)`: پارامتر Query عددی با پیش‌فرض ۱۰ و محدوده `1 <= limit <= 100`.
- `list(restaurants.values())`: تبدیل مقادیر dictionary به لیست و سپس برش با List Slicing (`result[:limit]`).

## Production Considerations

- همیشه روی تماس‌های HTTP بیرونی Timeout بگذار تا resourceها نامحدود قفل نشوند.
- ترکیب Retry و Rate Limit بدون Exponential Backoff و Jitter می‌تواند سرور تحت فشار را از پا بیندازد (Retry Storm).
- برای عملیات غیر-idempotent مثل `POST /orders` یا `POST /payments` پیش از فعال کردن Retry، از `Idempotency-Key` استفاده کن.
- مدل‌های Request و Response را جدا نگه دار تا فیلدهای داخلی (مثل `secret_internal_data`، `owner_id`، `internal_status`) به کلاینت نشت نکنند.
- در سرویس واقعی با [[PostgreSQL]] و [[SQLAlchemy]]، فیلتر و pagination (`city` و `limit`) باید در سطح کوئری دیتابیس انجام شود، نه روی لیست در حافظه.

## Common Mistakes

- retry کردن کورکورانه `POST` بدون `Idempotency-Key` که منجر به ثبت سفارش یا پرداخت تکراری می‌شود.
- retry کردن خطاهای دائمی کلاینت (`400`، `401`، `403`، `404`).
- اشتباه گرفتن `401 Unauthorized` (عدم احراز هویت) با `403 Forbidden` (عدم دسترسی).
- خلط نقش Client و Server در FastAPI (تصور اینکه `@app.get` درخواست می‌فرستد، در حالی که Endpoint دریافت‌کننده درخواست است).
- استفاده از یک مدل یکسان برای Request و Response و افشای داده‌های داخلی.

## Exercises

1. **طراحی REST (بخش اول):** طراحی endpointهای سیستم نوبت‌دهی (`doctors`، `customers`، `appointments`) با Method، Path، Query و Status Code مناسب (کاربر اعلام کرد روی این بخش مسلط است).
2. **تمرین نهایی — Restaurant API:** پیاده‌سازی CRUD کامل (`GET /restaurants` با `city` و `limit`، `GET /restaurants/{id}`، `POST /restaurants` با `201`، `PATCH /restaurants/{id}` برای Partial Update، `DELETE /restaurants/{id}` با `204` و `404`) به‌همراه Validation با `Field(min_length=2)` و `Query(default=10, ge=1, le=100)`.

## My Answers and Review

- کاربر بخش پایه HTTP/REST را از تجربه Android مسلط بود، اما سه سؤال مفهومی کلیدی مطرح کرد که عمیق توضیح داده شدند:
  1. تفکیک نقش Client و Server در FastAPI (چه زمانی FastAPI سرور است و چه زمانی با `httpx` کلاینت می‌شود).
  2. درک کامل جریان `CreateRestaurantRequest` ← `create_restaurant()` ← `RestaurantResponse` و نقش `response_model`.
  3. توضیح خط‌به‌خط تابع `get_restaurants` (`list[RestaurantResponse]`، `Query`، `ge`/`le`، List Comprehension و List Slicing).
- تمرین نهایی Restaurant API به درخواست کاربر توسط منتور پیاده‌سازی و توضیح داده شد.
- **Status:** `COMPLETED` — Confidence: `8.5/10` (ثبت‌شده در Repository در پایان جلسه).

## Key Takeaways

- REST حول Resourceها طراحی می‌شود و Status Codeها قرارداد دقیق وضعیت عملیات هستند (`201`، `204`، `401`، `403`، `404`، `409`، `422`، `429`).
- جریان شبکه قابل‌اعتماد: `Timeout → Retryable? → Exponential Backoff + Jitter → Idempotency → Rate Limiting`.
- FastAPI در برابر کلاینت Server است و در برابر سرویس‌های بیرونی با `httpx` Client می‌شود.
- `PATCH` برای Partial Update است و `response_model` قرارداد خروجی API را تضمین می‌کند.

## Review Questions

1. تفاوت `401 Unauthorized` و `403 Forbidden` چیست؟
2. چرا retry کردن یک `POST /orders` پس از Timeout بدون `Idempotency-Key` خطرناک است؟
3. چرا در Retry از Exponential Backoff و Jitter استفاده می‌کنیم و کدام Status Codeها معمولاً نباید retry شوند؟
4. تفاوت `PUT` و `PATCH` چیست و چگونه `UpdateRestaurantRequest` در FastAPI از Partial Update پشتیبانی می‌کند؟
5. چگونه یک سرویس FastAPI می‌تواند هم‌زمان هم Server باشد و هم Client؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_08_async_python_asyncio]]
- [[Session_10_fastapi_fundamentals]]
