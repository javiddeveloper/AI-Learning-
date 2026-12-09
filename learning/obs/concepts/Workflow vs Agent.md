---
title: "Workflow vs Agent"
type: concept
moc: "[[MOC_Phase_5_Workflows_Agents]]"
aliases:
  - "AI Workflow"
  - "Hybrid Architecture"
  - "Deterministic Workflow"
tags:
  - ai-learning
  - concept
  - ai-workflow
  - agent
  - hybrid-architecture
  - phase-5
---

# Workflow vs Agent

تفکیک دو الگوی کنترل جریان در سیستم‌های [[AI Engineering]]: در **Workflow** ترتیب مراحل از پیش توسط مهندس نرم‌افزار تعیین می‌شود (قطعی)، در حالی که در **Agent** مدل بر اساس وضعیت و نتیجه [[Tool Calling|Tool]]ها گام بعدی مجاز را به‌صورت پویا انتخاب می‌کند. در سیستم‌های حساس (مانند بانکی و پرداخت)، معماری **Hybrid** سیاست‌های کسب‌وکار و مجوزها را در لایه قطعی Application نگه می‌دارد و تحلیل/تصمیم‌گیری محدود را به Agent می‌سپارد.

## Related Concepts

- [[AI Agents]]
- [[Tool Calling]]
- [[LangGraph]]
- [[Retry & Backoff]]
- [[Idempotency]]
- [[Authentication & Authorization]]
- [[Latency & Cost]]

## Covered In Sessions

- [[Session_37_workflow_vs_agent|Session 37 — Workflow vs Agent]]
- [[Session_38_langchain_fundamentals|Session 38 — LangChain Fundamentals]]
- [[Session_39_langgraph_fundamentals|Session 39 — LangGraph Fundamentals]]

## Map of Content

- [[MOC_Phase_5_Workflows_Agents]]
- [[MOC_AI_Learning]]
