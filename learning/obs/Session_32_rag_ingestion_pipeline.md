---
title: "Session 32 — RAG Ingestion Pipeline"
session: 32
phase: "Phase 4 — Embeddings, Vector Search & RAG"
type: learning-session
status: practicing
aliases:
  - "Session 32"
  - "RAG Ingestion Pipeline"
moc: "[[MOC_Phase_4_Embeddings_RAG]]"
prev: "[[Session_31_vector_search_postgresql_pgvector]]"
next: "[[Session_33_retrieval_sql_cosine_distance]]"
tags:
  - ai-learning
  - session
  - rag
  - ingestion
  - pypdf
  - chunking
  - metadata
  - deduplication
  - pgvector
  - phase-4
---

# Session 32 — RAG Ingestion Pipeline

## Learning Objectives

- درک معماری ۷ مرحله‌ای [[RAG]] Ingestion Pipeline از سند خام تا پایگاه دانش قابل جست‌وجو
- استخراج متن از فایل‌های PDF (با [[RAG|pypdf]]) و TXT همراه با حفظ شماره صفحه برای ارجاع به منبع
- پاکسازی کنترل‌شده متن (Cleaning) با `unicodedata` و `re` بدون تخریب ساختار متن فارسی
- پیاده‌سازی [[Chunking]] با `Chunk Size` و `Chunk Overlap` و درک اثر آن‌ها بر دقت و هزینه
- طراحی [[RAG|Metadata]] برای ردیابی منبع، فیلترینگ، کنترل دسترسی و نسخه‌بندی اسناد
- پیاده‌سازی تشخیص فایل تکراری و Re-indexing امن با `SHA-256` و مدیریت وضعیت اسناد در Background Job

## Concepts

### 1. RAG Ingestion چیست؟

**Ingestion (ورود و آماده‌سازی داده)** فرایندی است که طی آن اسناد خام (PDF، TXT، DOCX) به داده‌های قابل جست‌وجوی معنایی تبدیل می‌شوند تا مدل زبانی بتواند به سؤالات اختصاصی (مثل قوانین بیمه) پاسخ دهد.

**مراحل ۷ گانه RAG Ingestion Pipeline:**
1. **Document:** فایل خام (PDF، TXT، DOCX)
2. **Parsing:** استخراج متن از فایل همراه با شماره صفحه
3. **Cleaning:** پاکسازی فاصله‌های اضافی، خطوط خالی متعدد و نرمال‌سازی Unicode
4. **[[Chunking]]:** تقسیم متن به قطعات کوچک با Overlap
5. **Metadata:** ثبت شناسه سند، نام فایل، شماره صفحه، ترتیب Chunk، دسته‌بندی، نسخه و `tenant_id`
6. **[[Embeddings|Embedding]]:** تبدیل هر قطعه به بردار
7. **Vector Storage:** ذخیره در [[PostgreSQL]] + [[pgvector]]

### 2. Parsing (استخراج متن)

با استفاده از pypdf می‌توان متن هر صفحه PDF را استخراج کرد و شماره صفحه (`page`) را نگه داشت تا در مرحله Retrieval منبع دقیق پاسخ به کاربر نشان داده شود.
> نکته Production: همه PDFها متنی نیستند؛ برای PDFهای اسکن‌شده (تصویر) به **OCR** نیاز است.

### 3. Cleaning (پاکسازی متن)

متن استخراج‌شده ممکن است فاصله‌های اضافی، خطوط خالی متعدد، شکست خطوط غیرضروری یا مشکلات Unicode داشته باشد. با `unicodedata.normalize("NFC", text)` و عبارات منظم می‌توان آن را پاکسازی کرد؛ اما برای متن فارسی و متون قانونی نباید از تبدیل‌های تهاجمی استفاده کرد که ساختار یا معنی متن را تغییر دهند.

### 4. Chunking، `Chunk Size` و `Chunk Overlap`

تبدیل کل یک PDF صدصفحه‌ای به یک بردار واحد باعث ترکیب موضوعات مختلف در یک نمایش برداری و افت دقت Retrieval می‌شود. بنابراین سند به قطعات کوچک‌تر (`Chunk`) تقسیم می‌شود و هر Chunk به‌صورت مستقل Embed می‌شود.

- **Chunk Size:** اندازه هر قطعه (معمولاً بر حسب Token، مثلاً `500 tokens`).
- **Chunk Overlap:** تکرار بخشی از انتهای Chunk قبلی در ابتدای Chunk بعدی (مثلاً `100 tokens`). اگر `Chunk Size = 500` و `Overlap = 100` باشد، هر Chunk جدید `400` توکن محتوای جدید اضافه می‌کند.
- **مزیت Overlap:** حفظ ارتباط معنایی جملاتی که در مرز دو Chunk قرار می‌گیرند.
- **هزینه Overlap بیش‌ازحد:** افزایش هزینه Embedding و ذخیره‌سازی و ایجاد نتایج تکراری در Retrieval.

### 5. Metadata و جدول ذخیره‌سازی

ساختار مفهومی جدول در [[PostgreSQL]] + [[pgvector]]:

| Column | Type | کاربرد |
| --- | --- | --- |
| `id` | `UUID` | شناسه Chunk |
| `document_id` | `UUID` | شناسه سند |
| `content` | `TEXT` | متن Chunk |
| `embedding` | `VECTOR` | بردار |
| `metadata` | `JSONB` | اطلاعات سند |
| `chunk_index` | `INTEGER` | ترتیب Chunk |

### 6. Re-indexing و Duplicate Detection با `SHA-256`

برای جلوگیری از پردازش و Embedding مجدد فایل‌های بدون تغییر (Incremental Ingestion)، از هش محتوای فایل (`SHA-256`) استفاده می‌کنیم:

| وضعیت | رفتار سیستم |
| --- | --- |
| فایل جدید | Ingest کامل |
| فایل قبلی با محتوای یکسان | Skip |
| فایل قبلی با محتوای جدید | Re-index |
| فایل حذف‌شده | حذف یا غیرفعالسازی Chunkها |

> نکته مهم: هنگام Re-index باید ابتدا نسخه جدید سند به‌طور کامل پردازش شود و پس از موفقیت، جایگزین نسخه قبلی گردد تا در صورت شکست Embedding، داده‌های معتبر قبلی از دست نروند.

### 7. معماری نهایی و پردازش پس‌زمینه

پردازش فایل‌های بزرگ باید در **Background Job** انجام شود تا درخواست HTTP کاربر منتظر تمام شدن Embedding نماند. هر سند باید چرخه وضعیت مشخص داشته باشد:
`PENDING → PROCESSING → COMPLETED / FAILED`
و عملیات Ingestion باید در برابر اجرای مجدد و شکست‌های میانی مقاوم (Idempotent / Resilient) باشد.

## Why It Matters

کیفیت جست‌وجو و پاسخ‌دهی در یک سیستم RAG مستقیماً به کیفیت Ingestion Pipeline وابسته است. بدون Parsing دقیق، Cleaning ایمن، Chunking با Overlap مناسب، Metadata کامل و مکانیزم Deduplication/Re-indexing، سیستم در Production دچار افت دقت، هزینه‌های اضافی Embedding و خطر از دست رفتن یا نشت داده‌ها می‌شود.

## Connection to Existing Knowledge

- مرحله Embedding و Vector Storage مستقیماً روی دانش [[Session_30_embeddings_semantic_representation]] و [[Session_31_vector_search_postgresql_pgvector]] ساخته شده است.
- الگوی پردازش مقاوم در برابر شکست‌های میانی و اجرای مجدد به مباحث [[Session_29_tool_calling_reliability]] ([[Idempotency]] و مدیریت خطا) و پردازش پس‌زمینه مرتبط است.

## Practical Examples

### استخراج متن PDF با `pypdf`

```python
from pypdf import PdfReader


def extract_pdf_text(path: str) -> list[dict]:
    reader = PdfReader(path)

    pages = []

    for page_number, page in enumerate(reader.pages, start=1):
        text = page.extract_text() or ""

        pages.append({
            "page": page_number,
            "text": text,
        })

    return pages
```

### پاکسازی متن (`clean_text`)

```python
import re
import unicodedata


def clean_text(text: str) -> str:
    text = unicodedata.normalize("NFC", text)

    text = re.sub(r"[ \t]+", " ", text)

    text = re.sub(r"\n{3,}", "\n\n", text)

    return text.strip()
```

### نمونه ساختار Chunk و Metadata

```python
chunk = {
    "id": "doc-100-chunk-001",
    "content": "شرایط بازنشستگی...",
    "metadata": {
        "document_id": "doc-100",
        "filename": "insurance-regulations.pdf",
        "page": 12,
        "chunk_index": 1,
        "category": "insurance",
        "version": 1,
    },
}
```

### محاسبه هش `SHA-256` برای تشخیص فایل تکراری

```python
import hashlib


def calculate_file_hash(content: bytes) -> str:
    return hashlib.sha256(content).hexdigest()
```

### اجرای تست‌های پکیج تمرین

```bash
cd docs/learning/exercises/session-32-rag-ingestion

uv sync
uv run pytest
```

## Production Considerations

- برای PDFهای اسکن‌شده باید مسیر OCR پیش‌بینی شود.
- تبدیل‌های Cleaning روی متن فارسی/قانونی باید محافظه‌کارانه باشد تا ساختار و معنی تغییر نکند.
- `tenant_id` باید در Metadata ذخیره و فیلتر دسترسی در Retrieval اجباری باشد.
- در Re-indexing ابتدا نسخه جدید را کامل بساز و پس از موفقیت جایگزین کن تا شکست میانی باعث حذف داده‌های معتبر نشود.
- Ingestion فایل‌های بزرگ را به Background Job منتقل کن و وضعیت سند را با `PENDING → PROCESSING → COMPLETED / FAILED` ردیابی کن.
- برای تست منطق Pipeline بدون هزینه API، ابتدا از Mock Embedding Provider استفاده کن.

## Common Mistakes

- تبدیل کل یک سند طولانی (مثل PDF صدصفحه‌ای) به یک Embedding واحد.
- انتخاب `Chunk Overlap` بیش‌ازحد بزرگ که هزینه Embedding/ذخیره‌سازی را بالا می‌برد و نتایج تکراری ایجاد می‌کند.
- Re-embed کردن فایل‌هایی که محتوای آن‌ها تغییر نکرده (عدم استفاده از Hash محتوا).
- حذف Chunkهای قدیمی قبل از اطمینان از موفقیت‌آمیز بودن پردازش و Embedding نسخه جدید سند.

## Exercises

ساخت پکیج مستقل در مسیر `docs/learning/exercises/session-32-rag-ingestion/` با ساختار:
- `src/rag_ingestion/`: `parser.py` (PDF و TXT)، `cleaner.py`، `chunker.py` (تقسیم متن و Overlap)، `metadata.py`، `embeddings.py` (قرارداد Embedding Provider)، `pipeline.py` (اجرای کل Pipeline) و `schema.sql` (ساختار [[PostgreSQL]] + [[pgvector]]).
- `tests/`: ۱۴ تست اتوماتیک در `test_parser.py`، `test_cleaner.py`، `test_chunker.py`، `test_metadata.py` و `test_pipeline.py`.

## My Answers and Review

- **آزمون Checkpoint (۴ سؤال) — امتیاز کاربر: `4 / 4` ✅**
  1. چرا یک PDF صدصفحه‌ای را به یک Embedding تبدیل نمی‌کنیم؟ → پاسخ صحیح: **برای افزایش دقت و ارتباط معنایی Retrieval**.
  2. اگر `Chunk Size = 500` و `Overlap = 100` باشد، هر Chunk جدید چند Token محتوای جدید اضافه می‌کند؟ → پاسخ صحیح: **400**.
  3. چرا Metadata شامل `document_id` و `page` است؟ → پاسخ صحیح: **برای ردیابی منبع و فیلتر کردن نتایج**.
  4. فایل مجدداً Upload شده ولی `SHA-256` آن تغییر نکرده است. چه می‌کنیم؟ → پاسخ صحیح: **Skip کردن پردازش غیرضروری**.
- **درخواست کاربر و اقدام منتور:** پس از پاسخ کامل به Checkpoint، کاربر درخواست کرد سشن و تست‌ها در GitHub ایجاد شوند. منتور پکیج `session-32-rag-ingestion`، `schema.sql` و ۱۴ تست را ایجاد کرد، اما صراحتاً تأکید کرد که اجرای واقعی تست‌ها در محیط محلی هنوز تأیید نشده و وضعیت را `COMPLETED` ثبت نمی‌کند.
- **Status:** `PRACTICING` — بخش تئوری (۴/۴) تأیید شده و پیاده‌سازی و تست‌ها آماده‌اند؛ اجرای محلی `uv run pytest` و بازبینی نهایی برای تکمیل جلسه باقی مانده است.

## Key Takeaways

- RAG Ingestion یک Pipeline هفت‌مرحله‌ای است: `Document → Parsing → Cleaning → Chunking → Metadata → Embedding → Vector Storage`.
- [[Chunking]] با اندازه مناسب و `Overlap` کنترل‌شده از گم شدن جزئیات و قطع شدن معنای جملات در مرز قطعات جلوگیری می‌کند.
- استفاده از `SHA-256` برای Duplicate Detection و جایگزینی امن در Re-indexing همراه با Background Job و چرخه وضعیت `PENDING → PROCESSING → COMPLETED / FAILED` برای محیط Production ضروری است.

## Review Questions

1. چرا حفظ شماره صفحه (`page`) در مرحله Parsing اهمیت دارد؟
2. اگر `Chunk Size = 500` و `Overlap = 100` باشد، چرا Overlap بیش‌ازحد (مثلاً `400`) مشکل‌ساز است؟
3. هنگام آپلود نسخه جدید یک سند، چرا نباید Chunkهای قبلی را پیش از اتمام موفقیت‌آمیز Embedding نسخه جدید حذف کنیم؟
4. چرا Ingestion فایل‌های بزرگ نباید به‌صورت هم‌زمان (Synchronous) داخل درخواست HTTP کاربر اجرا شود؟

## Related Notes

- [[MOC_Phase_4_Embeddings_RAG]]

- [[Session_30_embeddings_semantic_representation]]
- [[Session_31_vector_search_postgresql_pgvector]]
- [[Session_33_retrieval_sql_cosine_distance]]
