# Test in Pieces

> **Purpose:** Test each workflow step individually.
> **Phase:** Pre-Build · **Function:** Development · **ID:** #3
> **Tags:** testing, workflows, debugging
> **Use case:** Breaking down complex workflows into testable units

## Prompt

```text
I'm building a workflow with these steps: [list steps]
For each step, help me:
1. What data format do I receive as INPUT?
2. What transformation needs to happen?
3. What format should the OUTPUT be?
4. Give me a test case to verify this step works before moving on.
```
