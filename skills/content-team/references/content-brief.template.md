# Content brief

Every agent in this pipeline reads this file before doing anything.
Filling it in properly matters more than tweaking any single agent's
instructions — a vague brief produces vague content regardless of how
good the prompts are.

## Niche

TODO — what is this content about? Be specific: "building an AI
content pipeline in public, for Tunisian founders/dev audience" beats
"tech content."

## Audience

TODO — who's watching/reading, and what do they already know?

## Tone

TODO — how should it sound? Be specific: "confident but not salesy",
"deadpan, no hype words", "Tunisian derja mixed with French/English."

## Reference accounts

3-8 accounts per platform worth reverse-engineering for hooks and
formats that actually work in this niche right now. The hook-finder
agent pulls their recent posts via MCP tools if you've configured
`sociavault` in `.mcp.json` — without it, hook-finder will say so and
fall back to a best-effort guess instead of pretending it checked.

- TikTok: TODO
- Instagram: TODO
- YouTube: TODO

## Guardrails

TODO — topics, claims, or tones the analyzer should hard-reject. Be
specific enough that the analyzer can actually check against it.

## Formats in use

short_video, long_video, text_post, carousel — trim this list if some
don't apply to you.
