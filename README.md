# LLM-Efficiency

**最大化每 Token 的质量。**

> 🌐 **语言 / Language:** [中文](README.md) | [English](README.en.md)

LLM-Efficiency 是一个技术知识库，专注于在 LLM 应用中减少 Token 消耗与费用，同时保持或提升输出质量。它强调可测量、可维护的工程实践，而非提示词技巧。

> 每个 Token 都应创造价值。

## 文档索引

| 文档 | 说明 |
|----------|------|
| [原则](docs/zh/principles.md) | 基础规则、Token 核算（含推理/缓存档位）、决策框架、反模式、术语表 |
| [提示工程](docs/zh/prompt-engineering.md) | 指令最小化、Schema/约束解码、结构化推理 |
| [上下文工程](docs/zh/context-engineering.md) | 相关性过滤、位置工程、压缩、历史截断、渐进披露 |
| [输出控制](docs/zh/output-control.md) | 长度约束、结构化输出、thinking 预算、停止序列 |
| [模型路由](docs/zh/routing.md) | 能力分档、级联升级、批处理/异步、非 LLM 捷径 |
| [工具调用](docs/zh/tool-calling.md) | 最小 Schema、渐进工具加载、选择性调用、紧凑结果 |
| [记忆](docs/zh/memory.md) | 事实提取、仅检索记忆、摘要与衰减 |
| [缓存](docs/zh/caching.md) | 提供商前缀缓存、语义/响应缓存、工具结果缓存 |
| [测量](docs/zh/measurement.md) | 分项 Token 与成本、质量、统计严谨性、案例模板 |

## 快速开始

```
┌─ 第一步 ──────────────────────────────────────┐
│  docs/zh/principles.md  ← 必读基础，包含术语表  │
├─ 第二步 ──────────────────────────────────────┤
│  选择一个技术领域开始阅读                       │
│  prompt / context / output / routing /         │
│  tool-calling / memory / caching               │
├─ 第三步 ──────────────────────────────────────┤
│  docs/zh/measurement.md  ← 如何衡量改进        │
└────────────────────────────────────────────────┘
```

## 许可协议

TBD（由维护者决定）。

## 状态

核心原则与技术文档已覆盖生产中常见的 Token/成本杠杆（含推理 Token、提供商前缀缓存、模型路由与测量方法）。费率与 API 字段会随厂商变化，文档中的数量级描述需以当前官方定价与文档为准。

**内容审阅：** 2026-07（基于公开提供商文档与工程实践交叉核对）。
