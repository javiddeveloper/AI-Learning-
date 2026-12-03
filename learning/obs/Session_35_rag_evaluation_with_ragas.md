---
title: "Session 35 — RAG Evaluation with RAGAS & Production Considerations"
session: 35
phase: "Phase 4 — Embeddings, Vector Search & RAG"
type: learning-session
status: in-progress
aliases:
  - "Session 35"
  - "RAG Evaluation with RAGAS & Production Considerations"
moc: "[[MOC_Phase_4_Embeddings_RAG]]"
prev: "[[Session_34_reranking_advanced_retrieval]]"
next: "[[Session_36_persian_enterprise_rag]]"
tags:
  - ai-learning
  - session
  - rag
  - evaluation
  - ragas
  - llm-as-a-judge
  - regression
  - recall
  - precision
  - faithfulness
  - production
  - phase-4
---

# Session 35 — RAG Evaluation with RAGAS & Production Considerations

## Learning Objectives

- درک چرایی و چگونگی ارزیابی سیستم [[RAG]] در Production با [[RAGAS]] و معیارهای `Context Precision`، `Context Recall`، `Faithfulness` و `Answer Relevancy`
- شناخت ۵ ملاحظه کلیدی Production در ارزیابی RAG: `Regression`، `Cost`، `Latency`، `Reproducibility` و `Threshold`
- تحلیل Trade-off بین معیارها (به‌ویژه چرایی حیاتی بودن `Context Recall` در دامنه‌هایی مانند بانکداری و خطر پاسخ وفادار اما ناقص)
- درک جایگاه [[RAGAS|RAG Evaluation]] در چرخه CI/CD (`Golden Dataset → Evaluation → Baseline Comparison → Threshold Check → Deploy / Reject`)

## Concepts

> نکته: متن این گفتگو از پرسش کاربر درباره بخش **Production Considerations** در Session 35 (ارزیابی RAG با [[RAGAS]]) آغاز می‌شود و بر تصمیم‌گیری مهندسی در محیط تولید تمرکز دارد.

### 1. `Regression` — جلوگیری از افت کیفیت

**Regression (پسرفت)** یعنی قابلیتی که قبلاً درست کار می‌کرده، پس از تغییر در Retrieval یا Reranker دچار افت شود.

مثال تغییر پس از اضافه کردن Reranker:
| معیار | نسخه قبلی | نسخه جدید | نتیجه |
| --- | --- | --- | --- |
| `Context Precision` | `0.70` | `0.92` | بهبود |
| `Context Recall` | `0.90` | `0.65` | افت جدی |
| `Faithfulness` | `0.85` | `0.88` | بهبود |

در این حالت Reranker اسناد نامرتبط را به رتبه‌های پایین‌تر رانده و `Precision` را بالا برده، اما چون Reranker صرفاً کاندیداها را **بازرتبه‌بندی (reorder)** می‌کند، افت `Context Recall` زمانی رخ می‌دهد که برش **Top-K cutoff** پس از Reranking برخی اسناد مهم را به زیر `K` هل دهد (و از Context نهایی خارج کند) یا مجموعه کاندیداهای ورودی از مرحله Retrieval تغییر کرده باشد.
- **راهکار Production:** پیش از انتشار نسخه جدید، یک `Golden Dataset` ثابت از سؤالات قبلی را روی هر دو نسخه اجرا و مقایسه می‌کنیم.

### 2. `Cost` — هزینه ارزیابی با `LLM-as-a-Judge`

برخی معیارها مانند `Faithfulness` (بررسی اینکه آیا ادعاهای پاسخ توسط Context پشتیبانی می‌شوند یا خیر) نیازمند فراخوانی [[LLM]] به‌عنوان Judge هستند.
- مثال فرضی: `1,000` سؤال × `\$0.002` = `\$2`. اما ارزیابی روزانه `100,000` سؤال = `\$200` در روز.
- **راهکار Production:** ارزیابی دائمی همه ترافیک کاربران لازم نیست؛ از Dataset نمونه استفاده کن، مدل ارزان‌تر را برای Judge بررسی کن و نتایج Evaluation را ذخیره کن.

### 3. `Latency` — زمان اجرای ارزیابی

اگر `1,000` درخواست Judge به‌صورت ترتیبی و هر کدام به‌طور متوسط `2` ثانیه طول بکشد، کل ارزیابی حدود `2,000` ثانیه (≈ ۳۳ دقیقه) زمان می‌برد. اجرای موازی زمان را کم می‌کند اما باید محدودیت `Rate Limit` و ظرفیت Provider را رعایت کرد.
- **راهکار Production:** `Batch Processing`، محدودکردن `Concurrency`، `Timeout`، `Retry` کنترل‌شده و اجرای Evaluation به‌صورت `Background Job`.

### 4. `Reproducibility` — قابلیت تکرارپذیری

اگر امروز امتیاز RAG روی ۱۰۰ سؤال `85` و فردا `78` شود، بدون ثبت نسخه‌ها نمی‌توان فهمید کیفیت سیستم افت کرده یا روش اندازه‌گیری تغییر کرده است (مثلاً تغییر مدل Judge، Prompt ارزیابی، نسخه Dataset، مدل تولید پاسخ یا تنظیمات Generation).
- **راهکار Production:** ثبت کامل متادیتا و نسخه‌های هر اجرای Evaluation (`dataset_version`، `rag_version`، `embedding_model`، `reranker_version`، `judge_model`، `prompt_version` و `metrics`).

### 5. `Threshold` و گیت انتشار در CI/CD

**Threshold** حداقل امتیاز قابل‌قبول برای انتشار نسخه جدید است. برای مثال اگر حداقل‌ها `Context Precision >= 0.80`، `Context Recall >= 0.85`، `Faithfulness >= 0.90` و `Answer Relevancy >= 0.85` باشد و نسخه جدید `Context Recall = 0.72` بگیرد، **حتی با قبولی در ۳ معیار دیگر، Release مردود می‌شود**.

```text
          Golden Dataset
                 |
                 v
          RAG Evaluation
                 |
                 v
          Calculate Metrics
                 |
                 v
          Compare with Baseline
                 |
                 v
          Check Thresholds
                 |
          +------+------+
          |             |
        PASS          FAIL
          |             |
          v             v
       Deploy         Reject
```

> نکته: Thresholdها باید بر اساس کاربرد، هزینه خطا و کیفیت Baseline تعیین شوند؛ اعداد مثال ثابت نیستند.

### 6. خطر پاسخ «وفادار اما ناقص» (Trade-off بین Precision، Faithfulness و Recall)

- **Precision بالا:** اطلاعات نامرتبط کمتری وارد Context می‌شود.
- **Recall پایین:** بخشی از اطلاعات ضروری اصلاً بازیابی نمی‌شود.
- **Faithfulness بالا:** مدل کمتر از Context خارج می‌شود، اما **تضمین نمی‌کند پاسخ کامل باشد**.

مثال بانکی: کاربر می‌پرسد «شرایط دریافت وام چیست؟». سیستم فقط ۳ مورد از ۵ شرط ضروری را پیدا می‌کند و مدل دقیقاً همان ۳ مورد را پاسخ می‌دهد. `Precision` و `Faithfulness` عالی هستند، اما پاسخ به دلیل افت `Recall` ناقص و برای محصول بانکی غیرقابل‌قبول است.
در این سناریو، **بهبود عددی برخی Metricها لزوماً به معنای بهبود محصول نیست**:
- `Recall` = معیار حیاتی (`Critical Metric`)
- `Precision` = معیار بهینه‌سازی کیفیت Context
- `Faithfulness` = معیار کنترل صحت پاسخ نسبت به Context

## Why It Matters

در سیستم‌های AI تولیدی (مثلاً RAG با ۱۰ هزار سؤال روزانه)، بدون Regression Testing، کنترل هزینه و زمان ارزیابی، نسخه‌بندی کامل (`Reproducibility`) و Thresholdهای متناسب با ریسک کسب‌وکار، هر تغییر در Retriever یا Reranker می‌تواند بی‌سروصدا کیفیت محصول را خراب کند.

## Connection to Existing Knowledge

- اجرای Dataset ثابت قبل از انتشار دقیقاً مشابه **Regression Testing** در توسعه Android است.
- کنترل `Concurrency`، `Timeout`، `Retry` و اجرای Evaluation به‌عنوان `Background Job` مستقیماً به مباحث [[Session_08_async_python_asyncio]] و قابلیت اعتماد در [[Session_26_llm_reliability_cost_latency]] متصل است.
- ثبت نسخه‌های `evaluation_run` مشابه Versioning در مهندسی نرم‌افزار و ثبت نسخه API و Dependencyها است.
- تفکیک نقش `Retriever` (حفظ Recall بالا) و `Reranker` (بهبود ترتیب و Precision) ادامه مستقیم [[Session_34_reranking_advanced_retrieval]] است.

## Practical Examples

### ثبت نسخه و متادیتا برای `Reproducibility`

```python
evaluation_run = {
    "dataset_version": "v1",
    "rag_version": "v2",
    "embedding_model": "embedding-v1",
    "reranker_version": "reranker-v2",
    "judge_model": "judge-v1",
    "prompt_version": "prompt-v3",
    "metrics": {
        "faithfulness": 0.91,
        "context_precision": 0.88,
    },
}
```

## Production Considerations

- پیش از هر انتشار، نتایج نسخه جدید را روی یک `Golden Dataset` ثابت با Baseline مقایسه کن.
- برای کنترل هزینه `LLM-as-a-Judge`، از نمونه‌برداری (Sampling)، مدل Judge ارزان‌تر و ذخیره نتایج ارزیابی استفاده کن.
- ارزیابی‌های بزرگ را به‌صورت `Background Job` با `Batch Processing`، محدودیت `Concurrency`، `Timeout` و `Retry` کنترل‌شده اجرا کن.
- تمام نسخه‌های دخیل در آزمایش (Dataset، RAG، Embedding، Reranker، Judge و Prompt) را ثبت کن تا نتایج قابل تکرار و مقایسه باشند.
- گیت‌های انتشار (`Thresholds`) را متناسب با ریسک محصول تنظیم کن؛ افت یک Critical Metric (مثل `Recall` در حوزه بانکی) باید مانع Deploy شود.

## Common Mistakes

- تصمیم‌گیری برای انتشار نسخه جدید صرفاً بر اساس بهتر شدن ۲ معیار از ۳ معیار، بدون توجه به افت معیار حیاتی (`Critical Metric`) مثل `Context Recall`.
- تصور اینکه `Faithfulness` بالا به معنای کامل و صحیح بودن پاسخ برای کاربر است.
- ارزیابی تمام ترافیک روزانه Production با `LLM-as-a-Judge` بدون کنترل هزینه و Latency.
- مقایسه نتایج دو اجرای Evaluation بدون ثبت و ثابت نگه‌داشتن نسخه Dataset، مدل Judge و Prompt.

## Exercises

- **تمرین تصمیم‌گیری Production (انجام‌شده در چت):** تحلیل سناریوی Reranker جدید با `Context Precision: 0.70 → 0.95`، `Context Recall: 0.90 → 0.60` و `Faithfulness: 0.80 → 0.92` در سیستم پاسخ‌گویی بانکی.
- **سؤال باز مانده:** اگر `Retriever` فقط ۵ سند اول را برگرداند و سند ششم حاوی شرط اصلی وام باشد، آیا `Reranker` می‌تواند آن شرط را نجات دهد؟ چرا؟
- **تمرین عملی (باقی‌مانده):** پیاده‌سازی و اجرای تست‌های ارزیابی [[RAG]] با RAGAS.

## My Answers and Review

1. **پاسخ اولیه کاربر (تصمیم انتشار با افت Recall از `0.90` به `0.60`):**
   - پاسخ کاربر: «من منتشر می‌کنم چون دو معیار دیگر تغییر کرده recall شاید خیلی نقش کلیدی نداشته باشه»
   - بازخورد منتور: **اصلاح مفهومی** — توضیح داد که بدون توجه به کاربرد سیستم نمی‌توان افت `Recall` را نادیده گرفت؛ `Faithfulness` بالا می‌تواند پاسخی کاملاً وفادار اما **ناقص** (مثلاً ۳ شرط از ۵ شرط وام) تولید کند.
2. **پاسخ اصلاح‌شده کاربر (پس از طرح ریسک محصول بانکی):**
   - پاسخ کاربر: «نه اصلا به درد نمیخوره اصل کار همون recall هست»
   - بازخورد منتور: **دقیقاً؛ تصمیم درستی است. ✅** تأکید بر اینکه در این سناریو `Recall` معیار حیاتی است و نسخه جدید باید فعلاً `Reject` شود.
3. **درخواست `/obs` و ثبت در GitHub:** کاربر خواست خروجی مستقیماً در مخزن Git باشد نه فایل دانلودی؛ منتور فایل `docs/learning/sessions/SESSION_35_RAG_EVALUATION_WITH_RAGAS.md` را در کامیت `4b640a79` ثبت کرد بدون آنکه `PROGRESS.md` یا `CURRENT_STATE.md` را تغییر دهد.
- **بخش‌های باز مانده:** پاسخ به سؤال آخر (سند ششم و ناتوانی Reranker در نجات آن) و پیاده‌سازی و تست عملی RAGAS.
- **Status:** `IN_PROGRESS` — مفاهیم Production Considerations و تصمیم‌گیری مبتنی بر ریسک محصول (اهمیت Recall) درک شد، اما پیاده‌سازی و تست RAGAS هنوز انجام نشده است.

## Key Takeaways

- بهبود عددی برخی معیارها (`Precision` و `Faithfulness`) لزوماً به معنای بهبود محصول نیست؛ افت `Context Recall` می‌تواند باعث پاسخ‌های وفادار اما ناقص شود.
- ارزیابی Production در [[RAG]] نیازمند ۵ ستون است: `Regression Testing` روی `Golden Dataset`، کنترل `Cost`، مدیریت `Latency` با پردازش موازی/پس‌زمینه، `Reproducibility` با نسخه‌بندی کامل، و `Threshold Gating` در CI/CD.
- در معماری RAG، `Retriever` مسئول حفظ `Recall` بالا و `Reranker` مسئول ارتقای `Precision` و ترتیب Context است.

## Review Questions

1. چرا ممکن است یک سیستم RAG هم‌زمان `Context Precision = 0.95` و `Faithfulness = 0.92` داشته باشد، اما برای پاسخ‌گویی بانکی غیرقابل‌انتشار باشد؟
2. اگر `Retriever` فقط ۵ سند اول را برگرداند و سند ششم حاوی شرط اصلی وام باشد، آیا `Reranker` می‌تواند آن شرط را نجات دهد؟ چرا؟
3. چه فیلدهایی باید در `evaluation_run` ثبت شوند تا نتایج ارزیابی قابل تکرار (`Reproducible`) باشند؟
4. برای کنترل هزینه و زمان اجرای `LLM-as-a-Judge` روی ترافیک بالا چه راهکارهایی وجود دارد؟

## Related Notes

- [[MOC_Phase_4_Embeddings_RAG]]

- [[Session_08_async_python_asyncio]]
- [[Session_26_llm_reliability_cost_latency]]
- [[Session_33_retrieval_sql_cosine_distance]]
- [[Session_34_reranking_advanced_retrieval]]
- [[Session_36_persian_enterprise_rag]]
