# openrafa

[English](README.md) · [中文](README.zh-CN.md)

聚焦 **[OMP (Oh My Pi)](https://oh-my-pi.dev)** 单一实例实战经验手册，并提供一组可通过 `npx skills add` 独立安装的工程级 Agent Skills。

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

MIT License — Copyright (c) 2026 [Cyame](https://github.com/Cyame)，详见 [`LICENSE`](LICENSE)。
