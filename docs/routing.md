# Model Routing and System Paths

This document covers **which model and execution path** handles a request. Routing often dominates cost more than micro-optimizing a single prompt.

## Scope

- Model selection and **cascades** (cheap first, escalate on need)
- Reasoning vs non-reasoning model choice
- Batch / async vs interactive endpoints
- Simple classifiers and rules that avoid an LLM entirely

It excludes prompt wording (see [prompt-engineering.md](prompt-engineering.md)) and provider prefix cache layout (see [caching.md](caching.md)).

## Why Routing Matters

Token price and capability vary by **orders of magnitude** across models on the same provider, and further across providers. Sending every request to the strongest reasoning model maximizes spend and latency while rarely maximizing **quality per token**.

A routing layer answers: *What is the cheapest path that still meets the task’s quality bar?*

## Core Techniques

### Capability Tiers

Define a small set of tiers, for example:

| Tier | Typical use | Cost / latency profile |
|------|-------------|------------------------|
| Rules / regex / cache hit | Deterministic FAQs, format checks | Near zero model cost |
| Small / flash model | Classification, extraction, routing, simple chat | Low |
| Default mid-tier model | Most generation and tool use | Medium |
| Reasoning / high-effort | Hard multi-step problems, formal proofs, deep debugging | High (often dominated by thinking tokens) |

**Best practice:**
- Encode the tier map in config, not in ad-hoc conditionals scattered across services.
- Version the map with the same discipline as prompts.
- Log `chosen_tier`, `escalated`, and final quality outcomes.

### Cascade (Escalate on Failure or Uncertainty)

1. Try a cheap path.
2. Score confidence (model self-report only if calibrated; prefer validators, schema checks, unit tests, or a small judge).
3. Escalate only when the cheap path fails validation or falls below threshold.

**Good example:**
```
classify intent with small model
→ if intent in {refund, cancel} and entities complete: handle with template + tools
→ else: mid-tier generative model
→ if still invalid JSON or failed business rules: reasoning model with low→medium effort
```

**Bad example:**
```
always call the largest reasoning model with maximum effort
```

**When NOT to cascade:**
- Single-digit QPS where engineering cost exceeds savings
- Tasks where validation is impossible and errors are high cost (prefer one strong model + human review)
- Hard real-time paths where multi-hop latency breaks SLOs (prefer one model sized for the SLO)

### Reasoning Models: Route by Task Hardness

Reasoning models spend **thinking tokens** that may not appear in the user-visible answer but still appear on the bill. See [output-control.md](output-control.md) for effort / budget controls.

**Use reasoning when:**
- Ablations show clear quality gains on multi-step logic, math, planning, or complex tool policies
- The task fails quality gates on non-reasoning models

**Avoid as default when:**
- Labels, short extractions, rewrites, or template fills already work
- You lack a budget or effort cap (runaway thinking tokens)

### Non-LLM Shortcuts

Before any model call, consider:
- Exact or semantic **response cache** ([caching.md](caching.md))
- Deterministic business rules
- Classical ML classifiers for high-volume intents

Every avoided LLM call is 100% token reduction on that path.

### Batch and Async Endpoints

When the user is not waiting:
- Prefer provider **batch** or offline APIs when they offer lower unit prices (commonly on the order of tens of percent off interactive rates; verify current pricing).
- Combine with stable prefixes so prompt caching and batch discounts stack.
- Still measure quality; batch paths should use the same prompts and evals as online when possible.

### Speculative and Parallel Strategies (Advanced)

Where infrastructure allows:
- **Speculative execution:** draft with a small model, verify with a large one (latency optimization; token impact depends on accept rate).
- **Shadow traffic:** run a cheaper model in shadow and compare quality before cutover.

Document assumptions; these are systems techniques, not prompt tricks.

## Common Mistakes

### Prestige Routing

Choosing the newest flagship model because it is new, without a quality delta on the workload.

### Unbounded Escalation Chains

Five model calls per user message with no early exit.

**Fix:** Cap escalations (e.g., max two model hops) and fail closed with a safe fallback.

### Routing on Uncalibrated Self-Confidence

Models saying “I am 90% sure” is not a reliable router feature unless you measured calibration on your data.

### Ignoring Thinking Tokens in Tier Cost Models

A “cheap” reasoning call with high effort can exceed a mid-tier non-reasoning call.

### Different Prompts per Tier Without Shared Evals

Each tier drifts. Keep a shared workload and quality metrics ([measurement.md](measurement.md)).

## Trade-offs

| Technique | Cost reduction potential | Quality risk | Complexity | Notes |
|-----------|--------------------------|--------------|------------|-------|
| Cache / rules first | Very high on repeat traffic | Low if scoped well | Low–medium | Do this first |
| Small→large cascade | High | Medium (router errors) | Medium | Needs validators |
| Default mid-tier only | Medium | Low | Low | Simple baseline |
| Always max reasoning | Negative (cost ↑) | Low on hard tasks | Low | Rarely optimal |
| Batch / async | Medium (price tier) | Low | Low–medium | Latency trade-off |

## Measurement

For each tier and route decision, track:
- Volume share and **$/task**
- Token breakdown: input / output / reasoning / cache
- Escalation rate and validator fail rate
- Quality metrics vs a single-model baseline
- p95 latency by path

Report **quality per unit cost**, not only tokens.

See [measurement.md](measurement.md).

## Relationship to Other Documents

- [principles.md](principles.md) defines quality-per-token and cost asymmetry.
- [output-control.md](output-control.md) covers thinking budgets and length caps.
- [caching.md](caching.md) covers prefix and response reuse that should sit in front of routers.
- [tool-calling.md](tool-calling.md) interacts with multi-step agent cost.
- [measurement.md](measurement.md) defines evaluation methodology.
