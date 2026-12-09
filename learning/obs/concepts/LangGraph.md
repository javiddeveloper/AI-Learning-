---
title: "LangGraph"
type: concept
moc: "[[MOC_Phase_5_Workflows_Agents]]"
aliases:
  - "StateGraph"
  - "Stateful Agent Graph"
tags:
  - ai-learning
  - concept
  - langgraph
  - state
  - phase-5
---

# LangGraph

فریم‌ورکی برای ساخت [[Workflow vs Agent|Workflow]]ها و [[AI Agents]] حالت‌دار (Stateful) به شکل گراف متشکل از **State**، **Node**، **Edge**، Conditional Routing و Checkpointing. هر Node با دریافت State فعلی فقط یک **Partial State Update** برمی‌گرداند و اعمال آن روی State بر عهده Graph Runtime است (مفهومی نزدیک به `data class.copy()` در [[Kotlin]] ولی با مدیریت مرکزی Runtime).

## Related Concepts

- [[Workflow vs Agent]]
- [[AI Agents]]
- [[LangChain]]
- [[Type Hints]]
- [[Kotlin]]
- [[Tool Calling]]
- [[Idempotency]]

## Covered In Sessions

- [[Session_39_langgraph_fundamentals|Session 39 — LangGraph Fundamentals]]

## Map of Content

- [[MOC_Phase_5_Workflows_Agents]]
- [[MOC_AI_Learning]]
