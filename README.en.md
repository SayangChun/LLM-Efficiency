# LLM-Efficiency

**Maximize quality per token.**

> 🌐 **Language / 语言:** [中文](README.md) | [English](README.en.md)

LLM-Efficiency is a technical knowledge base for reducing token consumption in LLM applications while preserving or improving output quality. It focuses on measurable, maintainable engineering practices rather than prompt tricks.

> Every token should create value.

## Table of Contents

- [Why Token Efficiency Matters](#why-token-efficiency-matters)
- [Core Principle](#core-principle)
- [Documentation Index](#documentation-index)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Contributing](#contributing)
- [License](#license)
- [Status](#status)

## Why Token Efficiency Matters

Token usage directly affects:
- **Cost** — linear with volume
- **Latency** — larger inputs/outputs slow down responses
- **Capability** — context windows are finite; excess tokens displace useful information

Small systematic improvements compound across production workloads.

## Core Principle

> Maximize quality per token.

The goal is the highest output quality for a given token budget, or reaching a target quality with the fewest tokens.

Quality is task-specific: correctness, completeness, relevance, structure, safety, etc.

See the full decision framework in [docs/principles.md](docs/principles.md).

## Documentation Index

All technique documents follow the same structure:
- Why it matters
- When to use / when not to use
- Trade-offs
- Common mistakes
- Measurement guidance

### Core

| Document | Focus | English | 中文 |
|----------|-------|---------|------|
| Principles | Foundational rules, decision framework, anti-patterns, quality definition | [docs/principles.md](docs/principles.md) | [docs/zh/principles.md](docs/zh/principles.md) |

### Techniques

| Document | Focus | English | 中文 |
|----------|-------|---------|------|
| Prompt Engineering | Instruction minimization, schema enforcement, structured reasoning, constraint placement | [docs/prompt-engineering.md](docs/prompt-engineering.md) | [docs/zh/prompt-engineering.md](docs/zh/prompt-engineering.md) |
| Context Engineering | Relevance filtering, summarization, history truncation, deduplication, structured context | [docs/context-engineering.md](docs/context-engineering.md) | [docs/zh/context-engineering.md](docs/zh/context-engineering.md) |
| Output Control | Length constraints, structured outputs, stop sequences, post-generation filtering | [docs/output-control.md](docs/output-control.md) | [docs/zh/output-control.md](docs/zh/output-control.md) |
| Tool Calling | Minimal schemas, selective invocation, compact results, parallel calls | [docs/tool-calling.md](docs/tool-calling.md) | [docs/zh/tool-calling.md](docs/zh/tool-calling.md) |
| Memory | Fact extraction, retrieval-only memory, summarization, forgetting/decay | [docs/memory.md](docs/memory.md) | [docs/zh/memory.md](docs/zh/memory.md) |
| Caching | Exact/semantic prompt caching, response caching, tool result caching | [docs/caching.md](docs/caching.md) | [docs/zh/caching.md](docs/zh/caching.md) |

### Measurement & Evidence

| Document | Focus | English | 中文 |
|----------|-------|---------|------|
| Benchmarking | Token & quality metrics, methodology, statistical rigor, reporting template | [docs/benchmarking.md](docs/benchmarking.md) | [docs/zh/benchmarking.md](docs/zh/benchmarking.md) |
| Case Studies | Real measured examples following the benchmarking template | [docs/case-studies.md](docs/case-studies.md) | [docs/zh/case-studies.md](docs/zh/case-studies.md) |

### Reference

| Document | Focus | English | 中文 |
|----------|-------|---------|------|
| Glossary | Definitions of core terms used throughout the repo | [docs/glossary.md](docs/glossary.md) | [docs/zh/glossary.md](docs/zh/glossary.md) |

## Getting Started

1. Read [docs/principles.md](docs/principles.md) — the required foundation.
2. Pick a focus area from the table above.
3. Review [docs/benchmarking.md](docs/benchmarking.md) before claiming improvements.
4. Explore `examples/` for annotated implementations.
5. Check `benchmarks/` for measured data.

## Repository Structure

```
README.md          # Chinese (default)
README.en.md       # English
docs/
  zh/              # Chinese docs (default)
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
examples/          # annotated usage examples
benchmarks/        # measured results and workloads
images/
```

## Contributing

This project values long-term accuracy and clarity over rapid growth.

- Follow the [Writing Principles](#writing-principles) below.
- Provide evidence or clear reasoning.
- Include good/bad examples.
- Prefer modular additions.

### Writing Principles

All contributions must satisfy:

- **Accuracy First** — Only document technically sound methods. State assumptions.
- **Practicality** — Cover: why, when to use, when not to use, trade-offs, common mistakes.
- **Engineering Style** — Concise, precise, professional. No hype.
- **Long-term Maintainability** — Design to be extended.
- **Examples** — Every concept gets explanation + good example + bad example + reasoning + best practice.
- **Neutrality** — Advice should apply across major models unless model-specific behavior is relevant.

## License

TBD (to be decided by maintainers).

## Status

Active foundation phase. Core principles and structure are being established.
