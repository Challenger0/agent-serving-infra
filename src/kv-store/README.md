> 🌐 **English** | [中文](README.zh-CN.md)

# kv-store — Tiered KV Storage Engine

**Status:** In Design (Phase 1) — charter only, no code yet.

## What it is
Treats the KV cache as a first-class, database-grade data object rather than ephemeral GPU scratch: versioned, prefix-shared, incrementally persisted, and tiered across HBM → CXL/host memory → NVMe. Implements RFC-001 Bet 1 (memory hierarchy) and Bet 4 (KV as data object).

## Goals
- Copy-on-write versioning: session steps produce versions; forks/tree-search share prefixes.
- Cross-session prefix dedup (system prompts, tool manuals, shared retrieved context).
- Policy-driven tiering & predictive prefetch on session re-activation.
- Incremental persistence (diffs only) and crash recovery from the KV log.
- Unified object model with vector/semantic memory behind the memory bus.

## Non-goals
- Being a general-purpose KV database (workload-specific: large immutable blobs + prefix structure).
- Kernel attention implementations (engines own that).

## Current state & next steps
Data format and tier policies tracked in RFC-003. Prototype in Phase 2. See [docs/roadmap.md](../../docs/roadmap.md).
