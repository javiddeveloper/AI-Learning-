---
title: "Session 08 — Async Python & asyncio"
session: 8
phase: "Phase 1 — Python & Backend"
type: learning-session
status: practicing
aliases:
  - "Session 08"
  - "Async Python & asyncio"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_07_exceptions_context_managers_decorators_config]]"
next: "[[Session_09_http_rest]]"
tags:
  - ai-learning
  - session
  - python
  - asyncio
  - concurrency
  - event-loop
  - threading
  - multiprocessing
  - gil
  - backend
---

# Session 08 — Async Python & asyncio

## Learning Objectives

- درک مدل ذهنی [[Asyncio|Async/Await]]، [[Asyncio|Coroutine]] و [[Asyncio|Event Loop]] در asyncio
- تفکیک عملیات Blocking (مثل `time.sleep`) از Non-blocking (مثل `await asyncio.sleep`)
- مقایسه اجرای Sequential با Concurrent با استفاده از `asyncio.gather` و `asyncio.create_task`
- تحلیل عمیق رفتار Exception و Cancellation در `gather` (پیش‌فرض و `return_exceptions=True`) و `Task`های مستقل
- شناخت تفاوت Concurrency و Parallelism و جایگاه `asyncio`، `threading`، GIL و `multiprocessing` در [[Python]]

## Concepts

### 1. چرا Async؟ (I/O-bound vs Sync)

در یک AI Backend، سرور مدام در حال انتظار برای I/O است (Database، [[LLM]] API، سرویس‌های HTTP خارجی). در مدل Sync هر درخواست باید منتظر تمام شدن درخواست قبلی بماند و CPU بخش زیادی از زمان را بیکار می‌ماند. در مدل Async، هنگام انتظار برای یک I/O، Event Loop فرصت اجرا را به کار دیگری می‌دهد:

```text
Request A → منتظر API
              ↓
Request B → اجرا
              ↓
Request C → اجرا
              ↓
A پاسخ گرفت → ادامه
```

### 2. Coroutine، `async def`، `await` و `asyncio.run`

- **`async def`:** یک Coroutine Function تعریف می‌کند. صدا زدن آن (مثل `fetch_user()`) فوراً بدنه را اجرا نمی‌کند، بلکه یک **Coroutine Object** برمی‌گرداند که باید با `await` یا توسط Event Loop اجرا شود.
- **`await`:** فقط داخل `async def` قابل استفاده است. به Event Loop می‌گوید این Coroutine فعلاً در یک عملیات non-blocking suspend می‌شود و Event Loop می‌تواند Task دیگری را اجرا کند.
- **`asyncio.run(main())`:** یک Event Loop می‌سازد، `main()` را اجرا می‌کند، Taskها را مدیریت می‌کند و در پایان Event Loop را می‌بندد.

### 3. Event Loop چیست؟

Event Loop مدیر مرکزی asyncio است (معمولاً روی یک Thread) که:
1. بررسی می‌کند کدام Task آماده اجراست.
2. آن را اجرا یا ادامه می‌دهد.
3. هنگام رسیدن به یک `await` غیرمسدودکننده، آن Task را suspend کرده و سراغ Task آماده بعدی می‌رود.
4. پس از آماده شدن نتیجه I/O، Task قبلی را resume می‌کند.

تشبیه ذهنی:
- **Coroutine** = یک Request Workflow قابل suspend شدن
- **Task** = اجرای زمان‌بندی‌شده آن Workflow
- **Event Loop** = Scheduler اجرا

### 4. `asyncio.gather` در برابر `asyncio.create_task`

| ویژگی | `asyncio.gather` | `asyncio.create_task` |
|---|---|---|
| هدف اصلی | اجرای چند کار مستقل و گرفتن همه نتایج | Schedule کردن یک Coroutine در Event Loop |
| نتیجه | لیست نتایج (به ترتیب ورودی‌ها، نه ترتیب پایان) | یک `Task` مستقل |
| کنترل lifecycle | محدودتر | بیشتر |
| رفتار هنگام خطای یکی | Exception به `await gather` propagate می‌شود؛ siblings خودکار cancel نمی‌شوند | فقط همان Task fail می‌شود و Exception داخل آن ذخیره می‌شود تا `await task` شود |
| جمع‌آوری همه خطاها | با `return_exceptions=True` | باید هر Task جداگانه `await` / inspect شود |
| مناسب برای | چند عملیات مستقل که همه نتایجشان لازم است | مدیریت lifecycle مستقل هر عملیات |

### 5. رفتار عمیق Exception و Cancellation

- **در `asyncio.gather(...)` (حالت پیش‌فرض):** اگر یک عملیات fail شود، `gather` آن Exception را به caller برمی‌گرداند، اما سایر عملیات‌های pending را به‌خاطر آن Exception به‌طور خودکار cancel نمی‌کند. (اگر برنامه با خطا از `main()` خارج شود، این `asyncio.run()` است که هنگام shutdown تسک‌های باقیمانده را cancel می‌کند، نه خود `gather`.)
- **در `asyncio.gather(..., return_exceptions=True)`:** `gather` صبر می‌کند همه تمام شوند و Exceptionها را به عنوان عضو لیست نتیجه برمی‌گرداند؛ بنابراین باید تک‌تک نتایج را با `isinstance(result, Exception)` بررسی کرد.
- **در `create_task` مستقل:** اگر یک Task خطا بدهد، Exception داخل خود Task ذخیره می‌شود تا وقتی `await task` یا `task.result()` صدا زده شود. اگر هیچ‌کس آن را `await` نکند، Event Loop هشدار `Task exception was never retrieved` می‌دهد. خطای یک Task، بقیه Taskها را cancel نمی‌کند.
- **Cancellation ≠ Failure:** فراخوانی `task.cancel()` یک درخواست لغو است که در suspension point بعدی (`await`) باعث تزریق `asyncio.CancelledError` می‌شود. الگوی درست پس از cleanup، `raise` مجدد `CancelledError` است:

```python
except asyncio.CancelledError:
    print("Payment cancelled")
    raise
```

### 6. Threading، GIL و Multiprocessing

- **Concurrency:** پیشرفت هم‌پوشان چند کار در یک بازه زمانی.
- **Parallelism:** اجرای واقعی و هم‌زمان روی چند هسته CPU.
- **Threading (`threading.Thread`):** حافظه مشترک و GIL مشترک داخل Process دارد؛ برای I/O-bound و کتابخانه‌های blocking مناسب است، اما در CPython به‌دلیل **GIL (Global Interpreter Lock)** معمولاً فقط یک Thread در لحظه bytecode پایتون را اجرا می‌کند، پس برای CPU-bound پایتونی مناسب نیست.
- **Multiprocessing (`multiprocessing.Process` / `ProcessPoolExecutor`):** هر Process حافظه، Python Interpreter و GIL مستقل دارد؛ بنابراین برای CPU-bound parallelism روی چند Core مناسب است.
- *(نکته به‌روز: Python 3.13+ گزینه‌های free-threaded بدون GIL هم معرفی کرده، اما مدل اصلی CPython همچنان همین است.)*

| ویژگی | `Thread` | `Process` |
|---|---|---|
| حافظه | Shared | مستقل |
| GIL | مشترک داخل Process | هر Process GIL خودش |
| I/O-bound | عالی | ممکن ولی سنگین‌تر |
| CPU-bound Python | معمولاً مناسب نیست | مناسب |
| ایجاد و حافظه | سبک‌تر / کمتر | سنگین‌تر / بیشتر |

جمله کلیدی: **Asyncio برای I/O concurrency، Thread برای I/O و blocking code، و Process برای CPU parallelism در CPython.**

## Why It Matters

در سرویس‌های [[AI Engineering]] با [[FastAPI]]، بخش غالب کار I/O-bound است ([[LLM]] API، [[PostgreSQL]]، [[Redis]]، Vector DB، HTTP APIs)؛ بنابراین `asyncio` + `async/await` انتخاب اصلی است. برای کارهای CPU-heavy (مثل OCR، Image Processing) می‌توان از `ProcessPoolExecutor`، کتابخانه‌های Native (مثل NumPy / PyTorch) یا جداسازی به سرویس دیگر استفاده کرد. به همین دلیل با وجود برتری Java و .NET در CPU-bound multithreading سنتی، [[Python]] همچنان زبان اصلی AI Engineering است.

## Connection to Existing Knowledge

| Python | معادل ذهنی نزدیک در Kotlin / Java / .NET |
|---|---|
| `async def` | `suspend fun` در [[Kotlin]] |
| `await` | Suspension point مثل `delay()` |
| `asyncio` | `kotlinx.coroutines` |
| `Event Loop` | Coroutine runtime + dispatcher scheduling (اما روی یک Thread به‌جای Thread Pool مثل `Dispatchers.IO`) |
| `asyncio.TaskGroup` (Python 3.11+) | `coroutineScope { awaitAll(async { ... }, ...) }` (دارای Structured Concurrency و لغو خودکار siblingها هنگام خطا) |
| `asyncio.gather` | اجرای هم‌زمان چند awaitable؛ هنگام خطا siblingهای در حال اجرا را خودکار cancel نمی‌کند (از نظر لغو نشدن siblingها به `supervisorScope` نزدیک‌تر است) |
| `ProcessPoolExecutor` | `Executors.newFixedThreadPool` در Java یا `Parallel.For` در .NET برای CPU parallelism |

## Practical Examples

### 1. تمرین پردازش پرداخت — Sequential در برابر `asyncio.gather`

نسخه Sequential (حدود ۶ ثانیه):

```python
import asyncio
import time


async def process_payment(payment_id: str, delay: int) -> str:
    print(f"{payment_id}: started")
    await asyncio.sleep(delay)
    print(f"{payment_id}: completed")
    return payment_id


async def main() -> None:
    start = time.perf_counter()

    await process_payment("payment-1", 2)
    await process_payment("payment-2", 1)
    await process_payment("payment-3", 3)

    elapsed = time.perf_counter() - start
    print(f"Total time: {elapsed:.2f}s")


asyncio.run(main())
```

نسخه Concurrent با `asyncio.gather` (حدود ۳ ثانیه — برابر با طولانی‌ترین عملیات):

```python
async def main() -> None:
    start = time.perf_counter()

    results = await asyncio.gather(
        process_payment("payment-1", 2),
        process_payment("payment-2", 1),
        process_payment("payment-3", 3),
    )

    elapsed = time.perf_counter() - start
    print(f"Results: {results}")
    print(f"Total time: {elapsed:.2f}s")
```

### 2. مثال ترکیبی واقعی — ثبت نوبت (نوبتیار)

ترکیب `gather` (برای Validation موازی با Fail-Fast)، `await` ترتیبی (برای `create_appointment`)، `create_task` + `gather(return_exceptions=True)` (برای SMS و Analytics به‌عنوان عملیات non-critical):

```python
import asyncio


class AppointmentError(Exception):
    """خطای مربوط به ثبت نوبت."""


async def check_doctor(doctor_id: int) -> None:
    print("Checking doctor...")
    await asyncio.sleep(2)
    if doctor_id != 1:
        raise AppointmentError("Doctor not found")
    print("Doctor is valid")


async def check_customer(customer_id: int) -> None:
    print("Checking customer...")
    await asyncio.sleep(1)
    if customer_id != 100:
        raise AppointmentError("Customer not found")
    print("Customer is valid")


async def check_time_slot(time_slot: str) -> None:
    print("Checking time slot...")
    await asyncio.sleep(3)
    if time_slot == "10:00":
        raise AppointmentError("Time slot is already booked")
    print("Time slot is available")


async def create_appointment() -> str:
    print("Creating appointment...")
    await asyncio.sleep(1)
    appointment_id = "APT-123"
    print(f"Appointment created: {appointment_id}")
    return appointment_id


async def send_sms(appointment_id: str) -> None:
    try:
        print("Sending SMS...")
        await asyncio.sleep(2)
        print(f"SMS sent for {appointment_id}")
    except asyncio.CancelledError:
        print("SMS operation cancelled")
        raise


async def save_analytics(appointment_id: str) -> None:
    print("Saving analytics...")
    await asyncio.sleep(1)
    raise RuntimeError("Analytics service is unavailable")


async def book_appointment(
    doctor_id: int,
    customer_id: int,
    time_slot: str,
) -> str:
    # Phase 1: Validation concurrently (Fail-Fast)
    try:
        await asyncio.gather(
            check_doctor(doctor_id),
            check_customer(customer_id),
            check_time_slot(time_slot),
        )
    except AppointmentError as error:
        print(f"Appointment rejected: {error}")
        raise

    # Phase 2: Sequential critical step
    appointment_id = await create_appointment()

    # Phase 3: Independent post-processing tasks
    sms_task = asyncio.create_task(send_sms(appointment_id))
    analytics_task = asyncio.create_task(save_analytics(appointment_id))

    results = await asyncio.gather(
        sms_task,
        analytics_task,
        return_exceptions=True,
    )

    # Phase 4: Handle results explicitly
    for result in results:
        if isinstance(result, BaseException):
            print(f"Background operation failed: {result}")

    return appointment_id
```

> **نکته:** از Python 3.8 به بعد، `asyncio.CancelledError` از `BaseException` ارث می‌برد (نه `Exception`)؛ بنابراین هنگام استفاده از `return_exceptions=True`، بررسی صرف `isinstance(result, Exception)` تسک‌های cancel شده را بی‌سروصدا نادیده می‌گیرد.

### 3. مثال Threading و Multiprocessing

```python
import threading
import time


def check_customer():
    time.sleep(2)


def check_doctor():
    time.sleep(3)


t1 = threading.Thread(target=check_customer)
t2 = threading.Thread(target=check_doctor)
t1.start()
t2.start()
t1.join()
t2.join()
```

```python
from multiprocessing import Process


def calculate(number: int):
    total = 0
    for i in range(50_000_000):
        total += i
    print(f"Process {number} finished")
```

## Production Considerations

- **هرگز کد Blocking داخل Event Loop اجرا نکن:** مثلاً `time.sleep(5)` کل Event Loop را ۵ ثانیه قفل می‌کند و سایر Taskها متوقف می‌شوند.
- **از Fire-and-Forget کورکورانه با `create_task` پرهیز کن:** برای عملیات حیاتی (مثل پرداخت، ثبت تراکنش، ارسال پیامک حیاتی)، رها کردن Task باعث از دست رفتن خطا یا قطع شدن هنگام shutdown می‌شود؛ در Production باید از Database Transaction، Outbox Pattern، Queue / Message Broker، Background Worker و Retry Policy استفاده کرد.
- **سیاست خطا (Failure Policy) را صریح طراحی کن:** عملیات Critical (مثل `create_appointment`) از عملیات Non-critical (مثل `save_analytics`) جدا شود.
- **معماری ترکیبی FastAPI:** استفاده از `asyncio` برای I/O (PostgreSQL، Redis، LLM API) و `ProcessPoolExecutor` برای CPU-heavy workloads.

## Common Mistakes

- استفاده از `time.sleep()` به‌جای `await asyncio.sleep()` داخل تابع `async def`.
- اشتباه گرفتن Concurrency در `asyncio.gather` با Parallelism روی چند CPU Core.
- تصور اینکه در `asyncio.gather` خطای یک عملیات به‌طور خودکار سایر عملیات‌های pending را cancel می‌کند.
- استفاده از `return_exceptions=True` بدون بررسی تک‌تک عناصر `results` با `isinstance(result, Exception)`.
- بلعیدن `asyncio.CancelledError` بدون `raise` مجدد.
- فراخوانی یک `async def` بدون `await` که فقط Coroutine Object می‌سازد و آن را اجرا نمی‌کند.

## Exercises

1. پیاده‌سازی پردازش ۳ درخواست پرداخت (`payment-1: 2s`, `payment-2: 1s`, `payment-3: 3s`) در دو نسخه Sequential و Concurrent با `asyncio.gather` و اندازه‌گیری زمان با `time.perf_counter()`.
2. بررسی و ردیابی خط‌به‌خط سناریوی ترکیبی **ثبت نوبت (نوبتیار)** با `gather`، `create_task` و `return_exceptions=True`.
3. گام بعدی پیشنهادی در این جلسه: پیاده‌سازی `asyncio.timeout()` و Cancellation روی سناریوی نوبت‌دهی.

## My Answers and Review

- کاربر با توجه به تجربه قبلی در Kotlin Coroutines خواست تمرین پرداخت توسط منتور حل شود و سپس درخواست توضیح خط‌به‌خط مفاهیم (`asyncio`، `Event Loop`، `gather` vs `create_task`، رفتار عمیق Exception/Cancellation) و مثال عملی نوبت‌دهی و همچنین توضیح `threading`، `GIL`، `multiprocessing` و مقایسه با Java/.NET را داد.
- در پایان، یک سند جمع‌بندی Markdown (`session_08_async_concurrency.md`) نیز در گفتگو تولید شد.
- **Status:** `PRACTICING` (ثبت‌شده در `PROGRESS.md`؛ مبحث `asyncio.timeout()` و تمرین عملی نهایی برای تکمیل کامل باقی مانده است).

## Key Takeaways

- `async def` تابع کوروتین می‌سازد، `await` نقطه suspend غیرمسدودکننده است، و Event Loop مدیر مرکزی اجرای Taskهاست.
- `asyncio.gather` عملیات مستقل را هم‌روند اجرا می‌کند و نتایج را به ترتیب ورودی برمی‌گرداند.
- **Failure ≠ Cancellation:** خطای عادی در `gather` یا `Task` به‌خودی‌خود siblingها را cancel نمی‌کند.
- در `create_task` همیشه lifecycle و Exceptionها را مدیریت کن و از fire-and-forget برای کارهای حیاتی پرهیز کن.
- Asyncio برای I/O concurrency، Thread برای I/O و blocking code، و Process برای CPU parallelism در CPython.

## Review Questions

1. تفاوت `time.sleep(2)` و `await asyncio.sleep(2)` روی Event Loop چیست؟
2. چرا در حالت پیش‌فرض `asyncio.gather`، خطای یک عملیات باعث cancel شدن خودکار سایر عملیات‌های در حال اجرا نمی‌شود؟
3. اگر یک Task ساخته شده با `asyncio.create_task` خطا بدهد و کسی آن را `await` نکند چه اتفاقی می‌افتد؟
4. چرا در بلوک `except asyncio.CancelledError` بعد از cleanup باید `raise` انجام دهیم؟
5. چرا با وجود GIL، پایتون همچنان انتخاب اصلی برای سرویس‌های [[AI Engineering]] است؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_07_exceptions_context_managers_decorators_config]]
- [[Session_09_http_rest]]
