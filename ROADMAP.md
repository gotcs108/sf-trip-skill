# Roadmap

What's queued, in rough order of leverage.

## v0.1 — what shipped (today)
- Skill prompt with pre-trip / tonight / this-week / target-add modes
- Configurable `gtm.md` for ICP anchoring
- Validated source list (sf.aitinkerers.org, luma.com/genai-sf, lu.ma search, LinkedIn, GitHub)
- Example dossier output

## v0.2 — sharpen the searches
- **Source-quality scoring.** Track which sources actually produced people the user met. After 3 trips, drop sources that surfaced 0 meetings.
- **Date-aware filtering.** Skill currently produces "next 14 days." Add awareness of conference clusters (SaaStr week, AI Engineer Fair week) and bias event search to side events on those dates.
- **De-dup across runs.** If user runs the skill twice in a month, second run skips people already in `tasks/sf_trip_*.md`.
- **GitHub-bio search via API, not Google.** `gh search users --location 'San Francisco' --language python` returns structured results faster than scraping LinkedIn snippets.

## v0.3 — close the loop
- **`post-trip` mode.** Reads dossier + asks user "who'd you actually meet, and what was the outcome?" Updates a `crm.md` with: contact, met-date, outcome (paying / pilot / dead / followup-needed), next action.
- **Reply-rate tracking.** Skill produces draft DMs. Add a one-line `track` field so user can mark reply-or-not and the skill learns which pitch angles convert.
- **Pitch A/B.** For each person, generate two pitch angles instead of one. User picks. Skill tracks pick rate per angle template.

## v0.4 — beyond SF
- **City-agnostic.** Same skill, different city — NYC, LDN, BERLIN, TLV. Each city needs its own event-source list. Refactor to `city.config.md` per city.
- **Conference-companion mode.** Given a conference (e.g., AI Engineer World's Fair), enumerate the unofficial side events, attendee list (if public), and 3–5 high-leverage hallway-track conversations to seek out.

## v0.5 — agentic loop
- Skill becomes a background agent that:
  - Watches `tasks/sf_trip_*.md` for not-yet-contacted people
  - Drafts DMs but doesn't send (human-in-the-loop)
  - On user approval, sends via Slack/LinkedIn/X MCP
  - Reads replies, drafts followups
- Hard part is not the agent loop — it's making sure the user trusts it enough not to babysit. Probably blocked on better evals for pitch-quality.

## Open questions
- **Is "30 named targets" the right number?** Reasoning: 30 cold → 12 reply (40%) → 6 meet (50%) → 1–2 first conversations that matter. Trip pays off if 1 meeting becomes a customer. Need data across 3–5 actual trips to know.
- **Should events and people share a ranking system?** Currently separate (Reach × Pitch vs. Bucket). Possibly unified score: P(meaningful conversation with ICP buyer).
- **Where does this stop being a skill and become a product?** Skill works because it's free, local, no auth. The moment it needs a CRM backend or a calendar integration, it crosses a line. Defer that.

## Anti-roadmap (things to NOT build)
- A web UI. The whole point is that it lives in Claude Code where the user already plans work.
- A scraper that hits LinkedIn directly. Violates ToS, fragile, and the Google snippet surface is good enough.
- Auto-DM sending without human approval. Burns reputation faster than it scales reach.
- A general "networking copilot." Generic = noise. Specific to SF + founder customer discovery is the whole moat.
