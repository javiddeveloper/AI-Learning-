---
title: "Session 39 — LangGraph Fundamentals"
session: 39
phase: "Phase 5 — AI Workflows & Agents"
type: learning-session
status: in-progress
aliases:
  - "Session 39"
  - "LangGraph Fundamentals"
moc: "[[MOC_Phase_5_Workflows_Agents]]"
prev: "[[Session_38_langchain_fundamentals]]"
tags:
  - ai-learning
  - session
  - langgraph
  - state
  - nodes
  - python
  - dictionary
  - phase-5
---

# Session 39 — LangGraph Fundamentals

## Learning Objectives

- درک نقش **State** به‌عنوان داده مشترک بین مراحل یک Graph
- فهمیدن اینکه **Node** چگونه State را دریافت می‌کند و Update برمی‌گرداند
- درک تفاوت تغییر مستقیم State با برگرداندن یک Partial Update
- شناخت رفتار Dictionary Unpacking با عملگرهای `*` و `**`
- اتصال مفهوم State Update در LangGraph به `data class.copy()` در Kotlin
- آشنایی مقدماتی با ساختار `StateGraph` و مسیر اجرای Nodeها

## Concepts

### 1. LangGraph چیست؟

**LangGraph** فریم‌ورکی برای ساخت Workflowها و Agentهای Stateful است. در این مدل، اجرای برنامه به شکل یک Graph از Nodeها و ارتباط بین آن‌ها طراحی می‌شود.

موضوعات اصلی Session طبق Roadmap:

- State
- Nodes
- Edges
- Conditional routing
- Checkpointing concepts

در این Session تمرکز واقعی گفتگو روی State، Node و مکانیزم Update کردن State بوده است. موضوعات Edges، Conditional routing و Checkpointing هنوز تدریس و تمرین نشده‌اند.

### 2. State چیست؟

**State** داده‌ای است که در طول اجرای Graph بین Nodeها منتقل می‌شود. هر Node می‌تواند State فعلی را بخواند و در صورت نیاز بخشی از آن را Update کند.

مثال بانکی:

```python
from typing import TypedDict


class TransactionState(TypedDict):
    transaction_id: str
    amount: float
    balance: float
    is_valid: bool
    status: str
```

یک State نمونه:

```python
state = {
    "transaction_id": "TX-100",
    "amount": 300.0,
    "balance": 1000.0,
    "is_valid": False,
    "status": "pending",
}
```

اتصال به دانش قبلی:

- از نظر نقش، State را می‌توان با داده‌ای مقایسه کرد که بین مراحل یک Use Case یا Workflow در Kotlin منتقل می‌شود.
- با این حال State در LangGraph صرفاً یک Kotlin data class نیست؛ LangGraph چرخه دریافت Update و اعمال آن را مدیریت می‌کند.
- `TypedDict` ساختار مورد انتظار Dictionary را برای Type Checker مشخص می‌کند؛ خودش Runtime Validation انجام نمی‌دهد.

### 3. Node چیست؟

**Node** یک تابع اجرایی در Graph است. معمولاً State فعلی را به‌عنوان ورودی دریافت می‌کند و یک Dictionary شامل تغییرات موردنظر برمی‌گرداند.

مثال اعتبارسنجی مبلغ:

```python
def validate_transaction(state: TransactionState) -> dict:
    is_valid = state["amount"] > 0
    return {"is_valid": is_valid}
```

این تابع فقط نتیجه اعتبارسنجی را برمی‌گرداند. خودش کل State را بازسازی نمی‌کند و در این مثال مقدار `balance` یا `status` را تغییر نمی‌دهد.

**Mental Model:**

- Node: محاسبه را انجام می‌دهد و Update پیشنهادی را برمی‌گرداند.
- Graph Runtime: خروجی Node را دریافت می‌کند و طبق قواعد State آن را اعمال می‌کند.

### 4. Partial State Update

اگر Node فقط این مقدار را برگرداند:

```python
{"status": "approved"}
```

منظور این نیست که کل State با یک Dictionary تک‌فیلدی جایگزین شود. در رفتار معمول StateGraph، این خروجی یک Update برای Key به نام `status` است و سایر Keyها حفظ می‌شوند.

مثال:

State قبل از Node:

```python
{
    "balance": 1000.0,
    "amount": 300.0,
    "is_valid": False,
    "status": "pending",
}
```

خروجی Node:

```python
{"is_valid": True}
```

State پس از اعمال Update:

```python
{
    "balance": 1000.0,
    "amount": 300.0,
    "is_valid": True,
    "status": "pending",
}
```

نکته: Node مقدار جدید را پیشنهاد می‌دهد؛ Graph Runtime مسئول اعمال آن روی State است.

### 5. ارتباط با Kotlin data class.copy()

در Kotlin معمولاً برای ساختن نسخه جدید از یک data class با تغییر چند Property از `copy()` استفاده می‌شود:

```kotlin
data class TransactionState(
    val balance: Double,
    val amount: Double,
    val isValid: Boolean,
    val status: String,
)

val updatedState = state.copy(
    isValid = true
)
```

از نظر نتیجه، این الگو به Partial Update در LangGraph نزدیک است:

- فیلدهای تغییرنکرده حفظ می‌شوند.
- فیلد مشخص‌شده مقدار جدید می‌گیرد.
- نسخه جدیدی از State در اختیار ادامه جریان قرار می‌گیرد.

تفاوت مسئولیت:

- در Kotlin، کد Application معمولاً خودش `copy()` را فراخوانی می‌کند.
- در LangGraph، Node یک Update برمی‌گرداند و Graph Runtime مدیریت اعمال آن را انجام می‌دهد.

### 6. Dictionary Unpacking با `**`

در Python، عملگر `**` در این Context محتویات یک Dictionary را به شکل Key/Value باز می‌کند.

```python
state = {
    "balance": 1000,
    "status": "pending",
}

update = {
    "status": "approved",
}

new_state = {
    **state,
    **update,
}
```

عبارت `**state` یعنی محتویات Dictionary اول را در Dictionary جدید قرار بده.

عبارت `**update` هم Key/Valueهای Dictionary دوم را وارد همان Dictionary می‌کند.

چون `update` بعد از `state` قرار گرفته است، مقدار آن برای Key تکراری `status` برنده می‌شود.

نتیجه:

```python
{
    "balance": 1000,
    "status": "approved",
}
```

این نمونه یک شبیه‌سازی آموزشی از Merge ساده است؛ نباید آن را کد داخلی LangGraph یا تضمین Deep Copy در نظر گرفت. LangGraph در Runtime خودش Updateها را طبق Schema و Reducerهای State اعمال می‌کند.

### 7. کاربردهای دیگر `**` در Python

#### ترکیب Configurationها

```python
default_config = {
    "timeout": 30,
    "retry": 3,
    "debug": False,
}

custom_config = {
    "timeout": 60,
    "debug": True,
}

config = {
    **default_config,
    **custom_config,
}
```

مقادیر تکراری از Dictionary آخر گرفته می‌شوند؛ در این مثال `timeout=60` و `debug=True`، اما `retry=3` حفظ می‌شود.

#### ارسال Dictionary به‌عنوان Keyword Arguments

```python
def create_transaction(amount: float, currency: str, status: str):
    print(amount, currency, status)


transaction = {
    "amount": 200,
    "currency": "EUR",
    "status": "pending",
}

create_transaction(**transaction)
```

این فراخوانی معادل زیر است:

```python
create_transaction(
    amount=200,
    currency="EUR",
    status="pending",
)
```

نام Keyها باید با پارامترهای تابع سازگار باشد؛ در غیر این صورت ممکن است `TypeError` رخ دهد.

#### دریافت Keyword Arguments متغیر با `**kwargs`

```python
def log_transaction(**kwargs):
    print(kwargs)


log_transaction(
    transaction_id="TX-100",
    amount=200,
    status="approved",
)
```

در بدنه تابع، `kwargs` یک Dictionary شامل آرگومان‌های نام‌دار دریافت‌شده است.

### 8. تفاوت `*` و `**`

| عملگر | کاربرد متداول | مثال |
|---|---|---|
| `*` | باز کردن عناصر Iterable مانند List و Tuple | `print(*[10, 20])` |
| `**` | باز کردن Key/Valueهای Dictionary | `function(**data)` |

مثال:

```python
numbers = [10, 20, 30]
print(*numbers)  # 10 20 30
```

در فراخوانی تابع، `**` کلیدها را به Keyword Arguments تبدیل می‌کند. تابع مقصد باید این آرگومان‌ها را بپذیرد.

### 9. یک Node چه زمانی State را Update می‌کند؟

دو Node متوالی:

```python
def node_a(state):
    return {"status": "processing"}


def node_b(state):
    return {"is_valid": True}
```

State اولیه:

```python
{
    "status": "pending",
    "is_valid": False,
}
```

بعد از اعمال خروجی Node اول، `status` برابر `processing` می‌شود. بعد از Node دوم، `is_valid` برابر `True` می‌شود. هر دو Key در State نهایی باقی می‌مانند.

این مثال در گفتگو پاسخ داده شد و کاربر نتیجه زیر را درست بیان کرد:

```python
{
    "status": "processing",
    "is_valid": True,
}
```

### 10. Reducer — آشنایی مقدماتی

در LangGraph هر State Key می‌تواند رفتار تجمیع یا Update مخصوص خود را از طریق **Reducer** داشته باشد.

رفتار پیش‌فرض برای یک Key معمولی، جایگزینی مقدار قبلی با مقدار جدید است. اما برای بعضی داده‌ها ممکن است بخواهیم مقادیر با هم ترکیب شوند؛ مثلاً به یک لیست پیام اضافه شود.

Reducerهای سفارشی هنوز در این Session پیاده‌سازی نشده‌اند و باید جداگانه آموزش داده شوند.

## Why It Matters

State مدل داده مشترک اجرای یک Workflow یا Agent است. اگر مشخص نباشد Node چه چیزی را می‌خواند، چه چیزی را برمی‌گرداند و Runtime چگونه Update را اعمال می‌کند، دنبال‌کردن جریان اجرا و Debug کردن رفتار Graph دشوار می‌شود.

در سیستم‌های Banking و Payment این موضوع اهمیت بیشتری دارد؛ زیرا باید مشخص باشد کدام مرحله فقط داده را بررسی می‌کند و کدام مرحله وضعیت یا نتیجه عملیات را تغییر می‌دهد.

## Connection to Existing Knowledge

- **Kotlin data class.copy():** از نظر نتیجه، Partial Update به ساختن نسخه جدید با تغییر چند Property نزدیک است؛ تفاوت در این است که LangGraph اعمال Update را در Runtime مدیریت می‌کند.
- **Kotlin Coroutines:** همان‌طور که Coroutineها در یک Workflow داده را بین مراحل منتقل می‌کنند، Nodeها نیز State مشترک Graph را دریافت می‌کنند؛ اما State management در LangGraph قرارداد مشخص خودش را دارد.
- **Clean Architecture / Use Case:** Node را می‌توان یک مرحله اجرایی کوچک در یک Use Case تصور کرد؛ منطق دامنه همچنان باید در مرز مناسب باقی بماند.
- **Python Dictionary:** `**mapping` محتویات Mapping را باز می‌کند و در Dictionary literal یا Function Call به کار می‌رود.
- **TypedDict:** شکل مورد انتظار State را برای Static Type Checking مستند می‌کند؛ Validation زمان اجرا نیست.

## Practical Examples

### مثال ۱ — اعتبارسنجی برداشت

```python
def validate_withdrawal(state: TransactionState) -> dict:
    if state["amount"] <= 0:
        return {"is_valid": False}

    if state["balance"] < state["amount"]:
        return {"is_valid": False}

    return {"is_valid": True}
```

این Node فقط نتیجه اعتبارسنجی را Update می‌کند. موجودی حساب را کم نمی‌کند و عملیات برداشت را اجرا نمی‌کند.

### مثال ۲ — Merge مفهومی State و Update

```python
state = {
    "balance": 1000.0,
    "amount": 300.0,
    "is_valid": False,
    "status": "pending",
}

update = {
    "is_valid": True,
}

new_state = {
    **state,
    **update,
}
```

این کد برای فهم Dictionary Unpacking و نتیجه Merge نوشته شده است؛ این کد به‌تنهایی اجرای LangGraph نیست.

### مثال ۳ — ساخت Graph واقعی (نمونه آموزشی ارائه‌شده)

```python
from typing import TypedDict

from langgraph.graph import StateGraph, START, END


class TransactionState(TypedDict):
    balance: float
    amount: float
    is_valid: bool
    status: str


def validate_transaction(state: TransactionState) -> dict:
    return {"is_valid": state["balance"] >= state["amount"]}


builder = StateGraph(TransactionState)
builder.add_node("validate", validate_transaction)
builder.add_edge(START, "validate")
builder.add_edge("validate", END)

graph = builder.compile()

result = graph.invoke({
    "balance": 1000.0,
    "amount": 300.0,
    "is_valid": False,
    "status": "pending",
})

print(result)
```

این نمونه در گفتگو ارائه شد، اما نصب وابستگی، اجرای واقعی، تست و خروجی Runtime از کاربر دریافت نشده است. بنابراین نباید آن را Implementation یا Test موفق ثبت کرد.

## Production Considerations

| موضوع | ملاحظه |
|---|---|
| State Schema | فیلدهای State باید روشن و متناسب با مراحل Graph تعریف شوند. |
| Partial Updates | Node فقط Keyهایی را برگرداند که واقعاً مسئول تغییر آن‌هاست. |
| Runtime Semantics | نباید رفتار ساده Dictionary Merge را با تمام رفتارهای LangGraph و Reducerها یکی دانست. |
| Reducers | برای Keyهایی با رفتار تجمیعی، Reducer مناسب و قابل تست تعریف شود. |
| Mutable Values | Merge سطحی به معنی Deep Copy نیست؛ مراقب List و Objectهای تو در تو باش. |
| Validation | `TypedDict` به‌تنهایی داده ورودی را در Runtime اعتبارسنجی نمی‌کند. |
| Side Effects | Nodeهای دارای اثر جانبی مانند برداشت یا Refund به کنترل Idempotency و Authorization نیاز دارند. |
| Observability | ورودی و Update هر Node، خطاها و مسیر اجرا باید قابل ردیابی باشند. |
| State Size | از نگهداری داده‌های غیرضروری یا بسیار حجیم در State پرهیز شود. |
| Persistence | Checkpointing و بازیابی State باید با نیازهای دوام و امنیت داده هماهنگ شود؛ این بخش هنوز در Session بررسی نشده است. |

## Common Mistakes

- تصور اینکه Dictionary برگشتی از Node الزاماً کل State را جایگزین می‌کند.
- تصور اینکه Node خودش State را به‌صورت مستقیم و in-place تغییر می‌دهد.
- یکی دانستن `**` با عملگر Update؛ `**` فقط Unpacking انجام می‌دهد.
- فراموش کردن اینکه در ترکیب Dictionaryها، مقدار آخر برای Key تکراری باقی می‌ماند.
- فرض اینکه `{**state, **update}` یک Deep Copy از تمام آبجکت‌های تو در تو می‌سازد.
- فرض اینکه `TypedDict` اعتبارسنجی Runtime انجام می‌دهد.
- تصور اینکه تغییر `is_valid` به معنی اجرای واقعی تراکنش است.
- اعتماد به کد نمونه بدون نصب، اجرا و تست آن.

## Exercises

### تمرین ۱ — نتیجه دو Node

دو Node به‌ترتیب `status` و `is_valid` را Update می‌کنند.

**وضعیت:** پاسخ کاربر درست بود.

### تمرین ۲ — حفظ فیلدهای بدون Update

در مثال بانکی، Node فقط `is_valid` را برمی‌گرداند.

**پاسخ کاربر:** مقدار `balance` تغییر نمی‌کند، چون در Dictionary خروجی Node فقط نتیجه Validation قرار دارد.

**Review:** درست است. دقیق‌تر اینکه Node یک Partial Update برمی‌گرداند و Runtime فقط Keyهای ارائه‌شده را Update می‌کند.

### تمرین ۳ — Dictionary Unpacking

برای دو Dictionary با Key تکراری، مقدار نهایی را با توجه به ترتیب `**first` و `**second` تشخیص بده.

**وضعیت:** گزینه B انتخاب شد: مقدار تکراری از Dictionary دوم می‌آید و Keyهای غیرتکراری Dictionary اول حفظ می‌شوند.

### تمرین‌های باقی‌مانده

- اجرای واقعی نمونه LangGraph در محیط Python
- بررسی State پس از هر Node در یک Graph واقعی
- تمرین Reducer و تفاوت Replace با Append/Merge
- یادگیری و پیاده‌سازی Edges و Conditional routing
- آشنایی عملی با Checkpointing و بازیابی اجرا

## My Answers and Review

### پاسخ درباره حفظ Balance

**پاسخ کاربر:**

«مبلغ عوض نمیشه چون داره dict برمیگردونه و توی اون فقط ولیدیشن داره تغییر میکنه»

**Review:**

درست است. خروجی Node فقط `is_valid` را مشخص می‌کند؛ پس `balance` و `amount` در State حفظ می‌شوند. نکته تکمیلی این است که Node مستقیماً State را mutate نمی‌کند؛ Graph Runtime خروجی آن را به‌عنوان Update اعمال می‌کند.

### پرسش درباره نحوه اعمال Update

کاربر خواست بداند Dictionary خروجی چطور واقعاً روی State اعمال می‌شود. ابتدا رفتار با الگوی زیر شبیه‌سازی شد:

```python
new_state = {
    **state,
    **update,
}
```

سپس توضیح داده شد که این فقط مدل ذهنی برای Merge ساده است؛ در LangGraph Runtime مسئول دریافت و اعمال Update است.

### ابهام درباره `**`

کاربر صریحاً اعلام کرد که `**state` و `**update` را هنوز درک نکرده است. بنابراین توضیح از سطح ساده‌تر شروع شد:

- `**state`: محتویات Dictionary را در Dictionary جدید باز می‌کند.
- `**update`: محتویات Dictionary دوم را نیز وارد می‌کند.
- اگر Key تکراری باشد، مقدار آخری باقی می‌ماند.

کاربر درخواست کرد کاربردهای دیگر `**` نیز توضیح داده شوند. موارد زیر معرفی شدند:
- ترکیب Dictionaryها
- Override کردن مقادیر تکراری
- ارسال Dictionary به‌عنوان Keyword Arguments در Function Call
- دریافت Keyword Arguments با `**kwargs`

**نکته آموزشی برای ادامه:** مفهوم `**` و مکانیزم اعمال State Update هنوز نیازمند تمرین و مشاهده اجرای واقعی است. از روی پاسخ‌های این Session نباید تسلط کامل یا Completion نتیجه‌گیری شود.

## Key Takeaways

- State داده مشترک Graph است که بین Nodeها منتقل می‌شود.
- Node State را می‌خواند و معمولاً فقط Partial Update برمی‌گرداند.
- Graph Runtime مسئول اعمال Update روی State است.
- از نظر نتیجه، این الگو به `data class.copy()` در Kotlin نزدیک است؛ اما مسئولیت اجرای آن متفاوت است.
- `**mapping` محتویات Dictionary را باز می‌کند؛ خودش عملگر Update نیست.
- در ترکیب Dictionaryها، مقدار آخر برای Key تکراری باقی می‌ماند.
- `**kwargs` آرگومان‌های نام‌دار متغیر را به‌صورت Dictionary دریافت می‌کند.
- مثال Merge با `{**state, **update}` یک مدل آموزشی است و نباید با تمام جزئیات داخلی LangGraph یکی دانسته شود.
- Session هنوز به پیاده‌سازی و تست واقعی نیاز دارد.

## Review Questions

1. State چه نقشی در اجرای یک Graph دارد؟
2. چرا Node معمولاً به‌جای برگرداندن کل State، فقط Partial Update برمی‌گرداند؟
3. چه بخشی خروجی Node را روی State اعمال می‌کند؟
4. تفاوت `state.copy(...)` در Kotlin با الگوی Update در LangGraph چیست؟
5. عبارت `{**first, **second}` در صورت تکرار Key چه نتیجه‌ای دارد؟
6. تفاوت استفاده از `**data` در Function Call با استفاده از آن در Dictionary Literal چیست؟
7. چرا `TypedDict` جایگزین Runtime Validation نیست؟
8. چرا Merge سطحی را نباید Deep Copy فرض کرد؟

## Session Status

- **Explained:** State، نقش Node، Partial Update، مقایسه با Kotlin `copy()` و کاربردهای اصلی Dictionary Unpacking توضیح داده شده‌اند.
- **Practiced:** چند مثال مفهومی State Update بررسی شدند؛ پاسخ‌های مربوط به حفظ فیلدهای بدون Update و Merge Dictionary درست بودند.
- **Implemented:** نمونه `StateGraph` ارائه شده، اما اجرای واقعی توسط کاربر تأیید نشده است.
- **Tested:** تست اجرایی انجام نشده است.
- **Pending:** درک عملی کامل `**` و State Update، Reducers، Edges، Conditional routing و Checkpointing.
- **Overall:** `IN_PROGRESS`.
- **Next:** ابتدا اجرای واقعی یک Graph کوچک و مشاهده State ورودی/خروجی Nodeها؛ سپس ادامه Edges و Conditional routing.

## Related Notes

- [[MOC_Phase_5_Workflows_Agents]]
- [[MOC_AI_Learning]]
- [[LangGraph]]
- [[LangChain]]
- [[Workflow vs Agent]]
- [[AI Agents]]
- [[Type Hints]]
- [[Session_37_workflow_vs_agent]]
- [[Session_38_langchain_fundamentals]]
