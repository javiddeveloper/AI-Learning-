---
title: "Session 36 — Persian & Enterprise RAG"
session: 36
phase: "Phase 4 — Embeddings, Vector Search & RAG"
type: learning-session
status: in-progress
aliases:
  - "Session 36"
  - "Persian & Enterprise RAG"
moc: "[[MOC_Phase_4_Embeddings_RAG]]"
prev: "[[Session_35_rag_evaluation_with_ragas]]"
next: "[[Session_37_workflow_vs_agent]]"
tags:
  - ai-learning
  - session
  - rag
  - persian-nlp
  - enterprise-rag
  - blue-green-migration
  - shadow-testing
  - cost-optimization
  - reranking
  - phase-4
---

# Session 36 — Persian & Enterprise RAG

## Learning Objectives

- پیاده‌سازی نرمال‌سازی استاندارد متن فارسی (`Persian Text Normalization`) با حفظ متن اصلی و مدیریت صحیح نیم‌فاصله (`U+200C`)
- درک ضرورت سازگاری و نسخه‌بندی Normalization بین Ingestion، Retrieval و Evaluation
- طراحی مهاجرت بدون توقف (`Blue-Green Index Migration` / `Versioned Embedding Migration`) همراه با مدیریت تغییرات حین Migration (`Change Log` + `Backfill`)
- تمایز بین `Offline Evaluation` روی `Golden Dataset` و `Shadow Testing` روی ترافیک واقعی، و انجام `Root Cause Analysis` هنگام افت `Recall`
- تصمیم‌گیری مهندسی در Trade-off بین کیفیت و هزینه (`Cost vs. Quality`) با تفکیک میانگین کل Queryها از Queryهای حساس کسب‌وکار
- تحلیل `Cost Breakdown` در [[RAG]] و راهکارهای کاهش هزینه [[Reranking]] بدون افت شدید `Recall`

## Concepts

### 1. سرفصل کلی Session 36

1. Persian Text Normalization *(پوشش‌داده‌شده در این گفتگو)*
2. Persian Tokenization و [[Chunking]] *(آینده)*
3. Retrieval برای اسناد فارسی *(آینده)*
4. مدیریت اسناد سازمانی و Metadata *(آینده)*
5. Multi-tenancy و کنترل دسترسی *(آینده)*
6. بهینه‌سازی کیفیت و هزینه Retrieval در محیط Production *(پوشش‌داده‌شده در بخش Migration و Cost)*

### 2. نرمال‌سازی متن فارسی (`Persian Text Normalization`)

در زبان فارسی یک کلمه می‌تواند در Unicode چند شکل نوشتاری متفاوت داشته باشد (مثل `کتاب` در برابر `كتاب` با کاف عربی، `یک` در برابر `يک` با ی عربی، یا `می رود` در برابر `می‌رود` با نیم‌فاصله `U+200C`). این تفاوت‌ها در سه مرحله اثر دارند:
- **هنگام Ingestion:** استانداردسازی اسناد قبل از Embedding
- **هنگام Retrieval:** استانداردسازی Query کاربر
- **هنگام Evaluation:** یکسان‌سازی ورودی‌ها برای مقایسه منصفانه

**قاعده مهم سازگاری:** Normalization باید در زمان Ingestion و Query **یکسان و با نسخه مشخص** اجرا شود. حذف یک‌طرفه نیم‌فاصله در زمان Query روی اسنادی که با نیم‌فاصله Embed شده‌اند، سازگاری Pipeline را از بین می‌برد. همچنین **متن اصلی سند باید حفظ شود** و نسخه Normalized برای Search و Embedding استفاده گردد.

### 3. `Versioned Embedding Migration` و `Blue-Green Index Migration`

هنگام تغییر الگوریتم Normalization (مثلاً از `v1` به `v2`) روی ۱۰ میلیون سند که Re-Embedding آن‌ها چند ساعت طول می‌کشد:
1. **`v1 — Active`:** بدون اختلال به سرویس‌دهی به کاربران ادامه می‌دهد.
2. **`v2 — Building`:** اسناد در پس‌زمینه دوباره Normalize، Chunk و Embed می‌شوند (هرگز اسناد `v1` و `v2` را بدون کنترل نسخه در یک فضای جست‌وجو مخلوط نمی‌کنیم).
3. **مدیریت تغییرات حین Migration:** چون در طول ساخت `v2` ممکن است اسناد جدید وارد یا اسناد قبلی ویرایش شوند، نباید به یک Snapshot اولیه بسنده کرد؛ باید تغییرات را در `Change Log` ثبت کرد و پس از `Backfill` اولیه، تغییرات جدید را روی `v2` اعمال کرد تا قبل از Cutover همگام باشد.
4. **ارزیابی و `Cutover`:** پس از تأیید معیارهایی مثل `Recall@K` و `Faithfulness`، مسیر جست‌وجو به `v2` منتقل می‌شود و در صورت بروز مشکل امکان `Rollback` به `v1` وجود دارد.

### 4. `Shadow Testing`، `Offline Evaluation` و `Root Cause Analysis`

اگر پس از Re-Embedding، معیار `Recall@10` در `v2` از `92%` به `78%` افت کند:
- **در Production:** روی `v1` می‌مانیم (ریسک فعال‌سازی `v2` بالاست).
- **`Offline Evaluation` روی `Golden Dataset`:** پیش از انتشار (یا هم‌زمان با آن)، مجموعه ثابت و برچسب‌گذاری‌شده‌ی سؤالات (`Golden Dataset`) را روی هر دو نسخه `v1` و `v2` اجرا می‌کنیم تا معیارهایی مانند `Recall@10` و `Faithfulness` را به‌صورت کنترل‌شده و تکرارپذیر مقایسه کنیم.
- **`Shadow Testing` (تست سایه):** ترافیک واقعی (live production traffic) به‌صورت غیرهمگام (asynchronously) به `v2` آینه‌سازی (mirror) می‌شود بدون اینکه پاسخ `v2` به کاربر برگردانده شود (کاربر همچنان فقط پاسخ `v1` را می‌بیند). این تکنیک برای مشاهده رفتار، خطاها، Latency و کیفیت `v2` روی کوئری‌های واقعی کاربران است و نباید با `Offline Evaluation` روی `Golden Dataset` یکی گرفته شود.
- **`Root Cause Analysis`:** بررسی می‌کنیم افت `Recall` ناشی از Normalization، Chunking، Embedding Model یا تنظیمات Retrieval بوده است.

### 5. `Cost vs. Quality Trade-off` بر اساس ارزش کسب‌وکار

- اگر `v2` فقط `3` واحد درصد `Recall@10` را بهتر کند (`92% → 95%`) اما هزینه را `3` برابر کند، به‌طور کلی فعال‌سازی آن توجیه ندارد.
- اما اگر همان بهبود `3%` در میانگین باعث شود **درخواست‌های حساس کسب‌وکار از `70%` موفقیت به `99%` برسند** (مشروط به اثبات روی Dataset معتبر و به اندازه کافی بزرگ)، تصمیم مهندسی درست این است: `v2` را فعال کن، هزینه‌ها را تفکیک و اندازه‌گیری کن، و در `v3` بدون قربانی کردن کیفیت Queryهای حساس، هزینه را بهینه کن.

### 6. `Cost Breakdown` در RAG و کاهش هزینه Reranking

پیش از هر بهینه‌سازی باید سهم دقیق هر مرحله از هزینه را اندازه‌گیری کرد:

| مرحله | موارد قابل بررسی |
| --- | --- |
| `Embedding` | تعداد درخواست‌ها، Token مصرفی، Cache |
| `Retrieval` | هزینه Query، Vector Index، Database |
| `Reranking` | تعداد Candidateها، هزینه مدل، Latency |
| `LLM Generation` | Input/Output Tokens، تعداد فراخوانی‌ها |

در سناریوی مثال (`$10.00` برای هر ۱۰۰۰ درخواست: Embedding `10%`، Retrieval `10%`، **Reranking `60%`**، Generation `20%`)، سه راهکار کاهش هزینه Reranking:
1. **`Reduce Candidate Count`:** کاهش ورودی Reranker مثلاً از `100` به `30` سند *(خطر: ممکن است سند مرتبط در ۷۰ سند حذف‌شده باشد؛ نیازمند آزمایش روی Golden Dataset)*.
2. **`Two-stage Retrieval`:** فیلتر اولیه ارزان‌تر و سپس ارسال تعداد محدودتری سند به Reranker.
3. **`Caching`:** کش کردن نتایج Reranking برای Queryهای تکراری.

## Why It Matters

در محیط‌های Enterprise و به‌خصوص داده‌های فارسی، چالش اصلی فقط راه‌اندازی اولیه [[RAG]] نیست؛ بلکه نگهداری سازگاری Pipeline، مهاجرت بدون Downtime روی میلیون‌ها سند، ارزیابی ایمن با `Shadow Testing` و کنترل هزینه‌های عملیاتی (به‌ویژه Reranking) متناسب با ارزش کسب‌وکار است.

## Connection to Existing Knowledge

- ادامه مستقیم [[Session_30_embeddings_semantic_representation]] (نرمال‌سازی اولیه متن فارسی)، [[Session_34_reranking_advanced_retrieval]] (Reranking و Candidate Count) و [[Session_35_rag_evaluation_with_ragas]] (Golden Dataset و اهمیت Recall).
- الگوی `Blue-Green Index Migration` و `Shadow Testing` به الگوهای استاندارد استقرار و سیستم‌های Production در مهندسی نرم‌افزار و سیستم‌های بانکی متصل است.

## Practical Examples

### پیاده‌سازی اولیه `normalize_persian` با `str.maketrans`

```python
import unicodedata


def normalize_persian(text: str) -> str:
    # Unicode normalization
    text = unicodedata.normalize("NFC", text)

    # Arabic characters -> Persian characters
    replacements = {
        "ي": "ی",
        "ك": "ک",
        "ى": "ی",
        "ـ": "",
    }

    text = text.translate(str.maketrans(replacements))

    # Normalize whitespace
    text = " ".join(text.split())

    return text


text = "كتاب  يک  ميرود"
result = normalize_persian(text)
print(result)  # کتاب یک میرود
```

> نکته ۱: تبدیل `"ي": "ی"` (`U+064A → U+06CC`) در `str.maketrans` حرف `ي` را در `"ميرود"` نیز به `ی` فارسی تبدیل می‌کند (`میرود`)؛ آنچه در این نسخه هنوز پیاده‌سازی نشده، درج نیم‌فاصله (`U+200C`) برای تبدیل `میرود` به `می‌رود` (و در صورت نیاز، نرمال‌سازی ارقام عربی/فارسی یا حذف اعراب) است. نیم‌فاصله‌های موجود در متن نیز در این پیاده‌سازی عمداً حفظ می‌شوند.
>
> نکته ۲ (محدودیت `" ".join(text.split())`): استفاده از `text.split()` تمام `\n`ها را به فاصله تبدیل می‌کند و مرزهای پاراگراف و تیترها را از بین می‌برد که با **Structure-aware Chunking** در تضاد است. در اسناد چندپاراگرافی بهتر است فاصله‌های افقی را با حفظ خط‌شکنی و پاراگراف‌ها نرمال‌سازی کرد:
> ```python
> import re
>
> # نرمال‌سازی فاصله‌ها و تب‌ها با حفظ مرز پاراگراف‌ها (\n\n)
> text = re.sub(r"[ \t]+", " ", text)
> text = re.sub(r"\n{3,}", "\n\n", text).strip()
> ```

### جریان پیشنهادی پردازش اسناد فارسی

```text
Original Document
       |
       v
Persian Normalizer
       |
       v
Normalized Text
       |
       v
Chunking
       |
       v
Embedding
       |
       v
Vector Database
```

## Production Considerations

- متن اصلی سند را برای ارجاع و نمایش حفظ کن و نسخه Normalized را با نسخه مشخص (`v1`, `v2`) برای Embedding و Search به کار ببر.
- نیم‌فاصله (`U+200C`) را بی‌دلیل حذف نکن و Normalization را روی Ingestion، Retrieval و Evaluation کاملاً یکسان اجرا کن.
- برای تغییر Normalization یا مدل Embedding روی میلیون‌ها سند، از `Blue-Green Index Migration` همراه با `Change Log` و `Backfill` استفاده کن تا داده جدید حین Migration جا نماند.
- پیش از کاهش هزینه، حتماً `Cost Breakdown` را اندازه‌گیری کن تا دقیقاً گلوگاه هزینه (مثلاً Reranking با ۶۰٪ سهم) را هدف بگیری.
- هرگونه کاهش `Candidate Count` در Reranking باید با `Golden Dataset` ارزیابی شود تا افت `Recall` کنترل شود.

## Common Mistakes

- حذف یا تغییر سیاست نیم‌فاصله فقط در مرحله Query بدون بازسازی Index اسناد.
- مخلوط کردن اسناد پردازش‌شده با `v1` و `v2` در یک فضای جست‌وجو بدون کنترل نسخه.
- اکتفا به یک Snapshot اولیه در Migration چندساعته و از دست دادن اسناد جدید/ویرایش‌شده حین Backfill.
- بهینه‌سازی کورکورانه بخش‌های کم‌هزینه (مثل کاهش ابعاد Embedding) در حالی که ۶۰٪ هزینه در مرحله `Reranking` است.
- تصمیم‌گیری صرفاً بر اساس میانگین کل `Recall` بدون بررسی توزیع خطا روی Queryهای حساس کسب‌وکار.

## Exercises

- **تمرین‌های تصمیم‌گیری معماری (۸ مرحله در چت):** از سازگاری نیم‌فاصله تا Blue-Green Migration، Shadow Testing، Cost vs. Quality Trade-off و تحلیل Cost Breakdown.
- **تمرین باز مانده (سطح پیشرفته):** وقتی Retriever تعداد `100` سند برمی‌گرداند و محدود کردن Reranker به `30` سند هزینه را `50%` کم می‌کند اما `Recall@10` را از `95%` به `87%` می‌رساند، چه راهکار مهندسی برای کاهش هزینه بدون افت شدید `Recall` پیشنهاد می‌دهی؟
- **تمرین برنامه‌ریزی‌شده:** تکمیل `normalize_persian` و نوشتن تست‌های [[pytest]] برای آن، سپس ادامه سرفصل‌های Session 36 (Chunking فارسی، Retrieval فارسی، Metadata و Multi-tenancy).

## My Answers and Review

کاربر در ۹ تعامل متوالی به سناریوهای Production پاسخ داد:
1. **حذف نیم‌فاصله در Search:**
   - پاسخ کاربر: «نه چون ممکنه با همون روش embed و ذخیره باشه و تغییرش تکی این مرحله خطرناکه»
   - بازخورد منتور: **درست متوجه شدی. ✅** تأکید بر سازگاری نسخه Normalization در Ingestion و Query.
2. **تغییر الگوریتم Normalization از `v1` به `v2`:**
   - پاسخ کاربر: «ج منطقی تره» (نگه داشتن `v1`، پردازش جداگانه `v2` و سوئیچ پس از تکمیل).
   - بازخورد منتور: **درست انتخاب کردی. ✅**
3. **Re-Embedding ده میلیون سند بدون توقف سرویس:**
   - پاسخ کاربر: «ب» (ادامه جست‌وجو روی `v1` و ساخت `v2` در پس‌زمینه).
   - بازخورد منتور: **درست است. ✅** (معرفی `Blue-Green Index Migration` + `Change Log`).
4. **افت `Recall@10` در `v2` از `92%` به `78%`:**
   - پاسخ کاربر: «ب منطقی تر هست ولی من اگر توی این سناریو قرار بگیرم ج رو تست میکنم»
   - بازخورد منتور: **تحلیل درستی است. ✅** ترکیب هر دو: ماندن روی `v1` در Production + `Shadow Testing` روی `v1` و `v2` برای مقایسه.
5. **بهبود `Recall@10` از `92%` به `95%` با `3` برابر هزینه:**
   - پاسخ کاربر: «نه چون تغییر محسوسی ایجاد نشده که بخوام ۳ برابر هزینه کنم»
   - بازخورد منتور: **دقیقاً. منطقی است. ✅**
6. **همان بهبود `3%` اگر Queryهای حساس کسب‌وکار از `70%` به `99%` برسند:**
   - پاسخ کاربر: «قطعا سوییچ میکنم و در v3 مشکل هزینه رو بهبود میدم»
   - بازخورد منتور: **تصمیم دقیق‌تری است. ✅** (بهینه‌سازی متناسب با ارزش کسب‌وکار، به شرط Dataset معتبر).
7. **اولین قدم برای کاهش هزینه `v2` در `v3`:**
   - پاسخ کاربر: «د» (بررسی هزینه هر مرحله با تفکیک Embedding، Retrieval و Reranking).
   - بازخورد منتور: **درست است. ✅**
8. **راهکار کاهش هزینه Reranking (۶۰٪ کل هزینه):**
   - پاسخ کاربر: «نمیدونم»
   - بازخورد منتور: آموزش ۳ راهکار (`Reduce Candidate Count`، `Two-stage Retrieval`، `Caching`).
9. **خطر ارسال فقط `30` سند از `100` سند به Reranker:**
   - پاسخ کاربر: «الف دیگه این چه سوالیه» (ممکن است سند مرتبط در ۷۰ سند حذف‌شده باشد).
   - بازخورد منتور: **درسته 😄** و طرح سؤال سطح بالاتر درباره کاهش هزینه بدون افت `Recall@10` از `95%` به `87%`.
- **بخش‌های باز مانده:** پاسخ به سؤال آخر (کاهش هزینه Reranking با حفظ Recall)، تکمیل و تست [[pytest]] برای `normalize_persian` و ادامه سرفصل‌های Session 36.
- **Status:** `IN_PROGRESS` — بخش Persian Text Normalization و تصمیم‌گیری‌های Production (Migration، Shadow Testing، Cost Breakdown) با درک مفهومی قوی پیش رفت؛ تکمیل کد/تست و بقیه سرفصل‌ها باقی مانده است.

## Key Takeaways

- در [[RAG]] فارسی، متن اصلی را حفظ کن، نیم‌فاصله را بی‌دلیل حذف نکن و Normalization را با نسخه یکسان در Ingestion، Retrieval و Evaluation اجرا کن.
- مهاجرت امن روی میلیون‌ها سند با `Blue-Green Index Migration` + `Change Log` + `Shadow Testing` و امکان `Rollback` انجام می‌شود.
- بهینه‌سازی هزینه در Production باید با `Cost Breakdown` واقعی شروع شود و بر اساس ارزش کسب‌وکار (نه فقط میانگین یک معیار) تصمیم‌گیری گردد.

## Review Questions

1. چرا در `Blue-Green Index Migration` برای ۱۰ میلیون سند، گرفتن یک Snapshot اولیه به‌تنهایی کافی نیست؟
2. تفاوت تصمیم عملیاتی (ماندن روی `v1`) با `Shadow Testing` هنگام افت `Recall` در `v2` چیست؟
3. اگر `Reranking` سهم ۶۰٪ از کل هزینه RAG را داشته باشد و کاهش Candidateها از `100` به `30` باعث افت `Recall@10` از `95%` به `87%` شود، چه راهکارهای مهندسی برای کاهش هزینه بدون افت شدید Recall می‌توان بررسی کرد؟
4. چرا قبل از تغییر ابعاد Embedding یا Chunking برای کاهش هزینه، باید `Cost Breakdown` هر مرحله را اندازه‌گیری کرد؟

## Related Notes

- [[MOC_Phase_4_Embeddings_RAG]]

- [[Session_30_embeddings_semantic_representation]]
- [[Session_34_reranking_advanced_retrieval]]
- [[Session_35_rag_evaluation_with_ragas]]
- [[AI_Engineer_Roadmap_Overview]]
