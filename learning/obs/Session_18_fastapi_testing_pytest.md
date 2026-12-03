---
title: "Session 18 — Testing in FastAPI with pytest"
session: 18
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 18"
  - "Testing in FastAPI with pytest"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_17_llm_api_model_interaction]]"
next: "[[Session_19_code_quality_ruff_pyright_precommit]]"
tags:
  - ai-learning
  - session
  - testing
  - pytest
  - fastapi
  - mocking
  - async
  - backend
---

# Session 18 — Testing in FastAPI with pytest

## Learning Objectives

- آشنایی با ابزار [[pytest]] و قراردادهای نام‌گذاری و ساختار پوشه `tests/`
- نوشتن تست برای endpointهای [[FastAPI]] با `TestClient` بدون نیاز به اجرای واقعی سرور (`uvicorn`)
- تست Validation و کدهای وضعیت HTTP (`200`/`201`، `422`، `401`، `403`، `409`)
- تفکیک [[pytest|Unit Test]] و [[pytest|Integration Test]]
- استفاده از Mocking، `pytest.fixture` و تست کدهای `async` با `pytest-asyncio`
- درک اهمیت تست کردن مسیرهای خطا (غیر از Happy Path) در سرویس‌های Backend و [[AI Engineering]]

## Concepts

### 1. Testing در Backend و AI Systems

هدف از تست در Backend بررسی رفتار کل جریان زیر در شرایط مختلف است:

```text
Request → FastAPI → Validation → Business Logic → Database / External API → Response
```

برای مثال در `POST /restaurants` باید بررسی کنیم:
- ورودی معتبر ← `201`
- ورودی نامعتبر ← `422`
- داده تکراری ← `409`
- بدون Authentication ← `401`
- کاربر بدون Permission ← `403`

در AI Backend نیز نمی‌توان فقط به جواب دادن [[LLM]] اکتفا کرد؛ باید بخش‌های deterministic (ساختار پاسخ، دسته‌بندی مجاز، status code) و سناریوهای خطا (`LLM timeout`، `LLM invalid JSON`، `Rate limit`، `Validation failure`، `Database failure`) را تست کرد.

### 2. ابزار pytest و ساختار تست‌ها

قرارداد استاندارد pytest:
- نام فایل‌ها: `test_*.py` در پوشه جداگانه `tests/` (`test_health.py`، `test_restaurants.py`، `test_auth.py`).
- نام توابع تست: `def test_...():`

```python
def add(a: int, b: int) -> int:
    return a + b


def test_add():
    result = add(2, 3)

    assert result == 5
```

اجرای تست‌ها:

```bash
uv add --dev pytest pytest-asyncio
pytest
```

### 3. تست FastAPI با `TestClient`

`TestClient` مستقیماً با اپلیکیشن [[FastAPI]] کار می‌کند و نیازی به بالا آوردن سرور واقعی با `uvicorn app.main:app` ندارد:

```python
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)


def test_health():
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

### 4. Unit Test در برابر Integration Test

- **Unit Test:** تست یک واحد مستقل (مثلاً `calculate_total(100, 10) == 110`) بدون درگیر کردن Database، HTTP، [[FastAPI]]، [[Redis]] یا External API.
- **Integration Test:** تست همکاری چند کامپوننت با هم (`HTTP → FastAPI → Service → Database`) برای اطمینان از صحت کل جریان.

### 5. Mocking

وقتی سرویس به یک API خارجی وصل است (مثلاً `https://weather-api.com`)، نباید در تست واقعاً درخواست اینترنتی بفرستیم؛ چون تست کند، ناپایدار و وابسته به سرویس خارجی می‌شود. با Mocking، dependency واقعی را در تست با یک پیاده‌سازی کنترل‌شده جایگزین می‌کنیم.

### 6. `pytest.fixture`

`fixture` مثل یک dependency قابل استفاده مجدد برای تست‌هاست:

```python
import pytest
from fastapi.testclient import TestClient

from app.main import app


@pytest.fixture
def client():
    return TestClient(app)


def test_health(client):
    response = client.get("/health")

    assert response.status_code == 200
```

### 7. تست توابع Async با `pytest-asyncio`

برای تست توابع `async def` از `pytest-asyncio` و دکوراتور `@pytest.mark.asyncio` استفاده می‌شود:

```python
import pytest


@pytest.mark.asyncio
async def test_get_user():
    result = await get_user()

    assert result.id == 1
```

## Why It Matters

بدون تست خودکار، هر تغییر در مدل‌های [[Pydantic]]، منطق سرویس یا لایه ارتباط با [[LLM]] می‌تواند خطاهای خاموش در Production ایجاد کند. تست کردن خطاها (Timeout، Rate Limit، Validation Error، Auth Error) اطمینان می‌دهد که سرویس در شرایط واقعی نیز قابل پیش‌بینی رفتار می‌کند.

## Connection to Existing Knowledge

- `pytest` ≈ `JUnit` در [[Kotlin]] / [[Kotlin|Android]].
- `pytest + pytest-asyncio` ≈ `JUnit + Coroutines`.
- Mocking در [[Python]] دقیقاً همان ذهنیت جایگزینی `Real Repository` با `Fake/Mock Repository` (مثل `class FakeUserRepository : UserRepository`) در تست‌های [[Kotlin|Android]] است.

## Practical Examples

### تست ایجاد رستوران و Validation Error (`422`)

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

```python
def test_create_restaurant():
    response = client.post(
        "/restaurants",
        json={
            "name": "Cafe Tehran",
            "city": "Tehran",
        },
    )

    assert response.status_code == 200

    body = response.json()

    assert body["name"] == "Cafe Tehran"
    assert body["city"] == "Tehran"


def test_create_restaurant_validation_error():
    response = client.post(
        "/restaurants",
        json={
            "name": "Cafe Tehran",
        },
    )

    assert response.status_code == 422
```

### نمونه assertion در تست‌های AI Backend

```python
assert response.status_code == 200
assert result["category"] in ["technical", "business", "other"]
```

## Production Considerations

- **فقط Happy Path را تست نکن:** علاوه بر حالت موفق (`test_success`)، حتماً حالات زیر را پوشش بده:
  - Validation Error (`422`)
  - Authentication Error (`401`) و Authorization Error (`403`)
  - Not Found (`404`) و Conflict (`409` مثل duplicate restaurant)
  - External API Failure، Timeout و Database Failure
- سرویس‌های خارجی (از جمله [[LLM]] APIها) را در تست‌های واحد و API با Mock/Fake جایگزین کن تا تست‌ها سریع و پایدار باشند.

## Common Mistakes

- بسنده کردن به تست مسیر موفق (Happy Path) و نادیده گرفتن خطاهای Validation، Auth و Failureهای زیرساختی.
- زدن درخواست واقعی به اینترنت یا APIهای خارجی در طول اجرای تست.
- اشتباه گرفتن Unit Test با Integration Test.

## Exercises

ساخت endpoint `POST /restaurants` با بدنه:

```json
{
  "name": "Cafe Tehran",
  "city": "Tehran"
}
```

و نوشتن تست‌های زیر در `tests/test_restaurants.py`:
1. ایجاد موفق ← `200`/`201`
2. نبودن `name` ← `422`
3. نبودن `city` ← `422`
4. `name` خالی ← validation error
5. بررسی response body

## My Answers and Review

- کاربر بدون پیاده‌سازی دستی تمرین خواست جلسه بسته شود و ریپوی Git آپدیت شود.
- منتور Session 18 را `COMPLETED` (Confidence: `8/10`) ثبت کرد و `PROGRESS.md`، `CURRENT_STATE.md`، `KNOWLEDGE.md` و `SESSION_18_TESTING.md` را به‌روزرسانی کرد.
- **Status:** `COMPLETED` (تئوری کامل پوشش داده شد؛ تمرین عملی بدون پیاده‌سازی کاربر به درخواست کاربر ثبت شد).

## Key Takeaways

- pytest ابزار اصلی تست در [[Python]] است و با `TestClient` می‌توان endpointهای FastAPI را بدون اجرای سرور واقعی تست کرد.
- از `pytest.fixture` برای اشتراک‌گذاری setup تست‌ها، از `pytest-asyncio` برای تست‌های `async` و از Mocking برای ایزوله‌کردن سرویس‌های خارجی استفاده کن.
- تست Production باید هم مسیر موفق و هم خطاهای Validation، Auth، Conflict، Timeout و Database Failure را پوشش دهد.

## Review Questions

1. تفاوت Unit Test و Integration Test چیست؟
2. چرا در تست سرویس‌هایی که به API خارجی یا LLM وصل هستند از Mocking استفاده می‌کنیم؟
3. `TestClient` در FastAPI چگونه بدون اجرای `uvicorn` درخواست HTTP را تست می‌کند؟
4. برای تست یک تابع `async def` در pytest به چه ابزار و دکوراتوری نیاز داریم؟
5. چرا تست کردن Happy Path به‌تنهایی برای یک سرویس Production کافی نیست؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_17_llm_api_model_interaction]]
- [[Session_19_code_quality_ruff_pyright_precommit]]
