---
title: "Session 31 — Vector Search with PostgreSQL & pgvector"
session: 31
phase: "Phase 4 — Embeddings, Vector Search & RAG"
type: learning-session
status: in-progress
aliases:
  - "Session 31"
  - "Vector Search with PostgreSQL & pgvector"
moc: "[[MOC_Phase_4_Embeddings_RAG]]"
prev: "[[Session_30_embeddings_semantic_representation]]"
next: "[[Session_32_rag_ingestion_pipeline]]"
tags:
  - ai-learning
  - session
  - postgresql
  - pgvector
  - vector-search
  - hnsw
  - cosine-distance
  - rag
  - phase-4
---

# Session 31 — Vector Search with PostgreSQL & pgvector

## Learning Objectives

- درک مفاهیم پایه ذخیره و جست‌وجوی برداری: `Vector Storage`، `Similarity Search` و `Top-k Retrieval`
- فعال‌سازی افزونه [[pgvector]] در [[PostgreSQL]] و طراحی جدول `documents` با ستون‌های `content`، `metadata` (`JSONB`) و `embedding` (`VECTOR`)
- اجرای جست‌وجوی `Top-k` با عملگر فاصله کسینوسی (`<=>`) در [[pgvector]]
- شناخت تفاوت `Exact Search` و `Approximate Search` و زمان مناسب برای ساخت ایندکس [[HNSW]]
- اعمال فیلتر [[RAG|Metadata]] و جداسازی Tenantها در کوئری‌های برداری
- درک تفاوت شهودی و عددی [[Cosine Similarity|Euclidean Distance]] (فاصله اقلیدسی) و [[Cosine Similarity|Cosine Distance]] (فاصله کسینوسی)

## Concepts

### 1. مفاهیم اصلی جست‌وجوی برداری

- **Vector Storage:** ذخیره‌کردن [[Embeddings|Embedding]] هر متن در دیتابیس، کنار متن اصلی و [[RAG|Metadata]].
- **Similarity Search:** پیدا کردن بردارهایی که از نظر معنایی به بردار Query نزدیک‌ترند.
- **Top-k Retrieval:** برگرداندن بهترین `k` نتیجه (مثلاً ۵ سند مرتبط با سؤال کاربر).

[[pgvector]] افزونه‌ای برای [[PostgreSQL]] است که ذخیره‌سازی بردارها و جست‌وجوی شباهت را ممکن می‌کند؛ بنابراین در این مرحله نیازی به یادگیری یک دیتابیس برداری جداگانه نیست.

### 2. عملگر `<=>` و جست‌وجوی Top-k

در pgvector، عملگر `<=>` **فاصله کسینوسی (Cosine Distance)** را محاسبه می‌کند. فاصله کمتر به معنای شباهت بیشتر است؛ بنابراین نتایج با `ORDER BY embedding <=> ...` (صعودی) و `LIMIT k` برگردانده می‌شوند.

### 3. Exact Search در مقابل Approximate Search (HNSW)

- **Exact Search:** تمام ردیف‌های واجد شرایط بررسی می‌شوند. دقت کامل در یافتن نزدیک‌ترین همسایه‌ها دارد، اما در دیتاست‌های بزرگ هزینه اسکن بالاتری دارد.
- **Approximate Search ([[HNSW]]):** با ساخت ایندکس تقریبی روی ستون `embedding` (مثلاً با `vector_cosine_ops`)، سرعت جست‌وجو در دیتاست‌های بزرگ بسیار بالاتر می‌رود، اما ممکن است برخی نتایج مرتبط از دست بروند (کاهش `Recall`).
  - **محدودیت ابعاد ایندکس در `pgvector`:** ستون‌های نوع `vector` برای ایندکس‌های [[HNSW]] (و `IVFFlat`) حداکثر تا **۲٬۰۰۰ بُعد** را پشتیبانی می‌کنند، در حالی که نوع `halfvec` تا **۴٬۰۰۰ بُعد** را پشتیبانی می‌کند (نکته حیاتی هنگام استفاده از مدل‌های ۳٬۰۷۲ بُعدی مانند `text-embedding-3-large`).

> نکته عملی: برای شروع، ابتدا `Exact Search` را یاد بگیر و بعد عملکرد [[HNSW]] را اندازه‌گیری کن. ایجاد ایندکس از همان ابتدا الزاماً مفید نیست؛ برای جداول کوچک ممکن است اسکن مستقیم سریع‌تر باشد.

### 4. فیلتر Metadata و امنیت Multi-tenant

شباهت معنایی به‌تنهایی کافی نیست؛ در دیتابیس چندسازمانی باید شرط `WHERE metadata->>'tenant_id' = :tenant_id` اعمال شود. مقدار `tenant_id` باید از هویت احرازشده کاربر در سمت سرور به دست آید، نه از خروجی [[LLM]] یا ورودی غیرقابل‌اعتماد کاربر.

### 5. مقایسه عددی: Euclidean Distance در مقابل Cosine Distance

در پاسخ به سؤال کاربر درباره اینکه چرا `query = [0.85, 0.15, 0.2]` به `document_1 = [0.9, 0.1, 0.2]` نزدیک‌تر از `document_2 = [0.1, 0.8, 0.3]` است:

**مقایسه مؤلفه‌به‌مؤلفه:**
- اختلاف `document_1` با `query`: `[0.05, 0.05, 0.00]` ← فاصله اقلیدسی ≈ `0.071`
- اختلاف `document_2` با `query`: `[0.75, 0.65, 0.10]` ← فاصله اقلیدسی ≈ `0.997`

تفاوت مهم در [[Embeddings]]:
- **Euclidean Distance:** فاصله مستقیم بین دو نقطه در فضا را می‌سنجد.
- **Cosine Distance (`<=>` در pgvector):** به‌جای تمرکز صرف بر فاصله عددی، **زاویه (جهت)** بین دو بردار را بررسی می‌کند.

## Why It Matters

ذخیره‌سازی بردارها کنار داده‌های رابطه‌ای و [[RAG|Metadata]] در [[PostgreSQL]] با pgvector به ما امکان می‌دهد یک موتور جست‌وجوی معنایی واقعی با پشتیبانی از تراکنش، فیلترهای SQL و امنیت Tenant بسازیم، بدون اینکه پیچیدگی نگهداری یک دیتابیس برداری مجزا را در ابتدای مسیر به سیستم اضافه کنیم.

## Connection to Existing Knowledge

- مدل ذخیره سند در جدول `documents` شبیه ذخیره یک Entity در [[SQLAlchemy]] است، با این تفاوت که یک ستون مخصوص `VECTOR` برای جست‌وجوی برداری دارد.
- ادامه مستقیم [[Session_30_embeddings_semantic_representation]] که در آن مفهوم Embedding و Cosine Similarity معرفی شد.

## Practical Examples

### بردارهای ساختگی آموزشی

```python
document_1 = [0.9, 0.1, 0.2]  # Python supports asynchronous programming with asyncio.
document_2 = [0.1, 0.8, 0.3]  # Jetpack Compose uses recomposition to update the UI.

query = [0.85, 0.15, 0.2]
```

> توجه: این بردارهای سه‌بعدی صرفاً ساختگی هستند؛ در پروژه واقعی ابعاد ستون `VECTOR(...)` باید دقیقاً با ابعاد خروجی مدل Embedding انتخاب‌شده مطابقت داشته باشد.

### فعال‌سازی `pgvector` و ساخت جدول `documents`

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
    id BIGSERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    metadata JSONB NOT NULL DEFAULT '{}',
    embedding VECTOR(3) NOT NULL
);
```

### اجرای جست‌وجوی Top-k با Cosine Distance

```sql
SELECT
    id,
    content,
    embedding <=> '[0.85, 0.15, 0.2]' AS distance
FROM documents
ORDER BY embedding <=> '[0.85, 0.15, 0.2]'
LIMIT 3;
```

### ساخت ایندکس `HNSW` برای جست‌وجوی تقریبی سریع‌تر

```sql
CREATE INDEX documents_embedding_hnsw_idx
ON documents
USING hnsw (embedding vector_cosine_ops);
```

### جست‌وجوی برداری همراه با فیلتر امنیتی `tenant_id`

```sql
SELECT id, content
FROM documents
WHERE metadata->>'tenant_id' = :tenant_id
ORDER BY embedding <=> :query_embedding
LIMIT 5;
```

## Production Considerations

- ابعاد ستون `VECTOR(n)` باید دقیقاً با مدل Embedding انتخاب‌شده هماهنگ باشد؛ همچنین برای ایندکس‌های `HNSW` (و `IVFFlat`) در [[pgvector]]، ستون `vector` حداکثر تا **۲٬۰۰۰ بُعد** و ستون `halfvec` تا **۴٬۰۰۰ بُعد** را پشتیبانی می‌کند (مثلاً برای مدل‌های ۳٬۰۷۲ بُعدی مانند `text-embedding-3-large` باید از `halfvec` یا کاهش ابعاد استفاده کرد).
- در ایندکس‌های تقریبی مانند HNSW، فیلتر Metadata (مثل `tenant_id`) ممکن است پس از پیمایش ایندکس (post-filtering) اعمال شود و تعداد نتایج برگشتی یا `Recall` را کاهش دهد؛ بنابراین باید هم `Recall` و هم ایزوله‌سازی داده‌ها آزمایش شود. از **pgvector 0.8.0+** می‌توان با تنظیم `hnsw.iterative_scan` (با مقادیر `relaxed_order` یا `strict_order`؛ مقدار پیش‌فرض `off`) افت Recall ناشی از post-filtering را کاهش داد تا ایندکس در صورت کمبود ردیف‌های فیلترشده به‌طور خودکار پیمایش را ادامه دهد.
- ساخت ایندکس HNSW برای جداول کوچک ضروری نیست و باید با اندازه‌گیری واقعی در مقابل `Exact Search` تصمیم گرفت.
- `tenant_id` همیشه باید از هویت احرازشده کاربر در سمت سرور استخراج شود.

## Common Mistakes

- ایجاد زودهنگام ایندکس HNSW روی دیتاست‌های کوچک بدون اندازه‌گیری عملکرد `Exact Search`.
- تکیه بر شباهت معنایی بدون اعمال فیلتر `tenant_id` یا دریافت `tenant_id` از ورودی غیرقابل‌اعتماد کاربر / خروجی [[LLM]].
- نادیده گرفتن تأثیر فیلترهای `WHERE` روی تعداد نتایج و `Recall` هنگام استفاده از ایندکس‌های تقریبی.

## Exercises

هدف: پیاده‌سازی یک نمونه کوچک با [[Python]]، [[SQLAlchemy]] 2.x و PostgreSQL + pgvector طبق چک‌لیست ۶ مرحله‌ای:
1. **راه‌اندازی:** فعال‌سازی `pgvector` و ساخت جدول `documents` با `content`، `metadata` و `embedding`.
2. **درج داده:** ذخیره حداقل ۵ سند با بردارهای ساختگی هم‌اندازه.
3. **جست‌وجو:** پیاده‌سازی تابع `search_documents(query_embedding, limit)` با `Top-k`.
4. **فیلتر دسترسی:** برگرداندن فقط اسناد `tenant` مشخص.
5. **تست:** بررسی ترتیب نتایج، محدودیت تعداد، فیلتر `tenant` و ورودی نامعتبر با [[pytest]].
6. **اندازه‌گیری:** مقایسه زمان جست‌وجوی `Exact` با `HNSW` و بررسی محدودیت نتایج تقریبی.

## My Answers and Review

- **پرسش کاربر در جلسه:** درباره بردارهای `document_1 = [0.9, 0.1, 0.2]`، `document_2 = [0.1, 0.8, 0.3]` و `query = [0.85, 0.15, 0.2]` پرسید: «چرا کوئری به داکیومن ۱ نزدیک‌تره؟»
  - **توضیح منتور:** مقایسه مستقیم مؤلفه‌ها، محاسبه فاصله اقلیدسی (`0.071` در برابر `0.997`) و یادآوری تفاوت آن با [[Cosine Similarity|Cosine Distance]] (`<=>`) در pgvector.
- **سؤال‌های باز مانده در چت (بدون پاسخ کاربر):**
  1. اگر دیتابیس یک میلیون سند داشته باشد، چرا جست‌وجوی `Exact` ممکن است کند شود و HNSW چطور این مشکل را کاهش می‌دهد؟ (تفاوت سرعت و `Recall`).
  2. چرا در جست‌وجوی معنایی، بررسی جهت دو بردار می‌تواند از بررسی فاصله مستقیم آن‌ها مفیدتر باشد؟
- **پیاده‌سازی عملی:** هنوز انجام و بررسی نشده است (۰ از ۶ مورد چک‌لیست).
- **Status:** `IN_PROGRESS` — مفاهیم پایه تدریس و سؤال شهودی کاربر درباره نزدیکی بردارها پاسخ داده شد؛ پاسخ به سؤالات مفهومی و پیاده‌سازی عملی با SQLAlchemy و pytest باقی مانده است.

## Key Takeaways

- pgvector امکان ذخیره بردارها کنار متن و `JSONB` در PostgreSQL و اجرای جست‌وجوی `Top-k` را با عملگر `<=>` (Cosine Distance) فراهم می‌کند.
- `Exact Search` دقت کامل دارد اما در مقیاس بالا کند می‌شود؛ HNSW جست‌وجوی تقریبی سریع‌تر ارائه می‌دهد با Trade-off روی `Recall`.
- فیلترهای دسترسی مثل `tenant_id` باید در سطح کوئری دیتابیس و از هویت احرازشده سرور اعمال شوند و تأثیر آن‌ها روی `Recall` در ایندکس‌های تقریبی تست شود.

## Review Questions

1. اگر دیتابیس یک میلیون سند داشته باشد، چرا جست‌وجوی `Exact` کند می‌شود و ایندکس HNSW چگونه و با چه Trade-offای این مشکل را کاهش می‌دهد؟
2. چرا در جست‌وجوی معنایی، بررسی جهت دو بردار (Cosine Distance) می‌تواند از بررسی فاصله مستقیم آن‌ها (Euclidean Distance) مفیدتر باشد؟
3. عملگر `<=>` در pgvector چه چیزی را محاسبه می‌کند و چرا نتایج را به شکل صعودی مرتب می‌کنیم؟
4. چرا هنگام استفاده از ایندکس تقریبی همراه با شرط `WHERE metadata->>'tenant_id' = ...` باید هم `Recall` و هم ایزوله‌سازی داده‌ها را آزمایش کرد؟

## Related Notes

- [[MOC_Phase_4_Embeddings_RAG]]

- [[Session_30_embeddings_semantic_representation]]
- [[Session_32_rag_ingestion_pipeline]]
- [[Session_33_retrieval_sql_cosine_distance]]
