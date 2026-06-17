# Find the Breadcrumbs

> **Purpose:** Fix null/undefined data issues.
> **Phase:** Debugging · **Function:** Development · **ID:** #8
> **Tags:** debugging, data-extraction, JSON
> **Use case:** Locating data in complex JSON structures

## Prompt

```text
I'm getting null/undefined for [field name].
Here's the full payload I'm receiving: [paste JSON]
Here's my current code: [paste code]

Help me:
1. Where is [field name] actually located in this structure?
2. Rewrite my extraction code to get it from the correct path
3. Add fallback logic in case the structure changes
```
