---
name: scholar-humanize
description: Revise scientific manuscript prose (.tex, .md, .txt) for natural human cadence with a Writer-Critic loop backed by the scholar-humanize CLI. Use when editing a paper, abstract or section to remove AI-style patterns (uniform sentence lengths, repeated openers, stacked hedges, boilerplate, stock AI vocabulary) while keeping every citation, number, equation and label unchanged. Enforces the cross-journal all_journals sentence-length distribution (seed 12/30/35/15/8), the two-long-then-short rhythm rule and the stacked-subclause ban on every edit and new manuscript.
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
  (cap 35, one anchor of 8 words or fewer per 150 words, FK grade 10–16).
- From `exemplars.json`: up to three `pairs` (before → after) to use as style references.
  Use them for rhythm only. Never copy their content.
- From `dynamic_blocklist.json`: every `phrase` in `phrases`. None may appear in your output.

Install the CLI if it is missing. Save the blocklist where `lint` can read it.

```bash
pip install "git+https://github.com/faysalchowdhoury/scholar-humanize.git"
mkdir -p .sh_state && curl -fsSL https://raw.githubusercontent.com/faysalchowdhoury/scholar-humanize/main/state/dynamic_blocklist.json -o .sh_state/dynamic_blocklist.json
```

### Length profile: `all_journals` (default, no target journal needed)

Every manuscript is checked against the cross-journal profile in
`scholar_humanize/profiles/all_journals.json`. Apply it to every edit and every new
manuscript, whatever the venue. It ships with these seed targets, so offline runs work:

| Words per sentence | 1–8 | 9–16 | 17–24 | 25–32 | 33+ |
|---|---|---|---|---|---|
| Share of prose sentences | 12% | 30% | 35% | 15% | 8% |

Each bucket may drift ±4 points. The mean should sit inside the profile's `target_mean`,
which is 18–19 words in the seed. Only prose counts: captions, BibTeX entries, display
math, tables and floats are excluded.

To recalibrate across all peer-reviewed journals, run `scholar-humanize calibrate`. It
takes a reproducible random sample of open-access journal articles from OpenAlex
(`is_oa:true,type:article`, `sample=100`, `seed=42`), fetches their arXiv LaTeX or
Europe PMC full text, strips equations, tables, captions and references, and overwrites
`all_journals.json` with the measured shares, mean and CoV. `--corpus-dir papers/` merges a
local folder of `.tex`/`.pdf` papers, and `--no-openalex` uses only that folder. Run it
only when the user asks for a recalibration, then report the new targets to them. Use
`--length-profile other.json` on `lint`, `cadence` or `rewrite` to apply another profile.

## 1. Baseline (Critic)

```bash
cp paper.tex paper.orig.tex
scholar-humanize lint paper.tex --state-dir .sh_state --histogram   # add --profile biomedical|social-science if relevant
scholar-humanize cadence paper.tex          # bucket table vs all_journals, rhythm and clause findings
scholar-humanize rewrite paper.tex          # dry run: safe clause splits + distribution plan
```

`rewrite -o paper.tex` applies the clause splits it lists. It only touches clause
boundaries outside `{...}`, math and comments, and it aborts if any fact would change. It
cannot reach the distribution on its own, because it never invents words. Its plan tells
you which buckets to fill or thin out.

If the user has past papers, use their voice: run
`scholar-humanize fingerprint their_papers/ -o .sh_state/style_fingerprint.json`, then lint
with `--profile custom --fingerprint .sh_state/style_fingerprint.json`.

## 2. Rewrite (Writer)

Work one paragraph at a time. Fix `[HIGH]` findings first, then `[MEDIUM]`.

- **Anchor sentences.** Each paragraph of about 150 words needs at least one sentence of
  8 words or fewer that states a result or claim plainly.
- **Document-wide length distribution.** Across the whole document, hit the
  `all_journals` bucket shares (seed: 12% / 30% / 35% / 15% / 8% for 1–8 / 9–16 / 17–24 /
  25–32 / 33+ words, ±4 points each). Split or merge sentences to move them between buckets.
  Never pad a sentence with filler to lengthen it.
- **Long sentences are single clauses.** A sentence of 33+ words must be one clean main
  clause: no `, and` / `, but` / `, yet` / `, so` joins, no `, which` / `, while` /
  `, whereas` clauses, no semicolons, and no `and <verb>` chain. Split anything else.
- **Two long, then short.** If two consecutive sentences in a paragraph each exceed 24
  words, the next sentence must have 12 words or fewer.
- **No monotonous paragraphs.** A paragraph of 4+ sentences must not keep every sentence in
  one length bucket, and its sentence lengths need a standard deviation of at least 4 words.
- **No three in a row.** No three consecutive sentences within ±5 words of each other.
- **No stacked subclauses.** At any length, a sentence may carry at most one clause join
  (`, and` / `, but` / `, yet` / `, so` / `, which` / `, while` / `, whereas`). Split at the
  final join. Drop a redundant subject pronoun after the conjunction:
  *"X does A, yet it leaves B"* → *"X does A, not B"*. Oxford-comma lists do not count.
- **No long compound predicates.** In a sentence over 22 words, do not join two finite
  verb phrases with a bare `and` (*"downloads X and verifies Y"*). Make two sentences:
  *"It downloads X. It verifies Y."*
- **Delimiters are sacred.** Commas and conjunctions inside `{...}`, `$...$`, `\(...\)` or
  `\cite{...}` are never clause boundaries. Split around them, never inside them.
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
scholar-humanize cadence paper.tex --fail-on high                 # distribution, rhythm, clauses
scholar-humanize verify-facts paper.orig.tex paper.tex          # must print PASS
scholar-humanize verify-bib refs.bib --tex paper.tex            # no NOT_FOUND / MISMATCH / MISSING_KEY
scholar-humanize critic paper.tex --original paper.orig.tex --state-dir .sh_state
```

Repeat steps 2 and 3 until all of these hold:

1. `lint` reports no `[HIGH]` findings, and `[MEDIUM]` findings stay flat or fall.
   That includes no `stacked-subclauses` or `long-multi-clause` findings, no
   `two-long-then-short` or `monotonous-paragraph` findings, and every bucket in the
   `cadence` table marked `ok` once the document has 20 or more prose sentences.
2. `verify-facts` prints `PASS`. Any diff means you changed a fact, so revert that edit.
3. `critic` reports `penalty` < 0.3 with no "fact parity" reason. A high penalty means the
   rewrite damaged the prose (odd synonyms, FK outside 10–16), so undo that change instead
   of pushing further.

Stop after three loops if progress stalls, and report the remaining findings to the user.

## 4. Report

Give the user:

- a short before → after metrics table (mean length, CoV, MATTR, opener diversity, FK grade,
  finding counts) and the before → after `cadence` bucket table;
- the `verify-facts` and `verify-bib` results;
- any finding you deliberately left in place, and why (for example, a long sentence that
  defines a term).
