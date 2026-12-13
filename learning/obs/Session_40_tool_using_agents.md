---
title: "Session 40 — Tool-Using Agents"
session: 40
phase: "Phase 5 — AI Workflows & Agents"
type: learning-session
status: in-progress
aliases:
  - "Session 40"
  - "Tool-Using Agents"
moc: "[[MOC_Phase_5_Workflows_Agents]]"
prev: "[[Session_39_langgraph_fundamentals]]"
tags:
  - ai-learning
  - session
  - ai-agents
  - tool-calling
  - validation
  - authorization
  - application-boundary
  - error-handling
  - banking
  - phase-5
---

# Session 40 — Tool-Using Agents

## Learning Objectives

- درک چرخه **Tool Calling** و نقش مدل در انتخاب Tool
- تفکیک Tool Definition از اجرای واقعی Tool در Application
- شناخت مسئولیت Application در Validation، Authorization و اجرای امن عملیات
- تشخیص تفاوت Schema Validation، Business Validation و Authorization
- طراحی یک Dispatcher ساده برای چند Tool
- شناخت ملاحظات Production در Agentهای دارای Tool

> دامنه Session طبق docs/learning/SESSION_GUIDE.md: ساخت Agent دارای چند Tool همراه با Validation و Error Handling. وضعیت فقط بر اساس شواهد واقعی ثبت شده است.

## Concepts

### 1. Tool-Using Agent چیست؟

**Tool-Using Agent** یک Agent مبتنی بر LLM است که برای رسیدن به هدف کاربر، می‌تواند از میان قابلیت‌های اجرایی تعریف‌شده یک یا چند Tool را انتخاب کند.

نمونه Toolها در یک Banking Assistant:

- get_account_balance: دریافت موجودی حساب
- get_transaction_status: دریافت وضعیت تراکنش
- transfer_money: درخواست انتقال وجه

مدل بر اساس درخواست کاربر و Context انتخاب می‌کند کدام Tool مناسب است و Arguments آن را تولید می‌کند. این تصمیم به معنی اجرای خودکار یا مجاز بودن عملیات نیست.

### 2. چرخه Tool Calling

~~~text
User Request
    |
    v
LLM / Agent
    |
    | Select Tool + Generate Arguments
    v
Application Validation
    |
    | Schema / Authorization / Business Rules
    v
Tool Execution
    |
    v
Tool Result
    |
    v
LLM / Agent
    |
    +----> Another permitted Tool call
    |
    v
Final Response
~~~

نکته اصلی: **LLM کد Tool را اجرا نمی‌کند.** مدل یک Tool Call شامل نام Tool و Arguments پیشنهاد می‌دهد. Application یا Runtime درخواست را دریافت می‌کند، کنترل‌های لازم را انجام می‌دهد و در صورت مجاز بودن، پیاده‌سازی واقعی Tool را اجرا می‌کند.

### 3. تفاوت Tool Definition و Tool Implementation

- **Tool Definition:** قراردادی که به مدل معرفی می‌کند چه Toolهایی در دسترس هستند، هرکدام چه کاری انجام می‌دهند و چه Schema ورودی‌ای دارند.
- **Tool Implementation:** کد واقعی سمت Application که عملیات را انجام می‌دهد؛ مثلاً فراخوانی Payment Service یا Database.

تعریف یک Tool برای مدل، به‌تنهایی دسترسی مستقیم مدل به Database یا Payment Service ایجاد نمی‌کند.

### 4. Application چیست؟

در این Session منظور از **Application**، کد Backend و منطق اجرایی سیستم خودمان است؛ نه اپلیکیشن موبایل Android.

برای نمونه در معماری FastAPI، Application شامل بخش‌هایی است که Request را دریافت می‌کنند، Policyها را اعمال می‌کنند، Dependencyها را فراخوانی می‌کنند و اجرای Use Case را کنترل می‌کنند.

**LLM / Agent**
- فهم درخواست کاربر
- انتخاب Tool از میان Toolهای معرفی‌شده
- تولید Arguments
- تحلیل نتیجه Tool
- انتخاب اقدام بعدی در محدوده مجاز

**Application**
- دریافت Tool Call پیشنهادی
- اعتبارسنجی ورودی
- بررسی هویت و مجوز کاربر
- اعمال Business Rules
- کنترل Timeout، Retry و محدودیت اجرا
- اجرای Tool واقعی
- مدیریت خطا و بازگرداندن نتیجه کنترل‌شده

**Tool Implementation**
- انجام عملیات مشخص، مانند خواندن موجودی یا ارسال درخواست انتقال به سرویس پرداخت

ارتباط ذهنی با Android و Clean Architecture:
- Agent درخواست اجرای قابلیت را مطرح می‌کند.
- Application Boundary مانند مرز اجرای Use Case، ورودی و مجوز را کنترل می‌کند.
- Tool Implementation به Service یا Gateway متصل می‌شود که عملیات واقعی را انجام می‌دهد.

این مقایسه برای درک مسئولیت‌هاست؛ Agent معادل یک Android Component یا Use Case نیست.

### 5. Schema Validation در برابر Authorization و Business Validation

| کنترل | پرسشی که پاسخ می‌دهد؟ | نمونه |
|---|---|---|
| Schema Validation | آیا شکل و مقدار ورودی با قرارداد سازگار است؟ | amount > 0 |
| Authorization | آیا این کاربر اجازه انجام عملیات روی این منبع را دارد؟ | آیا کاربر مالک حساب است؟ |
| Business Validation | آیا عملیات طبق قوانین کسب‌وکار مجاز است؟ | آیا موجودی کافی است؟ |
| Human Approval | آیا پیش از اجرای عملیات حساس، تأیید لازم دریافت شده است؟ | تأیید انتقال وجه |

**Valid Input != Authorized Operation**

ورودی معتبر به معنی مجاز بودن عملیات نیست. مجوز کاربر نیز به معنی معتبر بودن مبلغ یا مجاز بودن عملیات از نظر Business Rules نیست.

### 6. چرا نباید به LLM اعتماد کنیم؟

ممکن است مدل:
- Tool اشتباه را انتخاب کند.
- Argument ناقص یا با نوع اشتباه بسازد.
- مبلغ منفی یا خارج از محدوده ارسال کند.
- شناسه حسابی را ارسال کند که کاربر اجازه دسترسی به آن را ندارد.
- درخواست اجرای دوباره یک عملیات دارای Side Effect را مطرح کند.

بنابراین Application باید همه کنترل‌های امنیتی و دامنه‌ای را مستقل از تصمیم مدل اجرا کند.

حتی اگر کاربر اجازه انتقال وجه داشته باشد، مقدار amount = -200 باید پیش از اجرای Payment Tool رد شود.

### 7. نقش Pydantic در Validation

Pydantic می‌تواند ورودی Tool را در مرز Application اعتبارسنجی کند:

~~~python
from pydantic import BaseModel, Field


class TransferRequest(BaseModel):
    account_id: str = Field(min_length=3)
    amount: float = Field(gt=0)
~~~

ورودی نامعتبر:

~~~json
{
  "account_id": "ACC-123",
  "amount": -200
}
~~~

ساخت Model با model_validate باعث ایجاد ValidationError می‌شود؛ در نتیجه ورودی نامعتبر نباید به مرحله اجرای Tool برسد.

این موضوع شبیه Validation یک Request در FastAPI است و از نظر ذهنی به اعتبارسنجی Request در Spring Boot نیز نزدیک است.

**Production note:** برای مبالغ مالی واقعی از float استفاده نکن؛ نوع دقیق مانند Decimal و قواعد مربوط به Currency و Precision مناسب‌تر است. نمونه بالا صرفاً برای نمایش Constraint مثبت بودن مبلغ است.

### 8. Tool Dispatcher

**Dispatcher** درخواست ورودی را بر اساس نام Tool به پیاده‌سازی مربوط هدایت می‌کند.

در نمونه آموزشی این Session دو Tool داریم:
- get_account_balance
- transfer_money

Dispatcher ابتدا Tool را تشخیص می‌دهد، Schema مربوط را اعتبارسنجی می‌کند، مجوز کاربر را بررسی می‌کند و سپس سرویس مربوط را فراخوانی می‌کند.

## Why It Matters

Tool Calling به Agent اجازه می‌دهد از پاسخ‌گویی متنی فراتر برود و با سرویس‌ها و داده‌های واقعی تعامل کند. همین قابلیت، سطح ریسک سیستم را نیز افزایش می‌دهد.

در Banking و Payment Systems تفاوت مهمی بین «مدل درخواست انتقال وجه را تولید کرده» و «سیستم مجاز به اجرای انتقال وجه است» وجود دارد.

اگر مرز Application رعایت نشود:
- ورودی نامعتبر می‌تواند به Business Logic برسد.
- کاربر ممکن است به داده حساب دیگری دسترسی پیدا کند.
- عملیات دارای Side Effect ممکن است ناخواسته اجرا یا تکرار شود.
- خطاهای Provider یا Tool ممکن است به چرخه‌های تکرار نامحدود منجر شوند.

هدف این Session طراحی مرزی است که در آن Agent انعطاف تصمیم‌گیری داشته باشد، اما اختیار اجرای عملیات حساس در کنترل Application باقی بماند.

## Connection to Existing Knowledge

- **FastAPI / Spring Boot:** Tool Call را مانند ورودی خارجی در نظر بگیر؛ قبل از اجرای Use Case باید اعتبارسنجی و کنترل دسترسی انجام شود.
- **Pydantic / Kotlin Data Classes + Validation:** Pydantic ورودی را به Model معتبر تبدیل می‌کند و Constraintها را بررسی می‌کند؛ صرفاً Type Hint یا تعریف Schema کافی نیست.
- **Clean Architecture:** مدل نباید مستقیماً به Database یا Payment Provider دسترسی داشته باشد. Application از طریق مرزهای مشخص Use Case و Dependencyها را اجرا می‌کند.
- **Hilt / Spring DI:** سرویس‌های موردنیاز Tool از طریق Dependency Injection در اختیار Application قرار می‌گیرند.
- **Session 37 — Workflow vs Agent:** Agent می‌تواند تصمیم بگیرد کدام Tool را درخواست کند، اما Application مسئول اجرای امن، Timeout، Retry Limit و Authorization است.
- **Session 38 — LangChain:** Framework می‌تواند Toolها را به مدل معرفی و چرخه را orchestrate کند؛ اما وجود Framework مسئولیت امنیت و Validation در Application را حذف نمی‌کند.
- **Session 39 — LangGraph:** Graph می‌تواند State و جریان اجرای Agent را مدیریت کند؛ ولی تصمیم یا State مدل جایگزین کنترل‌های Application نیست.

## Practical Examples

### 1. Tool Call پیشنهادی مدل

نمونه مفهومی درخواست مدل:

~~~json
{
  "tool": "get_account_balance",
  "arguments": {
    "account_id": "ACC-123"
  }
}
~~~

این JSON صرفاً درخواست اجرای Tool است؛ هنوز هیچ عملیات واقعی انجام نشده است.

### 2. کنترل انتقال وجه در Application

~~~python
async def execute_transfer(command):
    validate_transfer(command)
    await authorize_transfer(command)
    await require_user_approval(command)

    return await payment_service.transfer(command)
~~~

ترتیب مهم است: Validation، Authorization و Approval باید قبل از فراخوانی سرویس دارای Side Effect انجام شوند.

### 3. Dispatcher چند Tool — تمرین حل‌شده در گفتگو

~~~python
from pydantic import BaseModel, Field


class BalanceRequest(BaseModel):
    account_id: str = Field(min_length=3)


class TransferRequest(BaseModel):
    account_id: str = Field(min_length=3)
    amount: float = Field(gt=0)


class ToolExecutor:

    def __init__(self, payment_service, user_permissions):
        self.payment_service = payment_service
        self.user_permissions = user_permissions

    async def execute(
        self,
        user_id: str,
        tool_name: str,
        arguments: dict,
    ):
        if tool_name == "get_account_balance":
            request = BalanceRequest.model_validate(arguments)

            if not self.user_permissions.can_access(
                user_id, request.account_id
            ):
                raise PermissionError("Access denied")

            return await self.payment_service.get_balance(
                request.account_id
            )

        if tool_name == "transfer_money":
            request = TransferRequest.model_validate(arguments)

            if not self.user_permissions.can_transfer(
                user_id, request.account_id
            ):
                raise PermissionError("Transfer not allowed")

            return await self.payment_service.transfer(
                request.account_id,
                request.amount,
            )

        raise ValueError(f"Unknown tool: {tool_name}")
~~~

این کد یک نمونه آموزشی از Dispatcher است؛ پیاده‌سازی Production کامل نیست و در گفتگو اجرا یا تست نشده است.

**نکات تکمیلی برای Production:**
- نوع arguments بهتر است دقیق‌تر، مانند Mapping[str, object] تعریف شود.
- مبلغ مالی باید با نوع Decimal و قواعد Currency مدیریت شود.
- مالکیت حساب و Permission باید از Context احراز هویت‌شده Application به دست بیاید؛ نه از Argument قابل‌کنترل توسط مدل.
- بررسی موجودی، محدودیت تراکنش، Idempotency و Approval باید در مرزهای مناسب Business Logic انجام شوند.
- خطاهای داخلی نباید با جزئیات حساس به مدل یا کاربر افشا شوند.

## Production Considerations

| موضوع | ملاحظه |
|---|---|
| Trust Boundary | خروجی LLM ورودی غیرقابل‌اعتماد است؛ قبل از اجرا باید بررسی شود. |
| Schema Validation | ساختار، نوع و Constraintهای ورودی Tool در Application بررسی شوند. |
| Authorization | مجوز باید بر اساس هویت احراز‌شده و منبع واقعی بررسی شود، نه ادعای مدل. |
| Business Rules | موجودی، سقف تراکنش، وضعیت حساب و محدودیت‌های دامنه مستقل از Schema کنترل شوند. |
| Human Approval | عملیات حساس در صورت نیاز به تأیید صریح و قابل ردیابی نیاز دارند. |
| Idempotency | Toolهای دارای Side Effect باید در برابر اجرای تکراری محافظت شوند. |
| Timeout / Retry | برای هر Tool Deadline و Retry محدود تعریف شود؛ Retry عملیات مالی باید با احتیاط و Idempotency انجام شود. |
| Error Handling | خطاهای Validation، Permission، Business و Provider از هم تفکیک و به شکل کنترل‌شده مدیریت شوند. |
| Tool Allowlist | فقط Toolهای مجاز برای Agent قابل فراخوانی باشند. |
| Iteration Limit | تعداد چرخه‌های Agent و فراخوانی Toolها محدود باشد تا از Loop و هزینه نامحدود جلوگیری شود. |
| Observability | نام Tool، شناسه Correlation، نتیجه، Latency و خطاها ثبت شوند؛ داده حساس و اطلاعات پرداخت نباید بی‌محابا Log شوند. |
| Cost Control | تعداد فراخوانی مدل و Tool و Token Usage پایش شود. |

## Common Mistakes

- فرض اینکه LLM خودش تابع Python یا کد Tool را اجرا می‌کند.
- یکی دانستن Tool Definition با Tool Implementation.
- اجرای Tool Call بدون Validation سمت Application.
- فرض اینکه ورودی معتبر حتماً مجاز است.
- اعتماد به شناسه حساب یا Permission ارسالی در Arguments مدل.
- سپردن Authorization یا Business Rules به Prompt.
- فرض اینکه وجود LangChain یا LangGraph به‌تنهایی اجرای Tool را امن می‌کند.
- استفاده از float برای محاسبات مالی Production.
- Retry نامحدود یا اجرای مجدد عملیات دارای Side Effect بدون Idempotency.
- افشای Exception خام، Stack Trace یا اطلاعات حساس به مدل و کاربر.

## Exercises

### تمرین ۱ — مسئولیت جلوگیری از انتقال غیرمجاز

سناریو: مدل بدون بررسی مجوز یا موجودی، Tool به نام transfer_money را درخواست می‌کند.

پرسش: کدام بخش باید جلوی اجرای عملیات را بگیرد؟

**پاسخ کاربر:** گزینه C — Application.

**Review:** درست است. LLM فقط درخواست Tool را پیشنهاد می‌دهد. Application باید Authorization و Business Rules را enforce کند و در صورت نیاز عملیات را رد کند.

### تمرین ۲ — مبلغ منفی

سناریو: کاربر اجازه انتقال وجه دارد، اما مدل مبلغ -200 را ارسال می‌کند.

گزینه‌ها:
1. LLM
2. Pydantic Validation
3. LangGraph
4. Payment Provider

**پاسخ کاربر:** گزینه ۲ — Pydantic Validation.

**Review:** درست است. Constraint مانند Field(gt=0) ورودی منفی را در مرز Validation رد می‌کند. Payment Provider نباید جایگزین Validation سمت Application باشد.

### تمرین ۳ — طراحی چند Tool

دو Tool برای موجودی حساب و انتقال وجه طراحی کن. Dispatcher باید Schema ورودی، Permission و اجرای Tool را از هم جدا کند.

**وضعیت:** نمونه آموزشی Dispatcher در گفتگو ارائه و مرور شد؛ اما کد در Runtime اجرا نشده و تستی برای آن ثبت نشده است.

## My Answers and Review

### پاسخ درباره انتقال غیرمجاز

**پاسخ کاربر:** «C»

**Review:** صحیح. مسئول کنترل نهایی Application است. مدل ممکن است درخواست اشتباه تولید کند و نباید مرجع Authorization باشد.

### پرسش درباره مبلغ منفی

**پاسخ کاربر:** «2»

**Review:** صحیح. Pydantic ورودی را طبق Schema و Constraint رد می‌کند. اعتبارسنجی ورودی باید مستقل از کیفیت تصمیم مدل باشد.

### رفع ابهام درباره Application

کاربر پرسید منظور از Application چیست که عملیات را کنترل می‌کند.

**توضیح ارائه‌شده:** منظور Backend خودمان است، نه Android App. در مثال FastAPI، Application همان کدی است که Tool Call را دریافت می‌کند، Validation و Authorization را انجام می‌دهد و در صورت مجاز بودن Tool Implementation را فراخوانی می‌کند.

**Mental Model نهایی:**
- LLM: پیشنهاد Tool و Arguments
- Application: کنترل، اعتبارسنجی و تصمیم مجاز بودن اجرا
- Tool Implementation: انجام عملیات واقعی
- Database / Payment Service: زیرساخت یا سرویس مقصد عملیات

## Key Takeaways

- Tool Calling به مدل امکان می‌دهد درخواست اجرای قابلیت‌های مشخص را مطرح کند؛ مدل مجری مستقیم کد Tool نیست.
- Tool Definition قرارداد قابل مشاهده برای مدل است؛ Tool Implementation کد واقعی سمت Application است.
- Application مرز اعتماد و اجرای امن عملیات است.
- Pydantic ساختار و Constraintهای ورودی را بررسی می‌کند؛ Authorization و Business Validation مسئولیت‌های جداگانه‌اند.
- **Valid Input != Authorized Operation**.
- در سیستم بانکی، هیچ عملیات دارای Side Effect نباید صرفاً بر اساس تصمیم LLM اجرا شود.
- Dispatcher می‌تواند درخواست Tool را به پیاده‌سازی مناسب هدایت کند، اما باید Allowlist، Validation، Authorization و Error Handling داشته باشد.
- کد آموزشی Session هنوز Runtime Verification و تست ندارد؛ بنابراین Completion کل Session تأیید نشده است.

## Review Questions

1. آیا LLM کد Tool را اجرا می‌کند؟ اگر نه، چه چیزی تولید می‌کند؟
2. تفاوت Tool Definition و Tool Implementation چیست؟
3. چرا Application باید Tool Call را قبل از اجرا اعتبارسنجی کند؟
4. تفاوت Schema Validation با Authorization چیست؟
5. اگر ورودی از نظر Pydantic معتبر باشد، آیا اجرای عملیات حتماً مجاز است؟ چرا؟
6. چرا Permission نباید از Arguments قابل‌کنترل توسط مدل پذیرفته شود؟
7. برای جلوگیری از اجرای دوباره یک انتقال وجه چه کنترلی لازم است؟
8. اگر Agent وارد چرخه فراخوانی مکرر Tool شود، چه لایه‌ای باید سقف Iteration را enforce کند؟

## Session Status

- **Explained:** Tool Calling lifecycle، نقش LLM، Application، Tool Definition/Implementation، Schema Validation، Authorization و Business Validation توضیح داده شدند.
- **Practiced:** دو پرسش مفهومی درباره مسئولیت Application و Pydantic به‌درستی پاسخ داده و Review شدند.
- **Implemented:** نمونه آموزشی Dispatcher چند Tool در گفتگو طراحی شد؛ پیاده‌سازی در Repository یا Runtime تأیید نشده است.
- **Tested:** انجام‌نشده؛ هیچ نتیجه pytest یا Runtime ثبت نشده است.
- **Conceptual checkpoint:** COMPLETED.
- **Overall Session:** IN_PROGRESS.
- **Mastery estimate:** 7/10 بر اساس پاسخ‌های مفهومی و Review؛ نه بر اساس تست اجرایی.
- **Remaining:** ساخت Agent واقعی با چند Tool، Error Handling، محدودیت Iteration، تست Validation و Authorization، تست خطا و Side Effect، و Review اجرای واقعی.
- **Next:** تکمیل پیاده‌سازی bounded multi-tool agent و تست آن طبق Session Guide.

> تکمیل بخش مفهومی به معنی تکمیل کل Session نیست. Session 40 تا زمان پیاده‌سازی، اجرای تست‌ها و Review نهایی در وضعیت IN_PROGRESS باقی می‌ماند.

## Related Notes

- [[MOC_Phase_5_Workflows_Agents]]
- [[MOC_AI_Learning]]
- [[AI Agents]]
- [[Tool Calling]]
- [[Structured Outputs]]
- [[Pydantic]]
- [[Authorization]]
- [[Workflow vs Agent]]
- [[LangChain]]
- [[LangGraph]]
- [[Session_37_workflow_vs_agent]]
- [[Session_38_langchain_fundamentals]]
- [[Session_39_langgraph_fundamentals]]
