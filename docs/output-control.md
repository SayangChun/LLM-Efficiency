# Output Control

This document covers techniques for shaping the length, structure, and termination of model outputs.

It focuses on reducing unnecessary output tokens while meeting task requirements.

## Scope

Output control includes:
- Output length constraints
- Stopping conditions and early termination
- Structured output enforcement
- Post-generation filtering and truncation
- Decoding parameter choices that affect token count

It excludes instruction design (see [prompt-engineering.md](prompt-engineering.md)) and context assembly.

## Why Output Control Matters

Output tokens are often **several times more expensive** than input tokens on major APIs. Reasoning / thinking tokens—when billed—behave like (or worse than) output cost and can dominate the bill without appearing in the user-visible answer.

Unconstrained generation frequently produces:
- Excessive verbosity
- Repetition
- Filler explanations
- Content beyond what the application needs
- Unbounded internal thinking on reasoning models

## Core Techniques

### Explicit Length and Scope Constraints

State the maximum length or required coverage explicitly.

**Good example:**
```
Summarize the article in at most 3 sentences. Include only the main claim and one supporting point.
```

**Bad example:**
```
Please provide a good summary.
```

**Reasoning:** Vague requests lead to highly variable output length.

**Best practice:**
- Use concrete units: sentences, bullet points, words, or characters.
- Pair with required content checklist when completeness matters.

### Structured Output Formats

Require outputs in a format that is easy to parse and contains only necessary fields.

**Good example:**
```
Return only this JSON object:
{ "summary": string, "key_entities": string[] }
```

**Best practice:**
- Prefer provider **structured output / JSON Schema / constrained decoding** when available; fall back to instruction + validation.
- Avoid asking the model to "also explain" inside structured outputs unless explanation is a required field.
- Track tokens spent on **invalid outputs and retries**—that is often the real cost of weak structure.

### Thinking Effort and Token Budgets

On reasoning-capable models, control how many internal tokens may be spent before the final answer.

**Why it matters:** Thinking tokens can multiply cost by several times relative to a direct answer. Without a budget, hard prompts may overthink; easy prompts may still spend more than needed if effort defaults are high.

**Controls (names vary by provider):**
- Discrete **effort** levels (e.g., low / medium / high)
- Explicit **budget_tokens** / max thinking tokens
- Adaptive modes that still need an upper bound for safety

**Best practice:**
- Default to the **lowest** effort that passes quality gates for each task class.
- Set a hard ceiling per request type; alert on hits.
- Do not combine unconstrained thinking with unconstrained `max_output_tokens`.
- Route easy traffic away from reasoning models entirely ([routing.md](routing.md)).

**When NOT to starve the budget:** Multi-step proofs, complex planning, or cases where ablations show quality collapse below a measured threshold.

### Early Termination and Stop Sequences

Use stop sequences or model-specific controls to halt generation when the task is complete.

**When to use:** When the desired output has a clear syntactic end (e.g., after a JSON object, after a code block, after a specific marker).

**Caution:** Overly aggressive stop sequences can truncate valid output.

### Decoding Parameters

Adjust parameters that influence output length:

- `max_tokens` / `max_output_tokens`: hard cap on visible (and sometimes total) generation.
- Temperature, top_p, top_k: indirect effect on length via diversity.
- Presence and frequency penalties: can reduce repetition.

**Best practice:**
- Set `max_tokens` close to the expected output size rather than the model maximum.
- Measure the distribution of output lengths on a test set before choosing a cap.
- For reasoning models, configure thinking budget **and** final-answer max tokens separately when the API allows.

### Post-Generation Truncation and Filtering

After generation, programmatically remove or shorten content that is not required.

**Examples:**
- Strip explanations after a structured answer.
- Truncate at the first complete sentence beyond a limit.
- Remove sections that fail validation.

**Why it matters:** Avoids shipping waste to clients; note that **provider billing still charges for tokens already generated**. Prefer preventing excess tokens (caps, structure, effort) over truncating after the fact for cost savings.

**Trade-off:** May discard useful information if criteria are too strict.

## Common Mistakes

### Asking for "Concise" Without Definition

"Be concise" is interpreted differently by different models and on different days.

**Fix:** Specify length or required elements.

### Relying Only on Model to Stop

Some models continue generating after the useful answer unless explicitly stopped.

**Fix:** Use stop sequences, structured output, or hard max tokens.

### Over-Constraining and Losing Quality

Aggressive length limits can cause the model to omit required information.

**Fix:** Measure quality at different length budgets.

### Max Reasoning Everywhere

Leaving effort at maximum for all endpoints.

**Fix:** Per-route defaults; escalate effort only after cheaper paths fail.

### Counting Only Visible Tokens

Ignoring thinking/reasoning usage fields when reporting cost.

**Fix:** Include all billed token classes in dashboards ([measurement.md](measurement.md)).

## Trade-offs

| Approach                    | Output / thinking reduction | Quality Risk | Latency Impact | Notes |
|-----------------------------|-----------------------------|--------------|----------------|-------|
| Explicit length constraints | High                        | Medium       | Low            | High leverage |
| Structured / constrained out| Medium to High              | Low          | Low            | Cuts retries |
| Thinking effort / budget    | High on reasoning models    | Medium       | Positive when lower | Task-gated |
| Hard max_tokens             | High (when hit)             | Medium       | Positive       | Can truncate |
| Post-generation filtering   | Client-side only            | Low to Medium| Positive       | Does not refund tokens |
| Decoding parameter tuning   | Low to Medium               | Variable     | Variable       | Task-dependent |

## Measurement

Track:
- Average and p95 output tokens per request type.
- Reasoning / thinking tokens when billed.
- Quality at different output and effort budgets.
- Frequency and impact of truncation.

See [measurement.md](measurement.md) for methodology.

## Relationship to Other Documents

- [prompt-engineering.md](prompt-engineering.md) covers how to request outputs.
- [context-engineering.md](context-engineering.md) covers input-side reduction.
- [routing.md](routing.md) covers when to use reasoning models at all.
- [principles.md](principles.md) defines the quality-per-token evaluation approach.
