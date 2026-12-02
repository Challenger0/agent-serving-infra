> 🌐 [English](README.md) | **中文**

# tests

**状态：** 占位 — 暂无可测代码（Phase 1：文档与 RFC）。

实现落地后（Phase 2），本目录将包含：

- `unit/` — 快速的模块级测试（Rust `cargo test`、Python `pytest`）。
- `integration/` — 基于 mock 执行器的调度器 × kv-store 引擎级测试。
- `traces/` — 作为可回放 golden workload 的脱敏 Agent 会话轨迹。
- `bench/` — 基准工具与回归阈值（单步 p50/p99、会话密度）。

测试原则（源自 RFC-001 阶段计划）：
1. 调度器不变量用属性测试（property-based test）验证（抢占/恢复不丢状态；预算守恒）。
2. 每个性能结论必须附带第三方可复现的轨迹回放基准。
3. 架构赌注的证伪指标保持可在 CI 中运行，作为护栏。

欢迎现在就贡献真实的（脱敏）负载轨迹 — 开个 issue 即可。
