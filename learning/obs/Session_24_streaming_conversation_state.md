---
title: "Session 24 — Streaming & Conversation State"
session: 24
phase: "Phase 2 — LLM Engineering"
type: learning-session
status: in-progress
aliases:
  - "Session 24"
  - "Streaming & Conversation State"
moc: "[[MOC_Phase_2_LLM_Engineering]]"
prev: "[[Session_23_direct_llm_apis]]"
next: "[[Session_25_prompt_engineering]]"
tags:
  - ai-learning
  - session
  - streaming
  - sse
  - conversation-state
  - context-window
  - token-budgeting
  - fastapi
---

# Session 24 — Streaming & Conversation State

## Learning Objectives

- درک [[Streaming & SSE|Streaming]] و بهبود [[Latency & Cost|Time to First Token]] (TTFT) در اپلیکیشن‌های چت
- آشنایی با [[Streaming & SSE|SSE]] (Server-Sent Events) و مقایسه آن با HTTP معمولی و [[HTTP & REST|WebSocket]]
- پیاده‌سازی Streaming در [[FastAPI]] با `StreamingResponse` و [[Asyncio|Async Generator]] (`async def` + `yield`)
- درک [[Context Window|Conversation State]] و چرایی ارسال تاریخچه مکالمه (`messages`) در هر درخواست
- شناخت سه روش مدیریت [[Context Window]]: [[Context Window|Truncation]]، Summarization و Context Compaction
- درک [[Tokens|Token Budgeting]] و ملاحظات Production در Streaming و مدیریت تاریخچه

## Concepts

### 1. Streaming و Time to First Token (TTFT)

در حالت عادی (Without Streaming)، کلاینت باید منتظر بماند تا تمام پاسخ تولید شود (مثلاً ۸ ثانیه). در حالت Streaming، پاسخ به‌تدریج به کلاینت ارسال می‌شود و کاربر پس از چند صد میلی‌ثانیه اولین بخش پاسخ را می‌بیند.
- **نکته کلیدی:** Streaming الزاماً زمان تولید کل پاسخ را کاهش نمی‌دهد؛ بلکه **Time to First Token (TTFT)** و تجربه کاربری را بهبود می‌دهد.

### 2. SSE (Server-Sent Events)

روشی برای ارسال تدریجی رویدادها از سرور به کلاینت روی یک اتصال HTTP. هر رویداد با یک خط خالی (`\n\n`) جدا می‌شود:

```text
data: Hello

data: Javid

data: !

data: [DONE]
```

| روش | کاربرد |
| --- | --- |
| HTTP معمولی | دریافت پاسخ کامل |
| [[Streaming & SSE\|SSE]] | ارسال تدریجی داده از سرور به کلاینت (مناسب چت‌بات) |
| [[HTTP & REST\|WebSocket]] | ارتباط دوطرفه و مداوم |

### 3. Conversation State

مدل‌های زبانی به‌صورت پیش‌فرض حافظه دائمی از درخواست‌های قبلی ندارند؛ بنابراین باید تاریخچه مکالمه (`messages` با نقش‌های `user` و `assistant`) را همراه درخواست ارسال کنیم.
- **تفاوت History و Memory:** تاریخچه مکالمه شامل پیام‌های قبلی است؛ حافظه (Memory) می‌تواند اطلاعات منتخب و خلاصه‌شده‌ای باشد که برای استفاده‌های بعدی نگهداری می‌شود.
- **معماری پیشنهادی:**

```text
Android Client → FastAPI Endpoint → Conversation Service (Load History + Manage Context Window) → LLM Client → LLM Provider → Streaming Response → Android UI
```

در سیستم واقعی تاریخچه می‌تواند در [[PostgreSQL]] ذخیره شود.

### 4. سه روش مدیریت Context Window

اگر کل تاریخچه یک مکالمه طولانی (مثلاً ۵۰۰ پیام) را در هر درخواست بفرستیم، مصرف توکن، هزینه و زمان پردازش بالا می‌رود و ممکن است از Context Window عبور کنیم:

1. **Truncation:** حذف پیام‌های قدیمی‌تر و نگه داشتن آخرین پیام‌ها (`messages[-max_messages:]`). ساده است اما ممکن است اطلاعات مهم ابتدای گفتگو را حذف کند و در Production باید مراقب بود پیام‌های وابسته یا چندمرحله‌ای ابزارها ناقص حذف نشوند.
2. **Summarization:** تبدیل پیام‌های قدیمی به خلاصه و ارسال ساختار:
   `System Instructions + Conversation Summary + Recent Messages + New User Message`.
   مزیت: حفظ اطلاعات مهم با توکن کمتر؛ ریسک: از دست رفتن جزئیات و نیاز به کنترل کیفیت و هزینه خلاصه‌سازی.
3. **Context Compaction:** تبدیل تاریخچه طولانی به یک نمایش فشرده‌تر شامل خلاصه مکالمه، اطلاعات مهم کاربر، تصمیم‌های قبلی، پیام‌های اخیر و وضعیت فعلی کار. Summarization می‌تواند یکی از روش‌های پیاده‌سازی Compaction باشد.

### 5. Token Budgeting

تخصیص مشخص ظرفیت توکن مدل به هر بخش از درخواست (مثال فرضی برای مدل ۱۶٬۰۰۰ توکنی):

| بخش | بودجه توکن (مثال) |
| --- | --- |
| System Instructions | ۱٬۰۰۰ |
| Conversation Summary | ۲٬۰۰۰ |
| Recent History | ۶٬۰۰۰ |
| New User Message | ۱٬۰۰۰ |
| Reserved Output | ۴٬۰۰۰ |
| حاشیه اطمینان | ۲٬۰۰۰ |
| **مجموع** | **۱۶٬۰۰۰** |

- فقط توکن‌های پیام کاربر مهم نیستند؛ دستورالعمل‌ها، تاریخچه، خروجی ابزارها و فضای رزروشده برای Output هم باید حساب شوند.
- برخی مدل‌ها محدودیت جداگانه برای Input و Output دارند.
- برای شمارش دقیق باید از Tokenizer همان مدل یا قابلیت شمارش توکن Provider استفاده کرد؛ شمارش کلمات یا کاراکترها دقیق نیست.

## Why It Matters

در یک اپلیکیشن چت واقعی (مثل کلاینت [[Kotlin|Android]])، بدون Streaming کاربر با تأخیر چندثانیه‌ای مواجه می‌شود و بدون مدیریت Conversation State و [[Tokens|Token Budgeting]]، گفتگو یا حافظه ندارد یا خیلی زود دچار خطای Context Overflow و افزایش شدید هزینه می‌شود.

## Connection to Existing Knowledge

- نگهداری `messages` مفهومی شبیه مدیریت UI/App State در [[Kotlin|Android]] دارد، با این تفاوت که باید به قالب پیام‌های قابل‌فهم برای مدل تبدیل شود.
- در کلاینت [[Kotlin|Android]] می‌توان جریان SSE را با یک HTTP streaming client خواند و UI را به‌تدریج به‌روزرسانی کرد.
- تمرین این جلسه از `MockLLMClient` جداگانه استفاده می‌کند تا دقیقاً مطابق معماری [[Session_23_direct_llm_apis]] بعداً با Provider واقعی جایگزین شود.

## Practical Examples

### پیاده‌سازی Streaming با FastAPI و Async Generator

```bash
uv add fastapi uvicorn
```

```python
import asyncio

from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()


async def generate_response():
    chunks = [
        "Hello",
        " Javid",
        ", welcome",
        " to AI Engineering!",
    ]

    for chunk in chunks:
        yield f"data: {chunk}\n\n"

        await asyncio.sleep(0.5)

    yield "data: [DONE]\n\n"


@app.get("/chat/stream")
async def stream_chat():
    return StreamingResponse(
        generate_response(),
        media_type="text/event-stream",
    )
```

> **نکته Production (قالب SSE):** طبق استاندارد SSE، یک فاصله (space) بلافاصله بعد از `data:` توسط کلاینت حذف می‌شود و وجود `\n` خام داخل `chunk` فریم‌بندی SSE را می‌شکند. بنابراین در محیط Production باید payload را با JSON کدگذاری کرد (مثلاً `yield f"data: {json.dumps({'delta': chunk})}\n\n"`).

اجرا و تست با `curl -N` (بدون بافر کردن خروجی):

```bash
uv run uvicorn main:app --reload
curl -N http://localhost:8000/chat/stream
```

### ساختار `messages` و تابع `truncate_history`

```python
messages = [
    {"role": "user", "content": "My name is Javid."},
    {"role": "assistant", "content": "Nice to meet you!"},
    {"role": "user", "content": "What is my name?"},
]


def truncate_history(
    messages: list[dict[str, str]],
    max_messages: int,
) -> list[dict[str, str]]:
    if max_messages <= 0:
        return []  # در پایتون messages[-0:] معادل messages[0:] است و کل لیست را برمی‌گرداند
    return messages[-max_messages:]


history = truncate_history(messages, max_messages=10)
```

## Production Considerations

- **Streaming:**
  - مدیریت قطع شدن اتصال کلاینت (Cancel کردن عملیات و جلوگیری از ادامه تولید بی‌دلیل توسط Provider).
  - مدیریت خطای Provider در میانه پاسخ، تنظیم Timeout، ارسال رویداد خطا با قرارداد مشخص و علامت‌گذاری پایان موفق پاسخ (`[DONE]`).
- **Conversation State:**
  - ذخیره پایدار پیام‌ها (مثلاً در [[PostgreSQL]])، جداسازی مکالمات کاربران و جلوگیری از دسترسی به تاریخچه کاربران دیگر.
  - مدیریت درخواست‌های هم‌زمان برای یک مکالمه واحد.
- **Context Management:**
  - کنترل دقیق محدودیت توکن، جلوگیری از حذف پیام‌های ضروری یا ساختارهای ناقص، و کنترل هزینه Summarization.

## Common Mistakes

- تصور اینکه Streaming کل زمان تولید پاسخ را کم می‌کند (در حالی که TTFT را بهبود می‌دهد).
- تخمین زدن توکن‌ها با تعداد کلمات یا کاراکترها به جای Tokenizer مدل یا API شمارش توکن Provider.
- فراموش کردن رزرو ظرفیت توکن برای خروجی مدل (`Reserved Output`) و System Instructions.
- ادامه دادن تولید پاسخ در سرور پس از قطع شدن اتصال کلاینت.
- یکسان پنداشتن تاریخچه مکالمه (History) با حافظه دائمی (Memory).

## Exercises

پروژه تمرین مستقل در مخزن: `docs/learning/exercises/session-24-streaming-conversation-state/`

```text
docs/learning/exercises/session-24-streaming-conversation-state/
├── main.py
├── test_main.py
└── README.md
```

شامل: `StreamingResponse`، SSE، `AsyncGenerator`، `ConversationStore`، جداسازی conversationها، `truncate_history`، `MockLLMClient` و تست‌های [[pytest]].

## My Answers and Review

- پس از تدریس مفاهیم، کاربر درخواست کرد در Git یک پوشه اختصاصی برای تمرین‌ها و زیرپوشه مستقل برای Session 24 ایجاد و تمرین پیاده‌سازی شود، و سپس مسیر دقیق آن را جویا شد.
- منتور تمرین را در `docs/learning/exercises/session-24-streaming-conversation-state/` (`main.py`، `test_main.py`، `README.md`) ایجاد کرد.
- **Status:** در این گفتگو صراحتاً ذکر شده که Session 24 هنوز `COMPLETED` نیست و تعمیق بخش‌های Streaming، قطع اتصال/خطا/لغو درخواست و اتصال به Provider واقعی باقی مانده است.

## Key Takeaways

- SSE همراه با `StreamingResponse` و [[Asyncio|Async Generator]] در [[FastAPI]] انتخاب مناسبی برای نمایش تدریجی پاسخ چت‌بات و بهبود TTFT است.
- چون [[LLM]] بدون حافظه است، مدیریت Conversation State و کنترل Context Window از طریق Truncation، Summarization، Context Compaction و [[Tokens|Token Budgeting]] ضروری است.
- در Production باید قطع اتصال کلاینت، خطای میانه stream، جداسازی تاریخچه کاربران و شمارش واقعی توکن‌ها را مدیریت کرد.

## Review Questions

1. تفاوت SSE با HTTP معمولی و [[HTTP & REST|WebSocket]] چیست و چرا برای چت‌بات مناسب است؟
2. `yield` داخل یک تابع `async def` چه نقشی در `StreamingResponse` دارد؟
3. تفاوت Truncation، Summarization و Context Compaction چیست و هرکدام چه مزایا و محدودیت‌هایی دارند؟
4. چرا هنگام Token Budgeting نباید فقط توکن‌های پیام کاربر را بشماریم؟

## Related Notes

- [[MOC_Phase_2_LLM_Engineering]]

- [[Session_22_llm_mental_model]]
- [[Session_23_direct_llm_apis]]
- [[Session_25_prompt_engineering]]
