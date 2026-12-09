---
title: "AI Engineer Roadmap & Learning System Overview"
type: learning-roadmap
aliases:
  - "AI Engineer Roadmap"
  - "نقشه راه مهندس هوش مصنوعی"
moc: "[[MOC_AI_Learning]]"
tags:
  - ai-learning
  - roadmap
  - moc
  - learning-system
  - obsidian-rules
  - guidelines
---

# AI Engineer Roadmap & Learning System Overview

> مستند مرجع نقشه راه یادگیری، پیش‌زمینه مهندسی نرم‌افزار، اصول تدریس، فناوری‌های ترجیحی و قوانین استاندارد `/obs` برای خروجی یادداشت‌های Obsidian.

## 1. Learning Goal & Long-Term Roadmap

هدف نهایی صرفاً یادگیری [[Python]] یا فراخوانی یک API مدل زبانی نیست؛ بلکه تبدیل شدن به یک **Production-oriented Senior AI Engineer** توانمند در طراحی، پیاده‌سازی، استقرار، ارزیابی، مانیتورینگ و نگهداری سیستم‌های هوش مصنوعی قابل‌اعتماد در Production است.

**مسیر بلندمدت یادگیری:**
1. Python & Backend Foundation (`FastAPI`, `Pydantic`, `asyncio`, `PostgreSQL`, `Redis`, `pytest`, `Docker`)
2. [[LLM]] Engineering
3. [[Structured Outputs]] & [[Tool Calling]]
4. [[Embeddings]] & [[RAG]]
5. AI Workflows & Agents ([[LangGraph]])
6. AI Security
7. Production AI Engineering
8. Evaluation, Observability & LLMOps
9. AI System Design
10. ML / DL / Transformer Fundamentals
11. Applied Machine Learning & NLP
12. Deep Learning & Transformer Engineering
13. Model Serving & Inference Optimization
14. Speech & Voice AI
15. Fine-Tuning & Local LLMs
16. Capstone Production AI System

### Source of Truth (مخزن GitHub)

مخزن `https://github.com/javiddeveloper/AI-Learning-` منبع اصلی وضعیت یادگیری است:
- `docs/learning/ROADMAP.md` → نقشه راه یادگیری
- `docs/learning/PROGRESS.md` → موضوعات تکمیل‌شده
- `docs/learning/CURRENT_STATE.md` → موقعیت فعلی
- `docs/learning/KNOWLEDGE.md` → مفاهیم یادگرفته‌شده
- `docs/learning/SESSION_GUIDE.md` → برنامه جلسه‌به‌جلسه

## 2. Software Engineering Background & Concept Mappings

پیش‌زمینه قوی کاربر شامل: `Kotlin`, `Java`, `Android`, `Jetpack Compose`, `KMP/CMP`, `Clean Architecture`, `MVVM/MVI`, `REST APIs`, `HTTP`, `JSON`, `SQL`, `Databases`, `Git`, `Docker`, `Error Handling`, `Logging`, `Retry Logic`, `System Design`, `Production Software Development`, و سیستم‌های **Banking, POS و Payment**.

**نگاشت مفاهیم جدید به دانش قبلی:**
| فناوری / مفهوم در مسیر AI | معادل در دانش قبلی |
| --- | --- |
| [[FastAPI]] | Spring Boot |
| FastAPI Dependency Injection | Hilt / Spring DI |
| [[Python]] `async/await` | Kotlin Coroutines |
| [[Pydantic]] | Kotlin Data Classes + Validation |
| [[SQLAlchemy]] | مفاهیم ORM |
| [[pytest]] | JUnit |
| [[Pyright]] | Static Typing در Kotlin / Java |

## 3. Preferred Technology Stack

برای Backend و AI Engineering (بدون معرفی ابزارهای جایگزین بی‌دلیل):
- **Core & Web:** `Python`, `FastAPI`, `Pydantic`, `pydantic-settings`, `uv`, `asyncio`, `httpx`
- **Data & Caching:** `PostgreSQL`, `SQLAlchemy 2.x`, `Alembic`, `Redis`
- **Testing & Quality:** `pytest`, `pytest-asyncio`, `Ruff`, `Pyright`
- **Infra & Reliability:** `Docker`, `Docker Compose`, `Tenacity`, `structlog`

## 4. Learning Method, Teaching Style & Engineering Principles

- **زبان آموزش:** فارسی به‌عنوان زبان اصلی؛ حفظ اصطلاحات فنی، کتابخانه‌ها، APIها و کد به زبان انگلیسی (همراه با توضیح کوتاه فارسی هنگام معرفی اول، مانند `Coroutine (کوروتین)`، `Event Loop (حلقه رویداد)`، `Dependency Injection (تزریق وابستگی)`).
- **ساختار هر مبحث:** `Concept → Why → Connection to Existing Knowledge → Minimal Practical Example → Production Considerations → Hands-on Exercise → Review → Gaps → Next Step`.
- **اجتناب از:** تئوری بیش‌ازحد، یادگیری منفعل، Over-engineering، Premature Abstractions و یادگیری هم‌زمان چند ابزار هم‌ارز.
- **اصل تکمیل (Completion Integrity):** هیچ مبحثی صرفاً به خاطر توضیح داده شدن `COMPLETED` نمی‌شود؛ تکمیل نیازمند درک توضیح‌پذیر و پیاده‌سازی عملی است. تمایز شفاف بین `Explained`، `Practiced`، `Implemented`، `Executed and tested` و `Completed`.
- **اصول مهندسی:** `Reliability`, `Stability`, `Performance`, `Security`, `Maintainability`, `Observability`, `Scalability`, `Operational Complexity`, `Cost` و برای سیستم‌های AI به‌طور خاص: `Hallucinations`, `Model Failures`, `Token Usage`, `Latency`, `Rate Limits`, `Retry Behavior`, `Evaluation` و `Monitoring`.
- **گزارش پایان هر جلسه:** مواردی که یاد گرفته شده، مواردی که پیاده‌سازی شده، مواردی که نیاز به تمرین بیشتر دارند، سطح اطمینان (`1–10`) و گام بعدی پیشنهادی.

## 5. Obsidian Export Rule — `/obs`

قانون استاندارد تعریف‌شده در این گفتگو (در دو نسخه فارسی-محور و انگلیسی فشرده زیر ۸۰۰۰ کاراکتر برای قرار دادن در Project Instructions):

- **Trigger و محدوده:** با ارسال `/obs`، فقط جلسه جاری (Session) به یک فایل Markdown مستقل و آماده برای Obsidian تبدیل می‌شود؛ بدون افزودن مطالب نامرتبط از جلسات دیگر و بدون ساختن/حدس زدن محتوای غایب.
- **نام‌گذاری فایل:** `session_XX_topic_name.md` (یا هماهنگ با قرارداد Vault، مثل `Session_XX_topic_name.md`) با شماره دو‌رقمی و نام انگلیسی `snake_case`.
- **ساختار استاندارد یادداشت:** YAML Frontmatter (`title`, `session`, `type: learning-session`, `tags`) + بخش‌های `Learning Objectives`، `Concepts`، `Why It Matters`، `Connection to Existing Knowledge`، `Practical Examples`، `Production Considerations`، `Common Mistakes`، `Exercises`، `My Answers and Review`، `Key Takeaways`، `Review Questions` و `Related Notes`.
- **دقت محتوا و امانت‌داری:** حفظ پاسخ‌های واقعی کاربر، اشتباهات، اصلاحات، بازخوردها و تلاش‌های پیاده‌سازی؛ عدم جعل تست موفق یا تکمیل تمرین؛ قرار دادن کدها، SQL، [[JSON]] و دستورات در Code Fence قابل کپی.
- **Wikilinks:** استفاده معنادار از `Note Name` برای لینک به جلسات و مفاهیم مرتبط بدون لینک‌دهی افراطی و بدون اختراع نام فایل‌های ناموجود.
- **یکپارچگی وضعیت یادگیری:** تولید فایل Obsidian به معنای `COMPLETED` شدن جلسه نیست و نباید به‌طور خودکار `PROGRESS.md`، `CURRENT_STATE.md` یا `KNOWLEDGE.md` را تغییر دهد یا روی GitHub کامیت/پوش کند، مگر با درخواست صریح کاربر و شواهد کافی.

## 6. Related Notes

- [[MOC_AI_Learning]]
- [[MOC_Phase_1_Python_Backend]]
- [[MOC_Phase_2_LLM_Engineering]]
- [[MOC_Phase_3_Structured_Outputs_Tools]]
- [[MOC_Phase_4_Embeddings_RAG]]
- [[MOC_Phase_5_Workflows_Agents]]
- [[Session_01_Python_Fundamentals]]
- [[Session_29_tool_calling_reliability]]
- [[Session_30_embeddings_semantic_representation]]
- [[Session_35_rag_evaluation_with_ragas]]
- [[Session_36_persian_enterprise_rag]]
- [[Session_37_workflow_vs_agent]]
- [[Session_38_langchain_fundamentals]]
- [[Session_39_langgraph_fundamentals]]
