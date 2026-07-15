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

- **Cost** — Most providers charge per token. Output tokens are often several times more expensive than input tokens; cached input is typically much cheaper than fresh input. Reductions scale with volume and with price tier.
- **Latency** — Larger inputs increase prefill time; larger outputs increase decode time. Reasoning / thinking tokens add hidden generation cost and delay.
- **Capability Limits** — Context windows are finite. Excess tokens displace useful information, increase the risk of truncation, and can degrade retrieval of mid-context content (see "lost in the middle" in [context-engineering.md](context-engineering.md)).

These effects compound in production systems that process many requests.

## Token Accounting

Before optimizing, establish clear accounting.

### What Counts as a Token

- **Input tokens** — prompt + retrieved context + tool outputs + conversation history + tool definitions
- **Output tokens** — final response visible to the user or downstream system
- **Reasoning / thinking tokens** — internal chain-of-thought produced by reasoning models (often billed as output or a separate line item; may be hidden from the client)
- **Tool-call tokens** — model-generated call arguments plus tool results re-injected as input
- **Cached vs non-cached input** — when prompt/context caching is available, cache writes, cache reads, and uncached tokens must be tracked separately (prices and TTLs differ by provider)

### Cost asymmetry (do not treat all tokens as equal)

When converting tokens to money or to an efficiency score:

1. Weight by **provider price tiers** (input / output / cache read / cache write / reasoning).
2. Prefer **cost per successful task** over raw total tokens when prices differ substantially.
3. Treat uncached long prefixes and high-effort reasoning as first-class cost centers.

Approximate character-to-token rules (e.g., ~4 characters ≈ 1 token for English) are only for rough estimates and must be labeled as such.

### Measurement

Measure tokens using the tokenizer of the target model when possible.  
Prefer provider usage fields in API responses (`input_tokens`, `output_tokens`, `cache_read_*`, reasoning/thinking counts) over local approximations.

### Baseline

Always record the token usage **and cost breakdown** of the unoptimized version under realistic conditions before claiming improvement.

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

### Always-On Maximum Reasoning

Routing every request to a high-effort reasoning model, or leaving thinking budgets unconstrained, when the task is classification, formatting, simple extraction, or already well-specified.

**Effect:** Large, often invisible token spend and latency with little quality gain.

**Best practice:** Default to the cheapest model and lowest reasoning effort that meets the quality bar; escalate only on hard or failed cases. See [routing.md](routing.md) and [output-control.md](output-control.md).

### Cache-Hostile Prompt Layout

Interleaving unstable content (timestamps, user IDs, random IDs) early in the prompt so that provider prefix caches rarely hit.

**Best practice:** Stable system instructions, schemas, and large static context first; variable user content last. See [caching.md](caching.md).

### Optimizing Without Measurement

Changing prompts based on single anecdotal examples without tracking token counts, cost tiers, and quality across a representative set.

## Trade-off Categories

| Category              | Typical Effect of Aggressive Token Reduction | Mitigation Approach                  |
|-----------------------|----------------------------------------------|--------------------------------------|
| Output completeness   | Missing edge cases or required sections      | Explicit checklists or schemas       |
| Reasoning depth       | Shallower chain-of-thought / thinking        | Task-gated reasoning effort budgets  |
| Model compliance      | Increased format errors                      | Constrained decoding / schema validation |
| Cache effectiveness   | Layout changes that break prefix reuse       | Stable prefixes; measure hit rate    |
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
- [output-control.md](output-control.md) covers length, structure, stop conditions, and thinking budgets.
- [routing.md](routing.md) covers model selection, cascades, and batch / async paths.
- [caching.md](caching.md) covers prompt, response, and tool result reuse.
- [measurement.md](measurement.md) defines how to measure quality, tokens, and cost consistently.
- Other documents reference this one for definitions and decision criteria.

Changes to this document require corresponding review of dependent sections.

## Appendix: Glossary

### Core Concepts

**Quality per token**
The primary objective: amount of useful output quality obtained per token consumed. Higher is better. When prices differ by tier, also report **quality per unit cost**. Used to evaluate trade-offs rather than minimizing tokens in isolation.

**Token**
The unit in which models process and price text. Exact definition depends on the model's tokenizer. Always measure with the target tokenizer or provider usage fields when making claims.

**Input tokens**
Tokens in the prompt sent to the model, including instructions, context, history, tool definitions, and tool results.

**Output tokens**
Tokens generated by the model in its visible response.

**Reasoning / thinking tokens**
Internal tokens used by reasoning-capable models before (or alongside) the final answer. Often billed; sometimes hidden from the application. Controlled via effort levels or token budgets on many APIs.

**Context**
All information provided to the model beyond the core instruction for the current request (retrieved documents, history, tool outputs, etc.).

**Context window**
The maximum number of tokens a model can process in a single request (input + output, with model-specific limits). Effective usable length for quality is often shorter than the advertised maximum.

### Techniques

**Prompt engineering**
Design of the instruction text to elicit desired behavior. See [prompt-engineering.md](prompt-engineering.md).

**Context engineering**
Selection, filtering, summarization, positioning, and structuring of information included in the prompt. See [context-engineering.md](context-engineering.md).

**Output control**
Techniques for constraining or post-processing model outputs (and thinking budgets) to reduce unnecessary tokens. See [output-control.md](output-control.md).

**Memory**
Persistent storage and selective retrieval of information across multiple interactions. See [memory.md](memory.md).

**Tool calling**
Use of external functions or APIs by the model, including schema design and result handling. See [tool-calling.md](tool-calling.md).

**Caching**
Reuse of prior computations (prompt prefixes, responses, tool results) to avoid repeated token usage. See [caching.md](caching.md).

**Model routing / cascade**
Sending each request to the cheapest model or path that meets quality requirements, with escalation on hard cases. See [routing.md](routing.md).

**Prompt compression**
Algorithmic reduction of prompt length (extractive, abstractive, or token-level) while preserving task-critical information. See [context-engineering.md](context-engineering.md).

### Measurement

**Baseline**
The unoptimized version of a system against which improvements are compared.

**Workload**
A defined, representative set of tasks used for benchmarking.

**Quality metric**
An explicit, measurable definition of desired output properties for a task (correctness, completeness, format compliance, etc.).

**p95 / percentile metrics**
Values below which 95% of observations fall. Used to understand tail behavior in token usage, cost, and latency.

**Cache hit rate**
Share of eligible requests (or tokens) served from cache. Track separately for prompt-prefix cache vs application-level response/semantic cache.

### Other Terms

**RAG (Retrieval-Augmented Generation)**
A pattern where external information is retrieved and inserted into the prompt at generation time.

**Few-shot / zero-shot**
Providing examples (few-shot) or no examples (zero-shot) in the prompt to guide behavior.

**Stop sequence**
A string that, when generated, causes the model to stop producing further tokens.

**Schema enforcement / constrained decoding**
Requiring the model to produce output that matches a predefined structure (JSON Schema, grammar, etc.) via provider structured-output modes, constrained decoding, instructions, or post-validation.

**Lost in the middle**
Empirical pattern: many models use beginning and end of long contexts more reliably than the middle. Placement of high-signal content therefore affects quality per token.
