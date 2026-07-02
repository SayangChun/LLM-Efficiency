# Benchmarking

This document defines how to measure token usage and quality consistently.

## Goals

- Enable fair comparisons between techniques.
- Produce numbers that reflect real usage, not cherry-picked examples.
- Support long-term tracking of improvements.

## Core Metrics

### Token Metrics

- **Input tokens** — prompt + context + tool results + history.
- **Output tokens** — generated response (including reasoning if visible).
- **Total tokens** — input + output.
- **Tokens per task** — for multi-turn or multi-step processes.

Measure using the model's actual tokenizer. Report mean, median, p95, and maximum.

### Quality Metrics

Quality must be defined per task before measurement.

Common categories:
- **Correctness** — factual accuracy, code correctness, logical validity.
- **Completeness** — coverage of required elements.
- **Format compliance** — adherence to schema or structure.
- **Relevance** — absence of off-topic content.
- **Safety / policy** — absence of disallowed content.

Use a combination of:
- Automated checks (exact match, schema validation, classifiers).
- Human evaluation on a sampled subset.
- LLM-as-judge only when validated against human labels for the specific task.

### Efficiency Metric

Primary figure of merit:

**Quality per token** — quality score divided by total tokens (or tokens normalized to a baseline).

Report both absolute quality and token usage. Do not optimize one while ignoring the other.

## Methodology

### Workload Definition

1. Define a representative set of tasks (queries, documents, user profiles).
2. Include edge cases and failure modes.
3. Fix the workload for the duration of an experiment.

### Baseline

Always measure an unoptimized version under identical conditions.

### Controlled Changes

Change only one variable at a time when possible (e.g., prompt wording, retrieval k, presence of reasoning).

### Statistical Rigor

- Use a sufficient number of examples (typically dozens to hundreds depending on variance).
- Report confidence intervals or at least standard deviation.
- Run multiple trials for non-deterministic settings.

### Cost and Latency

In addition to tokens:
- Record provider cost (input/output rates may differ).
- Measure end-to-end latency (time to first token and total).
- Note cache hit rates when caching is involved.

## Common Mistakes

### Reporting Only Token Reduction

Without corresponding quality numbers, reduction claims are meaningless.

### Using Anecdotal Examples

Single before/after prompts do not constitute evidence.

### Changing Multiple Variables

Simultaneous changes to prompt, retrieval, and parameters make attribution impossible.

### Ignoring Distribution

Reporting only average tokens while p95 or worst-case usage explodes.

### Using Different Tokenizers

Comparing "tokens" across models without specifying the tokenizer.

## Reporting Template

For any technique or case study, report:

- Workload description and size
- Baseline: tokens (mean / p95), quality score
- Optimized: tokens (mean / p95), quality score
- Relative change in tokens and quality
- Quality per token improvement
- Conditions under which the result holds
- Limitations and threats to validity

## Tools and Automation

- Use provider token counting APIs when available.
- Log full prompts and responses (with PII handling) for later analysis.
- Automate evaluation pipelines.
- Store results with versioned prompts and code for reproducibility.

## Relationship to Other Documents

All technique documents (prompt-engineering, context-engineering, etc.) must reference this methodology when making claims.

See [case-studies.md](case-studies.md) for example reports.
