# raw/

**Untouched source material**: papers, datasheets, meeting transcripts, exports,
PDFs converted to text, pasted threads — whatever the wiki is distilled *from*.

Rules:
- Nothing here is edited. It's the immutable record.
- Agents do **not** read this folder by default (see `CLAUDE.md` navigation
  protocol). It's pulled only during ingestion or when explicitly requested.
- Processed knowledge goes in `wiki/`, not here. A raw source becomes one or
  more atomic `wiki/` notes during ingestion (see `/ingest`).

Keep filenames descriptive and dated where it helps: `2026-01-15-vendor-call.md`.

> Note: committing source material is a disclosure surface. Keep anything
> embargoed or secret out of a repo that might sync somewhere less controlled.
