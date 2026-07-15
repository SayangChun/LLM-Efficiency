# Tool Calling

This document covers efficiency considerations specific to tool use and function calling.

## Scope

Tool calling includes:
- Deciding when to call tools
- Designing tool schemas and descriptions
- Handling tool results
- Minimizing tokens in tool invocations and responses

It excludes general prompt and context techniques.

## Why Tool Efficiency Matters

Tool calls add both input and output tokens:
- Tool definitions in the prompt
- The model's decision to call a tool (and arguments)
- Tool results returned to the model
- Subsequent reasoning that incorporates results

Poorly designed tool systems can dramatically increase token usage per task.

## Core Techniques

### Minimal Tool Definitions

Include only the tools relevant to the current task or keep definitions compact.

**Good practice:**
- Use short, precise descriptions (name + one-line purpose + required params).
- Omit optional parameters the model does not need to consider.
- Dynamically provide only a subset of tools when the full set is large (**progressive disclosure**).
- Keep tool list order and serialization **stable** so provider prefix caches can hit ([caching.md](caching.md)).

**Bad example:**
```
Provide 30 tool definitions with lengthy docstrings for every request, even when only 2 are applicable.
```

**Why progressive disclosure matters:** Tool schemas sit in the input on every turn of an agent loop. A large catalog can dominate tokens before any useful work happens.

### Selective Tool Invocation

Only call tools when the benefit to quality justifies the added tokens and latency.

**When NOT to use tools:**
- Simple questions the model can answer from its knowledge or provided context.
- Tasks where hallucination risk is acceptable and verification cost is high.

**Best practice:**
- Explicitly instruct the model on when *not* to call tools.
- Use cheaper routing or classification before invoking heavy tools ([routing.md](routing.md)).
- Cap tool rounds per task; each round re-sends history + definitions + results.

### Compact Tool Results

Return only the information the model needs from a tool, not the full raw response.

**Good example:**
```
Tool result (filtered):
{"price": 42.50, "in_stock": true}
```

**Bad example:**
```
Tool result (raw):
{ full API response with 200 fields, nested objects, logs, metadata, pagination info... }
```

**Best practice:**
- Filter and project results server-side before sending to the model.
- Summarize large results (lists, documents) when the model only needs aggregates or top items.

### Parallel vs Sequential Calls

When multiple independent tool calls are needed, issue them in parallel when supported.

**Why it matters:** Reduces total latency and can reduce intermediate reasoning tokens.

### Caching Tool Results

Cache results of deterministic, expensive, or frequently repeated tool calls.

See [caching.md](caching.md) for details.

## Common Mistakes

### Overly Verbose Tool Schemas

Including long descriptions, many examples, or redundant parameter documentation.

**Effect:** Every request pays for the schema even when the tool is not called.

### Returning Unfiltered Tool Output

Pasting entire database dumps, log files, or API responses.

**Effect:** Massive token inflation and context pollution.

### Requiring Tools for Everything

Designing agents that must call tools even for trivial operations.

**Fix:** Allow direct answers when sufficient.

### Ignoring Tool Result Size in Cost Calculations

Focusing only on prompt tokens while tool results dominate usage.

### Unbounded Agent Loops

Allowing unlimited tool rounds without a token or step budget.

**Fix:** Max steps, max tools tokens, and explicit stop conditions.

## Trade-offs

| Technique                | Token Impact                     | Quality / Capability Impact | Complexity | Notes |
|--------------------------|----------------------------------|-----------------------------|------------|-------|
| Minimal tool definitions | Reduction in system prompt       | Low risk if descriptions remain clear | Low | High leverage |
| Progressive tool loading | Large on multi-tool agents       | Medium if router misses     | Medium | Pair with intent routing |
| Compact tool results     | Large reduction                  | Low if filtering is correct | Medium | Very important |
| Selective invocation     | Large reduction                  | Can reduce quality if over-applied | Low | Requires good routing |
| Parallel calls           | Minor (fewer reasoning steps)    | Positive (lower latency)    | Low | Use when supported |
| Caching results          | High reduction on cache hits     | Neutral                     | Medium | See caching.md |

## Measurement

- Track tokens per tool call (definition + invocation + result).
- Measure end-to-end quality and cost for tasks with and without specific tools.
- Monitor how often tools are called unnecessarily.

See [measurement.md](measurement.md).

## Relationship to Other Documents

- [context-engineering.md](context-engineering.md) covers how to handle tool results as context and progressive disclosure.
- [caching.md](caching.md) discusses caching of tool outputs and stable prefixes.
- [routing.md](routing.md) covers cheap routers before heavy tool agents.
- [principles.md](principles.md) supplies the evaluation framework.
