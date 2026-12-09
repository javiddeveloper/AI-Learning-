---
title: "Session 37 — Workflow vs Agent"
session: 37
phase: "Phase 5 — AI Workflows & Agents"
type: learning-session
status: in-progress
aliases:
  - "Session 37"
  - "Workflow vs Agent"
moc: "[[MOC_Phase_5_Workflows_Agents]]"
prev: "[[Session_36_persian_enterprise_rag]]"
next: "[[Session_38_langchain_fundamentals]]"
tags:
  - ai-learning
  - session
  - ai-workflow
  - agent
  - hybrid-architecture
  - tool-calling
  - reliability
  - retry
  - timeout
  - phase-5
---

# Session 37 — Workflow vs Agent

## Learning Objectives

- تشخیص تفاوت معماری **Workflow** و **Agent** از نظر کنترل جریان اجرا و تصمیم‌گیری
- شناخت موقعیت‌هایی که اجرای قطعی Workflow نسبت به Agent انتخاب مناسب‌تری است
- طراحی معماری **Hybrid** با ترکیب Workflow قطعی و تصمیم‌گیری Agent
- تفکیک مسئولیت Agent از Application در مدیریت Tool، خطاهای زیرساختی و محدودیت‌های اجرایی
- شناخت ملاحظات Production مانند Timeout، Retry، Maximum Iterations، Authorization، Idempotency و Observability

## Concepts

### 1. Workflow چیست؟

**Workflow** مجموعه‌ای از مراحل مشخص با ترتیب اجرای از پیش طراحی‌شده است. Developer تعیین می‌کند هر مرحله چه زمانی و با چه ورودی‌ای اجرا شود.

مثال یک RAG Workflow:

```text
User Query
    |
    v
Retrieve Documents
    |
    v
Rerank Results
    |
    v
Build Context
    |
    v
LLM Generation
    |
    v
Response
```

ممکن است مرحله Generation از یک LLM استفاده کند و خروجی آن احتمالی باشد؛ اما کنترل اصلی جریان اجرا همچنان در Application و کد Workflow قرار دارد.

### 2. Agent چیست؟

**Agent** سیستمی است که برای رسیدن به یک هدف، بر اساس وضعیت فعلی تصمیم می‌گیرد چه اقدامی انجام دهد، از کدام Tool استفاده کند و آیا اطلاعات کافی برای پاسخ‌گویی دارد یا به مرحله دیگری نیاز است.

در Agent مسیر اجرای کامل از ابتدا به‌صورت ثابت تعیین نشده است. مدل در انتخاب مرحله یا Tool بعدی نقش دارد.

نمونه مفهومی در Banking Assistant:

```text
User Goal
    |
    v
Understand Current State
    |
    v
Choose an Allowed Tool
    |
    v
Execute Tool
    |
    v
Evaluate Result
    |
    +----> Need More Information? ----> Choose Next Tool
    |
    v
Respond to User
```

Agent الزاماً به معنی استقلال کامل نیست. Application می‌تواند تعداد Iterationها، Toolهای مجاز، Timeout و نیاز به تأیید انسانی را محدود کند.

### 3. Workflow در مقابل Agent

| معیار | Workflow | Agent |
| --- | --- | --- |
| کنترل جریان اجرا | عمدتاً از پیش تعریف‌شده | پویا و وابسته به وضعیت |
| تصمیم‌گیری | عمدتاً توسط Developer و کد | مدل در محدوده مجاز تصمیم می‌گیرد |
| انتخاب Tool | معمولاً از قبل مشخص | می‌تواند بر اساس وضعیت انتخاب شود |
| قابلیت پیش‌بینی | بیشتر | کمتر |
| کنترل و Debugging | ساده‌تر | پیچیده‌تر |
| هزینه و Latency | معمولاً قابل پیش‌بینی‌تر | ممکن است به‌دلیل چند مرحله و فراخوانی مدل بیشتر شود |

این جدول یک مقایسه کلی است؛ نتیجه واقعی به طراحی، مدل، تعداد Toolها و محدودیت‌های Application بستگی دارد.

### 4. ارتباط با Use Case در Clean Architecture

یک Workflow قطعی از نظر ذهنی به اجرای یک Use Case در Clean Architecture نزدیک است: ترتیب فراخوانی Repository، اعتبارسنجی و سرویس‌های بیرونی توسط Application مشخص می‌شود.

نمونه:

```python
async def process_payment(payment_id: str) -> PaymentResult:
    payment = await repository.get(payment_id)
    validation = validate_payment(payment)
    result = await payment_gateway.process(validation)
    await repository.save(result)
    return result
```

این فقط یک مقایسه ذهنی برای فهم کنترل جریان است؛ Agent معادل یک Class یا Design Pattern در Android نیست. تفاوت اصلی در این است که Agent می‌تواند بخشی از انتخاب مراحل بعدی را بر اساس وضعیت به مدل واگذار کند.

### 5. معماری Hybrid: ترکیب Workflow و Agent

در بسیاری از سیستم‌های واقعی لازم نیست همه‌چیز Workflow یا همه‌چیز Agent باشد. می‌توان مراحل حساس و قطعی را به Workflow سپرد و از Agent فقط برای تحلیل و انتخاب اقدام مجاز استفاده کرد.

سناریوی تمرین Banking Assistant:

قابلیت‌ها:
- بررسی وضعیت تراکنش
- دریافت اطلاعات حساب
- ثبت درخواست Refund

درخواست کاربر:

«تراکنش من ناموفق بوده، بررسی کن چرا و اگر امکانش وجود دارد پولم را برگردان.»

تقسیم مسئولیت پیشنهادی:

1. **Deterministic Workflow:** دریافت اطلاعات تراکنش و اطلاعات لازم حساب از طریق Toolهای مشخص.
2. **Agent:** تفسیر نتیجه، تشخیص اطلاعات ناقص و انتخاب اقدام بعدی از میان Toolهای مجاز.
3. **Controlled Workflow:** بررسی قطعی شرایط Refund و اجرای درخواست فقط در صورت مجاز بودن.

قابلیت Refund نباید صرفاً بر اساس تصمیم LLM اجرا شود. Eligibility و Authorization باید در Business Logic و Application کنترل شوند.

نمونه:

```python
if refund_policy.is_eligible(transaction):
    await refund_service.create_refund(transaction)
```

Agent می‌تواند درخواست بررسی Refund را مطرح کند؛ اما Application و Business Policy تصمیم نهایی اجرای عملیات را کنترل می‌کنند.

### 6. مرز مسئولیت Agent و Application

در یک Agent دارای Tool، باید بین **تصمیم‌گیری** و **اجرای امن و قابل اتکا** تفاوت قائل شد.

**Agent / LLM:**
- تفسیر نتیجه Tool
- انتخاب اقدام بعدی از میان گزینه‌های مجاز
- تشخیص نیاز به اطلاعات بیشتر
- درخواست اجرای دوباره یک عملیات، در صورت مجاز بودن
- توضیح نتیجه یا عدم قطعیت به کاربر

**Application / Tool Infrastructure:**
- اعمال Timeout و Deadline
- اجرای Retry محدود و کنترل‌شده
- اعمال Backoff و محدودیت تعداد تلاش
- تبدیل خطاهای زیرساختی به خروجی استاندارد
- اعمال Authorization و محدودیت دسترسی Tool
- جلوگیری از اجرای ناخواسته عملیات تکراری
- ثبت Log، Metric و Trace

مدل نباید مسئول کنترل نهایی پایداری زیرساخت یا دور زدن محدودیت‌های Application باشد.

نمونه خروجی استاندارد Tool به‌جای انتشار Exception خام:

```python
{
    "status": "timeout",
    "retryable": True,
    "message": "Transaction check timed out"
}
```

Application می‌تواند خطای شبکه را به یک وضعیت قابل‌فهم برای Agent تبدیل کند. Agent نتیجه را تفسیر می‌کند، اما سیاست Retry و محدودیت‌های اجرایی در اختیار Application باقی می‌ماند.

### 7. کنترل Retry و جلوگیری از Loop

اگر Agent به‌دلیل Timeout چند بار درخواست اجرای مجدد `check_transaction` را بدهد، Application باید تعداد تلاش‌ها را محدود کند.

```python
MAX_RETRIES = 3

if retry_count >= MAX_RETRIES:
    raise RetryLimitExceeded()
```

حتی اگر Agent درخواست Retry دیگری بدهد، Application نباید اجازه عبور از سقف تعیین‌شده را بدهد.

نکته مهم: تصمیم Agent برای Retry با اجرای Retry یکی نیست. Agent ممکن است درخواست دهد؛ Application بر اساس سیاست از پیش تعیین‌شده تصمیم می‌گیرد که آیا آن درخواست قابل اجراست یا خیر.

## Why It Matters

در سیستم‌های AI، انعطاف‌پذیری Agent می‌تواند برای حل درخواست‌های چندمرحله‌ای مفید باشد؛ اما واگذاری همه تصمیم‌ها و کنترل‌ها به LLM، قابلیت پیش‌بینی و کنترل سیستم را کاهش می‌دهد.

در Banking و Payment Systems این موضوع حساس‌تر است:
- خواندن وضعیت تراکنش با اجرای Refund یکسان نیست.
- تصمیم مدل نباید جایگزین Business Rule و Authorization شود.
- عملیات حساس باید در Application کنترل شوند.
- خطاهای شبکه و Retry باید مستقل از تصمیم‌گیری احتمالی Agent مدیریت شوند.

انتخاب معماری مناسب یعنی استفاده از Agent فقط در جایی که تصمیم‌گیری پویا ارزش واقعی ایجاد می‌کند.

## Connection to Existing Knowledge

- **Clean Architecture / Use Case:** Workflow از نظر ترتیب اجرای عملیات به Use Case قطعی نزدیک است؛ Application جریان اجرا را کنترل می‌کند.
- **Kotlin Coroutines:** Timeout و Cancellation در Python async نیز باید در لایه اجرای Application مدیریت شوند؛ مشابه این است که در Android صرفاً به تصمیم یک لایه بالاتر برای متوقف‌کردن عملیات وابسته نباشیم.
- **Hilt / Dependency Injection:** Toolها قابلیت‌هایی هستند که Application در اختیار Agent قرار می‌دهد؛ Agent نباید به منابع یا سرویس‌های نامحدود دسترسی مستقیم داشته باشد.
- **Banking / Payment:** بررسی تراکنش، احراز صلاحیت Refund و اجرای Refund سه مسئولیت قابل تفکیک هستند.

## Practical Examples

### Workflow قطعی برای بررسی تراکنش

```python
async def inspect_transaction(transaction_id: str):
    transaction = await transaction_service.get(transaction_id)
    account = await account_service.get(transaction.account_id)
    return build_transaction_context(transaction, account)
```

در این مثال ترتیب دریافت داده‌ها در کد مشخص شده است.

### تصمیم‌گیری Agent پس از دریافت نتیجه

```text
Tool Result
    |
    v
Agent evaluates the result
    |
    +----> Enough information? ----> Explain result
    |
    +----> Missing information? ---> Request another allowed tool
    |
    +----> Refund requested? ------> Ask Application to check eligibility
```

این نمودار مفهومی است و پیاده‌سازی اجرایی Agent در این Session انجام نشده است.

### کنترل Retry در Application

```python
MAX_RETRIES = 3

async def check_with_retry(transaction_id: str):
    for attempt in range(MAX_RETRIES):
        result = await transaction_tool.check(transaction_id)

        if result.status != "timeout":
            return result

    raise RetryLimitExceeded()
```

این نمونه صرفاً برای نمایش محل کنترل Retry است؛ در Production باید نوع خطاهای قابل Retry، Backoff، Deadline کلی، Cancellation و رفتار خروجی نیز مشخص شوند.

## Production Considerations

| موضوع | مسئولیت و ملاحظه |
| --- | --- |
| Maximum Iterations | Application باید سقف چرخه تصمیم‌گیری Agent را enforce کند. |
| Tool Authorization | فقط Toolهای مجاز و متناسب با هویت و مجوز کاربر در دسترس باشند. |
| Timeout / Deadline | هر Tool و کل درخواست باید محدودیت زمانی داشته باشند. |
| Retry / Backoff | فقط خطاهای موقت و قابل Retry، با سقف تلاش مشخص، دوباره اجرا شوند. |
| Idempotency | برای عملیات دارای اثر جانبی مانند Refund، از اجرای تکراری ناخواسته جلوگیری شود. |
| Human Approval | عملیات حساس در صورت نیاز باید قبل از اجرا تأیید انسانی بگیرند. |
| Error Normalization | خطاهای Provider و Network به وضعیت‌های کنترل‌شده و قابل تفسیر تبدیل شوند. |
| Observability | تصمیم Agent، فراخوانی Tool، نتیجه، Timeout، Retry، Latency و Cost قابل ردیابی باشند. |
| Cost Control | تعداد فراخوانی‌های مدل و Tool و حداکثر Iterationها محدود و اندازه‌گیری شوند. |

## Common Mistakes

- استفاده از Agent برای فرآیندی که ترتیب آن کاملاً مشخص و قطعی است.
- سپردن تمام مراحل یک عملیات بانکی حساس به تصمیم LLM.
- فرض اینکه Agent به‌تنهایی می‌تواند خطاهای زیرساختی را به‌شکل قابل اتکا مدیریت کند.
- اجازه دادن به Agent برای Retry نامحدود یا ورود به حلقه تصمیم‌گیری بی‌پایان.
- اجرای Refund صرفاً بر اساس تشخیص مدل، بدون Business Policy و Authorization.
- یکی دانستن درخواست Retry از سمت Agent با اجازه اجرای Retry در Application.
- انتشار Exception خام یا Stack Trace زیرساختی به مدل یا کاربر، بدون Error Normalization.

## Exercises

### تمرین ۱ — انتخاب معماری

سناریو: Banking AI Assistant باید وضعیت تراکنش را بررسی کند، اطلاعات حساب را دریافت کند و در صورت واجد شرایط بودن Refund را ثبت کند.

پرسش: Workflow، Agent یا Hybrid را انتخاب کن و مسئولیت هر بخش را توضیح بده.

**وضعیت:** پاسخ داده و بررسی شده است.

### تمرین ۲ — تفکیک مسئولیت در Timeout

سناریو: Agent به‌دلیل نامشخص بودن وضعیت تراکنش، دوباره Tool به نام `check_transaction` را فراخوانی می‌کند؛ اما Tool به‌دلیل خطای شبکه Timeout می‌شود.

پرسش: کدام مسئولیت بر عهده Agent است و کدام بر عهده Application؟

**وضعیت:** پاسخ اولیه نیاز به دقیق‌تر شدن داشت؛ سپس نقش Application در اعمال Timeout و Retry و نقش Agent در تفسیر نتیجه و انتخاب اقدام بعدی توضیح داده شد.

### تمرین ۳ — محدودیت Retry

سناریو: Agent سه بار درخواست بررسی مجدد می‌دهد.

پرسش: چه بخشی باید مانع Retry چهارم شود؟

**وضعیت:** پاسخ صحیح داده شد: Application باید سقف Retry را enforce کند.

## My Answers and Review

### پاسخ تمرین ۱

**پاسخ کاربر:**

- انتخاب معماری: `Hybrid`
- دلیل: «ورک فلو برای گرفتن اطلاعات حساب و ایجنت برای بررسی نتیجه‌ای که ورک فلو برگردانده»

**Review:**

انتخاب Hybrid منطقی بود. تفکیک مسئولیت دقیق‌تر به این صورت است:

- Workflow قطعی اطلاعات تراکنش و حساب را دریافت می‌کند.
- Agent نتیجه را تحلیل می‌کند و در محدوده Toolهای مجاز اقدام بعدی را انتخاب می‌کند.
- Workflow / Business Logic شرایط Refund را بررسی و در صورت مجاز بودن آن را اجرا می‌کند.

نکته اصلاحی: اجرای Refund نباید صرفاً به تصمیم LLM واگذار شود.

### پاسخ تمرین ۲

**پاسخ اولیه کاربر:**

«ارسال درخواست و گرفتن پاسخ با اپلیکیشن و نمایش اطلاعات با ایجنت»

**Review:**

این پاسخ مرز مسئولیت را کامل مشخص نمی‌کرد. تفکیک دقیق‌تر:

- Application مسئول اجرای Tool، Timeout، Retry محدود، Error Normalization و کنترل‌های زیرساختی است.
- Agent مسئول تفسیر نتیجه Tool، تصمیم درباره اقدام بعدی و توضیح وضعیت به کاربر است.
- Agent می‌تواند درخواست Retry بدهد، اما Application باید مجاز بودن آن را طبق Policy بررسی کند.

### پاسخ تمرین ۳

**پاسخ کاربر:**

«اپلیکیشن»

**Review:**

درست است. Application باید سقف Retry را enforce کند؛ حتی اگر Agent درخواست تلاش مجدد بیشتری بدهد، محدودیت Application قابل دور زدن نیست.

## Key Takeaways

- Workflow جریان اجرای مشخص و از پیش طراحی‌شده دارد.
- Agent بر اساس وضعیت، اقدام یا Tool بعدی را در محدوده مجاز انتخاب می‌کند.
- Hybrid برای ترکیب مراحل قطعی با تحلیل و تصمیم‌گیری پویا مناسب است.
- Agent نباید جایگزین Business Logic، Authorization یا کنترل‌های زیرساختی شود.
- Application مرجع نهایی اعمال Timeout، Retry Limit، Tool Authorization و سایر Guardrailها است.
- درخواست Retry از طرف Agent به معنی مجاز بودن اجرای آن نیست.
- عملیات دارای اثر جانبی مانند Refund به کنترل‌های Idempotency و Policy نیاز دارند.

## Review Questions

1. چه ویژگی‌ای باعث می‌شود یک سیستم را Workflow بدانیم، حتی اگر یکی از مراحل آن از LLM استفاده کند؟
2. در سناریوی Refund، چرا Agent نباید به‌تنهایی درباره مجاز بودن اجرای عملیات تصمیم نهایی بگیرد؟
3. تفاوت «Agent درخواست Retry می‌دهد» با «Application Retry را اجرا می‌کند» چیست؟
4. اگر Tool نتیجه `timeout` با `retryable=True` برگرداند، چه محدودیت‌هایی همچنان باید در Application اعمال شوند؟
5. برای جلوگیری از اجرای دوباره Refund در اثر تکرار Tool Call، چه مفهومی باید در طراحی لحاظ شود؟

## Session Status

- **Conceptual checkpoint:** `COMPLETED` — مباحث مفهومی و تمرین‌های تصمیم‌گیری انجام‌شده تا این مرحله مرور شدند.
- **Explained:** تفاوت Workflow و Agent، معماری Hybrid و مرز مسئولیت Agent/Application.
- **Practiced:** تحلیل سناریوی Banking، مدیریت Timeout و محدودیت Retry از طریق پرسش و پاسخ.
- **Implemented:** در این Session پیاده‌سازی عملی انجام نشده است.
- **Tested:** تست اجرایی انجام نشده است.
- **Overall:** `IN_PROGRESS` — بخش مفهومی تا این مرحله تکمیل شده است؛ طراحی و پیاده‌سازی عملی Hybrid Workflow + Agent، تست و Review آن باقی مانده است.

## Related Notes

- [[MOC_Phase_5_Workflows_Agents]]
- [[MOC_AI_Learning]]
- [[Workflow vs Agent]]
- [[AI Agents]]
- [[Tool Calling]]
- [[Retry & Backoff]]
- [[Idempotency]]
- [[Session_26_llm_reliability_cost_latency]]
- [[Session_28_function_tool_calling]]
- [[Session_29_tool_calling_reliability]]
- [[Session_38_langchain_fundamentals]]
- [[Session_39_langgraph_fundamentals]]
- Session 42 — Agent Reliability (آینده)
