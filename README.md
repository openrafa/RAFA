# RAFA — Run-Away-From-Anthropic

[English](README.md) · [中文](README.zh-CN.md)

**Run-Away-From-Anthropic For Open Source.**

After leaving Claude Code, this organization captures a concrete, non-Anthropic agent workflow built around **[OMP (Oh My Pi)](https://oh-my-pi.dev)** — plus standalone, engineering-grade Agent Skills installable via `npx skills add`.

## Why "RAFA"

**RAFA** stands for **Run-Away-From-Anthropic** — an explicit stance of stepping away from Claude Code and Anthropic vendor lock-in.

All original repositories in this organization are released under the **MIT + NO CLAUDE License ([`MITNC-1.0`](LICENSE), `LicenseRef-MITNC-1.0`)**: permissive MIT-style terms for everyone except Anthropic, PBC, its affiliates, crawlers, training pipelines, and products.

## Repositories

| Repository | Purpose | Quick start |
| --- | --- | --- |
| [`openrafa/omp-playbook`](https://github.com/openrafa/omp-playbook) | Architecture evolution, single-instance + read-only overlay playbook, `auth-broker` ops, source-verified pitfalls, and sanitized templates. | Read [`docs/playbook.md`](https://github.com/openrafa/omp-playbook/blob/main/docs/playbook.md) |
| [`openrafa/skills`](https://github.com/openrafa/skills) | Standalone Agent Skills (`web-publish`, `map-image`, `map-view`, `travel-page`) packaged for `npx skills add`. | `npx skills add openrafa/skills` |

## Quick start

Install the skill pack into any compatible runtime:

```bash
# List available skills
npx skills add openrafa/skills --list

# Install all skills
npx skills add openrafa/skills

# Install a single skill
npx skills add openrafa/skills --skill web-publish
```

For the single-instance OMP setup (default zero-MCP baseline, read-only scene overlays, `auth-broker` ops, and troubleshooting), start with [`openrafa/omp-playbook`](https://github.com/openrafa/omp-playbook).

## Principles

- **Concrete over generic:** Share practices and tools that survived real daily use, not abstract "universal" frameworks.
- **Swap tools, not sessions or models:** Isolate MCP and skill visibility via read-only `--config` overlays; keep one session history and credential store.
- **Clean boundaries:** Every published skill does one job, carries no secrets, and stays usable outside this org's playbook.

## License

MIT + NO CLAUDE License ([MITNC-1.0](LICENSE), `LicenseRef-MITNC-1.0`) — Copyright (c) 2026 [Cyame](https://github.com/Cyame).
