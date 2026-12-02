> 🌐 **English** | [中文](glossary.zh-CN.md)

# Glossary

Shared vocabulary for `agent-serving-infra`. Terms marked *(RFC-001)* are load-bearing in the founding architecture document.

## Agent Serving
The discipline and infrastructure of running AI agent workloads in production: long-lived, stateful, multi-step sessions whose requests interleave model calls, tool execution, and waits — as distinct from stateless single-completion LLM serving. *(RFC-001)*

## Session
One agent's stateful execution over time: the sequence (and possibly DAG) of steps sharing context, KV/state, and identity. The primary unit of scheduling and state ownership.

## Sub-task
A unit of work spawned within a session — e.g., parallel tool calls, fan-out reflection branches, or a delegated sub-agent. Sub-tasks are dispatched elastically inside the session's resource budget; together with sessions they form the two-level concurrency model.

## KV Cache
The key/value tensors produced during attention prefill, reused across decode steps to avoid recomputing past-token representations. Grows linearly (per-layer KV) or with sequence length; in long-context agent workloads typically exceeds model weights in size.

## State (generalized)
The resumable internal memory of a model after processing a prefix. For Transformers this is KV cache; for SSMs (e.g., Mamba-class) it is recurrent hidden state; for hybrid models, both. The runtime abstraction treats state generically. *(RFC-001 Bet 5)*

## PD Separation (Prefill/Decode Disaggregation)
Splitting prefill (compute-bound prompt processing) and decode (memory-bandwidth-bound token generation) onto different pools of hardware, so each runs at its efficiency optimum and interference is eliminated. In agent serving, PD separation is coupled with KV transfer between the pools.

## Session-Aware Scheduling
Scheduling that treats sessions (not requests) as first-class objects: placement respects where a session's state lives (affinity), admission accounts for predicted state footprint, load balancing is state-warmth-aware, and preemption/restore are designed primitives. *(RFC-001 Bet 2)*

## Two-Level Dispatch
Scheduler operation at both the session level (placement, budgeting, preemption) and the sub-task level (DAG-aware elastic dispatch within a session).

## Preemption / Restore
Pausing a session by persisting its minimal state (incremental KV diffs, SSM state snapshots) to a lower tier, and resuming later without full re-computation of the context. Analogous to process swap-out/swap-in, or VM snapshot/restore.

## Memory Tiering
Organizing state storage across a hierarchy by latency/bandwidth/cost: HBM (hot working set) → host/CXL.mem (warm KV) → NVMe (cold sessions) → remote/object store (archival), with policy-driven promotion/demotion and predictive prefetch. *(RFC-001 Bet 1)*

## CXL (Compute Express Link)
An open interconnect standard for cache-coherent / memory-semantic connections between CPUs, accelerators, and memory devices. `CXL.mem` enables pooled, expandable host-adjacent memory that the KV tier design treats as a warm tier.

## RDMA over (CXL/memory) Fabrics
Remote direct memory access techniques letting a node read a remote memory-pool page without involving the remote CPU, used to make remote KV reads approach local latency.

## Agent Serving Middleware
The layer proposed by this project, sitting between agent orchestration frameworks and inference engines: scheduler, memory bus, KV storage, and runtime abstraction. *(RFC-001)*

## Runtime Abstraction
A model-architecture-agnostic interface — `advance(state, inputs) → (outputs, state')` — behind which Transformer, hybrid, and SSM engines implement a uniform step/state API, so scheduler and apps never special-case architectures. *(RFC-001 Bet 5)*

## KV as First-Class Data Object
Treating KV cache like a database object rather than scratch memory: versioned, content-addressed prefixes with copy-on-write sharing, incremental persistence, GC, and recovery from a KV log. *(RFC-001 Bet 4)*

## Prefix Sharing
Deduplication of common KV prefixes across sessions/steps (system prompts, tool manuals, shared retrieved documents, tree-search branches) via copy-on-write references.

## Memory Bus
The unified read/write plane across all memory types and tiers — routes typed memory accesses (working, episodic, semantic, procedural, perceptual) to the right substrate (KV, vectors, logs) at the right tier.

## Memory Types (five-buffer model)
Deconstruction of "the context window" into typed buffers with different lifecycles *(RFC-001 trends §2)*:
- **Working memory** — active scratchpad; tiny; always HBM-resident.
- **Episodic memory** — append-only log of events/observations; verifiable history.
- **Semantic memory** — distilled facts, typically vector-indexed; retrieved, not re-read.
- **Procedural memory** — reusable skills/prompts/code/policies; cached program state.
- **Perceptual buffers** — recent raw multimodal streams; short TTL; aggressive tiering.

## Agent Mesh
The multi-agent analog of a service mesh: session-level addressing, identity/capability handoff, state passing or shared-state references, and interconnect policies across agents, nodes, and organizations. *(RFC-001 trends §3)*

## Step (Latency)
One model invocation within a session (prefill of new tokens + N decode tokens until the next tool call/stop). Per-step latency distributions compound across a trajectory; the scheduler optimizes per-step p99, not just aggregate throughput.

## HBM (High Bandwidth Memory)
Stacked GPU-attached DRAM (HBM3e, HBM4) — today the scarce resource for long-context serving; the top tier in the KV hierarchy.

## Vector Memory / Vector Store
Embedding-based approximate-search storage used for semantic memory; in this architecture it sits behind the memory bus alongside KV, rather than as a disconnected subsystem.

## Continuous Batching
Engine technique that admits/evicts sequences into a running batch at iteration granularity. Necessary but insufficient for agent serving, which adds session and sub-task structure above it.

## SLO (per-step)
Service-level objective on step latency; the contract between orchestration layer and serving middleware.
