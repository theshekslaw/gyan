# Architecture — gyan

## Purpose

**Research paper scheduler + arXiv fetcher.** Deliberately minimal: gyan does not extract, embed, or store anything itself. It only:

1. **Schedules** — when to look for new papers (cron, arXiv topic feeds).
2. **Fetches** — arXiv metadata + PDF bytes.
3. **Registers the paper JSON-Schema** with brain on startup (idempotent).
4. **Calls `brain.ingest` via MCP** with `{kind: "paper", mime: "application/pdf", content: <pdf_bytes>, metadata: {...}}`.

**Brain does everything else** — PDF extraction (PyMuPDF/pdfplumber), chunking, LLM enrichment (via model_engine), graph edges, SurrealDB + MinIO writes. Gyan doesn't own any of that.

## Non-purposes

- **Not an extractor.** No PyMuPDF, no pdfplumber, no HTML parsing in this repo. Brain owns extraction.
- **Not a knowledge store.** `shek_brain` owns SurrealDB and MinIO.
- **Not an LLM client library.** `model_engine` owns Ollama / provider swapping. Gyan never calls model_engine directly — brain does that during ingest.
- **Not a general research tool** — arXiv first; add sources one at a time.
- **Not a UI.** `shek_brain_ui` reads what brain stores.

## Position in the stack

```
                    ┌──────────────────┐
                    │      gyan        │  ← scheduler + arXiv fetcher only
                    │  cron scheduler  │
                    │  arXiv API       │
                    │  paper schema    │
                    └────────┬─────────┘
                             │ MCP: brain.ingest(kind=paper,
                             │      mime=application/pdf, content=<bytes>)
                             ▼
                    ┌──────────────────────────────────┐
                    │           shek_brain             │
                    │  extract (PyMuPDF, pdfplumber)   │
                    │  chunk + embed (via model_engine)│
                    │  register schema + graph edges   │
                    │  persist to SurrealDB + MinIO    │
                    └──────────────┬───────────────────┘
                                   │ HTTP: /task/{embed,summarize_paper,mindmap}
                                   ▼
                        ┌─────────────────────┐
                        │    model_engine     │
                        │  Ollama task router │
                        └─────────────────────┘
```

Gyan never calls model_engine directly. Brain does that during ingest.

## Key design decisions

1. **Gyan owns the paper schema.** On startup it calls `brain.register_schema("paper", <JSON-Schema>)`. If the schema evolves, gyan bumps its own version and re-registers. Brain doesn't know what a paper looks like — it's just a registered kind.
2. **Gyan declares expected graph edges** (`CITES`, `MENTIONS`, `AUTHORED`) as metadata sent alongside ingest, so brain knows how to structure edges even though it's kind-agnostic.
3. **Brain does extraction — not gyan.** Gyan ships raw PDF bytes over MCP. Brain has the extraction pipeline (PyMuPDF + pdfplumber) and does the whole ingest atomically. Consequence: brain M4 (PDF ingest) is on the critical path for gyan v0.1.
4. **Scheduler is the primary contribution.** Cron + Temporal workflows for daily arXiv crawl. On-demand endpoint for ad-hoc paper submission.
5. **All external calls via MCP** (with an HTTP fallback in the client for tests / disaster). One client class per upstream service.
6. **Source adapters are pluggable.** `src/gyan/sources/arxiv.py` today. When adding `openreview.py`, no other file changes.

## Module map (target)

```
src/gyan/
├─ __init__.py
├─ main.py                       # Temporal worker + FastAPI (on-demand endpoints)
├─ settings.py                    # BaseServiceSettings + endpoints for brain (MCP)
├─ domain/
│  ├─ paper.py                    # Pydantic Paper (just the metadata gyan sees)
│  ├─ graph.py                    # declared edge types (CITES, AUTHORED, MENTIONS)
│  └─ schema.py                   # JSON-Schema exported for brain.register_schema
├─ sources/
│  ├─ base.py                     # PaperSource Protocol (find_new, fetch_pdf)
│  └─ arxiv.py                    # feed reader + PDF downloader
├─ clients/
│  └─ brain.py                    # MCP client (register_schema, ingest, get) + HTTP fallback
├─ scheduler/
│  ├─ cron.py                     # topic-driven cron config
│  └─ dedupe.py                   # "already sent to brain?" check
├─ workflows/
│  ├─ daily_crawl.py              # Temporal workflow: run each morning
│  └─ on_demand.py                # Temporal workflow: user submits an arXiv id
├─ api/
│  ├─ routes.py                   # /health, POST /papers, GET /papers/{id}/status
│  └─ deps.py
```

Deliberately no `extract/` or `enrich/` here.

## Public surfaces

### HTTP (v0.1)
| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Self + engine + brain reachability |
| POST | `/papers` | Body: `{arxiv_id}` — triggers OnDemandPaperWorkflow |
| GET | `/papers/{id}/status` | Workflow status (queued, extracting, enriching, ingesting, done, failed) |
| POST | `/schemas/sync` | Re-register the paper JSON-Schema with brain (idempotent) |

### Temporal workflows
- `DailyDigestWorkflow` — cron 07:00 IST. Fetch new papers matching your topics → for each: `OnDemandPaperWorkflow`.
- `OnDemandPaperWorkflow(arxiv_id)` — fetch → extract → enrich → ingest to brain.

## Paper schema — what gyan sends to brain

Illustrative — actual definition in `src/gyan/domain/schema.py`. This is the *input* metadata gyan supplies; brain extends it with sections, figures, tables, embeddings, mindmap as part of ingestion.

```python
class Paper(BaseModel):
    arxiv_id: str                    # canonical id: e.g. "1706.03762"
    version: str                     # arXiv version tag: e.g. "v5"
    title: str
    authors: list[str]
    published: date
    abstract: str
    pdf_url: str                     # arXiv PDF URL for provenance
    topics: list[str]                # arXiv categories: cs.CL, cs.LG, ...
```

Graph edges gyan declares (brain will resolve targets and create nodes as needed):

```python
EDGE_TYPES = [
    ("Paper", "CITES", "Paper"),
    ("Paper", "MENTIONS", "Concept"),
    ("Author", "AUTHORED", "Paper"),
]
```

Everything below this schema (sections, figures, chunks, embeddings, summary, mindmap) is produced *by brain during ingest*. Gyan doesn't read them back typically — the frontend does.

## Not-yet-decided

- **README rewrite.** Existing README says Poetry + Miniconda; we switched to uv. Rewrite as part of M1.
- **Multi-source support timeline.** OpenReview / Semantic Scholar / Nature — add one per release.
- **Batch vs stream ingestion.** For daily digest we likely batch (Temporal parallel activities); on-demand is one paper. Keep both paths.
- **Where MCP client comes from.** `shek_common_utility` v0.2+ should export a shared MCP client (see that repo's plan `01-v0.2-brain-client-alignment.md`) so gyan doesn't rebuild it.
