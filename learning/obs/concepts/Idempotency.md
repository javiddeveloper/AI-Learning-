---
title: "Idempotency"
type: concept
moc: "[[MOC_Phase_3_Structured_Outputs_Tools]]"
aliases:
  - "Idempotency Key"
  - "Race Condition"
tags:
  - ai-learning
  - concept
  - reliability
  - backend
  - tools
---

# Idempotency

تضمین اینکه اجرای تکراری یک عملیات (در اثر [[Retry & Backoff]] یا خطای [[Tool Calling]]) اثر جانبی تکراری (مثل پرداخت یا Refund دوبرابر) ایجاد نکند؛ با Idempotency Key و قید `UNIQUE` در [[PostgreSQL]].

## Related Concepts

- [[Tool Calling]]
- [[Retry & Backoff]]
- [[PostgreSQL]]
- [[HTTP & REST]]
- [[AI Engineering]]

## Covered In Sessions

- [[Session_09_http_rest|Session 09 — HTTP & REST]]
- [[Session_28_function_tool_calling|Session 28 — Function & Tool Calling]]
- [[Session_29_tool_calling_reliability|Session 29 — Reliable Tool-Using AI]]
- [[Session_32_rag_ingestion_pipeline|Session 32 — RAG Ingestion Pipeline]]

## Map of Content

- [[MOC_Phase_3_Structured_Outputs_Tools]]
- [[MOC_AI_Learning]]
