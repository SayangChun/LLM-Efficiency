# Case Studies

This document contains detailed, measured examples of applying LLM efficiency techniques in realistic scenarios.

## Purpose

Case studies serve as:
- Evidence that techniques work (or do not) under specific conditions.
- Templates for how to structure measurements.
- Sources of concrete numbers and trade-offs.

Each case study must follow the benchmarking methodology in [benchmarking.md](benchmarking.md).

## Template

Every case study should include:

1. **Task description** — what the system is trying to achieve.
2. **Baseline approach** — how it was implemented before optimization.
3. **Baseline measurements** — tokens (input/output), quality metrics, cost, latency.
4. **Changes applied** — specific techniques from other documents.
5. **Optimized measurements** — same metrics.
6. **Analysis** — why the change worked or failed, trade-offs observed.
7. **Reproducibility notes** — workload, models, versions, date.

## Status

This section is intentionally left with minimal content until real, measured case studies are contributed.

### Planned / Desired Case Studies

- Retrieval-augmented generation with context compression
- Multi-turn agent with memory and tool use
- High-volume classification pipeline
- Code generation with structured output
- Customer support bot with history condensation

Contributions should replace this placeholder with actual data following the template.

## Relationship to Other Documents

- [benchmarking.md](benchmarking.md) defines the required measurement standards.
- Individual technique documents (e.g. [context-engineering.md](context-engineering.md)) should link to relevant case studies once available.
