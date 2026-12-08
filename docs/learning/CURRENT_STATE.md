# Current Learning State

## Career Target
Senior AI Engineer — prioritize practical Machine Learning, NLP, Deep Learning, Transformer fine-tuning, model serving, inference optimization, and production MLOps in addition to the existing LLM/RAG track. This strategic change does not reset current learning progress.

## Current Phase
Phase 5 — AI Workflows & Agents

## Current Topic
Session 40 — Tool-Using Agents

## Current Status
IN_PROGRESS — Session started. No Session 40 explanation, practice, implementation, or tests have been completed yet.

## Current Goal
Build a multi-tool agent and understand the tool-calling lifecycle, schema/input validation, application-side execution boundaries, and safe error handling. Preserve the IN_PROGRESS status of Sessions 37–39 until their remaining work is reviewed.

## Session 27 — Historical Work

Structured Outputs & Pydantic Validation — PRACTICING.

Implementation:
`docs/learning/exercises/session-27-structured-outputs/`

- Strict Pydantic v2 schema with category allow-list, priority range, strict types, and forbidden extra fields
- `model_validate_json` parsing boundary
- Normalized validation exception
- Business logic only receives validated values
- Tests cover valid output, malformed JSON, invalid category/range/type, missing/extra fields, and failure propagation

Verification: 11 tests passed in isolated verification.

Next checkpoint: Explain why output validation remains necessary even when using provider-side Structured Outputs, and why invalid output must never enter business logic. Then mark Session 27 COMPLETED.

## Session 26 — Result

LLM Reliability, Cost & Latency — COMPLETED, confidence 8/10.

Implementation: `docs/learning/exercises/session-26-llm-reliability-cost-latency/`

Added a pre-call per-request cost guard plus tests for rejected over-budget requests. Existing helpers cover token cost, latency, retryable status classification, and exponential backoff. Verification: 23 tests passed in isolated verification.

Production gaps retained for later provider integration: actual TTFT instrumentation, provider-specific usage/pricing, Retry-After, jitter, bounded retries and end-to-end deadlines.

## Session 25 — Current Work
Prompt Engineering — IN_PROGRESS.

Created `docs/learning/exercises/session-25-prompt-engineering/` with versioned prompt templates and pytest tests. Local test execution and implementation review remain pending.

## Session 24 — Previous Work
Streaming & Conversation State — IN_PROGRESS.

Exercise files exist at `docs/learning/exercises/session-24-streaming-conversation-state/`; runtime verification and final review remain pending.

## Session 18 Result
Session 18 — Testing with pytest is COMPLETED with confidence 8/10.

Covered:
- pytest
- FastAPI TestClient
- Route testing
- Validation error testing
- Fixtures
- Unit vs integration tests
- Mocking external dependencies
- Async tests with pytest-asyncio
- Failure-path and production-oriented testing

## Key Mental Model
```
Test
 ↓
HTTP / FastAPI
 ↓
Validation
 ↓
Business Logic
 ↓
Dependencies
 ↓
Response
```

## Historical Next-Step Note
The earlier Session 19 recommendation is obsolete; current work is Session 32.


## Session 20 Result

Session 20 — Docker & Docker Compose is COMPLETED with confidence 8/10.

Implemented:
- FastAPI containerization with Dockerfile
- Docker Compose multi-service stack
- PostgreSQL service with named persistent volume
- Redis service
- Compose internal networking and service-name DNS
- Environment variables
- PostgreSQL and Redis health checks
- FastAPI health and readiness endpoints
- `depends_on` with `service_healthy`
- Docker Compose lifecycle commands
- Production considerations for secrets, image pinning, resources, migrations, logging and backups

Implementation:
`docs/learning/exercises/session-20-docker-compose/`

## Session 19 Result

Session 19 — Code Quality is COMPLETED with confidence 8/10.

Covered:
- Ruff formatting and linting
- Pyright strict static type checking
- Pre-commit
- local quality gates
- CI-oriented checks
- distinction between linting, formatting, static typing and runtime tests

Implementation:
`docs/learning/exercises/session-19-code-quality/`

## Session 22 Result

Session 22 — LLM Mental Model is COMPLETED with confidence 8/10.

Covered:
- Tokens and tokenization
- Context windows
- System/developer/user messages
- Temperature and generation controls
- Model capabilities and limitations
- Hallucination basics

## Session 23 — Current Work

Direct LLM APIs — IN_PROGRESS.

Implemented in `docs/learning/exercises/session-23-direct-llm-apis/`:
- FastAPI `POST /chat` with Pydantic request/response models
- `LLMClient` Protocol and `ChatService` boundary
- Async `OpenAIClient` using the official SDK and Responses API
- Provider-level error normalization and finite timeout
- Environment-based settings with `pydantic-settings`
- `MockLLMClient` and pytest route tests that do not call the real provider
- FastAPI dependency overrides wired through `Depends`

Not yet verified in a live runtime during this session; no real API key or provider call was used.

Remaining for Session 23:
- Run `uv sync`, Ruff and pytest in a local runtime
- Verify a real OpenAI request with a valid API key
- Add/compare another provider adapter (Gemini or Anthropic)
- Review lifecycle cleanup, provider errors, and production readiness

## Next Recommended Step

Finish the Session 27 concept checkpoint in your own words. Then continue to Session 28 — Function & Tool Calling.

## Future Infrastructure Track

The Production AI Engineering phase will include a dedicated container-orchestration track covering:

- Kubernetes
- Helm
- Service Mesh
- Docker Swarm
- Advanced container orchestration

These topics will come after Docker/Docker Compose fundamentals and will be treated as production infrastructure knowledge rather than generic DevOps study.


## Session 32 — RAG Ingestion Pipeline

Status: PRACTICING.

Implementation: `docs/learning/exercises/session-32-rag-ingestion/`

Implemented the exercise package with TXT/PDF parsing, page-aware extraction, conservative text cleaning, overlapping word-based chunking, metadata generation, SHA-256 content hashing, an async embedding provider contract, deterministic mock embeddings, ingestion orchestration, PostgreSQL/pgvector schema, and pytest tests.

Test suite authored: 14 tests across cleaner, parser, chunker, metadata and pipeline. Runtime execution is not yet verified; do not report these tests as passing until run locally.

Important limitations: chunk size is measured in whitespace-separated words, not model tokens; scanned PDF OCR is out of scope; mock vectors are not semantically meaningful; actual database persistence and production provider integration remain future implementation work.

Next actions:
1. Run `uv sync` and `uv run pytest`.
2. Run `uv run ruff check .` and `uv run pyright`.
3. Review test results and fix issues.
4. Explain chunk overlap, content-hash idempotency and source metadata.

## Next Recommended Step

Session 33 — Retrieval & Semantic Search.


## Session 33 — RAG Retrieval Pipeline

Status: IN_PROGRESS — implementation and tests authored; local runtime verification pending.

Implementation: `docs/learning/exercises/session-33-rag-retrieval/`

Implemented:
- Query preprocessing with whitespace normalization and empty-query rejection
- EmbeddingProvider and VectorStore Protocol boundaries
- RetrievalService orchestration and Top-K validation
- Async SQLAlchemy adapter for PostgreSQL + pgvector cosine-distance search
- Tenant filter applied in SQL before results are returned
- Context builder with a deterministic character budget
- Source/page citations generated from retrieved metadata
- Tests for preprocessing, no-result behavior, Top-K, tenant propagation, context budget, duplicate chunks and citation preservation

Important limitations:
- The SQL adapter assumes a `document_chunks` table with `chunk_id`, `document_id`, `content`, `metadata JSONB` and `embedding vector(N)`; this must be reconciled with the actual Session 32 schema before database integration.
- The context budget is character-based, not tokenizer-based.
- No real embedding provider or live PostgreSQL instance has been connected.
- Tests, Ruff and Pyright have not yet been executed; do not report them as passing.

Next actions:
1. Run `uv sync --extra dev`, `uv run pytest`, `uv run ruff check .`, and `uv run pyright`.
2. Fix any runtime or static-analysis issues.
3. Explain dense retrieval, cosine distance, Top-K, tenant filtering and citation preservation.

## Next Recommended Step

Verify the Session 33 exercise locally, then add hybrid search only after the dense baseline is understood and tested.


## Session 37 — Workflow vs Agent

**Status:** IN_PROGRESS — conceptual checkpoint COMPLETED (Explained + Practiced); implementation and tests remain.

Covered:
- Workflow vs Agent and deterministic vs dynamic control flow.
- Hybrid architecture for a banking transaction assistant.
- Agent responsibilities: interpreting Tool results, recognizing missing information and selecting the next permitted action.
- Application responsibilities: Tool execution, Timeout, bounded Retry, error normalization, Authorization and enforcement of guardrails.
- Production concerns: Maximum Iterations, Idempotency, Human Approval, Observability and Cost Control.

Learner review:
- Chose Hybrid for the transaction investigation scenario. The Refund decision was refined so eligibility and execution remain controlled by Business Policy/Application.
- Initial answer about Timeout responsibilities was incomplete. After feedback, the boundary was clarified: Application enforces Timeout/Retry policy; Agent interprets the result and chooses a permitted next action.
- Correctly identified Application as the owner of the retry limit and the component that blocks a fourth attempt.

Conceptual checkpoint: COMPLETED — all conceptual topics and scenario-based review covered so far.

Evidence status:
- Explained: yes
- Practiced: yes
- Implemented: no
- Tested: no

Remaining:
- Design and implement a bounded Hybrid Workflow + Agent example.
- Add tests for Tool errors, retry limits, authorization boundaries and side-effect safety.
- Review the implementation before marking the topic Completed.

**Next session:** Session 38 — LangChain Fundamentals (per `SESSION_GUIDE.md`).

**Historical note:** Session 33's local runtime verification and review remain unresolved in the existing learning records; starting Session 37 does not imply that Session 33 was verified or completed.


## Session 40 — Tool-Using Agents

**Status:** IN_PROGRESS — started, no learning or implementation evidence recorded yet.

**Scope:** Build an agent using multiple tools with validation and error handling, following `docs/learning/SESSION_GUIDE.md`.

**Next step:** Explain the tool-calling lifecycle and clearly separate model tool selection from application-side validation, authorization, and execution. Then build and test a bounded multi-tool example.

**Status tracking:**
- Explained: not yet
- Practiced: not yet
- Implemented: not yet
- Tested: not yet

Sessions 37, 38, and 39 remain IN_PROGRESS; Session 40 does not supersede their outstanding practical work.
