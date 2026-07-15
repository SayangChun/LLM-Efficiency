# LLM-Efficiency

**Maximize quality per token.**

> 🌐 **Language / 语言:** [English](README.en.md) | [中文](README.md)

LLM-Efficiency is a technical knowledge base for reducing token consumption and cost in LLM applications while preserving or improving output quality. It focuses on measurable, maintainable engineering practices rather than prompt tricks.

> Every token should create value.

## Documentation Index

| Document | Focus |
|----------|-------|
| [Principles](docs/principles.md) | Foundational rules, token accounting (reasoning/cache tiers), decision framework, anti-patterns, glossary |
| [Prompt Engineering](docs/prompt-engineering.md) | Instruction minimization, schema/constrained decoding, structured reasoning |
| [Context Engineering](docs/context-engineering.md) | Relevance filtering, position engineering, compression, history truncation, progressive disclosure |
| [Output Control](docs/output-control.md) | Length constraints, structured outputs, thinking budgets, stop sequences |
| [Model Routing](docs/routing.md) | Capability tiers, cascades, batch/async paths, non-LLM shortcuts |
| [Tool Calling](docs/tool-calling.md) | Minimal schemas, progressive tool loading, selective invocation, compact results |
| [Memory](docs/memory.md) | Fact extraction, retrieval-only memory, summarization and decay |
| [Caching](docs/caching.md) | Provider prefix caching, semantic/response caching, tool result caching |
| [Measurement](docs/measurement.md) | Token/cost breakdowns, quality, statistical rigor, case study template |

## Getting Started

```
┌─ Step 1 ───────────────────────────────────────┐
│  docs/principles.md  ← required foundation     │
├─ Step 2 ───────────────────────────────────────┤
│  Pick a technique area:                        │
│  prompt / context / output / routing /         │
│  tool-calling / memory / caching              │
├─ Step 3 ───────────────────────────────────────┤
│  docs/measurement.md  ← how to measure changes  │
└────────────────────────────────────────────────┘
```

## License

TBD (to be decided by maintainers).

## Status

Core principles and technique docs cover the main production levers for tokens and cost (including reasoning tokens, provider prefix caching, model routing, and measurement). Vendor rates and API fields change; treat numeric ranges in the docs as order-of-magnitude guidance and verify against current official pricing and documentation.

**Content review:** 2026-07 (cross-checked against public provider docs and engineering practice).
