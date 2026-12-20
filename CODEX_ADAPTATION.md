# Codex adaptation notes

This installed copy is used from Codex. This skill targets Codex and compatible coding agents (Claude Code is not supported). Use ordinary conversation or explicit local assumptions when the task is sufficiently specified.

Migration performed locally:
- Restored sparse checkout paths for `assets/`, `references/`, and `scripts/`.
- Use `assets/template-swiss.html` as the single HTML deck template.
- Use `scripts/validate-swiss-deck.mjs` for structural validation.
- Keep provenance out of generated decks and PDFs.
