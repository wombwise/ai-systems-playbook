# AI Systems Playbook — guide for Claude

This repo is a **library of reusable AI prompts**, organized by business function, with
the core build sequence living inside `development/`. Your job as the agent: help the
user *run* these prompts on their real work, and help them *add* new proven prompts
without breaking the structure or the voice.

## Structure

| Folder | Holds | Organizing principle |
|---|---|---|
| `getting-started/` | Orientation — what a prompt is, how to run one, the philosophy | n/a (docs) |
| `development/` | The build journey — the 16 build prompts | **by phase**: `1-design → 2-pre-build → 3-debug → 4-post-build` |
| `marketing/` | On-brand content prompts | by function |
| `operations/` | Process-automation prompts | by function |

Top level is organized **by function**. Inside `development/`, prompts are organized
**by the build journey** (the numbered phases) — that sequence is the product's spine.

## The one principle behind it all

> **Measure twice, cut once, optimize continuously.** Front-load the thinking
> (design + pre-build) so the build actually works. Keep this framing in any new
> content you write.

## Each prompt file follows one shape

```
# Title
> **Purpose:** one line
> **Phase:** … · **Function:** …
> (optional: Use case)

## (optional short "why / how to use")

## Prompt   (or numbered Step 1 / Step 2 / … for multi-step sequences)
` ` `text
the actual copy-paste prompt, with [brackets] and {{variables}} as placeholders
` ` `
```

Keep that shape when adding or editing a prompt.

## Conventions — keep these

- **No private data, ever.** No client names, account IDs, file paths, credentials, or
  API keys in any prompt or README. Placeholders only — `[your company]`, `{{clone_name}}`,
  `[Tool A]`. This is a public repo.
- **Placeholders stay placeholders.** `[brackets]` = the user fills in; `{{double braces}}` =
  a named variable they set once and reuse. Don't hard-code real values in their place.
- **Plain English.** The primary reader is non-technical. Explain *why* a prompt matters
  before the prompt itself. No unexplained jargon.
- **Earn inclusion.** Only add a prompt that has produced real, usable work. This isn't a
  "cool prompts" dump.
- **Don't redesign the structure.** New dev prompts go in the right numbered phase. New
  marketing/ops prompts go in their function folder with a row added to that folder's README.

## When the user asks to add a new prompt

1. Ask which folder/phase it belongs to and what real result it produced.
2. Write it in the file shape above, scrubbing any private data into placeholders.
3. Add a one-line row for it in that folder's `README.md` table.
4. If it's a `development/` prompt, make sure it slots into the right phase number.
