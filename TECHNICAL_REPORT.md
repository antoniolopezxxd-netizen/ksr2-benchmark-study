# KSR2 v1.1 Technical Report

## Evidence scope

This report describes a public engineering evidence study. Aggregated JSON
summaries and this report are the published evidence; private source, harnesses,
raw traces, per-block databases, and the frozen private manifest are not
included in this repository. Historical commands below are methodology
descriptions, not publicly executable reproduction instructions.

The I13 aggregate of `467,711` precedence relationships is published, while the
underlying private trace is not. Independent deterministic oracle and
sanitizer mechanisms are not presented as independent human or third-party
experimental replication.

Completion of the final independent adversarial source-code review was not
established by the public evidence.

## 1. Scope

This report covers the engineering release `KSR2 1.1.0` and the measured
performance characterization on the target device. The frozen v1.0 release
(`ksr2-posix-benchmark-20261209T035757Z`) is the reference; it was verified
before and after the mission and re-executed contemporaneously as
`v1.0-reexec`. The authoritative machine-readable evidence is under
`results/`; this document summarizes and explains it.

## 2. Environment

| Item | Value |
|---|---|
| Device | Samsung Galaxy S21 (SM-G991B), Exynos 2100, ARM64, 8 cores |
| OS | Android 15, Termux, zsh |
| SQLite | system `libsqlite3` 3.54.0 |
| Compiler | clang/cc, C11, `-O2 -Wall -Wextra -Werror -pthread` |
| Thermal admission | NDK `AThermal` probe + `termux-battery-status`, fail-closed |
| Baseline binary | `41452269e7802ae358aab8ab46c6752fde3b5cf7ad4ac5b9cbd0fffececc072a` |

The device is a phone, not a lab server: CPU frequency, scheduler placement and
Android background activity vary, and the platform raises its thermal status
under sustained load. The campaign is therefore paced by cooling waits and
every measurement is taken under a valid admission sample.

## 3. Stage 1 — correction, invariants, recovery, sanitizers

### 3.1 Build and unit/adversarial suite

* Clean build with `-std=c11 -O2 -Wall -Wextra -Werror -pthread`: 0 warnings.
* Native suite: **187 tests, 0 failures** (`build/test.log`).
* The suite covers: asynchronous credits and batch-fill capacity at `N=1`,
  backpressure, close/drain, cancellation, zero KSR2 allocations in the
  stationary loop, descriptor leaks, authority `RENEWED`/`REACQUIRED`/`LOST`
  semantics, old-token rejection, WAL admission stop, busy-budget exhaustion,
  `max_page_count` storage exhaustion, ambiguous-COMMIT reconciliation
  (`COMMITTED` vs `INDETERMINATE`), VFS functional equivalence, and the
  v1.0-compatible durability/worker paths.

### 3.2 Sanitizers

* ASan+UBSan: **187/187 tests, 0 failures**, plus async and sync engine runs,
  export and recovery (`build/asan-test.log`, `results/sanitizers/`).
* LeakSanitizer: `NOT_SUPPORTED` on this platform.
* TSan: a minimal pure-pthread reproducer (no SQLite, no KSR2 code) compiled
  with `-fsanitize=thread` aborts with
  `ThreadSanitizer: CHECK failed: tsan_rtl.cpp:1062 "((thr->ignore_reads_and_writes)) > ((0))"`.
  The classification is exactly `TSAN_RUNTIME_UNUSABLE_ON_TESTED_ENVIRONMENT`.
  This is not a claim that Bionic is universally incompatible with TSan, nor
  that the code is race-free.

### 3.3 Recovery

Seven external `SIGKILL` scenarios, all **PASS**, `confirmed_loss = 0`,
`duplicate_effects = 0`:

| Scenario | Intervention |
|---|---|
| S1 | kill before the start gate release |
| S2 | kill after statements, before `COMMIT` |
| S3 | kill after `COMMIT`, before the external ACK append (8 `COMMITTED_WITHOUT_ACK`, then two idempotent restarts) |
| S5 | live lease steal with a higher fence token; the old worker commits zero operations |
| S6 | same operation id with a different payload → `IDEMPOTENCY_CONFLICT` |
| S7 | 4 concurrent worker processes, 50 ms leases, 400 operations, zero duplicates |
| S8 | injected resource failure after 4 operations inside a batch |

### 3.4 Independent oracle

* Canonical matrix: 12 points, **116,000 operations**, all `VERIFIED`
  (100,000 main, 8,000 durability, 8,000 reduced group).
* Positive verification coverage: 14/14.
* Negative cases: **7/7** contractual (missing operation, digest, duplicate
  effect, fencing token, corruption, WAL omission, I13 precedence) plus one
  extra stale-export case. Each mutates a private copy only.
* WAL inclusion: a database whose newest committed frames live only in a
  pending WAL is verified with `main_only_ops = 0`.
* I13 fixture: 1,000 operations, `ops_observed = 1000`,
  `ops_excluded_idempotent = 0`, `precedence_edges_checked = 467,711`,
  `violations = 0` in the published aggregate result; the underlying private
  trace is retained outside this repository. The seventh negative swaps only timestamps between two
  non-overlapping operations and is rejected by I13 alone
  (`db_checks_passed_before_precedence = true`,
  `only_precedence_rejected = true`).

### 3.5 Invariants

`results/INVARIANTS.json`: **I01–I13 all PASS**, recomputed from current
artifacts. I13 is empirical trace validation, not formal verification.

## 4. Stage 2 — experimental characterization

### 4.1 Design

* Primary (single confirmatory) hypothesis: integral throughput `T_integral`
  at `main/w8`, `v1.1-C` vs `v1.0-reexec`, N = 7 paired blocks.
* `T_integral = confirmed_ops / (t_close − t_start)`, measured by an external
  supervisor whose boundary starts before process creation and ends after
  `waitpid`, including the final checkpoint, authority release and close.
* Paired log differences `d_i = ln(T_C) − ln(T_v1.0)`; median, IQR, min–max,
  directional consistency `k/7`, exact two-sided paired sign permutation.
* All other comparisons are secondary/exploratory and carry no confirmatory
  p-value. Mann-Whitney U is not used. No bootstrap interval is presented as
  asymptotic on N ≤ 10.
* Each block: fresh database, contractual seed and independent oracle
  verification. Blocks with at least 5,000 operations (E1, E3, E4-main) are
  preceded by a 2,000-operation discarded warm-up on a throwaway database with
  the same binary and flags. The smaller exploratory blocks (E2, E5, E6, E7)
  skip the warm-up; the discarded total is reported separately in the
  accounting table.

### 4.2 Results

#### 4.3 Accounting

| Quantity | Value |
|---|---:|
| `canonical_acceptance_ops` | 116000 |
| `measured_ops` | 3259000 |
| `warmup_ops` | 224000 |
| `verified_blocks` | 228 |
| `aborted_runs` | 0 |
| `aborted_ops` | 0 |
| `equivalence_control_ops` | 54000 |

Warm-up operations, aborted runs and equivalence controls are counted
separately and are never mixed into the measured replicas.

#### 4.4 E1 — paired ablation and primary hypothesis

Variant B (busy handler with the v1.0 checkpoint policy) multi-connection
probe: **verified**.

**Primary (confirmatory) hypothesis:** `main/w8`, `v1.1-C` vs
`v1.0-reexec`, paired blocks.

| Metric | Value |
|---|---|
| Paired blocks | 7 |
| Directional consistency | 6/7 |
| Median ratio (C / v1.0) | 1.563 |
| Ratio IQR | 1.366 – 1.688 |
| Log-ratio min–max | -0.002 – 0.598 |
| Exact sign permutation p (two-sided) | 0.031250 |
| p_min = 2/2^n | 0.015625 (n=7, zeros=0) |

Paired per-block ratios:

| Block | T_C (ops/s) | T_v1.0 (ops/s) | Ratio |
|---|---:|---:|---:|
| E1/8/0 | 35524 | 22616 | 1.571 |
| E1/8/1 | 31097 | 19897 | 1.563 |
| E1/8/2 | 29208 | 16055 | 1.819 |
| E1/8/3 | 38161 | 22611 | 1.688 |
| E1/8/4 | 35485 | 23683 | 1.498 |
| E1/8/5 | 18366 | 18411 | 0.998 |
| E1/8/6 | 26126 | 19124 | 1.366 |

Secondary/exploratory paired medians (no confirmatory p-value):

| Comparison | N | k/N | Median ratio | IQR |
|---|---:|---|---:|---|
| C_vs_A_w1 | 5 | 1/5 | 0.931 | 0.918 – 1.000 |
| C_vs_A_w2 | 5 | 4/5 | 1.076 | 0.960 – 1.193 |
| C_vs_A_w4 | 5 | 5/5 | 1.359 | 1.355 – 1.483 |
| C_vs_A_w8 | 7 | 7/7 | 1.526 | 1.500 – 1.786 |
| C_vs_B_w1 | 5 | 1/5 | 0.998 | 0.963 – 1.000 |
| C_vs_B_w2 | 5 | 4/5 | 1.142 | 1.029 – 1.199 |
| C_vs_B_w4 | 5 | 5/5 | 1.355 | 1.321 – 1.410 |
| C_vs_B_w8 | 7 | 7/7 | 1.687 | 1.501 – 1.858 |
| C_vs_v1_0_w1 | 5 | 0/5 | 0.922 | 0.809 – 0.999 |
| C_vs_v1_0_w2 | 5 | 2/5 | 1.000 | 0.996 – 1.284 |
| C_vs_v1_0_w4 | 5 | 5/5 | 1.285 | 1.214 – 1.371 |
| C_vs_v1_0_w8 | 7 | 6/7 | 1.563 | 1.366 – 1.688 |

#### 4.5 E2 — durability and reduced-group profiles

| Profile | Level | N | k/N | Median ratio (C/v1.0) |
|---|---:|---:|---|---:|
| durability | 1 | 5 | 0/5 | 0.423 |
| durability | 2 | 5 | 0/5 | 0.723 |
| durability | 4 | 5 | 0/5 | 0.789 |
| durability | 8 | 5 | 1/5 | 0.740 |
| reduced_group | 1 | 5 | 0/5 | 0.996 |
| reduced_group | 2 | 5 | 2/5 | 0.999 |
| reduced_group | 4 | 5 | 5/5 | 1.492 |
| reduced_group | 8 | 5 | 5/5 | 1.986 |

#### 4.6 E3 — instrumentation overhead

| Level | N | k/N | Median ratio (lean/full) |
|---|---:|---|---:|
| w1 | 5 | 4/5 | 1.090 |
| w8 | 5 | 4/5 | 1.075 |

A ratio above 1 means the lean variant is faster; the difference is the
cost of stage histograms plus the I13 trace.

#### 4.7 E4 — diagnostic VFS profile

| Profile/level | WAF (wal bytes / payload bytes) | WAL bytes | DB bytes | WAL syncs | Equivalent |
|---|---:|---:|---:|---:|---|
| main/w1 | 25.64 | 25642944 | 9596928 | 205 | yes |
| main/w8 | 34.41 | 34406184 | 9621504 | 211 | yes |
| durability/w1 | 846.25 | 67699904 | 1130496 | 2007 | yes |
| durability/w8 | 845.48 | 67638104 | 1122304 | 2007 | yes |

`physical_nand_writes` is `NOT_OBSERVED` for every point. The shim counts
SQLite I/O calls only.

#### 4.8 E5 — Pareto frontier

| Point | Blocks | T_integral (ops/s) | p50 (µs) | p99 (µs) | max (µs) | WAL frames/op |
|---|---:|---:|---:|---:|---:|---:|
| w1_b1 | 3 | 1344 | 487.3 | 2989.9 | 52764.7 | 8.21 |
| w1_b16 | 3 | 11045 | 1055.8 | 2628.7 | 25845.4 | 1.45 |
| w1_b256 | 3 | 32949 | 4949.7 | 9169.5 | 16469.3 | 0.24 |
| w1_b64 | 3 | 21994 | 1872.3 | 3341.7 | 5787.1 | 0.57 |
| w8_b1 | 3 | 2488 | 2738.4 | 5522.2 | 58479.5 | 8.25 |
| w8_b16 | 3 | 9474 | 1118.5 | 2715.9 | 16521.3 | 2.15 |
| w8_b256 | 3 | 32939 | 4874.9 | 7636.9 | 8767.4 | 0.28 |
| w8_b64 | 3 | 22019 | 1857.4 | 3552.2 | 13980.7 | 0.82 |

#### 4.9 E6 — open-loop paced submission

Measured un-paced capacity at `main/w4`: **39806 ops/s**.

| Target rate | Scheduled | Admitted | Rejected (BP) | Committed | Failed | Pending | Rejection | p50 (µs) | p99 (µs) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 9951 | 10000 | 10000 | 0 | 10000 | 0 | 0 | 0.0 % | 857.6 | 4628.7 |
| 19903 | 10000 | 10000 | 0 | 10000 | 0 | 0 | 0.0 % | 1221.5 | 6375.4 |
| 29854 | 10000 | 10000 | 0 | 10000 | 0 | 0 | 0.0 % | 1276.9 | 5950.4 |
| 35825 | 10000 | 10000 | 0 | 10000 | 0 | 0 | 0.0 % | 3247.9 | 13947.1 |
| 37616 | 10000 | 10000 | 0 | 10000 | 0 | 0 | 0.0 % | 2940.4 | 11133.1 |
| 41198 | 10000 | 10000 | 0 | 10000 | 0 | 0 | 0.0 % | 2073.4 | 9087.1 |

Derived mean-occupancy estimate (illustrative, not empirical validation).
For a finite block, the time-averaged number of operations in the system over
an interval `T` that contains every arrival and departure equals
`N · W̄ / T`. Using `N = engine.ops_committed`, `W̄ = engine.latency_ns.mean`
(`ack − scheduled`) and `T = engine.window.wall_ns` gives
`L̂ = engine.throughput_ops_s · W̄`, because `throughput_ops_s = N / wall_ns`
in every E6 block. All inputs are published in `results/E6-summary.json`; no
measurement was added or altered.

| Target rate | N | `wall_ns` (ms) | λ = N/T (ops/s) | W̄ (ms) | L̂ = λW̄ | L̂ with other published intervals | Superseded `L_little` |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 9951 | 10000 | 1006.2 | 9,939 | 1.004 | **10.0** | 9.5 – 8.7 | 8.5 |
| 19903 | 10000 | 503.8 | 19,848 | 1.501 | **29.8** | 26.4 – 22.9 | 12.2 |
| 29854 | 10000 | 336.4 | 29,724 | 1.660 | **49.3** | 43.2 – 36.5 | 12.8 |
| 35825 | 10000 | 283.8 | 35,230 | 4.157 | **146.5** | 129.0 – 103.0 | 32.5 |
| 37616 | 10000 | 268.3 | 37,271 | 3.827 | **142.6** | 124.9 – 108.3 | 29.4 |
| 41198 | 10000 | 244.6 | 40,890 | 2.721 | **111.3** | 93.7 – 77.0 | 20.7 |

Scope of this estimate:

- **Population.** Latency samples, committed operations and the throughput
  numerator are the same 10,000 operations per block (0 rejected, 0 pending).
- **System boundary and interval — not established.** `W̄` starts at each
  operation's scheduled time and ends at acknowledgement; the start and end
  events of `wall_ns` are not documented in the public evidence. `wall_ns`
  exceeds the schedule span `N/target_rate` by 1.2–4.7 ms, which is consistent
  with, but does not prove, an interval from the first scheduled arrival to the
  last acknowledgement. The block also publishes two other intervals
  (`window.window_s` and the supervisor `t_close_mono − t_start_mono`); using
  them instead changes `L̂` by up to about 30% (range column).
- **No independent occupancy measurement.** No time-averaged in-system count
  is published. `pipeline.max_inflight` is a maximum over a narrower boundary
  (admitted, credit-holding operations) and is not used as a check.
- Consequently, `L̂` is an **illustrative derived occupancy estimate**. It is
  not an empirical validation of Little's law and supports no claim beyond the
  published latency and throughput observations.

**Correction note.** The previous revision of this table, and the
`little_law` entries of `results/E6-summary.json`
(`lambda`, `W_p50`, `L_little`), are **superseded derived calculations**:
they used the median instead of the mean for `W`, and in place of a measured
arrival rate they used the target rate (`9951`) for the first row and the block
operation count (`10000`) for every higher target rate. The
JSON file is preserved unchanged, with its recorded checksum; all measured
E6 observations above, and the E1 confirmatory result, are unaffected.

#### 4.10 E7 — concurrent readers and WAL pinning

| Readers | Status | Committed | Passive (busy,pnLog,pnCkpt) | TRUNCATE under snapshot | After close |
|---:|---|---:|---|---|---|
| 2 | PASS | 10000 | (0,2626,0) | busy=1 pnLog=2626 pnCkpt=0 | busy=0 pnLog=0 pnCkpt=0 |
| 4 | PASS | 10000 | (0,2906,0) | busy=1 pnLog=2906 pnCkpt=0 | busy=0 pnLog=0 pnCkpt=0 |

`pnLog == 0 && pnCkpt == 0` after the reader closes is the truncation
contract; the open-snapshot TRUNCATE is documented as blocked, with and
without a busy callback.


## 5. Regressions and physical explanation

### 5.1 Primary hypothesis (confirmatory)

`T_integral` at `main/w8` for `v1.1-C` vs `v1.0-reexec` over 7 paired blocks:
median ratio **1.563** (IQR 1.366–1.688),
min–max log ratio -0.002–0.598, directional
consistency **6/7**, exact two-sided paired sign-permutation
**p = 0.03125** (n = 7, zeros = 0, 2^7 = 128
sign assignments). The one non-positive block is a practical tie (ratio 0.998),
not a regression: it is reported as measured and counted against the hypothesis.

### 5.2 Partial performance regression in `durability` (batch = 1)

`v1.1-C` is **slower** than `v1.0-reexec` in durability mode:
median ratios w1 0.42 (0/5),
w2 0.72 (0/5),
w4 0.79 (0/5),
w8 0.74 (1/5).

**Physical explanation.** Durability mode fixes one operation per transaction, so
there is nothing to amortise. Every operation pays a full credit acquisition and
completion handshake, is published to the FIFO, and is then committed by a single
user-space writer. The v1.0 durability path has each worker commit directly on its
own connection under a retained long lease; the SQLite write lock serialises the
commits without an extra user-space queue, and the OS scheduler overlaps the
fsync waits. The v1.1-C pipeline is therefore a net cost when the batch size is 1.
This is a measured throughput trade-off under the tested durability
configuration, not evidence of reduced durability guarantees. It is reported
as a partial performance regression.

### 5.3 `main` worker scaling

Secondary paired medians (C / v1.0): w1 0.922 (0/5),
w2 1.000 (2/5), w4 1.285 (5/5).
At w1 the pipeline is roughly neutral because the producer rate limits batch
coalescing (observed average batch about half of `batch_size`, which doubles the
commit count). As workers are added, removing per-batch authority contention
dominates and the median ratio rises. The single confirmatory comparison remains
`main/w8`.

### 5.4 Reduced group and instrumentation

`reduced_group`: w1 0.996, w2 0.999,
w4 1.492 (5/5),
w8 1.986 (5/5).

Instrumentation overhead (E3, lean / full): w1 1.090
(4/5), w8 1.075
(4/5). The stage histograms plus the
I13 trace cost roughly 7–9 % at these batch sizes.

### 5.5 I13 evidence in this revision

The verification fixture trace contains `ops_observed = 1000`,
`ops_excluded_idempotent = 0`,
`precedence_edges_checked = 467711` and
`violations = 0`. The seventh negative mutates only trace
timestamps and is rejected by I13 alone.


## 6. Limits

See `LIMITATIONS.md`. The main ones: thermal pacing, TSan classification,
unsupported LeakSanitizer, no physical power-loss test, VFS statistics never
imply NAND writes, and I13 is empirical rather than formal.

## 7. Historical reproduction methodology

The commands below describe the frozen private development methodology. They
are not publicly executable reproduction instructions because the source,
harnesses, and raw evidence are retained privately.

```sh
make all
make test            # 187 tests -> build/test.log
make sanitizers      # ASan/UBSan + TSan probe classification
make bench           # canonical matrix (116k ops)
make experiments     # E1-E7
python3 benchmarks/run_verification.py
python3 benchmarks/run_recovery.py
python3 benchmarks/build_invariants.py
python3 verifier/acceptance.py
sha256sum -c SHA256SUMS
```

Every command above is read-only with respect to the sealed artifacts except
the new logs it writes in `build/` and `results/`.
