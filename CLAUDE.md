# CLAUDE.md

## Revising manuscripts with this repository

When a user asks you to revise, humanize or tighten scientific prose, follow
[`skill/SKILL.md`](skill/SKILL.md). Before each session, fetch the live files from `main`:

- `https://raw.githubusercontent.com/faysalchowdhoury/scholar-humanize/main/skill/SKILL.md`
- `https://raw.githubusercontent.com/faysalchowdhoury/scholar-humanize/main/state/live_cadence_model.json`
- `https://raw.githubusercontent.com/faysalchowdhoury/scholar-humanize/main/state/exemplars.json`
- `https://raw.githubusercontent.com/faysalchowdhoury/scholar-humanize/main/state/dynamic_blocklist.json`

Then run the Writer ↔ Critic loop:

1. `lint` the text to get a baseline.
2. Rewrite to fix the findings. Use short anchor sentences, active verbs and varied openers.
   Remove cross-section boilerplate. Use no slang or contractions, and no blocked AI phrases.
3. Run `lint`, `verify-facts`, `verify-bib` and `critic` again.
4. Repeat until there are no `[HIGH]` findings, `verify-facts` prints PASS, and the critic
   guardrail penalty is below 0.3.

Never change citations, numbers, math, labels or references. Never invent content.

## Working on the code

- Layout: `src/scholar_humanize/` holds one module per analysis, `cli.py` is the entry point,
  and `tests/` holds one test file per area.
- Checks: `pip install -e .`, then `ruff check .` and `pytest -v`. Both must pass. Tests must
  not use the network (`tests/conftest.py` blocks `urlopen`).
- Core dependencies stay at numpy and matplotlib (plus pytest and ruff). Heavy ML packages
  go only in the `[train]` and `[detect]` extras and are imported lazily.
- `state/` is written by the `continual_train.yml` workflow. Do not hand-edit generated files
  there. `academic_anchors.jsonl` is curated and may be extended.
- Every file in `state/` must stay small and diff-friendly: JSON with indent=2, and JSONL
  with sorted keys.
