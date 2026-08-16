# Architecture — gyan

## Purpose

**Research paper backend.** A thin domain adapter that turns raw academic papers into structured knowledge inside `shek_brain`, using `model_engine` for all LLM work. Owns exactly two things:

1. **Domain schema for papers** — Pydantic models + JSON-Schema, registered with brain on startup.
2. **The pipeline** — arXiv fetch → extract → LLM enrich → brain ingest.

Everything else (storage, embeddings, model routing, graph traversal) belongs upstream.

## Non-purposes

- Not a knowledge store. `shek_brain` owns SurrealDB and MinIO.
- Not an LLM client library. `model_engine` owns Ollama / provider swapping.
- Not a general research tool — arXiv first; add sources one at a time.
- Not a UI. `shek_brain_ui` reads what gyan writes.

## Position in the stack

```
                    ┌──────────────────┐
                    │      gyan        │  ← this repo (research paper backend)
                    │  arXiv fetch,    │
                    │  paper schema,   │
                    │  pipeline        │
                    └────┬─────────┬───┘
                MCP call │         │ MCP call
                         ▼         ▼
              ┌──────────────┐  ┌──────────────┐
              │ model_engine │  │  shek_brain  │
              │  chat        │  │  ingest      │
              │  summarize   │  │  search      │
              │  mindmap     │  │  register_   │
              │  embed       │  │    schema    │
              └──────┬───────┘  └──────┬───────┘
                     ▼                 ▼
                   Ollama       SurrealDB + MinIO
```

## Key design decisions

1. **Domain owns its schema.** On startup, gyan calls `brain.register_schema("paper", <JSON-Schema>)`. If the schema evolves, gyan bumps its own version and re-registers. Brain doesn't know what a paper looks like — it's just a registered kind.
2. **Graph relationships also owned here.** Gyan declares its edges (`CITES`, `MENTIONS`, `AUTHORED`, `HAS_FIGURE`) and how to derive them. Ingest sends nodes + edges to brain; brain persists them.
3. **All external calls via a single client abstraction.** Both `model_engine` and `brain` are speakable via MCP (primary) or HTTP (fallback). One client class per service, transport pluggable.
4. **Temporal workflows** for anything longer than a single request. Daily crawl, on-demand paper submission, back-fill of concepts across old papers. Temporal is the durable driver.
5. **Extraction is deterministic-first, LLM-second.** PyMuPDF + pdfplumber pull text/figures/tables/refs without model calls. LLM comes in for summary + mindmap + entity linking only.
6. **Source adapters are pluggable.** `src/gyan/sources/arxiv.py` today. When adding `openreview.py`, no other file changes.

## Module map (target)

```
src/gyan/
├─ __init__.py
├─ main.py                       # Temporal worker + FastAPI (on-demand endpoints)
├─ settings.py                    # BaseServiceSettings + endpoints for engine + brain
├─ domain/
│  ├─ paper.py                    # Pydantic Paper, PaperSummary, Author, Figure, Table
│  ├─ graph.py                    # edge kinds + derivation rules
│  └─ schema.py                   # JSON-Schema exported for brain.register_schema
├─ sources/
│  ├─ base.py                     # PaperSource Protocol
│  └─ arxiv.py                    # feed + fetch
├─ extract/
│  ├─ pdf.py                      # PyMuPDF + pdfplumber
│  └─ text.py                     # HTML/plain-text fallback
├─ clients/
│  ├─ model_engine.py             # MCP + HTTP (thin wrapper — reuses shek_common_utility)
│  └─ brain.py                    # MCP + HTTP
├─ pipeline/
│  ├─ ingest.py                   # extract → enrich → send to brain
│  └─ enrich.py                   # calls model_engine (summarize, mindmap, embed)
├─ workflows/
│  ├─ daily_digest.py             # Temporal workflow: cron-triggered
│  └─ on_demand.py                # Temporal workflow: user submits an arXiv id
├─ api/
│  ├─ routes.py                   # /health, POST /papers, GET /papers/{id}/status
│  └─ deps.py
└─ mcp/                            # (optional) expose gyan's own tools over MCP if useful
```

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

## Paper schema (canonical, owned here)

The exact JSON-Schema lives in `src/gyan/domain/schema.py`. Illustrative shape:

```python
class Paper(BaseModel):
    arxiv_id: str
    title: str
    authors: list[Author]
    year: int
    abstract: str
    sections: list[Section]
    figures: list[Figure]
    tables: list[Table]
    references: list[Reference]
    summary: PaperSummary            # from model_engine.summarize_paper
    mindmap_mermaid: str             # from model_engine.mindmap
    embeddings: dict[str, list[float]]   # per-chunk keys
    minio_blobs: dict[str, str]      # keys: source_pdf, figures, tables
```

Graph edges declared alongside:

```python
EDGE_TYPES = [
    ("Paper", "CITES", "Paper"),
    ("Paper", "MENTIONS", "Concept"),
    ("Author", "AUTHORED", "Paper"),
    ("Paper", "HAS_FIGURE", "Figure"),
]
```

## Not-yet-decided

- **README rewrite.** Existing README says Poetry + Miniconda; we switched to uv. Rewrite as part of M1.
- **Multi-source support timeline.** OpenReview / Semantic Scholar / Nature — add one per release.
- **Batch vs stream ingestion.** For daily digest we likely batch (Temporal parallel activities); on-demand is one paper. Keep both paths.
- **Where MCP client comes from.** `shek_common_utility` v0.2+ should export a shared MCP client (see that repo's plan `01-v0.2-brain-client-alignment.md`) so gyan doesn't rebuild it.
