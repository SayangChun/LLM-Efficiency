# Context Engineering

This document applies the principles in [principles.md](principles.md) to the selection, assembly, and compression of context provided to a model.

## Scope

Context engineering covers:
- What information to include in the prompt beyond the core instruction.
- Retrieval, summarization, and filtering of external data.
- Management of conversation history and prior state.
- Compression and restructuring of context.

It excludes pure instruction design (see [prompt-engineering.md](prompt-engineering.md)) and long-term memory architectures (see [memory.md](memory.md)).

## Why Context Matters

Most token waste in production LLM systems comes from context, not instructions.

Common sources of excess context:
- Full documents instead of relevant excerpts
- Entire chat histories
- Unfiltered retrieval results
- Redundant or overlapping information
- Verbose tool outputs
- Tool definitions and memory blobs that are rarely used

## Decision Framework

Apply the questions from [principles.md](principles.md) to every piece of context:

- Does including this improve quality enough to justify the tokens?
- Is there a smaller subset that achieves the same result?
- When does more context degrade performance?
- Where in the prompt should high-signal content be placed?

## Patterns: Write, Select, Compress, Isolate

A practical way to organize context work:

| Pattern | Intent | Examples |
|---------|--------|----------|
| **Write** | Persist state outside the window | Memory stores, scratchpads, tickets |
| **Select** | Load only what the current step needs | Top-k retrieval, tool subset, progressive disclosure |
| **Compress** | Shrink accumulated text | Summaries, structured facts, prompt compression |
| **Isolate** | Prevent one stream from polluting another | Sub-agents with private context; separate system vs user blocks |

## Core Techniques

### Relevance Filtering

Include only information that is likely to affect the output for the current query.

**Why it matters:** Irrelevant context increases noise, raises token count, and can distract the model.

**Good example:**
```
Previous order details (relevant items only):
- Order #4821: 2x Widget A, shipped 2025-06-10
```

**Bad example:**
```
Full customer history:
[entire 50-message conversation, all past orders, support tickets, account notes, marketing preferences...]
```

**Reasoning:** The full history rarely improves the immediate task and often hurts focus.

**Best practice:**
- Extract the minimal sufficient subset before insertion.
- Use retrieval systems that return ranked, top-k results with relevance scores.
- Re-rank or filter results with a cheaper model or heuristic when possible.

### Summarization Before Inclusion

Compress long source material into a shorter representation that preserves task-critical facts.

**Why it matters:** Summaries can retain necessary information at a fraction of the token cost.

**When to use:** Long documents, logs, or histories where only high-level facts or specific entities matter.

**When NOT to use:** When fine-grained wording, exact quotes, or legal precision is required.

**Good example:**
```
Summary of the 40-page requirements document (key constraints only):
- Must support 10k concurrent users
- Latency SLO: p99 < 200ms for read paths
- Data residency: EU only
```

**Bad example:**
```
Here is the full 40-page requirements document:
[paste entire document]
```

**Best practice:**
- Define what "key" means for the task (entities, numbers, constraints, decisions).
- Validate that the summary preserves necessary information on a test set.
- Prefer extractive or structured summaries over free-form when precision matters.

### History Truncation and Condensation

Limit conversation history to recent or relevant turns.

**Why it matters:** Full histories grow linearly and quickly dominate token usage.

**Techniques:**
- Keep only the last N turns.
- Summarize older segments.
- Keep only turns that contain decisions, facts, or user preferences relevant to the current query.
- Use sliding windows with importance scoring.

**Good example:**
```
Recent context (last 3 turns):
User: Book a flight to Tokyo.
Assistant: What dates?
User: June 15-22.

Summary of earlier discussion: User prefers economy, has no checked bags, and is a member of the airline loyalty program.
```

**Bad example:**
```
[entire 30-turn conversation history pasted verbatim]
```

**Best practice:**
- Make truncation and summarization policy explicit and versioned.
- Test quality impact of different history lengths.

### Structured Context

Format context so that the model can parse it with minimal tokens and ambiguity.

**Examples:**
- Use bullet lists or key-value pairs instead of prose paragraphs when possible.
- Use consistent labels (e.g., "Customer ID:", "Issue:").
- Separate sections with clear delimiters.

**Why it matters:** Structured context is often shorter and reduces misinterpretation.

### Position Engineering (Lost in the Middle)

Many models use information at the **beginning and end** of long inputs more reliably than content buried in the middle (U-shaped performance). Larger advertised context windows do not remove this effect.

**Why it matters:** The same tokens yield higher quality when high-signal material is placed where attention is stronger—and you avoid paying for middle bulk the model underuses.

**Best practice:**
- Put critical instructions and the current user question at the edges (e.g., system prefix + query at the end).
- After retrieval, **re-rank** so the most relevant chunks are first and/or last—not a long middle dump ordered by arbitrary id.
- Prefer fewer strong chunks over many weak ones; mid-context noise is both costly and harmful.
- Do not assume “fits in the window” means “usable at full quality.” Measure with position-controlled probes (needle-in-haystack style) on your stack.

**When NOT to over-optimize placement:** Short prompts where the entire input fits in a small window and ablation shows no position effect.

### Prompt Compression

Reduce token count of long prompts or retrieved context with algorithms that drop low-information tokens or rewrite densely (e.g., small-model / classifier compressors in the LLMLingua family, extractive scorers, or task-specific summarizers).

**Why it matters:** Can cut large fractions of prompt tokens when few-shot demos, RAG bundles, or logs are verbose—if validated on your task.

**When to use:** Long, repetitive, or noisy context where human-readable intermediate text is optional.

**When NOT to use:** Legal/medical wording that must be exact; when compression latency or quality loss exceeds savings; when provider prefix caching already makes the stable long prefix cheap to re-read.

**Best practice:**
- Treat compression ratio as a hyperparameter; sweep quality vs tokens.
- Prefer methods that keep instructions and entities intact before compressing demos or logs.
- Log both pre- and post-compression token counts.

### Progressive Disclosure

Load context and tools **on demand** instead of upfront.

**Examples:**
- Start with a short tool list; fetch full schemas only for tools the router selected.
- Load memory facts only after intent classification.
- Multi-step agents: each step receives only the artifacts it needs.

**Why it matters:** Avoids paying every turn for capabilities used rarely. See [tool-calling.md](tool-calling.md) and [memory.md](memory.md).

### Deduplication and Overlap Removal

Remove repeated information across retrieved chunks, history, and instructions.

**Why it matters:** Duplicates multiply token cost with zero additional value.

**Best practice:**
- Normalize and deduplicate before assembly.
- When using retrieval, prefer diverse results over near-duplicates (MMR or similar).

## Common Mistakes

### "Just in case" Context

Including everything that might possibly be relevant.

**Effect:** High token cost, lower signal-to-noise ratio, increased risk of the model focusing on the wrong details.

**Fix:** Define explicit relevance criteria for the task.

### Full Document Retrieval Without Chunking or Filtering

Passing entire long documents because "the model can find what it needs."

**Effect:** Wastes tokens and often leads to worse performance than well-filtered excerpts—especially when key facts sit in the middle of the paste.

### Unbounded History Growth

Allowing conversation context to grow without limit or policy.

**Effect:** Eventually hits context limits or degrades quality due to dilution.

### Ignoring Token Cost of Retrieved Metadata

Including titles, URLs, scores, timestamps, and full provenance for every retrieved item.

**Fix:** Include only metadata that the model actually needs to use.

### Trusting Advertised Context Length Alone

Shipping 100K+ token prompts because the model card says the window is large enough.

**Effect:** Higher cost/latency and possible quality drop without positional care and relevance filtering.

## Trade-offs

| Technique                  | Token Reduction Potential | Quality Risk                     | Implementation Cost | Notes |
|----------------------------|---------------------------|----------------------------------|---------------------|-------|
| Relevance filtering        | High                      | Medium (if over-filtered)        | Medium              | Highest leverage |
| Summarization              | High                      | Medium (loss of detail)          | Medium              | Validate summaries |
| History truncation         | High (over time)          | Low to medium                    | Low                 | Policy must be tested |
| Position engineering       | None (reorder only)       | Low                              | Low                 | Free quality win when it applies |
| Prompt compression         | High                      | Medium                           | Medium              | Validate on task |
| Progressive disclosure     | High on agents            | Medium (missing tools/facts)     | Medium              | Pair with good routers |
| Structured formatting      | Medium                    | Low                              | Low                 | Almost always beneficial |
| Deduplication              | Medium                    | Low                              | Low                 | Cheap win |

## Measurement

- Track average context tokens per request.
- Break down by source (retrieval, history, system prompt, tool output).
- Measure quality with and without each context component using a representative test set.

See [measurement.md](measurement.md) for evaluation methods.

## Relationship to Other Documents

- [prompt-engineering.md](prompt-engineering.md) focuses on instructions.
- [memory.md](memory.md) addresses persistent state across sessions.
- [caching.md](caching.md) covers reusing prior computations and prefix layout.
- [routing.md](routing.md) decides which model receives the assembled context.
- [principles.md](principles.md) supplies the evaluation framework.
