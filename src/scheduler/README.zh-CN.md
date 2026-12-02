> 🌐 [English](README.md) | **中文**

# scheduler — 会话感知调度器（Session-Aware Scheduler）

**状态：** 设计中（In Design，Phase 1）— 仅有章程，尚无代码。

## 定位
服务中间件的控制大脑：决定*哪个会话在哪里、何时、带着多少状态运行*，并调度其子任务。落地 RFC-001 赌注二（会话感知调度）与两级并发模型（会话 × 子任务）。

## 目标
- 会话亲和与状态感知负载均衡（状态热者优先放置；迁移须经过成本核算）。
- 基于预测会话状态足迹（而非请求 token 数）的准入控制。
- 会话预算内的子任务 DAG 调度（并行工具、fan-out、子 Agent）。
- 抢占/恢复原语：最小增量状态落盘，恢复不做整段 re-prefill。
- 成本模型将 FLOPS、bytes-moved 与单步延迟作为显式计价货币。

## 非目标
- token 级连续批处理（continuous batching，留在推理引擎内部；我们在其上调度）。

## 当前状态与下一步
设计由 RFC-002（调度模型）与 Phase 1 仿真验证工具跟踪。见[路线图](../../docs/roadmap.zh-CN.md)。
