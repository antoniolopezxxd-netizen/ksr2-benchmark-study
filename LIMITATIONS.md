# KSR2 v1.1 Limitations and Open Risks

This document lists what is *not* proven by this release. `NOT_VERIFIED` is a
first-class result, not a defect to hide.

## Measurement environment

1. **Android thermal admission is a hard gate.** Admission requires
   `thermal_status == 0`, `headroom_10s < 0.9`, battery ≤ 40.0 °C, battery
   ≥ 20 % or charging, `MemAvailable ≥ 1500 MiB` and ≥ 2 GiB of storage. Under
   sustained load the platform raises `thermal_status` to 1; blocks denied at
   admission are discarded whole and re-executed later after cooling. The
   campaign therefore runs at a duty cycle, not continuously. This is the
   intended fail-closed behaviour, but it means absolute run times are not
   comparable to an unthrottled desktop.
2. **Thermal telemetry source.** Admission uses
   `<external-thermal-probe>` (NDK `AThermal` via
   `dlopen`, plus sysfs) and `termux-battery-status`. sysfs thermal zones are
   not readable from Termux on this device, so no independent zone-level
   cross-check is available. The probe emits no timestamp; freshness is
   established from the harness receipt time immediately after the call.
3. **Monitor logs.** Campaign monitor samples are written per campaign process;
   the historical `results/environment/monitor.jsonl` is a mission-level log
   spanning pre-charge and charging phases and includes a 40.1 °C episode at
   19:48Z that is not attributable to a single campaign. Per-campaign maxima are
   recorded in each campaign summary.
4. **Phone-scale variance.** CPU frequency, scheduler placement and Android
   background activity vary between blocks. Paired randomization, identical
   external supervisor boundaries and exact sign-permutation inference mitigate
   but do not eliminate this. Absolute throughput is device-specific.

## Sanitizers

5. **TSan.** A minimal pure-pthread reproducer compiled with
   `-fsanitize=thread` aborts inside the runtime
   (`tsan_rtl.cpp:1062`, `ignore_reads_and_writes`). The classification is
   exactly `TSAN_RUNTIME_UNUSABLE_ON_TESTED_ENVIRONMENT`. This is *not* a claim
   that Bionic is universally incompatible with TSan, nor that the code is free
   of races. The binary and logs are in `results/sanitizers/`.
6. **LeakSanitizer.** ASan reports that leak detection is not supported on this
   platform. Descriptor-count tests and ASan coverage are used instead. A leak
   outside the exercised paths would not be detected.
7. **Sanitizer coverage.** ASan+UBSan cover the unit suite (187 tests; reconciled with unit suite TAP output), the
   async pipeline, the sync multi-connection path, export and recovery. They do
   not cover every possible interleaving or every error path.

## Transactional scope

8. **Physical power loss and reboot.** Interruptions are external `SIGKILL` of
   product-owned processes. No battery pull, kernel panic or forced reboot is
   performed. Crash recovery is `NOT_VERIFIED` for physical power loss.
9. **Same-UID isolation.** The baseline and workspace live under the same Unix
   UID. SHA-256 before/after proves equality of the verified file contents, not
   immunity to intermediate writes by another same-UID process.
10. **Single node.** Authority is a single SQLite database. Cross-host or
   multi-device coordination is not implemented.
11. **Bounded ambiguity.** A `COMMIT` error is reconciled by operation identity.
    SQLite documents that a failed `COMMIT` (other than `SQLITE_BUSY`) rolls
    back, so a true ambiguity should not occur; the engine still detects it
    defensively. A partial identity set is reported as corruption, never as
    success.
12. **Busy budget.** The budget bounds handler-managed waiting. A kernel-blocked
    I/O call is outside the handler's control. In addition, `ksr2_commit_tx`
    retries `COMMIT` up to 10 times with a 2 ms sleep (a fixed 20 ms bound)
    before rolling back; that fixed bound is independent of the configured
    budget.
13. **WAL stop threshold.** `--max-wal-bytes` is an admission-stop threshold
    observed after `COMMIT`; it is not a pre-commit physical ceiling. A workload
    that legitimately needs a larger WAL must configure a larger threshold
    (durability runs in this release use 256 MiB).
14. **VFS statistics.** The shim observes SQLite `xWrite`/`xSync` calls. It does
    not observe F2FS or NAND behaviour; physical write amplification is
    `NOT_OBSERVED`. The shim wraps only the target database files; foreign files
    are left untouched. Functional equivalence is checked on the semantic state,
    not on byte-identical file images.
15. **I13 scope.** I13 is empirical validation over an observed trace. It is not
    formal verification, and its resolution is limited by the monotonic clock and
    scheduler. Precedence edges require non-overlapping real-time intervals; a
    run with zero edges is rejected as vacuous.

## Statistical scope

16. **Primary hypothesis only.** The single confirmatory hypothesis is
    `T_integral` at `main/w8` for `v1.1-C` vs `v1.0-reexec` with N=7 paired
    blocks. Everything else (all other worker counts, ablations, profiles,
    Pareto, open-loop, VFS) is secondary/exploratory and is reported without
    confirmatory p-values. Mann-Whitney U is not used on paired data, and
    bootstrap intervals are not presented as asymptotic on N ≤ 10.
17. **Combined effects.** Each ablation step changes more than one factor
    (`v1.1-A` = busy handler + no autocheckpoint + `vmhwm`; `v1.1-C` = FIFO
    writer + `_Alignas(64)` + zero-alloc). No individual causal attribution is
    claimed for a single factor inside a step.
18. **Zero differences.** Paired log differences that are exactly zero are
    reported and excluded from the sign permutation; `p_min = 2/2^n` uses the
    non-zero count `n`.

## Engineering

19. **C11/POSIX only.** No Rust, no lock-free structures beyond the documented
    SPSC rings, no external services.
20. **Rediscovery.** Historical audits (`ksr2-3-fix1`, `rustcore-r1`) are not
    repeated; their conclusions are referenced, not re-derived.
21. **Documents.** The documentation is self-contained and does not depend on
    external harness contracts to be understood.
22. **Independent adversarial review.** Completion of the final independent
    adversarial source-code review was not established by this public
    repository. Independent deterministic verification mechanisms are distinct
    from independent human or third-party experimental replication.
