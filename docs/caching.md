# Caching

This document covers strategies for avoiding repeated computation and token usage through caching.

## Scope

Caching includes:
- Provider **prompt / prefix caching** (exact prefix reuse)
- Application **response caching** and **semantic caching**
- **Tool result** caching
- Intermediate computation reuse
- Interaction with **batch / async** APIs (see [routing.md](routing.md))

It excludes one-off prompt wording changes (see [prompt-engineering.md](prompt-engineering.md)).

## Why Caching Matters

Many LLM workloads contain high repetition:
- System prompts and tool schemas
- Large retrieved document sets
- Common user questions
- Tool results for stable data

Recomputing these on every request wastes tokens, money, and prefill latency. On major providers, **cached input** is often priced at a large discount versus fresh input (order-of-magnitude: roughly 50–90% cheaper on cache *reads*, depending on vendor and model). Exact rates change; always check current pricing tables.

## Provider Prompt / Prefix Caching

### How it typically works

Most production APIs cache **exact token prefixes** of the request (system + tools + static context), not free-form fuzzy matches:

1. A long enough stable prefix is written to a short-lived cache (or automatic KV reuse).
2. Later requests that share that **byte/token-identical** prefix pay a reduced rate for the cached portion and often get lower TTFT.
3. Any change early in the prefix invalidates reuse from that point onward.

**Common operational facts (verify against current provider docs):**

| Concern | Typical pattern |
|---------|-----------------|
| Activation | Automatic on some platforms; explicit `cache_control` (or equivalent) on others |
| Minimum size | Often on the order of ~1K+ tokens before caching applies; shorter prompts may silently skip cache |
| Match rule | Exact prefix identity; single-token drift near the start causes a miss |
| TTL | Short ephemeral windows (commonly minutes); some vendors offer longer TTL at higher **write** cost |
| Write vs read | Cache **reads** are discounted; **writes** may cost at or above base input price |
| Multimodal / tools | Images and tool definitions usually must match exactly as part of the prefix |

Do not hard-code discount percentages into product SLAs without linking them to a dated pricing source.

### Layout for high hit rate

**Best practice:**

1. Put **stable, high-token content first**: system instructions, static policies, tool schemas, large shared documents.
2. Put **variable content last**: user message, request IDs, timestamps, per-user personalization.
3. Avoid injecting clocks, random UUIDs, or per-request IDs into the prefix.
4. Prefer a small number of **versioned** static blobs over many slightly different system prompts.
5. Monitor `cache_read` / `cache_creation` (or equivalent) usage fields every deploy.

**Good structure (conceptual):**
```
[stable system instructions]
[stable tool schemas]
[stable reference corpus / long policy]
--- cache boundary ---
[user-specific memory, if any]
[current user message]
```

**Bad structure:**
```
[timestamp] [request_id] [user_id]
[system instructions]
[tools]
[user message]
```

### Explicit vs automatic caching

- **Automatic:** Keep the prefix stable; no API markers required. Still subject to min length and TTL.
- **Explicit breakpoints:** Mark which blocks are cacheable when the API requires it. Choose TTL tiers only when request spacing justifies higher write cost.

**When NOT to rely on provider prompt caching:**
- Prefixes shorter than the vendor minimum
- Highly personalized prompts with little shared prefix
- Workloads where every request mutates early context

## Semantic Caching

Cache responses for queries that are **semantically similar** to previous ones (application-level).

**Why it matters:** Catches paraphrases that exact prefix matching misses.

**Approaches:**
- Embedding similarity + cache lookup **before** calling the model
- Normalized query keys (lowercase, strip punctuation) for near-exact cases
- Cluster or hash query embeddings for fan-out control

**Trade-off:** Risk of serving stale or slightly incorrect answers.

**Best practice:**
- Use conservative similarity thresholds; log borderline hits for review.
- Include TTL and, where needed, **tenant / locale / model version** in the cache key.
- Fall back to the model when similarity is borderline, when the query is high stakes, or when tools/data may have changed.
- Measure false-hit rate with human or automated quality checks, not only hit rate.

## Response Caching for Deterministic Tasks

For tasks with identical inputs and no side effects, cache the full `(normalized input, model version, output)` tuple.

**Examples:**
- Classification with a fixed label set
- Extraction against a stable schema
- Formatting or pure transformation tasks

Include **model id and prompt version** in the key so upgrades do not silently reuse wrong answers.

## Tool Result Caching

Cache outputs of tools that are:
- Expensive to compute
- Deterministic given the same arguments
- Slow-changing (reference data, public APIs)

**Best practice:**
- Cache keys must capture all arguments that affect the result.
- Invalidate on known data updates or use short TTLs for live data.
- Return **compact** cached payloads to the model (see [tool-calling.md](tool-calling.md)).

## Batch and Offline Paths

When latency is not user-facing, batch or offline APIs often price tokens lower than interactive endpoints. Caching still applies: stable prefixes and repeated jobs amplify savings. See [routing.md](routing.md).

## Common Mistakes

### Caching Without Invalidation

Serving outdated answers indefinitely.

**Fix:** TTLs, versioned keys, or explicit invalidation hooks tied to data changes.

### Overly Aggressive Semantic Caching

Returning cached answers for meaningfully different queries.

**Effect:** Quality regressions that look like model failures.

### Ignoring Cache Overhead

Large embedding indexes and lookups that cost more than the tokens saved.

**Fix:** Measure net cost including infrastructure and engineering time.

### Cache-Hostile Prompt Assembly

Rebuilding system prompts with non-deterministic ordering, unsorted tool lists, or floating timestamps.

**Fix:** Canonical serialization of tools and context; freeze static sections.

### Counting Only Model Response Cache

Many systems waste more on repeated **tool** calls and **uncached long prefixes** than on duplicate final answers.

### Assuming Cache Hits Without Metrics

Never shipping `cache_read_tokens` / hit-rate dashboards. Treat silent misses as a production bug class.

## Trade-offs

| Technique             | Token / cost savings potential | Quality risk | Implementation complexity | Latency benefit |
|-----------------------|--------------------------------|--------------|---------------------------|-----------------|
| Provider prefix cache | Very high on shared prefixes   | Very low     | Low–medium                | High (prefill)  |
| Semantic caching      | High on FAQ-like traffic       | Medium       | Medium                    | High            |
| Exact response cache  | High on exact repeats          | Low          | Low                       | Very high       |
| Tool result caching   | High                           | Low–medium   | Medium                    | High            |

## Measurement

Track at minimum:
- Prefix cache **hit rate** and tokens saved (read vs write vs uncached)
- Semantic/response cache hit rate and **false hit** rate
- Net $ saved after cache infrastructure
- Quality delta: cached path vs fresh generation on a held-out sample

See [measurement.md](measurement.md).

## Relationship to Other Documents

- [tool-calling.md](tool-calling.md) discusses caching tool results and compact payloads.
- [memory.md](memory.md) can be combined with caching for persistent facts.
- [context-engineering.md](context-engineering.md) benefits from caching stable retrieved context.
- [routing.md](routing.md) covers batch discounts and model cascades that interact with cache design.
- [principles.md](principles.md) requires measuring actual quality impact of caching decisions.
