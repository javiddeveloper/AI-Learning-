---
title: "Race Condition"
type: concept
moc: "[[MOC_Phase_3_Structured_Outputs_Tools]]"
aliases:
  - "Concurrency Hazard"
tags:
  - ai-learning
  - concept
  - concurrency
  - reliability
  - database
---

# Race Condition

خطای همزمانی که وقتی چند درخواست یا تسک همزمان روی یک وضعیت مشترک خواندن/نوشتن انجام می‌دهند رخ می‌دهد (مانند چک‌کردن یک `dict` درون‌حافظه‌ای پیش از ثبت). برای مقابله با آن در کنار [[Idempotency]] از قیدهای اتمیک دیتابیس (مثل `UNIQUE` در [[PostgreSQL]]) استفاده می‌شود.

## Related Concepts

- [[Idempotency]]
- [[PostgreSQL]]
- [[Asyncio]]
- [[Tool Calling]]
- [[Redis]]

## Covered In Sessions

- [[Session_29_tool_calling_reliability|Session 29 — Reliable Tool-Using AI]]

## Map of Content

- [[MOC_Phase_3_Structured_Outputs_Tools]]
- [[MOC_AI_Learning]]
