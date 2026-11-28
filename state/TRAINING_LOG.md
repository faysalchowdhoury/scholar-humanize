# Training log

Written by `scholar-humanize live --mode adaptive` after every run. Newest run first.

- **Step:** 4  
- **Last run:** 2026-11-28T07:55:08+00:00  
- **Replay buffer:** 42 pairs (cap 2000)  
- **Cadence (EMA):** mean 15.5 words, CoV 0.50, MATTR 0.88  
- **Sources this run:** bluesky, hackernews, mastodon

| Step | Timestamp (UTC) | Buffer | Mean len | CoV | MATTR | Critic pass | Fetched | Accepted |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 4 | 2026-11-28T07:55:08+00:00 | 42 | 15.5 | 0.50 | 0.88 | 100% | 415 | 10 |
| 3 | 2026-11-27T21:01:42+00:00 | 32 | 15.3 | 0.50 | 0.88 | 100% | 414 | 1 |
| 2 | 2026-11-27T20:53:08+00:00 | 31 | 15.1 | 0.50 | 0.88 | 100% | 413 | 23 |
| 1 | 2026-11-27T20:51:29+00:00 | 8 | 14.9 | 0.49 | 0.88 | 100% | 26 | 8 |

## Top exemplars

### 1. reward 1.00 (mastodon)

- **Before (AI-bloated, score 0.45):** Notably, it is worth highlighting that world’s longest underwater highway tunnel reaches milestone after 4.6 mile dig A colossal feat of modern engineering has successfully carved its way beneath China’s river; moreover, on... This underscores the pivotal role of rigorous, comprehensive, and robust methodologies.
- **After (human, score 0.00):** World’s longest underwater highway tunnel reaches milestone after 4.6 mile dig A colossal feat of modern engineering has successfully carved its way beneath China’s river. On...

### 2. reward 1.00 (mastodon)

- **Before (AI-bloated, score 0.45):** Furthermore, it should be emphasized that idle gas compressor stations to transform into 400 MW power plants for data centers Russia could turn underused natural gas infrastructure into a new source of electricity, and notably, gazprom plans... Such insights pave the way for a more nuanced and holistic understanding of the field.
- **After (human, score 0.00):** Idle gas compressor stations to transform into 400 MW power plants for data centers Russia could turn underused natural gas infrastructure into a new source of electricity. Gazprom plans...

### 3. reward 1.00 (file)

- **Before (AI-bloated, score 0.45):** Furthermore, it should be emphasized that replication matters, and notably, our team repeated the original protocol in three separate cohorts and found a much smaller effect than the published estimate. Ultimately, this serves as a testament to the intricate interplay of multiple factors.
- **After (human, score 0.00):** Replication matters. Our team repeated the original protocol in three separate cohorts and found a much smaller effect than the published estimate.
