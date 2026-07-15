# Measurement

This document defines how to measure token usage, cost, and quality consistently, and provides real-world case study structure.

## Goals

- Enable fair comparisons between techniques.
- Produce numbers that reflect real usage, not cherry-picked examples.
- Support long-term tracking of improvements across models and price tiers.

## Core Metrics

### Token Metrics

Break down billed usage whenever the API exposes it:

- **Input tokens** — prompt + context + tool results + history + tool definitions.
- **Output tokens** — visible generated response.
- **Reasoning / thinking tokens** — internal tokens on reasoning models (may be hidden; still billable).
- **Cache write / cache read tokens** — provider prompt-prefix caching.
- **Total tokens** — sum of all billed classes (do not omit thinking or cache lines).
- **Tokens per task** — for multi-turn or multi-step agents (sum across steps).

Measure using provider usage fields and/or the model's tokenizer. Report mean, median, p95, and maximum.

### Cost Metrics

Tokens are not fungible across price tiers.

- **$ per task** (mean / p95), using the **current** provider rates for input, output, reasoning, cache read, and cache write.
- **$ per successful task** after quality gates (failed retries count toward cost).
- **Effective $ per 1M tokens** only as a secondary rollup—prefer task-level cost.

When rates change, recompute historical series with dated rate tables or store raw token counts plus rate version.

### Quality Metrics

Quality must be defined per task before measurement.

Common categories:
- **Correctness** — factual accuracy, code correctness, logical validity.
- **Completeness** — coverage of required elements.
- **Format compliance** — adherence to schema or structure.
- **Relevance** — absence of off-topic content.
- **Safety / policy** — absence of disallowed content.

Use a combination of:
- Automated checks (exact match, schema validation, unit tests, classifiers).
- Human evaluation on a sampled subset.
- LLM-as-judge only when validated against human labels for the specific task.

### Efficiency Metrics

Primary figures of merit:

1. **Quality per token** — quality score divided by total billed tokens (or tokens normalized to a baseline).
2. **Quality per unit cost** — quality score divided by $ per task (preferred when tiers differ).

Report absolute quality, tokens by class, and cost. Do not optimize one while ignoring the others.

### Systems Metrics

- **Cache hit rate** (prefix vs semantic/response caches) and false-hit rate for semantic cache.
- **Escalation rate** for model routers / cascades.
- **Tool rounds per task** and share of tokens from tool results.
- **Latency:** TTFT and end-to-end; p50 / p95.
- **Retry rate** due to format or validation failures.

## Methodology

### Workload Definition

1. Define a representative set of tasks (queries, documents, user profiles).
2. Include edge cases and failure modes.
3. Fix the workload for the duration of an experiment.
4. Record model ids, prompt versions, and routing policy versions.

### Baseline

Always measure an unoptimized version under identical conditions, including the same tokenizer/pricing assumptions.

### Controlled Changes

Change only one variable at a time when possible (e.g., prompt wording, retrieval k, reasoning effort, presence of a tool).

### Statistical Rigor

- Use a sufficient number of examples (typically dozens to hundreds depending on variance).
- Report confidence intervals or at least standard deviation.
- Run multiple trials for non-deterministic settings.
- For routing experiments, report both overall and **per-tier** quality.

### Cost and Latency

In addition to tokens:
- Record provider cost with tier breakdown.
- Measure end-to-end latency (time to first token and total).
- Note cache hit rates when caching is involved.
- For reasoning models, log effort/budget settings next to outcomes.

## Common Mistakes

### Reporting Only Token Reduction

Without corresponding quality numbers, reduction claims are meaningless.

### Treating All Tokens as Equal Cost

Summing input + output + thinking without price weights understates output/thinking heavy changes.

### Hiding Thinking Tokens

Publishing only visible completion length for reasoning models.

### Using Anecdotal Examples

Single before/after prompts do not constitute evidence.

### Changing Multiple Variables

Simultaneous changes to prompt, retrieval, and parameters make attribution impossible.

### Ignoring Distribution

Reporting only average tokens while p95 or worst-case usage explodes.

### Using Different Tokenizers

Comparing "tokens" across models without specifying the tokenizer or provider usage API.

### Claiming Cache Savings Without Hit Metrics

Assuming prefix caching works without `cache_read` instrumentation.

## Reporting Template

For any technique or case study, report:

- Workload description and size
- Model(s), prompt/router versions, date, pricing table version
- Baseline: tokens by class (mean / p95), $ / task, quality score
- Optimized: same metrics
- Relative change in tokens, cost, and quality
- Quality per token and quality per unit cost
- Cache hit / escalation / tool-round stats when relevant
- Conditions under which the result holds
- Limitations and threats to validity

## Tools and Automation

- Prefer provider token counting and usage fields over estimates.
- Log full prompts and responses (with PII handling) for later analysis.
- Automate evaluation pipelines.
- Store results with versioned prompts, router configs, and code for reproducibility.
- Alert on p95 $ / task and thinking-token spikes after deploys.

## Case Studies

Case studies serve as evidence that techniques work (or do not) under specific conditions, and as templates for how to structure measurements.

Each case study must follow the methodology above.

### Template

Every case study should include:

1. **Task description** — what the system is trying to achieve.
2. **Baseline approach** — how it was implemented before optimization.
3. **Baseline measurements** — tokens by class, quality metrics, cost, latency.
4. **Changes applied** — specific techniques from other documents.
5. **Optimized measurements** — same metrics.
6. **Analysis** — why the change worked or failed, trade-offs observed.
7. **Reproducibility notes** — workload, models, versions, date, pricing snapshot.

### Planned / Desired Case Studies

- Retrieval-augmented generation with context compression and position engineering
- Multi-turn agent with memory, tool use, and step budgets
- High-volume classification pipeline with model cascade
- Code generation with structured output (retry rate before/after)
- Customer support bot with history condensation + prefix caching
- Reasoning effort sweep (low/medium/high) on a fixed hard-task set

Contributions should replace this placeholder with actual data following the template.

## Relationship to Other Documents

All technique documents (prompt-engineering, context-engineering, routing, caching, etc.) must reference this methodology when making claims.
