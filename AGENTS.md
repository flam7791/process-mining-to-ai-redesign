# AGENTS.md

Instructions for coding agents working in this repository.

## Commands

```bash
python -m unittest discover -s tests -v
PYTHONPATH=src python -m pm2ai generate --cases 600 --seed 7 --out data/sample_event_log.csv
PYTHONPATH=src python -m pm2ai analyze data/sample_event_log.csv --out reports/latest
python evals/check_memo.py reports/example/facts.json reports/example/memo.md
python tools/check_limits.py --platform claude-skill agent/redesign-memo
python tools/scrub_check.py .
```

## Invariants nobody may weaken

1. Measured and estimated never mix: the miner reports only what timestamps show; estimates live in their own section with their assumptions.
2. Hard caps beat scores: an AI-fit score can rank a step, never lift it above its autonomy cap.
3. Rework before automation: a loop a third of cases go through is removed before anything in it is automated.
4. The model only writes prose; every number in the memo comes from facts.json (`evals/check_memo.py`).
5. No runtime dependencies; synthetic, seeded data only.
