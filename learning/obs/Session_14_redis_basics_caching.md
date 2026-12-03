---
title: "Session 14 — Redis Basics & Caching"
session: 14
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 14"
  - "Redis Basics & Caching"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_13_dataclasses_domain_models]]"
next: "[[Session_15_type_system_generics]]"
tags:
  - ai-learning
  - session
  - redis
  - caching
  - fastapi
  - backend
  - docker
---

# Session 14 — Redis Basics & Caching

## Learning Objectives

- درک اینکه [[Redis]] چیست و چرا در Backend و [[AI Engineering]] مهم است
- تفکیک نقش Database ([[PostgreSQL]] به‌عنوان Source of Truth) از Cache و Temporary State ([[Redis]])
- کار با مدل [[Redis|Key-Value]] و الگوی نام‌گذاری کلیدها با Namespace
- درک [[Caching|TTL]] (Time To Live)، Expiration، [[Caching|Cache Hit]] و [[Caching|Cache Miss]]
- پیاده‌سازی Cache-Aside Pattern و مدیریت Cache Invalidation
- آشنایی با کاربرد Redis در [[Retry & Backoff|Rate Limiting]] و اتصال آن به [[FastAPI]] و [[Docker Compose]]

## Concepts

### 1. Redis چیست؟

Redis یک **In-Memory Data Store** است؛ یعنی داده‌ها عمدتاً در RAM نگهداری می‌شوند و به همین دلیل بسیار سریع است. Redis فقط Cache نیست، اما یکی از مهم‌ترین کاربردهایش Caching است.

```text
PostgreSQL
    ↓
داده دائمی
کندتر ولی persistent

Redis
    ↓
داده موقت / سریع
RAM
```

### 2. Redis در برابر PostgreSQL

- **[[PostgreSQL]] = Source of Truth:** برای داده‌های دائمی مثل جدول `users` (`id | name | email`) که باید باقی بمانند.
- **Redis = Temporary Data:** برای داده‌های موقت و سریع مانند `weather:Baku` که مثلاً فقط ۶۰ ثانیه اعتبار دارد.

```text
             Permanent
                ↑
                │
          PostgreSQL
                │
                │
             Redis
                │
                ↓
          Temporary/Fast
```

### 3. مدل Key-Value و Namespace در کلیدها

ساده‌ترین مدل داده در Redis ساختار `KEY → VALUE` است:

```python
await redis.set("user:100", "Javid")

name = await redis.get("user:100")

print(name)
# Javid
```

بهتر است کلیدها را با **Namespace** بنویسیم (`user:100` به‌جای `100`):

```text
user:100
user:101

weather:Baku
weather:Tehran

session:abc123
token:abc123 → user:100
```

### 4. TTL (Time To Live)

TTL مشخص می‌کند یک داده چند ثانیه دیگر در Redis زنده بماند و پس از آن به‌صورت خودکار حذف شود:

```python
await redis.set(
    "weather:Baku",
    "25",
    ex=60,
)

ttl = await redis.ttl("weather:Baku")
# مثلاً: 57
```

انتخاب مقدار TTL یک تصمیم business/technical است و عدد ثابتی ندارد:

```text
Weather        → 60 sec
Exchange Rate  → 30 sec
User Profile   → 5 min
LLM Response   → شاید چند دقیقه/ساعت
OTP            → 2 min
Session        → مثلاً 30 min
```

### 5. Cache Hit و Cache Miss

- **Cache Hit:** داده در Redis پیدا می‌شود و مستقیماً برگردانده می‌شود.
- **Cache Miss:** داده در Redis وجود ندارد؛ بنابراین سیستم به سراغ Database، External API یا [[LLM]] می‌رود.

### 6. Cache-Aside Pattern

مهم‌ترین الگوی Caching در این مرحله:

```text
Request
   ↓
Check Redis
   ↓
 ┌──────────────┐
 │              │
Hit            Miss
 │              │
 ↓              ↓
Return       Get source
                │
                ↓
             Redis.set
                │
                ↓
              Return
```

```python
async def get_weather(city: str):
    key = f"weather:{city}"

    cached = await redis.get(key)

    if cached:
        return cached

    weather = await weather_api(city)

    await redis.set(
        key,
        weather,
        ex=60,
    )

    return weather
```

### 7. Cache Invalidation

اگر داده در [[PostgreSQL]] تغییر کند (مثلاً `user.name` از `"Javid"` به `"Ali"` تغییر یابد)، اما در Redis همچنان `user:100 → Javid` باشد، داده stale برگردانده می‌شود. راه حل، حذف کلید هنگام تغییر داده است:

```python
await redis.delete("user:100")
```

در درخواست بعدی، Cache Miss رخ می‌دهد، مقدار جدید از PostgreSQL خوانده می‌شود و Cache دوباره با مقدار تازه پر می‌شود.

### 8. Rate Limiting با Redis

برای جلوگیری از ارسال درخواست‌های بیش از حد به endpointهایی مثل `POST /login` یا کنترل سهمیه [[LLM]] APIها، Redis به دلیل عملیات شمارش بسیار سریع (`INCR`) و TTL بسیار مناسب است:

```text
rate_limit:192.168.x.x → 7

هر Request (Fixed Window):
count = INCR rate_limit:key
if count == 1:
    EXPIRE rate_limit:key 60   # تنظیم TTL فقط هنگام ایجاد کلید، نه در هر درخواست

Request 1 → 1  (EXPIRE 60s تنظیم می‌شود)
Request 2 → 2  (TTL بدون تغییر باقی می‌ماند)
...
Request 100 → 100
بعد از 60 ثانیه از اولین درخواست → key deleted
```

> **نکته Production:** اگر `EXPIRE` روی هر درخواست اجرا شود، پنجره ثابت (Fixed Window) به یک قفل لغزان (Sliding Lockout) تبدیل می‌شود و با ادامه درخواست‌ها کلید هیچ‌وقت منقضی نمی‌شود. همچنین در محیط Production باید `INCR` و `EXPIRE` شرطی را به‌صورت Atomic با یک **Lua Script** اجرا کرد تا در صورت کرش میان این دو دستور، کلیدی بدون TTL در Redis باقی نماند.

### 9. اتصال Redis به FastAPI و Docker Compose

ساختار لایه‌ای پیشنهادی:

```text
FastAPI
   │
   ├── Router
   ├── Service
   └── Redis Client
          ↓
        Redis
```

اجرای Redis در [[Docker Compose]]:

```yaml
services:
  redis:
    image: redis:7
    ports:
      - "6379:6379"
```

- اگر [[FastAPI]] روی ماشین میزبان باشد: `localhost:6379`
- اگر [[FastAPI]] هم داخل [[Docker]] باشد: `redis:6379` (نه `localhost:6379`، چون `localhost` داخل Container به خود همان Container اشاره می‌کند).

## Why It Matters

اگر ۱۰۰۰ کاربر همزمان درخواست آب‌وهوای `Baku` یا یک پرسش تکراری [[LLM]] ارسال کنند، بدون Cache مجبوریم ۱۰۰۰ بار سرویس خارجی یا مدل زبانی را صدا بزنیم. استفاده از Redis باعث کاهش Latency، کاهش درخواست‌های خارجی، کاهش هزینه LLM و کاهش فشار روی سرویس اصلی می‌شود:

```text
User Request → FastAPI → Redis (cache hit → return)
                           │ cache miss
                           ▼
                        LLM API → Redis.set(..., ttl=...) → return
```

## Connection to Existing Knowledge

- Redis را می‌توان تقریباً مانند یک `Map<K, V>` بسیار سریع و اشتراکی (shared) بین چند instance از Backend در نظر گرفت (البته با قابلیت‌های بسیار بیشتر).
- الگوی نام‌گذاری کلیدها با Namespace (`user:100`، `weather:Baku`) از نظر ذهنی مشابه ساختار مسیرها (`user/{id}`) یا Cache Keyها در [[Kotlin|Android]] است.

## Practical Examples

### کش‌کردن نتیجه Database با JSON

```python
import json


async def get_product(product_id: int):
    key = f"product:{product_id}"

    cached = await redis.get(key)

    if cached is not None:
        return json.loads(cached)

    product = await database.get_product(product_id)

    await redis.set(
        key,
        json.dumps(product),
        ex=300,
    )

    return product
```

### تمرین حل‌شده — `GET /weather/{city}`

```python
import json

from fastapi import FastAPI

app = FastAPI()


async def fetch_weather(city: str) -> dict:
    # شبیه‌سازی API خارجی
    return {
        "city": city,
        "temperature": 25,
        "condition": "Sunny",
    }


async def get_weather(city: str) -> dict:
    key = f"weather:{city}"

    cached = await redis.get(key)

    if cached is not None:
        return json.loads(cached)

    weather = await fetch_weather(city)

    await redis.set(
        key,
        json.dumps(weather),
        ex=60,
    )

    return weather


@app.get("/weather/{city}")
async def weather(city: str):
    return await get_weather(city)
```

جریان اجرا:
- **Request اول (`GET /weather/Baku`):** `weather:Baku → MISS` ← اجرای `fetch_weather()` ← ذخیره در Redis با `ex=60` ← بازگشت پاسخ.
- **Request دوم (`GET /weather/Baku`):** `weather:Baku → HIT` ← بازگشت مستقیم از Cache بدون فراخوانی `fetch_weather()`.

## Production Considerations

- **Redis را Source of Truth فرض نکن:** PostgreSQL منبع اصلی داده است و Redis برای Cache و Temporary State. اگر Redis پاک شود، سیستم نباید از کار بیفتد؛ باید با Cache Miss به سراغ PostgreSQL برود و Cache را دوباره بسازد.
- در FastAPI بهتر است یک Redis client/connection مدیریت‌شده در طول عمر application داشته باشیم، نه اینکه برای هر request یک connection جدید بسازیم.
- برای جلوگیری از داده stale، حتماً TTL مناسب تنظیم کن و در زمان تغییر داده اصلی، Cache Invalidation انجام بده.

## Common Mistakes

- استفاده از Redis به‌عنوان دیتابیس اصلی (Source of Truth) به‌جای PostgreSQL.
- کش‌کردن داده‌ها بدون TTL (باعث ماندن داده قدیمی مانند دمای ۳ روز پیش می‌شود).
- فراموش‌کردن Cache Invalidation پس از آپدیت‌کردن داده در دیتابیس.
- استفاده از `localhost:6379` از داخل یک [[Docker]] Container دیگر به‌جای نام سرویس (`redis:6379`).
- استفاده از کلیدهای بدون Namespace (مانند `100` به‌جای `user:100`).

## Exercises

ساخت یک API ساده `GET /weather/{city}` با رفتار Cache-Aside Pattern:
1. ابتدا Redis را چک کند.
2. اگر Cache وجود داشت، همان را برگرداند.
3. اگر وجود نداشت، API خارجی را صدا بزند، نتیجه را با `TTL = 60s` در Redis ذخیره کند و برگرداند.

## My Answers and Review

- کاربر از منتور خواست مباحث را دانه به دانه باز کند، مثال بزند و تمرین را خودش حل کند.
- منتور ابتدا دامنه جلسه را مطابق ROADMAP به **Redis Basics** محدود کرد (مباحث سنگین‌تر مثل Queue و Semantic Cache به آینده موکول شد) و تمام مفاهیم پایه تا حل تمرین `GET /weather/{city}` را توضیح داد.
- **Status:** بخش اول Session 14 (مفاهیم پایه Redis، Caching، TTL، Cache-Aside، Invalidation، Rate Limiting و حل تمرین توسط منتور) پوشش داده شد؛ مبحث بعدی Session 14 (Redis Data Structures: String, List, Set, Hash) در این چت هنوز شروع نشده بود و تمرین به‌صورت عملی توسط کاربر اجرا نشد.

## Key Takeaways

- Redis یک In-Memory Data Store سریع برای Cache، Temporary State و [[Retry & Backoff|Rate Limiting]] است؛ PostgreSQL همچنان Source of Truth است.
- همیشه از Namespace در نام کلیدها (`entity:id`) و از TTL متناسب با ماهیت داده استفاده کن.
- الگوی پایه Caching، Cache-Aside Pattern است: چک‌کردن Redis ← در صورت Hit بازگشت، در صورت Miss خواندن از Source و ذخیره در Redis.
- هنگام تغییر داده در دیتابیس، کلید مرتبط در Redis را با `delete` invalidate کن.

## Review Questions

1. تفاوت نقش PostgreSQL و Redis در معماری Backend چیست و چرا نباید Redis را Source of Truth فرض کرد؟
2. Cache-Aside Pattern چگونه کار می‌کند و تفاوت Cache Hit و Cache Miss چیست؟
3. چرا تنظیم TTL ضروری است و چه زمانی به Cache Invalidation دستی نیاز داریم؟
4. چرا داخل [[Docker Compose]] برای اتصال FastAPI به Redis باید از `redis:6379` به‌جای `localhost:6379` استفاده کرد؟
5. Redis چگونه برای پیاده‌سازی [[Retry & Backoff|Rate Limiting]] استفاده می‌شود؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_13_dataclasses_domain_models]]
- [[Session_15_type_system_generics]]
- [[Session_20_docker_docker_compose]]
