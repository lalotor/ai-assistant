# From Foundations to a Mature AI Tool

## A commit-grounded, week-by-week history of the AI Engineering Assistant

**History reviewed through:** `4267bc0` on 2026-11-18  
**Purpose:** Understand what changed, why it mattered, what was learned, and how to explain the journey.

> The project did not become mature by adding one magical feature. It matured by making one layer explicit at a time: orchestration, contracts, retrieval, measurement, observability, runtime boundaries, performance, reliability, controlled revision, and integration.

## The whole journey at a glance

```text
Runnable skeleton → Tools/contracts → Planner/Worker/Reviewer
        → RAG → Hybrid retrieval → Evaluation → Execution traces
        → Runtime/API → Engineering foundation → Performance
        → Reliability → Bounded revision → Integrated local product
```

| Stage | Dates | Main capability | Question answered |
|---|---|---|---|
| Week 1 | Apr 12–13 | CLI, graph, config, logging | Can it run end to end? |
| Week 2 | Apr 22–23 | Typed tools and registry | Can capabilities be extended cleanly? |
| Week 3 | Apr 27 | Planner → Worker → Reviewer | Can reasoning be staged and inspected? |
| Week 4 | May 5–14 | Ingestion, chunking, FAISS, prompt isolation | Can it use internal knowledge? |
| Week 5 | May 18–19 | Hybrid retrieval and reranking | Can it handle both meaning and exact identifiers? |
| Week 6 | Jun 17–23 | Evaluation and failure categories | Can quality be measured? |
| Week 7 | Jul 6–10 | Execution traces | Can a run be explained after the fact? |
| Week 8 | Jul 22–Aug 23 | Reusable runtime and FastAPI | Can interfaces share one core? |
| Foundation hardening | Sep 22–26 | Glossary, skills, seams, tests | Can the project evolve safely? |
| Week 9 | Sep 27–Oct 1 | Latency, tokens, retrieval timings | Where is the cost? |
| Week 10 | Oct 18–20 | Retry, timeout, fallback, abstention | What happens when dependencies fail? |
| Week 11 | Oct 20 | One bounded revision | Is reflection worth its cost? |
| Week 12 | Nov 18 | API, trace store, providers, integration | Can it be demonstrated honestly? |

---

## Week-by-week progression

### Week 1 — Start with a runnable skeleton

**Commits:** `54d49b5` `Initial commit`, `d5b494b` `Simplify over-engineered features`  

The first version established `main.py`, a basic LangGraph graph, agent state, one code-explanation capability, environment validation, logging, pytest configuration, and a generated graph image. The very next change simplified the design instead of protecting it.

**Lesson:** Start with a thin vertical slice; delete premature complexity before expanding.  
**Maturity gained:** A runnable, observable foundation.

> “The first week was not about intelligence. It was about making a small system run and making its shape understandable.”

### Week 2 — Turn capabilities into tools and contracts

**Commits:** `75887e3`, `ad558e7`  

Code Explainer, Doc Retriever, and Architecture Advisor became named tools with typed models and a registry. The graph no longer needed to know every tool implementation detail.

**Lesson:** Explicit inputs, outputs, and registration create a real seam.  
**Maturity gained:** Extensibility and contract-driven design.

> “The assistant became a platform for specialized capabilities rather than one hard-coded behavior.”

### Week 3 — Add explicit multi-agent orchestration

**Commits:** `46066af`, `7abfdea`  

The system became a deterministic pipeline:

```text
START → Planner → Worker → Reviewer → END
```

The Planner routes, the Worker executes, and the Reviewer checks. This separated routing, execution, and quality control into explicit stages with inspectable state.

**Lesson:** Multiple agents matter when responsibilities and transitions are clear—not merely because model calls increase.  
**Maturity gained:** Deterministic orchestration and stage ownership.

### Week 4 — Give it a local knowledge base

**Commits:** `34b3448`, `dcaa42c`, `d2e696e`, `45cd288`, `8445f5e`, `742dd93`  

A realistic corpus was added: Markdown, Python, Java, JavaScript, Terraform, JSON, YAML, tests, and architecture material. The RAG v1 path became:

```text
Documents → ingestion → type-aware chunks → embeddings → FAISS → retrieval
```

Contracts moved to `app/contracts/`; prompts moved to `app/prompts/*.txt`; source metadata traveled with chunks.

**Lesson:** RAG is an evidence pipeline, not just a vector database. Ingestion, chunking, metadata, persistence, prompting, and provenance all matter.  
**Maturity gained:** Grounded answers over inspectable internal documents.

### Week 5 — Make retrieval hybrid

**Commits:** `9feec4a`, `ce00f11`  

Vector search was combined with keyword search, merge, and LLM reranking:

```text
query → vector search + keyword search → merge → rerank → context + sources
```

Vector search helped with concepts; keyword search helped with exact class names, methods, identifiers, and values.

**Lesson:** Developer questions need both semantic similarity and precise lookup.  
**Maturity gained:** Better retrieval coverage and source attribution.

### Week 6 — Build an evaluation loop

**Commits:** `fb1bf44`, `7e768ff`, `1f25f27`  

Curated JSON datasets, a subprocess runner, keyword/source scores, per-question results, progressive saves, and failure classification were added. The runner invoked the real CLI path so initialization was not duplicated.

**Lesson:** A good demo is not a quality measurement. Raw results and failure categories create a learning loop.  
**Maturity gained:** Regression detection and evidence-based iteration.

### Week 7 — Make executions explainable

**Commits:** `92a391a`, `8c300cf`  

`ExecutionTrace` was assembled alongside graph state. It connected a Trace ID to Planner, Worker, Reviewer, retrieval, timing, snapshots, review feedback, and failure information. `QueryResponse` gave CLI and evaluation consumers a typed output shape.

**Lesson:** Observability should answer diagnostic questions structurally, not rely on searching prose logs.  
**Maturity gained:** Explainability, debugging, and reproducibility.

> “Before Week 7 it returned an answer. After Week 7 it could show how it got there.”

### Week 8 — Separate runtime from interface

**Commits:** `3c29e07`, `4f93cfb`, `70ba307`  

`AssistantRuntime` became the reusable application seam. CLI and FastAPI became adapters around it. FastAPI added `/health` and `/ask`, typed request/response models, lifespan initialization, and worker-thread offloading for synchronous graph calls.

```text
CLI ───────┐
           ├── AssistantRuntime ── graph + RAG + tracing
FastAPI ───┘
```

**Lesson:** Keep orchestration in the runtime, not in each interface.  
**Maturity gained:** Interface independence and a path to a usable local service.

### Foundation hardening — Make the project easier to evolve

**Commits:** `8559b5d`, `8813e19`, `5ef3c4f`, `e3b424e`, `3b1a9e5`, `33b3965`, `6664d2c`  

Before the performance work, the project gained `CONTEXT.md`, domain vocabulary, agent skills, project-specific scaffolding skills, deeper tool seams, more tests, fixes for source-path duplication and `none` dispatch, stronger contracts, ADRs, and `docs/AI-WORKFLOW.md`.

**Lesson:** A mature codebase needs a shared language and a repeatable change process.  
**Maturity gained:** Maintainability, testability, and AI navigability.

### Week 9 — Measure cost and performance

**Commits:** `e3a26d8`, `a6b0c63`, `6daeea7`, `ee94f59`, `e7aa19c`  

Instrumentation captured LLM calls, input/output tokens, models, per-stage latency, and retrieval sub-stage latency. The project measured a baseline, identified bottlenecks, skipped trivial reranking when justified, tested changing retrieval `k`, and reverted a change when quality evidence was insufficient.

**Lesson:** Optimization is a quality/latency/token trade-off, not “make it faster.”  
**Maturity gained:** Cost awareness and controlled optimization.

### Week 10 — Engineer for failure

**Commits:** `519380c`, `ca01932`, `3bc4ef4`, `4b5596e`, `79ffb5a`, `11a1e59`  

The system gained bounded provider retries, per-operation timeouts, vector/keyword fallback, invalid-tool rejection, evidence abstention, explicit failure outcomes, content-safe failed traces, and deterministic failure-injection tests.

The project deliberately reserves `recovered` because the provider integration does not expose a stable retry-attempt signal. It reports what it knows instead of inferring recovery from timing.

**Lesson:** Reliability is bounded behavior under failure, not the absence of failure.  
**Maturity gained:** Safe degradation, predictable termination, honest observability.

### Week 11 — Add reflection, but keep it controlled

**Commits:** `79bd526`, `2c049e8`, `87c6892`, `a5a6202`  

The Reviewer gained validated `approve`, `revise`, and `abstain` decisions. Revision requires actionable feedback, reuses existing evidence, is capped at one attempt, and is followed by a final review that cannot loop again.

```text
approve → END
abstain → END
revise → Revision → final Reviewer → END
```

Evaluation showed improvement in some cases, but the gain was narrow and keyword scoring overstated at least one result. Revision therefore remains opt-in and disabled by default.

**Lesson:** Reflection is useful only when bounded, evidence-grounded, and measured.  
**Maturity gained:** Controlled adaptation without open-ended autonomy.

### Week 12 — Integrate into a demonstrable local product

**Commits:** `6d9bced`, `0230826`, `180b5c4`, `fefe974`, `4267bc0`  

The final integration added `/evaluate`, `/trace/{trace_id}`, SQLite trace persistence with seven-day retention, final integration documentation, selectable Gemini, Groq chat with local embeddings, provider-neutral usage metadata, embedding-configuration rebuild behavior, and an updated architecture image.

The honest current description is: **a tested local/internal AI engineering tool, not a public production service**. It still lacks authentication/authorization, shared managed storage, load testing, deployment controls, and full data-governance operations.

**Lesson:** Integration means aligning contracts, traces, evaluation, providers, documentation, and limitations—not merely adding endpoints.  
**Maturity gained:** A coherent, reproducible, explainable local system.

---

## The architectural transformation

### Beginning

```text
CLI → one graph → one model-driven behavior
```

### Middle

```text
CLI → Planner → Worker → Reviewer
                 ↓
             Tool Registry
        ┌────────┼────────┐
   Code Explainer  Doc Retriever  Architecture Advisor
                       ↓
              FAISS + keyword + reranker
```

### Current shape

```text
CLI / FastAPI
      ↓
AssistantRuntime
      ↓
Planner → Worker → Reviewer
                    ├─ approve / abstain
                    └─ revise once → final Reviewer
      ↓
ExecutionTrace → TraceStore / Evaluation / API response
```

| From | To |
|---|---|
| One behavior | Specialized tools behind contracts |
| Opaque model call | Explicit graph stages |
| Model-only knowledge | Local source-attributed retrieval |
| Demo impressions | Curated evaluation artifacts |
| Console output | Structured execution traces |
| Interface-bound orchestration | Reusable runtime seam |
| Happy-path assumptions | Bounded fallback, abstention, and failure |
| Open-ended reflection | One measurable optional revision |
| One provider assumption | Selectable remote/local combinations |

---

## The lessons worth explaining

1. **Start vertically, not broadly.** A thin end-to-end path exposes real integration issues early.
2. **Make boundaries explicit.** Tools, contracts, stages, runtime, traces, and API models reduce caller knowledge.
3. **Treat retrieval as an evidence pipeline.** Search alone does not guarantee a grounded answer.
4. **Measure before changing behavior.** Preserve baselines and revert insufficiently justified optimizations.
5. **Failure behavior is part of the product.** Fallback, abstention, and terminal failure are user-visible behavior.
6. **Controlled complexity beats impressive complexity.** A one-step revision budget is safer than an open-ended loop.
7. **Honest limitations increase credibility.** The project documents no-auth API risk, opaque retry telemetry, and proxy scoring.
8. **Improve the development system too.** Glossary, ADRs, skills, tests, and workflow make future changes safer.

## A five-minute explanation

> “I built a local engineering assistant incrementally over twelve weeks. It started as a small LangGraph CLI and grew into a deterministic Planner–Worker–Reviewer workflow. The Planner selects a specialized tool, the Worker executes it, and the Reviewer checks the result. Documentation questions use hybrid retrieval: vector search for meaning plus keyword search for exact identifiers, followed by reranking and source attribution.
>
> “I added an evaluation runner so quality could be measured instead of judged by demos. Execution traces capture stage timing, retrieval behavior, review decisions, and model usage. The core runtime is separated from the CLI and exposed through a local FastAPI API.
>
> “Later weeks focused on production-minded behavior: token and latency measurement, bounded retries and timeouts, retrieval fallback, evidence abstention, and explicit failure traces. I tested a one-step revision loop, but kept it optional because the gains were narrow and the scoring evidence was imperfect.
>
> “Today it is coherent, explainable, evaluated, observable, and extensible. It is not claimed to be production-ready because authentication, deployment controls, shared storage, load testing, and data governance remain.”

## Most useful history commands

```bash
git log --reverse --date=short --pretty=format:'%h %ad %s'
git show --stat 7abfdea
git show 7abfdea
git diff 54d49b5..7abfdea
uv run pytest --collect-only -q
```

## Current definition of maturity

The project is mature in the sense that its behavior is increasingly **structured, grounded, measurable, observable, resilient, maintainable, and honest**. It remains a local/internal prototype rather than a fully operated production service. Maturity is not a binary label; it is a set of verified behaviors and explicitly accepted gaps.
