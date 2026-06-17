# Know Your Formats

> **Purpose:** Verify API data structures and formats.
> **Phase:** Pre-Build · **Function:** Development · **ID:** #2
> **Tags:** API, data-structures, debugging
> **Use case:** Understanding API requirements before implementation

## Prompt

```text
For [API/Tool Name]:
1. What format does it expect for dates? (Unix timestamps? ISO strings?
   Milliseconds or seconds?)
2. Where does it nest the actual data in requests? (body.args? query params? headers?)
3. What does a successful response look like vs an error?
Show me example JSON for both request and response.
```
