# Improving Partition Pruning Using Coding Agents

Source code and experiments of the paper "Improving Partition Pruning Using Coding Agents" (DOLAP 2027). A coding
agent (Claude Code with Claude Opus 5.5) improved partition pruning in DuckDB v1.4.4 in a loop: it observed queries,
data, and logs, diagnosed wasted partition reads, and implemented and tested optimizations. This repository contains
the code the agent produced, the scripts that measured pruning and runtimes, the results, and notes on how the agent
was prompted.

The repository builds on [ITU-DASYALab/pruning-stats-study](https://github.com/ITU-DASYALab/pruning-stats-study),
the code of our previous work "Benchmarking Column Statistics for Analytical Query Pruning" (DBTest 2026). Its README
is kept as [README-dbtest2026.md](README-dbtest2026.md).

## Versions

The repository has three commits, one per code state used in the paper. Each is tagged, so that the exact build can
be checked out with `git checkout <tag>`. They are snapshots of an internal repository; its earlier history is not
included.

| Tag | Date | Contents | Used for |
|---|---|---|---|
| `run1` | 14 Nov 2026 | DuckDB with the nullspace and occupancy statistics of Run 1, and the scripts that measured them (`experiments/run_experiments_optimal.sh`, `experiments/summarize_optimal.py`) | Run 1 |
| `counting` | 19 Nov 2026 | Run 2: the statistics (nullspace, occupancy, trigrams), the row-id check, and the predicate cache, with counters of pruned and wasted partition reads (`DUCKDB_PRUNING_STATS`); harness, data generators, and result tables | Table 1, Figure 2, Table 2 |
| `timing` (`main`) | 4 Dec 2026 | The `counting` build without the counters and timing logs, so that they do not affect runtimes; EC2 scripts and results; methodology notes | Figure 3 |

All new code is in `duckdb/` (see `pruning_opportunity/README.md`, "Phase 3/4", for the changed files) and in
`pruning_opportunity/`.

## Where the results in the paper come from

Paths are relative to `pruning_opportunity/`. The harness numbers ClickBench queries from 1 (`q20`); the paper
numbers them from 0 (Q19).

| Paper | Tag | Scripts | Results |
|---|---|---|---|
| Table 1: wasted partition reads under min/max | `counting` | `run_final_s2.sh` (microbenchmark), `run_final_s5.sh` (ClickBench), `final_aggregate.py` | `results/large/final/summary.md` |
| Figure 2: pruned partitions, unsorted microbenchmark | `counting` | `run_final_s4.sh` (occupancy and nullspace at 200 words per partition, 100× a min/max index), `final_aggregate.py`; min/max clusters and Bloom filters: `experiments/` of DBTest 2026 | `results/large/final/micro_per_setup.csv` |
| Table 2: ClickBench, wasted reads per technique | `counting` | `run_final_s5.sh`, `run_final_all4.sh`, `run_final_cells.sh`, `run_final_q19.sh`, `final_aggregate.py` | `results/large/final/clickbench_per_query.csv` |
| Checks: counters against ground truth, exact pruning ceilings | `counting` | `run_final_s3.sh` (`validate_final.py`), `run_final_s6.sh` (`ceilings_final.py`) | `results/large/final/validation_micro.md`, `ceilings.md` |
| Figure 3: runtimes on EC2 (M1, M2) | `timing` | `ec2/ec2_setup.sh`, `ec2/ec2_run.sh`, `ec2/ec2_timing.py`, `ec2/ec2_aggregate.py` | `results/ec2/summary.md`, per-run CSVs in `results/ec2/M1`, `M2` |
| Cost and agent time (Section 5.4) | `timing` | | `methodology/methodology.md` |

`run_final_chain.sh` runs steps 3 to 5 one after another.

## Reproducing the experiments

Requirements: Linux on x86_64, a C++ build toolchain with CMake and Ninja, and Python 3 with `numpy` and `duckdb` in
a virtual environment `.venv` in the repository root. The databases need about 35 GB of disk.

**Data.** Generate the unsorted microbenchmark (1 billion rows) and download ClickBench:

```bash
python3 -m venv .venv && .venv/bin/pip install numpy duckdb
.venv/bin/python pruning_opportunity/datagen/gen_micro.py --stages unsorted \
    --out-dir pruning_opportunity/data/large/micro --tmp-dir /path/to/tmp
curl -O https://datasets.clickhouse.com/hits_compatible/hits.csv.gz && gunzip hits.csv.gz   # into the repository root
```

**Pruning counts** (Table 1, Figure 2, Table 2), at tag `counting`:

```bash
git checkout counting
cd pruning_opportunity
./build_stock.sh                       # DuckDB v1.4.4 with the counters only (baseline)
./build_selective.sh                   # the repository's duckdb/ tree with all optimizations
../.venv/bin/python harness/build_db.py --scale large --dbs clickbench
./run_final_s1.sh                      # builds the microbenchmark database (single-threaded load)
./run_final_s2.sh && ./run_final_chain.sh
./run_final_all4.sh && ./run_final_cells.sh && ./run_final_q19.sh
../.venv/bin/python final_aggregate.py
```

**Runtimes** (Figure 3), at tag `timing`, on an EC2 `m8a.4xlarge` instance (Ubuntu 24.04) as described in
`ec2-experiment-plan.md`. The setup script copies the databases from an S3 bucket of your own: upload them with
`BUCKET=s3://your-bucket s3_upload_db.sh` from the machine that built them, then on the instance:

```bash
git clone -b timing https://github.com/ITU-DASYALab/pruning-coding-agent-study.git ~/repo
BUCKET=s3://your-bucket ~/repo/pruning_opportunity/ec2/ec2_setup.sh
BUCKET=s3://your-bucket ~/repo/pruning_opportunity/ec2/ec2_run.sh   # M1, then M2; aggregates into results/ec2
```

## How the agent was prompted

`pruning_opportunity/methodology/` (tag `timing`) documents the two runs: `methodology.md` (sessions, steps, tokens,
and cost), `user-prompts.md` and `agent-prompts.md` (the prompts, verbatim), and
`nullspace-occupancy-provenance.md` (where the ideas for the nullspace and occupancy statistics came from). In the
prompts, AWS account details, resource ids, and local paths are replaced by placeholders such as `<bucket>`, and
references to commits and branches of the internal repository by the tags above.

## License

MIT, see [LICENSE](LICENSE). DuckDB in `duckdb/` is under its own MIT license.
