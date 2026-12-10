# Experimental Methodology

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
- **Crash recovery & oracle:** Independent Python verifier checking full `-wal`/`-shm` snapshots, negative fault-mutation cases (`7/7` pass), positive cases (`14/14` pass), and real-time precedence edges (`467,711` edges checked, `0` violations).
- **Sanitizers:** Native suite (`187/187` tests, `0` failures) and engine flows verified under ASan+UBSan (`halt_on_error`). LSan is unsupported on platform; TSan runtime fails on a minimal pure-`pthread` reproducer and is documented as unusable on the tested environment rather than claiming race-freedom.
