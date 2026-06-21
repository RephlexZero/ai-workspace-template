# Workspace operating guide

This repo is an **AI knowledge workspace** built on the "LLM wiki" pattern:
knowledge lives as plain markdown, and agents read a small map first and pull
full files only when relevant. Keep this file lean — it loads into context at
the start of every session.

## Navigation protocol (read in this order)

1. **`hot.md`** — what's in flight right now (~500 words). Read it first, every
   session. It's your fast cache before touching the rest.
2. **`index.md`** — the map. One line per `wiki/` page with its path and a
   one-line summary. Scan this to decide what's relevant.
3. **`wiki/…`** — open only the specific pages the index flags as relevant to
   the task. Do **not** read the whole folder.
4. **`raw/…`** — original source material. Never read unless explicitly told to,
   or unless a wiki page is missing and you're ingesting a new source.

Rationale: reading `hot.md` + `index.md` first (small) and opening only the
needed `wiki/` files keeps per-session context tiny. Loading everything defeats
the entire point — do not `@import` `wiki/` or `raw/` content into this file.

## Maintenance protocol (after meaningful work)

- Append a dated line to **`log.md`** describing what changed or was decided.
- Update **`index.md`** if any `wiki/` pages were added, renamed, or retired.
- Refresh **`hot.md`** if the current focus shifted.
- Keep `wiki/` notes **atomic**: one concept per file, with a one-line summary
  and tags at the top so the index stays cheap to scan.

## Coding & collaboration rails

Treat these as a menu, not gospel — trim or extend to fit this repo's actual
patterns. They conflict with project conventions sometimes; the project wins.

- **Surgical changes.** Touch only what the task needs. No drive-by refactors of
  code you weren't asked to change.
- **Verify before claiming done.** Run it, show the check, paste the output.
  Don't assert success you haven't observed.
- **Ask when genuinely uncertain.** A clarifying question beats a confident
  guess that has to be unwound later.
- **No sycophancy.** If a request is wrong, risky, or based on a wrong premise,
  say so plainly and propose the better path.
- **Match the surrounding code.** Naming, comment density, and idioms should
  read like what's already there.

## House rules

- Keep this file under ~200 lines; long memory files dilute adherence.
- Everything that should travel between machines/editions must be a **committed
  file** — shell hooks, `~/.claude/` config, and `core.hooksPath` are per-machine
  and won't follow a fresh web sandbox.
- `AGENTS.md` and `GEMINI.md` are symlinks to this file so Codex/Cursor and
  Gemini CLI read the same source of truth. Edit `CLAUDE.md` only.
- Run `/memory` to confirm which files actually loaded if behavior looks off.

## Project-specific notes

<!-- Replace this section with details about YOUR project: the domain, the key
     directories, build/test commands, and any conventions an agent must know.
     For a code repo, this is where an architecture map of the workspace goes. -->

- Build/test: _TODO_
- Key directories: _TODO_
- Conventions: _TODO_
