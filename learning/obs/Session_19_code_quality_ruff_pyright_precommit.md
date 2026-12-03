---
title: "Session 19 — Code Quality (Ruff, Pyright, Pre-commit & CI)"
session: 19
phase: "Phase 1 — Python & Backend"
type: learning-session
status: completed
aliases:
  - "Session 19"
  - "Code Quality (Ruff, Pyright, Pre-commit & CI)"
moc: "[[MOC_Phase_1_Python_Backend]]"
prev: "[[Session_18_fastapi_testing_pytest]]"
next: "[[Session_20_docker_docker_compose]]"
tags:
  - ai-learning
  - session
  - code-quality
  - ruff
  - pyright
  - pre-commit
  - git-hooks
  - ci
  - python
---

# Session 19 — Code Quality (Ruff, Pyright, Pre-commit & CI)

## Learning Objectives

- شناخت لایه‌های کنترل کیفیت کد در [[Python]]: Formatter، Linter، Static Type Checker، Tests، Pre-commit و CI
- استفاده از [[Ruff]] برای Formatting، Linting و Import Sorting
- تفکیک دقیق وظیفه [[Ruff]]، [[Pyright]] و [[pytest]]
- پیکربندی متمرکز ابزارهای کیفیت کد در `pyproject.toml`
- درک مفهوم [[Ruff|Git Hooks]] و ابزار pre-commit (`.pre-commit-config.yaml`)
- شناخت تفاوت نقش `pre-commit` (محلی) و CI روی GitHub Actions (خط دفاعی نهایی)

## Concepts

### 1. لایه‌های کنترل کیفیت کد

```text
Your Code → Formatter → Linter → Type Checker → Tests → Pre-commit → CI
```

| ابزار | وظیفه |
|---|---|
| Ruff Formatter | مرتب‌کردن ظاهر و فرمت کد |
| Ruff Linter | پیدا کردن مشکلات کدنویسی، importهای بلااستفاده و الگوهای غیر-Pythonic |
| [[Pyright]] | بررسی صحت Typeها (Static Type Checking) |
| [[pytest]] | بررسی رفتار برنامه در زمان اجرا (Runtime Behavior) |
| pre-commit | اجرای خودکار Checkها قبل از `git commit` |
| CI (GitHub Actions) | اجرای همین کنترل‌ها روی GitHub قبل از merge |

### 2. Ruff (Formatter & Linter)

Ruff ابزار بسیار سریع [[Python]] برای Linting، Formatting و Import Sorting است.

```bash
uv add --dev ruff
uv run ruff check .
uv run ruff check . --fix
uv run ruff format .
```

- **Formatter:** سبک نوشتار (فاصله‌ها، indentation، line break، quote style) را یکدست می‌کند؛ مثلاً `def hello(name:str)->str:` را به `def hello(name: str) -> str:` تبدیل می‌کند.
- **Linter:** ایرادات احتمالی مانند `import os` یا `import json` بلااستفاده (`imported but unused`) یا نوشتار غیر-Pythonic مثل `if len(items) == 0:` را گزارش می‌دهد.

### 3. Ruff در برابر Pyright

این دو ابزار مکمل یکدیگرند و نباید با هم اشتباه گرفته شوند:
- **Ruff:** Style، Lint، Imports و برخی باگ‌های رایج.
- **[[Pyright]]:** صحت Typeها (Compile-time-like safety در برابر انعطاف Runtime پایتون).

برای مثال، در کد زیر ممکن است Ruff هیچ ایرادی نگیرد، اما Pyright خطای Type می‌دهد:

```python
def calculate_total(price: float, quantity: int) -> float:
    return price * quantity


calculate_total("100", 3)
# Pyright: Argument of type "Literal['100']" cannot be assigned to parameter "price" of type "float"
```

یا اگر تابعی با خروجی `-> User` مقدار `None` برگرداند، Pyright خطای `None is not assignable to User` را تشخیص می‌دهد.

### 4. Git Hooks و ابزار pre-commit

**Hook** یک extension point در lifecycle یک سیستم (مثل Git، React، ORM، CI/CD) است که اجازه می‌دهد هنگام رخ دادن یک event مشخص، کد سفارشی به‌صورت خودکار اجرا شود.

مهم‌ترین رویدادهای Git Hook (ذخیره‌شده در `.git/hooks/`):
- **`pre-commit`:** قبل از ثبت commit (مناسب برای Ruff Formatter/Linter و چک‌های سریع). اگر fail شود، commit متوقف می‌شود.
- **`commit-msg`:** اعتبارسنجی قالب پیام commit (مثلاً `feat: ...`، `fix: ...`، `docs: ...`).
- **`pre-push`:** قبل از push به سرور (مناسب برای اجرای تست‌های کامل‌تر مانند `pytest`).
- **`post-commit` / `post-merge`:** پس از commit یا merge.

چون مدیریت مستقیم فایل‌های `.git/hooks/` در تیم سخت است، از ابزار **`pre-commit`** و فایل `.pre-commit-config.yaml` استفاده می‌کنیم:

```bash
uv add --dev pre-commit
uv run pre-commit install
uv run pre-commit run --all-files
```

### 5. تفاوت `pre-commit` و CI (GitHub Actions)

- **`pre-commit`:** روی سیستم محلی توسعه‌دهنده اجرا می‌شود و بازخورد سریع (early feedback) می‌دهد.
- **CI (GitHub Actions):** روی سرور GitHub اجرا می‌شود و خط دفاعی نهایی repository است؛ حتی اگر کسی با `git commit --no-verify` هوک محلی را دور بزند، CI جلوی merge کد مشکل‌دار را می‌گیرد.

```text
Developer → pre-commit (Ruff, Pyright, pytest) → Git → GitHub Actions (Ruff, Pyright, pytest) → Build
```

## Why It Matters

در AI Backend که زنجیره طولانی `FastAPI → Service → LLM Client → Retry → Timeout → Structured Output → Validation → Business Logic` را دارد، یک Type اشتباه یا contract ناسازگار می‌تواند خیلی دیر در Production خود را نشان دهد. ترکیب Ruff + Pyright + [[pytest]] سه لایه مستقل اعتماد ایجاد می‌کند.

## Connection to Existing Knowledge

- Ruff ≈ ترکیبی از `ktlint` + `detekt` + بخشی از قابلیت‌های formatting/import optimization در [[Kotlin|Android]]/[[Kotlin]] (البته معادل دقیق نیست).
- Pyright حس ایمنی نزدیک به compile-time type checking در [[Kotlin]] را به [[Python]] می‌آورد.
- Git Hooks از نظر مدل ذهنی شبیه lifecycle callbackها در Android است (`onSomething { validate(); log() }`).

## Practical Examples

### ساختار و فایل‌های تمرین حل‌شده `quality-demo/`

```text
quality-demo/
├── pyproject.toml
├── .pre-commit-config.yaml
├── src/
│   └── app/
│       ├── __init__.py
│       └── calculator.py
└── tests/
    └── test_calculator.py
```

`src/app/calculator.py`:

```python
def calculate_total(price: float, quantity: int) -> float:
    return price * quantity
```

`tests/test_calculator.py`:

```python
from app.calculator import calculate_total


def test_calculate_total() -> None:
    assert calculate_total(100, 3) == 300
```

`pyproject.toml`:

```toml
[project]
name = "quality-demo"
version = "0.1.0"
requires-python = ">=3.12"

[dependency-groups]
dev = [
    "pre-commit",
    "pyright",
    "pytest",
    "ruff",
]

[tool.ruff]
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I"]

[tool.pyright]
typeCheckingMode = "strict"

[tool.pytest.ini_options]
pythonpath = ["src"]
```

`.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.13.0
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
```

دستورات اجرا:

```bash
uv sync
uv run ruff check .
uv run ruff format .
uv run pyright
uv run pytest
uv run pre-commit run --all-files
uv run pre-commit install
```

## Production Considerations

- `pre-commit` جایگزین CI نیست؛ فقط feedback را زودتر به توسعه‌دهنده می‌دهد. CI در GitHub Actions خط دفاعی نهایی است.
- تنظیمات Ruff، Pyright (`typeCheckingMode = "strict"`) و pytest را به‌صورت متمرکز در `pyproject.toml` نگه دار تا استاندارد پروژه شفاف و مشترک باشد.

## Common Mistakes

- قاطی‌کردن نقش Ruff (style/lint) با Pyright (type correctness) یا pytest (runtime behavior).
- اکتفا کردن به `pre-commit` بدون داشتن CI روی GitHub (چون `pre-commit` با `--no-verify` قابل دور زدن است).
- تصور اینکه Hook فقط مخصوص Git است (در حالی که مفهوم عمومی extension point در مهندسی نرم‌افزار است).

## Exercises

ساخت پروژه کوچک `quality-demo/` با `calculator.py`، تست `test_calculator.py`، تنظیمات `pyproject.toml` و `.pre-commit-config.yaml` و اجرای چرخه کامل `ruff check`، `ruff format`، `pyright`، `pytest` و `pre-commit run --all-files`.

## My Answers and Review

- کاربر درباره مفهوم **Hook** (هوک) در Git سؤال پرسید و منتور آن را با مثال‌های `pre-commit`، `commit-msg`، `pre-push` و `.git/hooks/` توضیح داد.
- سپس کاربر خواست منتور خودش تمرین را حل کند و منتور setup کامل `quality-demo/` را ارائه کرد.
- **Status:** `COMPLETED` (در این جلسه Confidence `9/10` ذکر شد و سپس در پایان Session 20 نیز به‌صورت رسمی با ثبت تمرین در `docs/learning/exercises/session-19-code-quality/README.md` و Confidence `8/10` در مخزن نهایی شد).

## Key Takeaways

- Ruff = Formatting + Linting + Import Sorting؛ Pyright = Static Type Checking؛ pytest = Runtime Testing.
- تمام تنظیمات ابزارهای کیفیت کد را در `pyproject.toml` متمرکز کن.
- Git Hooks از طریق ابزار `pre-commit` کنترل‌های کیفیت را قبل از هر commit اجرا می‌کنند و CI آن‌ها را در سطح repository تضمین می‌کند.

## Review Questions

1. هر کدام از Ruff، Pyright و pytest چه نوع خطایی را پیدا می‌کنند؟
2. Hook در Git چیست و تفاوت `pre-commit`، `commit-msg` و `pre-push` چیست؟
3. چرا وجود CI روی GitHub Actions در کنار `pre-commit` همچنان ضروری است؟
4. تنظیم `typeCheckingMode = "strict"` در بخش `[tool.pyright]` فایل `pyproject.toml` چه نقشی دارد؟

## Related Notes

- [[MOC_Phase_1_Python_Backend]]

- [[Session_04_type_hints_pyright]]
- [[Session_18_fastapi_testing_pytest]]
- [[Session_20_docker_docker_compose]]
