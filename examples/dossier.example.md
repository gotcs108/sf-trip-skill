# SF Trip — 2026-05-17 to 2026-06-07 (example)

Sanitized output from a real run, for an agent-browser / AI-scraping side project. Names + links real; pitch angles slightly fuzzed.

## Events (sorted by Reach × Pitch)

| Date | Event | Venue | Reach | Pitch | Cost | Link | Why go |
|------|-------|-------|-------|-------|------|------|--------|
| May 18 | AI Tinkerers SF: GTM Engineering Track | B Capital / Attio | 5 | 5 | Free | [sf.aitinkerers.org](https://sf.aitinkerers.org/) | Monthly meetup, live demos from local builders. GTM track = your exact buyer profile. |
| ~late May | Apify SF Meetup: Web scraping & tools for AI agents | TBD | 5 | 5 | Free | [lu.ma/2q77106v](https://lu.ma/2q77106v) | Directly ICP-aligned. Apify is competitor-adjacent; meet their users + Jan Čurn. |
| ~late May | Agentic AI Founders' Night-Out | Financial District | 4 | 5 | Free? | [luma.com/genai-sf](https://luma.com/genai-sf) | "Beyond Copilots, Rise of Agent Orchestration" — founder-only night, 5-min convo surface high. |
| ~late May | WorkOS MCP Night: Agent Mode | The Regency Ballroom | 4 | 3 | Free | [lu.ma/mcp-night-4](https://lu.ma/mcp-night-4) | 1466 attendees = high reach but lower pitch surface. Worth it if you can pre-book 2 hallway meetings. |
| Jun (TBD) | AI Tinkerers SF: MCP Showcase | Mux | 5 | 4 | Free | [sf.aitinkerers.org](https://sf.aitinkerers.org/) | MCP focus = adjacent to agent-browser protocol work. |
| Jun 29–Jul 2 | AI Engineer World's Fair | Moscone | 5 | 2 | $800+ | [ai.engineer](https://www.ai.engineer/worldsfair) | Skip the conference. Attend the side events that week (find via lu.ma + AI Tinkerers). |

**Dropped:**
- Cerebral Valley Voice Summit (May 6) — invite-only AND past date
- SaaStr AI Annual (May 12–14) — past date, too broad
- AI for Commercial Real Estate — wrong vertical
- Generic "AI Pioneers in San Francisco" — vague, low ICP density

## People (30 targets)

### Bucket A — Agency owners ($500–$2k/mo)
| Name | Handle | SF? | Pitch angle | Ask | Status |
|------|--------|-----|-------------|-----|--------|
| <Agency founder 1> | LinkedIn | Y | "Saw your post on Cloudflare detection rates — would love to compare what we're seeing on the agent side" | intro coffee | not contacted |
| <Agency founder 2> | LinkedIn | Y | "You mentioned 30% of your scrapes break on Akamai — happy to share traces from agent runs" | product feedback | not contacted |
| ... (8 more) | | | | | |

### Bucket B — Solo founders with MRR ($50–$300/mo)
| Name | Handle | SF? | Pitch angle | Ask | Status |
|------|--------|-----|-------------|-----|--------|
| <IH solo founder> | IH/X | Y | "Caught your $4K MRR milestone post — what's eating your time most, browser flakiness?" | intro coffee | not contacted |
| ... (4 more) | | | | | |

### Bucket C — Engineers at funded SaaS ($100–$500/mo)
| Name | Handle | SF? | Pitch angle | Ask | Status |
|------|--------|-----|-------------|-----|--------|
| Paul Klein IV | [@pk_iv](https://x.com/pk_iv) / [LinkedIn](https://www.linkedin.com/in/paulkleiniv/) | Y (584 Castro) | "Following Browserbase trajectory closely — building agent-browser at OSS layer, want to compare notes on telemetry" | OSS collab | not contacted |
| Srijan Subedi | [LinkedIn](https://www.linkedin.com/in/srijansubedi/) | Y | "Reworkd's YC blurb mentions self-healing scrapers — that's exactly the failure mode we're capturing in traces" | product feedback | not contacted |
| Idan Raman | LinkedIn | TBD | "Anchor Browser's agent-identity angle is adjacent to our trace layer — coffee?" | intro coffee | not contacted |
| ... (5 more eng at Browserbase/Reworkd/Artisan) | | | | | |

### Bucket D — Ecosystem peers (amplification, NOT first-client)
| Name | Handle | SF? | Pitch angle | Ask | Status |
|------|--------|-----|-------------|-----|--------|
| Magnus Müller | [LinkedIn](https://ch.linkedin.com/in/magnus-mueller) | Y (browser-use team SF-based) | "Building a complementary trace/replay layer for browser-use runs — would love 20 min on what's painful in your support load" | OSS collab | not contacted |
| Saurav Panda | [GitHub @sauravpanda](https://github.com/sauravpanda) | Y | "Filed issue #XXXX on screenshot diffing — happy to PR if interested" | OSS collab | not contacted |
| Jan Čurn | [LinkedIn](https://www.linkedin.com/in/jancurn/) | Y (Bay Area) | "Apify's anti-blocking layer is the gold standard — comparing notes on what trace data tells us" | intro coffee | not contacted |
| Jaspar Carmichael-Jack | LinkedIn (Artisan AI) | Y | "Saw the LinkedIn ban + recovery story — what'd you learn about detection vs. enforcement?" | intro coffee | not contacted |
| ... (4 more — patchright/camoufox maintainers, mostly EU, defer to async DM) | | | | | |

### Bucket E — Investors (defer until v0)
| Name | Handle | SF? | Pitch angle | Ask | Status |
|------|--------|-----|-------------|-----|--------|
| <Maple VC partner> | LinkedIn | Y | (defer — no investor meetings until v0 + 5 paying customers) | defer until v0 | flagged |
| <Boldstart partner> | LinkedIn | Y | (defer) | defer until v0 | flagged |
| ... (3 more flagged) | | | | | |

## Meetings to book pre-trip (top 8)
For each, draft DM is 3 sentences max. No "great to meet you" filler.

1. **Paul Klein IV** (X DM):
   > Building an OSS agent-browser focused on trace capture + deterministic replay. Following Browserbase since the $6.5M post. In SF May 28–Jun 4 — 20 min coffee at Castro to swap notes on browser-infra telemetry?

2. **Magnus Müller** (LinkedIn):
   > Working on a complementary layer for browser-use: structured semantic events + replay traces. In SF May 28–Jun 4. Could grab 20 min — would help me a lot to hear what's eating the team's support time.

3. **Srijan Subedi** (LinkedIn):
   > Reworkd's blurb on self-healing scrapers maps exactly to a failure mode my trace data is surfacing. In SF May 28–Jun 4 — open to coffee?

4. **Jan Čurn** (LinkedIn):
   > Building OSS trace/replay infra for browser agents. Apify's anti-blocking work is the benchmark I'm calibrating against. In SF the week of May 28 — happy to come to your office.

5–8: similar pattern across Bucket A agency founders + 1 IH solo founder.

## The ship
v0 of trace-capture lib lands as a public GitHub repo + 500-word post on the trace schema, day before flying out. Slack-able link, screenshot of a real replay, install instructions that actually work. Tweet on the morning of May 28.

Target ship date: **May 27** (one day before trip starts — buffer for last-minute polish).

## Pre-trip checklist
- [ ] Send 8 DMs above (target 5 confirmed meetings)
- [ ] RSVP AI Tinkerers May 18 (today!)
- [ ] RSVP Apify SF Meetup
- [ ] RSVP Agentic AI Founders' Night-Out
- [ ] Ship v0 by May 27
- [ ] Update X + LinkedIn bios: "in SF May 28–Jun 4, working on <thing>"
- [ ] Book lodging walkable to SoMa or Mission (where 80% of events cluster)
- [ ] Prep 30-sec pitch + 2-min demo (rehearse out loud, not in your head)

## Notes for next trip
- Apify meetup was unexpectedly the strongest single event — bias toward narrow OSS-specific meetups vs. broad founder dinners next time.
- WorkOS MCP Night was reach-heavy but the 1466-attendee scale meant low 1:1 pitch surface. Skip unless pre-booking hallway meetings.
- Browser-use team being SF-based was the highest-value single find. Bucket D was assumed lower-priority but Magnus + Saurav are the most-leveraged single conversation of the trip.
