> 🌐 **English** | [中文](README.zh-CN.md)

# runtime-abstraction — Model-Agnostic Runtime Layer

**Status:** Placeholder (Phase 1, charter will follow in RFC-005).

## What it is
A thin abstraction exposing inference as a uniform step API — `advance(state, inputs) → (outputs, state')` — where *state* maps to KV cache for Transformers, recurrent hidden state for SSMs, and both for hybrid models. Implements RFC-001 Bet 5: scheduler and applications never special-case model architectures.

## Goals (provisional)
- Stable step/state interface + versioned ABI across engines (vLLM/SGLang/TRT-LLM adapters).
- State semantics for non-attention models: size/serialization of SSM state, cheap snapshot/restore.
- Capability discovery: what an engine/backend supports (preempt, fork, prefix-share).
- Hooks for compiler-guided placement and heterogeneous (big+small model) fleets.

## Current state
Placeholder. Interface spike planned in Phase 2 (hybrid/SSM fit is a known risk); GA targeted Phase 3. See [docs/roadmap.md](../../docs/roadmap.md).
