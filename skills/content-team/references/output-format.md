# Content queue file format

One file per pipeline run: `content-queue/<YYYY-MM-DD>-<topic-slug>.md`.
Create the `content-queue/` directory if it doesn't exist yet.

The whole point of this format is that it's plain enough for a human to
review and edit by hand — approving something is just changing one line
of frontmatter, and the file is git-diffable if the user keeps this repo
under version control.

## Template

```markdown
---
status: needs_review
topic: "<the topic>"
format: short_video | long_video | text_post | carousel
platforms: [tiktok, instagram]
created: <ISO date>
analyzer_score: <0-10>
---

## Research

<researcher's summary>

**Sources:** <links>

## Hook options

1. <hook 1> — inspired by: <source>
2. <hook 2> — inspired by: <source>
...

**Chosen hook:** <the one script-writer used>

## Script

<full script/copy from script-writer>

## Design

<design URLs, or the shot list/layout from designer>

## Analysis

<analyzer's notes — include these even when it passed, they're useful
context for the human reviewer>

## Caption

<publisher's caption>

**Hashtags:** <list>
```

## Status values

The user (or a future automation) changes `status` by hand:

- `needs_review` — pipeline finished, analyzer passed, waiting on a human
- `changes_requested` — human reviewed and wants a specific change (they
  should add a `## Review notes` section explaining what)
- `approved` — human is happy, ready to actually publish (by hand, or by
  whatever posting tool/MCP the user has wired up separately — this
  plugin doesn't post anything itself)
- `published` — done
- `failed` — the analyzer failed the draft twice; include a
  `## Failure notes` section explaining what didn't work, so the user
  can decide whether to retry with a different angle
