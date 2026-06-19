# Menu Management — Engineering Work Samples

> Eight core features from a **POS menu-item-management** tool: a Django backend plus a
> Vue / AG Grid frontend for safely bulk-editing thousands of menu items, where a
> single bad edit can corrupt the price the register charges.
>
> **Stack:** Django backend (`backend/pos/`) · Vue.js + AG Grid frontend (`frontend/src/`) · pandas bulk processing
> **Source:** cited at the top of each sample (backend layers 1–6, frontend layers 7–8)

---

## The eight samples

Ranked as a blend of **business impact** and **technical sophistication**. Each file
has verbatim (trimmed) source, an explanation of how it works, and the value it delivers.

| # | Sample | One-line pitch | Primary value |
|---|--------|----------------|---------------|
| 1 | [Per-Field JSON History & Timestamped Undo](./mm-01-per-field-json-history-and-timestamped-undo.md) | Per-field change history with surgical, timestamp-grouped undo — restores exactly the records and fields an operation touched, nothing else | **Data safety + audit trail** |
| 2 | [Price-Level-Aware Bulk Update](./mm-02-price-level-aware-bulk-update.md) | Domain-specific parsing of POS price levels so a bulk edit can't fat-finger the price the register charges | **Revenue integrity** |
| 3 | [Pandas Bulk-Processing Pipeline](./mm-03-pandas-bulk-processing-pipeline.md) | Vectorized pandas processing that keeps performance and safety uniform across thousand-row datasets | **Performance + scale** |
| 4 | [POS-Format Import Sanitization](./mm-04-pos-format-import-sanitization.md) | Reasons-about-and-extends one hazard at a time, taming CSV-*shaped*-but-not-CSV-*safe* POS export files | **Robust ingestion** |
| 5 | [POS-Format-Aware Export](./mm-05-pos-format-aware-export.md) | Download mirrors the visible-column grid state and emits a POS-faithful format | **Output fidelity** |
| 6 | [Dynamic ORM Filter & Exclusion Builder](./mm-06-dynamic-orm-filter-query-builder.md) | Builds arbitrary filter/exclude queries from request shape without string-concatenating SQL (brittle + injection-prone) | **Extensible, safe querying** |
| 7 | [AG Grid Quick Search & ID-Paste Filter](./mm-07-aggrid-quicksearch-and-id-paste-filter.md) | Multi-term quick search plus paste-a-column-of-IDs to isolate exactly the rows you need | **Data-finding UX** |
| 8 | [AG Grid State Persistence](./mm-08-aggrid-state-persistence.md) | Persists columns, order, and filters automatically once data is ready — without saving so aggressively it thrashes | **UX continuity** |

---

## Reading order

- **Skimming for breadth?** Read **1** (history + undo) and **2** (price-level safety) — the data-safety core.
- **Evaluating depth?** Read **1 → 2 → 3 → 4** for the backend, then **7 → 8** for the AG Grid frontend craft.

*All code excerpts are verbatim from the project source, trimmed with `# ...` / `// ...` elisions for focus. File paths are cited at the top of each sample.*
