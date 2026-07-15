# Memory

This document addresses efficient management of information that persists across multiple interactions or sessions.

## Scope

Memory covers:
- Storage and retrieval of user preferences, facts, and history.
- Long-term context that exceeds single-prompt limits.
- Mechanisms for updating, forgetting, or versioning remembered information.

It excludes short-term conversation history within one context window (see [context-engineering.md](context-engineering.md)).

## Why Memory Efficiency Matters

Naive memory approaches either:
- Stuff everything into every prompt (high token cost), or
- Forget important information (quality loss).

Effective memory systems must balance recall quality against token and storage cost.

## Core Principles

Apply the same decision framework as [principles.md](principles.md):

- Only remember what improves future quality enough to justify the cost.
- Prefer compact representations.
- Make retrieval selective.

## Techniques

### Explicit Fact Extraction

Extract discrete, queryable facts instead of storing raw conversation text.

**Good example:**
```
Stored facts:
- User prefers dark mode
- User is based in UTC+8
- User has requested Python examples in the past
```

**Bad example:**
```
Store the full transcript of every conversation.
```

**Best practice:**
- Define a schema for remembered facts.
- Extract facts with a separate, cheaper pass when possible.

### Retrieval-Only Memory

Store facts externally and retrieve only those relevant to the current query.

**Why it matters:** Avoids paying for all memories on every request.

**Implementation options:**
- Vector similarity search
- Keyword or metadata filtering
- Rule-based or agentic retrieval
- Two-stage: cheap intent filter, then fetch facts

**Best practice:**
- Limit retrieved memories to a small top-k.
- Include only the fact, not the full provenance, unless provenance is needed.
- Prefer structured fields (`key: value`) over narrative paragraphs for denser tokens.
- Do not inject the full memory store into the system prompt “for cache warmth” unless it is truly stable and cache-read pricing justifies it ([caching.md](caching.md)).

### Summarized or Compressed Memory

Maintain running summaries of long-term history instead of raw logs.

**Trade-off:** Loss of detail vs. large token savings.

**Best practice:**
- Keep both a compact summary and a small set of high-value raw excerpts.
- Re-summarize periodically as new information arrives.

### Forgetting and Decay

Actively remove or deprioritize stale or low-value information.

**Why it matters:** Prevents unbounded growth and reduces noise.

**Approaches:**
- Time-based decay
- Access-frequency based retention
- Explicit user or system deletion

## Common Mistakes

### "Remember Everything"

Treating all past interactions as equally important.

**Effect:** Context bloat and eventual quality degradation.

### Re-injecting Full Memory Every Turn

Including the entire memory store in every prompt.

**Fix:** Use selective retrieval.

### Lack of Update Semantics

Never correcting or superseding outdated facts.

**Effect:** Conflicting information in context.

**Fix:** Store facts with timestamps or versions and resolve conflicts at retrieval time.

## Trade-offs

| Technique                | Token Cost per Turn | Recall Quality | Storage & Complexity | Notes |
|--------------------------|---------------------|----------------|----------------------|-------|
| Full history injection   | Very high           | High (short term) | Low                | Unsustainable |
| Fact extraction + retrieval | Low to medium     | Medium to high | Medium               | Recommended baseline |
| Summarization            | Low                 | Medium         | Low to medium        | Good for very long histories |
| No memory                | None                | None           | None                 | Acceptable for stateless tasks |

## Measurement

- Track average memory tokens added per request.
- Measure task quality with and without memory components.
- Monitor memory store size growth over time.

See [measurement.md](measurement.md).

## Relationship to Other Documents

- [context-engineering.md](context-engineering.md) covers short-term history and progressive disclosure.
- [tool-calling.md](tool-calling.md) may be used to implement memory retrieval.
- [caching.md](caching.md) can complement memory for repeated facts.
- [routing.md](routing.md) can decide when memory lookup is worth a model call.
- [principles.md](principles.md) provides the overarching evaluation criteria.
