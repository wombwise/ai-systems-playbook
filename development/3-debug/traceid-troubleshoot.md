# TraceID Troubleshoot

> **Purpose:** Debug API calls returning only a traceID.
> **Phase:** Debugging · **Function:** Development · **ID:** #9
> **Tags:** API, debugging, authentication
> **Use case:** Fixing incorrect API endpoint or auth issues

## Prompt

```text
I'm calling [API endpoint] and only getting back a traceId.
My setup:
- Endpoint: [URL]
- Method: [GET/POST]
- Headers: [list]
- Auth: [type]

Help me troubleshoot:
1. Is this the correct endpoint for [what I'm trying to do]?
2. What API version should I be using?
3. What auth scopes/permissions might I be missing?
4. Show me a working example request
```
