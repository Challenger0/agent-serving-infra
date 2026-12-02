> 🌐 [English](README.md) | **中文**

# runtime-abstraction — 模型无关运行时层（Model-Agnostic Runtime Layer）

**状态：** 占位（Placeholder，Phase 1，章程将由 RFC-005 正式确立）。

## 定位
薄抽象层，把推理暴露为统一步进 API — `advance(state, inputs) → (outputs, state')` — 其中 *state* 对 Transformer 映射为 KV Cache，对 SSM 映射为递归隐状态，对 hybrid 模型两者皆是。落地 RFC-001 赌注五：调度器与应用无须按模型架构特判。

## 目标（暂定）
- 跨引擎（vLLM/SGLang/TRT-LLM 适配器）的稳定步进/状态接口 + 版本化 ABI。
- 非注意力模型的状态语义：SSM 状态的体积/序列化，廉价快照/恢复。
- 能力探测（capability discovery）：各引擎/后端支持什么（preempt、fork、prefix-share）。
- 为编译器引导放置与异构（大+小模型）机群预留挂钩。

## 当前状态
占位。接口技术验证（spike）排在 Phase 2（hybrid/SSM 适配是已知风险）；GA 目标 Phase 3。见[路线图](../../docs/roadmap.zh-CN.md)。
