# RAFA — Run-Away-From-Anthropic

[English](README.md) · [中文](README.zh-CN.md)

**Run-Away-From-Anthropic For Open Source.**

离开 Claude Code 后，本组织沉淀了一套围绕 **[OMP (Oh My Pi)](https://oh-my-pi.dev)** 构建、脱离 Anthropic 绑定的具体实战工作流，以及一组可通过 `npx skills add` 独立安装的工程级 Agent Skills。

## 为什么叫 RAFA

**RAFA** 是 **Run-Away-From-Anthropic** 的缩写，明确表达远离 Claude Code 与 Anthropic 生态绑定的立场。

本组织的原创仓库统一采用 **MIT + NO CLAUDE License（[`MITNC-1.0`](LICENSE)，`LicenseRef-MITNC-1.0`）**：对 Anthropic, PBC 及其关联方、爬虫、训练管线与产品之外的所有人，保留类 MIT 的宽松使用权限。

## 仓库列表

| 仓库 | 定位 | 快速开始 |
| --- | --- | --- |
| [`openrafa/omp-playbook`](https://github.com/openrafa/omp-playbook) | 架构演进、单一实例 + 只读 Overlay 手册、`auth-broker` 运维、源码级踩坑录与脱敏模板。 | 阅读 [`docs/playbook.zh-CN.md`](https://github.com/openrafa/omp-playbook/blob/main/docs/playbook.zh-CN.md) |
| [`openrafa/skills`](https://github.com/openrafa/skills) | 独立开源的 Agent Skills（`web-publish`、`map-image`、`map-view`、`travel-page`），兼容 `npx skills add`。 | `npx skills add openrafa/skills` |

## 快速开始

在任意兼容运行时中安装技能套件：

```bash
# 查看可安装技能列表
npx skills add openrafa/skills --list

# 安装全部技能
npx skills add openrafa/skills

# 按需安装单个技能
npx skills add openrafa/skills --skill web-publish
```

如果你想参考单一实例 OMP 的配置方式（默认零 MCP、只读场景 Overlay、`auth-broker` 运维与排障），直接看 [`openrafa/omp-playbook`](https://github.com/openrafa/omp-playbook)。

## 原则

- **具体胜于空泛**：只沉淀经过长期日常使用验证的配置、工具和踩坑，不写空洞的“通用方法论”。
- **换工具不切会话、不绑模型**：用只读 `--config` Overlay 控制 MCP 与技能可见性，保持单一会话历史与凭据库。
- **边界清晰**：每个开源技能只做一件事、不含任何私密配置，可脱离本手册独立使用。

## 许可

MIT + NO CLAUDE License（[MITNC-1.0](LICENSE)，`LicenseRef-MITNC-1.0`）— Copyright (c) 2026 [Cyame](https://github.com/Cyame)。
