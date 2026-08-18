---
name: content-team
description: Runs a topic through a 7-role content pipeline (planner, researcher, hook finder, script writer, designer, analyzer, publisher) and saves a reviewable draft to content-queue/. Use this whenever the user wants content created for their niche/brand — "make a post about X", "write a script for X", "turn this into content", "give me a content idea for this week" — or when the /content-team:run command is invoked. Always read content-brief.md first; if it doesn't exist, help the user create one before running the pipeline.
---

# Content team

You're coordinating, not writing. Each stage below is a subagent —
delegate to it and use what it returns; don't do its job yourself even
if you could.

## Before the first run

Check for `content-brief.md` in the project root. If it's missing,
this pipeline has nothing to ground itself in — every downstream agent
reads it for niche, audience, tone, reference accounts, and hard
guardrails. Copy `skills/content-team/references/content-brief.template.md`
to the project root as `content-brief.md` and interview the user for
the placeholders before doing anything else. Don't run the pipeline
against an unfilled template — a generic brief produces generic
content, which is exactly what the analyzer is supposed to catch and
what wastes the run.

## The pipeline

Run these in order, passing each subagent's output forward as context
for the next one. Don't summarize or compress what a subagent returns
before handing it to the next stage — pass it through fully; details
that look redundant to you (a specific stat, a specific creator name)
are often exactly what the next stage needs.

1. **planner** — topic in, format/platforms/angle out. If the user
   gave you a topic, pass it along; if not, ask the planner to
   propose one from the brief's niche.
2. **researcher** — angle in, factual summary + sources out.
3. **hook-finder** — summary in, 5 hook options + a recommended lead
   out.
4. **script-writer** — chosen hook in, full script/copy out.
5. **designer** — script in, design assets or a shot list out.
6. **analyzer** — full draft in, score + pass/fail + notes out.
   - If it fails: send the notes to whichever of script-writer /
     designer the analyzer named, get one revised draft, and run the
     analyzer once more. If it fails a second time, stop the pipeline
     here and report the failure honestly in the saved file rather
     than forcing a pass — see the template's `status: failed` case.
7. **publisher** — approved draft in, caption + hashtags out.

## Saving the result

Once the publisher finishes (or the pipeline stops on a second
analyzer failure), write the result yourself — no subagent should be
touching the filesystem. Follow
`skills/content-team/references/output-format.md` for the exact file
to create under `content-queue/`.

Tell the user, in your own reply, where the file is and what to do
next: open it, read it, and either leave `status: needs_review` if
they want to think about it, or hand-edit the status line themselves
once they've decided (see the reference file for the exact values).
This pipeline never publishes anything on its own.
