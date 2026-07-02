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

Output tokens are often more expensive than input tokens.

Unconstrained generation frequently produces:
- Excessive verbosity
- Repetition
- Filler explanations
- Content beyond what the application needs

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
- Combine with schema enforcement in the application (JSON mode, constrained decoding, or validation).
- Avoid asking the model to "also explain" inside structured outputs unless explanation is a required field.

### Early Termination and Stop Sequences

Use stop sequences or model-specific controls to halt generation when the task is complete.

**When to use:** When the desired output has a clear syntactic end (e.g., after a JSON object, after a code block, after a specific marker).

**Caution:** Overly aggressive stop sequences can truncate valid output.

### Decoding Parameters

Adjust parameters that influence output length:

- `max_tokens` / `max_output_tokens`: hard cap.
- Temperature, top_p, top_k: indirect effect on length via diversity.
- Presence and frequency penalties: can reduce repetition.

**Best practice:**
- Set `max_tokens` close to the expected output size rather than the model maximum.
- Measure the distribution of output lengths on a test set before choosing a cap.

### Post-Generation Truncation and Filtering

After generation, programmatically remove or shorten content that is not required.

**Examples:**
- Strip explanations after a structured answer.
- Truncate at the first complete sentence beyond a limit.
- Remove sections that fail validation.

**Why it matters:** Shifts token waste from the model to cheap post-processing.

**Trade-off:** May discard useful information if criteria are too strict.

## Common Mistakes

### Asking for "Concise" Without Definition

"Be concise" is interpreted differently by different models and on different days.

**Fix:** Specify length or required elements.

### Relying Only on Model to Stop

Some models continue generating after the useful answer unless explicitly stopped.

**Fix:** Use stop sequences or post-processing.

### Over-Constraining and Losing Quality

Aggressive length limits can cause the model to omit required information.

**Fix:** Measure quality at different length budgets.

## Trade-offs

| Approach                    | Output Token Reduction | Quality Risk | Latency Impact | Notes |
|-----------------------------|------------------------|--------------|----------------|-------|
| Explicit length constraints | High                   | Medium       | Low            | High leverage |
| Structured output           | Medium to High         | Low          | Low            | Improves parseability |
| Hard max_tokens             | High (when hit)        | Medium       | Positive       | Can cause truncation |
| Post-generation filtering   | High                   | Low to Medium| Positive       | Cheap and effective |
| Decoding parameter tuning   | Low to Medium          | Variable     | Variable       | Task-dependent |

## Measurement

Track:
- Average and p95 output tokens per request type.
- Quality at different output budgets.
- Frequency and impact of truncation.

See [benchmarking.md](benchmarking.md) for methodology.

## Relationship to Other Documents

- [prompt-engineering.md](prompt-engineering.md) covers how to request outputs.
- [context-engineering.md](context-engineering.md) covers input-side reduction.
- [principles.md](principles.md) defines the quality-per-token evaluation approach.
