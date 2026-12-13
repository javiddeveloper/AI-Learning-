---
title: "Session 41 — Memory & Human-in-the-Loop"
session: 41
phase: "Phase 5 — AI Workflows & Agents"
type: learning-session
status: in-progress
aliases:
  - "Session 41"
  - "Memory & Human-in-the-Loop"
moc: "[[MOC_Phase_5_Workflows_Agents]]"
prev: "[[Session_40_tool_using_agents]]"
tags:
  - ai-learning
  - session
  - memory
  - short-term-state
  - long-term-memory
  - human-in-the-loop
  - human-approval
  - idempotency
  - optimistic-locking
  - phase-5
---

# Session 41 — Memory & Human-in-the-Loop

## Learning Objectives

- تشخیص تفاوت **Short-term State** و **Long-term Memory**
- شناخت نقش Memory در نگهداری اطلاعات مفید بین تعاملات
- درک مفهوم **Human-in-the-Loop** برای عملیات حساس Agent
- فهمیدن اینکه Approval باید به عملیات مشخص و داده‌های تأییدشده متصل باشد
- آشنایی با ریسک Retry در عملیات دارای Side Effect و نقش **Idempotency**
- آشنایی با **TOCTOU** و **Optimistic Concurrency Control** در سناریوهای تغییر داده

## Concepts

### 1. Short-term State

**Short-term State** داده‌ای است که برای ادامه یک جریان یا مکالمه جاری لازم است.

مثال در یک Agent بانکی:

```python
conversation_state = {
    "conversation_id": "conv_123",
    "transaction_id": "txn_456",
    "current_step": "review_transaction",
    "user_confirmed": False,
}
```

این داده‌ها برای ادامه اجرای همان جریان کاربرد دارند. لازم نیست هر مقدار موقتی برای همیشه نگهداری شود.

در LangGraph، State می‌تواند در طول اجرای Graph بین Nodeها منتقل شود و با Checkpointing امکان بازیابی وضعیت اجرا فراهم شود. جزئیات پیاده‌سازی Checkpointer در این Session هنوز بررسی نشده است.

### 2. Long-term Memory

**Long-term Memory** اطلاعات معناداری است که ممکن است در تعاملات بعدی هم مفید باشد؛ مانند ترجیح پایدار کاربر برای زبان گزارش‌ها.

مثال مطرح‌شده در گفتگو:

کاربر در یک مکالمه می‌گوید تمام گزارش‌های مالی به فارسی باشند. اگر چند روز بعد مکالمه جدیدی شروع شود، این ترجیح باید در Long-term Memory نگهداری شود، نه صرفاً در State موقت مکالمه قبلی.

```python
user_memory = {
    "user_id": "user_123",
    "preferences": {
        "report_language": "fa"
    }
}
```

**پاسخ کاربر:** گزینه B — Long-term Memory.

**Review:** درست. نکته Production این است که Long-term Memory به معنی ذخیره تمام تاریخچه مکالمات نیست. بهتر است فقط اطلاعات معنادار، موردنیاز و دارای مجوز، با ساختار مشخص ذخیره شوند.

### 3. Memory با Durable State یکی نیست

در بحث عملیات مالی، واژه Memory نباید باعث شود اطلاعات حیاتی عملیات را صرفاً در حافظه Agent یا Conversation نگهداری کنیم.

برای مثال، وضعیت Approval و عملیات Refund باید در یک منبع پایدار و قابل اتکا مانند Database ذخیره شود تا بعد از Restart یا Crash از بین نرود.

نمونه مفهومی:

```python
refund_operation = {
    "refund_id": "ref_123",
    "transaction_id": "txn_456",
    "status": "APPROVED",
    "approved_by": "operator_12",
    "retry_count": 0,
}
```

این رکورد، وضعیت یک عملیات مالی است؛ نه ترجیح کاربر و نه صرفاً Memory مکالمه.

### 4. Human-in-the-Loop

**Human-in-the-Loop (HITL)** یعنی در بخشی از جریان Agent، انجام یا ادامه یک تصمیم حساس به بررسی یا تأیید انسان وابسته باشد.

مثال:

- کاربر از Agent می‌خواهد یک تراکنش را Refund کند.
- Agent تشخیص می‌دهد این عملیات طبق Policy به تأیید اپراتور نیاز دارد.
- درخواست تأیید به اپراتور ارسال می‌شود.
- اجرای عملیات تا دریافت Approval معتبر متوقف می‌ماند.

**پاسخ کاربر به سناریوی Refund:** گزینه ۲ — Agent باید از انسان تأیید بگیرد و تا دریافت تأیید متوقف بماند.

**Review:** پاسخ درست است. صرف درخواست کاربر یا تصمیم مدل مجوز اجرای یک عملیات حساس نیست. الزام Approval باید توسط Application و Policy enforce شود؛ نه اینکه فقط به رعایت دستور توسط مدل وابسته باشد.

### 5. Retry و Idempotency در عملیات مالی

پاسخ اولیه کاربر برای سناریوی قطع سرویس این بود که جزئیات تراکنش و تأیید در Memory ذخیره شود و در صورت Retryable بودن خطا، درخواست تا سه بار تکرار شود.

این پاسخ دو نکته مهم دارد:

1. وضعیت تأیید باید در Storage پایدار ذخیره شود؛ نه فقط در Memory موقت Agent.
2. Retry محدود به‌تنهایی جلوی اجرای تکراری عملیات را نمی‌گیرد.

سناریوی خطرناک:

1. Agent درخواست Refund را به Provider ارسال می‌کند.
2. Provider Refund را با موفقیت انجام می‌دهد.
3. پاسخ Provider به‌علت Network Failure به Agent نمی‌رسد.
4. Agent تصور می‌کند عملیات ناموفق بوده و درخواست را دوباره ارسال می‌کند.

برای جلوگیری از ایجاد چند Refund برای یک عملیات منطقی، از **Idempotency Key** ثابت استفاده می‌شود.

```python
idempotency_key = f"refund:{refund_id}"
```

در تمام Retryهای همان Refund باید همان Key استفاده شود. پشتیبانی و semantics این Key باید در Payment Provider یا لایه اجرای عملیات تضمین شود.

Retry نیز باید فقط برای خطاهای موقت و با سقف مشخص، Backoff و Deadline انجام شود. خطاهای دائمی نباید بی‌دلیل تکرار شوند.

### 6. Approval باید به عملیات دقیق متصل باشد

**Approval Binding** یعنی تأیید انسان برای مشخصات دقیق یک عملیات صادر شود؛ نه برای یک درخواست کلی و قابل‌تغییر.

مثال:

```python
approval = {
    "transaction_id": "txn_456",
    "action": "REFUND",
    "amount": 100,
    "currency": "USD",
    "approved_by": "operator_12",
}
```

اگر مشخصات عملیاتی که قرار است اجرا شود با اطلاعاتی که اپراتور تأیید کرده متفاوت باشد، نباید Approval قبلی را به‌صورت خودکار معتبر فرض کرد.

### 7. TOCTOU

**TOCTOU (Time-of-Check to Time-of-Use)** به فاصله زمانی بین بررسی یک وضعیت و استفاده از آن اشاره دارد. در این فاصله ممکن است وضعیت تغییر کند.

سناریوی آموزشی گفتگو:

- اپراتور Refund مبلغ ۱۰۰ دلار را تأیید می‌کند.
- قبل از اجرای عملیات، داده‌ای که مبنای اجرای Refund است تغییر می‌کند.
- Agent هنوز Approval مربوط به مشخصات قبلی را در اختیار دارد.

نکته‌ای که در گفتگو روشن شد: مبلغ ثبت‌شده یک تراکنش تسویه‌شده معمولاً نباید خودسرانه تغییر کند. این سناریو یک مثال مفهومی از تغییر داده بین Check و Use بود. در سیستم واقعی، تغییر وضعیت Refund-eligible، ثبت Refund جزئی یا هم‌زمان، تغییر مانده قابل‌استرداد یا تغییر مجوز می‌تواند باعث شود شرایط اجرای عملیات نسبت به زمان Approval متفاوت شده باشد.

بنابراین Approval باید به مشخصات دقیق عملیات متصل باشد و مرجع اجرای عملیات باید اعتبار آن را دوباره بررسی کند.

### 8. Version و Optimistic Concurrency Control

**Version** یک فیلد عددی در رکورد است که با هر تغییر مرتبط افزایش پیدا می‌کند. از آن می‌توان برای تشخیص تغییر رکورد از زمان خواندن استفاده کرد.

مثال:

| transaction_id | amount | version |
|---|---:|---:|
| txn_456 | 100 | 1 |

بعد از یک تغییر معتبر:

| transaction_id | amount | version |
|---|---:|---:|
| txn_456 | 150 | 2 |

اگر Approval با Version برابر ۱ ثبت شده باشد، اجرای عملیات می‌تواند شرط کند که رکورد هنوز همان Version را دارد.

نمونه آموزشی SQL:

```sql
UPDATE transactions
SET status = 'REFUNDED',
    version = version + 1
WHERE transaction_id = 'txn_456'
  AND version = 1
  AND amount = 100;
```

اگر Version یا Amount دیگر با مقدار مورد انتظار تطابق نداشته باشد، هیچ ردیفی Update نمی‌شود. Application باید این نتیجه را تشخیص دهد و عملیات را متوقف کند.

این الگو نمونه‌ای از **Optimistic Concurrency Control** است: فرض می‌کنیم تعارض هم‌زمان همیشه رخ نمی‌دهد، اما هنگام نوشتن، تغییر نکردن داده را بررسی می‌کنیم.

این SQL فقط یک مثال آموزشی از Conditional Update است؛ اجرای Refund در یک Provider خارجی به طراحی جداگانه برای Idempotency، ثبت وضعیت عملیات و مدیریت نتیجه نامشخص نیاز دارد. یک Database Update به‌تنهایی نمی‌تواند تراکنش محلی و عملیات خارجی را اتمیک کند.

**وضعیت فهم در گفتگو:** مفهوم Version توضیح داده شد، اما کاربر هنوز به سؤال محل enforce کردن این کنترل پاسخ نداده است.

## Why It Matters

Memory به Agent کمک می‌کند اطلاعات مرتبط را در زمان مناسب در اختیار داشته باشد؛ اما در سیستم‌های مالی، نگهداری State و اجرای عملیات حساس نیازمند مرزهای قابل اتکاتری است.

در یک Agent بانکی:

- ترجیح زبان گزارش می‌تواند Long-term Memory باشد.
- وضعیت مرحله فعلی مکالمه می‌تواند Short-term State باشد.
- وضعیت Approval و Refund باید در Storage پایدار ثبت شود.
- Authorization و Approval باید در مرز Application enforce شوند.
- Retry عملیات مالی باید با Idempotency همراه باشد.
- مشخصات تأییدشده باید هنگام اجرای عملیات همچنان معتبر باشند.

## Connection to Existing Knowledge

- **LangGraph State:** داده‌ای که بین Nodeها در یک اجرای Graph منتقل می‌شود، به Short-term State نزدیک است.
- **LangGraph Checkpointing:** برای ذخیره و بازیابی وضعیت اجرای Graph کاربرد دارد؛ اما جایگزین Database دامنه برای ثبت وضعیت مالی نیست.
- **Kotlin Data Class:** می‌توان Approval و Refund Operation را با مدل‌های typed نمایش داد؛ ولی اعتبار و دوام آن‌ها به Storage و قواعد Backend وابسته است.
- **Kotlin Coroutines:** Retry و توقف/ادامه یک جریان async از نظر کنترل اجرای کار به Coroutineها نزدیک است؛ اما دوام بعد از Process Restart با نگهداری پایدار State حل می‌شود.
- **SQL / Database:** شرط Version در UPDATE یک نمونه از کنترل هم‌زمانی در لایه Persistence است.
- **Payment Systems:** Idempotency برای جلوگیری از تکرار اثر یک درخواست مالی در شرایط Retry و Network Failure اهمیت دارد.

## Practical Examples

### مثال ۱ — تفکیک اطلاعات کاربر از وضعیت عملیات

```python
user_memory = {
    "user_id": "user_123",
    "preferences": {
        "report_language": "fa"
    }
}

refund_state = {
    "refund_id": "ref_123",
    "transaction_id": "txn_456",
    "status": "WAITING_FOR_APPROVAL",
    "approved_by": None,
}
```

اولی ترجیح پایدار کاربر است؛ دومی وضعیت یک عملیات مشخص است و باید در Storage مناسب و پایدار نگهداری شود.

### مثال ۲ — Retry با Idempotency Key ثابت

```python
async def execute_refund(refund_id: str, amount: int) -> None:
    key = f"refund:{refund_id}"

    # Every retry for this logical refund must reuse the same key.
    await payment_provider.refund(
        amount=amount,
        idempotency_key=key,
    )
```

این فقط یک مثال مفهومی است؛ قرارداد واقعی Provider، ذخیره نتیجه، طبقه‌بندی خطاها و سیاست Retry باید در Adapter و Application پیاده‌سازی و تست شوند.

### مثال ۳ — بررسی Version هنگام Update

```sql
UPDATE transactions
SET status = 'REFUNDED',
    version = version + 1
WHERE transaction_id = :transaction_id
  AND version = :approved_version;
```

Application باید تعداد ردیف‌های تغییرکرده را بررسی کند. اگر صفر باشد، رکورد از زمان Approval تغییر کرده یا شرط دیگری برقرار نیست؛ در نتیجه نباید عملیات را موفق اعلام کرد.

## Production Considerations

| موضوع | ملاحظه |
|---|---|
| Memory Scope | فقط اطلاعات موردنیاز و مجاز را نگهداری کن؛ کل مکالمات را بی‌هدف به Long-term Memory تبدیل نکن. |
| User Isolation | Memory باید با شناسه کاربر/مستأجر صحیح محدود شود؛ داده یک کاربر نباید به دیگری نشت کند. |
| Durable State | Approval و وضعیت عملیات مالی باید در Storage پایدار ثبت شوند. |
| Human Approval | Policy و Application باید قبل از اجرای Tool حساس، Approval معتبر را enforce کنند. |
| Approval Binding | Approval به Action و پارامترهای دقیق عملیات متصل باشد. |
| Authorization | Approval جایگزین Authorization نیست؛ مجوز کاربر و اپراتور نیز باید بررسی شود. |
| Idempotency | تمام Retryهای یک عملیات منطقی باید Idempotency Key ثابت داشته باشند. |
| Retry | فقط خطاهای Retryable، با سقف، Backoff و Deadline مشخص تکرار شوند. |
| Concurrency | Version یا Conditional Update می‌تواند تغییر هم‌زمان رکورد را تشخیص دهد. |
| External Side Effects | Database و Provider خارجی یک تراکنش اتمیک مشترک ندارند؛ نتیجه نامشخص، Reconciliation و ثبت وضعیت عملیات باید طراحی شوند. |
| Observability | Approval، تصمیم Policy، Retry، Idempotency Key و نتیجه Tool باید با شناسه‌های قابل ردیابی ثبت شوند؛ اطلاعات حساس نباید در Log افشا شوند. |

## Common Mistakes

- یکی دانستن Short-term State با Long-term Memory.
- ذخیره تمام مکالمات در Long-term Memory بدون هدف و Policy مشخص.
- نگهداری Approval مالی فقط در حافظه موقت Agent.
- فرض اینکه درخواست کاربر به‌تنهایی مجوز اجرای Refund است.
- فرض اینکه سه بار Retry از اجرای تکراری عملیات جلوگیری می‌کند.
- ساختن Idempotency Key جدید برای هر Retry یک عملیات واحد.
- اعتماد به Approval قدیمی بدون بررسی مشخصات عملیات.
- تصور اینکه Version به‌تنهایی عملیات خارجی را اتمیک می‌کند.
- فرض اینکه مبلغ اصلی هر تراکنش بانکی در سیستم واقعی آزادانه تغییر می‌کند؛ باید بین مبلغ ثبت‌شده تراکنش و مبلغ/وضعیت قابل‌استرداد تمایز گذاشت.
- قرار دادن کنترل Authorization و Approval فقط در Prompt یا منطق تصمیم‌گیری مدل.

## Exercises

### تمرین ۱ — Short-term State در برابر Long-term Memory

ترجیح پایدار زبان گزارش و مرحله فعلی یک مکالمه را از نظر محل نگهداری تفکیک کن.

**وضعیت:** پاسخ مفهومی داده و Review شده است.

### تمرین ۲ — Human Approval

برای درخواست Refund، مشخص کن Agent قبل از اجرای Tool چه کاری باید انجام دهد.

**وضعیت:** پاسخ کاربر درست بود؛ باید Approval انسانی دریافت شود و تا آن زمان عملیات اجرا نشود.

### تمرین ۳ — Retry و Idempotency

برای سناریویی که Provider عملیات Refund را انجام داده ولی پاسخ به Agent نرسیده است، توضیح بده چطور Retry بدون ایجاد Refund تکراری انجام می‌شود.

**وضعیت:** کاربر Retry محدود تا سه بار را پیشنهاد کرد. نیاز به تکمیل درک تفاوت Retry و Idempotency و طراحی Key ثابت وجود دارد.

### تمرین ۴ — Approval Binding و تغییر داده

توضیح بده چرا Approval باید به Action و پارامترهای دقیق عملیات متصل باشد و در صورت تغییر داده چه رفتاری لازم است.

**وضعیت:** مفهوم با مثال توضیح داده شد؛ پاسخ مستقل کاربر هنوز دریافت نشده است.

### تمرین ۵ — Version و محل کنترل هم‌زمانی

توضیح بده Version چیست و کنترل Version باید در کدام لایه enforce شود: Agent یا Payment Service؟

**وضعیت:** مفهوم Version توضیح داده شد؛ پاسخ نهایی کاربر به محل enforce کردن کنترل هنوز دریافت نشده است.

### تمرین‌های باقی‌مانده

- پیاده‌سازی Short-term State و Long-term Memory با مرز ذخیره‌سازی مشخص
- پیاده‌سازی Human Approval در یک Graph واقعی LangGraph
- توقف و Resume با Checkpointing و بررسی رفتار پس از Restart
- تعریف Approval record و اتصال آن به مشخصات دقیق عملیات
- پیاده‌سازی و تست Idempotency و Retry
- بررسی Conditional Update و Concurrent Requestها در Database
- تعریف Tool approval policies و تفکیک عملیات Read-only از Side-effecting

## My Answers and Review

### پاسخ درباره محل نگهداری ترجیح زبان

**پرسش:** ترجیح کاربر برای فارسی بودن گزارش‌های مالی، در مکالمه‌ای چند روز بعد کجا باید نگهداری شده باشد؟

**پاسخ کاربر:** «B»

**Review:** درست — Long-term Memory. این ترجیح می‌تواند به‌صورت ساختاریافته ذخیره شود؛ لازم نیست کل تاریخچه مکالمه نگهداری شود.

### پاسخ درباره Refund نیازمند تأیید

**پرسش:** Agent برای اجرای Refund حساس چه کاری باید انجام دهد؟

**پاسخ کاربر:** گزینه ۲ — تأیید انسان را بگیرد و تا دریافت آن متوقف بماند.

**Review:** درست. اجرای Tool حساس باید به Approval معتبر وابسته باشد.

### پاسخ درباره قطع سرویس و Retry

**پاسخ کاربر:**

«جزییات تراکنش و تایید را در مموری ذخیره و در صورت خطایی که retryable باشه مجدد همونو تا ۳ بار تکرار میکنم»

**Review:**

- تشخیص نیاز به نگهداری اطلاعات تراکنش و Approval درست بود.
- برای دوام اطلاعات باید از Storage پایدار استفاده شود، نه صرفاً Memory موقت Agent.
- Retry محدود مفید است، اما برای جلوگیری از اجرای تکراری Refund کافی نیست.
- Idempotency Key ثابت برای همان عملیات منطقی لازم است.

### پرسش درباره تغییر مبلغ پس از Approval

کاربر پرسید چطور ممکن است مبلغ هنگام تأیید دوباره تغییر کند. توضیح داده شد که مثال برای نشان دادن TOCTOU است و در سیستم پرداخت واقعی باید سناریوهای تغییر وضعیت قابل‌استرداد، Refund جزئی یا عملیات هم‌زمان را از تغییر غیرمجاز مبلغ اصلی تراکنش تفکیک کرد.

### پرسش درباره Version

کاربر پرسید Version چیست. توضیح داده شد که Version یک فیلد افزایشی برای تشخیص تغییر رکورد است و یک Conditional UPDATE می‌تواند فقط در صورت تطابق Version مورد انتظار، رکورد را تغییر دهد.

**وضعیت:** مفهوم توضیح داده شده؛ پاسخ کاربر درباره اینکه کنترل Version باید در Agent یا Payment Service باشد هنوز ثبت نشده است.

## Key Takeaways

- Short-term State برای ادامه جریان جاری است؛ Long-term Memory برای اطلاعات معنادار و مفید در تعاملات آینده.
- Memory مکالمه را با Durable State عملیات مالی یکی ندان.
- Agent می‌تواند درخواست Approval کند، اما Application باید اجرای Tool حساس را تا دریافت Approval معتبر متوقف کند.
- Approval باید به Action و پارامترهای دقیق عملیات متصل باشد.
- Retry محدود به‌تنهایی از Side Effect تکراری جلوگیری نمی‌کند؛ Idempotency لازم است.
- TOCTOU یعنی داده ممکن است بین بررسی و استفاده تغییر کند.
- Version و Conditional Update ابزارهایی برای تشخیص تغییر هم‌زمان رکورد هستند.
- کد و مفاهیم این Session هنوز Implementation و Runtime Test نشده‌اند؛ بنابراین Session کامل نیست.

## Review Questions

1. چه تفاوتی بین Short-term State، Long-term Memory و Durable Business State وجود دارد؟
2. چرا ذخیره Approval در حافظه موقت Agent برای یک عملیات مالی کافی نیست؟
3. اگر Provider Refund را انجام دهد اما پاسخ به Agent نرسد، چطور از Refund تکراری جلوگیری می‌کنی؟
4. چرا Idempotency Key باید در Retryهای یک عملیات منطقی ثابت بماند؟
5. Approval باید به کدام مشخصات عملیات متصل شود؟
6. TOCTOU چه خطری برای اجرای Tool حساس ایجاد می‌کند؟
7. Version و Conditional Update چطور تغییر هم‌زمان یک رکورد را تشخیص می‌دهند؟
8. چرا کنترل Approval و Authorization باید در Payment Service/Application enforce شود، نه صرفاً در Agent؟

## Session Status

- **Explained:** مفاهیم اولیه Short-term State، Long-term Memory، Human Approval، Retry، Idempotency، Approval Binding، TOCTOU و Version توضیح داده شده‌اند.
- **Practiced:** دو پاسخ مفهومی درباره Long-term Memory و Human Approval درست بود و Review شد. پاسخ Retry بررسی شد اما درک Idempotency هنوز نیازمند تمرین است.
- **Implemented:** انجام نشده؛ کدها صرفاً مثال آموزشی هستند و توسط کاربر پیاده‌سازی نشده‌اند.
- **Tested:** انجام نشده؛ هیچ Runtime یا Test Result ثبت نشده است.
- **Overall:** `IN_PROGRESS`.
- **Mastery:** ارزیابی قطعی ممکن نیست؛ شواهد فعلی برای اعلام تسلط یا تکمیل Session کافی نیست.
- **Next:** تکمیل مرز مسئولیت Agent و Payment Service در Approval/Version، سپس پیاده‌سازی یک Human-in-the-Loop flow در LangGraph با Checkpointing و تست Retry/Idempotency.

## Related Notes

- [[MOC_Phase_5_Workflows_Agents]]
- [[MOC_AI_Learning]]
- [[LangGraph]]
- [[AI Agents]]
- [[Tool Calling]]
- [[Session_39_langgraph_fundamentals]]
- [[Session_40_tool_using_agents]]
