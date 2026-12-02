> 🌐 [English](README.md) | **中文**

# agent-serving-infra

> 面向 AI Agent 服务的开源基础设施 — 会话感知调度（Session-Aware Scheduling）、分层 KV 存储（Tiered KV Storage）与模型无关的运行时抽象（Runtime Abstraction）。

## 项目状态

**Phase 1 — 架构设计与 RFC。** 尚无生产代码。`src/` 目录仅包含各模块章程（charter）。欢迎以 RFC、设计评审和原型补丁的形式参与贡献 — 参见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。

## 为什么需要专门的 Agent 服务层？

当前的 AI 服务栈（vLLM、SGLang、TensorRT-LLM、TGI 等）围绕单一负载画像做了全栈协同优化，而 Agent 场景几乎在每一个维度上将其反转：

| 维度 | 传统 LLM 服务 | Agent 服务 |
|---|---|---|
| 上下文长度 | 短到中等（2K–32K） | 100K–1M+ token 成为常态 |
| 状态性 | 基本无状态请求 | 长生命周期、有状态会话，多步依赖 |
| 扩展模型 | 请求级水平扩展 | 会话与状态绑定；朴素负载均衡失效 |
| Batch 形态 | 同构、大批次 | 异构；padding 浪费占主导 |
| 延迟目标 | 聚合吞吐 | 单步延迟沿整条轨迹累积放大 |
| 瓶颈资源 | FLOPS（算力） | **内存带宽与容量（HBM）** |
| 并发单元 | 请求 | 会话 **加** 子任务（两级） |
| KV Cache（键值缓存） | 请求级临时对象 | 比模型权重更热、更大；需要重设计存储层次 |

结论：当前"AI 服务器"把大部分预算花在了短上下文无状态大批次的吞吐上，而 Agent 负载则在容量、带宽和调度保真度上挨饿。`agent-serving-infra` 提出一个位于 Agent 框架与推理引擎之间的、专门构建的中间服务层（Agent Serving Middleware）。

## 架构概览

五层结构，自上而下：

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

图示为五层架构：顶部是 Agent 编排层（会话图、工具调用、多智能体工作流）；中间的本项目核心 **Agent Serving Middleware** 包含会话感知调度器、内存总线（Memory Bus）与运行时抽象三大组件；下层并列推理引擎、KV 存储引擎与向量记忆三个数据面；底部为硬件抽象层。完整设计动机与五个核心架构赌注见 [RFC-001](docs/architecture/RFC-001-agent-serving-architecture.zh-CN.md)。

## 核心组件

| 模块 | 说明 | 状态 |
|---|---|---|
| [`src/scheduler`](src/scheduler/README.zh-CN.md) | 会话感知的两级（会话 × 子任务）调度器，支持亲和性、抢占与恢复原语 | 设计中（In Design） |
| [`src/kv-store`](src/kv-store/README.zh-CN.md) | 将 KV Cache 作为一等数据对象：版本化、前缀共享、增量持久化，HBM→CXL→NVMe 分层 | 设计中（In Design） |
| [`src/memory-bus`](src/memory-bus/README.zh-CN.md) | 跨记忆类型（工作/情景/语义/程序/感知）的统一读写平面 | 占位（Placeholder） |
| [`src/runtime-abstraction`](src/runtime-abstraction/README.zh-CN.md) | 模型架构无关的运行时层（Transformer / Hybrid / SSM 统一接口） | 占位（Placeholder） |

## 快速开始

目前无可安装内容。参与项目的方式如下：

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

原型将在 Phase 2 落地；第一个入口将是"调度器 + KV 存储"仿真验证工具（simulation harness）。

## 技术栈规划

- **核心数据面**：Rust（调度器、KV 存储、内存总线）— 延迟敏感，无 GC 停顿。
- **运行时抽象与绑定**：Python 一等公民（PyPI），其余语言经 C ABI 接入。
- **引擎集成**：vLLM / SGLang 插件；接口设计兼容 PD 分离（Prefill/Decode Disaggregation，预填充/解码解耦）。
- **存储**：本地持久化采用 RocksDB 风格；CXL.mem 与 NVMe 分层置于统一对象模型之后。
- **可观测性**：OpenTelemetry 链路追踪，带会话/步骤关联 ID。
- **测试**：调度器不变量的属性测试（property-based test）；可回放的会话轨迹作为 golden workload。

（最终选型将由专门的 RFC 敲定；以上为规划意图。）

## 文档

- [RFC-001：Agent 服务架构](docs/architecture/RFC-001-agent-serving-architecture.zh-CN.md) — 奠基性设计文档
- [路线图](docs/roadmap.zh-CN.md) — 三阶段计划
- [术语表](docs/glossary.zh-CN.md) — 共享词汇
- [贡献指南](CONTRIBUTING.zh-CN.md) — issue、PR 与 RFC 流程

## 贡献

请先阅读 [贡献指南](CONTRIBUTING.zh-CN.md)。涉及重大设计的变更需走 [RFC 流程](.github/ISSUE_TEMPLATE/rfc-proposal.md)；开始大工作量的开发前请先开 issue。所有参与者须遵守[行为准则](CODE_OF_CONDUCT.zh-CN.md)。

## License

Apache License 2.0 — 见 [LICENSE](LICENSE)。
