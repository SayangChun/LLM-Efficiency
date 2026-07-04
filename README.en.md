# LLM-Efficiency

**Maximize quality per token.**

> 🌐 **Language / 语言:** [English](README.en.md) | [中文](README.md)

LLM-Efficiency is a technical knowledge base for reducing token consumption in LLM applications while preserving or improving output quality. It focuses on measurable, maintainable engineering practices rather than prompt tricks.

> Every token should create value.

## Documentation Index

| Document | Focus |
|----------|-------|
| [Principles](docs/principles.md) | Foundational rules, decision framework, anti-patterns, glossary |
| [Prompt Engineering](docs/prompt-engineering.md) | Instruction minimization, schema enforcement, structured reasoning |
| [Context Engineering](docs/context-engineering.md) | Relevance filtering, summarization, history truncation, deduplication |
| [Output Control](docs/output-control.md) | Length constraints, structured outputs, stop sequences |
| [Tool Calling](docs/tool-calling.md) | Minimal schemas, selective invocation, compact results |
| [Memory](docs/memory.md) | Fact extraction, retrieval-only memory, summarization and decay |
| [Caching](docs/caching.md) | Exact/semantic prompt caching, response caching |
| [Measurement](docs/measurement.md) | Metrics, methodology, statistical rigor, case study template |

## Getting Started

```
┌─ Step 1 ───────────────────────────────────────┐
│  docs/principles.md  ← required foundation     │
├─ Step 2 ───────────────────────────────────────┤
│  Pick a technique area:                        │
│  prompt-engineering / context-engineering /     │
│  output-control / tool-calling / memory / caching│
├─ Step 3 ───────────────────────────────────────┤
│  docs/measurement.md  ← how to measure changes  │
└────────────────────────────────────────────────┘
```

## License

TBD (to be decided by maintainers).

## Status

Active foundation phase. Core principles and structure are being established.
