# No Hallucinations

> **Purpose:** Implement LLM error handling for failed/empty tool calls.
> **Phase:** Pre-Build · **Function:** Development · **ID:** #4
> **Tags:** LLM, error-handling, prompting
> **Use case:** Preventing AI from making up data when tools fail

## Prompt

```text
I have an LLM calling this function: [function name/description]
The function might return errors or empty data. Help me:
1. Write system prompt instructions so the LLM acknowledges failures instead of
   hallucinating
2. What error states should I explicitly handle?
3. What should the LLM say to the user when the tool fails?
```
