---
title: "Session 33 — Retrieval, SQL & Cosine Distance in pgvector"
session: 33
phase: "Phase 4 — Embeddings, Vector Search & RAG"
type: learning-session
status: in-progress
aliases:
  - "Session 33"
  - "Retrieval, SQL & Cosine Distance in pgvector"
moc: "[[MOC_Phase_4_Embeddings_RAG]]"
prev: "[[Session_32_rag_ingestion_pipeline]]"
next: "[[Session_34_reranking_advanced_retrieval]]"
tags:
  - ai-learning
  - session
  - retrieval
  - sql
  - postgresql
  - pgvector
  - cosine-distance
  - rag
  - phase-4
---

# Session 33 — Retrieval, SQL & Cosine Distance in pgvector

## Learning Objectives

- خواندن و درک خط‌به‌خط کوئری SQL مرحله [[Retrieval]] در `postgres_store.py` (شامل `SELECT`، Alias، `INNER JOIN`، `WHERE`، `CAST`، `ORDER BY` و `LIMIT`)
- استفاده امن از پارامترهای کوئری در [[SQLAlchemy]] (`:query_vector`، `:tenant_id`، `:top_k`) برای جلوگیری از SQL Injection
- درک دقیق رابطه [[Cosine Similarity]] و [[Cosine Similarity|Cosine Distance]] و عملگرهای مقایسه بردار در [[pgvector]] (`<=>`، `<->`، `<#>`)
- محاسبه مرحله‌به‌مرحله و دستی `Dot Product`، طول بردار (Norm)، [[Cosine Similarity]] و Cosine Distance

## Concepts

### 1. کالبدشکافی کوئری SQL بازیابی (Retrieval)

هدف کوئری Retrieval: پیدا کردن نزدیک‌ترین Chunkها به سؤال کاربر، فقط از بین اطلاعات متعلق به همان `Tenant`.

- **`SELECT` و Alias:** انتخاب ستون‌های موردنیاز (`c.id AS chunk_id`، `c.document_id`، `c.content`، `d.source_name AS source`، `c.page_number AS page`). نام‌های `c` و `d` اسم مستعار (Alias) جدول‌ها هستند و `AS` نام خروجی ستون را مشخص می‌کند.
- **`FROM` و `INNER JOIN`:** یک `Document` می‌تواند چندین `Chunk` داشته باشد (رابطه `One-to-Many`). با `INNER JOIN documents AS d ON d.id = c.document_id` هر Chunk به Document متناظرش وصل می‌شود تا `source_name` قابل بازیابی باشد؛ فقط ردیف‌هایی که در هر دو جدول تطبیق دارند برگردانده می‌شوند.
- **`WHERE` و `CAST`:** شرط `WHERE c.tenant_id = CAST(:tenant_id AS uuid)` نتایج کوئری را به Tenant مجاز محدود می‌کند (تبدیل نوع به `uuid` با `CAST`). توجه داشته باش که `WHERE tenant_id` یک **فیلتر در لایه اپلیکیشن** است و فقط تا زمانی از داده‌ها محافظت می‌کند که همه‌ی کوئری‌ها این شرط را فراموش نکنند؛ اعمال واقعی ایزوله‌سازی در سطح دیتابیس نیازمند **[[PostgreSQL]] Row-Level Security (RLS)** است (ترکیب `WHERE tenant_id` + `RLS` دفاع چندلایه یا defense-in-depth ایجاد می‌کند).
- **محاسبه فاصله برداری:** `c.embedding <=> CAST(:query_vector AS vector) AS distance` فاصله کسینوسی هر Chunk با بردار پرسش را محاسبه می‌کند.
- **`ORDER BY distance ASC`:** مرتب‌سازی صعودی از کوچک به بزرگ؛ چون در Cosine Distance عدد کمتر یعنی شباهت بیشتر.
- **`LIMIT :top_k`:** بازگرداندن فقط `k` نتیجه برتر (`Top-K Retrieval`).
- **پارامترهای `:` (Parameterized Query):** مقادیر `:query_vector`، `:tenant_id` و `:top_k` هنگام اجرا از طریق [[SQLAlchemy]] به کوئری متصل می‌شوند و از تزریق مستقیم ورودی کاربر به متن SQL (SQL Injection) جلوگیری می‌کنند.

### 2. Cosine Similarity در مقابل Cosine Distance

رابطه این دو معیار:
$$\text{Cosine Distance} = 1 - \text{Cosine Similarity}$$

| Cosine Similarity | Cosine Distance | تفسیر |
| --- | --- | --- |
| `1.0` | `0.0` | جهت کاملاً یکسان (زاویه ۰ درجه) |
| `0.8` | `0.2` | شباهت زیاد |
| `0.5` | `0.5` | شباهت متوسط |
| `0.0` | `1.0` | عمود بر هم (زاویه ۹۰ درجه) |
| `-1.0` | `2.0` | جهت کاملاً مخالف (زاویه ۱۸۰ درجه) |

نکته کلیدی: Cosine به **زاویه** توجه می‌کند، نه طول بردار. برای مثال دو بردار `A = [1, 2]` و `B = [2, 4]` طول متفاوت اما جهت یکسان دارند، پس `Cosine Similarity = 1` و `Cosine Distance = 0` است.

### 3. عملگرهای مقایسه بردار در pgvector

| عملگر | مفهوم |
| --- | --- |
| `<=>` | Cosine Distance |
| `<->` | Euclidean / L2 Distance |
| `<#>` | Negative Inner Product |

در این پروژه از `<=>` استفاده می‌شود و در صورت نیاز می‌توان هم‌زمان `similarity` را با `1 - (embedding <=> CAST(:query_vector AS vector))` محاسبه کرد.

### 4. محاسبه دستی و مرحله‌به‌مرحله (مثال Session 31)

برای بردارهای:
- `query = [0.85, 0.15, 0.20]`
- `document_1 = [0.90, 0.10, 0.20]`
- `document_2 = [0.10, 0.80, 0.30]`

**مرحله ۱ — ضرب داخلی (Dot Product) برای Query و Document 1:**
$$(0.85 \times 0.90) + (0.15 \times 0.10) + (0.20 \times 0.20) = 0.765 + 0.015 + 0.040 = 0.820$$

**مرحله ۲ — طول هر بردار (Norm):**
- Query Length: $\sqrt{0.85^2 + 0.15^2 + 0.20^2} = \sqrt{0.7225 + 0.0225 + 0.0400} = \sqrt{0.785} \approx 0.8860$
- Document 1 Length: $\sqrt{0.90^2 + 0.10^2 + 0.20^2} = \sqrt{0.81 + 0.01 + 0.04} = \sqrt{0.86} \approx 0.9274$

**مرحله ۳ — Cosine Similarity:**
$$\frac{0.8200}{0.8860 \times 0.9274} \approx 0.998$$

**مرحله ۴ — Cosine Distance:**
$$1 - 0.998 = 0.002$$

مقایسه نهایی:
| مقایسه | Cosine Similarity | Cosine Distance |
| --- | --- | --- |
| Query و Document 1 | `0.998` | `0.002` |
| Query و Document 2 | `0.348` | `0.652` |

در نتیجه `Document 1` بسیار نزدیک‌تر به `Query` است.

## Why It Matters

لایه [[Retrieval]] قلب تپنده هر سیستم [[RAG]] است. تسلط بر کوئری SQL بازیابی، `JOIN` بین اسناد و قطعات، فیلتر امنیتی `tenant_id` در سطح دیتابیس و درک دقیق ریاضیات Cosine Distance باعث می‌شود بتوانی رفتار جست‌وجوی برداری را دیباگ، بهینه‌سازی و ایمن کنی.

## Connection to Existing Knowledge

- ادامه مستقیم [[Session_31_vector_search_postgresql_pgvector]] (استفاده از همان بردارهای مثال و عملگر `<=>`) و [[Session_32_rag_ingestion_pipeline]] (جداول `documents` و `document_chunks`).
- استفاده از `INNER JOIN` و پارامترهای امن در [[SQLAlchemy]] به تجربه قبلی در SQL، دیتابیس‌های رابطه‌ای و امنیت Backend متصل می‌شود.

## Practical Examples

### کوئری کامل Retrieval در `postgres_store.py`

```sql
SELECT
    c.id AS chunk_id,
    c.document_id,
    c.content,
    d.source_name AS source,
    c.page_number AS page,
    c.embedding <=> CAST(:query_vector AS vector) AS distance
FROM document_chunks AS c
INNER JOIN documents AS d
    ON d.id = c.document_id
WHERE c.tenant_id = CAST(:tenant_id AS uuid)
ORDER BY distance ASC
LIMIT :top_k;
```

### ارسال پارامترها از Python به SQLAlchemy

```python
params = {
    "query_vector": [0.85, 0.15, 0.20],
    "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
    "top_k": 5,
}
```

### نمایش هم‌زمان `distance` و `similarity` در SQL

```sql
SELECT
    id,
    content,
    embedding <=> CAST(:query_vector AS vector) AS distance,
    1 - (embedding <=> CAST(:query_vector AS vector)) AS similarity
FROM document_chunks
ORDER BY distance ASC
LIMIT 5;
```

### ساخت ایندکس `HNSW` برای دیتابیس بزرگ

```sql
CREATE INDEX document_chunks_embedding_idx
ON document_chunks
USING hnsw (embedding vector_cosine_ops);
```

## Production Considerations

1. **سازگاری مدل Embedding:** بردار Query و بردار اسناد باید با یک مدل Embedding سازگار تولید شوند؛ مقایسه بردارهای دو مدل مختلف حتی با ابعاد یکسان معتبر نیست.
2. **ایزوله‌سازی Tenant (Defense-in-Depth):** فیلتر `WHERE tenant_id = :tenant_id` باید در خود SQL اعمال شود (نه پس از خواندن داده همه شرکت‌ها در [[Python]])، اما به‌تنهایی یک **فیلتر لایه اپلیکیشن** است و اگر در کوئری‌ای فراموش شود، محافظتی ایجاد نمی‌کند؛ برای تضمین واقعی در سطح دیتابیس باید از **[[PostgreSQL]] Row-Level Security (RLS)** در کنار `WHERE tenant_id` استفاده کرد.
3. **جلوگیری از SQL Injection:** همیشه از Parameterized Queries (`:query_vector`، `:tenant_id`، `:top_k`) استفاده کن.
4. **Similarity به معنای قطعیت نیست:** امتیاز `0.85` به معنی ۸۵٪ احتمال مرتبط بودن نیست؛ یک امتیاز هندسی است.
5. **عدم تعیین Threshold ثابت بدون ارزیابی:** حذف نتایج زیر آستانه‌ای مثل `0.7` بدون ارزیابی روی داده واقعی درست نیست؛ Threshold باید با مجموعه سؤال و پاسخ واقعی تعیین شود.
6. **ایندکس برای مقیاس بالا و محدودیت ابعاد:** در دیتابیس بزرگ استفاده از [[HNSW]] جست‌وجو را سریع‌تر می‌کند، اما به جای جست‌وجوی دقیق از Approximate Nearest Neighbor استفاده می‌شود. همچنین در [[pgvector]]، ایندکس `HNSW` (و `IVFFlat`) روی ستون `vector` حداکثر تا **۲٬۰۰۰ بُعد** و روی ستون `halfvec` حداکثر تا **۴٬۰۰۰ بُعد** پشتیبانی می‌شود.

## Common Mistakes

- مرتب‌سازی `Cosine Distance` با `DESC` به جای `ASC` (در Distance عدد کمتر یعنی شباهت بیشتر).
- دریافت داده‌های همه Tenantها از دیتابیس و فیلتر کردن آن‌ها در کد [[Python]] به جای شرط `WHERE` در SQL.
- قرار دادن مستقیم ورودی کاربر در متن کوئری SQL به جای استفاده از پارامترها.
- فرض اینکه `Similarity = 0.9` تضمین می‌کند متن قطعاً پاسخ سؤال کاربر است، یا تعیین Threshold ثابت بدون آزمایش روی داده واقعی.

## Exercises

1. **تمرین SQL (۳ سؤال):**
   - برای دریافت فقط متن Chunkها کدام بخش کوئری را تغییر می‌دهیم؟ (`SELECT` / `WHERE` / `ORDER BY` / `LIMIT`)
   - برای دریافت فقط اطلاعات Company A از چه بخشی استفاده می‌کنیم؟ (`FROM` / `JOIN` / `WHERE` / `LIMIT`)
   - برای نمایش نزدیک‌ترین بردارها در ابتدا کدام درست است؟ (`ORDER BY distance DESC` / `ORDER BY distance ASC` / ...)
2. **تمرین Cosine Distance (۴ سؤال):**
   - چرا در RAG معمولاً Cosine Distance را با `ASC` مرتب می‌کنیم؟
   - اگر دو بردار طول متفاوت اما جهت یکسان داشته باشند، Cosine Distance آن‌ها چقدر است؟
   - آیا `Similarity = 0.9` تضمین می‌کند متن واقعاً پاسخ سؤال کاربر است؟ چرا؟
   - در `ORDER BY embedding <=> :query_vector ASC LIMIT 3;` چه اتفاقی می‌افتد؟
3. **تمرین محاسبه دستی Dot Product:**
   برای `A = [0.5, 0.2, 0.3]` و `B = [0.4, 0.1, 0.2]`، حاصل Dot Product چقدر است؟ (`0.28` / `0.24` / `0.16` / `0.70`)

## My Answers and Review

- **بازخوردها و درخواست‌های کاربر در جلسه:**
  1. کاربر اعلام کرد کوئری SQL را متوجه نشده و نیاز به تمرین روی مباحث SQL و نمایش مستقیم کوئری در چت دارد ← منتور کل کوئری `postgres_store.py` را بخش‌به‌بخش با مثال جدول توضیح داد.
  2. کاربر خواست Cosine Distance در [[pgvector]] بیشتر توضیح داده شود ← منتور تفاوت Similarity/Distance، عملگرهای `<=>`، `<->`، `<#>` و نکات Production را شرح داد.
  3. کاربر اعلام کرد محاسبات عددی را متوجه نشده ← منتور محاسبات `Dot Product`، طول بردار، `Cosine Similarity` و `Cosine Distance` را مرحله‌به‌مرحله و با اعداد دقیق توضیح داد و تمرین ساده محاسبه `Dot Product` را مطرح کرد.
- **پاسخ به تمرین‌ها:** کاربر هنوز به تمرین‌های SQL، Cosine Distance و محاسبه Dot Product پاسخ نداده است.
- **Status:** `IN_PROGRESS` — توضیح خط‌به‌خط SQL و محاسبات Cosine Distance انجام شد؛ پاسخ به تمرین‌های مفهومی/محاسباتی و تأیید اجرای تست‌های Session 33 باقی مانده است.

## Key Takeaways

- در کوئری Retrieval با [[pgvector]]، `INNER JOIN` بین `document_chunks` و `documents` منبع سند را برمی‌گرداند، `WHERE c.tenant_id = ...` فیلتر لایه اپلیکیشن برای محدود کردن نتایج به Tenant مجاز است (که برای تضمین واقعی در سطح دیتابیس باید با **PostgreSQL RLS** همراه شود)، و `ORDER BY distance ASC LIMIT :top_k` نزدیک‌ترین قطعات را انتخاب می‌کند.
- `Cosine Distance = 1 - Cosine Similarity` است و فقط زاویه دو بردار را می‌سنجد نه طول آن‌ها را.
- محاسبه `Cosine Similarity` از تقسیم `Dot Product` بر حاصل‌ضرب طول دو بردار به دست می‌آید.

## Review Questions

1. در کوئری Retrieval، نقش `INNER JOIN documents AS d ON d.id = c.document_id` چیست؟
2. چرا در pgvector نتایج `c.embedding <=> CAST(:query_vector AS vector)` را با `ASC` مرتب می‌کنیم؟
3. تفاوت عملگرهای `<=>`، `<->` و `<#>` در pgvector چیست؟
4. حاصل `Dot Product` دو بردار `A = [0.5, 0.2, 0.3]` و `B = [0.4, 0.1, 0.2]` چقدر است؟
5. چرا تعیین یک Threshold ثابت (مثلاً `0.7`) برای همه پروژه‌های [[RAG]] بدون ارزیابی داده واقعی اشتباه است؟

## Related Notes

- [[MOC_Phase_4_Embeddings_RAG]]

- [[Session_31_vector_search_postgresql_pgvector]]
- [[Session_32_rag_ingestion_pipeline]]
- [[Session_34_reranking_advanced_retrieval]]
