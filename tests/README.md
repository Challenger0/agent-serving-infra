> 🌐 **English** | [中文](README.zh-CN.md)

# tests

**Status:** Placeholder — no code to test yet (Phase 1: documentation & RFCs).

When implementation lands (Phase 2), this directory will hold:

- `unit/` — fast per-module tests (Rust `cargo test`, Python `pytest`).
- `integration/` — scheduler × kv-store engine-level tests against a mock executor.
- `traces/` — anonymized agent session traces used as replayable golden workloads.
- `bench/` — benchmark harnesses and regression thresholds (per-step p50/p99, session density).

Testing principles (from RFC-001 phase plan):
1. Scheduler invariants verified with property-based tests (no state loss on preempt/restore; budget conservation).
2. Every performance claim ships with a reproducible trace-replay benchmark.
3. Falsification metrics for architectural bets remain runnable in CI as guardrails.

Contributions of realistic (anonymized) workload traces are welcome now — open an issue.
