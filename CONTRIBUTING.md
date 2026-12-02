> 🌐 **English** | [中文](CONTRIBUTING.zh-CN.md)

# Contributing to agent-serving-infra

Thank you for your interest in contributing! This project is in the architecture/RFC phase, and design feedback is just as valuable as code.

## Code of Conduct

This project and everyone participating in it is governed by the [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## What counts as a contribution

- **RFCs and design critiques** — the highest-value contributions at this stage
- **Issue reports** — bugs in prototypes, gaps or contradictions in documentation
- **Prototype code** — schedulers, KV-store experiments, simulations, benchmarks
- **Workloads & traces** — anonymized agent session traces to drive evaluation
- **Documentation** — clarifications, tutorials, translations

## Reporting issues

Open a [GitHub issue](https://github.com/<org>/agent-serving-infra/issues) using one of the templates:

- **Bug report** — for broken behavior in code/prototypes. Include reproduction steps, environment, and logs.
- **Feature request** — for capability proposals. Explain the problem before the solution.
- **RFC proposal** — for anything that changes architecture, public interfaces, or cross-module behavior (see below).

Please search existing issues first; comment on the thread instead of duplicating.

## The RFC process

Substantial design changes go through a lightweight RFC process:

1. Open an issue with the **RFC proposal** template.
2. Maintainers respond within ~1 week with feedback and a `RFC-NNN` number if accepted for drafting.
3. Submit a PR adding `docs/architecture/RFC-NNN-<slug>.md`; discussion moves to the PR review thread.
4. The RFC reaches one of the states: `Draft → Active → Accepted | Rejected | Superseded`.
5. Implementation PRs reference the merged RFC (`Implements RFC-NNN`).

Pure bug fixes, doc tweaks, and small features do **not** require an RFC. When in doubt, open an issue first.

## Submitting pull requests

- Keep PRs small and focused; one logical change per PR.
- Reference the relevant issue or RFC: `Fixes #123` / `Implements RFC-002`.
- Fill in the [PR template](.github/PULL_REQUEST_TEMPLATE.md).
- Ensure CI passes (lint, tests) once code lands; docs-only PRs should still render correctly.
- A maintainer review is required before merge; expect at least one approval.

### Commit message convention

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]
```

Allowed types: `feat`, `fix`, `docs`, `rfc`, `test`, `refactor`, `perf`, `chore`.
Scopes are module names: `scheduler`, `kv-store`, `memory-bus`, `runtime`, `docs`, or repo-level names.

Examples:

```
rfc(001): add preemption restore cost analysis
feat(scheduler): implement session affinity scoring
docs: update roadmap phase 2 milestones
```

### Code style

Code style is **TBD** and will be fixed by a dedicated RFC before Phase 2 code lands.
Current working agreements:

- Rust: `rustfmt` defaults; clippy warnings resolved or justified inline.
- Python: `ruff` + type hints; formatters configured in repo tooling once code exists.
- Match the surrounding style of files you touch.

### Branch naming (suggestion, not enforced)

`rfc/NNN-slug`, `feat/module-summary`, `fix/issue-summary`, `docs/topic`.

## Development setup

There is no build system yet (documentation-only phase). To work on the project:

```bash
git clone https://github.com/<org>/agent-serving-infra.git
cd agent-serving-infra
# create a topic branch
git checkout -b docs/my-change
```

Markdown linting of docs is enforced via CI once configured; keep link syntax valid and code fences tagged with languages.

## Sign-off / DCO

Contributions are accepted under the Apache 2.0 license by opening a PR (see the license grant in each commit's authorship). By contributing, you confirm you have the right to submit the work and agree it is licensed under Apache 2.0.

## Questions?

Open a [discussion](https://github.com/<org>/agent-serving-infra/discussions) or an issue labeled `question`.
