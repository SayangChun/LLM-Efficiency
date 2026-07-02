# Caching

This document covers strategies for avoiding repeated computation and token usage through caching.

## Scope

Caching includes:
- Prompt caching (exact or semantic)
- Response caching
- Tool result caching
- Intermediate computation reuse

It excludes one-off prompt or context optimization.

## Why Caching Matters

Many LLM workloads contain high repetition:
- System prompts
- Retrieved documents
- Common user questions
- Tool results for stable data

Recomputing these on every request wastes tokens and money.

## Core Techniques

### Exact Prompt Caching

Some providers offer native prompt caching for long, repeated prefixes.

**Why it matters:** Can reduce cost and latency dramatically for the cached portion.

**Best practice:**
- Place stable, high-token content (system instructions, large retrieved context, tool schemas) at the beginning of the prompt.
- Keep the variable suffix small.
- Monitor cache hit rates.

**Limitation:** Only exact prefix matches are cached on most platforms.

### Semantic Caching

Cache responses for queries that are semantically similar to previous ones.

**Why it matters:** Catches paraphrases and minor variations that exact matching misses.

**Approaches:**
- Embedding similarity + cache lookup before calling the model.
- Clustering or hashing of query embeddings.

**Trade-off:** Risk of serving stale or slightly incorrect answers.

**Best practice:**
- Use conservative similarity thresholds.
- Include cache freshness / TTL.
- Fall back to the model when similarity is borderline or when the query has high stakes.

### Response Caching for Deterministic Tasks

For tasks with identical inputs and no side effects, cache the full (input, output) pair.

**Examples:**
- Classification with fixed label set
- Extraction against a stable schema
- Formatting or transformation tasks

### Tool Result Caching

Cache outputs of tools that are:
- Expensive to compute
- Deterministic given the same arguments
- Slow-changing (reference data, public APIs)

**Best practice:**
- Include cache keys that capture relevant arguments.
- Invalidate on known data updates.

## Common Mistakes

### Caching Without Invalidation Strategy

Serving outdated answers indefinitely.

**Fix:** Use TTLs, versioned keys, or explicit invalidation hooks.

### Overly Aggressive Semantic Caching

Returning cached answers for meaningfully different queries.

**Effect:** Quality degradation that is hard to detect.

### Ignoring Cache Overhead

Maintaining large semantic caches with expensive embedding lookups that exceed the savings.

**Fix:** Measure net cost including cache infrastructure.

### Caching Only Model Responses While Ignoring Tool Costs

Many systems waste the most tokens on repeated tool calls.

## Trade-offs

| Technique             | Token Savings Potential | Quality Risk | Implementation Complexity | Latency Benefit |
|-----------------------|-------------------------|--------------|---------------------------|-----------------|
| Exact prompt caching  | Very high (prefix)      | Very low     | Low (provider-supported)  | High            |
| Semantic caching      | High                    | Medium       | Medium                    | High            |
| Response caching      | High (exact matches)    | Low          | Low                       | Very high       |
| Tool result caching   | High                    | Low          | Medium                    | High            |

## Measurement

- Track cache hit rate and token savings.
- Measure quality difference between cached and fresh responses.
- Monitor cache size, eviction, and infrastructure cost.

See [benchmarking.md](benchmarking.md).

## Relationship to Other Documents

- [tool-calling.md](tool-calling.md) discusses caching tool results.
- [memory.md](memory.md) can be combined with caching for persistent facts.
- [context-engineering.md](context-engineering.md) benefits from caching stable retrieved context.
- [principles.md](principles.md) requires measuring actual quality impact of caching decisions.
