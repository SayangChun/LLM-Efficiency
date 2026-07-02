# Prompt Engineering

This document applies the principles in [principles.md](principles.md) to the construction of prompts.

## Scope

Prompt engineering here refers to the design of the instruction and input text sent to a model for a single generation (or a short, explicit sequence of generations).

It does **not** cover:
- Retrieval or context assembly (see [context-engineering.md](context-engineering.md))
- Memory or state management across sessions (see [memory.md](memory.md))
- Tool and function calling mechanics (see [tool-calling.md](tool-calling.md))

## Decision Framework

For every prompt change, answer:

- Why does this matter?
- When should it be used?
- When should it NOT be used?
- What are the trade-offs?
- What are common mistakes?

See [principles.md](principles.md) for the full framework.

## Core Techniques

### Instruction Minimization

Use the shortest instruction that reliably achieves the required behavior.

**Why it matters:** Longer instructions consume tokens on every request without guaranteed quality return.

**When to use:** For tasks where the model already has strong priors or where format/schema enforcement is sufficient.

**When NOT to use:** When removing text measurably increases error rate or reduces output quality on a representative test set.

**Good example:**
```
Classify the sentiment of the following text as positive, negative, or neutral.
Respond with only the label.

Text: ...
```

**Bad example:**
```
You are an extremely experienced sentiment analysis expert with decades of training in linguistics, psychology, and computational analysis of human emotion. Your task is to carefully read the provided text, consider all possible nuances, cultural contexts, and subtle indicators of emotional valence, and then provide a single-word classification...
```

**Reasoning:** The second version adds many tokens while producing equivalent classification accuracy on most modern models for standard sentiment tasks.

**Best practice:**
- Start with the minimal instruction.
- Add constraints only when measurements show they improve quality.
- Prefer explicit output rules over narrative role descriptions.

### Output Schema Enforcement

Specify the exact output format required.

**Why it matters:** Reduces parsing errors and post-processing tokens. Improves consistency.

**When to use:** Whenever the downstream system expects structured data (JSON, YAML, markdown sections, etc.).

**Good example:**
```
Return only valid JSON matching this schema:
{
  "sentiment": "positive" | "negative" | "neutral",
  "confidence": 0.0 to 1.0
}
```

**Bad example:**
```
Please try to output something like JSON if possible, with the sentiment and how sure you are.
```

**Reasoning:** Vague instructions increase the probability of malformed output that requires additional tokens for repair or fallback.

**Best practice:**
- Provide the schema explicitly.
- State that no additional text should be included outside the schema.
- Validate outputs in the application layer; do not rely solely on the model.

### Structured Reasoning (When Beneficial)

Use explicit reasoning steps only when they improve final quality enough to justify the added output tokens.

**Why it matters:** Chain-of-thought and similar techniques increase output tokens significantly. The benefit is task-dependent.

**When to use:** Complex reasoning, multi-step logic, or when ablation shows quality gains that outweigh token cost.

**When NOT to use:** Simple classification, extraction, or formatting tasks where direct answers are reliable.

**Good example:**
```
Solve the problem step by step. After the reasoning, output only the final answer in this format:

Answer: <number>
```

**Bad example:**
```
Think step by step about everything. Explain your reasoning in detail before giving the answer.
```

**Reasoning:** The second version often produces long, unfocused reasoning that consumes tokens without improving answer accuracy on many tasks.

**Best practice:**
- Constrain reasoning length or structure when possible.
- Measure quality with and without reasoning steps on a held-out set.
- Consider hybrid approaches: use reasoning internally (if model supports hidden reasoning) or only for difficult cases.

### Constraint Placement

Place critical constraints near the end of the prompt or in a dedicated "Requirements" section.

**Why it matters:** Attention patterns in many models give more weight to later tokens.

**When to use:** When compliance with specific rules (format, length, forbidden content) is essential.

**Best practice:**
- List hard requirements as a bullet list or numbered list at the end.
- Avoid burying constraints inside long paragraphs.

### Role Descriptions

Use role or persona descriptions only when they produce measurable improvement.

**Why it matters:** Many models perform adequately with task instructions alone. Roles add tokens.

**When to use:** Domains with strong stylistic or domain-knowledge expectations (legal, medical, specific company voice) where testing confirms benefit.

**When NOT to use:** Generic tasks where the model already produces appropriate tone and content.

**Best practice:**
- Prefer concrete instructions ("Use formal language and cite sources") over role labels ("You are a senior lawyer").
- Keep role text short.

## Common Mistakes

### Repeating Instructions

Stating the same rule in multiple places in the prompt.

**Effect:** Wasted tokens and potential conflict if phrasings diverge.

**Fix:** State each constraint once, in the most effective location.

### Over-Specifying Examples

Including many few-shot examples when one or two suffice, or when zero-shot works.

**Effect:** Linear increase in input tokens with diminishing returns.

**Best practice:** Start with zero or one high-quality example. Add more only when quality measurements justify the cost.

### Asking for "Detailed" or "Thorough" Responses Without Criteria

Vague requests for detail produce variable and often excessive output.

**Fix:** Specify what must be covered (checklist, required sections, minimum data points).

### Ignoring Model-Specific Tokenization

Writing prompts that are concise in English but expand dramatically under certain tokenizers.

**Best practice:** When targeting a specific model family, measure actual token counts rather than character or word counts.

## Trade-offs

| Technique                  | Token Impact (Typical) | Quality Impact                  | Complexity | Notes |
|----------------------------|------------------------|----------------------------------|------------|-------|
| Instruction minimization   | Large reduction        | Neutral to positive if tested   | Low        | High leverage |
| Output schema enforcement  | Small increase (input) | Large positive (consistency)    | Low        | Almost always recommended |
| Structured reasoning       | Large increase (output)| Task-dependent                  | Medium     | Measure before adopting |
| Few-shot examples (N)      | Linear with N          | Diminishing returns             | Low        | Start small |
| Role/persona text          | Small to medium        | Highly variable                 | Low        | Use only when validated |

## Measurement

Prompt changes must be evaluated with:
- Token counts (input and output) on a representative workload.
- Quality metrics defined for the task.
- Multiple runs or a held-out test set to reduce noise.

See [benchmarking.md](benchmarking.md) for methodology.

## Relationship to Other Documents

- [context-engineering.md](context-engineering.md) covers how much and what context to include.
- [output-control.md](output-control.md) covers techniques for shaping output length and structure after generation.
- [principles.md](principles.md) provides the decision framework used throughout this document.
