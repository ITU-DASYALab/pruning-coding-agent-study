# Provenance of the nullspace and occupancy statistics

Compiled on 5 Dec 2026 from the `open-evolve-stats` repository, `~/.claude/history.jsonl` (the prompts typed per
project), and the transcript of session `9b9504be` (14 Nov). Times CET. Purpose: an account of who contributed which
idea, so the DOLAP paper can word it accurately.

## Summary

| Idea | First appeared | Who | Prompted by |
|---|---|---|---|
| Homogeneous linear systems over GF(2)/GF(3) as an approximate-membership summary, and the bound n·log2(1/ε) used to judge it | `open-evolve-stats` commit `657ab72`, 28 Oct, `ClaudeOpus55Search` (IPv4 addresses) | Claude Opus 5.5, session `3fa5c268` | "Optimize pruning effectiveness as much as possible, but keep summary size at 320000 bytes or less. Test different options and choose the best one." No hint of linear systems, GF(2), or a space bound |
| Porting that construction into DuckDB as `NullspaceAdditionalStats` (point queries) | `pruning-stats-study` tag `run1`, 14 Nov | Claude Opus 5.5, session `9b9504be` | The 14 Nov brief, which pointed to commit `657ab72` and asked to "repeat this general idea" |
| Occupancy: an order-preserving, Golomb-coded grid of occupied cells (range and point queries) | Same session and commit, 14 Nov | Claude Opus 5.5, session `9b9504be` | Nothing beyond the brief's "Separate statistics for point queries and range queries are possible." `open-evolve-stats` has only point queries |
| The names "nullspace" and "occupancy" | 14 Nov, 15:06 CET, the first code the agent wrote | The agent | No human input; the human first used the names later ("explain nullspace and occupancy") |

In short: the human set goals and budgets twice; the agent designed both statistics. Nullspace was designed once, on
28 Oct, for IP addresses, and adapted on 14 Nov; occupancy was new on 14 Nov.

## 28 Oct: `ClaudeOpus55Search` in `open-evolve-stats`

**The repository.** An OpenEvolve experiment. A local LLM (`gpt-oss:120b` via Ollama, 200 iterations) rewrote
`source/EvolveSearch.java` to find a per-partition summary for pruning a scan of 1M IPv4 addresses in 10,000
partitions of 100, with at most 320,000 bytes (2.56 bits per IP) and no false negatives. OpenEvolve's system message
(`config.yaml`): "optimize the partitioning strategy … Reduce the number of false positives as much as possible …
Focus on improving pruning efficiency! … No errors are allowed … The summary size must be at or below 320000 bytes
total." The best evolved program reached about 2.35% pruning (`exp200runs.nohup.out`; kept as `Evolve200Result`,
1.43% in the README run). Hand-written baselines: Bloom 67.61%, min/max 1.43%, Codex's Bloom + first-octet min/max
68.31%.

**The Claude Code session** (`3fa5c268-14d3-43cb-af6a-d1e029245baa`, run from the Windows-side copy
`<windows-home>/Projects/open-evolve-stats`). Its transcript is lost: it is on neither machine (searched 4 and
5 Dec). `~/.claude/history.jsonl` on the second machine still holds the four prompts typed in it:

| Time | Prompt |
|---|---|
| 18:02:08 | `/init` (wrote `CLAUDE.md`, committed as `2bd32da`) |
| 18:05:43 | `/effort xhigh` |
| 18:08:44 | "Create a new Java file ClaudeOpus55Search.java in which you implement the interface PartitionSearch. Optimize pruning effectiveness as much as possible, but keep summary size at 320000 bytes or less. Test different options and choose the best one." |
| 19:05:36 | "Please commit and push. This is amazing!" |

So the design took under an hour (18:08 → commit 19:05:53; PR #1 merged 19:11). Tokens and cost are unknown.

**What the agent could read.** `CLAUDE.md` (written by `/init` from the repository), `config.yaml`, the baselines,
`PartitionSearch`, and the `EvolveSearch` stub with sample IPs. None of them mentions linear systems, GF(2)/GF(3),
null spaces, entropy, or a space bound (grep, 5 Dec). The construction and the bound argument are the agent's.

**What it built** (class doc of `source/ClaudeOpus55Search.java`, commit message of `657ab72`):

- The bound: a summary that lets a non-member pass with rate ε needs at least log2(1/ε) bits per key; at 2.56 bits
  per IP, ε ≥ 0.170, so at most about 83.0% pruning. A Bloom filter needs about 44% more space than that.
- Per layer, keys hash to coefficient vectors a(x), partitions to offsets b(p). Groups of partitions share a nonzero
  vector v with (a(x) + b(p)) · v = 0 for every key, found by Gaussian elimination. A query passes a GF(2) layer with
  probability 1/2 (1 bit/key) and a GF(3) layer with probability 1/3 (log2 3 bits/key). Two modes (2 × GF(2) for
  ε = 1/4; GF(2) + GF(3) for ε = 1/6) are mixed to fill the budget. No false negatives.
- Options it measured: Bloom k=1 67.61%, k=2 70.49%; GF(2) only 81.96%; GF(2)+GF(3) with groups of 1/2/4/8/16
  partitions 82.47/82.75/82.88/82.91/82.95%. Chosen: groups of 8, **82.91%**, within 0.15 points of the bound.

## 14 Nov: nullspace and occupancy in DuckDB (`pruning-stats-study`)

**The brief** (session `9b9504be`, 14:54:20 CET, verbatim in `agent-prompts.md`): "In commit 657ab72… in project
../open-evolve-stats, you found a great partition statistic that prunes better than min/max and Bloom filters for
unsorted IP addresses. I want to repeat this general idea in this pruning-stats-study project: given the micro
benchmark (only the unsorted data set) at different statistic sizes (10x, 100x, 1000x), come up with best-possible
statistics that prune partitions optimally, or close to optimally. … Separate statistics for point queries and range
queries are possible."

**What the agent did with it** (progress notes and scratch models in `agent-prompts.md`, §S−1):

- 14:54:54 read the `open-evolve-stats` commit and DuckDB's statistics code.
- 14:57–15:01 modelled candidates numerically (`model.py`, `bound.py`, `modelB.py`, `modelG.py`, `mh.py`): Bloom k=1
  prunes about 0.2/53/94% of point queries against bounds of about 10/66/100% at 10×/100×/1000×.
- 15:01:58: "I'm planning a GF(2)/GF(3) linear-system filter for point lookups and an entropy-coded bitmap for
  ranges." `mh.py` (15:01:42) already costs Golomb codes for the range structure.
- 15:06:55 first code: `pruning_codec.hpp` with `OccupancyCodec` and `NullspaceCodec`, and the names
  `OccupancyAdditionalStats` and `NullspaceAdditionalStats`.
- Committed as tag `run1`. Differences from 28 Oct: keys hashed into buckets of about 256 per layer instead of groups
  of partitions (DuckDB summarizes each partition alone), budgets of 10×/100×/1000× the min/max size, a fallback to
  a hashed occupancy bitmap below one bit per key.
- Results (100M rows, 12,208 partitions): nullspace 7.26/64.62/99.99% of point queries pruned (bound
  10.26/66.10/~100%, Bloom 0.16/52.73/93.79%); occupancy 6.66/44.82/82.69% of 1-minute ranges (82.73% truly empty).

**Occupancy has no counterpart in `open-evolve-stats`**, which has point queries only. The grid, the Golomb coding
and the choice of the finest cell width that fits are from this session.

## Known constructions they resemble (for the related-work wording; the agent cited none)

- Nullspace: approximate membership and retrieval by solving linear systems over GF(2), e.g. Dietzfelbinger and
  Pagh, "Succinct data structures for retrieval and approximate membership" (ICALP 2008); XOR filters (Graf and
  Lemire, 2020); ribbon filters (Dillinger and Walzer, 2021). Mixing GF(2) and GF(3) layers to reach fractional bits
  per key is the less common part.
- Occupancy: Golomb-coded sets (Putze, Sanders and Singler, 2007), applied to grid cells of an order-preserving
  domain so that ranges can be answered.

## Gaps

- The 28 Oct transcript is lost, so the reasoning that led to linear systems, the options tried in which order, and
  the token cost are known only from the class doc, the commit message and PR #1.
- Whether the agent drew on the literature above cannot be checked; neither session cites it.
