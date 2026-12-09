---
title: "Session 38 — LangChain Fundamentals"
session: 38
phase: "Phase 5 — AI Workflows & Agents"
type: learning-session
status: in-progress
aliases:
  - "Session 38"
  - "LangChain Fundamentals"
moc: "[[MOC_Phase_5_Workflows_Agents]]"
prev: "[[Session_37_workflow_vs_agent]]"
next: "[[Session_39_langgraph_fundamentals]]"
tags:
  - ai-learning
  - session
  - langchain
  - llm-orchestration
  - runnable
  - prompt-template
  - retriever
  - tools
  - phase-5
---

# Session 38 — LangChain Fundamentals

## Learning Objectives

- درک مسئله‌ای که LangChain برای آن طراحی شده و جایگاه آن در معماری برنامه‌های LLM
- شناخت مفهوم **Runnable** و نحوه اتصال اجزای پردازش
- استفاده از **Prompt Templates** برای ساخت Promptهای قابل استفاده مجدد
- آشنایی با Model Integrations، Document Abstractions و Retrievers
- شناخت نحوه تعریف و اتصال Tools
- آشنایی با Structured Output integration
- تشخیص زمان مناسب استفاده از LangChain در برابر پیاده‌سازی مستقیم با Provider SDK

> ترتیب و دامنه این Session بر اساس `docs/learning/SESSION_GUIDE.md` تعیین شده است. وضعیت هر مبحث فقط پس از توضیح، تمرین و بررسی شواهد واقعی به‌روزرسانی می‌شود.

## Concepts

### 1. LangChain چیست؟

**LangChain** یک Framework برای ساخت برنامه‌های مبتنی بر LLM است که اجزایی مانند Prompt، Model، Retriever و Tool را با قراردادها و Interfaceهای مشترک به یکدیگر متصل می‌کند.

هدف استفاده از Framework نباید صرفاً کوتاه‌تر شدن کد باشد. باید بررسی کنیم آیا abstractionهای آن واقعاً پیچیدگی Integration و Composition را کاهش می‌دهند یا فقط یک لایه غیرضروری به سیستم اضافه می‌کنند.

**وضعیت:** `Explained` — نقش LangChain به‌عنوان Framework برای اتصال اجزای LLM و ضرورت ارزیابی ارزش واقعی abstraction توضیح داده شد.

### 2. Runnable

**Runnable** یک abstraction برای نمایش واحدی از عملیات قابل اجرا و اتصال چند عملیات به یکدیگر است.

مواردی که باید در این Session بررسی شوند:

- قرارداد ورودی و خروجی Runnable
- اجرای یک Runnable
- اتصال چند Runnable با استفاده از Composition
- تفاوت اجرای ترتیبی و اجرای موازی در APIهای مربوط
- نحوه عبور داده از یک مرحله به مرحله بعد

**وضعیت:** `Explained` در سطح مقدماتی — Runnable به‌عنوان قرارداد مشترک برای اجزای قابل اجرا معرفی شد. ترکیب اجزا با LCEL و عملگر `|` توضیح داده شد. بررسی کامل متدها و اجرای عملی هنوز باقی است.

### 3. Prompt Templates

**Prompt Template** قالبی پارامتری برای ساخت Prompt است؛ به‌جای قرار دادن مقادیر متغیر به‌صورت دستی در String، ورودی‌ها به Template داده می‌شوند.

مواردی که باید تمرین شوند:

- تعریف Template
- مشخص کردن متغیرهای ورودی
- ساخت Prompt از روی مقادیر واقعی
- مدیریت ورودی‌های ناقص یا نامعتبر
- جداسازی دستورهای ثابت از داده‌های ورودی کاربر

**وضعیت:** `Explained` در سطح مقدماتی — نقش Prompt Template و عبور ورودی‌های پارامتری معرفی شد؛ تمرین و اجرای مستقل هنوز باقی است.

### 4. Model Integrations

Model Integration لایه اتصال Framework به Provider یا مدل است.

مواردی که باید بررسی شوند:

- اتصال به Chat Model
- تنظیمات مدل و پارامترهای درخواست
- ورودی و خروجی استاندارد
- مدیریت خطاهای Provider
- Timeout و محدودیت‌های عملیاتی
- تفاوت abstraction مدل در Framework با فراخوانی مستقیم SDK

**وضعیت:** `Explained` در سطح مقدماتی — Model به‌عنوان یک Component در زنجیره معرفی شد. نمونه اتصال `ChatOpenAI` به Pipeline ارائه شد؛ اجرای واقعی و بررسی خطاها هنوز تأیید نشده است.

### 5. Document Abstractions و Retrievers

در LangChain، Document abstraction برای نمایش محتوا به همراه Metadata استفاده می‌شود.

**Retriever** مؤلفه‌ای است که بر اساس یک Query، اسناد مرتبط را برمی‌گرداند. Retriever لزوماً خودش Vector Database نیست؛ می‌تواند پشت یک Interface مشترک، از منابع بازیابی متفاوت استفاده کند.

اتصال به دانش قبلی:

- در RAGهای قبلی، سندها، Chunkها و Metadata را طراحی کرده‌ایم.
- Retriever را باید به‌عنوان لایه‌ای برای دریافت اسناد مرتبط از منبع داده در نظر گرفت، نه جایگزین منطق Indexing یا پایگاه داده.
- انتخاب Retriever نباید باعث نادیده گرفتن Tenant Filtering و Document-level Authorization شود.

**وضعیت:** نیازمند توضیح و تمرین.

### 6. Tools

Tool یک قابلیت اجرایی از سمت Application است که مدل می‌تواند در محدوده قرارداد تعریف‌شده درخواست اجرای آن را بدهد.

مواردی که باید بررسی شوند:

- تعریف Tool و Schema ورودی
- اتصال Tool به Model یا Agent
- چرخه درخواست Tool و دریافت نتیجه
- اعتبارسنجی ورودی Tool
- تفکیک تصمیم مدل از اجرای واقعی عملیات در Application

اتصال به Session 37:

- Agent می‌تواند انتخاب کند کدام Tool مجاز را درخواست کند.
- Application همچنان مسئول Authorization، Timeout، Retry Limit و اجرای امن Tool است.
- Toolهای دارای Side Effect مانند Refund نباید صرفاً با خروجی مدل اجرا شوند.

**وضعیت:** نیازمند پیاده‌سازی و Review.

### 7. Structured Output Integration

Structured Output برای دریافت خروجی با ساختار مشخص، مانند JSON مطابق Schema، استفاده می‌شود.

مواردی که باید بررسی شوند:

- تعریف Schema خروجی
- اتصال Schema به Model
- تبدیل و اعتبارسنجی خروجی
- رفتار سیستم در برابر خروجی نامعتبر
- تفاوت تضمین‌های Provider با Validation سمت Application

اتصال به مباحث قبلی:

- Pydantic مرز Validation در Application را فراهم می‌کند.
- حتی در صورت استفاده از Structured Output، نباید داده مدل را بدون بررسی وارد Business Logic کرد.

**وضعیت:** نیازمند بررسی عملی.

### 8. چه زمانی LangChain و چه زمانی Direct SDK؟

این تصمیم باید بر اساس نیاز واقعی پروژه گرفته شود.

موارد ارزیابی:

- تعداد و پیچیدگی Integrationها
- نیاز به Composition و قابلیت استفاده مجدد
- میزان کنترل موردنیاز روی Request و Response
- شفافیت Error Handling و Observability
- وابستگی به Framework و هزینه نگهداری
- امکان پیاده‌سازی ساده‌تر با Provider SDK

**اصل تصمیم‌گیری:** اگر abstractionهای Framework ارزش عملی ایجاد نکنند، استفاده مستقیم از SDK می‌تواند ساده‌تر و قابل‌کنترل‌تر باشد.

**وضعیت:** نیازمند مقایسه و تصمیم‌گیری با یک مثال واقعی.

## Why It Matters

در پروژه‌های AI، با افزایش تعداد اجزای LLM، Prompt، Retriever و Tool، اتصال و مدیریت جریان داده می‌تواند پیچیده شود.

Frameworkهایی مانند LangChain تلاش می‌کنند قراردادهای مشترکی برای Composition فراهم کنند؛ اما در Production باید هزینه abstraction، وابستگی نسخه‌ای، رفتار خطاها و قابلیت مشاهده‌پذیری نیز بررسی شود.

هدف این Session یادگیری APIها به‌صورت حفظی نیست؛ هدف این است که بتوانیم با توجه به نیاز سیستم، بین LangChain و Direct SDK انتخاب مهندسی انجام دهیم.

## Connection to Existing Knowledge

- **Kotlin Interfaces / Protocol:** قرارداد مشترک Runnable و اجزای مشابه را می‌توان از نظر ذهنی با Interfaceها و Protocolهای زبان‌های آشنا مقایسه کرد؛ اما رفتار و جزئیات اجرای هر API باید جداگانه بررسی شود.
- **Clean Architecture:** Framework نباید مالک Business Ruleهای دامنه شود. منطق اصلی برنامه باید تا حد امکان از جزئیات Provider و Framework مستقل بماند.
- **Hilt / Dependency Injection:** Model، Retriever و Tool را می‌توان به‌عنوان وابستگی‌هایی دید که در Composition Root به اجزای برنامه متصل می‌شوند.
- **RAG:** Document و Retriever به مفاهیم Chunk، Metadata، Embedding و Retrieval که قبلاً بررسی شده‌اند متصل هستند.
- **Pydantic:** Structured Output همچنان به Validation در مرز Application نیاز دارد.
- **Session 37 — Workflow vs Agent:** LangChain ابزارهای Integration و Composition می‌دهد؛ اما انتخاب Workflow یا Agent و مرزهای امنیتی Application همچنان تصمیم معماری هستند.

## Practical Examples

### 1. اولین Runnable Pipeline — نمونه ارائه‌شده

برای شروع کدنویسی، ساختار پروژه زیر پیشنهاد شد:

```text
session-38/
├── main.py
├── pyproject.toml
└── .env
```

نصب وابستگی‌ها با `uv`:

```bash
uv init
uv add langchain-openai python-dotenv
```

محتوای فایل `.env`:

```env
OPENAI_API_KEY=your_api_key
OPENAI_MODEL=gpt-4.1-mini
```

فایل `.env` باید در `.gitignore` قرار بگیرد و نباید وارد Git شود.

نمونه `main.py` ارائه‌شده:

```python
import os

from dotenv import load_dotenv
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI

load_dotenv()

model = ChatOpenAI(
    model=os.environ["OPENAI_MODEL"],
    temperature=0,
    timeout=30,
    max_retries=2,
)

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a professional Python instructor."),
    ("human", "Explain {topic} in Persian with one practical example."),
])

output_parser = StrOutputParser()

chain = prompt | model | output_parser


def main() -> None:
    result = chain.invoke({
        "topic": "Python AsyncIO"
    })

    print(result)


if __name__ == "__main__":
    main()
```

این کد یک نمونه آموزشی برای اتصال سه Component است:

```text
Input
  ↓
ChatPromptTemplate
  ↓
ChatOpenAI
  ↓
StrOutputParser
  ↓
Final string
```

جریان نوع داده در این Pipeline:

- ورودی Chain: یک Dictionary شامل مقدار `topic`
- خروجی Prompt: یک PromptValue شامل پیام‌های ساخته‌شده
- خروجی Chat Model: یک `AIMessage`
- خروجی `StrOutputParser`: یک `str`

ترکیب با عملگر `|` یک زنجیره از Runnableها می‌سازد؛ خروجی هر مرحله به ورودی مرحله بعد منتقل می‌شود.

### 2. بررسی جداگانه خروجی هر Component

کد بررسی پیشنهادی:

```python
prompt_result = prompt.invoke({"topic": "AsyncIO"})
print(type(prompt_result))

model_result = model.invoke(prompt_result)
print(type(model_result))

final_result = output_parser.invoke(model_result)
print(type(final_result))
```

**وضعیت:** کد و دستور اجرا ارائه شده‌اند؛ هنوز از کاربر خروجی اجرای واقعی دریافت نشده است. بنابراین اجرای موفق، نصب وابستگی‌ها یا صحت Runtime تأیید نشده‌اند.

### 3. Model replacement و Loose Coupling

Pipeline زیر:

```python
chain = prompt | model | output_parser
```

از نظر طراحی امکان می‌دهد Model Component با پیاده‌سازی سازگار دیگری جایگزین شود، بدون آنکه الزاماً کل Pipeline بازنویسی شود.

این ویژگی به مفهوم **Loose Coupling** نزدیک است: اجزا به قرارداد مشترک وابسته‌اند، نه جزئیات پیاده‌سازی داخلی یکدیگر.

با این حال جایگزینی Provider تضمین‌کننده سازگاری کامل نیست. تفاوت در قابلیت‌ها، پارامترها، Tool Calling، Structured Output، خطاها و شکل خروجی ممکن است به تغییر Adapter یا تنظیمات نیاز داشته باشد.

**وضعیت:** مفهوم توضیح داده شد؛ تعویض واقعی Provider هنوز پیاده‌سازی نشده است.

### پیاده‌سازی‌های باقی‌مانده در Session

- بررسی کامل متدهای Runnable مانند `invoke`, `ainvoke`, `batch`, `stream`
- یک Prompt Template مستقل با ورودی اعتبارسنجی‌شده
- Composition چند Runnable و بررسی ورودی/خروجی هر مرحله
- اتصال یک Retriever به جریان پردازش
- تعریف و اجرای یک Tool با ورودی اعتبارسنجی‌شده
- دریافت Structured Output و مدیریت Validation Failure
- مقایسه یک جریان ساده LangChain با Direct SDK

**وضعیت موارد بالا:** Pending — تا زمان ثبت کد، اجرا و Review.

## Production Considerations

| موضوع | ملاحظه |
| --- | --- |
| Framework Coupling | منطق دامنه را به APIهای LangChain وابسته نکن؛ مرز Adapter را حفظ کن. |
| Provider Failures | خطاهای Provider باید به خطاهای قابل مدیریت در Application تبدیل شوند. |
| Timeout / Retry | برای فراخوانی مدل و Tool، Timeout و Retry محدود و متناسب با نوع عملیات تعریف کن. |
| Input Validation | ورودی Prompt و Tool باید در مرز Application اعتبارسنجی شود. |
| Structured Output | خروجی مدل را قبل از ورود به Business Logic اعتبارسنجی کن. |
| Authorization | در دسترسی Retriever به اسناد، Tenant و مجوزهای کاربر باید اعمال شوند. |
| Observability | Latency، Token Usage، Cost، خطاها و مراحل اجرای زنجیره قابل ردیابی باشند. |
| Performance | تعداد مراحل و فراخوانی‌های غیرضروری مدل را کاهش بده؛ اجرای موازی فقط برای عملیات مستقل مناسب است. |
| Versioning | نسخه LangChain و Integrationهای Provider را کنترل و تغییرات ناسازگار را تست کن. |
| Maintainability | از abstractionهای غیرضروری و زنجیره‌های بیش از حد پیچیده پرهیز کن. |

## Common Mistakes

- استفاده از LangChain بدون داشتن مسئله مشخصی که Framework حل کند.
- فرض اینکه LangChain جایگزین کامل Provider SDK یا معماری Application است.
- قرار دادن Business Logic داخل Prompt یا Framework Chain.
- اعتماد به خروجی مدل بدون Validation.
- دسترسی دادن به Retriever بدون اعمال Tenant و Document-level Authorization.
- فرض اینکه تعریف Tool به معنی امن بودن اجرای آن است.
- نادیده گرفتن Timeout، Retry، Cost و Observability در زنجیره‌های چندمرحله‌ای.
- استفاده از اجرای موازی برای عملیات وابسته به یکدیگر.

## Exercises

### تمرین ۱ — Prompt Template

یک Prompt Template برای تحلیل وضعیت یک تراکنش تعریف کن.

ورودی‌ها:
- `transaction_status`
- `failure_reason`

خروجی مورد انتظار: توضیح کوتاه و ساختاریافته برای کاربر؛ مدل نباید وضعیت تراکنش را حدس بزند یا اطلاعاتی خارج از ورودی بسازد.

**وضعیت:** Pending.

### تمرین ۲ — Runnable Composition

یک جریان ساده بساز که Prompt را از ورودی دریافت کند، آن را به Model بدهد و خروجی را برگرداند.

در Review باید دقیقاً مشخص شود:
- ورودی هر مرحله چیست؟
- خروجی هر مرحله چیست؟
- داده چگونه بین مراحل منتقل می‌شود؟
- خطا در کدام مرز مدیریت می‌شود؟

**وضعیت:** Pending.

### تمرین ۳ — Retriever

یک Retriever را به یک Query متصل کن و اسناد بازیابی‌شده را همراه Metadata بررسی کن.

در Review باید Tenant Filtering و مجوز دسترسی به اسناد هم لحاظ شوند.

**وضعیت:** Pending.

### تمرین ۴ — Tool و Structured Output

یک Tool فقط‌خواندنی برای بررسی وضعیت تراکنش تعریف کن و خروجی ساختاریافته را اعتبارسنجی کن.

در این تمرین عملیات دارای Side Effect مانند Refund اجرا نشود.

**وضعیت:** Pending.

### تمرین ۵ — LangChain در برابر Direct SDK

یک قابلیت ساده را با LangChain و Direct SDK مقایسه کن.

معیارهای Review:
- پیچیدگی کد
- کنترل Request و Response
- مدیریت خطا
- تست‌پذیری
- Observability
- وابستگی و هزینه نگهداری

**وضعیت:** Pending.

## My Answers and Review

### پرسش مفهومی — جایگزینی Model در Pipeline

**پرسش:** اگر Model از OpenAI به Anthropic تغییر کند، در معماری مبتنی بر Runnable چه مزیتی داریم؟

**پاسخ کاربر:** «گزینه ۲» — فقط Component مربوط به Model را جایگزین می‌کنیم.

**Review:** پاسخ از نظر مفهوم Composition و Loose Coupling درست است. قرارداد مشترک Runnable کمک می‌کند ساختار کلی Pipeline حفظ شود؛ اما باید سازگاری قابلیت‌ها، پارامترها، Tool Calling، Structured Output و خروجی Provider جدید بررسی شود. تعویض Model همیشه بدون تغییر Adapter یا تنظیمات نیست.

### پرسش ارتباط با دانش قبلی

**پرسش:** این مفهوم در Kotlin به کدام مورد نزدیک‌تر است؟

**وضعیت:** پاسخ هنوز ثبت نشده است.

### وضعیت پاسخ‌ها و پیاده‌سازی

- پاسخ مفهومی Model replacement: داده شده و Review شده است.
- تمرین‌های کدنویسی: هنوز پاسخ یا خروجی اجرایی از کاربر دریافت نشده است.
- Code Review: انجام نشده است.
- Runtime Verification: انجام نشده است.
- Test Results: ثبت نشده است.

## Key Takeaways

- LangChain یک Framework برای اتصال و Composition اجزای برنامه‌های LLM است.
- Runnable، Prompt Template، Model، Retriever، Document و Tool از مفاهیم اصلی این Session هستند.
- Structured Output جایگزین Validation سمت Application نیست.
- LangChain جایگزین Business Logic، Authorization یا کنترل‌های Production نمی‌شود.
- استفاده از Framework باید با ارزش عملی آن توجیه شود؛ Direct SDK برای جریان‌های ساده می‌تواند انتخاب مناسب‌تری باشد.
- نمایش کد یا آشنایی با API به معنی تسلط یا تکمیل Session نیست.

## Review Questions

1. چه مسئله‌ای را Runnable حل می‌کند و چه تفاوتی با فراخوانی مستقیم یک تابع دارد؟
2. در یک Composition چندمرحله‌ای، چطور نوع و شکل داده ورودی و خروجی هر مرحله را کنترل می‌کنی؟
3. چرا Retriever را نباید با Vector Database یکی دانست؟
4. چه مرزی بین Tool Call درخواستی مدل و اجرای Tool در Application وجود دارد؟
5. چرا Structured Output همچنان به Validation سمت Application نیاز دارد؟
6. چه شرایطی استفاده از Direct SDK را نسبت به LangChain منطقی‌تر می‌کند؟
7. در یک RAG چندمستاجری، مجوز دسترسی به اسناد باید در کدام لایه enforce شود؟

## Session Status

- **Explained:** بخشی از مباحث مقدماتی شامل نقش LangChain، Runnable، LCEL، Prompt/Model/Parser و Loose Coupling توضیح داده شده است؛ Lifecycle کامل APIها و سایر موضوعات Session باقی است.
- **Practiced:** یک پرسش مفهومی درباره تعویض Model پاسخ داده و Review شده است؛ تمرین عملی هنوز انجام/Review نشده است.
- **Implemented:** کد نمونه ارائه شده، اما اجرای آن توسط کاربر تأیید نشده است.
- **Tested:** انجام‌نشده؛ خروجی تست ثبت نشده است.
- **Overall:** `IN_PROGRESS`.
- **Next:** اجرای نمونه `main.py`، ثبت خروجی `type()` در هر مرحله و پاسخ به پرسش ارتباط Runnable با Kotlin Interface/Dependency Injection.

## Related Notes

- [[MOC_Phase_5_Workflows_Agents]]
- [[MOC_AI_Learning]]
- [[LangChain]]
- [[AI Agents]]
- [[Tool Calling]]
- [[Structured Outputs]]
- [[Session_37_workflow_vs_agent]]
- [[Session_39_langgraph_fundamentals]]
