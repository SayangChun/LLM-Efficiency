# 术语表

本文档定义了 LLM-Efficiency 仓库中使用的术语。

## 核心概念

**每 Token 质量（Quality per token）**
主要目标：每消耗一个 Token 所获得的有用输出质量。越高越好。用于评估权衡，而非孤立地最小化 Token。

**Token**
模型处理和定价文本的单位。确切定义取决于模型的 Tokenizer。在做出声称时，始终使用目标 Tokenizer 进行测量。

**输入 Token（Input tokens）**
发送给模型的提示中的 Token，包括指令、上下文、历史和工具结果。

**输出 Token（Output tokens）**
模型在其响应中生成的 Token。

**上下文（Context）**
在当前请求的核心指令之外提供给模型的所有信息（检索到的文档、历史、工具输出等）。

**上下文窗口（Context window）**
模型在单次请求中可以处理的最大 Token 数量（输入 + 输出，有模型特定限制）。

## 技术

**提示工程（Prompt engineering）**
为引发所需行为而设计的指令文本。参见 [prompt-engineering.md](prompt-engineering.md)。

**上下文工程（Context engineering）**
提示中包含的信息的选择、过滤、摘要和结构化。参见 [context-engineering.md](context-engineering.md)。

**输出控制（Output control）**
约束或后处理模型输出以减少不必要 Token 的技术。参见 [output-control.md](output-control.md)。

**记忆（Memory）**
跨多个交互的持久化存储和选择性检索信息。参见 [memory.md](memory.md)。

**工具调用（Tool calling）**
模型使用外部函数或 API，包括 Schema 设计和结果处理。参见 [tool-calling.md](tool-calling.md)。

**缓存（Caching）**
重用先前的计算结果（提示、响应、工具结果）以避免重复的 Token 使用。参见 [caching.md](caching.md)。

## 测量

**基线（Baseline）**
系统的未优化版本，用于比较改进。

**工作负载（Workload）**
用于基准测试的定义好的、代表性的任务集。

**质量指标（Quality metric）**
任务所需输出属性的明确、可测量的定义（正确性、完整性、格式合规性等）。

**p95 / 百分位指标（p95 / percentile metrics）**
95% 的观察值落在其下的值。用于理解 Token 用量和延迟中的尾部分布行为。

## 其他术语

**RAG（检索增强生成，Retrieval-Augmented Generation）**
一种模式，在生成时将外部信息检索并插入到提示中。

**Few-shot / zero-shot**
在提示中提供示例（few-shot）或不提供示例（zero-shot）以指导行为。

**停止序列（Stop sequence）**
一个字符串，当生成时会导致模型停止产生更多 Token。

**Schema 强制（Schema enforcement）**
要求模型产生匹配预定义结构（JSON Schema 等）的输出，通过指令、提供商特性或后验证实现。
