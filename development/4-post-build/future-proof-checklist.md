# Future-Proof Checklist

> **Purpose:** Create a prevention checklist from past bugs.
> **Phase:** Post-Build · **Function:** Development · **ID:** #12
> **Tags:** learning, optimization, process
> **Use case:** Building reusable processes from lessons learned

> **Pairs with:** [Pattern Detective](pattern-detective.md) — run that first, then feed its output into this.

## Prompt

```text
Based on these bug patterns from my last build:
[Paste the categorized patterns from "Pattern Detective" prompt]

For my next project, help me create:
1. A pre-build checklist of things to verify BEFORE I start coding
2. For each checklist item, write a specific validation test I can run
3. What questions should I ask during planning to avoid these issues?
4. What documentation should I gather before building?

Format as: Checklist Item → Why It Matters → How To Verify → Time It Saves
```
