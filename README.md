# ReconAgent

**Agentic AI system for supplier document reconciliation.**

ReconAgent reads supplier paperwork (invoices, packing lists, lorry receipts / bills of lading, e-way bills, quality certificates, credit and debit notes) in any format, groups the papers that belong to one shipment, and checks that they agree with each other, with the purchase order and with what the warehouse received. Clean shipments are approved automatically. Only the cases that need a person are handed over, with the evidence and a proposed fix.

Built with **LangChain** and **LangGraph**, **Google Gemini**, **Celery**, **Redis**, **PostgreSQL + pgvector**, **FastAPI** and a **React + TypeScript** web screen.

---

## Contents
1. [What it does](#what-it-does)
2. [Design principle](#design-principle)
3. [Architecture](#architecture)
4. [Agents](#agents)
5. [Guardrails and middleware](#guardrails-and-middleware)
6. [Reliability and cost control](#reliability-and-cost-control)
7. [Human review](#human-review)
8. [Web screen](#web-screen)
9. [Observability](#observability)
10. [Project layout](#project-layout)

---

## What it does

```mermaid
flowchart TD
    classDef ai fill:#EDE7F6,stroke:#7E57C2,stroke-width:2px,color:#311B92
    classDef code fill:#ECEFF1,stroke:#607D8B,stroke-width:2px,color:#263238
    classDef human fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
    classDef good fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
    classDef guard fill:#FDECEA,stroke:#E53935,stroke-width:2px,color:#B71C1C
    classDef hold fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#6D4C00

    subgraph S1["1 · Ingest"]
        A["Upload<br/>PDF, scans, photos, Excel, GST JSON"]:::code --> B["Dedupe<br/>file hash check"]:::code
        B --> C["Read<br/>text, vision per page, Excel, GST JSON"]:::code
        C --> X["Injection guard<br/>strips instruction-like text"]:::guard
    end

    subgraph S2["2 · Understand"]
        D["Classifier agent<br/>identifies type, splits bundles"]:::ai
        E["Extractor agents<br/>one per document family"]:::ai
        F{"Rule checks<br/>pass?"}:::code
        G["Escalate once to<br/>a stronger model"]:::ai
        D --> E --> F
        F -- "no" --> G
    end

    subgraph S3["3 · Verify"]
        H["Group into shipment packs<br/>strong-key matching"]:::code
        I["Match engine<br/>totals, tolerances, PO and goods receipt"]:::code
        J{"Clean?"}:::code
        H --> I --> J
    end

    subgraph S4["4 · Investigate"]
        L["Supervisor agent<br/>routes the pack"]:::ai
        M["Reconciler agent<br/>links related documents"]:::ai
        N["Exception agent<br/>investigates with tools"]:::ai
        O["Proposed fix + supplier email<br/>held for approval"]:::hold
        L --> M --> N --> O
    end

    subgraph S5["5 · Human review"]
        P{"Person decides"}:::human
        Q["Agent resumes<br/>from saved checkpoint"]:::ai
        T["Closed with reason"]:::human
        P -- "approve or edit" --> Q
        P -- "reject" --> T
    end

    K["Auto-approved"]:::good
    S["ERP export<br/>code only, each invoice once"]:::good

    X --> D
    F -- "yes" --> H
    G --> H
    J -- "yes" --> K
    J -- "no" --> L
    O --> P
    X -. "suspicious content" .-> P
    K --> S
    Q --> S
```

| Colour | Meaning |
|---|---|
| Purple | An AI agent does the work |
| Grey | Plain code (exact, free, explainable) |
| Red | Security guard |
| Yellow | Action held until a person approves |
| Orange | A person decides |
| Green | Approved and exported |

- **Any format:** digital PDFs, scanned pages (read by a vision model, one task per page), photos, Excel files and government GST JSON (parsed with no AI).
- **Bundles:** a single scan holding an invoice, a packing list and a lorry receipt is split into separate documents.
- **Duplicates:** the same file, or a scanned copy of an invoice already seen, is caught and not processed twice.
- **Cross-document checks:** quantities, amounts, tax, units and references are compared across the invoice, packing list, lorry receipt, purchase order and goods receipt.
- **Exceptions:** short shipments, price differences, duplicate invoices and suspicious content are investigated by an agent that proposes the resolution and drafts the supplier email.

---

## Design principle

**AI reads documents and investigates problems. Totals, tolerances, matching and every money decision are plain code**, called by agents as a tool, so results are exact, free to compute and explainable. An agent can make a routing decision stricter, never looser, and ERP export is not an agent tool at all.

---

## Architecture

```mermaid
flowchart LR
    classDef ai fill:#EDE7F6,stroke:#7E57C2,stroke-width:2px,color:#311B92
    classDef code fill:#ECEFF1,stroke:#607D8B,stroke-width:2px,color:#263238
    classDef human fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
    classDef store fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    classDef obs fill:#F3E5F5,stroke:#AB47BC,stroke-width:2px,color:#4A148C

    U["Users<br/>AP team, finance"]:::human --> W["Web screen<br/>React + TypeScript"]:::code
    W --> API["FastAPI"]:::code
    API --> Q[("Redis priority queues<br/>urgent, normal, bulk")]:::store
    Q --> RW["Reader workers<br/>parse, OCR, vision"]:::ai
    Q --> AW["Agent workers<br/>classify, extract, reconcile, investigate"]:::ai
    AW --> LLM["Gemini models<br/>small, mid, strong tiers"]:::ai
    RW --> FS[("Object storage<br/>original files")]:::store
    RW --> DB[("PostgreSQL + pgvector<br/>documents, packs, ledger, checkpoints")]:::store
    AW --> DB
    API --> DB
    AW -.-> OBS["LangSmith, Prometheus, Grafana"]:::obs
```

**Two layers of orchestration**

| Layer | Tool | Handles |
|---|---|---|
| Volume | Celery + Redis | Thousands of documents in parallel, priority queues (`urgent` > `normal` > `bulk`), retries, page-level fan-out, redelivery after crashes |
| Judgement | LangChain / LangGraph agents | Inside one document or one shipment pack: what is this, what does it say, do the papers agree, what should happen |

Two worker pools run the pipeline: **reader workers** (parsing, OCR and vision) and **agent workers** (classification, extraction, reconciliation, investigation). They share one LLM rate limit.

**Data stores**

| Store | Used for |
|---|---|
| PostgreSQL | Documents, packs, extracted fields, decisions, cost ledger, agent checkpoints |
| pgvector | Similar past cases, used by the exception agent |
| Redis | Task queues, rate limiting, caching, page-join coordination |
| Object storage | Original files |

---

## Agents

All agents are built with LangChain's `create_agent` and wrapped in the same middleware stack.

| Agent | Model tier | Tools | Output |
|---|---|---|---|
| Classifier | small | `page_text`, `page_image`, `doc_type_catalog` | Classification (document segments; code repairs page coverage) |
| Extractors (one per document family) | small, escalates to strong | `hsn_lookup`, `gstin_check`, `unit_convert` | Strict Pydantic form per document type |
| Supervisor | small | `run_reconciler` (sub-agent as a tool), `pack_overview`, `match_engine` | Route: auto-approve, investigate or human review |
| Reconciler | mid | `pack_overview`, `find_related_docs`, `match_engine`, `tolerance_rules` | Report and proposed links (verified by code) |
| Exception resolver | strong | `po_grn_lookup`, `supplier_history`, `similar_cases`, `duplicate_search`, `match_engine`, plus gated `propose_fix` and `draft_supplier_email` | Finding; write actions wait for a person |

Extraction uses structured outputs validated against Pydantic schemas. Low-confidence or rule-failing extractions are escalated once to a stronger model before reaching a person.

---

## Guardrails and middleware

Middleware wraps every model call, outermost first:

1. **PII masking** (two detectors): bank account and IFSC numbers are masked, with context rules so 12-digit e-way bill numbers are not mistaken for account numbers.
2. **Injection guard** (custom): removes instruction-like lines from documents and tool results, and flags the pack as suspicious content for human review.
3. **Model and tool call limits:** cap a confused agent.
4. **Summarization** (exception agent): long investigations keep fitting in context.
5. **Model fallback and retry:** a backup model and visible retries.
6. **Rate limit** (custom): one Redis token bucket shared by every worker.
7. **Cost ledger** (custom): one row per real API call.
8. **Confidence gate** (custom): low confidence goes to a person.
9. **Human-in-the-loop:** write tools wait for approval.

---

## Reliability and cost control

**Never pay twice**, in four layers:
- File hash check at ingestion.
- Invoice-level deduplication after reading.
- Task claims with leases and an LLM response cache, so a crashed or redelivered task does not repeat paid calls.
- Idempotency keys on emails and ERP exports.

Other controls:
- **Crash safety:** work is redelivered after a worker stops, with no loss and no duplicate effects.
- **Priority queues:** urgent documents are never blocked behind bulk batches.
- **Cost tracking:** every model call is recorded and reported per document and per agent.
- **Fallback models:** the system keeps running if a model fails or is rate limited.

---

## Human review

The exception agent investigates and proposes, but its write actions (`propose_fix`, `draft_supplier_email`) are held until a person decides.

- Approval is **role-based with amount limits**: for example, an AP executive cannot approve a pack above a set threshold, and a finance manager can.
- The person can **approve, edit or reject**. The agent then resumes from its saved checkpoint (LangGraph with a PostgreSQL checkpointer).
- Approved supplier emails go to an outbox with idempotency keys.
- ERP export is plain code and exports each approved invoice exactly once.

---

## Web screen

A React + TypeScript app (Vite, Tailwind CSS, TanStack Query):

| Page | What it shows |
|---|---|
| Overview | What the system does, the journey of a paper, the agents and guardrails, live headline numbers |
| Upload | Drag-and-drop for any format, with batch priority and upload progress |
| Live batches | Progress by document stage, packs, and both worker pools' queues |
| Review queue | Packs by status; the money, the agent's finding, the issues, line-by-line matching, the original papers beside what was read, and held actions to approve, edit or reject |
| Export to ERP | Code-only export with a CSV preview, and the supplier emails sent after approval |
| Monitoring | Automation rate, routing, AI cost per document and per agent |

---

## Observability

- **LangSmith:** traces for agent steps, prompts, tool calls and tokens, tagged with document and pack IDs.
- **Prometheus and Grafana:** queue depth, task failures, rate-limit waits, cost and automation metrics.
- **Structured logs** carrying document, pack and trace IDs, and OpenTelemetry traces per document.

---

## Project layout

```
app/
  agents/        agents, prompts, vision, LLM setup, context
    middleware/  middleware stack and custom middleware
    tools/       read tools and gated write tools
  api/           FastAPI
  db/            models, session, seed data
  ingestion/     format readers and file storage
  observability/ logging, metrics, tracing
  rules/         match engine, validation, deduplication, normalization
  services/      pipeline, grouping, packs, quality
  ui/            serves the web screen and forwards API calls
  workers/       Celery app, tasks, rate limiting
web/             React + TypeScript web screen
datagen/         synthetic test data with planted problems and ground truth
eval/            accuracy evaluation against ground truth
tests/           unit and end-to-end tests
monitoring/      Prometheus and Grafana configuration
```
