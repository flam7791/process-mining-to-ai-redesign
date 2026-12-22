# Changelog

## v0.1.1 - 2026-12-22

No behaviour change.

- System card: intended use, what is out of scope, how it can fail, evaluation and human oversight.
- `aief check --strict` in CI, so the repository is held to the portfolio's engineering standards.
- Repository hygiene, no behaviour change: Dependabot for GitHub Actions; actions/checkout and actions/setup-python at v7, as in the platform repositories; SECURITY.md and CITATION.cff; AGENTS.md for coding agents.

## v0.1.0 - 2026-11-18
- First public version: `pm2ai` (event-log loading, synthetic warranty-claim generator, process mining, AI-fit with hard autonomy caps, redesign proposals with explicit assumptions, Markdown and JSON report).
- `redesign-memo` Claude skill v0.1.0: one-page memo for the process owner, grounded only in facts.json, with a self-check and a decision table left for the owner.
- 22 unit tests (pipeline and memo checker), 10 memo eval cases (8 must-pass, all passing, model-run), CI workflow.
