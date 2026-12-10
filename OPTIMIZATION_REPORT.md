# KSR2 v1.1 Optimization Report

This report explains what was changed, why, and how each step is attributed.
Each ablation step is a **combined effect**; no individual causal claim is made
for a single factor inside a step.

## 1. Measured v1.0 bottlenecks (from the frozen v1.0 matrix)

The v1.0 final matrix (`results/analysis.json` in the baseline) showed:

* grouped throughput collapsed as workers increased: 64,511 ops/s at w1,
  47,647 at w2, 35,352 at w4 and 23,981 at w8 (batch 256);
* queue wait was not decomposed (stamped to 0) and commit latency was stamped
  batch-wide onto every operation;
* durability throughput was ~2,800–3,550 ops/s with 13 retries at w8;
* the WAL was not instrumented (only the post-run file size was recorded), and
  every worker used `sqlite3_busy_timeout`, which hides contention.

The physical cause of the grouped regression is authority contention: each
worker opens its own connection, so every batch needs its own `BEGIN
IMMEDIATE`, authority acquire, commit and release. Adding workers adds
contention without adding commit capacity.

## 2. v1.1 changes and the ablation ladder

| Variant | Change set | What it isolates |
|---|---|---|
| `v1.0-reexec` | frozen binary, contemporaneous | reference |
| `v1.1-A` | sync engine + instrumented busy handler + `wal_autocheckpoint=0` + `vmhwm`/rusage + stage timings | contention instrumentation and checkpoint policy (combined) |
| `v1.1-B` | `v1.1-A` with `wal_autocheckpoint=1000` | busy handler with the v1.0 checkpoint policy (combined) |
| `v1.1-C` | async FIFO single writer + bounded credits + `_Alignas(64)` + zero-alloc stationary loop | hot-path restructure (combined) |
| `v1.1-C-lean` | `v1.1-C` without stage histograms and without the I13 trace | observability cost |

`v1.1-B` is included only if a multi-connection run still passes I01-I12; the
harness records that decision (`E1.probe`).

### 2.1 Single writer, asynchronous producers

v1.0 serialised authority per batch across worker connections. v1.1-C uses one
writer connection that holds the lease for the whole run and renews it, while
`N` producers build payloads and SHA-256 digests in parallel and submit them
through a bounded-credit FIFO. Commit capacity is unchanged (one SQLite writer),
but the authority round-trip disappears from the critical path and producers
never block one-by-one on acknowledgements.

### 2.2 Bounded credits and guaranteed batch window

`ring_capacity = next_pow2(max(512, 2*batch_size))` and
`credits_per_producer = max(batch_size/N, 1)` with `total_credits <=
ring_capacity`. With one producer the window is at least a full batch, so the
batch can fill even at `N = 1`. A request slot is not reused until the producer
has observed the completion and returned its credit.

### 2.3 Cache isolation and zero allocations

Request slots, producer contexts and writer counters are 64-byte aligned and
separated. All buffers are allocated before the timed window; the KSR2
allocation wrapper counts calls and bytes, and the run reports
`zero_alloc_observed=true` only when the counters are identical across the
stationary loop. SQLite's internal allocations are independent and excluded by
contract.

### 2.4 Honest per-operation latency

Each operation carries its own `t_invoke`, `t_prep_done`, `t_enqueue`,
`t_begin`, `t_commit`, `t_ack` and delivery observation. A batch shares the
`BEGIN`/`COMMIT` boundary with its members because that is the real boundary;
nothing is stamped batch-wide as if it were per-operation latency.

### 2.5 WAL accounting and admission stop

The WAL hook reports frames current/peak and logical growth and always returns
`SQLITE_OK`. Crossing `--max-wal-bytes` raises an admission stop flag; the
already-confirmed batch stays durable and the run ends as `STOPPED_WAL`
(status 2, exit code 0). Logical growth is reported only for the single-writer
case with `wal_autocheckpoint=0` and no externally observed write.

### 2.6 Busy handler

Bounded exponential backoff (50 µs → 2 ms) with jitter, per-operation and
cumulative budgets, and three separate counters (handler callbacks/wait,
SQLite busy returns by extended code, application retries). This replaces
`sqlite3_busy_timeout`, which cannot distinguish `SQLITE_BUSY_SNAPSHOT` and
cannot bound the cumulative wait of a run.

### 2.7 Diagnostic VFS profile

A separate diagnostic run wraps only the target database, WAL, SHM and journal
files, forwards every operation with the same file pointer, and records
requested bytes, successful bytes, calls, errors and synchronisations. The
same workload is also run without the shim and the oracle's order-independent
semantic digest must match.

### 2.8 I13 observability

The writer emits a per-operation CSV trace (`op_id`, flags, invoke, scheduled,
ack, durable `commit_seq`, attempt, outcome). The cost of this trace plus the
stage histograms is measured by `v1.1-C` vs `v1.1-C-lean` (E3).

## 3. Measurement method

* Every block starts from a fresh database and the contractual seed
  (primary `5427772351909546318`, durability `5427772351759864385`).
* For blocks with at least 5,000 operations (E1, E3, E4-main), a 2,000-operation
  warm-up run is executed first on a throwaway database with the same binary and
  flags, then discarded. The measured block itself starts from a fresh database;
  warm-up operations are counted separately and never mixed into the measured
  window. Smaller exploratory blocks (E2, E5, E6, E7) skip the warm-up and are
  labelled as such in the per-block records.
* An external supervisor starts immediately before process creation and stops
  immediately after `waitpid`; the same boundary is used for every binary.
  `T_integral = confirmed / (t_close − t_start)` includes the final checkpoint,
  authority release and close.
* Every valid block is independently verified by the Python oracle; the
  verification result is stored next to the block.
* Paired blocks randomize variant order with a fixed RNG seed; block order is
  recorded.

## 4. Statistical design

* **Confirmatory hypothesis (single):** `T_integral` at `main/w8`,
  `v1.1-C` vs `v1.0-reexec`, N = 7 paired blocks.
* Statistic: paired log differences `d_i = ln(T_C,i) − ln(T_v1.0,i)`.
* Report: median, IQR, min–max, directional consistency `k/7`, and the exact
  two-sided paired sign-permutation test. `p_min = 2/2^n` for `n` non-zero
  differences; exact zeros are reported and excluded.
* Mann-Whitney U is not used on paired data. No bootstrap interval is presented
  as asymptotic on N ≤ 10. Secondary and exploratory comparisons carry no
  confirmatory p-value.

## 5. Results

The measured results are in `TECHNICAL_REPORT.md` and in
`results/experiments/`. The machine-readable primary record is
`results/experiments/E1/summary.json`:

* `primary_hypothesis.n_pairs`
* `primary_hypothesis.median_ratio` / IQR / min–max
* `primary_hypothesis.directional_consistency`
* `primary_hypothesis.sign_permutation`

Regression, if observed, is reported as measured. A negative or inconclusive
primary result is not reclassified as a success.

## 6. What is not claimed

No claim is made that a single factor (for example `_Alignas(64)` alone) caused
a measured difference. No claim is made that v1.1 is faster on workloads that
were not measured. No claim is made about physical NAND write amplification.
See `LIMITATIONS.md`.
