# Experimental Methodology

## Evidence Categories

- **Measured experimental operations:** operations inside timed experimental replicas.
- **Warm-up operations:** discarded pre-block runs for eligible profiles; never mixed into measured replicas.
- **Canonical acceptance operations:** contractual matrix operations used for acceptance and verification.
- **Equivalence-control operations:** runs comparing behavior with and without a diagnostic instrument or implementation variant.
- **Native tests:** unit/adversarial test cases, reported separately from experimental operations.
- **Experimental blocks:** the repository's published 228-block accounting unit. Blocks, paired comparisons, Pareto points, and reader phases are heterogeneous accounting units and must not be substituted for one another.

The public repository publishes aggregated JSON summaries and documentary reports. Historical private raw traces, harnesses, source, logs, and internal manifests remain outside the public inventory and are not public reproduction instructions.

## Platform & Admission Control
- **Target environment:** ARM64 Linux/Android userspace (unprivileged execution).
- **Thermal admission:** Strict fail-closed pre-block admission using an external NDK `AThermal` probe and battery telemetry (`max_temperature = 35.5 °C`, `0` over-temperature aborts across `135` samples).
- **Scope honesty:** Hardware `sysfs` thermal zones are not readable from unprivileged Android userspace; thermal claims are bounded to NDK/battery telemetry.

## Workload & Statistical Protocol (E1–E7)
- **E1 (Primary paired A/B):** Interleaved randomized blocks comparing `v1.1-C` against `v1.0-reexec` at `w=8`, `batch=256` (`N=7` pairs), summarized via median log-ratio and quartiles (`1.563x`, `+56.3%`, directional consistency `6/7`).
- **E2 (Durability & reduced-group profiles):** Paired regressions explicitly reported (`durability` `batch=1`, `reduced_group`).
- **E3 (Instrumentation overhead):** Paired comparison of full telemetry vs lean counters on the identical transactional path.
- **E4 (VFS write accounting):** Functional-equivalence controls plus VFS-level WAL byte accounting (`physical_nand_writes = NOT_OBSERVED`; flash WAF is never inferred from VFS calls).
- **E5 (Batch-size Pareto frontier):** Trade-off between `median_t_integral`, `p99` latency, and WAL frame growth across `batch ∈ {1, 16, 64, 256}`.
- **E6 (Open-loop paced latency):** Scheduled arrival timestamps (`ack - scheduled`) to avoid Coordinated Omission, with bounded backpressure rejection.
- **E7 (Reader/checkpoint interference):** Snapshot readers (`BEGIN DEFERRED + SELECT`) holding WAL frames during `TRUNCATE` checkpoints.

## Independent Verification & Memory Safety
- **Crash recovery & oracle:** Independent Python verifier checking full `-wal`/`-shm` snapshots, negative fault-mutation cases (`7/7` pass), positive cases (`14/14` pass), and the published aggregate I13 result (`467,711` edges checked, `0` violations). The underlying private trace is not published.
- **Sanitizers:** Native suite (`187/187` tests, `0` failures) and engine flows verified under ASan+UBSan (`halt_on_error`). LSan is unsupported on platform; TSan runtime fails on a minimal pure-`pthread` reproducer and is documented as unusable on the tested environment rather than claiming race-freedom.
