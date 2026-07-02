# LLM-Efficiency

**Maximize quality per token.**

LLM-Efficiency is a structured, engineering-focused knowledge base for reducing token consumption in LLM applications while preserving or improving output quality.

This repository is **not** a collection of prompt tricks. It is a technical handbook of principles, trade-offs, benchmarks, and maintainable practices.

## Why This Matters

Token usage directly affects:
- Cost
- Latency
- Context window pressure
- Error rates from overlong or noisy inputs

Small, systematic improvements in token efficiency compound across production workloads.

## Core Principle

> Every token should create value.

Techniques are evaluated by their impact on **quality per token**, not by token reduction alone.

## Repository Structure

```
README.md
docs/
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
examples/
benchmarks/
images/
```

## Getting Started

1. Read [docs/principles.md](docs/principles.md) for the foundational concepts.
2. Explore specific areas in the `docs/` directory.
3. Review `examples/` for concrete, annotated cases.
4. Consult `benchmarks/` for measured results.

## Contributing

This project prioritizes long-term accuracy and clarity over rapid content growth.

- Follow the [Writing Principles](#writing-principles) (see below).
- Provide evidence or clear reasoning for any claim.
- Include good and bad examples when introducing techniques.
- Prefer modular additions over large monolithic documents.

### Writing Principles

All contributions must satisfy:

- **Accuracy First** — Only document methods that are technically sound. State assumptions when evidence is limited.
- **Practicality** — Answer: Why it matters, when to use, when not to use, trade-offs, and common mistakes.
- **Engineering Style** — Concise, precise, professional. No hype or marketing language.
- **Long-term Maintainability** — Design documents to be extended, not replaced.
- **Examples** — Pair every concept with explanation, good example, bad example, reasoning, and best practice.
- **Neutrality** — Advice should apply across major models unless model-specific behavior is explicitly relevant.

See the full set of rules in the maintainer prompt (internal) and apply them consistently.

## License

TBD (to be decided by maintainers).

## Status

This repository is in active foundation-building phase. Core principles and structure are being established before detailed technique documentation.
