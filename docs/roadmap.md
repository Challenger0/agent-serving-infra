> 🌐 **English** | [中文](roadmap.zh-CN.md)

# Roadmap

Last updated: 2026-12-02

This roadmap tracks the phases defined in [RFC-001](architecture/RFC-001-agent-serving-architecture.md). Dates are intentionally soft at this stage; phase gates are defined by deliverables.

## Phase 1 — Architecture & RFCs (Current)

**Goal:** Reach consensus on the founding architecture and validate the core bets with lightweight simulations, before committing to production code.

Deliverables:
- [x] RFC-001: Agent Serving Architecture (founding document)
- [ ] RFC-002: Session & sub-task scheduling model (two-level scheduler semantics)
- [ ] RFC-003: KV object model — versioning, prefix sharing, persistence format
- [ ] RFC-004: Memory bus interface & memory type system
- [ ] RFC-005: Runtime abstraction step API (Transformer / Hybrid / SSM state semantics)
- [ ] Discrete-event simulation harness for scheduler × KV tiering policies
- [ ] Public agent workload trace set (anonymized session/step traces) for evaluation
- [ ] Falsification criteria agreed for each of the five architectural bets

Exit gate: RFC-002/003 accepted; simulation shows measurable advantage of session-aware scheduling + KV tiering over a stateless-engine baseline on real traces.

## Phase 2 — Core Component MVPs (Next)

**Goal:** Working, composable prototypes of the two highest-leverage components, integrated with at least one real inference engine.

Deliverables:
- [ ] **Session-aware scheduler MVP**
  - Session affinity + state-aware load balancing
  - Two-level dispatch (session budget × sub-task DAG)
  - Preemption/restore v1 (KV dump to warm tier, resume without full re-prefill)
- [ ] **Tiered KV storage MVP**
  - Versioned, prefix-shared KV objects (copy-on-write)
  - Policy-driven tiering: HBM → host/CXL memory → NVMe
  - Incremental persistence + crash recovery from KV log
- [ ] Engine integration prototype (vLLM plugin or equivalent executor adapter)
- [ ] Benchmark suite: per-step p50/p99 latency, tokens/s/watt proxy, session density
- [ ] Rust core + Python control-plane bindings; basic OpenTelemetry tracing

Exit gate: end-to-end agent benchmark (multi-session, long-context) showing ≥ target improvement in session throughput and step-latency tails vs engine-only baseline, reproducible by third parties.

## Phase 3 — Runtime Abstraction, Agent Mesh & Typed Memory (Future)

**Goal:** Generalize beyond attention-KV, scale across nodes/organizations, and open the memory model.

Deliverables:
- [ ] **Runtime abstraction layer GA** — stable step API & ABI; hybrid and SSM (Mamba-class) state backends; compiler-guided placement
- [ ] **Agent Mesh experiments** — cross-node/session addressing, state handoff & capability transfer between agents, federation prototypes
- [ ] **Memory type system** — working / episodic / semantic / procedural / perceptual buffers behind the memory bus; automatic distillation pipelines (episodic → semantic)
- [ ] Memory-energy budget scheduling (bytes-moved / joules-per-session as first-class currencies)
- [ ] Multi-tenancy & isolation RFC + reference implementation
- [ ] Production hardening: HA (checkpoint/restore as standard ops), topology-aware scheduling at cluster scale

Exit gate: v1.0 release with the five layers of RFC-001 implemented at production quality.

## How to influence this roadmap

Major changes go through the [RFC process](../CONTRIBUTING.md#the-rfc-process). Milestone priorities are discussed in quarterly community planning issues — see [GitHub discussions](https://github.com/<org>/agent-serving-infra/discussions).
