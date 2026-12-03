---
title: "Session 30 — Embeddings & Semantic Representation"
session: 30
phase: "Phase 4 — Embeddings, Vector Search & RAG"
type: learning-session
status: in-progress
aliases:
  - "Session 30"
  - "Embeddings & Semantic Representation"
moc: "[[MOC_Phase_4_Embeddings_RAG]]"
prev: "[[Session_29_tool_calling_reliability]]"
next: "[[Session_31_vector_search_postgresql_pgvector]]"
tags:
  - ai-learning
  - session
  - embeddings
  - semantic-search
  - cosine-similarity
  - chunking
  - metadata
  - multi-tenancy
  - persian-nlp
  - rag
  - phase-4
---

# Session 30 — Embeddings & Semantic Representation

## Learning Objectives

- درک مفهوم [[Embeddings]] (بردار بازنمایی معنایی) و چرایی نقش پایه‌ای آن در [[RAG]] و [[Retrieval|Semantic Search]]
- آشنایی با [[Embeddings|Dense Vector]] (بردار متراکم)، ابعاد بردار (Dimension) و محاسبه [[Cosine Similarity]] (شباهت کسینوسی) در [[Python]]
- شناخت جایگاه [[Embeddings]] در معماری [[RAG]] و معیارهای ارزیابی مدل Embedding (`Recall@K`، `Latency`، `Cost`)
- درک [[Chunking]] (تفاوت `Fixed-size Chunking` و `Semantic Chunking` و نقش `Overlap`) و رویکرد Baseline-first در Production
- طراحی [[RAG|Metadata]] و پیاده‌سازی کنترل دسترسی اجباری در Multi-tenant RAG
- پیاده‌سازی نرمال‌سازی هدفمند متن فارسی (`Persian Text Normalization`) با حفظ متن اصلی و تست آن

## Concepts

### 1. Embeddings چیست؟

Embedding (بردار بازنمایی معنایی) نمایش عددی یک متن است که توسط یک مدل یاد گرفته شده تا روابط معنایی بین متن‌ها تا حدی در این بردارها منعکس شود.

مثال در یک سیستم پشتیبانی:
- متن اول: «چطور رمز عبورم را عوض کنم؟»
- متن دوم: «روش تغییر پسورد حساب چیست؟» ← احتمالاً شباهت معنایی بالا
- متن سوم: «هوا فردا بارانی است؟» ← احتمالاً شباهت معنایی پایین

> نکته: مدل Embedding متن را مستقیماً به پاسخ تبدیل نمی‌کند؛ بلکه برداری تولید می‌کند که برای [[Retrieval|Semantic Search]] استفاده می‌شود. همچنین Embedding تضمین نمی‌کند که دو متن مشابه همیشه نزدیک تشخیص داده شوند؛ نتیجه به مدل و کیفیت بازنمایی آن وابسته است.

### 2. Dense Vector و ابعاد بردار (Dimension)

خروجی مدل Embedding معمولاً لیستی از اعداد اعشاری است (برای مثال بردار ۷۶۸ بُعدی یعنی هر بردار شامل ۷۶۸ عدد است):
- **Vector (بردار):** مجموعه‌ای مرتب از اعداد.
- **Dimension (بُعد):** تعداد اعداد داخل بردار.
- **Dense Vector (بردار متراکم):** برداری که معمولاً بیشتر مؤلفه‌هایش مقدار غیرصفر دارند.

هر عدد به‌تنهایی معنای قابل‌تفسیر مستقلی ندارد؛ مدل از ترکیب کل مؤلفه‌ها برای نمایش الگوهای معنایی استفاده می‌کند.

### 3. Cosine Similarity (شباهت کسینوسی)

[[Cosine Similarity]] زاویه (جهت) بین دو بردار را مقایسه می‌کند، نه طول آن‌ها را.

| مقدار | تفسیر هندسی |
| --- | --- |
| `1` | جهت دو بردار کاملاً یکسان (حتی با طول متفاوت، مثلاً `[1.0, 0.0]` و `[2.0, 0.0]`) |
| `0` | بردارها عمود بر هم (زاویه ۹۰ درجه، مثلاً `[1.0, 0.0]` و `[0.0, 1.0]`) |
| `-1` | جهت دو بردار کاملاً مخالف (مثلاً `[1.0, 0.0]` و `[-1.0, 0.0]`) |

> نکته مهم برای AI Engineering: این مقادیر تفسیر هندسی/ریاضی دارند. مقدار `0.82` به معنای «۸۲٪ شباهت معنایی» نیست، مقدار `0` الزاماً به معنای بی‌ارتباط بودن معنایی نیست، و مقدار منفی لزوماً به معنای «مفهوم متضاد» نیست؛ تفسیر امتیازها به مدل و داده‌ها وابسته است.

### 4. جایگاه Embeddings در معماری RAG

1. **اسناد و فایل‌ها:** PDF، متن، مستندات
2. **[[Chunking]]:** تقسیم اسناد به قطعات کوچک‌تر
3. **Embedding Model:** تبدیل هر قطعه به بردار
4. **Vector Database:** ذخیره بردار، متن و Metadata
5. **هنگام جست‌وجو:** پرسش کاربر نیز Embed شده و بردار آن با بردار اسناد مقایسه می‌شود؛ اسناد نزدیک‌تر برای ساخت پاسخ به [[LLM]] داده می‌شوند.

### 5. ارزیابی و انتخاب مدل Embedding

انتخاب مدل Embedding نباید صرفاً بر اساس تعداد ابعاد یا قیمت باشد؛ بلکه باید روی داده واقعی (مجموعه سؤال‌ها و اسناد فارسی) با سه معیار کاربردی ارزیابی شود:
- **Recall@K:** از اسناد مرتبط، چند مورد در بین `K` نتیجه اول پیدا شده‌اند؟
- **Latency:** تولید Embedding و بازیابی چقدر زمان می‌برد؟
- **Cost:** هزینه پردازش و نگهداری چقدر است؟

### 6. Chunking (تقسیم متن به قطعات کوچک‌تر)

اگر یک سند ۲۰ صفحه‌ای (مثل قوانین بیمه) را یکجا به یک بردار تبدیل کنیم، جزئیات یک قانون خاص در نمایش کلی سند گم می‌شود.
- **Chunk خیلی بزرگ:** اطلاعات نامرتبط وارد نتیجه می‌شود و جزئیات مهم گم می‌شوند.
- **Chunk خیلی کوچک:** ارتباط بین جمله‌ها و توضیحات وابسته از بین می‌رود.
- **اندازه مناسب:** معیار معمولاً تعداد **Token** است نه کاراکتر؛ همچنین از **Overlap (همپوشانی)** بین قطعات برای حفظ اطلاعات مرزی استفاده می‌شود.
- **تفاوت [[Chunking]] و [[Retrieval]]:** Chunking قطعات را می‌سازد و Retrieval مشخص می‌کند کدام قطعات به سؤال کاربر مرتبط‌ترند.

**مقایسه دو روش Chunking:**
1. **Fixed-size Chunking:** تقسیم بر اساس اندازه مشخص (مثلاً هر ۲۰۰ توکن). ساده، سریع و قابل پیش‌بینی؛ ضعف: ممکن است وسط جمله یا مفهوم تقسیم شود.
2. **Semantic Chunking:** تقسیم بر اساس تغییر موضوع یا مرزهای معنایی. مزیت: حفظ انسجام موضوعی؛ ضعف: پیاده‌سازی و ارزیابی پیچیده‌تر.

> رویکرد Production: با یک **Baseline** ساده و قابل‌اندازه‌گیری (Fixed-size یا مبتنی بر ساختار سند با Overlap محدود) شروع کن، مجموعه ارزیابی بساز و سپس روش‌های پیچیده‌تر را مقایسه کن.

### 7. طراحی Metadata و امنیت Multi-tenant RAG

Metadata (فراداده) اطلاعاتی است که کنار هر Chunk ذخیره می‌شود و چهار کاربرد کلیدی دارد:
- **Traceability:** مشخص کردن سند و شماره صفحه منبع پاسخ
- **Filtering:** محدود کردن جست‌وجو به دسته سند یا زبان مشخص
- **Access Control:** بازیابی فقط اسنادی که کاربر مجاز به دیدن آن‌هاست
- **Re-indexing:** شناسایی و به‌روزرسانی Chunkهای قدیمی با شناسه و نسخه سند

در **Multi-tenant RAG**، هر شرکت یک `Tenant` مستقل است. فیلتر `tenant_id` باید در سمت Backend و هنگام Retrieval اجباری اعمال شود (نه در Prompt مدل) و مقدار `tenant_id` از هویت احرازشده کاربر گرفته شود. در [[PostgreSQL]] می‌توان از **Row-Level Security (RLS)** نیز به‌عنوان لایه دفاعی اضافی استفاده کرد.

### 8. نرمال‌سازی متن فارسی (Persian Text Normalization)

تفاوت نویسه‌هایی مثل `ي` (عربی) و `ی` (فارسی) یا `ك` (عربی) و `ک` (فارسی) و فرم‌های Unicode می‌تواند روی پردازش اثر بگذارد.
اصل مهندسی: تبدیل‌های هدفمند و آزمایش‌شده انجام بده، **متن اصلی را حفظ کن**، نیم‌فاصله را بی‌دلیل حذف نکن، و اثر تغییرات را روی داده واقعی قبل و بعد از تغییر مقایسه کن.

## Why It Matters

Embeddings پایه و اساس بازیابی معنایی در RAG است. درک دقیق ماهیت هندسی [[Cosine Similarity]]، طراحی صحیح Chunking و Metadata، اعمال کنترل دسترسی در سطح Retrieval و نرمال‌سازی سازگار متن فارسی، تفاوت میان یک نمونه آزمایشی و یک سیستم RAG قابل‌اعتماد در Production است.

## Connection to Existing Knowledge

- در Android معمولاً برای یافتن کاربر یا رکورد از شناسه یا کلید مشخص و تطبیق دقیق استفاده می‌شود؛ اما در Semantic Search هدف پیدا کردن متن‌های نزدیک از نظر معناست، حتی اگر کلمات دقیقاً یکسان نباشند.
- پیاده‌سازی تابع `cosine_similarity` در [[Python]] مشابه نوشتن یک تابع مستقل در [[Kotlin]] است.
- استفاده از `assert` در تست‌های [[Python]] مشابه بررسی شرط با `assert` در تست‌های Kotlin است.

## Practical Examples

### پیاده‌سازی `cosine_similarity` در Python

```python
from math import sqrt


def cosine_similarity(
    a: list[float],
    b: list[float],
) -> float:
    if len(a) != len(b) or not a:
        raise ValueError("Vectors must have equal non-zero dimensions")

    dot_product = sum(x * y for x, y in zip(a, b))
    norm_a = sqrt(sum(x * x for x in a))
    norm_b = sqrt(sum(y * y for y in b))

    if norm_a == 0 or norm_b == 0:
        raise ValueError("Zero vectors are not supported")

    return dot_product / (norm_a * norm_b)


a = [1.0, 0.0]
b = [0.8, 0.2]
c = [0.0, 1.0]

print(cosine_similarity(a, b))  # ≈ 0.97
print(cosine_similarity(a, c))  # 0.0
```

### نمونه ساختار Chunk و Metadata

```python
chunk = {
    "text": "مدارک لازم برای دریافت وام شامل...",
    "document_id": "loan-guide-01",
    "page": 12,
    "chunk_index": 4,
    "source": "loan-guide.pdf",
    "language": "fa",
    "access_level": "internal",
}
```

### نمونه مفهومی فیلتر اجباری `tenant_id` در Retrieval

```python
async def retrieve_chunks(
    query_embedding: list[float],
    tenant_id: str,
):
    # مفهوم موردنظر؛ پیاده‌سازی واقعی به Vector Store وابسته است.
    return await vector_store.search(
        embedding=query_embedding,
        filters={"tenant_id": tenant_id},
    )
```

### پیاده‌سازی `normalize_persian` و تست‌های آن

```python
import unicodedata


def normalize_persian(text: str) -> str:
    text = unicodedata.normalize("NFC", text)

    replacements = {
        "ي": "ی",  # Arabic Yeh → Persian Yeh
        "ك": "ک",  # Arabic Kaf → Persian Kaf
    }

    for source, target in replacements.items():
        text = text.replace(source, target)

    return text


original = "كیفیت جستجو در زبان عربي"
normalized = normalize_persian(original)

print(original)    # كیفیت جستجو در زبان عربي
print(normalized)  # کیفیت جستجو در زبان عربی
```

```python
def test_normalize_arabic_yeh():
    assert normalize_persian("عربي") == "عربی"


def test_normalize_arabic_kaf():
    assert normalize_persian("كتاب") == "کتاب"


def test_preserve_half_space():
    text_with_zwnj = "می\u200cرود"  # شامل نیم‌فاصله واقعی (U+200C)
    normalized = normalize_persian(text_with_zwnj)
    assert normalized == "می\u200cرود"
    assert "\u200c" in normalized
```

## Production Considerations

| موضوع | نکته عملی |
| --- | --- |
| انتخاب مدل | ارزیابی با داده واقعی فارسی بر اساس `Recall@K`، `Latency` و `Cost` |
| تغییر مدل Embedding | ممکن است ابعاد یا فضای برداری تغییر کند؛ معمولاً نیاز به تولید مجدد بردار اسناد (Re-embedding) است |
| Chunking | شروع با Baseline قابل‌اندازه‌گیری (مثلاً برای ۱۰ هزار PDF فارسی: استخراج متن + شماره صفحه + تقسیم با Overlap محدود + ارزیابی) |
| امنیت و دسترسی | شباهت معنایی مجوز دسترسی نیست؛ فیلتر `tenant_id` از هویت احرازشده باید اجباری باشد + تست‌های امنیتی ایزوله‌سازی Tenant + امکان استفاده از RLS در [[PostgreSQL]] |
| نرمال‌سازی فارسی | حفظ متن اصلی، عدم حذف بی‌دلیل نیم‌فاصله و علائم نگارشی، اجرای سازگار روی اسناد و Queryها، و ارزیابی کیفیت Retrieval قبل و بعد از تغییر |

## Common Mistakes

- تفسیر امتیاز `0.82` در Cosine Similarity به‌عنوان «۸۲٪ شباهت معنایی» به جای معیار هندسی.
- انتخاب مدل Embedding صرفاً بر اساس تعداد ابعاد بیشتر یا ارزان‌تر بودن بدون ارزیابی واقعی.
- شروع پروژه با `Semantic Chunking` پیچیده بدون داشتن Baseline و مجموعه ارزیابی، یا تبدیل کل یک سند طولانی به یک Chunk واحد.
- تکیه کردن به دستور داخل Prompt برای جلوگیری از نمایش اسناد یک Tenant به Tenant دیگر به جای اعمال فیلتر اجباری در Retrieval.
- حذف کورکورانه تمام فاصله‌ها، علائم نگارشی و نیم‌فاصله‌ها در متن فارسی.

## Exercises

- **تمرین‌های Checkpoint (۱ تا ۹):** پاسخ به سؤالات مفهومی و عددی درباره Embedding، Cosine Similarity، ارزیابی مدل، Chunking، Metadata، امنیت Multi-tenant و Persian Text Normalization.
- **تمرین دهم (باز مانده):** در تست‌های `normalize_persian`، اگر تبدیل `ي` به `ی` حذف شود، کدام تست شکست می‌خورد؟ (`test_normalize_arabic_yeh`، `test_normalize_arabic_kaf`، یا `test_preserve_half_space`)
- **تمرین عملی (برنامه‌ریزی‌شده):** ساخت یک نمونه کوچک که در آن Chunk، Metadata و متن نرمال‌شده کنار هم مدیریت شوند.

## My Answers and Review

کاربر به ۹ سؤال/تمرین این جلسه پاسخ داد:
1. **سؤال ۱ (چرا Embedding سند «تغییر رمز عبور» را برای پرسش «تغییر پسورد» پیدا می‌کند؟):**
   - پاسخ کاربر: «گزینه اول؛ Embedding متن‌ها را به بردار تبدیل می‌کند و شباهت معنایی سنجیده می‌شود.»
   - بازخورد منتور: **درست است. ✅**
2. **سؤال ۳ (Cosine Similarity چه چیزی را مقایسه می‌کند؟):** *(توجه: کاربر پس از سؤال ۲ مستقیماً پاسخ سؤال ۳ را ارسال کرد)*
   - پاسخ کاربر: «گزینه اول؛ جهت دو بردار را مقایسه می‌کند.»
   - بازخورد منتور: **درسته! ✅**
3. **تمرین Python ۱ (`a = [1.0, 0.0]`, `b = [2.0, 0.0]`):**
   - پاسخ کاربر: «گزینه اول؛ 1.0»
   - بازخورد منتور: **درست است!** (توضیح محاسبه مرحله‌به‌مرحله: `2 / (1 × 2) = 1.0`).
4. **تمرین Python ۲ (`a = [1.0, 0.0]`, `b = [-1.0, 0.0]`):**
   - پاسخ کاربر: «گزینه دوم؛ -1»
   - بازخورد منتور: **درست است! ✅**
5. **تمرین Python ۳ (`a = [1.0, 0.0]`, `b = [0.0, 1.0]`):**
   - پاسخ کاربر: «0»
   - بازخورد منتور: **درست است! ✅**
6. **تمرین پنجم (انتخاب بین دو مدل Embedding):**
   - پاسخ کاربر: «هر دو مدل را با داده واقعی و معیارهای کیفیت، هزینه و تأخیر ارزیابی می‌کنم.»
   - بازخورد منتور: **درست است. ✅** (رویکرد تولیدمحور با `Recall@K`، `Latency` و `Cost`).
7. **تمرین ششم (Chunking سند شرایط/مدارک/بازپرداخت وام):**
   - پاسخ کاربر: «تقسیم به قطعه‌های معنادار و ارزیابی ارتباط هر قطعه با سؤال»
   - بازخورد منتور: **درست است. ✅** (با یادآوری تفکیک Chunking از Retrieval).
8. **تمرین هفتم (راهبرد Production برای ۱۰ هزار PDF فارسی):**
   - پاسخ کاربر: «شروع با baseline ساده و ارزیابی‌پذیر، سپس مقایسه روش‌ها»
   - بازخورد منتور: **درست است. ✅**
9. **تمرین هشتم (امنیت Multi-tenant RAG):**
   - پاسخ کاربر: «شناسه شرکت در Metadata و فیلتر دسترسی معتبر و اجباری در Retrieval»
   - بازخورد منتور: **درست است. ✅**
10. **تمرین نهم (Persian Text Normalization):**
    - پاسخ کاربر: «تبدیل‌های هدفمند و آزمایش‌شده، حفظ متن اصلی و ارزیابی با داده واقعی»
    - بازخورد منتور: **درست است. ✅**
- **بخش‌های باز مانده:** پاسخ به تمرین دهم (`test_normalize_arabic_yeh`) و اجرای تمرین عملی مدیریت Chunk، Metadata و متن نرمال‌شده.
- **Status:** `IN_PROGRESS` — مفاهیم اصلی و ۹ checkpoint با موفقیت گذرانده شده‌اند، اما منتور صراحتاً اعلام کرد تا بررسی پیاده‌سازی عملی، این Session را Completed در نظر نمی‌گیرد.

## Key Takeaways

- Embeddings متن را به بردارهای عددی متراکم تبدیل می‌کند تا شباهت معنایی قابل‌سنجش باشد، اما خود امتیاز Cosine Similarity یک معیار هندسی است نه درصد شباهت معنایی.
- در Production، انتخاب مدل Embedding و راهبرد Chunking باید مبتنی بر Baseline ساده و ارزیابی با داده واقعی (`Recall@K`، `Latency`، `Cost`) باشد.
- شباهت معنایی هرگز جایگزین کنترل دسترسی نیست؛ در Multi-tenant RAG فیلتر `tenant_id` باید در لایه Retrieval و از هویت احرازشده کاربر اعمال شود.
- در نرمال‌سازی متن فارسی، متن اصلی را حفظ کن، تبدیل‌های هدفمند و سازگار انجام بده و نیم‌فاصله را بی‌دلیل حذف نکن.

## Review Questions

1. اگر دو بردار طول متفاوت اما جهت یکسان داشته باشند (مثل `[1.0, 0.0]` و `[2.0, 0.0]`)، Cosine Similarity آن‌ها چقدر است و چرا؟
2. چرا عدد `0.82` در Cosine Similarity به معنای «۸۲٪ شباهت معنایی» نیست؟
3. چرا در شروع یک پروژه RAG با ۱۰ هزار PDF، شروع با Baseline ساده بهتر از پیاده‌سازی فوری `Semantic Chunking` است؟
4. چرا برای جداسازی اسناد شرکت‌ها در Multi-tenant RAG نمی‌توان به دستور داخل Prompt تکیه کرد؟
5. در تست‌های `normalize_persian`، اگر تبدیل `ي` به `ی` حذف شود، کدام تست شکست می‌خورد؟

## Related Notes

- [[MOC_Phase_4_Embeddings_RAG]]

- [[Session_29_tool_calling_reliability]]
- [[Session_31_vector_search_postgresql_pgvector]]
- [[Session_32_rag_ingestion_pipeline]]
- [[Session_36_persian_enterprise_rag]]
