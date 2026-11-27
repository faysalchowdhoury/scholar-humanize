---
name: scholar-humanize
description: Revise scientific manuscript prose (.tex, .md, .txt) for natural human cadence with a Writer-Critic loop backed by the scholar-humanize CLI. Use when editing a paper, abstract or section to remove AI-style patterns (uniform sentence lengths, repeated openers, stacked hedges, boilerplate, stock AI vocabulary) while keeping every citation, number, equation and label unchanged.
---

# scholar-humanize: Writer ↔ Critic revision

Use this skill for prose the user wrote or is accountable for. Improve clarity and rhythm.
Never invent results, citations or numbers. Remind the user to follow their venue's
AI-disclosure policy if they ask about it.

## 0. Load the live model (every session)

Fetch these four files from `main`. They change every six hours.

```
https://raw.githubusercontent.com/faysalchowdhoury/scholar-humanize/main/skill/SKILL.md
https://raw.githubusercontent.com/faysalchowdhoury/scholar-humanize/main/state/live_cadence_model.json
https://raw.githubusercontent.com/faysalchowdhoury/scholar-humanize/main/state/exemplars.json
https://raw.githubusercontent.com/faysalchowdhoury/scholar-humanize/main/state/dynamic_blocklist.json
```

From them, take:

- From `live_cadence_model.json`: `mean_sentence_len`, `target_burstiness` and `targets`
  (mean 15–20 words, cap 35, one anchor of 8 words or fewer per 150 words, FK grade 10–16).
- From `exemplars.json`: up to three `pairs` (before → after) to use as style references.
  Use them for rhythm only. Never copy their content.
- From `dynamic_blocklist.json`: every `phrase` in `phrases`. None may appear in your output.

Install the CLI if it is missing. Save the blocklist where `lint` can read it.

```bash
pip install "git+https://github.com/faysalchowdhoury/scholar-humanize.git"
mkdir -p .sh_state && curl -fsSL https://raw.githubusercontent.com/faysalchowdhoury/scholar-humanize/main/state/dynamic_blocklist.json -o .sh_state/dynamic_blocklist.json
```

## 1. Baseline (Critic)

```bash
cp paper.tex paper.orig.tex
scholar-humanize lint paper.tex --state-dir .sh_state --histogram   # add --profile biomedical|social-science if relevant
```

If the user has past papers, use their voice: run
`scholar-humanize fingerprint their_papers/ -o .sh_state/style_fingerprint.json`, then lint
with `--profile custom --fingerprint .sh_state/style_fingerprint.json`.

## 2. Rewrite (Writer)

Work one paragraph at a time. Fix `[HIGH]` findings first, then `[MEDIUM]`.

- **Anchor sentences.** Each paragraph of about 150 words needs at least one sentence of
  8 words or fewer that states a result or claim plainly.
- **Varied rhythm.** No three consecutive sentences within ±5 words of each other. Split
  sentences over 35 words at the main clause.
- **Active verbs.** Turn nominalizations back into verbs and name the agent ("We measured",
  not "Measurement was performed"). Cut stacked passives.
- **Varied openers.** No three sentences in a row that start with the same word or the same
  pattern (*The X…*, *This X…*, *However,…*).
- **One claim, one place.** Remove cross-section boilerplate. The Conclusion must not
  restate the Abstract word for word.
- **Formal register.** No slang, no contractions, no exclamation marks, no second person.
- **Blocked phrases.** No Tier-1/Tier-2 AI vocabulary (*delve, crucial, comprehensive,
  robust, facilitate, furthermore, notably, leveraging, testament to, pivotal, seamless*…) and
  nothing from the live blocklist. Do not swap in rarer synonyms. Use plain words.
- **Punctuation.** No semicolon chains and no mid-sentence em-dashes. Keep one hedge per
  claim, matched to the strength of the evidence. Avoid *not X but Y* framing and
  decorative triplets.
- **Hands off.** Never edit math, `\cite{}`, `\citep{}`, `\citet{}`, `[@key]`, `\ref{}`,
  `\label{}`, numbers, confidence intervals, table or figure numbers, or commit hashes.

## 3. Verify (Critic), then loop

```bash
scholar-humanize lint paper.tex --state-dir .sh_state --fail-on medium
scholar-humanize verify-facts paper.orig.tex paper.tex          # must print PASS
scholar-humanize verify-bib refs.bib --tex paper.tex            # no NOT_FOUND / MISMATCH / MISSING_KEY
scholar-humanize critic paper.tex --original paper.orig.tex --state-dir .sh_state
```

Repeat steps 2 and 3 until all of these hold:

1. `lint` reports no `[HIGH]` findings, and `[MEDIUM]` findings stay flat or fall.
2. `verify-facts` prints `PASS`. Any diff means you changed a fact, so revert that edit.
3. `critic` reports `penalty` < 0.3 with no "fact parity" reason. A high penalty means the
   rewrite damaged the prose (odd synonyms, FK outside 10–16), so undo that change instead
   of pushing further.

Stop after three loops if progress stalls, and report the remaining findings to the user.

## 4. Report

Give the user:

- a short before → after metrics table (mean length, CoV, MATTR, opener diversity, FK grade,
  finding counts);
- the `verify-facts` and `verify-bib` results;
- any finding you deliberately left in place, and why (for example, a long sentence that
  defines a term).
