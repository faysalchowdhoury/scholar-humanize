# scholar-humanize

[![CI](https://github.com/faysalchowdhoury/scholar-humanize/actions/workflows/ci.yml/badge.svg)](https://github.com/faysalchowdhoury/scholar-humanize/actions/workflows/ci.yml)
[![Continual self-training](https://github.com/faysalchowdhoury/scholar-humanize/actions/workflows/continual_train.yml/badge.svg)](https://github.com/faysalchowdhoury/scholar-humanize/actions/workflows/continual_train.yml)
![training step](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffaysalchowdhoury%2Fscholar-humanize%2Fmain%2Fstate%2Flive_cadence_model.json&query=%24.step&label=training%20step&color=2f6fb3)
![buffer size](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffaysalchowdhoury%2Fscholar-humanize%2Fmain%2Fstate%2Flive_cadence_model.json&query=%24.buffer_size&label=replay%20buffer&color=2f6fb3)
![target burstiness](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffaysalchowdhoury%2Fscholar-humanize%2Fmain%2Fstate%2Flive_cadence_model.json&query=%24.target_burstiness&label=target%20burstiness&color=1a7f5a)
![critic pass rate](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffaysalchowdhoury%2Fscholar-humanize%2Fmain%2Fstate%2Flive_cadence_model.json&query=%24.critic_pass_rate&label=critic%20pass%20rate&color=1a7f5a)
![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)

A command-line toolkit for revising scientific manuscripts. It measures the habits that make
prose read as machine-written: uniform sentence lengths, repeated openers, stacked hedges,
boilerplate that recurs across sections, and stock AI vocabulary. It also guarantees that
editing never changes a citation, number, equation or label.

It works with LaTeX (`.tex`), Markdown (`.md`) and plain text (`.txt`). The rules are written
for any journal or publisher: Springer Nature, Elsevier, IEEE, ACM, PLOS, Wiley, Taylor &
Francis, and arXiv preprints.

A scheduled GitHub Actions job retrains the style model every six hours. It reads public
science posts, keeps only those in a formal register, and commits the updated model to
[`state/`](state/). Agents and CI read that state straight from `main`.

![Live sentence-length profile](state/burstiness_profile.png)

> **Responsible use.** This tool improves clarity and rhythm in text you wrote or are
> accountable for. Follow your venue's policy on disclosing AI assistance. No tool can
> guarantee how a given detector will score a text, and this one does not try to.

## Install

```bash
pip install "git+https://github.com/faysalchowdhoury/scholar-humanize.git"
# optional extras
pip install "scholar-humanize[detect] @ git+https://github.com/faysalchowdhoury/scholar-humanize.git"  # deep detector tier
pip install "scholar-humanize[train]  @ git+https://github.com/faysalchowdhoury/scholar-humanize.git"  # LoRA training
```

The core install needs only `numpy` and `matplotlib` (plus `pytest` and `ruff`), so CI runners
install it in seconds. Python 3.12 or newer is required.

## Commands

| Command | What it does |
|---|---|
| `scholar-humanize lint paper.tex` | Full audit: burstiness, repetition, openers, clarity, redundancy, cadence |
| `scholar-humanize cadence paper.tex` | Length-bucket table against the `all_journals` profile, plus rhythm and clause findings |
| `scholar-humanize rewrite paper.tex -o out.tex` | Delimiter-safe clause splits and a distribution plan; aborts if any fact would change |
| `scholar-humanize calibrate` | Recalibrate `all_journals` from a random cross-journal OpenAlex sample (no journal needed) |
| `scholar-humanize burstiness paper.tex --plot out.png` | Sentence-length statistics, ASCII histogram, chart |
| `scholar-humanize fingerprint my_papers/ -o state/style_fingerprint.json` | Profile your own past papers |
| `scholar-humanize verify-facts draft.tex edited.tex` | Exit 1 if any citation, number, math block or label changed |
| `scholar-humanize verify-bib refs.bib --tex main.tex` | Check DOIs and arXiv IDs against Crossref and arXiv |
| `scholar-humanize critic edited.tex --original draft.tex` | Detector Jury score plus the anti-bypasser guardrail |
| `scholar-humanize live --source auto --mode adaptive` | One continual-training step (what CI runs) |
| `scholar-humanize plot paper.tex -o profile.png` | Sentence-length chart only |

Useful flags for `lint`:

- `--profile stem|biomedical|social-science|custom`. `custom` also needs `--fingerprint`.
- `--format text|json|markdown`. Markdown is the format the PR bot posts.
- `--fail-on high|medium|low|never` sets the exit code for CI gates.
- `--histogram` and `--plot out.png` add visual output. `--histogram` also prints the
  length-bucket table.
- `--length-profile other.json` checks against a profile other than `all_journals`.

## Sentence-length profile and cadence rules

The default length profile is
[`src/scholar_humanize/profiles/all_journals.json`](src/scholar_humanize/profiles/all_journals.json).
It is not tied to any journal. The repository ships seed values so that offline runs work:

| Words per sentence | 1–8 | 9–16 | 17–24 | 25–32 | 33+ |
|---|---|---|---|---|---|
| Target share of prose sentences | 12% | 30% | 35% | 15% | 8% |

Each bucket may drift ±4 points, and the mean should sit at 18–19 words. Captions, BibTeX
entries, display math, tables and floats are not counted. Bucket shares are enforced once a
document has 20 or more prose sentences. The `cadence` module (`critic.py`) adds these rules:

| Rule | Severity | Fires when |
|---|---|---|
| `length-distribution` | MEDIUM | A bucket is more than 4 points off the profile |
| `distribution-mean` | MEDIUM | The mean is more than 1 word outside the profile's `target_mean` |
| `long-multi-clause` | HIGH | A 33+ word sentence is not one clean main clause |
| `two-long-then-short` | MEDIUM | Two consecutive sentences over 24 words are followed by one over 12 words (same paragraph) |
| `monotonous-paragraph` | MEDIUM | A paragraph of 4+ sentences stays in one bucket, or its length std is below 4 words |
| `stacked-subclauses` | HIGH (>24 words) / MEDIUM | Two or more `, and` / `, but` / `, yet` / `, so` / `, which` / `, while` / `, whereas` joins |
| `compound-predicate` | MEDIUM | A sentence over 22 words chains two finite verb phrases with a bare `and <verb>` |

Clause scanning ignores anything inside `{...}`, `$...$`, `$$...$$`, `\(...\)` and `\[...\]`,
so `\cite{a,b}` and inline math never create a false boundary. Oxford-comma lists
(*precision, recall, and F1*) are not clause joins.

`scholar-humanize rewrite` applies the safe fixes to the raw source. It splits stacked
clauses at the final join and contracts a redundant pronoun (*"X does A, yet it leaves B"*
→ *"X does A, not B"*). It splits long compound predicates into two sentences. It edits
nothing inside comments, math, braces, floats or captions. It checks the result with
`verify-facts` and returns the original if anything changed. It never invents words, so it
prints a plan for the buckets that the writer still has to rebalance.

### Cross-journal calibration

```bash
scholar-humanize calibrate                                   # OpenAlex sample=100, seed=42
scholar-humanize calibrate --corpus-dir my_papers/           # merge local .tex/.pdf papers
scholar-humanize calibrate --corpus-dir my_papers/ --no-openalex
pip install pypdf                                            # optional: read open PDFs too
```

`calibrate` needs no `--journal` or `--issn`. It draws a reproducible random sample of
open-access, peer-reviewed journal articles from OpenAlex
(`/works?filter=is_oa:true,type:article&sample=100&seed=42`). For each article it fetches the
arXiv LaTeX source, the Europe PMC JATS full text, or (with `pypdf`) the open PDF. It strips
equations, tables, captions and references, then measures the bucket shares, mean and CoV.
Each document counts equally, so a long paper cannot dominate. The result overwrites
`profiles/all_journals.json`, which becomes the default for `lint`, `cadence`, `rewrite` and
`critic`. Articles without reachable full text are skipped. If fewer than
`--min-documents` (default 5) remain, the existing profile is left unchanged.

### Example

```text
$ scholar-humanize lint examples/sample_ai_draft.tex
  mean_sentence_len        18.0
  burstiness_cov           0.677
  opener_diversity         0.647
Findings: 12 HIGH, 27 MEDIUM, 1 LOW
[HIGH] L10 semicolon-chain: 2 semicolons chain independent clauses
[HIGH] L11 repeated-opener: 3 consecutive sentences start with 'the'
[HIGH] L23 long-multi-clause: 59-word sentence is not a single main clause
[HIGH] L23 long-sentence: 59 words (> 35)
[HIGH] L23 stacked-subclauses: 3 stacked clause joins (', and', ', while', ', which')
[HIGH] L30 cross-section-boilerplate: repeats L6 (Abstract -> Results), cosine 0.77
...
$ scholar-humanize lint examples/sample_humanized.tex
Findings: 0 HIGH, 0 MEDIUM, 0 LOW
$ scholar-humanize verify-facts examples/sample_ai_draft.tex examples/sample_humanized.tex
PASS: 100% fact parity between examples/sample_ai_draft.tex and examples/sample_humanized.tex.
```

## What gets measured

| Module | Checks |
|---|---|
| `latex_strip` | Removes math, tables, figures, `\cite*`, `[@key]`, `\ref`, `\label` and macros, and keeps original line numbers |
| `burstiness` | Mean, min and max sentence length; CoV (σ/μ); paragraph uniformity; >35-word sentences; one anchor (≤8 words) per 150 words; three sentences within ±5 words |
| `repetition` | TTR, MATTR, rep-2/3/4; stem repetition in a 3-sentence window; semicolon chains, em-dashes, stacked hedges, tricolons, *not X but Y*, Tier-1/Tier-2 AI vocabulary, learned phrases |
| `syntactic` | Three consecutive identical openers or opener patterns (*The [Noun]…*); opener diversity |
| `clarity` | More than 3 nominalizations, stacked passives, Flesch-Kincaid grade, clause depth above 3 |
| `redundancy` | TF-IDF cosine between sentences: near-duplicates within a paragraph, boilerplate across sections |
| `fingerprint` | Your own length distribution, burstiness, semicolon and comma rates, MATTR, opener diversity |
| `critic` | Length-bucket distribution against `all_journals`, two-long-then-short, monotonous paragraphs, stacked subclauses, long compound predicates, single-clause 33+ sentences |
| `rewriter` | Delimiter-safe clause splitting with a fact-parity guard, and a distribution plan |
| `calibrator` | Cross-journal OpenAlex sampling, arXiv/Europe PMC/PDF extraction, profile writing |
| `fact_check` | Exact multiset parity of citations, refs, labels, math, table and figure numbers, git hashes, numbers and CIs |
| `bib_verify` | DOI lookup on Crossref, arXiv ID lookup, title and year mismatch, keys cited but missing from the `.bib` |

### Journal profiles

| Profile | Mean length | Long-sentence cap | Min CoV |
|---|---|---|---|
| `stem` | 15–20 | 35 | 0.35 |
| `biomedical` | 16–22 | 38 | 0.33 |
| `social-science` | 17–24 | 40 | 0.33 |
| `custom` | your mean ± 2.5 | your 95th percentile | 0.8 × your CoV |

## The cloud self-training loop

Every run of [`continual_train.yml`](.github/workflows/continual_train.yml) (cron
`17 */6 * * *`, or a manual dispatch) performs these steps:

1. **Collect.** It pulls public posts with stdlib `urllib`, with no API keys. Sources are
   tried in order: Bluesky AppView search, then Mastodon tag timelines (fosstodon.org and
   mastodon.social), Hacker News (Algolia), and Reddit JSON. A source that fails or
   rate-limits is skipped. If every source fails, the bundled sample stream is used.
2. **Filter.** Each post passes a four-stage register gate:
   1. URLs, mentions, hashtags and emoji are stripped, and posts outside 4–60 words are dropped.
   2. Posts with slang, shorthand, profanity or spam are rejected.
   3. Posts with contractions, `!`, `??`, all-caps words, or first-person-singular and
      second-person pronouns are rejected.
   4. A post must end with `.` or `?`, score between FK grade 10 and 16, and have varied
      sentence lengths.
3. **Pair.** Each surviving post becomes the human half of a pair. A deterministic
   AI-Bloat Expander writes the bloated half, or an OpenAI model does if the
   `OPENAI_API_KEY` secret is set. Numbers and citations are never touched.
4. **Critique.** The Detector Jury scores both halves. A pair is kept only if the human text
   passes the detector check and the guardrail, and scores lower than its bloated twin.
5. **Replay.** Pairs go into `state/replay_buffer.jsonl`. The buffer is deduplicated by
   content hash and capped at the top 2,000 by reward and burstiness. The cadence model is
   fit on a **70/30 replay mix**: 70% curated scientific anchors and 30% live pairs, which
   keeps formal vocabulary from being forgotten.
6. **Update.** The job updates the EMA cadence model, the exemplars, the learned blocklist
   (buffer contrast plus public benchmark signatures when reachable), the metrics, the
   training log and the chart. It then commits `state/` back to `main` as
   the repository owner with `[skip ci]`, so the owner stays the sole contributor.

Only the filtered post text, the source name and a content hash are stored. Author handles,
post IDs and URLs are never written.

| State file | Contents |
|---|---|
| `academic_anchors.jsonl` | Curated human scientific passages (the 70% anchor share) |
| `replay_buffer.jsonl` | `(ai_bloated, human)` pairs that passed the detector critic |
| `live_cadence_model.json` | EMA sentence-length, burstiness and MATTR targets; badge source |
| `exemplars.json` | Top before/after rewrites, used as few-shot examples by agents |
| `dynamic_blocklist.json` | Learned AI phrases, merged into `lint` and the critic |
| `live_metrics.jsonl` | One telemetry row per run |
| `TRAINING_LOG.md` | Human-readable run table and the top 3 exemplars |
| `burstiness_profile.png` | The chart above |

### Detector Jury

- **CPU tier (default).** It combines AI-phrase density, sentence-length uniformity,
  cross-sentence predictability (adjacent TF-IDF cosine), low bigram entropy and a
  function-word token-rank proxy. It also tries to sync AI-signature n-grams from public
  detection-benchmark releases. Unreachable mirrors are logged and skipped.
- **Deep tier (`[detect]` extra, GPU).** *Binoculars* uses the `binoculars` package when it
  is installed. Otherwise it computes the observer/performer cross-perplexity ratio with
  `transformers` and returns token-level highlights. *DetectorScope* is an adapter hook that
  activates only when a `detectorscope` package is importable. Enable both with
  `critic --deep`.
- **Anti-bypasser guardrail.** A rewrite is penalized when it "improves" its score by
  damaging the prose. That covers doubled words, lowercase sentence starts, missing final
  punctuation, thesaurus-heavy vocabulary, mean word length jumps, FK grade outside
  [10, 16], and any break in fact parity (which is fatal).

### Optional GPU fine-tuning

```bash
pip install "scholar-humanize[train] @ git+https://github.com/faysalchowdhoury/scholar-humanize.git"
scholar-humanize live --mode lora --base-model Qwen/Qwen2.5-0.5B-Instruct --max-steps 200
```

This mode runs QLoRA when `bitsandbytes` and CUDA are available, and plain LoRA otherwise.
It trains on the 70/30 replay mix. The loss is cross-entropy plus token-level unlikelihood
(Welleck et al., 2020) and a rep-dropout that masks tokens completing repeated 3-grams.
Adapters are saved to `checkpoints/lora/`, which git ignores.

## Use in other repositories

Reuse the PR review workflow:

```yaml
# .github/workflows/manuscript.yml in your paper repository
on: pull_request
jobs:
  lint:
    uses: faysalchowdhoury/scholar-humanize/.github/workflows/lint_manuscript.yml@main
    with:
      profile: biomedical
```

The bot posts one comment per PR that lists `[HIGH]` and `[MEDIUM]` findings, and updates
that comment on later pushes.

**Claude Code.** [`skill/SKILL.md`](skill/SKILL.md) defines a Writer ↔ Critic revision loop.
The loop pulls the live model, exemplars and blocklist from this repository, then checks
every pass with `verify-facts` and `verify-bib`.

## Development

```bash
pip install -e .
ruff check .
pytest -v
```

The unit tests never touch the network. Collectors and registry lookups are tested with stubs.

## License

MIT. See [LICENSE](LICENSE).
