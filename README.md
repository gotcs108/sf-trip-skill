# sf-trip

A Claude Code skill that turns "I'm visiting SF, who should I meet?" into a structured reconnaissance dossier: a few events worth attending, ~30 named target people with specific pitch angles, and a pre-trip checklist that forces commitment.

Built for founders doing customer discovery, first-client outreach, or pitch reps — not for tourism or generic AI networking.

## Why

Most SF-trip planning collapses into one of two failure modes:
1. **Conference dump** — buy a $1000 ticket, talk to nobody, fly home with swag.
2. **Generic networking** — DM 50 people "would love to chat about AI," get 2 polite replies.

The skill enforces a different shape:
- Every event scored on ICP density × pitch surface × cost. Drop noise early.
- Every person has a specific pitch angle tied to their public work (bug they filed, repo they maintain, talk they gave).
- One public artifact (launch, demo, blog post) shipped during trip week — so the trip itself becomes a forcing function.

## Install

Requires [Claude Code](https://docs.anthropic.com/claude/docs/claude-code) (the CLI).

```bash
mkdir -p ~/.claude/skills/sf-trip
curl -fsSL https://raw.githubusercontent.com/gotcs108/sf-trip-skill/main/skill.md \
  -o ~/.claude/skills/sf-trip/skill.md
```

Or clone and symlink:

```bash
git clone https://github.com/gotcs108/sf-trip-skill.git
ln -s "$(pwd)/sf-trip-skill" ~/.claude/skills/sf-trip
```

## Configure

Drop a `gtm.md` next to the skill describing your product, ICP, and what you can offer right now. See [`gtm.example.md`](./gtm.example.md) for the template.

Without `gtm.md` the skill falls back to generic AI-builder networking — fine for first run, but every additional minute spent on `gtm.md` compounds into sharper pitch angles for the rest of the trip.

## Usage

```
/sf-trip pre-trip 2026-05-28..2026-06-04
/sf-trip tonight
/sf-trip this-week
/sf-trip target-add "Magnus Müller, browser-use CEO"
```

Output is written to `tasks/sf_trip_<date>.md` so it persists across Claude Code sessions.

See [`examples/dossier.example.md`](./examples/dossier.example.md) for a sanitized real-world output.

## How it actually searches

Validated working sources (do not change without testing — see [ROADMAP](./ROADMAP.md)):
- `sf.aitinkerers.org` (events surface via Google search; the page itself returns 403 to bots)
- `luma.com/genai-sf` (Bond AI calendar — WebFetch-readable)
- `lu.ma` general (`site:lu.ma San Francisco <topic> <month>`)
- LinkedIn for named founders + engineers
- GitHub for OSS maintainers (top contributors of named repos)

Validated dead ends (skip — they look promising but waste tokens):
- Generic "SF AI meetup" searches → returns event aggregators, not events
- Cerebral Valley as cold-outreach surface → invite-only, defer until you have v0 + users
- Big-conference attendee scraping → side events on conference dates beat conference tickets

## License

MIT. See [LICENSE](./LICENSE).

## Contributing

This is a working skill, not a polished product. PRs welcome for:
- New validated search sources (with evidence they return useful results)
- ICP-bucket templates for other domains (developer tools, fintech, biotech)
- Mode improvements (e.g., a `post-trip` mode that converts conversations into followup CRM)

See [ROADMAP](./ROADMAP.md) for what's queued.
