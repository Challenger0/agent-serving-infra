> 🌐 **English** | [中文](RFC-001-agent-serving-architecture.zh-CN.md)

# RFC-001: Agent Serving Architecture

| Field | Value |
|---|---|
| RFC | 001 |
| Title | Agent Serving Infrastructure: Memory and Execution Foundations for Stateful Inference |
| Status | Active |
| Type | Architecture |
| Created | 2026-12-02 |
| Authors | agent-serving-infra maintainers |
| Discussion | TBD (GitHub issue link to be added) |

## Summary

This RFC proposes the founding architecture for `agent-serving-infra`: an open-source serving layer between AI agent frameworks and inference engines, purpose-built for the workload characteristics of agentic workloads — long-lived, stateful sessions with 100K–1M+ token contexts, heterogeneous micro-batches, and per-step latency budgets. It states the core contradiction with today's serving stacks, makes five explicit architectural bets, outlines expected future trends, and sketches the target architecture.

## Motivation: The Core Contradiction

Current AI servers (and the stacks running on them — vLLM, SGLang, TensorRT-LLM, and similar) are co-designed around a single profile: **large homogeneous batches, short-to-medium contexts, stateless requests, aggregate throughput as the optimization target.** Agent workloads invert almost every one of these assumptions:

1. **Context length inverts the memory bottleneck.** 100K–1M+ token contexts are routine in agent trajectories (tool outputs, retrieved documents, multi-turn history, ReAct loops). At these sizes the KV cache dwarfs model weights; HBM capacity, not FLOPS, is the absolute constraint. Decode is already memory-bandwidth-bound; long contexts make it worse superlinearly for attention and add state pressure for hybrid/SSM models.

2. **Sessions are long-lived and stateful with multi-step dependencies.** An agent turn depends on the KV/state of all prior turns. You cannot simply re-route a request to another node without either recomputing (expensive prefill) or migrating state (expensive transfer). Naive horizontal scaling breaks; load balancing must become state-aware.

3. **Batches are heterogeneous.** Concurrent sessions sit at different phases (prefill vs decode vs tool-wait vs thinking), with wildly different context lengths and per-token budgets. Padding to the longest sequence wastes the majority of compute; batch assembly across sessions becomes a scheduling problem in itself.

4. **Latency compounds per step.** A single user-perceived "agent task" may span 10–200 model calls. A 200 ms p99 step tail becomes a 20–40 s task tail. Per-step latency (and its variance) matters more than aggregate tokens/s; memory **bandwidth** beats FLOPS as the resource to protect.

5. **The unit of concurrency is two-level.** Concurrency is not "requests" but *sessions* containing *sub-tasks* (parallel tool calls, fan-out reflection, sub-agents). Scheduling must operate at both levels: sessions need placement and affinity; sub-tasks need elastic dispatch within a session's budget.

6. **KV is hotter and larger than weights — the storage hierarchy is upside-down.** Today weights live in HBM and KV is treated as ephemeral scratch. In agent serving, KV (plus derived memory) is the largest, hottest, most valuable data object, while weights are relatively static. The memory/storage hierarchy must be redesigned around KV.

These six observations imply that bolting a "session router" onto a throughput-oriented engine is insufficient. We need a **serving middleware layer** with its own scheduler, storage engine, and runtime abstraction.

## Design Goals

- **G1 — Session fidelity:** preserve and exploit session state (KV, SSM hidden state, memory) as a first-class, addressable, versioned object.
- **G2 — Two-level scheduling:** co-schedule sessions (placement/affinity/preemption) and sub-tasks (elastic dispatch) under explicit per-step latency SLOs.
- **G3 — Memory hierarchy awareness:** make HBM / CXL / NVMe / remote tiers a single addressable KV plane with cost-aware placement and eviction.
- **G4 — Model-architecture neutrality:** one runtime abstraction for Transformer, Hybrid (attention+SSM/mamba-style), and pure SSM models; state semantics defined without assuming attention-KV.
- **G5 — Composability:** integrate with, not fork, the engine ecosystem (vLLM/SGLang/etc. as pluggable executors).

## Non-Goals

- Replacing agent frameworks (orchestration stays above this layer).
- Building a new kernel-level inference engine in Phase 1–2 (engines are plugged in).
- Model training/serving of weights distribution (out of scope).
- Multi-tenant security/isolation design (deferred to a dedicated RFC).

## Architectural Bets

Five load-bearing bets. Each states a claim, its consequences, and what would falsify it.

### Bet 1 — Memory hierarchy restructuring: from "HBM is king" to "hierarchical-memory-aware"

**Claim:** The winning serving machines for agent workloads will be memory-hierarchy machines: HBM3e/HBM4 for the hot working set, CXL.expanded memory for warm KV, a dedicated KV storage tier (NVMe/composable flash) for cold sessions, and a semantic "memory plane" above raw KV.

**Consequences:**
- KV placement becomes an explicit policy problem (what lives where, when to demote/promote).
- Predictive prefetch of session state on likely re-activation (tool return, scheduled wake, user reply).
- Capacity planning shifts from "GPU count" to "bytes-per-active-session × concurrency by tier."

**Falsified by:** KV compression/quantization and linear-context architectures reducing state below HBM capacity at production context lengths, making tiers unnecessary.

### Bet 2 — Session-aware scheduling replaces request-level scheduling

**Claim:** The scheduler must know sessions: their state footprint, phase, step budget, and dependency graph. Request-level, stateless scheduling (even excellent continuous batching) leaves the dominant Agent inefficiencies on the table.

**Consequences:**
- **Session affinity:** routes stick to where state lives; migrations are explicit, cost-accounted decisions.
- **Sub-task elasticity:** within a session, parallel branches (tool fan-out, debate/ensemble, sub-agents) are dispatched as a DAG against the session's reservation.
- **Preemption & restore primitives:** pausing a session must dump minimal state (incremental KV diffs, SSM state snapshots) and resuming must reconstruct without full re-prefill. Preemption is a designed operation, not an OOM accident.
- Admission control operates on *predicted session footprints*, not request token counts.

**Falsified by:** prefix-caching + cheap re-prefill becoming so fast that statelessness is cheaper than affinity bookkeeping at production scale.

### Bet 3 — Hierarchical interconnect topology

**Claim:** A flat "everything-to-everything" fabric is the wrong target. Agent serving wants **layered connectivity**: ultra-high bandwidth within a node (NVLink-class) for tensor-parallel steps; *on-demand*, sparse bandwidth across nodes for state migration and PD (prefill/decode) disaggregation; and RDMA over CXL/memory-pool fabrics so remote KV reads approach local latency.

**Consequences:**
- Scheduler is topology-aware: migration and replication costs are computed per path.
- State placement co-designed with the fabric: shared KV pools become a first-class "attach/detach" operation.
- Traffic engineered by class: steady decode traffic local; bursty migration traffic on the on-demand plane.

**Falsified by:** cheap scale-up domains large enough (or state small enough) that all session traffic fits in one node; inter-node state movement becomes irrelevant.

### Bet 4 — KV cache as a first-class data object

**Claim:** KV deserves the treatment a database gives to stored data: versioning, copy-on-write sharing, incremental persistence, garbage collection, and a query plane that unifies it with vector/semantic memory.

**Consequences:**
- **Versioned KV:** every session step produces a new version; forks (parallel branches, "what-if" rollbacks, tree search over reasoning paths) share prefixes copy-on-write.
- **Shared prefixes across sessions** (system prompts, few-shot tool manuals, retrieved docs) deduplicated ref-counted, like a content-addressed store.
- **Incremental persistence:** only diffs written on demotion/preemption; crash recovery = replay of the KV log, not recompute.
- **KV ↔ vector unification:** semantic memory (embeddings/vector index) and exact memory (KV) live behind one memory-bus interface with tiered, typed access, rather than two disconnected subsystems.

**Falsified by:** workload analyses showing cross-session prefix sharing and rollback utilization stay near zero in practice.

### Bet 5 — Programmability: model-agnostic runtime abstraction, drawn open-source boundary

**Claim:** Above the engine, a thin **runtime abstraction layer** exposes a uniform step API — `advance(state, inputs) → (outputs, state')` — whose "state" maps to KV for Transformers, hidden/recurrent state for SSMs, and both for hybrids. The competitive moat shifts to the **compiler + runtime** layer (how you schedule and place state on the hierarchy), not to forking kernels. The open-source boundary: scheduler, KV store, memory bus, runtime API are open; hardware-specific kernels and tuned executors interoperate via the abstraction.

**Consequences:**
- Agent frameworks write against session/state semantics, not model internals.
- New architectures (hybrid, SSM, MoE variants) integrate by implementing the state interface, not by changing the scheduler.
- A stable ABI/versioning policy is required (to be specified in a later RFC).

**Falsified by:** architecture-specific optimizations mattering so much that a common abstraction taxes the last 30% that vendors compete on; de facto standard becomes a single engine's API instead.

## Target Architecture Sketch

```
                    ┌────────────────────────────────────┐
                    │     Agent Orchestration Layer      │
                    │  session graphs · tools · sub-agents│
                    └───────────────┬────────────────────┘
                                    │ Session/Task API (state hints, SLO)
        ┌───────────────────────────▼────────────────────────────┐
        │             Agent Serving Middleware                    │
        │                                                        │
        │  ┌──────────────────┐   ┌───────────────────────────┐  │
        │  │ Session-Aware    │   │ Runtime Abstraction       │  │
        │  │ Scheduler        │◄──┤ (step API: state-agnostic │  │
        │  │ · affinity/LB    │   │  Transformer/Hybrid/SSM)  │  │
        │  │ · two-level disp.│   └────────────┬──────────────┘  │
        │  │ · preempt/restore│                │                 │
        │  └────────┬─────────┘                │                 │
        │           │ placement/policy   ┌─────▼──────────┐      │
        │           └───────────────────►│  Memory Bus    │      │
        │                                │ (typed, tiered │      │
        │                                │  read/write    │      │
        │                                │  plane)        │      │
        │                                └─────┬────┬─────┘      │
        └──────────────────────────────────────┼────┼────────────┘
                    ┌──────────────────────────┘    └───────────┐
                    ▼                                           ▼
      ┌─────────────────────────┐                ┌──────────────────────────┐
      │ Inference Engine(s)     │                │ KV Storage Engine        │
      │ vLLM · TRT-LLM · SGLang │                │ versioned · prefix-shared │
      │ PD-disaggregated        │◄──────────────►│ incremental persist      │
      └───────────┬─────────────┘   state ops    │ + Vector Memory          │
                  │                              │ (semantic/episodic)      │
                  │                              └───────────┬──────────────┘
                  ▼                                          ▼
      ┌──────────────────────────────────────────────────────────────────┐
      │                     Hardware Abstraction Layer                    │
      │   HBM3e/HBM4 │ CXL.mem pool │ NVLink/RDMA │ NVMe │ NPU/ASIC/GPGPU  │
      │   (topology-aware: intra-node BW ≫ inter-node on-demand)          │
      └──────────────────────────────────────────────────────────────────┘
```

Component responsibilities:

| Component | Charter | Module |
|---|---|---|
| Session-Aware Scheduler | Placement, admission, two-level dispatch, preempt/restore, state-aware LB | `src/scheduler` |
| KV Storage Engine | Versioned/prefix-shared KV objects, tiering policy, incremental persistence | `src/kv-store` |
| Memory Bus | Unified typed access across memory kinds and tiers; prefetch/demotion pipeline | `src/memory-bus` |
| Runtime Abstraction | Model-agnostic step API and state interface | `src/runtime-abstraction` |

## Future Trends (design pressures to monitor)

These are not commitments; they shape how we keep the design extensible.

1. **Thermodynamics of agent inference.** At scale, the energy cost of *remembering* (moving and refreshing KV/state) may dominate the cost of *computing*. Expect "memory energy budgets" per session as a scheduling currency, cooling/power-aware placement, and economics that price tokens by where their state lives. Design hook: scheduler cost model must treat bytes-moved as a first-class term alongside FLOPS.

2. **Deconstruction of "context" into typed memory.** The monolithic context window splits into five buffers with different lifecycles and APIs:
   - **Working memory** — the active prompt/scratchpad (tiny, always in HBM);
   - **Episodic memory** — verifiable event/log history (append-only, cheaply storable);
   - **Semantic memory** — distilled facts, vector-indexed (retrieve, don't re-read);
   - **Procedural memory** — skills, prompts, code, policies (cached program state);
   - **Perceptual buffers** — raw recent multimodal streams (short TTL, aggressive tiering).
   Design hook: the memory bus must be *typed*; KV is just the substrate for working+perceptual tiers.

3. **Agent-to-agent infrastructure (Agent Mesh).** Multi-agent systems need a service mesh analog: session-level addressing, capability/identity handoffs, state passing (or shared-state references) between agents, and cross-tenant interconnect policies. Design hook: keep session IDs/versions as network-addressable handles; do not bake in single-cluster assumptions.

4. **Serving nodes become stateful infrastructure.** Checkpoint/restore of inference sessions becomes a standard operation (like VM snapshots); load balancing becomes state-aware (place where the session is warm; replicate where failover demands). Design hook: preemption/restore primitives in the scheduler must be designed *before* HA features.

5. **Compiler/runtime as the moat.** Kernel-level optimization commoditizes; the differentiator becomes whole-system scheduling of compute *and* state across the memory hierarchy. Design hook: invest in the abstraction/ABI and observability plane early.

6. **Small specialized models as infrastructure.** Long-horizon agents lean on a fleet: tiny models for routing/summarization/guardrails/memory-distillation, big models only where needed. Design hook: heterogeneous model placement and sub-task dispatch across model sizes is a scheduler feature, not an application hack.

## Alternatives Considered

1. **Extend existing engines (vLLM-style) with session routing.** Rejected as primary path: routing alone cannot express versioned KV, two-level scheduling, or tier placement; engine internals assume per-request state lifetimes. Kept as integration surface (G5).
2. **Serverless/stateless recompute (always re-prefill).** Rejected at 100K+ contexts: recompute cost per step exceeds migration/placement bookkeeping beyond a modest concurrency threshold. Retained as a fallback path when KV is lost.
3. **Proprietary vertical stacks per vendor.** Rejected as a community strategy: the abstraction boundary (Bet 5) is where open source creates the most interop value; vertical integration is a market reality we design around, not against.

## Drawbacks & Risks

- **Complexity tax:** a middleware layer adds failure modes and debugging surface; mitigated by engine-pluggability and end-to-end traces.
- **Premature bets on hardware trajectories** (CXL adoption pace, HBM4 timing); mitigated by treating Bet 1/3 assumptions as tunable policies, not code paths.
- **Abstraction leakage:** hybrid/SSM state semantics may not fit the step API cleanly; needs a spike in Phase 2.
- **Ecosystem churn:** if one engine's API becomes the de facto standard, our abstraction may be redundant; revisit at Phase 2 gate.

## Phasing (summary — see docs/roadmap.md)

- **Phase 1:** this RFC + companion RFCs, simulation harness, workload trace collection.
- **Phase 2:** MVP scheduler + KV store prototypes against real engines; falsification metrics.
- **Phase 3:** runtime abstraction, agent mesh experiments, typed memory system.

## Unresolved Questions

- [ ] What is the minimal stable state interface for SSM/hybrid models? (RFC-00X)
- [ ] Preemption granularity: per-layer, per-block, or per-diff? Restore SLO targets?
- [ ] Cross-session prefix dedup: content-addressed globally or per-node?
- [ ] Cost model calibration: how to price bytes-moved vs FLOPS vs tokens?
- [ ] Multi-tenancy & isolation: where in the stack?

## Reference

- Roadmap: [`docs/roadmap.md`](../roadmap.md)
- Glossary: [`docs/glossary.md`](../glossary.md)
- Module charters: [`src/*/README.md`](../src/)
