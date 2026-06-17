# Log the Real Thing

> **Purpose:** Document the actual webhook payloads (not what the docs claim).
> **Phase:** Pre-Build · **Function:** Development · **ID:** #6
> **Tags:** webhooks, documentation, data-structures
> **Use case:** Understanding real data structures vs documentation

## Prompt

```text
I received this webhook payload from [tool name]:
[paste actual JSON]

Help me:
1. Map out the data structure - where is each piece of information nested?
2. Are there any unexpected fields or formats?
3. Write code to safely extract [specific fields I need] from this structure
```
