> 🌐 **English** | [中文](README.zh-CN.md)

# agent-serving-infra

> Open-source infrastructure for AI Agent serving — session-aware scheduling, tiered KV storage, and model-agnostic runtime abstraction.

## Status

**Phase 1 — Architecture design & RFCs.** No production code yet. The `src/` tree contains module charters only. Contributions in the form of RFCs, design critiques, and prototype patches are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Why a dedicated Agent serving layer?

Today's AI serving stacks (vLLM, SGLang, TensorRT-LLM, TGI) are optimized for a workload profile that Agent scenarios invert on nearly every axis:

| Dimension | Traditional LLM Serving | Agent Serving |
|---|---|---|
| Context length | Short-to-medium (2K–32K) | 100K–1M+ tokens is routine |
| Statefulness | Mostly stateless requests | Long-lived, stateful sessions with multi-step dependencies |
| Scaling model | Horizontal, request-level | Sessions pin to state; naive LB breaks |
| Batch shape | Homogeneous, large batches | Heterogeneous; padding waste dominates |
| Latency target | Aggregate throughput | Per-step latency compounds across a trajectory |
| Bottleneck resource | FLOPS | **Memory bandwidth & capacity (HBM)** |
| Unit of concurrency | Request | Session **and** sub-task (two-level) |
| KV cache | Ephemeral, per-request | Hotter and larger than model weights; needs a storage hierarchy |

The result: current "AI servers" spend most of their budget on throughput for short stateless batches, while Agent workloads starve on capacity, bandwidth, and scheduling fidelity. `agent-serving-infra` proposes a purpose-built middleware layer between agent frameworks and inference engines.

## Architecture overview

Five layers, top to bottom:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Agent Orchestration Layer                        │
│   (LangGraph / AutoGen / CrewAI / custom agent frameworks)          │
│         session graphs, tool calls, multi-agent workflows           │
└──────────────────────────────┬──────────────────────────────────────┘
                               │ session/task API, state hints
┌──────────────────────────────▼──────────────────────────────────────┐
│                  Agent Serving Middleware  ← this project           │
│  ┌───────────────────┐  ┌───────────────┐  ┌────────────────────┐  │
│  │ Session-Aware     │  │ Memory Bus    │  │ Runtime            │  │
│  │ Scheduler         │  │ (tiered read/ │  │ Abstraction        │  │
│  │ (affinity, two-   │  │  write path)  │  │ (model-agnostic    │  │
│  │  level dispatch)  │  │               │  │  op/graph layer)   │  │
│  └───────────────────┘  └───────────────┘  └────────────────────┘  │
└──────┬───────────────────────┬──────────────────────┬───────────────┘
       │                       │                      │
┌──────▼───────┐   ┌───────────▼─────────┐   ┌───────▼──────────────┐
│ Inference    │   │ KV Storage Engine   │   │ Vector Memory        │
│ Engine(s)    │   │ (versioned, prefix  │   │ (semantic/episodic   │
│ vLLM/TRT-LLM │   │  sharing, tiered    │   │  retrieval, hybrid   │
│ /exokernel…  │   │  HBM→CXL→NVMe)      │   │  search)             │
└──────┬───────┘   └───────────┬─────────┘   └───────┬──────────────┘
       │                       │                      │
┌──────▼───────────────────────▼──────────────────────▼───────────────┐
│                      Hardware Abstraction Layer                     │
│   HBM3e/4 │ CXL.mem │ RDMA/NVLink │ NVMe │ (GPGPU / ASIC / NPU)     │
└─────────────────────────────────────────────────────────────────────┘
```

Full rationale and the five core architectural bets are in [RFC-001](docs/architecture/RFC-001-agent-serving-architecture.md).

## Core components

| Module | Description | Status |
|---|---|---|
| [`src/scheduler`](src/scheduler/README.md) | Session-aware, two-level (session × sub-task) scheduler with affinity, preemption and restore primitives | In Design |
| [`src/kv-store`](src/kv-store/README.md) | KV cache as a first-class data object: versioned, shared-prefix, incrementally persisted, tiered HBM→CXL→NVMe | In Design |
| [`src/memory-bus`](src/memory-bus/README.md) | Unified read/write plane across memory types (working / episodic / semantic / procedural / perceptual) | Placeholder |
| [`src/runtime-abstraction`](src/runtime-abstraction/README.md) | Model-architecture-agnostic runtime layer (Transformer / Hybrid / SSM behind one interface) | Placeholder |

## Quick start

Nothing to install yet. To engage with the project today:

```bash
git clone https://github.com/<org>/agent-serving-infra.git
cd agent-serving-infra

# Read the core architecture RFC
open docs/architecture/RFC-001-agent-serving-architecture.md   # or your editor

# See where the project is headed
cat docs/roadmap.md

# Look at module charters
cat src/*/README.md
```

Prototypes will land in Phase 2; the first entry point will be a scheduler + KV-store simulation harness.

## Tech stack plan

- **Core data plane**: Rust (scheduler, KV store, memory bus) — latency-critical, no GC pauses.
- **Runtime abstraction & bindings**: Python first-class (PyPI), C ABI for everything else.
- **Engine integrations**: vLLM / SGLang plugins; PD-disaggregation-friendly interfaces.
- **Storage**: RocksDB-style local persistence; CXL.mem and NVMe tiering behind a common object model.
- **Observability**: OpenTelemetry traces with session/step correlation IDs.
- **Testing**: property-based tests for scheduler invariants; replayable session traces as golden workloads.

(Final choices will be fixed by dedicated RFCs; treat the above as planning intent.)

## Documentation

- [RFC-001: Agent Serving Architecture](docs/architecture/RFC-001-agent-serving-architecture.md) — the founding design document
- [Roadmap](docs/roadmap.md) — three-phase plan
- [Glossary](docs/glossary.md) — shared vocabulary
- [Contributing](CONTRIBUTING.md) — issues, PRs, and the RFC process

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Substantial design changes go through the [RFC process](.github/ISSUE_TEMPLATE/rfc-proposal.md); please open an issue before starting large work. Everyone is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

Apache License 2.0 — see [LICENSE](LICENSE).
