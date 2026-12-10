# KSR2 v1.1 Architecture

## 1. Transactional authority

SQLite WAL is the only authority. `synchronous=FULL` and `wal_autocheckpoint`
are configured and verified **before** any custom WAL hook is installed. Every
mutation transaction executes, in this order, inside one `BEGIN IMMEDIATE`:

1. durable authority validation (holder, `fence_token`, `epoch`, expiry);
2. idempotency validation (`op_id` primary key, payload digest comparison);
3. resource mutation, `operations`, `history` and `txlog` writes;
4. optional authority release;
5. `COMMIT`.

The acknowledgement is emitted only after `COMMIT` returns `SQLITE_OK`.

### Authority state machine (H04)

```
UNHELD ──acquire──▶ HELD ──renew──▶ RENEWED
                      │               │
                      ├──reacquire────┤ (strictly greater fence_token)
                      ├──lost─────────┤ (another live holder)
                      └──release──────▶ RELEASED
```

Transitions are recorded in `authority_state_log` inside the same transaction
that changes the authority row. Rules:

* **RENEWED** extends the monotonic (`CLOCK_BOOTTIME`) deadline and keeps the
  same `fence_token` and holder. Renewals are not written to `authority_log`,
  so the strictly-increasing token invariant of that table is preserved.
* **REACQUIRED** generates a strictly greater `fence_token`. Requests already
  queued under the previous token are **not** silently re-authorized: the
  writer resolves them as `NOT_COMMITTED` with `AUTHORITY_LOST` and continues
  only with requests admitted under the new token.
* **LOST** never converts a previously confirmed operation into a failure.
  Confirmed operations stay `COMMITTED`; requests never sent to SQLite become
  `NOT_COMMITTED`; a `COMMIT` whose outcome is unknown is reconciled by
  durable identity (all present → `COMMITTED`, none → `NOT_COMMITTED`, partial
  → explicit `INDETERMINATE`/corruption error, never success).
* Authority is released only if the owner label and token still match.

## 2. Hot path (`v1.1-C`)

```
 producer 0 ─┐
 producer 1 ─┤  bounded credits      ┌──────────────┐
   ...       ├──────────────────────▶│ FIFO ring    │
 producer N ─┘  payload + SHA-256    │ (power of 2) │
                                     └──────┬───────┘
                                            │ strict ticket order
                                     ┌──────▼───────┐
                                     │ single writer│  BEGIN IMMEDIATE →
                                     │ (authority)  │  validate → mutate →
                                     └──────┬───────┘  COMMIT → publish ACK
                                            │
                              per-producer completion ring
```

* `ring_capacity = next_pow2(max(512, 2*batch_size))`.
* `credits_per_producer = max(batch_size / N, 1)`, capped so that
  `total_credits <= ring_capacity`. With `N = 1` the single producer therefore
  owns at least `batch_size` credits: the in-flight window can always hold a
  full batch.
* Request lifecycle: `PRODUCER_OWNED → QUEUED → COMMITTING → RESOLVED` with
  final `COMMITTED / NOT_COMMITTED / INDETERMINATE`. The writer publishes the
  result to the producer's completion ring; the producer records the ACK
  observation and only then returns the credit. This bounds in-flight work and
  guarantees that a slot is never reused before it is resolved.
* A `close_queue` path drains every published request, waits for producers to
  finish publishing, and never leaves a producer waiting for a completion that
  will not arrive.
* Producer-private and writer-private counters live in separate 64-byte-aligned
  structures; request slots are 64-byte aligned. The arrays are allocated
  before the timed window.
* All KSR2-owned allocations in the stationary loop are counted by the
  `ksr2_alloc`/`ksr2_free` wrappers. `zero_alloc_observed` is true only when the
  counter and byte count are identical before and after the loop. SQLite's
  internal allocations are independent and explicitly out of scope.

### Per-operation timing

| Field | Interval |
|---|---|
| `t_prep_ns` | payload construction + SHA-256 |
| `t_backpressure_ns` | credit/slot wait (paced runs: scheduled → invoke) |
| `t_queue_wait_ns` | enqueue → `BEGIN IMMEDIATE` |
| `t_commit_ns` | `BEGIN IMMEDIATE` → `COMMIT` |
| `t_e2e_ns` | invoke (or scheduled) → post-`COMMIT` acknowledgement |
| `t_delivery_ns` | acknowledgement publication → producer observation |

No batch-wide timestamp is stamped onto operations as if it were per-operation
latency. Operations that share a transaction share the `BEGIN`/`COMMIT`
boundary, which is their real boundary.

## 3. Synchronous engine (`v1.1-A/B`)

The v1.0-compatible path is preserved for the ablation and for the multi-process
recovery scenarios: `N` worker threads, one connection each, per-batch
authority acquisition, and `ksr2_commit_batch`. It uses the same authority
state machine, busy handler and failure typing. It remains the multi-connection
mode used by the recovery suite.

## 4. WAL accounting (H02)

`PRAGMA page_size` is read dynamically; `frame_bytes = page_size + 24` and the
WAL header is 32 bytes.

* `wal_frames_current` — last value reported by the hook.
* `wal_frames_peak` — maximum observed.
* `wal_committed_frame_growth` — logical growth, **reported only** for a single
  writer with `wal_autocheckpoint=0` and no externally observed write
  (`PRAGMA data_version` sampling), so no ordering assumption across
  connections is made. Otherwise it is `null`.
* Crossing `--max-wal-bytes` raises an atomic stop flag. The hook always
  returns `SQLITE_OK`, so a batch that is already confirmed is never turned
  into a failure. The writer then stops admitting new transactions, drains the
  queued ones as `NOT_COMMITTED`, and the run reports `STOPPED_WAL` (status 2,
  process exit code 0). This is a **post-commit admission-stop threshold**, not
  a pre-commit physical ceiling.
* The final `PRAGMA wal_checkpoint(TRUNCATE)` return is checked: `busy == 0`
  and `log == ckpt` define `checkpoint_complete`.

## 5. Busy handler

`sqlite3_busy_timeout` is replaced by `sqlite3_busy_handler` with bounded
exponential backoff (50 µs → 2 ms) plus short jitter. Two budgets apply:
per operation (`busy_budget_ms`, `busy_max_callbacks`) and cumulative for the
run (`busy_cumulative_ms`). Exhaustion returns 0 from the callback and the
engine returns the typed `BUSY_BUDGET_EXCEEDED`. Three separate counters are
kept: handler callbacks and waited nanoseconds, SQLite busy returns
(`SQLITE_BUSY`, `SQLITE_BUSY_SNAPSHOT`, other extended codes), and application
retries. This bounds handler-managed waiting, not a kernel-blocked I/O call. A separate
fixed retry bound exists in `ksr2_commit_tx`: up to 10 COMMIT attempts with a
2 ms sleep (20 ms) for `SQLITE_BUSY`, after which the transaction is rolled
back and the error is returned. That bound is independent of the busy budget
and is documented in `LIMITATIONS.md`.

## 6. Diagnostic VFS shim (E4)

A separate run installs a shim VFS. The real file object stays at offset 0; a
trailer records the original `io_methods` and the file kind. Only the target
database, its `-wal`, `-shm` and `-journal` files are wrapped; foreign or
ancillary files are never touched. Each distinct `io_methods` table gets its own
wrapper table. `xWrite` and `xSync` record requested bytes, successful bytes,
calls, errors and synchronisation calls separately. Functional equivalence is
verified by running the same workload with and without the shim and comparing
the oracle's order-independent semantic digest. Physical NAND/F2FS write
amplification is `NOT_OBSERVED` by construction.

## 7. Telemetry admission

Admission is fail-closed. `thermal_probe` (NDK `AThermal`) is sampled at most
once every 10 s and a sample older than 15 s is rejected. Any missing, null,
non-numeric, `NaN` or `Inf` required field produces
`DENIED_INVALID_TELEMETRY`; nothing is coerced to 0. Gates:
`thermal_status == 0`, `headroom_10s < 0.9`, battery ≤ 40.0 °C, battery ≥ 20 %
or charging, `MemAvailable ≥ 1500 MiB`, storage ≥ 2 GiB. Sustained campaigns
use cooling waits; a block that starts without a valid admission is discarded
whole and re-executed later, never stitched into a partial replica.

## 8. Observable invariants

I01-I12 are the v1.0 contract (atomicity, uniqueness, idempotency, state
conservation, fencing monotonicity, transactional authorization, temporal
semantics, confirmation after persistence, idempotent recovery, resource
integrity, explicit failure, external verification). I13 adds empirical
real-time precedence over a per-operation trace; `INVARIANTS.md` defines the
evidence for each one and `results/INVARIANTS.json` is recomputed from current
artifacts.
