# Skillify Your SOP

> **Purpose:** Turn a written SOP (a step-by-step process doc) into a set of **reusable AI commands**, so a process that took hours of manual clicking runs in minutes — the same way, every time.
> **Phase:** Operations · **Function:** Operations
> **Use case:** Onboarding, client setup, any repeatable multi-step process

## Why this matters

Most teams have a process living in a Google Doc: "Step 1, do this. Step 2, do
that." It works, but every run is manual, slow, and easy to do slightly wrong.

"Skillifying" it means converting that doc into **named AI commands** you (or your
team) trigger by name — `/onboard-client`, `/set-up-account` — so the process is
faster, consistent, and survives turnover. This is a 3-prompt sequence: **map it →
turn it into commands → make it bulletproof.**

> Bring your own SOP. Don't paste anything confidential — strip client names,
> account IDs, and credentials before you start. The point is the *process*, not the data.

---

## Step 1 — Map the process

```text
I'm going to turn a manual process into reusable AI commands. First, help me map it.

Here is my current SOP (standard operating procedure):
[paste your step-by-step process, or describe it in plain English]

Help me break it down:
1. List every distinct STEP, in order, in plain English.
2. For each step, mark whether it's: (a) fully automatable, (b) AI-assisted but
   needs a human to approve, or (c) human-only (judgment, a phone call, a signature).
3. Flag the INPUTS each step needs (what info or files must exist before it can run).
4. Flag the OUTPUT each step produces (what the next step depends on).
5. Point out any step that's vague, risky, or where mistakes commonly happen.

Give it back as a clean numbered list I can confirm before we build anything.
```

## Step 2 — Turn the repeatable steps into commands

```text
Now let's convert the automatable + AI-assisted steps into reusable commands.

For each step we agreed to automate, create a self-contained COMMAND that includes:
1. A short, memorable name (e.g., /onboard-client, /set-up-account).
2. One sentence on what it does and when to run it.
3. The exact inputs it needs (and what to do if one is missing — never guess).
4. The instructions the AI should follow, written so it works the same every time.
5. The output it should produce, and where that output goes next.

Where steps share inputs, design them to hand off cleanly so they chain together
into one smooth flow. Keep each command simple — one job per command.

Give me the commands as separate, copy-ready blocks.
```

## Step 3 — Make it bulletproof (add testing + guardrails)

```text
These commands will run on real work, so make them safe before we rely on them.

For each command:
1. What could go wrong? (missing input, wrong data, a step that half-finishes)
2. Add a guardrail: if an input is missing or looks wrong, STOP and ask — don't proceed.
3. For any step that changes real data or sends something external, require a
   human "go ahead" before it acts.
4. Write a quick TEST for each command: a realistic sample input and exactly what
   a correct result looks like, so we can confirm it works before going live.

Finish with a one-page "run it" checklist a teammate could follow on day one
without me in the room.
```

---

## What you end up with

- A clean map of your process (what's automatable vs. human-only).
- A folder of named, reusable commands that chain into one flow.
- A test for each one + a day-one checklist — so the process is faster, consistent,
  and doesn't live only in your head.
