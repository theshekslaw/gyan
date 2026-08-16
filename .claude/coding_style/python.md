# Python style — gyan

Canonical style lives in `shek_common_utility`:

<https://github.com/theshekslaw/shek_common_utility/blob/main/.claude/coding_style/python.md>

## gyan-specific rules

- **Thin domain adapter.** No storage, no LLMs owned here. Every persistence call goes to `shek_brain`. Every LLM call goes to `model_engine`. If you're tempted to import `surrealdb` or `pydantic_ai` — stop and check the layering.
- **All external calls prefer MCP transport.** HTTP fallback is only for when MCP is not usable (e.g., inside a container without the MCP client wired). Keep both transports behind a single client abstraction.
- **arXiv adapters** live in `src/gyan/sources/` (one module per source: `arxiv.py`, later `openreview.py`, `nature.py`, etc.).
- **Paper domain models** live in `src/gyan/domain/paper.py` — pure Pydantic, no I/O. This is the schema you register with `brain.register_schema`.
- **Graph relationships** (e.g., `Paper CITES Paper`, `Paper MENTIONS Concept`) declared in `src/gyan/domain/graph.py`. Registered with brain on startup.
- **No print()**. Use `shek_common_utility.get_logger()`.
