---
description: Ingest a raw source into atomic wiki notes and update the map
argument-hint: [path-to-raw-file or description of source]
---

Ingest a source into the wiki following this repo's navigation/maintenance
protocol (`CLAUDE.md`).

Source: $ARGUMENTS

Steps:
1. If the source isn't already in `raw/`, save the original there untouched
   (descriptive, dated filename).
2. Read the source and extract its distinct concepts.
3. For each concept, create or update an **atomic** note in `wiki/` — one
   concept per file, with frontmatter (`summary`, `tags`, `related`, `updated`)
   matching `wiki/example-note.md`. Reuse existing notes instead of duplicating.
4. Add/refresh the matching rows in `index.md`.
5. Refresh `hot.md` if this shifts the current focus.
6. Append a dated entry to `log.md` noting what was ingested.

Keep notes tight and cross-linked. Report which files you created vs. updated.
