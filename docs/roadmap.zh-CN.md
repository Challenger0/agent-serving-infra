> 🌐 [English](roadmap.md) | **中文**

# 路线图（Roadmap）

最后更新：2026-12-02

本路线图跟踪 [RFC-001](architecture/RFC-001-agent-serving-architecture.zh-CN.md) 定义的各阶段。现阶段刻意不给具体日期；阶段关口（phase gate）以交付物判定。

## Phase 1 — 架构设计与 RFC（当前阶段）

**目标：** 在投入生产代码之前，就奠基架构达成共识，并用轻量仿真验证核心赌注。

交付物：
- [x] RFC-001：Agent 服务架构（奠基文档）
- [ ] RFC-002：会话与子任务调度模型（两级调度器语义）
- [ ] RFC-003：KV 对象模型 — 版本化、前缀共享、持久化格式
- [ ] RFC-004：Memory Bus 接口与记忆类型系统
- [ ] RFC-005：运行时抽象步进 API（Transformer / Hybrid / SSM 状态语义）
- [ ] 调度器 × KV 分层策略的离散事件仿真验证工具（discrete-event simulation harness）
- [ ] 公开 Agent 负载轨迹集（脱敏的会话/步骤轨迹），用于评估
- [ ] 为五个架构赌注各自商定证伪标准

阶段关口：RFC-002/003 已 Accepted；仿真在真实轨迹上证明"会话感知调度 + KV 分层"优于无状态引擎基线。

## Phase 2 — 核心组件 MVP（下一阶段）

**目标：** 产出两个最高杠杆组件的可运行、可组合原型，并至少对接一个真实推理引擎。

交付物：
- [ ] **会话感知调度器 MVP**
  - 会话亲和 + 状态感知负载均衡
  - 两级调度（会话预算 × 子任务 DAG）
  - 抢占/恢复 v1（KV 落盘到温层，恢复时不做整段 re-prefill）
- [ ] **分层 KV 存储 MVP**
  - 版本化、前缀共享的 KV 对象（写时复制）
  - 策略驱动分层：HBM → 主机/CXL 内存 → NVMe
  - 增量持久化 + 基于 KV 日志的崩溃恢复
- [ ] 引擎集成原型（vLLM 插件或等价执行器适配器）
- [ ] 基准套件：单步 p50/p99 延迟、tokens/s/watt 代理指标、会话密度
- [ ] Rust 内核 + Python 控制面绑定；基础 OpenTelemetry 链路

阶段关口：端到端 Agent 基准（多会话、长上下文）显示相对"纯引擎"基线在会话吞吐与单步延迟尾部达成目标改进，第三方可复现。

## Phase 3 — 运行时抽象、Agent Mesh 与分型记忆（未来）

**目标：** 超越注意力 KV，跨节点/跨组织扩展，并开放记忆模型。

交付物：
- [ ] **运行时抽象层 GA** — 稳定的步进 API 与 ABI；hybrid 与 SSM（Mamba 类）状态后端；编译器引导的放置
- [ ] **Agent Mesh 实验** — 跨节点/会话寻址，Agent 间状态交接与能力转移，联邦（federation）原型
- [ ] **记忆类型系统** — 工作/情景/语义/程序/感知五种缓冲接入 memory bus；自动蒸馏流水线（情景 → 语义）
- [ ] 记忆能耗预算调度（bytes-moved / joules-per-session 成为一等调度货币）
- [ ] 多租户与隔离 RFC + 参考实现
- [ ] 生产化：高可用（checkpoint/restore 成为标准运维）、集群规模的拓扑感知调度

阶段关口：RFC-001 的五层全部达到生产质量的 v1.0 发布。

## 如何影响本路线图

重大变更走 [RFC 流程](../CONTRIBUTING.zh-CN.md#rfc-流程)。里程碑优先级在季度社区规划 issue 中讨论 — 见 [GitHub discussions](https://github.com/<org>/agent-serving-infra/discussions)。
