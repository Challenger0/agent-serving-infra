> 🌐 **English** | [中文](README.zh-CN.md)

# memory-bus — Unified Memory Plane

**Status:** Placeholder (Phase 1, charter will follow in RFC-004).

## What it is
The read/write plane that unifies all memory kinds and tiers behind one typed interface: KV (working/perceptual substrate), vector/semantic store, episodic logs, and procedural caches. Embodies the "context deconstruction" trend in RFC-001 (five memory types: working, episodic, semantic, procedural, perceptual).

## Goals (provisional)
- Typed memory access: `read/write(type, session, key)` routed to the right substrate & tier.
- Distillation pipelines: episodic → semantic (summarization/embedding) as first-class background jobs.
- Prefetch/demotion coordination between scheduler policy and kv-store mechanics.
- Cross-node references for future Agent Mesh state handoff.

## Current state
Placeholder. Scope and interfaces to be defined by RFC-004; implementation targeted for Phase 2–3. See [docs/roadmap.md](../../docs/roadmap.md).
