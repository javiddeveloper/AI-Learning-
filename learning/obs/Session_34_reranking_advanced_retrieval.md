---
title: "Session 34 — Reranking & Advanced Retrieval"
session: 34
phase: "Phase 4 — Embeddings, Vector Search & RAG"
type: learning-session
status: in-progress
aliases:
  - "Session 34"
  - "Reranking & Advanced Retrieval"
moc: "[[MOC_Phase_4_Embeddings_RAG]]"
prev: "[[Session_33_retrieval_sql_cosine_distance]]"
next: "[[Session_35_rag_evaluation_with_ragas]]"
tags:
  - ai-learning
  - session
  - rag
  - reranking
  - bi-encoder
  - cross-encoder
  - hybrid-search
  - bm25
  - rrf
  - retrieval
  - phase-4
---

# Session 34 — Reranking & Advanced Retrieval

## Learning Objectives

- درک محدودیت جست‌وجوی برداری اولیه (`Vector Search` / [[Cosine Similarity]]) و دلیل نیاز به [[Reranking]] (بازرتبه‌بندی)
- شناخت دقیق تفاوت [[Reranking|Bi-Encoder]] و [[Reranking|Cross-Encoder]] و طراحی معماری دو‌مرحله‌ای `Retrieve → Re-Rank`
- درک معیارهای `Precision` و `Recall` و این اصل کلیدی که Reranker نمی‌تواند سندی را که در نتایج اولیه Retrieval نیست پیدا کند
- آشنایی با [[Hybrid Search]] (ترکیب `Dense Search` و `Sparse Search / BM25` با [[Hybrid Search|RRF]] / Reciprocal Rank Fusion)
- مدیریت ملاحظات Production در Reranking: `Candidate Count`، `Latency`، `Batching`، `Timeout`، `Fallback`، `Caching`، `Context Budget` و `Tenant Isolation`
- یادآوری شفاف تفاوت [[Retrieval]] و Reranking و طراحی تمرین پیاده‌سازی Reranker مستقل از Provider با `Protocol` و `MockReranker`

## Concepts

### 1. مشکل اصلی Retrieval اولیه و مفهوم Reranking

در [[Session_33_retrieval_sql_cosine_distance]] یاد گرفتیم چگونه با [[Embeddings]] و [[PostgreSQL]] + [[pgvector]] اسناد مرتبط را پیدا کنیم؛ اما نزدیک‌ترین اسناد از نظر [[Cosine Similarity]] همیشه بهترین اسناد برای پاسخ به سؤال کاربر نیستند:
- **مثال ۱ (بیمه):** در پرسش «شرایط فسخ قرارداد بیمه چیست؟»، ممکن است `Document A` با شباهت `0.91` فقط درباره شرایط عمومی بیمه باشد، اما `Document E` با شباهت `0.78` دقیقاً درباره شرایط فسخ قرارداد صحبت کند.
- **مثال ۲ (تغییر رمز عبور):** در پرسش «چطور می‌توانم رمز عبور حسابم را تغییر بدهم؟»، ممکن است سند رتبه چهارم (`0.81` — امنیت حساب کاربری) اطلاعات دقیق‌تری نسبت به اسناد بالاتر داشته باشد.

**Reranking (بازرتبه‌بندی)** یعنی نتایجی که مرحله اول [[Retrieval]] پیدا کرده، دوباره با یک مدل دقیق‌تر از نظر ارتباط واقعی با Query بررسی و مرتب شوند.

### 2. معماری دو‌مرحله‌ای (`Retrieve → Re-Rank`)

```text
User Query
    |
    v
Embedding
    |
    v
Vector Search (pgvector)  ──► Initial Retrieval (مثلاً Top-20 یا Top-50)
    |
    v
Cross-Encoder Reranker    ──► بررسی ارتباط Query با هر سند و امتیازدهی مجدد
    |
    v
Select Final Top-5
    |
    v
Context Builder ──► LLM Generation
```

> نکته مهم: اعداد (مثل Top-20 / Top-50 → Top-5) صرفاً نمونه معماری هستند و برای هر پروژه باید ارزیابی شوند. Reranker قرار نیست تمام اسناد دیتابیس (مثلاً ۱۰۰ هزار Chunk) را بررسی کند؛ بلکه فقط کاندیداهای محدود مرحله اول را دقیق‌تر مرتب می‌کند.

### 3. Bi-Encoder در مقابل Cross-Encoder

| ویژگی | Bi-Encoder | Cross-Encoder |
| --- | --- | --- |
| پردازش سؤال و سند | مستقل (جداگانه) | هم‌زمان (زوج Query + Document) |
| خروجی | Vector ([[Embeddings]]) | `Relevance Score` |
| ذخیره Vector | بله (قابل ذخیره و Index در [[PostgreSQL]]) | خیر / ضروری نیست |
| مقایسه | مقایسه بردار با بردار ([[Cosine Similarity]]) | تحلیل تعامل معنایی کلمات دو متن با هم |
| سرعت | بالا | پایین‌تر (هزینه محاسباتی بیشتر برای هر زوج) |
| دقت رتبهبندی | خوب / معمولاً پایین‌تر | معمولاً بالاتر |
| کاربرد | Initial [[Retrieval]] (میلیون‌ها سند) | Reranking (ده‌ها یا صدها کاندید) |

**مثال عددی تغییر رتبه پس از Cross-Encoder (اعداد فرضی آموزشی):**
- ترتیب اولیه (Retrieval Score): `A (0.92) → B (0.89) → C (0.85) → D (0.82) → E (0.79)`
- پس از Reranker Score: `B (0.91) → D (0.88) → E (0.75) → A (0.42) → C (0.35)`
- اکنون می‌توان مثلاً فقط ۳ سند اول (`B`, `D`, `E`) را به Context Builder داد.

### 4. `Precision` و `Recall` در Retrieval

- **Precision (دقت نتایج):** از اسنادی که برگردانده‌ایم، چند مورد واقعاً مرتبط هستند؟
- **Recall (بازیابی):** از تمام اسناد مرتبط موجود در دیتابیس، چند مورد را پیدا کرده‌ایم؟

**مثال:** اگر ۱۰ سند مرتبط در دیتابیس باشد و سیستم ۵ سند برگرداند که ۴ مورد آن‌ها مرتبط باشند:
- `Precision = 4 / 5 = 80%`
- `Recall = 4 / 10 = 40%`

> اصل حیاتی: Reranking کمک می‌کند اسناد مرتبط در رتبه‌های بالاتر قرار بگیرند، اما **اگر سند مرتبط در نتایج اولیه Retrieval (مثلاً Top-20 یا Top-50) نباشد، Reranker نمی‌تواند آن را از هیچ ایجاد کند.** بنابراین `Recall` مرحله اول اهمیت بسیار زیادی دارد.

### 5. Hybrid Search (جست‌وجوی ترکیبی) و RRF

جست‌وجوی صرفاً معنایی (`Dense Search`) ممکن است در یافتن کدهای دقیق و کلیدواژه‌های خاص (مثلاً `Error Code: ISO-8583-051`) ضعیف عمل کند. راه‌حل، **[[Hybrid Search]]** است:
- **Dense Search:** پیدا کردن اسناد بر اساس معنای متن ([[Embeddings]]).
- **Sparse Search / BM25:** پیدا کردن اسناد بر اساس تطابق دقیق کلمات.
- **RRF (Reciprocal Rank Fusion):** ترکیب نتایج چند سیستم جست‌وجو بر اساس رتبه آن‌ها و سپس ارسال نتایج ترکیبی به `Cross-Encoder`. فرمول استاندارد RRF:

$$\text{RRF\_score}(d) = \sum_{i} \frac{1}{k + \text{rank}_i(d)}$$

(معمولاً با ثابت هموارسازی `k = 60`؛ `rank_i(d)` رتبه سند `d` در فهرست بازیابی `i`ام است). ادغام دو فهرست `Top 50` (از Dense Search و BM25) **تا ۱۰۰ کاندیدای یکتا (up to 100 unique candidates)** تولید می‌کند که پس از امتیازدهی با RRF برش می‌خورند (مثلاً `Top K` / `Top 50`) و به Reranker ارسال می‌شوند:

```text
                 Query
                   |
          +--------+--------+
          |                 |
          v                 v
      Dense Search       BM25 Search
          |                 |
       Top 50             Top 50
          |                 |
          +--------+--------+
                   |
                   v
       RRF Fusion (up to 100 unique candidates)
                   |
                   v
          Slice to Top K (e.g., Top 50)
                   |
                   v
              Cross-Encoder
                   |
                   v
                Final Top 5
```

### 6. یادآوری تفاوت Retrieval و Reranking

در پاسخ به سؤال کاربر («retrival چیه یادم رفته»):
- **Retrieval (بازیابی اطلاعات):** پیدا کردن مرتبط‌ترین اسناد (مثلاً ۵ سند از بین ۱۰ هزار PDF بانکی در [[PostgreSQL]]) از طریق تبدیل سؤال به Embedding، جست‌وجو در [[pgvector]]، محاسبه Cosine Distance و انتخاب `Top-K`. یعنی مشخص می‌کند **چه اسنادی احتمالاً مرتبط هستند**.
- **Reranking (بازرتبه‌بندی):** مرتب‌سازی مجدد همان نتایج پیدا شده (مثلاً تبدیل `A → B → C → D → E` به `C → A → E → B → D`) برای تشخیص اینکه **از بین آن‌ها کدام واقعاً مرتبط‌تر است**.

## Why It Matters

در سیستم‌های [[RAG]] واقعی، کیفیت پاسخ [[LLM]] به‌شدت به کیفیت Context ورودی وابسته است. معماری دو‌مرحله‌ای `Bi-Encoder (Retrieval) + Cross-Encoder (Reranking)` همراه با Hybrid Search (در صورت نیاز به تطابق دقیق کدها و اصطلاحات) تعادل عملی بین سرعت/مقیاس‌پذیری و دقت رتبه‌بندی را در Production برقرار می‌کند.

## Connection to Existing Knowledge

- ادامه مستقیم [[Session_30_embeddings_semantic_representation]] (Bi-Encoder و Embeddings)، [[Session_31_vector_search_postgresql_pgvector]] (pgvector) و [[Session_33_retrieval_sql_cosine_distance]] (Retrieval Pipeline).
- مثال `Error Code: ISO-8583-051` مستقیماً به تجربه کاربر در سیستم‌های بانکی، POS و پرداخت مرتبط است و نشان می‌دهد چرا در دامنه‌های فنی/بانکی Hybrid Search اهمیت دارد.
- استفاده از `Protocol` در [[Python]] برای تعریف قرارداد `Reranker` مستقل از Provider مشابه تعریف `Interface` در [[Kotlin]]/Java و اصول Clean Architecture است.

## Practical Examples

### الگوی مفهومی Bi-Encoder

```python
query_vector = embed("How to reset password?")

document_vector = embed(
    "Password reset instructions"
)

score = cosine_similarity(
    query_vector,
    document_vector,
)
```

### قرارداد `Reranker` با `Protocol` در Python

```python
class Reranker(Protocol):
    async def rerank(
        self,
        query: str,
        documents: list[Document],
    ) -> list[RankedDocument]:
        ...
```

### ساختار پیشنهادی تمرین `session-34-reranking`

```text
docs/learning/exercises/session-34-reranking/
├── models.py              # مدل Document و RankedDocument
├── protocols.py           # قرارداد Reranker
├── mock_reranker.py       # پیاده‌سازی آزمایشی بدون نیاز به API Key
├── retrieval_pipeline.py  # اجرای Retrieval و Reranking
├── tests/
│   └── test_reranker.py   # تست رفتار سیستم، خطاها، نتایج خالی و Top-K
└── README.md
```

## Production Considerations

| پارامتر | ملاحظه Production |
| --- | --- |
| `Candidate Count` | محدود کردن تعداد اسناد ورودی به Reranker (تعادل بین Recall و هزینه/Latency) |
| `Latency` | کنترل زمان پردازش هر درخواست |
| `Batching` | ارسال چند زوج Query/Document در یک Batch |
| `Timeout` | جلوگیری از انتظار نامحدود هنگام کندی Reranker |
| `Fallback` | استفاده کنترل‌شده از نتایج Retrieval اولیه در صورت Down شدن یا شکست Reranker |
| `Caching` | ذخیره نتیجه Reranking برای Queryهای تکراری |
| `Context Budget` | محدود کردن تعداد و اندازه Chunkهای نهایی ارسالی به LLM |
| `Tenant Isolation` / `Authorization` | اعمال اجباری فیلتر `tenant_id` و مجوز دسترسی در مرحله Retrieval پیش از Reranking |

## Common Mistakes

- اجرای مستقیم Cross-Encoder روی کل دیتابیس (صدها هزار یا میلیون‌ها سند) که باعث انفجار هزینه و Latency می‌شود.
- تصور اینکه Reranker می‌تواند اسناد مرتبطی را که در نتایج اولیه Retrieval (`Top-20` / `Top-50`) نبوده‌اند پیدا کند.
- بازیابی اسناد تمام شرکت‌ها و سپس سپردن فیلتر دسترسی به Reranker یا Prompt مدل [[LLM]]؛ کنترل دسترسی باید در Retrieval Query و لایه Authorization اعمال شود.
- نداشتن `Timeout` و `Fallback` هنگام خطای سرویس Reranker.

## Exercises

پیاده‌سازی یک `Reranking Pipeline` مستقل از Provider در مسیر `docs/learning/exercises/session-34-reranking/` با `MockReranker` (بدون نیاز به API Key):
1. تعریف مدل‌های `Document` و `RankedDocument` با حفظ Metadata و Citation اصلی.
2. تعریف `Reranker` با `Protocol` و متد `rerank` دریافت‌کننده Query و لیست اسناد.
3. پیاده‌سازی `MockReranker` و مرتب‌سازی نزولی نتایج بر اساس `Relevance Score`.
4. انتخاب `Top-K` نهایی (مثلاً تبدیل ۲۰ نتیجه به ۵ نتیجه).
5. مدیریت کنترل‌شده خطای Reranker و نوشتن تست با [[pytest]] (شامل خطاها، نتایج خالی و محدودیت Top-K).

## My Answers and Review

*(این جلسه در دو چت ثبت شده که محتوای هر دو در این یادداشت تجمیع شده است)*

- **Knowledge Check (۳ سؤال در چت دوم) — امتیاز کاربر: `3 / 3` ✅**
  1. چرا مستقیماً از `Cross-Encoder` برای جست‌وجوی یک میلیون سند استفاده نمی‌کنیم؟ → پاسخ صحیح: **چون باید هر Query و سند با هم پردازش شوند و هزینه محاسباتی بالاست**.
  2. اگر سند مرتبط در `Top 50` مرحله Retrieval نباشد، آیا Reranker می‌تواند آن را پیدا کند؟ → پاسخ صحیح: **خیر، فقط کاندیدهای ورودی را مرتب می‌کند**.
  3. فیلتر `tenant_id` باید کجا اعمال شود؟ → پاسخ صحیح: **داخل Retrieval Query و لایه Authorization**.
- **سؤال یادآوری کاربر:** «retrival چیه یادم رفته» ← منتور مفهوم Retrieval، ارتباط آن با Embedding/pgvector/Cosine Distance/Top-K و تفاوتش با Reranking را مرور کرد.
- **سؤال باز مانده در انتهای چت:** فرض کن ۱۰۰ هزار سند داریم؛ چرا قبل از فرستادن اسناد به `Cross-Encoder`، ابتدا با `Bi-Encoder` و `pgvector` مثلاً ۵۰ سند را انتخاب می‌کنیم؟
- **پیاده‌سازی عملی:** هنوز انجام نشده است (بخش‌های `Bi-Encoder vs Cross-Encoder`، `Reranking Pipeline`، `Hybrid Search` و `Production Trade-offs` آموزش داده شدند؛ پیاده‌سازی [[Python]] و تست‌های [[pytest]] در انتظار است).
- **نکته وضعیت پیش‌نیاز:** طبق یادآوری منتور در چت اول، تست‌ها، [[Ruff]] و [[Pyright]] تمرین Session 33 نیز هنوز اجرای موفق نداشته‌اند.
- **Status:** `IN_PROGRESS` — بخش تئوری و Knowledge Check (۳/۳) انجام شده، اما پیاده‌سازی عملی `session-34-reranking` و تست‌های آن باقی مانده است.

## Key Takeaways

- Bi-Encoder سریع و مقیاس‌پذیر برای بازیابی اولیه (Initial Retrieval) است، اما Cross-Encoder با بررسی هم‌زمان Query و Document دقت رتبه‌بندی بالاتری برای Reranking تعداد محدودی کاندیدا فراهم می‌کند.
- Reranker فقط کاندیداهای ورودی را مرتب می‌کند و نمی‌تواند ضعف `Recall` مرحله اول را جبران کند.
- برای جست‌وجوهای حساس به کدها و کلیدواژه‌های دقیق (مثل `ISO-8583-051`)، ترکیب `Dense Search` و `BM25` با RRF (Hybrid Search) پیش از Reranking بسیار مؤثر است.
- فیلتر دسترسی (`tenant_id`) همیشه باید پیش از Reranking و در مرحله Retrieval اعمال شود.

## Review Questions

1. تفاوت معماری Bi-Encoder و Cross-Encoder چیست و چرا در Production هر دو را کنار هم به کار می‌بریم؟
2. چرا اگر سند مرتبط در `Top-50` مرحله Retrieval نباشد، حتی بهترین Cross-Encoder هم نمی‌تواند آن را برگرداند؟
3. در چه سناریوهایی Hybrid Search (ترکیب Dense + BM25 + RRF) بر جست‌وجوی صرفاً برداری برتری دارد؟
4. در صورت از دسترس خارج شدن سرویس Reranker در Production، سیستم چه رفتار `Fallback` ایمنی باید داشته باشد؟

## Related Notes

- [[MOC_Phase_4_Embeddings_RAG]]

- [[Session_30_embeddings_semantic_representation]]
- [[Session_31_vector_search_postgresql_pgvector]]
- [[Session_33_retrieval_sql_cosine_distance]]
- [[Session_35_rag_evaluation_with_ragas]]
