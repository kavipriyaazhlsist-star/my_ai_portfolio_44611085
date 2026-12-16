# Reflection

## What AI Did Well
AI helped rapidly scaffold boilerplate code, generate structured test scenarios, and turn rough ideas into clear drafts for prompts, summaries, and documentation.

## Where AI Failed
Without strict schema and grounding constraints, AI occasionally returned extra commentary instead of raw JSON, made assumptions on ambiguous inputs, or suggested code that did not guard against `None` values and edge cases.

## What I Learned
Combining LLM reasoning with deterministic Python/Pandas logic and post-generation ID checks makes AI outputs far more reliable. Writing clear constraints and testing edge cases is essential rather than trusting the first output.

## What I Will Do Differently
I will always specify strict output schemas, validate data and IDs in code outside the model, test edge cases early, and verify every AI-generated claim or snippet before committing it.
