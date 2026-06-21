---
description: Audit the wiki for staleness, drift, and gaps
---

Lint this workspace and report findings — do **not** make changes unless asked.

Check:
1. **Index sync** — every `wiki/` page has an `index.md` row and vice versa;
   summaries in the index match each note's frontmatter `summary`.
2. **Atomicity** — flag notes covering more than one concept (candidates to
   split).
3. **Staleness** — notes whose `updated` date is old relative to related
   activity in `log.md`; `hot.md` older than ~1 week.
4. **Dead links** — relative links between notes that don't resolve.
5. **Orphans** — notes nothing links to and the index barely describes.
6. **Gaps** — topics referenced in `log.md`/`hot.md` with no wiki page.

Output a prioritized punch list. Offer to fix the easy items in a follow-up.
