# AGENTS.md — Fathom (deep-water pen)

The fathom pen is the Pens's music-production + livecoding surface (sub-bass
weight, riddim/tearout layering, livecoding). Scope and boundaries:

## Scope
- `products/` — standalone checkouts (each its own repo).
- `docs/` — pen-owned documentation; `INTENT-todo.md` is the live intent ledger
  (the private-vs-public boundary table lives there).
- `samples/` — shared sample library.
- `abyss/` — private reverse-engineering workspace (Serum 2, etc.), self-contained;
  see `abyss/README.md` and `abyss/notes/`.

## Governance (override ALL other file docs)
- `products/strudel-mcp/INTENT.md` is the authority: no-loss strudel↔Ableton
  and the private-fork rule.
- `abyss/` is PRIVATE and stays on this system: never push/publish its internals
  (deob notes, RE, vendor). Public repos expose only clean capability.
- Keep private refs out of public READMEs / repos.

Last updated: 2026-11-13
