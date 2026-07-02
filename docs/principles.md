# Principles

This document defines the core principles of LLM efficiency work.

All other documentation in this repository builds on these principles.

## Core Principle

> Maximize quality per token.

The objective is not to minimize tokens in isolation.  
The objective is to produce the highest possible output quality for a given token budget, or equivalently, to reach a target quality level with the fewest tokens.

Quality is defined relative to the task: correctness, completeness, relevance, structure, safety, or other measurable attributes as appropriate.

## Why Token Efficiency Matters

Token count affects three primary dimensions:

- **Cost** — Most providers charge per token. Reductions scale linearly with volume.
- **Latency** — Larger inputs and outputs increase time-to-first-token and total generation time.
- **Capability Limits** — Context windows are finite. Excess tokens displace useful information and increase the risk of truncation or degraded reasoning.

These effects compound in production systems that process many requests.

## Token Accounting

Before optimizing, establish clear accounting.

### What Counts as a Token

- Input tokens (prompt + retrieved context + tool outputs + conversation history)
- Output tokens (final response + intermediate reasoning if visible)
- Tokens used in tool calls and their results
- Tokens in cached vs. non-cached requests (when caching is available)

### Measurement

Measure tokens using the tokenizer of the target model when possible.  
Approximations (e.g., 4 characters ≈ 1 token for English) are acceptable only for rough estimates and must be labeled as such.

### Baseline

Always record the token usage of the unoptimized version under realistic conditions before claiming improvement.

## Decision Framework

Apply the following questions to any proposed change:

1. **Why does this matter?**  
   Does the change address cost, latency, or capability limits in a measurable way?

2. **When should it be used?**  
   Under what task characteristics, scale, or constraints is the technique appropriate?

3. **When should it NOT be used?**  
   Identify conditions where the technique harms quality, increases complexity without benefit, or violates constraints.

4. **What are the trade-offs?**  
   Document effects on quality, development time, maintainability, and observability.

5. **What are common mistakes?**  
   List frequent misapplications and their symptoms.

Only techniques that can answer these questions with evidence or clear reasoning belong in this repository.

## Quality Definition

Quality must be defined before optimization.

### Explicit Criteria

For any task, specify the minimum acceptable quality attributes. Examples:

- Factual correctness on a known set of test cases
- Coverage of required sections or data points
- Adherence to output schema
- Absence of prohibited content

### Proxy Metrics

When direct quality measurement is expensive, use cheaper proxies (e.g., length of correct answer, presence of key phrases) only if their correlation with true quality has been validated for the task.

## Anti-Patterns

These patterns reliably reduce quality per token.

### Verbose Prompting

Including lengthy instructions, repeated constraints, or narrative framing that does not improve output.

**Bad example:**
```
You are a world-class expert with 20 years of experience in technical writing and software engineering. Your job is to carefully, thoughtfully, and thoroughly analyze the following request. Please make sure to consider all possible angles, think step by step, and produce the absolute best possible answer you can. Here is the request: ...
```

**Reasoning:** The added text consumes tokens without measurably improving adherence or quality on most models.

**Best practice:** Use the shortest instruction that reliably produces the required behavior. Test incremental additions.

### Unnecessary Context

Providing entire documents, chat histories, or retrieved passages when only a small relevant portion is needed.

**Good practice:** Extract or summarize the minimal sufficient context before inclusion.

### Redundant Output Instructions

Repeating output format requirements in multiple places or asking the model to "make sure" to follow rules it already follows reliably.

### Optimizing Without Measurement

Changing prompts based on single anecdotal examples without tracking token counts and quality across a representative set.

## Trade-off Categories

| Category              | Typical Effect of Aggressive Token Reduction | Mitigation Approach                  |
|-----------------------|----------------------------------------------|--------------------------------------|
| Output completeness   | Missing edge cases or required sections      | Explicit checklists or schemas       |
| Reasoning depth       | Shallower chain-of-thought                   | Selective use of structured reasoning |
| Model compliance      | Increased format errors                      | Stronger schema validation           |
| Maintainability       | Opaque, brittle prompts                      | Version prompts and test cases       |

## Scope of This Repository

This repository documents techniques that are:

- Technically explainable
- Reproducible across at least several major models
- Evaluated against explicit quality criteria

It deliberately excludes:

- Model-specific "magic words" without generalizable mechanism
- Techniques whose primary evidence is marketing claims
- Purely aesthetic or motivational advice

## Relationship to Other Documents

- [prompt-engineering.md](prompt-engineering.md) applies these principles to prompt construction.
- [context-engineering.md](context-engineering.md) applies them to retrieval and context assembly.
- [benchmarking.md](benchmarking.md) defines how to measure quality and tokens consistently.
- Other documents reference this one for definitions and decision criteria.

Changes to this document require corresponding review of dependent sections.
