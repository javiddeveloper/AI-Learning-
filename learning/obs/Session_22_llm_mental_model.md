---
title: "Session 22 — LLM Mental Model"
session: 22
phase: "Phase 2 — LLM Engineering"
type: learning-session
status: completed
aliases:
  - "Session 22"
  - "LLM Mental Model"
moc: "[[MOC_Phase_2_LLM_Engineering]]"
prev: "[[Session_21_ai_ready_backend]]"
next: "[[Session_23_direct_llm_apis]]"
tags:
  - ai-learning
  - session
  - llm
  - tokenization
  - context-window
  - temperature
  - hallucination
  - phase-2
---

# Session 22 — LLM Mental Model

## Learning Objectives

- شروع Phase 2 (LLM Engineering) با ساخت یک Mental Model دقیق از نحوه کارکرد [[LLM]] پیش از فراخوانی API
- درک مفهوم [[Tokens|Token]] و [[Tokens|Tokenization]] و تأثیر آن بر [[Context Window]]، Cost و Latency
- شناخت [[Context Window]] و چرایی نیاز به Conversation Management ([[Context Window|Truncation]]، Summarization، [[RAG]] / Memory)
- شناخت نقش‌های پیام (`System`، `Developer`، `User`، `Assistant`)
- درک [[LLM|Temperature]] و تأثیر آن روی میزان تصادفی‌بودن خروجی
- شناخت [[Hallucination]]، علت وقوع آن و محدودیت‌های [[LLM]] به‌عنوان یک external dependency غیرقطعی

## Concepts

### 1. LLM دقیقاً چیست؟

`LLM` (Large Language Model) در سطح بنیادی نمی‌گوید «جواب درست سؤال چیست؟»، بلکه احتمال [[Tokens|Token]] بعدی را پیش‌بینی می‌کند (**Next-token prediction**):

```text
Text
 ↓
Tokenization
 ↓
Tokens
 ↓
Neural Network
 ↓
Next-token prediction
 ↓
Tokens
 ↓
Text
```

مثال فرضی و آموزشی (illustrative — اعداد زیر صرفاً نمایشی هستند و احتمال‌های اندازه‌گیری‌شده از یک مدل واقعی نیستند): برای ورودی `"The capital of France is"`، مدل احتمال‌هایی برای token بعدی تولید می‌کند:

```text
Paris      0.92
London     0.01
Berlin     0.01
...
```

### 2. Token و Tokenization

LLM مستقیماً با `String` (مثل [[Python]] یا [[Kotlin]]) کار نمی‌کند؛ متن ابتدا توسط Tokenizer به لیست توکن تبدیل می‌شود:

```text
String → Tokenizer → List<Token> → Model → List<Token> → Tokenizer / Decoder → String
```

- `"I love programming"` ممکن است تقریباً به `["I", " love", " programming"]` تبدیل شود.
- Token الزاماً یک کلمه نیست؛ مثلاً `"programming"` ممکن است به چند token شکسته شود یا یک token بخشی از چند کلمه باشد.
- **سه دلیل اهمیت Token:**
  1. **Context Window:** مدل تعداد محدودی token را می‌تواند در یک درخواست پردازش کند.
  2. **Cost:** در APIهای تجاری هزینه بر اساس تعداد tokenهای input/output محاسبه می‌شود.
  3. **Latency:** هرچه input و output بزرگ‌تر باشند، پردازش بیشتری لازم است.
- تمام این بخش‌ها token مصرف می‌کنند: `User message + System prompt + Conversation history + RAG context + Tool results`.

### 3. Context Window و Conversation Management

Context Window حداکثر مقدار context است که مدل می‌تواند در یک درخواست در نظر بگیرد:

```text
System prompt + User message + Conversation history + Retrieved documents + Tool results + Expected output
      ↓
Context Window
```

برای مثال اگر `Context Window = 100K tokens` باشد:

```text
System       2K
History     30K
RAG         50K
User         3K
Output      15K
----------------
Total      100K
```

در یک Chat App نمی‌توانیم بی‌نهایت تاریخچه (`Message 1 ... Message 500`) را همیشه ارسال کنیم؛ به همین دلیل به این راهکارها نیاز داریم:

```text
Conversation Management → Truncation → Summarization → RAG / Memory
```

### 4. ساختار پیام‌ها (`System` / `Developer` / `User` / `Assistant`)

یک اپلیکیشن LLM معمولاً فقط یک `String` ساده ندارد و از نقش‌های پیام استفاده می‌کند:

```text
System → Developer → User → Assistant
```

- **System:** قواعد سطح بالای رفتار مدل.
- **Developer:** دستورهای application/developer (مثل زبان پاسخ یا محدودیت افشای جزئیات داخلی).
- **User:** درخواست کاربر.
- **Assistant:** پیام‌های قبلی مدل یا خروجی فعلی.

### 5. Temperature

Temperature روی میزان تصادفی‌بودن و تنوع generation اثر می‌گذارد:

- **Temperature پایین:** `Predictable` و `Consistent` — مناسب برای استخراج اطلاعات (مثلاً `Invoice → JSON`).
- **Temperature بالاتر:** `More variation` و `Less deterministic` — ممکن است برای Creative writing مطلوب باشد.
- **نکته مهم:** `temperature` تضمین‌کننده deterministic بودن یا correctness نیست.

### 6. Hallucination و محدودیت‌های مدل

- **[[Hallucination]]:** تولید اطلاعات نادرست با ظاهر پاسخ معتبر (مدل می‌تواند fluent باشد ولی incorrect).
  - مثال: `User: Who wrote this book?` → `LLM: This book was written by John Smith.` در حالی که چنین نویسنده‌ای وجود ندارد.
- **علت اصلی:** هدف بنیادی مدل `Generate likely continuation` است، نه `Verify truth against reality`.
- **اصل کلیدی:**
  - `LLM ≠ Database`
  - `LLM ≠ Search Engine`
  - `LLM ≠ Source of Truth`
- **محدودیت‌های LLM:** Knowledge limitations، Context limitations، Reasoning limitations، Calculation limitations، Hallucination، Latency، Cost، Rate limits و Provider failures.

### 7. Mental Model کامل Session 22

```text
                 Application
                     │
                     ▼
              Prompt / Messages
                     │
                     ▼
                Tokenization
                     │
                     ▼
                Context Window
                     │
                     ▼
                    LLM
                     │
              Next-token generation
                     │
                     ▼
                  Tokens
                     │
                     ▼
                 Text / Output
                     │
              ┌──────┴──────┐
              ▼             ▼
          Validation      Grounding
                            │
                         RAG / Tools
```

## Why It Matters

در Production نباید LLM را مثل یک تابع قابل اعتماد دید؛ باید آن را مثل یک **unreliable external dependency** (شبیه External Payment API) در نظر گرفت که نیازمند Timeout، Retry، Output validation، Token limits، Cost control، Fallback، Observability و Evaluation است. ارسال مستقیم خروجی LLM به Business Decision خطرناک است و باید از مسیر `User → LLM → Validation → Grounding / RAG / Tools → Business Logic` عبور کند.

## Connection to Existing Knowledge

- در ذهنیت [[Android]] / [[Kotlin]]، چرخه Tokenization شبیه تبدیل `String → List<Token> → Model → List<Token> → String` است.
- در معماری Backend که در [[Session_21_ai_ready_backend]] ساختیم:
  - الگوی سنتی: `FastAPI → Service → External API → Response → Validation → Business Logic`
  - الگوی AI: `FastAPI → Chat Service → LLM Client (Protocol) → Provider Adapter → LLM Provider → LLM Response → Structured / Semantic Validation → Grounding / RAG / Tools → Business Logic`

## Practical Examples

### نمونه ساختار پیام‌ها

```text
System:
You are a helpful assistant.

Developer:
Answer in Persian.
Do not expose internal implementation details.

User:
What is FastAPI?

Assistant:
FastAPI is...
```

### مقایسه معماری خطرناک در برابر معماری Production

```text
# خطرناک:
User → LLM → Business Decision

# Production:
User → LLM → Validation → Grounding / RAG / Tools → Business Logic
```

## Production Considerations

- مدل را مثل یک سرویس بیرونی غیرقطعی مدیریت کن: `Timeout`، `Retry`، `Output validation`، `Token limits`، `Cost control`، `Fallback`، `Observability` و `Evaluation`.
- Failure Modeهایی که در جلسات بعدی عمیق‌تر باز می‌شوند: `timeout`، `rate limit`، `malformed output`، `provider error`، `empty response`، `context overflow` و `cost explosion`.

## Common Mistakes

- فرض کردن اینکه LLM پایگاه داده، موتور جست‌وجو یا Source of Truth است.
- اعتماد مستقیم به خروجی LLM و وارد کردن آن به Business Logic بدون Validation و Grounding.
- تصور اینکه پایین آوردن Temperature به‌تنهایی deterministic بودن یا صحت پاسخ را تضمین می‌کند.
- ارسال کل تاریخچه مکالمه بدون مدیریت Context Window.

## Exercises

تمرین مفهومی (بدون کدنویسی) — توضیح ۶ مورد زیر با زبان خودت:
1. Token چیست؟
2. Context Window چیست؟
3. چرا conversation history نمی‌تواند بی‌نهایت باشد؟
4. Temperature چه کاری انجام می‌دهد؟
5. [[Hallucination]] چیست؟
6. چرا نباید مستقیماً خروجی LLM را وارد Business Logic کنیم؟

## My Answers and Review

- در این گفتگو کاربر پس از دریافت درس، پرسید: «خیلی کلی توضیح دادی اینا رو در ادامه باز میکنی یا چیزی نمیگی دیگه؟»
- منتور تأیید کرد که Session 22 عمداً در سطح **Mental Model** بوده و در جلسات بعدی هر مبحث (از جمله BPE، مصرف توکن فارسی، `top_p` و `max_tokens`، Truncation/Summarization، Failure Modes و معماری Production) به صورت عملی و با پیاده‌سازی باز می‌شود.
- **Status (در زمان چت اولیه):** پاسخ تمرین ۶ سؤالی در این چت ثبت نشده است (جلسه در سطح Mental Model بررسی شده و پیش‌نیاز ورود به [[Session_23_direct_llm_apis]] بوده است).
- **Synced Status (`PROGRESS.md`):** `COMPLETED` (confidence `8/10`).

## Key Takeaways

- LLM یک پیش‌بینی‌کننده احتمال Token بعدی است، نه پایگاه داده یا منبع حقیقت.
- تمام اجزای درخواست (System، History، RAG، Tool results و Output) از ظرفیت Context Window مصرف می‌کنند و روی Cost و Latency اثر می‌گذارند.
- خروجی LLM باید همواره با [[Pydantic|Validation]] و Grounding ([[RAG]] / Tools) کنترل شود و LLM را باید مثل یک external dependency غیرقطعی مدیریت کرد.

## Review Questions

1. تفاوت کارکرد واقعی LLM (Next-token prediction) با یک Database یا Search Engine چیست؟
2. کدام اجزای یک درخواست chat از Context Window مصرف می‌کنند؟
3. چرا کاهش Temperature تضمین‌کننده نبودِ Hallucination نیست؟
4. چرا اتصال مستقیم خروجی LLM به Business Logic در Production خطرناک است؟

## Related Notes

- [[MOC_Phase_2_LLM_Engineering]]

- [[Session_21_ai_ready_backend]]
- [[Session_23_direct_llm_apis]]
- [[Session_24_streaming_conversation_state]]
