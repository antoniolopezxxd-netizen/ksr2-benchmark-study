# KSR2 — Native Transactional Systems & Performance Engineering

An empirical engineering study of concurrent transactional execution, crash recovery, SQLite WAL behavior, and performance optimization on ARM64 Linux/Android userspace.

This repository contains experimental methodology, aggregated benchmark results (`E1–E7`), architectural documentation, data-driven figures, and technical findings from KSR2 v1.0 and v1.1.

The complete C11/POSIX implementation, internal headers, verification harnesses, and raw per-block evidence remain in a private proprietary repository (`All Rights Reserved`). Controlled live technical walkthroughs may be arranged for qualified hiring teams and commercial engineering evaluations.

## Key Verified Results

| Metric | Verified Result | Exact Scope |
|---|---:|---|
| **Integral Throughput Gain** | **+56.3% (`1.563x`)** | `E1` paired `main/w8`, `batch=256`, `N=7` (`6/7` directional, IQR `1.366x–1.688x`) |
| **Measured Operations** | **3,259,000** | `228` verified experimental blocks (`+116k` canonical acceptance, `+54k` equivalence controls) |
| **Native Test Suite (ASan+UBSan)** | **187/187** | Native C11/POSIX unit/adversarial suite + async/sync engine runs, `0` failures |
| **Real-Time Precedence Check** | **467,711 edges** | Independent `I13` suffix-minimum trace verification, `0` violations |
| **Known Regressions Disclosed** | **`durability` (`batch=1`)** | Documented transparently in `E2` and `LIMITATIONS.md` |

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
