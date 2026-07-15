# Loopify Your Process

> **Purpose:** Turn a prompt you keep re-running by hand into a loop that runs itself: on a trigger, with a finish line it can prove, a stop rule so it can't run forever, and a memory file so each run remembers the last.
> **Phase:** Operations · **Function:** Operations
> **Use case:** Daily checks, recurring reports, monitoring, any prompt you catch yourself re-firing

## Why this matters

Most useful AI work is a one-off. You write a prompt, it does the job, you move
on. But some jobs keep coming back: a daily check, a weekly report, a status you
re-run by hand. Every time you re-trigger it, you are the loop.

Loopifying wraps that prompt in three things it doesn't have on its own. A
**trigger**, so it fires without you. A **finish line and a stop rule**, so it
knows when it's done and when to quit. And a **memory file**, so each run
remembers the last. Do that once and the job runs itself, the same way every
time, while you do something else.

> Bring a process you already run by hand and trust. Don't paste anything
> confidential. Strip client names, account IDs, and credentials first. The value
> is in the *loop*, not the data.

---

## Step 1: Capture the process and sharpen the prompt inside it

```text
I want to turn something I do by hand into a loop that runs on its own. First, help me capture it.

Here is the process (or the prompt I keep re-running):
[paste the steps, or describe in plain English what you do each time]

Help me pin it down:
1. Rewrite it as a clean, repeatable recipe in 3 to 6 plain-English steps.
2. Sharpen the instruction at its core into five parts:
   - TASK: the verb. What actually gets made or changed each run.
   - WHY: who it is for, so it optimizes for the right thing.
   - OUTCOME: what "done" looks like, specific enough that we can both point at it.
   - CONSTRAINTS: the guardrails, plus a limit so it can't run forever (like "stop after [N] tries").
   - VERIFICATION: the check that proves it worked, instead of just claiming it did.
3. If I can't give you a real VERIFICATION, stop and say so. Without a check this
   isn't a loop, it's a hope on a timer.

Give it back as the recipe plus the five-part instruction, so I can confirm it before we build anything.
```

## Step 2: Turn the prompt into a loop

```text
Now turn that into a real loop by adding the three things that separate a loop from a prompt.

1. TRIGGER: how often it fires. Recommend one and say why.
   - "every [interval]" for a routine check (for example, run it every [24 hours])
   - "you pace it" when the timing depends on what it finds
   - "on a schedule in the cloud" when it has to run while my computer is off
   - "run until DONE, then stop" for a one-time build task
2. FINISH LINE: turn my VERIFICATION into something the loop can actually see each pass.
   A file that exists, a number inside a range, a status code, a DONE signal. "Looks done" does not count.
3. STOP RULE: the escape hatch. Stop after [N] tries or when it hits a blocker, and
   say what is blocking. Never an endless loop.
4. MEMORY FILE: one file where each run writes a short summary and where it left off,
   so the next run picks up instead of starting blind. Name it plainly, like [your-process]-log.

Optional power-ups, only if they earn their place: reuse a command I already have as the
loop's body, give it access to the apps it needs, or have a cheaper second agent
double-check the finish line.

Give me back three things: the exact command to start the loop, where the memory file lives,
and how to stop it.
```

## Step 3: Prove it with one dry run

```text
Before I trust this to run on its own, prove it with one real pass.

Run exactly ONE iteration now and show me:
1. It reached the finish line, or reported honestly against it if it could not.
2. It wrote the memory file, so the next run knows what happened.
3. The stop rule works. If it hit a blocker, it stopped and told me what is in the way.

Don't tell me it loops. Show me one turn working end to end. Then I'll turn it loose.
```

---

## What you end up with

- A repeatable recipe with a real finish line baked in, not a vague "make it good."
- A one-line command that runs it on a trigger, stops itself when stuck, and remembers between runs.
- Proof from one real pass, so you can walk away and let it work.
- A reminder worth keeping: the loop can be wrong about being done, so setting an honest
  finish line is your job. A good check is the whole game.
