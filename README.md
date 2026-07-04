# LLM-Efficiency

**最大化每 Token 的质量。**

> 🌐 **语言 / Language:** [中文](README.md) | [English](README.en.md)

LLM-Efficiency 是一个技术知识库，专注于在 LLM 应用中减少 Token 消耗，同时保持或提升输出质量。它强调可测量、可维护的工程实践，而非提示词技巧。

> 每个 Token 都应创造价值。

## 文档索引

| 文档 | 说明 |
|----------|------|
| [原则](docs/zh/principles.md) | 基础规则、决策框架、反模式、质量定义、术语表 |
| [提示工程](docs/zh/prompt-engineering.md) | 指令最小化、Schema 约束、结构化推理 |
| [上下文工程](docs/zh/context-engineering.md) | 相关性过滤、摘要、历史截断、去重 |
| [输出控制](docs/zh/output-control.md) | 长度约束、结构化输出、停止序列 |
| [工具调用](docs/zh/tool-calling.md) | 最小 Schema、选择性调用、紧凑结果 |
| [记忆](docs/zh/memory.md) | 事实提取、仅检索记忆、摘要与衰减 |
| [缓存](docs/zh/caching.md) | 精确/语义提示缓存、响应缓存 |
| [测量](docs/zh/measurement.md) | 指标、方法论、统计严谨性、案例研究模板 |

## 快速开始

```
┌─ 第一步 ──────────────────────────────────────┐
│  docs/zh/principles.md  ← 必读基础，包含术语表  │
├─ 第二步 ──────────────────────────────────────┤
│  选择一个技术领域开始阅读                       │
│  prompt-engineering / context-engineering /    │
│  output-control / tool-calling / memory / caching │
├─ 第三步 ──────────────────────────────────────┤
│  docs/zh/measurement.md  ← 如何衡量改进        │
└────────────────────────────────────────────────┘
```

## 许可协议

TBD（由维护者决定）。

## 状态

基础阶段进行中。核心原则和结构正在建立中。
