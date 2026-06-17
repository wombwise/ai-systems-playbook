# Automation Architect

> **Purpose:** Make an automation quickly — go from user journey to working automation in ~30 minutes instead of 8 hours.
> **Phase:** Designing · **Function:** Development

**Prompt sequence: Claude-to-n8n workflow generator.** This is the master
sequence that strings the single-purpose prompts together. Run the 8 steps in
order, filling in the `[bracketed]` placeholders as you go.

> **Philosophy:** Measure twice (steps 1–5), cut once (steps 6–8), optimize continuously (bonus step).
>
> - **Without this sequence:** 8+ hours of debugging
> - **With this sequence:** 30–60 minutes to a working MVP

## The 8-step sequence at a glance

1. **Map the Function** — user journey in plain English
2. **Native First Check** — are we overbuilding this?
3. **API Deep Dive** — verify endpoints, formats, data structures
4. **Generate the Workflow** — Claude creates the n8n JSON
5. **Pre-Import Review** — safety check before deployment
6. **Node-by-Node Testing** — isolated verification
7. **Webhook Payload Logger** — trust real data, not docs
8. **Error Handling Layer** — production-ready resilience

---

## Step 1 — "Map the Function"  ·  *BASIC FUNCTION MAPPING*

```text
I want to build an automation workflow. Help me map the basic user journey first.

The goal: [Describe what you want to happen - e.g., "When someone calls our AI
receptionist, check calendar availability and book an appointment"]

Help me break this down:
1. What is the TRIGGER? (What starts this automation?)
2. What is the CORE ACTION? (The one essential thing that must happen)
3. What is the OUTCOME? (What does success look like for the user?)
4. What DATA flows through this? (List every piece of information that gets
   collected, transformed, or sent)

Give me a simple step-by-step user journey with NO technical details yet -
just "User does X → System does Y → User gets Z"
```

## Step 2 — "Native First Check"  ·  *INTEGRATION AUDIT*

```text
Before I build anything custom, help me check what already exists.

My workflow needs to connect these tools:
- [Tool A - e.g., Retell AI]
- [Tool B - e.g., GoHighLevel]
- [Tool C - e.g., Calendar system]

For each tool:
1. What native integrations does it offer?
2. Are there pre-built connectors on Zapier, Make, or n8n?
3. Which path is SIMPLEST: native integration, middleware platform
   (Zapier/Make), or custom n8n workflow?
4. What are the trade-offs? (speed to build, cost, flexibility, maintenance)

Recommend the optimal path for an MVP that needs to launch in 1-2 weeks.
```

## Step 3 — "API Deep Dive"  ·  *API VERIFICATION PRE-BUILD*

```text
I'm about to build an n8n workflow connecting [Tool A] to [Tool B].

For EACH tool's API, help me document:

Tool A ([name]):
1. What is the current API version? (verify it's not deprecated)
2. What authentication method does it use? (API key, OAuth, Bearer token?)
3. For the specific endpoint I need [describe action - e.g., "check calendar
   availability"]:
   - What is the exact endpoint URL?
   - What HTTP method? (GET, POST, PUT?)
   - What does a sample REQUEST look like? (show JSON structure)
   - What does a successful RESPONSE look like? (show JSON structure)
   - Where is the data nested in the response? (e.g., body.data.slots vs. body.slots)
4. What date/time format does it expect? (Unix timestamp in seconds/milliseconds?
   ISO 8601 string? Timezone aware?)

Tool B ([name]):
[Repeat same questions]

Give me a side-by-side comparison table showing:
- What Tool A sends → What Tool B expects
- Any data transformations needed in between
```

## Step 4 — "Generate the Workflow"  ·  *N8N JSON GENERATOR*

```text
Generate a complete n8n workflow JSON file for this automation.

User Journey:
[Paste the user journey from Step 1]

Tools & APIs:
[Paste the API details from Step 3]

Critical Requirements:
1. Use these EXACT data paths for extraction: [specify based on Step 3]
2. Use these EXACT API endpoints (verified current): [list]
3. Transform dates like this: [specify format conversions needed]
4. Handle errors explicitly: If any step fails, [specify what should happen]

Workflow Nodes Needed:
- Webhook trigger at path: [specify]
- [List each transformation/API call node]
- Response node that returns: [specify format]

Generate the complete JSON with:
- Proper node connections
- Correct data mapping syntax (={{$json.fieldName}})
- Error handling at each step
- Comments explaining what each node does

Format as a complete n8n workflow JSON that I can directly import.
```

## Step 5 — "Pre-Import Review"  ·  *JSON SAFETY CHECK*

```text
I'm about to import this n8n workflow JSON into production.

Here's the JSON file: [paste generated JSON]

Before I import, audit it for:

Data Path Verification:
- List every place the workflow extracts data (e.g., $json.body.args.startDate)
- For each extraction, confirm: "This matches the API response structure from [Tool Name]"
- Flag any mismatches or assumptions

API Endpoint Check:
- List every API endpoint called
- Verify each is current (not v1 deprecated)
- Check authentication is configured correctly

Date Format Validation:
- Where are dates being transformed?
- Does the format match what each API expects?
- Are timezones handled consistently?

Error Handling:
- What happens if the webhook receives unexpected data?
- What happens if an API call fails?
- Does the workflow return helpful errors or just fail silently?

Give me a GO/NO-GO recommendation with specific fixes needed before import.
```

## Step 6 — "Node-by-Node Testing"  ·  *ISOLATED NODE TESTING*

```text
I imported the workflow. Now I need to test each node separately before running
end-to-end.

Help me create a testing plan:

For each node in my workflow:
[List node names from the JSON]

Give me:
1. Mock data I should use as input (realistic sample JSON)
2. What to verify in the output (specific fields and formats)
3. Expected output (what success looks like)
4. Common failures (what to watch for)

Format as a checklist:
☐ Node 1: [Name] - Test with [mock data] → Expect [output]
☐ Node 2: [Name] - Test with [mock data] → Expect [output]
[etc.]
```

## Step 7 — "Webhook Payload Logger"  ·  *LIVE DATA CAPTURE*

```text
I need to log the ACTUAL data my webhook receives (not trust the documentation).

Help me:

1. Add a logging node to my n8n workflow that captures:
   - Full webhook payload
   - Timestamp
   - Source IP
   - All headers

2. Generate test scenarios to trigger the webhook:
   - Normal success case
   - Edge cases (missing data, unusual formats)
   - Error cases

3. Create a comparison template:
   - What I EXPECTED to receive (from docs)
   - What I ACTUALLY received (logged)
   - Differences highlighted

4. Update my workflow based on real data structure

Give me the n8n logging node configuration and a simple way to view/analyze the logs.
```

## Step 8 — "Error Handling Layer"  ·  *FAILURE-PROOF THE FLOW*

```text
My workflow is working in happy-path scenarios. Now make it production-ready.

Current workflow: [describe]

Add comprehensive error handling:

For each API call node:
1. What errors could it return? (list scenarios)
2. How should the workflow respond to each?
3. What should the user see/receive?

For data transformations:
1. What if required fields are missing?
2. What if formats are unexpected?
3. How do we fail gracefully?

For LLM interactions (if applicable):
1. How do we prevent hallucinations when data is missing?
2. What explicit instructions prevent the AI from making things up?

Generate updated JSON with:
- Try/catch equivalent logic
- Fallback responses
- User-friendly error messages
- Logging for debugging

Also give me a "Things That Will Break" checklist for monitoring in production.
```

---

## Bonus — "Post-Mortem Optimizer"  *(use after your first workflow goes live)*

```text
I just launched this n8n workflow: [describe]

It's working, but I want to optimize based on real usage.

Help me analyze:

What actually happened:
- [Paste logs/metrics from first week]
- Common error patterns
- Performance bottlenecks
- User feedback

Create:
1. "Things We Got Wrong" list with fixes
2. "Unexpected Edge Cases" with handling strategies
3. Updated workflow JSON v2.0
4. Monitoring checklist for ongoing maintenance

For next build:
What should we add to our pre-build checklist based on these learnings?
```
