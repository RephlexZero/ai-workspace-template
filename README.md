# ai-workspace-template

A GitHub template for an **AI knowledge workspace** that keeps Claude (and other
agents) fast and cheap. Knowledge lives as plain markdown in a simple,
index-first layout — no embeddings, no chunking, no vector DB. The agent reads a
small map first and pulls full files only when they're relevant.

This implements the "LLM wiki" pattern, plus a few committed-file tricks that
improve agent efficiency across Claude Code, Codex/Cursor, and Gemini CLI.

## Layout

```
.
├── CLAUDE.md      # navigation protocol + coding rails (lean, <200 lines)
├── AGENTS.md      # symlink → CLAUDE.md  (Codex / Cursor / AGENTS.md-native)
├── GEMINI.md      # symlink → CLAUDE.md  (Gemini CLI)
├── index.md       # the map: one row per wiki page (path + summary + tags)
├── hot.md         # ~500-word "what's in flight right now" — read first
├── log.md         # append-only decision / ingest log
├── raw/           # untouched sources: papers, datasheets, transcripts
├── wiki/          # atomic processed notes (one concept per file)
└── .claude/
    ├── settings.json          # committed permissions (fewer prompts)
    └── commands/              # project slash commands (travel with the repo)
        ├── ingest.md          # /ingest  — raw source → atomic notes + map
        ├── wiki-new.md        # /wiki-new — create one atomic note
        └── wiki-lint.md       # /wiki-lint — audit for staleness / gaps
```

## Why this saves tokens

An agent reads `hot.md` + `index.md` first (both small), then opens only the
specific `wiki/` files a query needs — instead of ingesting the whole repo or a
naive RAG dump. The full knowledge base can be large; per-session context stays
tiny.

## How to use this template

1. Click **Use this template** on GitHub (or clone it) to start a new workspace.
2. Edit the **Project-specific notes** section of `CLAUDE.md` for your domain.
3. Drop source material into `raw/`, then run `/ingest` to distill it into
   atomic `wiki/` notes and update `index.md`.
4. Keep `hot.md` honest as your focus shifts; let `log.md` accumulate.
5. Periodically run `/wiki-lint` to catch staleness, drift, and gaps.
6. Delete `wiki/example-note.md` once you have real notes.

## Portability notes

- **Only committed files travel.** Shell hooks, `core.hooksPath`, and anything
  in `~/.claude/` are per-machine — a fresh web sandbox won't have them. This
  template leans entirely on committed markdown + `.claude/` files.
- `AGENTS.md` and `GEMINI.md` are **symlinks** to `CLAUDE.md`, so every agent
  reads one source of truth. Edit `CLAUDE.md` only.
- Don't `@import` `wiki/`/`raw/` content into `CLAUDE.md` — imports load at
  launch and would defeat the index-first savings.
- `.claude/settings.local.json` is git-ignored for personal overrides.

## Credit

Inspired by Andrej Karpathy's "LLM wiki" idea and the surrounding community
patterns for lean agent memory. Treat the coding rails in `CLAUDE.md` as a
menu, not gospel — generic rules help until they conflict with your repo's
actual conventions.
