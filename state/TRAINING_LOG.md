# Training log

Written by `scholar-humanize live --mode adaptive` after every run. Newest run first.

- **Step:** 3  
- **Last run:** 2026-11-27T21:01:42+00:00  
- **Replay buffer:** 32 pairs (cap 2000)  
- **Cadence (EMA):** mean 15.3 words, CoV 0.50, MATTR 0.88  
- **Sources this run:** bluesky, hackernews, mastodon

| Step | Timestamp (UTC) | Buffer | Mean len | CoV | MATTR | Critic pass | Fetched | Accepted |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 3 | 2026-11-27T21:01:42+00:00 | 32 | 15.3 | 0.50 | 0.88 | 100% | 414 | 1 |
| 2 | 2026-11-27T20:53:08+00:00 | 31 | 15.1 | 0.50 | 0.88 | 100% | 413 | 23 |
| 1 | 2026-11-27T20:51:29+00:00 | 8 | 14.9 | 0.49 | 0.88 | 100% | 26 | 8 |

## Top exemplars

### 1. reward 1.00 (mastodon)

- **Before (AI-bloated, score 0.45):** Notably, it is worth highlighting that world’s longest underwater highway tunnel reaches milestone after 4.6 mile dig A colossal feat of modern engineering has successfully carved its way beneath China’s river; moreover, on... This underscores the pivotal role of rigorous, comprehensive, and robust methodologies.
- **After (human, score 0.00):** World’s longest underwater highway tunnel reaches milestone after 4.6 mile dig A colossal feat of modern engineering has successfully carved its way beneath China’s river. On...

### 2. reward 1.00 (file)

- **Before (AI-bloated, score 0.45):** Furthermore, it should be emphasized that replication matters, and notably, our team repeated the original protocol in three separate cohorts and found a much smaller effect than the published estimate. Ultimately, this serves as a testament to the intricate interplay of multiple factors.
- **After (human, score 0.00):** Replication matters. Our team repeated the original protocol in three separate cohorts and found a much smaller effect than the published estimate.

### 3. reward 0.99 (bluesky)

- **Before (AI-bloated, score 0.52):** It is important to note that aircraft manufacturing and engine manufacturing: Kazan, Ufa, Perm, Samara; furthermore, missile complexes: Izhevsk, Votkinsk. The Urals are a pivotal center of heavy engineering, metallurgy, and armored vehicles (Nizhny Tagil, Yekaterinburg, Chelyabinsk), as well as a nuclear weapons complex. These findings shed light on the multifaceted landscape of contemporary research.
- **After (human, score 0.01):** Aircraft manufacturing and engine manufacturing: Kazan, Ufa, Perm, Samara. Missile complexes: Izhevsk, Votkinsk. The Urals are a key center of heavy engineering, metallurgy, and armored vehicles (Nizhny Tagil, Yekaterinburg, Chelyabinsk), as well as a nuclear weapons complex.
