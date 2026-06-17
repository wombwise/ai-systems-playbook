# Character Consistency

> **Purpose:** Lock a single, repeatable "character" (a recurring face/persona) so every AI-generated ad or brand visual looks like the *same* person.
> **Phase:** Ad Generation · **Function:** Marketing
> **Use case:** Brand characters / spokesperson visuals

## Why this matters

When you generate ad images or video with AI, you get a slightly different-looking
person every time — different face, different vibe. That breaks brand trust fast.

The fix is a **character sheet**: one detailed, locked description you paste into
*every* generation so the same character ("clone") shows up consistently. Give your
character a name, write the sheet once, and reuse it forever.

## How to use

1. Pick a name for your character and set it as `clone_name` (e.g. `Maya`, `Marcus`, `your-brand-host`).
2. Fill in the description below to match the look you want — keep it specific
   (face shape, hair, skin, wardrobe, accessories). Specific = consistent.
3. Paste the whole sheet into your image/video tool at the start of every prompt,
   then add the scene ("…sitting at a sunlit kitchen table, talking to camera").
4. If you have a reference photo of the character, attach it alongside this sheet
   for an even tighter match.

## Prompt template

```text
CHARACTER SHEET — {{clone_name}}
Use this exact description for every generation so {{clone_name}} looks identical each time.

{{clone_name}}: Female wellness business owner, late 30s to early 40s, olive skin
tone, shoulder-length dark brown hair with subtle natural highlights, warm brown
eyes, defined but natural eyebrows, heart-shaped face, high cheekbones, kind warm
smile (when smiling), minimal fine lines, healthy glowing skin. Wears soft taupe
blazer over cream silk camisole, delicate gold necklace (simple chain), small gold
stud earrings, natural makeup (soft brown eyeshadow, nude lipstick), hair in loose
professional waves slightly tucked behind ears.

SCENE: [describe the setting and action here — e.g., "standing in a bright studio,
arms relaxed, speaking warmly to the camera"]
```

> Swap every detail above for your own character. The structure — **lock the
> person, then change only the scene** — is what keeps your visuals on-brand.
