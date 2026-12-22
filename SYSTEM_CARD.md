# System card: process-mining-to-ai-redesign

| | |
|---|---|
| Type | Process mining on an event log, AI-fit rules and a redesign proposal |
| Model | The code is deterministic, has no dependencies, makes no model or network call and runs offline. The optional Claude skill `agent/redesign-memo` drafts the memo for the process owner. |
| Stage | Prototype on synthetic data; [OPERATIONS.md](OPERATIONS.md) is a sample operating model |

## Intended use

Help a process owner decide which redesign proposals deserve a pilot.

## Out of scope

- Implementing or approving a change
- Raising autonomy: decisions stay at assist, high-risk and financial steps at draft-and-approve
- Evaluating individual staff

## Data

A synthetic, seeded log. A real log can show how each person works: aggregate by role, and agree the
use with staff representatives where the law requires it.

## How it can fail

- **The log misses work done outside the system.** Mining shows only what was recorded.
- **The estimate is read as a result.** Cycle times after redesign are recomputed under stated
  assumptions.
- **A wrong number that exists elsewhere in the data.** The checker compares numbers by value, not
  by meaning.
- **The catalogue is optimistic.** Risk and authority are filled in by the process owner; the
  autonomy caps follow from them.

## Evaluation

22 unit tests and a reproducible end-to-end run, in CI. Memo: 8 of 8 must-pass cases, model-run with
Claude.

## Human oversight

The owner decides on each proposal. Nothing is approved, sent or implemented by the tool.

## Running without a commercial API

The code never needs one. The skill's instructions are plain text and can be given to a local
open-weight model, but they have been evaluated with Claude only: run the ten cases in
`evals/EVALS.md` on the model you choose, and screen its output with `evals/check_memo.py`, before
relying on it.
