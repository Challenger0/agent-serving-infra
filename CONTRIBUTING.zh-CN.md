> 🌐 [English](CONTRIBUTING.md) | **中文**

# 贡献指南（agent-serving-infra）

感谢你有兴趣参与贡献！本项目处于架构设计/RFC 阶段，设计反馈与代码同等宝贵。

## 行为准则

本项目及所有参与者的行为受[行为准则](CODE_OF_CONDUCT.zh-CN.md)约束。参与即表示你承诺遵守该准则。

## 哪些算贡献

- **RFC 与设计评审** — 现阶段最有价值的贡献形式
- **Issue 报告** — 原型缺陷、文档中的空白或矛盾
- **原型代码** — 调度器、KV 存储实验、仿真、基准测试
- **负载与轨迹** — 用于评估的脱敏 Agent 会话轨迹
- **文档** — 澄清、教程、翻译

## 提交 Issue

使用以下模板开 [GitHub issue](https://github.com/<org>/agent-serving-infra/issues)：

- **Bug report** — 代码/原型的行为错误。附复现步骤、环境信息和日志。
- **Feature request** — 能力提案。先讲问题，再讲方案。
- **RFC proposal** — 凡涉及架构、公共接口或跨模块行为的变更（见下文）。

提 issue 前请先搜索已有 issue；尽量在原线程评论而不是重复开新单。

## RFC 流程

实质性设计变更走轻量级 RFC 流程：

1. 用 **RFC proposal** 模板开 issue。
2. 维护者约 1 周内反馈；若接受起草，会分配 `RFC-NNN` 编号。
3. 提交 PR，新增 `docs/architecture/RFC-NNN-<slug>.md`；讨论转移到 PR 评审线程。
4. RFC 状态流转：`Draft → Active → Accepted | Rejected | Superseded`。
5. 实现类 PR 引用已合并的 RFC（`Implements RFC-NNN`）。

纯 bug 修复、文档小改和小功能**不需要** RFC。拿不准时先开 issue。

## 提交 Pull Request

- 保持 PR 小而聚焦；一个 PR 只做一件逻辑上的变更。
- 引用相关 issue 或 RFC：`Fixes #123` / `Implements RFC-002`。
- 按 [PR 模板](.github/PULL_REQUEST_TEMPLATE.md)填写。
- 代码入库后确保 CI 通过（lint、测试）；纯文档 PR 也应保证渲染正确。
- 合并前需维护者评审；至少一个 approval。

### Commit message 规范

采用 [Conventional Commits](https://www.conventionalcommits.org/)：

```
<type>(<scope>): <description>

[optional body]
```

允许的 type：`feat`、`fix`、`docs`、`rfc`、`test`、`refactor`、`perf`、`chore`。
scope 为模块名：`scheduler`、`kv-store`、`memory-bus`、`runtime`，或仓库级名称。

示例：

```
rfc(001): add preemption restore cost analysis
feat(scheduler): implement session affinity scoring
docs: update roadmap phase 2 milestones
```

### 代码风格

代码风格**待定（TBD）**，将由专门的 RFC 在 Phase 2 代码落地前敲定。
当前工作约定：

- Rust：`rustfmt` 默认配置；clippy 警告要么解决、要么行内说明理由。
- Python：`ruff` + 类型标注；代码入库后在仓库工具链中配置格式化器。
- 与所改动文件的既有风格保持一致。

### 分支命名（建议，不强制）

`rfc/NNN-slug`、`feat/module-summary`、`fix/issue-summary`、`docs/topic`。

## 开发环境

暂无构建系统（当前为纯文档阶段）。参与项目的方式：

```bash
git clone https://github.com/<org>/agent-serving-infra.git
cd agent-serving-infra
# create a topic branch
git checkout -b docs/my-change
```

配置完成后文档将由 CI 做 Markdown lint；请保持链接语法有效、代码围栏标注语言。

## 签署 / DCO

以提交 PR 的形式即表示接受按 Apache 2.0 许可证贡献（各 commit 作者信息隐含该授权）。贡献即确认你有权提交该作品，且同意以 Apache 2.0 许可。

## 有疑问？

开一个 [discussion](https://github.com/<org>/agent-serving-infra/discussions) 或 label 为 `question` 的 issue。
