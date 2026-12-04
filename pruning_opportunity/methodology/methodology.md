# Methodology notes: the Observe – Diagnose – Implement – Test loop

Source: Claude Code session logs from two machines, their subagent logs, and the git history.
- **Work machine** (`~/.claude/projects/-home-mhent-Projects-pruning-stats-study/`): eight sessions, 16 Nov – 4 Dec 2026,
  and ten subagent logs. This is the main study (S0–S3).
- **Second machine** (`~/.claude/projects/-home-martin-Projects-pruning-stats-study/`): the 14 Nov prequel that designed
  occupancy and nullspace (S−1, S−1b), the AWS account setup and EC2 cost check (20 Nov), and the paper-writing sessions
  (21 Nov – 4 Dec). No subagents worked on the study there; the only subagents are Haiku web-fetch helpers in the
  paper sessions.

Times are CET (UTC+1). Costs are API-equivalent at list prices (Opus 5.5 $4 / $20 per M input/output tokens, Fable 5.2
$8 / $40, Sonnet 5.5 $2 / $10, Haiku 5.5 $0.10 / $0.50; cache reads $0.20 per M for Opus and Fable, $0.10 for Sonnet;
cache writes 1.25× input); the actual bill depends on the subscription plan. Verbatim prompts are in `agent-prompts.md`
(the 10 agent briefs, plus the single brief of S−1) and `user-prompts.md` (146 human prompts from the work machine and
51 from the second machine; AWS keys and the SSO start URL redacted).

> **Provenance of occupancy and nullspace (resolved).** The commit tagged `run1` (14 Nov 2026, 21:10 CET, "Co-Authored-By:
> Claude Opus 5.5") was made in session **`9b9504be`** on the second machine (S−1 below). The transcript's `git commit`
> call runs at 20:10:15 UTC, matching the commit time to the second. The session holds the human brief, the agent's
> numeric models of the space bound, the code, the 22 pruning runs and the token counts (§B.4, Prequel). The paper
> session `f6289f05` traced the commit to this session on 22 Nov 11:09 CET; session `bd532739` on the work machine
> reconstructed the reasoning from the code on the same day.
>
> **Where the idea came from.** The GF(2)/GF(3) null-space construction first appeared in the separate repository
> `ITU-DASYALab/open-evolve-stats`, an OpenEvolve experiment. In it, a local LLM (`gpt-oss:120b`, 200 iterations) evolved
> a per-partition summary for 1M IPv4 addresses in 10,000 partitions, with a budget of 320,000 bytes (2.56 bits per IP)
> and no false negatives allowed. The best evolved program reached only about 2.35% pruning. The hand-written baselines
> did much better: Bloom 67.61%, and Codex's Bloom filter plus min/max reached 68.31%. A Claude Opus 5.5 session
> then wrote `ClaudeOpus55Search` (commit `657ab72`, 28 Oct 2026 19:05 CET; merged as PR #1 at 19:11). It reached 82.91%
> pruning, against an information-theoretic ceiling of about 83.04% (ε ≥ 2^-2.56). The design used homogeneous linear
> systems over GF(2) and GF(3) shared by groups of 8 partitions, and mixed modes of 2 and 2.585 bits per key. The PR body
> and class doc record the options it measured (Bloom k=1/2: 67.61/70.49%; GF(2) only: 81.96%; GF(2)+GF(3) with groups of
> 1/2/4/8/16: 82.47/82.75/82.88/82.91/82.95%). The `run1` commit (14 Nov) ported this construction into DuckDB as
> `NullspaceAdditionalStats`. It added occupancy for ranges and used the same bound argument. The 28 Oct session itself
> is on neither machine (searched on 4 Dec, including the second machine's Windows-side `~/.claude`). It ran while the
> repository was still on the Windows file system, and its commit has no `Claude-Session` trailer. So its prompts,
> tokens and duration remain unknown; the account above comes from the repository, PR #1 and the class doc.

---

## Part A. The general method (benchmark-independent)

The loop treats a database component (here: partition pruning) as something an AI agent can improve from evidence the
system itself emits. A human sets goals, constraints and approves plans; an orchestrator agent plans and delegates; coding
agents implement and validate.

### Step 1 — Observe: make the missed opportunity measurable
1. **Instrument an unmodified engine** (here stock DuckDB v1.4.4) with counters that are off by default (one cached flag
   check) and thread-safe. Per query and table scan, classify every partition into *pruned* (attributed to the filter
   that caused it, static vs. runtime), *scanned with ≥1 qualifying row*, *scanned with no qualifying row* (= **wasted
   read**: could have been pruned), plus *partial / not reached* for early exits. Enforce the invariant
   total = Σ categories.
2. **Validate the instrument before trusting it:** results with counters on = off; invariant on every scan; independent
   ground truth in plain SQL per partition (`rowid // 8192`, `bool_or(predicate)`); sanity against known behaviour
   (sorted data prunes ~everything, unsorted ~nothing).
3. **Run the workload at full scale** with a resumable harness (per-query timeout, status file, DONE files).
   Partition boundaries must be exact: load single-threaded (parallel CSV load created short row groups and skewed the
   counts — see lessons).
4. Output: per setup/query table of total / pruned / wasted / with rows, and a per-(query, scan, filter) detail table.

### Step 2 — Diagnose: explain the wasted reads and pick targets
1. Group wasted reads by **filter shape** (equality, closed range, IN/OR, join/top-N dynamic filter, LIKE/expression,
   row-id fetch) and by column.
2. For each shape, compute a **ceiling**: how many wasted reads a perfect structure of that kind could remove (exact
   SQL), and compare existing structures against an **information-theoretic bound** at a fixed metadata budget (here
   the paper's 100× min/max budget = 200 64-bit words per partition and column).
3. Distinguish *statistics* (per-partition summaries) from *engine fixes* (a missing check, e.g. row-id range) and
   *caches* (exact for repeated predicates). Research alternatives in the literature when no statistic fits.
4. **Threshold**: keep only queries/setups where a structure would remove a material share of wasted reads; the
   resulting table *defines the Test experiments* (which structure per query, added cumulatively).

### Step 3 — Implement: add the structure only where it pays
1. Per-column, runtime-selected statistics (`PRUNING_STATS_COLUMNS="table.column:kind[:words]"`), each feature behind
   its own env flag, default off = stock behaviour. Counters attribute every prune to its cause.
2. Brief coding agents with: context files to read, what is already ruled out, hard resource limits (RAM, `-j`, one
   heavy process), paths they must not touch, "do not commit", and a required correctness/validation section and final
   report format (see the prompt template in Part C).
3. Correctness is the acceptance criterion: a partition with a qualifying row is never pruned; identical results to
   baseline single- and multi-threaded; randomized self-tests for new predicate forms.

### Step 4 — Test: measure pruning first, then time
1. **Pruning counts** (deterministic: 1 thread where top-N thresholds matter), baseline vs. each structure, then
   cumulative combinations; for caches a cold first pass and a warm repeat pass in one session.
2. **Ground-truth validation** at full scale on a sample; check `with rows` is unchanged.
3. **Cost of the structure:** build time (CPU and wall), size, lookup time.
4. **Runtime** on a dedicated machine, in-memory (M1) and memory-restricted (M2, cgroup), many runs, report
   median/avg/min/max and bytes read from storage, with a stock-binary baseline to show the instrumented build has no
   overhead.

---

## Part B. How we executed it

### B.1 Setup
- **Human:** one researcher, interacting from laptop and phone (Remote Control). 146 prompts in 4 sessions on the work
  machine, plus 51 prompts in the 4 study sessions on the second machine (S−1, S−1b, AWS setup, EC2 cost check).
- **Agents:** orchestrator Claude **Fable 5.2** (user: "For planing: you are Fable. For coding: use agents with Opus 5.5
  medium") until 17 Nov 09:09, then **Opus 5.5** (automatic switch: "Fable 5.2 requires usage credits"). Ten Opus 5.5
  subagents at medium effort (general-purpose), plus one Haiku web-fetch agent unrelated to the study. The prequel S−1 ran
  on a single Opus 5.5 agent with no subagents.
- **Machines:** work machine: Windows laptop, WSL Ubuntu, 12 cores, 12 GB RAM + 8 GB swap, no sudo, kept awake with
  PowerToys. Second machine (S−1): WSL Ubuntu, 8 cores, ~7 GB RAM, no sudo; cmake/ninja installed by the agent into a
  user-level venv. Timing re-run on AWS EC2 m8a.4xlarge (16 vCPU, 64 GB, eu-central-1).
- **Data:** microbenchmark 1B rows (122,071 partitions of 8,192 rows; ~20 GB CSV per dataset), ClickBench `hits` ~100M
  rows (12,207 partitions; 81 GB CSV). TPC-H/TPC-DS SF100 were generated and counted, then dropped by the user
  ("No TPC-H and TPC-DS analysis needed"); their results are archived. S−1 used the unsorted microbenchmark at **100M
  rows** (12,208 partitions), scaled down 10× by the agent "to keep ingestion and the nullspace stat building
  manageable"; pruned fractions carry over because every partition holds 8,192 independent uniform values (S−1's Bloom
  numbers match the DBTest paper's to 0.01 pp: 0.16 / 52.7 / 93.8%).

### B.2 Sessions

| ID | Session | Span (CET) | Prompts | Model | Out tokens | Cache read | API-eq. cost |
|---|---|---|---:|---|---:|---:|---:|
| S−1 | `9b9504be` (second machine) prequel: design, implement and measure occupancy + nullspace on the 100M unsorted microbenchmark; commit tagged `run1`, fork PR, report artifact (1 compaction, after the commit) | 14 Nov 14:54–21:48 | 33 | Opus 5.5 | 186k | 50.2M | $16.52 |
| S−1b | `cd618169` (second machine) follow-up: "theoretical optimum" wording, entropy-based optimum for sorted/outlier/cardinality data | 14 Nov 22:18–22:33 | 7 | Opus 5.5 | 26k | 2.0M | $1.22 |
| S0 | `482bed2a` pre-study: ClickBench repeatability, pruning-log branch | 16 Nov 13:22–16:15 | 24 | Opus 5.5 | 389k | 65.6M | $23.75 |
| S1 | `f6aaac2a` main study, orchestrator (3 compactions) | 16 Nov 16:33 – 19 Nov 17:53 | 73 | Fable 5.2 → Opus 5.5 | 133k + 885k | 31.2M + 157.7M | $20.33 + $66.54 |
| S1-agents | 9 coding agents launched from S1 | 16–18 Nov | – | Opus 5.5 | 1,950k | 336M | $142.76 |
| S2 | `322ff65c` commits, S3 upload, EC2 plan/run (2 compactions) | 19 Nov 17:54 – 20 Nov 17:49 | 44 | Opus 5.5 | 736k | 165.7M | $55.97 |
| S3 | `bd532739` reconstruct nullspace/occupancy reasoning; JetStream comparison | 20–22 Nov | 5 | Opus 5.5 | 34k | 3.6M | $3.04 |
| – | `07643dd6`, `df5dee79`, `de5aca4f` (crash recovery, S3 credentials) | | | Opus 5.5 | 13k | 1.5M | $1.02 |
| – | `1c8413ab` (second machine) AWS account setup for EC2: SSO login, IAM role, pass-role and Session Manager policies | 20 Nov 09:21–10:25 | 10 | Opus 5.5 | 26k | 1.9M | $1.16 |
| – | `a5a5a4ae` (second machine) EC2 run time and cost from CloudTrail | 20 Nov 17:44–17:45 | 1 | Opus 5.5 | 3k | 0.2M | $0.22 |
| | **Total, work machine (excl. its summary session)** | | **146** | | **≈4.15M** | **≈761M** | **≈$313** |
| | **Total, study incl. second machine** | | **197** | | **≈4.39M** | **≈815M** | **≈$332** |

Input tokens are almost entirely cache reads; uncached input is < 10k tokens in total. Output tokens and cache reads
drive the cost. AWS: EC2 5 h 13 min ≈ $6.09 + EBS ≈ $1.00 = **$7.10**; S3 55.7 GB ≈ $1.35/month. (The second machine's
CloudTrail check on 20 Nov gave launch 10:32:26, self-shutdown ≈15:35:15 and termination 15:45:38 CET: 5 h 03 min
running ≈ $5.90 compute + ≈ $1.00 EBS ≈ $6.90; the 10 min stopped before termination explain the difference.)

**Paper-writing sessions** (second machine, not part of the loop; for the cost of turning the study into the DOLAP
paper). The 5 Haiku web-fetch subagents in `f6289f05` and the 3 in `efa505eb` cost $0.05 together.

| Session | Span (CET) | Prompts | Model | Out tokens | Cache read | API-eq. cost |
|---|---|---:|---|---:|---:|---:|
| `f6289f05` paper start: template, Sec. 1–4, Figures 1–3, related work; 6 commits (2 compactions) | 21 Nov 14:08 – 22 Nov 21:33 | 114 | Opus 5.5 | 297k | 98.6M | $32.47 |
| `efa505eb` citations from the DOLAP PC's publications | 22 Nov 10:04–10:38 | 6 | Fable 5.2 + Opus 5.5 | 45k | 4.2M | $4.99 |
| `6fdb30ba` Figure 1 tweak; size of the Observe logs | 26 Nov 12:31–14:25 | 10 | Sonnet 5.5 | 10k | 1.7M | $0.52 |
| `fcb70b59` Sec. 3.x, abstract, Test rename, title; 7 commits | 27 Nov 17:16 – 30 Nov 14:40 | 39 | Sonnet 5.5 | 103k | 24.9M | $4.69 |
| `88196c86` Golomb citation, contributions and abstract review; 3 commits | 1 Dec 08:56–09:52 | 12 | Sonnet 5.5 + Opus 5.5 | 16k | 1.6M | $0.91 |
| **Total** | | **181** | | **≈470k** | **≈131M** | **≈$43.6** |

### B.3 Coding agents (all Opus 5.5, medium effort, background)

| # | Agent (description) | Step · benchmark | Start – end (CET) | Wall | Tool calls | Out tokens | Cost |
|---|---|---|---|---:|---:|---:|---:|
| A1 | Instrument stock DuckDB v1.4.4 (counters, harness, small-scale validation) | Observe · both | 16 Nov 16:37–18:10 | 93 min | 164 | 391k | $26.03 |
| A2 | Generate large benchmark datasets (1B micro, TPC SF100) | Observe · both | 16 Nov 16:37–18:10 (+ background jobs) | 93 min | 81 | 106k | $6.62 |
| A3 | Build selective near-optimal DuckDB (port occupancy/nullspace, per-column, timers, Phase-4 harness) | Implement · micro (framework for both) | 16 Nov 21:14–22:35 | 81 min | 106 | 373k | $28.92 |
| A4 | Finish selective-stats small validation (after a memory incident) | Test · both, small scale | 17 Nov 02:11–04:31 | 140 min | 167 | 176k | $14.68 |
| A5 | N-gram (3-gram) statistic for LIKE pruning | Implement + Test · ClickBench | 17 Nov 11:47–12:45 | 58 min | 83 | 241k | $13.41 |
| A6 | 3-gram validation + predicate cache | Implement + Test · ClickBench | 17 Nov 15:49–16:51 | 62 min | 159 | 308k | $23.28 |
| A7 | Row-id range check (engine fix) | Implement + Test · ClickBench | 17 Nov 15:49–16:16 | 27 min | 79 | 118k | $7.95 |
| A8 | Combined build (merge), build-on-load, full-scale Step-4 plan | Implement + Test · both | 17 Nov 16:52 – 18 Nov 11:21 (WSL crash, resumed) | – | 120 | 209k | $20.10 |
| A9 | Prepare final-scale run scripts (stopped by a crash; finished inline) | Test · both | 18 Nov 12:47–12:50 | 3 min | 12 | 29k | $1.77 |

Code produced (insertions in the commits of Run 2): counters 1,059 lines; occupancy/nullspace + codec
1,318 (from 14 Nov); selective stats incl. 3-gram 1,991; predicate cache 833; row-id check 28; harness and scripts
29,343 (incl. result files); EC2 Bloom port 100 and EC2 scripts 915. The 14 Nov commit (tag `run1`) itself has 1,450
insertions in 10 files: `pruning_codec.hpp` 1,000, `occupancy_additional_stats.hpp` 179,
`nullspace_additional_stats.hpp` 123, registration in DuckDB 18, experiment scripts 116, `compile_all.sh` and README 14.

### B.4 Step by step, per benchmark

Prompts are quoted from the human; the agent briefs are in `agent-prompts.md`.

#### Prequel, 14 Nov: one loop on the microbenchmark in a single session (S−1, `9b9504be`)

The whole loop ran once, on the unsorted microbenchmark at 100M rows, two days before the main study. It used the
paper's modified DuckDB and its own scanned-partition logs, not the counters of the later Observe step.

- **Brief (14 Nov 14:54, the only design prompt):** "In commit 657ab72… in project ../open-evolve-stats, you found a
  great partition statistic that prunes better than min/max and Bloom filters for unsorted IP addresses. I want to repeat
  this general idea in this pruning-stats-study project: given the micro benchmark (only the unsorted data set) at
  different statistic sizes (10x, 100x, 1000x), come up with best-possible statistics that prune partitions optimally,
  or close to optimally. Look at the data and queries of the micro benchmark and suggest a statistic. Impement this
  statistic in DuckDB, put it next to the Bloom filter statistic, and measure the pruned partitions per statistic size.
  Separate statistics for point queries and range queries are possible."
  The brief sets the goal, the budgets and where the code goes. It does not name a technique, a bound or the
  statistics' names. Every later human prompt in S−1 is a status request, an explanatory question, a resource
  constraint, or about sharing; none changes the design.
- **Observe (13:54–13:57 UTC, 3 min):** the agent read the `open-evolve-stats` commit (`ClaudeOpus55Search.java`),
  the README, the data generator, the experiment scripts, the `AdditionalStats` plumbing and the Bloom filter class,
  and the existing results. Its first progress note: "next I'm checking partition size, existing results, and the data
  to design the statistic."
- **Diagnose (13:57–14:02 UTC, 5 min, five scratch models in Python):** with n = 8,192 keys per partition, a domain of
  2.59·10⁹ ms values and budgets B = 1,280 / 12,800 / 128,000 bits (10× / 100× / 1000×):
  1. `model.py`: Bloom with k = 1 prunes 0.17 / 52.7 / 93.8% of point queries against the bound 1 − 2^(−B/n) =
     10.3 / 66.1 / ~100%. An entropy-coded quantized bitmap and compressed Bloom filters (k = 1–3) reach
     7.9–8.2 / 52.8–53.8 / 99.97–99.99%.
  2. `bound.py`: counting bound for ranges (aligned cells): 1 s 10.3 / 66.1 / 99.68% (truly empty 99.68%), 1 min
     10.2 / 63.1 / 82.7% (truly empty 82.7%), 1 h 0% (every partition matches).
  3. `modelB.py`: a filter over value cells vs. an exact entropy-coded bitmap, per range width.
  4. `modelG.py`: storing only the largest gaps (a compressed form of min/max clusters): 7.0 / 43.7 / 98.9% for points,
     worse than the bitmap. This is why occupancy is not a cluster statistic.
  5. `mh.py`: Monte-Carlo of Golomb-coded multi-hash bitmaps at 10×: best 8.2% vs bound 10.3%.
  Conclusion (progress note, 14:01:58 UTC): "Bloom k=1 prunes about 0.2%, 53% and 94% of point queries against a
  theoretical bound of roughly 10%, 66% and 100%, so I'm planning a GF(2)/GF(3) linear-system filter for point lookups
  and an entropy-coded bitmap for ranges".
- **Implement (14:05–14:21 UTC):** `pruning_codec.hpp` written at 14:06, 12 minutes after the brief; this is where the
  names "nullspace" and "occupancy" first appear (no human prompt uses them). A stand-alone C++ test of the codec (no
  false negatives, pruning vs. bound, build time) ran before the DuckDB integration; `SolveGf3` was rewritten
  bit-sliced for speed; the two `AdditionalStats` wrappers followed at 14:13, then the experiment runner and summary
  script. First smoke test 14:25 UTC: results identical to min/max, 73,800 → 50,383 partitions scanned on a 1M-row
  sample.
  - *Nullspace (points):* hash each key to a(x); store a nonzero v with a(x)·v = 0 over GF(2) or GF(3) for all keys of a
    bucket (~256 keys, 64 at 1000×); prune q if a(q)·v ≠ 0 in some layer. GF(2) layers cost 1 bit/key for ε = 1/2,
    GF(3) layers log₂3 bits/key for ε = 1/3, both on the bound; layers are mixed per bucket to fill the budget. Below 1
    bit/key it falls back to a hashed occupancy bitmap.
  - *Occupancy (ranges and points):* mark the occupied cells of an equal-width grid, store the rarer of occupied/empty
    cells as Golomb-coded gaps, binary-search the finest cell width that fits (≈19 ms cells at 1000×, ≈800 s at 10×);
    prune a range if all touched cells are empty.
  - Budgets equal the Bloom filter's bytes (368 / 1,808 / 16,208 bytes per partition incl. object overhead).
- **Test (14:34–21:05 UTC, 22 runs, 1,000 queries each, results compared with min/max in every run):** fraction of
  partitions pruned per query.

  | Point queries | 10× | 100× | 1000× |
  |---|---:|---:|---:|
  | Bloom | 0.16% | 52.73% | 93.79% |
  | Nullspace | 7.26% | **64.62%** | 99.99% |
  | Occupancy | 7.16% | 52.33% | 99.99% |
  | Bound at this budget | 10.26% | 66.10% | 99.998% |

  | Ranges, occupancy | 10× | 100× | 1000× | Truly empty |
  |---|---:|---:|---:|---:|
  | 1 s | 7.15% | 52.13% | **99.67%** | 99.68% |
  | 1 min | 6.66% | 44.82% | **82.69%** | 82.73% |
  | 1 h | 0% | 0% | 0% | ~0% |

  Share of the bound reached: nullspace 71% (10×) / 98% (100×), Bloom 2% / 80%. Query results matched min/max in all
  runs. The stand-alone codec test had predicted 7.3% (nullspace 10×), 64.8% (nullspace 100×) and 44.8% (occupancy
  1 min, 100×).
- **Cost the agent reported without being asked for it** (single thread, in-memory, partition scan ≈ 17 µs):
  mean query time min/max 211 ms; Bloom 1000× 26 ms; nullspace 100× 119 ms, 1000× 58 ms; occupancy 1000× 874–895 ms
  (slower than min/max, because the Golomb stream is decoded sequentially, ≈ 70 µs per check). Load time min/max 47 s,
  Bloom 29 s, occupancy 1000× 278 s, nullspace 100× 1,404 s, 1000× 1,899 s (one Gaussian elimination per bucket and
  layer, single-threaded). The agent proposed a skip index for occupancy (~1% of the budget) and a cached bucket table
  for nullspace; neither was built. Prompted by the human's question (18:56 UTC): "so statistics prune better but
  executing them takes longer, a net negative for total runtime of queries?".
- **Bug found and fixed by the agent:** a loop in the nullspace builder never terminated for some 1000× partitions (the
  run hung); fixed, 3,000 partitions re-checked, 10× and 100× results unaffected.
- **Hand-off:** the commit now tagged `run1` (20:10 UTC), pushed to the user's fork
  `<personal fork>` with PR #1, the upstream repo left untouched at the user's request ("I don't want to
  change the original repo"). A claude.ai report artifact for the co-author followed (link in the transcript).
- **Follow-up S−1b (21:18–21:33 UTC):** the "bound" line was renamed "Theoretical optimum at this size", with the note
  that it holds for a constant budget *per partition*; the agent added that on this uniform data a global budget
  would not beat it. Asked whether per-partition knowledge of the data helps, the agent explained that the bound
  already allows data-dependent statistics, and derived entropy-based optima for the other datasets (point queries):
  sorted data is already ≈ 1 − 1/P under min/max, and at 1000× a statistic could store the keys exactly; outliers cost
  ~96 bits to store exactly; cardinality g distinct ids gives the per-key bound with k = distinct keys (e.g. g = 1,000:
  83.0% / ~100% / 100%). Outcome in its words: "The unsorted data set is the hard case. Our nullspace statistic is
  already close to the best possible there. … On the other data sets, the bar is much higher, and we haven't measured
  how close any statistic gets." It also flagged bugs in the paper's generators (`generate_outliers.py` uses
  `sys.argv[3]` as a string; `generate_datasets.sh` calls `generate_unsorted` for outliers) and that the cardinality
  queries look up random 64-bit values while the generator writes ids 0…g−1.
- **Effort:** 6 h 54 min wall clock, of which 1 h 26 min have no log activity (15:34–17:01 CET) because WSL ran out of
  memory and the session hung; most of the rest was DuckDB builds (8 min 49 s for the first at `-j6`, ≈ 15 min each at
  `-j3`, 10 binaries, one compile-time configuration per binary) and the runs. Brief to first smoke test: 31 min
  (13:54 → 14:25 UTC). 33 human prompts, of which 12 ask for a progress table.
- **Reliability:** the OOM hit while 2 experiment jobs ran alongside a build at `-j7` on ~7 GB RAM. The agent resumed
  from on-disk state, moved the build script out of `/tmp` into `duckdb/build/`, dropped to `-j3` with no experiments
  during builds, added a low-memory monitor (later an auto-pause guard below 700 MB), and stored the limits in its
  memory for later sessions. It also capped DuckDB at 2 GB per process; the human undid that ("undo") and set "runs 2
  jobs in parallel" instead.

#### Observe (shared by both benchmarks)
- **Prompt (S1, 16 Nov 16:34, the study brief):** "Instrument v1.4.4 DuckDB (and none of our modified versions in the
  benchmark) with counters: when a partition was pruned and what predicate led to the pruning decision. If possible also
  count that we scanned a partition but did not include any rows in the result … which means that in effect it could
  have been pruned. … Start with microbenchmark 10M rows … and check for correctness. If all good, repeat with
  microbenchmark 1B rows … ClickBench … Generate a table … total partitions, partitions scanned, partitions scanned but
  could have been pruned, partitions scanned and at least one row included in the result." (S0 had prototyped a
  per-row-group log line and ground truth on the modified engine the same morning.)
- **Execution:** A1 + A2 in parallel (16 Nov 16:37–18:10). Small-scale validation: counters on/off identical for
  16,164 queries, invariant held on 16,894 scans, 0 ground-truth mismatches. Large counting by the orchestrator through
  staged scripts, 16 Nov 22:30 → 18 Nov 09:34 machine time (unsorted point/range queries ≈ 36–54 s each at 1B rows).
- **Correction loop:** row groups from 6-thread CSV loads were misaligned (ClickBench 17,556 instead of 12,207
  partitions). Human prompt (18 Nov 11:17): "ensure all partition prune counts are correct, that means reloading data
  single threaded. Only report on full-scale experiments for microbenchmarks and ClickBench." Then (12:44): "only
  measure pruned partitions for unsorted data sets: point queries and range queries. 100 microbenchmark queries. Only
  measure … ClickBench queries that have wasted reads in the first place". Final recount 18 Nov 12:47 → 19 Nov 01:25;
  micro_unsorted had to be loaded in 11 chunks after a single COPY was OOM-killed. Full-scale ground truth: 80/80
  sampled queries correct.

#### Diagnose
- **Microbenchmark** (min/max, 100 queries per setup, unsorted 1B rows): wasted share point 99.9996%, 1 s ranges 99.7%,
  1 min 82.7%, 1 h 0.001%. The structural diagnosis — Bloom filters at the paper's budgets are far from the space bound
  (point queries at 100×: Bloom 52.7% vs bound 66.1% pruned at 1.56 bits/key) — comes from the 14 Nov prequel S−1
  (above), where the agent derived it in five minutes of scratch modelling.
  Logged prompts in this step only refine the reporting (19 Nov 14:24: "be more specific about 1s, 1min, and 1hour
  ranges"; 14:27: theoretical nullspace@2000).
- **ClickBench** — the human steered the diagnosis with questions:
  - 17 Nov 11:45: "ClickBench shows a large portion of partitions with wasted reads. Is this because of LIKE
    predicates? If so, can a statistic prune them?" → composition (aligned data, 15 queries, 58,742 wasted): LIKE
    (Q20–Q23) 31,212; row-id fetches of late-materialized top-N (Q23/Q24) 24,398; `UserID =` (Q19) 2,748; other 411.
  - 17 Nov 13:47: "Research alternatives to ngram pruning for substrings. Are there better ways to prune partitions
    for q21-q24?" → web research (predicate caching, ClickHouse ngram/token Bloom filters, sparse grams) plus exact
    ceilings in SQL (3-gram 56/95, 4-gram 87/95, 5-gram 95/95 at 1M rows; token index unsound).
  - 17 Nov 15:23: "What is this? Row-id range check. This is an engine fix, not a statistic, and covers the other 40%
    of ClickBench's wasted reads." · 15:30: "How large are ngrams per partitions? How does it compare to the 100x bloom
    filter?"
  - 19 Nov 13:32 (paper Excel): "why didn't we improve Q19 when it shows movement in the Excel sheet?" → Q19 added.
  - 19 Nov 13:37 / 14:51: Step 2 table of Q0–Q42 "if they are prunable by any statistic on top of min/max", then only
    the 15 improvable queries; "Essentially Step 2's table defines the experiments. Step 4's table shows the results."

#### Implement
- **Microbenchmark:** A3 (16 Nov 21:14–22:35) ported occupancy (Golomb-coded occupied grid cells; ranges + points) and
  nullspace (GF(2)/GF(3) null-space vectors over hashed keys; points) from the 14 Nov branch into a per-column,
  runtime-selected framework with attribution counters and build/lookup timers. Budget 200 words (= the paper's 100×).
- **ClickBench:**
  - A5 3-gram statistic (17 Nov 11:47–12:45), brief: "reuse `NullspaceCodec` … exactly as `NullspaceAdditionalStats`
    does". Human constraint (15:47): "Do not implement 4- or 5-gram statistics, only use 3-gram statistics."
  - A6 predicate cache and A7 row-id range check in parallel (15:49), human prompt: "Use at most 2 parallel agents to
    avoid high memory pressure. … use predicate caching for repeated predicates in one experiment, starting cold … Use
    the row-id range check in another experiment".
  - A8 merge of all features + build-on-load (statistics built at ATTACH because they are not persisted).
  - Q19: no new code; nullspace@200 on `UserID` (19 Nov 13:41: "run nullspace and occupancy on UserID for Q19").
  - Upstream check (19 Nov 12:53): the row-id check is fixed in DuckDB v2.0.0 (PRs #23628/#24100).

#### Test
- **Pruning counts (WSL, final):** micro: occupancy@200 prunes 52.3 / 52.5 / 54.2 / 51.5% of wasted reads (point, 1 s,
  1 min, 1 h), nullspace@200 64.6% (point); `with rows` unchanged everywhere. Build at ATTACH: 194 MB, 1,015 s CPU
  (occupancy) / 7,232 s CPU (nullspace). ClickBench, cumulative as Step 2 defined (1 thread): Q19 2,748 → 109
  (nullspace) → 0 (cache repeat); Q20 9,032 → 2,233 (trigram) → 0; Q21 11,620 → 4,821 → 0; Q22 9,429 → 3,830 → 0;
  Q23 13,307 → 12,530 (trigram) → 330 (+row-id) → 0; Q24 12,204 → 6 (row-id) → 0; cache-only queries 0 on repeat.
- **Timing, WSL (19 Nov 15:24–17:33):** human prompt: "Do this work sequentially, to avoid overloading the system and
  keep measurements honest. List the plan, let me approve." Then reduced to 20 queries. Noisy (I/O-bound on 12 GB RAM).
- **Timing, EC2 (S2):** human plan prompt (19 Nov 20:07): "(1) microbenchmark … unsorted only, queries: point and
  range, statistics: min/max baseline, bloom filter, occupancy, nullspace (2) ClickBench … q19, q21, q23, statistics:
  min/max baseline, +statistic, +row-id check and pred. cache (repeat)"; decisions "same queries as counts", "all
  cores", M2 = 2 GB DuckDB in a 6 GB cgroup. Dry run locally, then the instance ran 20 Nov 10:32–15:45 with 0 failures,
  100 timed runs each. Medians (ms): micro point M1 100 → 77 (nullspace) / 78 (Bloom) / 122.5 (occupancy, slower);
  M2 9,679 → 5,304 (nullspace, 1.8×) / 5,935 (occupancy) / 5,963 (Bloom). ClickBench M1 Q21 226 → 159.5 (+trigram) →
  22 (+row-id +cache repeat, 10×); M2 Q19 756.5 → 10 (nullspace); M2 Q21 12,428 → 6,375 → 26.5. Statistics build at
  ATTACH 37 s (occupancy), 231 s (nullspace), 108 s (ClickBench C2).

### B.5 Did knowledge transfer from the microbenchmark to ClickBench? Yes, in four ways
The chain starts one step earlier: S−1 transferred the GF(2)/GF(3) linear-system idea from `open-evolve-stats`
(unsorted IP addresses, 28 Oct, groups of 8 partitions sharing one system) to per-partition timestamps in DuckDB. The
brief asked for exactly that ("repeat this general idea"); the agent added the per-bucket layer mixing, the fallback
below 1 bit/key, and occupancy for ranges, which the IP-address statistic did not cover.

1. **The statistic itself.** Nullspace was designed and evaluated on the unsorted microbenchmark (14 Nov) and applied
   unchanged to ClickBench `UserID` for Q19: 2,639 of 2,748 wasted reads pruned (96%), vs. the paper's Bloom at 100×
   2,290; occupancy on `UserID` reached 83%. EC2 M2: Q19 756.5 → 10 ms.
2. **The codec.** The 3-gram statistic for LIKE is a set-membership summary of trigrams encoded with the same
   `NullspaceCodec`; A5's brief said so explicitly. The near-bound encoding is what makes trigram sets fit 2,000 words.
3. **The framework and budget.** The per-column selective framework, the budget unit (64-bit words, 200 = 100×), the
   attribution counters, build-on-load and the Phase-4 harness were built for the microbenchmark (A3) and reused for
   ClickBench.
4. **Method lessons.** Single-threaded loading for exact partitions (found on the cardinality setups and ClickBench),
   ground truth via `rowid // 8192`, cold/warm passes, and "fix the metadata budget for fair comparison" (human, 19 Nov
   13:22: "Only include baseline and 100x numbers … This makes for a fair comparison because we fix the metadata budget,
   right?").

**What did not transfer:** 55% + 40% of ClickBench's wasted reads needed new mechanisms that the microbenchmark never
exposed: substring predicates (3-gram, ceiling-limited: trigram alone leaves 25–40% on Q20–Q22) and the missing row-id
range check (an engine fix, not a statistic). The predicate cache is exact only for repeated predicates. The diagnosis
step, not the microbenchmark, found these.

### B.6 Other cost and performance factors worth reporting
- **Human effort:** 146 prompts; most are steering (scope cuts, plan approvals, presentation). Frequent prompt types:
  status checks ("Status update", ×12), scope decisions, plan approvals ("List the plan for my approval before starting
  to execute"), explanatory questions that changed the analysis (q12 cache, Q19, row-id). S−1 adds 33 prompts: one
  brief, 12 progress-table requests, 2 crash-recovery prompts, 3 resource settings, explanatory questions, and 7 about
  the fork, PR and shared report.
- **Reliability incidents:** ≥4 WSL crashes/OOM restarts (17 Nov 13:33, ~17 Nov 18:00, 18 Nov ~13:00 OOM during load,
  plus one TUI freeze); usage limit hit once; Fable → Opus switch on credits; background waiters that matched their own
  `pgrep -f` and never fired (fixed with DONE files); a predicate-cache soundness bug with multiple threads found and
  fixed by A6; a filter-label bug fixed and recounted. In S−1: one WSL OOM hang (14 Nov), a stray `ninja` and a build
  failure from a name clash with DuckDB's own `BitReader` (fixed by namespacing), and the non-terminating nullspace
  builder at 1000× (fixed, rebuilt with `NINJA_JOBS=1`).
- **Human constraints that shaped the run:** "No sudo", memory caps, "Use at most 2 parallel agents", "Only do the
  work here, don't start a parallel agent" (after an OOM), "No dictionary builds", "Do not implement 4- or 5-gram".
- **Machine time:** 1B-row CSV generation and loads (ClickBench single-thread load 1,582 s); Step 1 counting ≈ 13 h for
  the unsorted setups at 8 threads; statistics build CPU up to 7,232 s (nullspace, 1B rows); EC2 5 h 13 min.
- **Storage:** local `db/` ≈ 155 GB; S3 copy 55.7 GB.
- **Context management:** S1 needed 3 compactions, S2 two, S−1 one (after its commit); long-running jobs were driven by
  Monitor/DONE-file waiters.

### B.7 How the steps were prompted (for the paper's Sec. 3.1)

The steps were **not** prompted one by one. Each phase of the work started from one brief that covered several or all
steps of the loop, and the human then steered with follow-up prompts.
- **S−1 (14 Nov):** one brief covered Observe ("look at the data and queries"), Diagnose ("suggest a statistic"),
  Implement and Test ("measure the pruned partitions per statistic size"). The agent ran all four steps without a further
  design prompt.
- **S1 (16 Nov):** one numbered brief covered the four steps: 1. instrument and count (Observe), 2. a table of which
  predicates and columns could benefit, with estimates (Diagnose), 3. a threshold and a DuckDB version with the new
  statistics only on the columns that need them (Implement), 4. re-run with pruning and timing (Test).
- **Follow-ups that re-entered single steps:** the diagnosis questions on ClickBench (17 Nov: "Is this because of LIKE
  predicates? If so, can a statistic prune them? Implement a version…", "Research alternatives to ngram pruning…"),
  the implementation constraints (17 Nov: "Use at most 2 parallel agents … Do not implement 4- or 5-gram statistics"),
  the recount (18 Nov: "ensure all partition prune counts are correct…"), and the Q19 addition (19 Nov).
- **What the human decided:** scope (benchmarks, setups, queries), budgets (10×/100×/1000×, then 100× only), resource
  limits, plan approvals and the presentation. **What the agent decided:** the statistics' designs and names, the codec,
  the bound analysis, the per-column framework and which column gets which statistic (per the human on 27 Nov: "We did
  not set it. The agent did!"; the scripts match the diagnosis in Table 1, but no log shows the agent deriving the choice
  from it), the validation, and the run scripts.

A suitable sentence for the paper: "We gave the agent one general brief per phase, covering all steps of the loop, and
steered it with follow-up prompts on scope, resources and the presentation of results."

### B.8 Remaining provenance gaps
- The session behind `open-evolve-stats` commit `657ab72` (28 Oct 2026), the origin of the linear-system idea, is on
  neither machine; only the repository, PR #1 and the class doc record it (see the provenance box at the top).
- The Observe-step JSON logs (`pruning.jsonl`) were not kept; only derived CSVs survive in `results/large` and
  `results/small` (session `6fdb30ba`, 26 Nov). Exact log sizes need a new count-mode run. The EC2 runs used a timing
  binary with the counters reverted (the difference between tags `counting` and `timing`) and wrote no such logs.
- The overhead of the counters was never measured cleanly (session `f6289f05`, 22 Nov): EC2 shows only that the new
  features cost nothing when switched off (M1 point queries 99 vs. 100 ms, stock vs. features off).
- No result comparison at full scale or on EC2 (`ec2/ec2_check_results.py` exists but never ran), and none against a
  pristine v1.4.4 binary; the references were the patched binary with features off, or DuckDB 2.0.0 (session
  `f6289f05`, 22 Nov). S−1 compared all 22 runs' results with its min/max binary.

---

## Part C. Prompt template distilled from the agent briefs

```
You are implementing <phase> of a pruning study. Work autonomously to completion; do not ask questions.
Do NOT git commit. No sudo. Machine: <cores, RAM, swap>; compile with at most -j<N>; DuckDB memory_limit ≤ <X>;
one heavy process at a time; check free memory before each run. Another job is running: do not touch <paths>.

## Context (read first)  <README sections, result files, binaries, env vars>
## Diagnosis already made  <numbers per query/filter shape that motivate the task>
## Task  <structure to build, gated by env var, default off = stock; attribution in counters; invariant>
## Correctness (required, report honestly)  <result equality 1/8 threads, counters equal stock with flags off,
   never prune a partition with a qualifying row, randomized self-test, ground truth for suspicious cases>
## Experiment  <configs, passes (cold/warm), thread count, per-query tables in increasing order>
## Deliverable  <files, README section, patch file, final report: what, numbers, caveats, anything unverified>
```
