# Truth Guardrails

> **Purpose:** Prevent LLM hallucinations when a tool returns empty.
> **Phase:** Debugging · **Function:** Development · **ID:** #10
> **Tags:** LLM, debugging, prompting
> **Use case:** Adding validation when tools return empty data

## Prompt

```text
My LLM is making up [specific type of data] when the tool returns empty.
Current system prompt: [paste relevant section]

Help me:
1. Write explicit instructions to prevent this hallucination
2. What should the LLM say instead when data is missing?
3. Should I add a validation step before the LLM responds?
```
