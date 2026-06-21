# wiki/

**Processed, atomic notes** — the distilled knowledge an agent actually reads.

Rules:
- **One concept per file.** If a note covers two ideas, split it.
- Every note starts with frontmatter (summary + tags) so `index.md` stays cheap
  to scan — see `example-note.md`.
- Link related notes inline so the graph is navigable.
- When you add/rename/retire a note, update `index.md` in the same change.

Organize into subfolders once flat gets unwieldy (e.g. `wiki/architecture/`,
`wiki/decisions/`, `wiki/prior-art/`). Reflect the path in `index.md`.
