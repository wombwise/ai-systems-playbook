# 🛠️ The Build Journey

This is the core of the playbook: a **walk-it-in-order sequence** for building an AI
automation that actually works. Four phases, follow them top to bottom.

> **Without this sequence:** 8+ hours of debugging a flaky build.
> **With it:** 30–60 minutes to a working, trustworthy MVP.

```
   1 · DESIGN  →  2 · PRE-BUILD  →  (build it)  →  3 · DEBUG  →  4 · POST-BUILD
     plan it        verify it                         fix it        learn from it
```

The discipline: **most of your effort goes into phases 1 and 2 — *before* you build.**
That's "measure twice, cut once." It feels slower; it's dramatically faster.

New here? Start with the flagship, **[Automation Architect](1-design/automation-architect.md)** —
it strings the whole sequence into one guided, 8-step flow. The individual prompts below
are there when you want to run a single phase on its own.

---

## 1 · Design — *plan & clarify before building*

| Prompt | What it does |
|---|---|
| ⭐ **[Automation Architect](1-design/automation-architect.md)** | The full 8-step master sequence — user journey → tested, live automation. The one to learn first. |
| **[Dig Into Plan](1-design/dig-into-plan.md)** | Has the AI poke holes in your plan and ask questions until the spec is genuinely clear. |

## 2 · Pre-Build — *verify your assumptions before you write a line*

| Prompt | What it does |
|---|---|
| **[Make a Plan](2-pre-build/make-a-plan.md)** | Builds a focused "One Thing"-guided plan — the simplest path that works. |
| **[Measure Twice](2-pre-build/measure-twice.md)** | Maps the data flow end to end and finds the failure points up front. |
| **[Native First](2-pre-build/native-first.md)** | Checks for tools that already do this *before* you build something custom. |
| **[Ship Fast, Optimize Later](2-pre-build/ship-fast-optimize-later.md)** | Picks a fast MVP path over an over-engineered custom build. |
| **[Know Your Formats](2-pre-build/know-your-formats.md)** | Verifies exactly what shape the data is in before you rely on it. |
| **[Log the Real Thing](2-pre-build/log-the-real-thing.md)** | Captures the *actual* data your system receives — not what the docs claim. |
| **[Test in Pieces](2-pre-build/test-in-pieces.md)** | Tests each step on its own so you find the broken link fast. |
| **[No Hallucinations](2-pre-build/no-hallucinations.md)** | Builds error handling so the AI doesn't make things up when a step returns nothing. |

## 3 · Debug — *when something's broken*

| Prompt | What it does |
|---|---|
| **[Find the Breadcrumbs](3-debug/find-the-breadcrumbs.md)** | Tracks down "why is this field empty?" data-extraction bugs. |
| **[TraceID Troubleshoot](3-debug/traceid-troubleshoot.md)** | Debugs API calls that only hand back a trace ID and no answer. |
| **[Truth Guardrails](3-debug/truth-guardrails.md)** | Stops the AI from inventing answers when a tool returns empty. |
| **[Figure Out DB Schema](3-debug/figure-out-db-schema.md)** | Copy-paste SQL to pull your full database structure for context. |

## 4 · Post-Build — *learn from what you just built*

| Prompt | What it does |
|---|---|
| **[Pattern Detective](4-post-build/pattern-detective.md)** | Finds the common thread across the bugs you hit. |
| **[Future-Proof Checklist](4-post-build/future-proof-checklist.md)** | Turns those bugs into a pre-build checklist so they never happen again. |

---

*Run them in order the first time. After that, you'll know which single prompt you reach for.*
