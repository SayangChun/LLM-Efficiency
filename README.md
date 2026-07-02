# LLM-Efficiency

**最大化每 Token 的质量。**

> 🌐 **语言 / Language:** [中文](README.md) | [English](README.en.md)

LLM-Efficiency 是一个技术知识库，专注于在 LLM 应用中减少 Token 消耗，同时保持或提升输出质量。它强调可测量、可维护的工程实践，而非提示词技巧。

> 每个 Token 都应创造价值。

## 目录

- [为什么 Token 效率至关重要](#为什么-token-效率至关重要)
- [核心原则](#核心原则)
- [文档索引](#文档索引)
- [快速开始](#快速开始)
- [仓库结构](#仓库结构)
- [贡献指南](#贡献指南)
- [许可协议](#许可协议)
- [状态](#状态)

## 为什么 Token 效率至关重要

Token 用量直接影响：
- **成本** — 与用量线性相关
- **延迟** — 更大的输入/输出会拖慢响应速度
- **能力** — 上下文窗口有限；多余的 Token 会挤占有用信息

微小的系统性改进在生产负载中会产生显著的累积效果。

## 核心原则

> 最大化每 Token 的质量。

目标是在给定的 Token 预算内获得最高的输出质量，或者用最少的 Token 达到目标质量。

质量因任务而异：正确性、完整性、相关性、结构、安全性等。

完整的决策框架请参阅 [docs/zh/principles.md](docs/zh/principles.md)（[English](docs/principles.md)）。

## 文档索引

所有技术文档遵循相同的结构：
- 为什么重要
- 何时使用 / 何时不使用
- 权衡取舍
- 常见错误
- 测量指南

### 核心

| 文档 | 重点 | 中文 | English |
|----------|-------|------|---------|
| 原则 | 基础规则、决策框架、反模式、质量定义 | [docs/zh/principles.md](docs/zh/principles.md) | [docs/principles.md](docs/principles.md) |

### 技术

| 文档 | 重点 | 中文 | English |
|----------|-------|------|---------|
| 提示工程 | 指令最小化、Schema 约束、结构化推理、约束放置 | [docs/zh/prompt-engineering.md](docs/zh/prompt-engineering.md) | [docs/prompt-engineering.md](docs/prompt-engineering.md) |
| 上下文工程 | 相关性过滤、摘要、历史截断、去重、结构化上下文 | [docs/zh/context-engineering.md](docs/zh/context-engineering.md) | [docs/context-engineering.md](docs/context-engineering.md) |
| 输出控制 | 长度约束、结构化输出、停止序列、生成后过滤 | [docs/zh/output-control.md](docs/zh/output-control.md) | [docs/output-control.md](docs/output-control.md) |
| 工具调用 | 最小 Schema、选择性调用、紧凑结果、并行调用 | [docs/zh/tool-calling.md](docs/zh/tool-calling.md) | [docs/tool-calling.md](docs/tool-calling.md) |
| 记忆 | 事实提取、仅检索记忆、摘要、遗忘/衰减 | [docs/zh/memory.md](docs/zh/memory.md) | [docs/memory.md](docs/memory.md) |
| 缓存 | 精确/语义提示缓存、响应缓存、工具结果缓存 | [docs/zh/caching.md](docs/zh/caching.md) | [docs/caching.md](docs/caching.md) |

### 测量与证据

| 文档 | 重点 | 中文 | English |
|----------|-------|------|---------|
| 基准测试 | Token 与质量指标、方法论、统计严谨性、报告模板 | [docs/zh/benchmarking.md](docs/zh/benchmarking.md) | [docs/benchmarking.md](docs/benchmarking.md) |
| 案例研究 | 遵循基准测试模板的真实测量示例 | [docs/zh/case-studies.md](docs/zh/case-studies.md) | [docs/case-studies.md](docs/case-studies.md) |

### 参考

| 文档 | 重点 | 中文 | English |
|----------|-------|------|---------|
| 术语表 | 仓库中使用的核心术语定义 | [docs/zh/glossary.md](docs/zh/glossary.md) | [docs/glossary.md](docs/glossary.md) |

## 快速开始

1. 阅读 [docs/zh/principles.md](docs/zh/principles.md) — 必备基础。
2. 从上方表格中选择一个重点领域。
3. 在声称改进之前，先阅读 [docs/zh/benchmarking.md](docs/zh/benchmarking.md)。
4. 查看 `examples/` 了解带注解的实现。
5. 查看 `benchmarks/` 了解测量数据。

## 仓库结构

```
README.md          # 默认中文
README.en.md       # English
docs/
  zh/              # 中文文档（默认）
    principles.md
    prompt-engineering.md
    context-engineering.md
    output-control.md
    memory.md
    tool-calling.md
    caching.md
    benchmarking.md
    case-studies.md
    glossary.md
  principles.md    # English
  prompt-engineering.md
  context-engineering.md
  output-control.md
  memory.md
  tool-calling.md
  caching.md
  benchmarking.md
  case-studies.md
  glossary.md
examples/          # 带注解的使用示例
benchmarks/        # 测量结果和工作负载
images/
```

## 贡献指南

本项目重视长期准确性和清晰度胜过快速扩充。

- 遵循以下[写作原则](#写作原则)。
- 提供证据或清晰的推理。
- 包含好/坏示例。
- 优先模块化添加。

### 写作原则

所有贡献必须满足：

- **准确性优先** — 仅记录技术上合理的方法。说明前提假设。
- **实用性** — 涵盖：为什么、何时使用、何时不使用、权衡、常见错误。
- **工程风格** — 简洁、精确、专业。不夸大。
- **长期可维护性** — 设计上支持扩展。
- **示例** — 每个概念都包含解释 + 好示例 + 坏示例 + 推理 + 最佳实践。
- **中立性** — 建议应适用于主流模型，除非模型特定行为确实相关。

## 许可协议

TBD（由维护者决定）。

## 状态

基础阶段进行中。核心原则和结构正在建立中。
