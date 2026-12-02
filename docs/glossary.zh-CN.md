> 🌐 [English](glossary.md) | **中文**

# 术语表（Glossary）

`agent-serving-infra` 的共享词汇。标注 *(RFC-001)* 的术语在奠基架构文档中承担承重作用。术语保留英文原文（作为可寻址标识符），中文译名与定义如下。

## Agent Serving（Agent 服务）
在 Production 中运行 AI Agent 负载的学科与基础设施：长命、有状态、多步的会话，其请求在模型调用、工具执行与等待之间交错 — 区别于无状态的单次补全（single-completion）LLM 服务。*(RFC-001)*

## Session（会话）
单个 Agent 随时间推进的有状态执行：共享上下文、KV/状态与身份的一系列步骤（可能是 DAG）。调度与状态所有权的一等单位。

## Sub-task（子任务）
会话内派生的工作单元 — 如并行工具调用、fan-out 反思分支、委派的子 Agent。子任务在会话资源预算内弹性调度；与会话共同构成两级并发模型。

## KV Cache（键值缓存）
注意力 prefill 阶段产出的 key/value 张量，在后续 decode 步中复用以避免重算历史 token 表示。随序列长度增长（逐层 KV）；长上下文 Agent 负载中体积通常超过模型权重。

## State（广义状态）
模型处理完一段前缀后的可恢复内部记忆。Transformer 对应 KV cache；SSM（如 Mamba 类）对应递归隐状态（recurrent hidden state）；hybrid 模型两者兼有。运行时抽象通用地处理 state。*(RFC-001 赌注五)*

## PD Separation（Prefill/Decode Disaggregation，预填充/解码解耦）
把 prefill（算力受限的 prompt 处理）与 decode（内存带宽受限的逐 token 生成）拆到不同硬件池，各跑效率最优点、消除相互干扰。Agent 服务中 PD 分离与 KV 跨池传输耦合。

## Session-Aware Scheduling（会话感知调度）
把会话（而非请求）作为一等对象的调度：放置尊重会话状态所在位置（亲和），准入按预测状态足迹核算，负载均衡感知状态冷热，抢占/恢复是设计原语。*(RFC-001 赌注二)*

## Two-Level Dispatch（两级调度）
同时在会话级（放置、预算、抢占）与子任务级（会话内 DAG 感知的弹性调度）运作的调度方式。

## Preemption / Restore（抢占 / 恢复）
通过把最小状态（增量 KV diff、SSM 状态快照）落盘到低层来暂停会话，稍后不经完整 re-prefill 恢复。类比进程换出/换入，或虚拟机快照/恢复。

## Memory Tiering（内存分层）
按时延/带宽/成本把状态存储组织为层级：HBM（热工作集）→ 主机/CXL.mem（温 KV）→ NVMe（冷会话）→ 远端/对象存储（归档），配策略驱动的升降层与预测式预取。*(RFC-001 赌注一)*

## CXL（Compute Express Link，计算高速互连标准）
连接 CPU、加速器与内存设备的缓存一致性/内存语义开放互连标准。`CXL.mem` 提供池化、可扩展的主机邻近内存，KV 分层设计将其用作温层。

## RDMA over (CXL/memory) Fabrics
远程直接内存访问技术：绕过远端 CPU 直接读取内存池页面，使远端 KV 读接近本地时延。

## Agent Serving Middleware（Agent 服务中间件）
本 RFC 提出的层，位于 Agent 编排框架与推理引擎之间：调度器、memory bus、KV 存储与运行时抽象。*(RFC-001)*

## Runtime Abstraction（运行时抽象）
模型架构无关的接口 — `advance(state, inputs) → (outputs, state')` — Transformer、hybrid、SSM 引擎在其后实现统一的步进/状态 API，调度器与应用无须按架构特判。*(RFC-001 赌注五)*

## KV as First-Class Data Object（KV 作为一等数据对象）
把 KV cache 当数据库对象而非临时显存处理：版本化、内容寻址前缀 + 写时复制共享、增量持久化、GC、由 KV 日志恢复。*(RFC-001 赌注四)*

## Prefix Sharing（前缀共享）
跨会话/跨步骤的公共 KV 前缀（系统提示、工具手册、共享检索文档、树搜索分支）经写时复制引用实现去重。

## Memory Bus（内存总线）
跨所有记忆类型与分层的统一读写平面 — 把分型记忆访问（工作、情景、语义、程序、感知）路由到正确的基座（KV、向量、日志）与层。

## Memory Types（记忆类型，五缓冲模型）
把"上下文窗口"解构为生命周期各异的类型化缓冲 *(RFC-001 趋势 §2)*：
- **Working memory（工作记忆）** — 活跃草稿区；极小；常驻 HBM。
- **Episodic memory（情景记忆）** — 仅追加的事件/观察日志；可验证历史。
- **Semantic memory（语义记忆）** — 蒸馏后的事实，通常向量索引；检索而非重读。
- **Procedural memory（程序记忆）** — 可复用的技能/提示/代码/策略；缓存的程序状态。
- **Perceptual buffers（感知缓冲）** — 近期原始多模态流；短 TTL；激进分层。

## Agent Mesh（智能体网格）
服务网格（service mesh）的多智能体对应物：会话级寻址、身份/能力交接、Agent 间状态传递或共享状态引用、跨节点与跨组织的互联策略。*(RFC-001 趋势 §3)*

## Step（单步）
会话内的一次模型调用（新 token 的 prefill + 到下一次工具调用/停止前的 N 个 decode token）。单步延迟分布沿整条轨迹累积放大；调度器优化单步 p99，而非只看聚合吞吐。

## HBM（High Bandwidth Memory，高带宽内存）
GPU 近存的堆叠 DRAM（HBM3e、HBM4）— 当今长上下文服务的稀缺资源；KV 层次的顶层。

## Vector Memory / Vector Store（向量记忆/向量存储）
基于 embedding 的近似检索存储，用于语义记忆；本架构中它与 KV 一并置于 memory bus 之后，而非割裂的子系统。

## Continuous Batching（连续批处理）
引擎技术，以迭代粒度向运行中的 batch 增删序列。对 Agent 服务必要但不充分 — 其上要叠加会话与子任务结构。

## SLO (per-step)（单步服务等级目标）
对步进延迟的服务等级承诺；编排层与服务中间件之间的契约。
