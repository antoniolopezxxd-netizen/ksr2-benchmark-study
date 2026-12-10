# KSR2 — Transactional Systems and Performance Engineering Study

**Public engineering evidence study — ARM64 Linux/Android userspace**

KSR2 examines the engineering of concurrent transactional execution, SQLite WAL behavior, crash recovery, and performance trade-offs in a native C11/POSIX system. The repository connects systems architecture and execution contracts to aggregated benchmark evidence, independent deterministic verification mechanisms, and explicit limitations.

**José Antonio López Reyes directed the systems architecture, execution contracts, experimental methodology, technical diagnosis, and interpretation of results, while guiding and reviewing AI-assisted implementation.**

This is a public evidence study, not an open-source software release. The complete C11/POSIX implementation, internal headers, verification harnesses, and raw per-block evidence remain proprietary (`All Rights Reserved`). Historical commands and private artifacts referenced in the reports describe the frozen methodology, but are not public reproduction instructions.

## Engineering Summary

| Area | Principal Evidence | Exact Scope |
|---|---|---|
| **Architecture** | One SQLite WAL writer, bounded FIFO rings, authority fencing, and per-operation acknowledgement reconciliation | `v1.1-C` main batch path |
| **Confirmatory throughput** | **+56.3% (`1.563x`)** median integral throughput | `E1`, paired `main/w8`, `batch=256`, `N=7`; `6/7` directional, IQR `1.366x–1.688x`, exact sign-permutation p `0.03125` |
| **Experimental accounting** | **3,259,000** measured operations across **228** reported experimental blocks | `+116k` canonical acceptance operations and `+54k` equivalence-control operations; controls are not measured replicas |
| **Native verification** | **187/187** tests under ASan+UBSan, `0` failures | Unit/adversarial suite plus async/sync engine runs, export, and recovery |
| **Trace precedence** | **467,711** real-time precedence relationships checked, `0` violations | Published aggregate I13 result; underlying trace evidence remains private |
| **Failure and trade-offs** | **7/7** published SIGKILL recovery scenarios passed | External process interruption only; **batch=1** has disclosed performance regressions under the tested durability configuration |

The measured 56.3% gain is specific to the confirmatory E1 workload and device. It is not a universal performance claim. I13 is empirical trace validation, not formal verification. Completion of the final independent adversarial source-code review was not established.

## Reliability Boundaries

- SIGKILL recovery is not electrical power-loss durability or reboot verification.
- TSan is documented as unusable in the tested environment; the repository makes no race-freedom claim.
- The VFS diagnostic measures SQLite `xWrite`/`xSync` accounting, not physical NAND or F2FS writes.
- ASan/UBSan cover the exercised suite and engine paths, with platform limitations described in `LIMITATIONS.md`.
- Independent deterministic verification mechanisms are distinct from independent human or third-party experimental replication.

## Visual Summary

### Conceptual Architecture
![KSR2 Architecture](figures/architecture.svg)

### Paired Throughput & Regressions (`E1` & `E2`)
![Throughput Comparison](figures/throughput-comparison.svg)

### Batch Size vs Latency Pareto (`E5`)
![Latency Pareto](figures/latency-pareto.svg)

### VFS Write Accounting (`E4`)
![Write Amplification](figures/write-amplification.svg)

### Open-Loop Paced Latency (`E6`)
![Open-Loop Latency](figures/open-loop-latency.svg)

## Repository Map
- `ARCHITECTURE.md` — System design, authority/fencing model, and transactional execution path.
- `METHODOLOGY.md` — Paired experimental design, thermal admission, and sanitizer/oracle boundaries.
- `TECHNICAL_REPORT.md` — End-to-end engineering findings and verification details.
- `OPTIMIZATION_REPORT.md` — Bottleneck isolation and v1.0 → v1.1 redesign trade-offs.
- `LIMITATIONS.md` — Explicit regressions, platform constraints (LSan/TSan/sysfs), and threat boundaries.
- `results/E1-summary.json` … `results/E7-summary.json` — Sanitized aggregated experiment artifacts.
- `provenance/RELEASE_PROVENANCE.md` & `SHA256SUMS` — Release provenance and file integrity manifest.

Copyright © 2026 José Antonio López Reyes. All Rights Reserved.
