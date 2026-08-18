![content-team banner](banner.png)

# content-team

A Claude Code plugin: a 7-role AI content team (planner, researcher,
hook finder, script writer, designer, analyzer, publisher) that turns a
topic into a reviewable, publish-ready draft — hooks grounded in real
trending posts, not invented ones, and nothing goes out without a human
approving it first.

No hosting, no database, no API beyond your normal Claude usage. It's
markdown files plus MCP config — install it and it runs locally in
Claude Code.

## Install

```
/plugin install https://github.com/gaderOussama/Claude-content-team
```

or, working on it locally before publishing:

```
/plugin install ./content-team
```

Restart Claude Code (or run `/reload-plugins`) after installing or
after editing anything outside `skills/*/SKILL.md` — SKILL.md changes
apply immediately, everything else (agents/, commands/, .mcp.json)
needs a reload.

## Setup

1. Copy `skills/content-team/references/content-brief.template.md` to
   `content-brief.md` in your project root and fill it in — your niche,
   audience, tone, reference accounts to study, and hard guardrails.
   Every agent reads this file; a filled-in brief is what keeps output
   from being generic. (If you skip this, the skill will interview you
   for it on first run instead.)
2. Optional but recommended — real trend/hook data instead of best-effort
   guesses. `.mcp.json` wires up two research sources by default:
   - **trendsmcp.ai** — hosted trending-topics feed (Google, TikTok,
     YouTube, Reddit, App Store...). Free tier, get a key at
     trendsmcp.ai, set `TRENDSMCP_API_KEY`.
   - **trend-pulse** — free, zero-auth alternative, 20 sources, no key
     needed. Requires `uv` installed (`curl -LsSf https://astral.sh/uv/install.sh | sh`).
   - **SociaVault** (optional, for pulling real posts from your
     reference accounts specifically) — `npm install -g sociavault-mcp`,
     get a key at sociavault.com (free tier: 1k requests/month), set
     `SOCIAVAULT_API_KEY`.
   Don't have any of these configured? The hook-finder agent will say
   so plainly in its output rather than fabricate a "trending format."
3. Want the designer agent to build real slides instead of returning a
   layout description? Add your own design MCP (e.g. Canva) to
   `.mcp.json`.

## Use it

```
/content-team:run "why most SaaS onboarding emails get ignored"
```

or just ask naturally in a Claude Code session — "make me a content
piece about X" — the skill triggers on its own once it's installed.

Output lands in `content-queue/<date>-<topic-slug>.md`. Open it, read
it, and hand-edit the `status:` line at the top to `approved`,
`changes_requested`, or `rejected` — see
`skills/content-team/references/output-format.md` for the full format.
If you keep this project under git, review-by-PR works out of the box:
the pipeline commits nothing, but the file is plain enough to diff and
comment on.

## What this deliberately doesn't do

- **Publish anything.** `approved` just means approved. Wiring that to
  real posting (Blotato MCP, or a platform's own API) is a natural next
  step once you trust the pipeline's output — not included here on
  purpose, since giving a plugin posting credentials by default is a
  bigger trust ask than most people installing this will want.
- **Edit video.** The designer agent gives you a shot list for video
  formats, not a cut. No MCP tool does that well yet, as far as I could
  find.
- **A visual dashboard.** Reviewing happens by reading/editing the
  markdown file directly. If you want a proper UI on top of
  `content-queue/`, that's a good companion project, not something this
  plugin needs to include to be useful.

## How it's put together

```
agents/            — the 7 roles, as Claude Code subagents
skills/content-team/ — the orchestrator: delegates to each agent in
                        order, handles the one revision loop, writes
                        the result to content-queue/
commands/run.md     — /content-team:run, for explicit invocation
.mcp.json            — the research/design tool wiring described above
```

The orchestrating skill does the coordination (who runs when, what
happens on a failed quality check); the agents do the actual work; the
command is just a convenience trigger. Nothing here holds state outside
`content-queue/` and whatever `content-brief.md` you write.

## Contributing

Issues and PRs welcome — new reference agents for other formats,
better MCP wiring, a posting-integration agent once someone's tested
one properly. If you change a subagent's prompt, please note in the PR
what you tested it against; these are hard to unit-test in the
traditional sense; a couple of before/after example runs go a long way.

## License

MIT — see LICENSE.
