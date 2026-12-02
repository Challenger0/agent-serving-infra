> 🌐 **English** | [中文](README.zh-CN.md)

# scheduler — Session-Aware Scheduler

**Status:** In Design (Phase 1) — charter only, no code yet.

## What it is
The control brain of the serving middleware: decides *which session runs where, when, and with how much state*, and dispatches its sub-tasks. Implements RFC-001 Bet 2 (session-aware scheduling) and the two-level concurrency model (session × sub-task).

## Goals
- Session affinity & state-aware load balancing (place where state is warm; migrate with cost accounting).
- Admission control on predicted session state footprint, not request token counts.
- Sub-task DAG dispatch within a session budget (parallel tools, fan-out, sub-agents).
- Preemption/restore primitives: minimal-delta state dump, resume without full re-prefill.
- Cost model treating FLOPS, bytes-moved, and per-step latency as explicit currencies.

## Non-goals
- Token-level continuous batching (stays inside inference engines; we schedule above it).

## Current state & next steps
Design tracked in RFC-002 (scheduling model) and the Phase 1 simulation harness. See [docs/roadmap.md](../../docs/roadmap.md).
