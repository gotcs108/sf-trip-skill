---
name: sf-trip
description: SF reconnaissance dossier for founders. Surface AI/agent/builder events and named target people to meet for first-client outreach + pitch reps. Use for pre-trip planning ("build my SF dossier for May 28–Jun 4"), in-trip lookups ("what's on tonight"), or ongoing target management. Anchored to a configurable founder GTM thesis: ICP, pitch angle, ask-per-bucket.
---

# SF Trip Dossier

A reusable Claude Code skill that turns a vague "I'm visiting SF, who should I meet?" into a structured dossier: a few events worth attending, ~30 named target people with specific pitch angles, and a pre-trip checklist that forces commitment.

Built around three principles:
1. **Pre-qualified > volume.** A 5-person founder dinner with two ICP buyers beats a 200-person AI conference.
2. **Every person + event must have a specific reason.** "Saw your patchright bug #234" beats "would love to chat."
3. **One ship per trip.** SF visit without a public artifact (launch, blog post, demo) shipped that week is tourism, not reconnaissance.

## Inputs
- **dates**: `YYYY-MM-DD..YYYY-MM-DD`. If absent, default to today + 14 days.
- **mode**: `pre-trip` (default) | `tonight` | `this-week` | `target-add <name/handle>`
- **focus**: `first-client` (default) | `investor-recon` | `peer-builders` | `all`

If only a phrase like "build my SF dossier for late May" — assume `pre-trip`, ask only for exact dates if missing.

## Configure your thesis (one-time)
Before first run, drop a `gtm.md` next to this skill (or in your project memory) with these sections:

```
## What you're building
One sentence. Public-material only — anything you wouldn't say on stage doesn't go here.

## ICP buckets (ranked by buying speed)
A — <highest LTV bucket, slowest decision> ($X–$Y/mo)
B — <fastest-decision bucket> ($X–$Y/mo)
C — <infra-buyers at funded companies> ($X–$Y/mo)
D — Ecosystem peers (NOT first-client, but amplification + credibility)
E — Investors (defer until you have v0 + users)

## Specific companies/repos to scrape for people in each bucket
A: <agency keywords, e.g. "scraping agency", "AI automation agency">
B: <Indie Hackers, X bios with "building" + your space + SF>
C: <named companies whose engineers are your buyers>
D: <named OSS projects whose maintainers are your peers>

## What you can offer right now
intro coffee | product feedback | paid pilot | OSS collab | defer until v0
```

The skill reads this file to anchor every pitch angle and ask to your actual situation. Without it, the skill falls back to generic AI-builder networking.

## Mode: pre-trip

### 1. Events (target 3–5 to actually attend)

**Validated sources (use these first):**
- `sf.aitinkerers.org` — monthly free meetup, GTM/MCP/build-night tracks. Strong ICP density.
- `luma.com/genai-sf` — Bond AI calendar, 5–10 events at any time
- `lu.ma` Google search: `site:lu.ma San Francisco <topic> <month>`
- `cerebralvalley.ai/events` — invite-only summits; flag for investor-recon mode only
- `agendahero.com/schedule/0f8899a0-3dbc-4d6a-ad05-58225b751316` — SF AI aggregator

**Big-conference flags (May/June clusters historically):**
- SaaStr AI Annual (May), AI Council (May), LangChain Interrupt (May), Data + AI Summit (June), AI Engineer World's Fair (June)
- These are expensive + high-noise; usually skip the conference, attend the side events (happy hours, founder dinners) on the same days

Run in parallel:

```
site:lu.ma San Francisco AI agents <month-year>
site:lu.ma San Francisco "founder dinner" <month-year>
site:sf.aitinkerers.org
"AI Tinkerers" San Francisco <month-year>
"<your-domain-keyword>" San Francisco event <month-year>
<top 3 OSS projects in your space> meetup OR event SF
```

Score each 1–5 on:
- **Reach**: density of ICP buyers in the room
- **Pitch surface**: can you have a 5-min conversation, or 200-person talk?
- **Cost**: $ + time. Free founder dinners > $800 conferences for cold start.

Drop anything ≤2 on Reach. Output sorted by `Reach × Pitch surface`:

```
| Date | Event | Venue | Reach | Pitch | Cost | Link | Why go |
```

**WebFetch note:** `sf.aitinkerers.org/events` returns 403 to bots — get event info from Google search results, not WebFetch. Same for some Luma calendars. `luma.com/genai-sf` does return readable content.

### 2. People (target 30 named, book 8–12 meetings)

Bucket per `gtm.md`. Search each bucket in parallel.

**Generic anchor queries that work** (refine with your specifics):
```
<OSS project> founder OR CEO San Francisco LinkedIn
GitHub top contributors to <repo>, filter SF in bio
YC W24 OR W25 OR S24 OR S25 <your-domain> company San Francisco
"<job title in your ICP>" San Francisco series A B C site:linkedin.com
Indie Hackers <your-space> MRR SF
```

For each person, output:

```
| Name | Bucket | Handle/Link | SF? | Pitch angle (1 line) | Ask | Status |
```

Pitch angle is specific to their public work — bug they filed, talk they gave, repo they maintain, blog post they shipped. NOT "would love to chat about AI."

Ask is one of: `intro coffee` | `product feedback` | `paid pilot` | `OSS collab` | `defer until v0`.

### 3. The 1 ship
Surface what's most credible from your active work (recent commits, open PRs, draft blog posts). Propose tying its public release to trip week. Don't invent — if nothing fits, say so and recommend pushing the trip until something does.

### 4. Output file
Write dossier to `tasks/sf_trip_<start_date>.md`:

```markdown
# SF Trip — <dates>
## Events (top 3–5)
<table>
## People (30 targets)
<table>
## Meetings to book pre-trip (top 8–12)
<list with draft DM/email per person — 3 sentences max each>
## The ship
<one paragraph + target ship date>
## Pre-trip checklist
- [ ] Book 8–12 meetings (60% reply rate → 5–7 confirmed)
- [ ] RSVP 3–5 events
- [ ] Ship public artifact tied to trip week
- [ ] Update X/LinkedIn bios with "in SF <dates>"
- [ ] Confirm flight + lodging walkable to SoMa/Mission/Hayes Valley
```

## Mode: tonight
Same as pre-trip Events but today + tomorrow only. Skip people. 3 events max.

## Mode: this-week
Events + Buckets A/B/C only, next 7 days. Skip ship + checklist.

## Mode: target-add
One name/handle → classify into bucket + generate pitch angle + draft DM. Append to most recent `tasks/sf_trip_*.md`.

## Rules
- **No generic networking advice.** Every row tied to ICP in `gtm.md`.
- **Defer investors** unless `focus=investor-recon`. Surface them but flag.
- **Public-material only** in pitch wording — never reference employer's internal work.
- **One pass.** Make reasonable defaults, produce the dossier, user redirects if wrong.
- **Cite sources.** Each event/person row needs a real link. No hallucinated names.
- **Date freshness.** Always check today's date against event dates — past events are noise.

## Known landmarks in the agent/browser/scraping space
(Useful as cold-start examples; not exhaustive — your `gtm.md` may overlap or not)

- **Browser-use** (Magnus Müller, Saurav Panda) — SF-based, YC W25, $17M raised, biggest OSS web agent project
- **Browserbase / Stagehand** (Paul Klein) — 584 Castro St SF, Series B $40M
- **Reworkd** — YC, web data extraction
- **Anchor Browser** (Idan Raman)
- **Apify, Bright Data, ScrapingBee** — established players, mostly remote/Israel
- **Patchright, Camoufox, undetected-chromedriver** — antibot OSS ecosystem (mostly EU maintainers — check before SF assumptions)
- **AI Tinkerers SF** — monthly meetup, sf.aitinkerers.org
- **Cerebral Valley** — invite-only summits, mostly investor/founder mix
