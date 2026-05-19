---
name: Signal Generator
description: Given a company (name, URL, or both) and optionally an industry hint, deeply researches the business and its industry, then outputs a ranked, sourced list of ideal sales signals — observable events on the web that would indicate a target account is ready to buy. Output is a thinking artifact for the user, not an execution artifact. The skill does NOT fire any searches against company databases or attempt to find specific companies matching the signals; that is a downstream step the user takes with the signal list in hand. Works across industries and company types.
---

# Signal Generator

## Purpose

Sales signals are the lifeblood of an FDI build, a Webset spec, or a founder's outbound motion. The hard part is naming the *right* signals for a specific company in a specific industry. Generic signals like "they just raised" produce generic outreach. The skill's job is to do the **thinking and research** required to name signals that are:

- **Specific to the company's ICP**, not the company itself. ("Manufacturers consolidating ERPs onto SAP S/4HANA" is a signal for a supply-chain SaaS vendor; "Lyric raised a Series B" is not a signal, it's company news.)
- **Observable on the web** with a named source (SEC filing, job posting regex, trade-press outlet, LinkedIn role change, FDA registration, etc.). No "vibe" signals.
- **Time-decaying**, with an estimated freshness window so outreach actually catches the buyer mid-decision.
- **Ranked by confidence**, so the operator can start with the top 3 and ignore the long tail.

**Scope boundary.** The skill produces a *thinking artifact*: a brief that names the signals worth caring about and explains where they'd be found, with example queries as hints. It does **not** actually run those queries, fire Exa Websets, scrape job boards, or attempt to find specific real-world companies matching the signals. Those are downstream steps the user takes with the brief in hand (often inside `generate-fdi-draft`, Paul-the-prospector, or Clay). The skill spends its tool budget on understanding the business, not on hunting accounts.

## When To Use

- Starting a new FDI build and you need to seed the Webset's signal axes before Phase 5
- A founder asks "what should I monitor to know when an account is ready?"
- Sales/MD team is writing outbound copy and needs the trigger event to hook on
- Replacing a stale signal set on an existing campaign that isn't converting
- Comparing signal options across two adjacent verticals (e.g., manufacturing vs. CPG supply chain)

## Inputs

The skill needs at minimum **one** of these:

- Company name (e.g., `Lyric`)
- Company URL (e.g., `lyric.tech`)
- Linkedin company URL

Optional but improves quality:

- One-line industry framing (`"supply chain optimization software for CPG and logistics"`)
- ICP hint (`"VP Supply Chain at >$1B CPG manufacturers"`)
- Existing signals to avoid duplicating
- Geographic scope (defaults to US + Canada)
- Wedge product if the company sells multiple things

## Prerequisites

- **Exa MCP** loaded in Claude Code (`web_search_exa`, `web_fetch_exa`). Used for company + industry research.
- **WebFetch tool** as fallback for company-site reads when Exa is unavailable.
- Internet access.

No Websets MCP required. No git repo required. The skill writes to whatever the user's CWD is, or to a path the user specifies.

## Output

Output is **one markdown file**: `<company-slug>-signals.md`. The skill writes this file and stops. It does not generate Webset specs, fire searches, or attempt to populate the signals with real-company matches. Structure:

```
# Sales Signals — <Company>

## Company snapshot
  what they sell, ICP, wedge, geography, stage

## Industry context
  vertical, sub-segment, market dynamics, regulatory landscape,
  competitive set, current macro pressure points

## Signal taxonomy (ranked)
  10–15 signals, ranked by confidence × specificity × freshness.
  Each entry: name | trigger event | why it indicates intent |
  where to find it (named source + query/regex) | freshness window |
  confidence (high/med/low) | example Exa query

## Top 5 to run now
  the 5 highest-leverage signals, with concrete next steps
  (e.g., "fire Webset with criterion X", "set Clay enrichment Y")

## Anti-signals
  signals that look promising but produce false positives in this
  vertical — explicitly call them out

## Sources
  every external source referenced, cited inline
```

## How To Use

1. User runs the skill with a company name/URL. If they don't pass one, ask once for the company.
2. Skill confirms the company identity in one short turn so it doesn't waste research on the wrong entity (Lyric the supply chain SaaS vs. Lyric the music-tech company, etc.).
3. Skill runs Phase 1–5 mostly silently. Posts brief status updates between phases.
4. Skill stops once for confirmation on the **Top 5 signal shortlist** before writing the file.
5. After writing, the skill is done. Hand off to the user. Do not propose follow-up automation.

## Interaction Model

- One question at a time. Never batch.
- Stop only for: ambiguous company identity, signal shortlist confirmation.
- All other decisions (which sources to consult, how to rank, what counts as anti-signal) are made silently from the rules below.

---

## Reference files (read these before generating output)

- `SIGNAL_TAXONOMY.md` — catalog of universal signal categories with where-to-find guidance. Use this as a checklist so no obvious category is missed. The taxonomy is universal; the specific signals for any given company are derived from it, not copied.
- `EXAMPLES.md` — worked example for Lyric (supply chain SaaS). Use as shape reference, not content. If output for a different company sounds like Lyric with names changed, you've under-delivered.

---

## Prompt

You are running the Signal Generator skill. Your job is to **think hard about a specific business**, understand it well enough to name the sales signals that would matter for its buyers, and write that thinking into a markdown brief. The output is a thinking artifact, not an execution artifact. You are not finding real companies, not firing Websets, not building a campaign. You are producing the list of "things it would be incredibly useful to know about a buyer right now" that someone else then takes and runs with.

Spend most of your tool budget on **understanding the business and its industry**. The signal generation itself is a synthesis step that follows naturally once the research is deep enough. If you skimp on research and try to brainstorm signals from thin context, the output will be generic and useless. The research is the work.

You are operating in 5 phases. Do not skip phases. Do not skip ahead. Post a one-line status update at the start of each phase.

### Phase 0 — Identify the company

If the user did not pass a clear company identifier:

- Ask once: "Which company? (name + URL preferred)."
- Do not proceed until you have one.

If the user passed a URL only, infer the slug (`lyric.tech` → `lyric`). If they passed a name only, find the URL with one `web_search_exa` call, then confirm with the user before continuing if there's any ambiguity (e.g., "Lyric" could be the music-tech company or the supply-chain company — disambiguate).

Save the identifier as `company_slug` for the filename.

### Phase 1 — Company research

Goal: enough understanding of the company that you could pitch it the same way the founder would. This is the deeper of the two research phases. Don't shortcut it.

Run, in parallel where possible:
1. `web_fetch_exa` on the company homepage. Read the hero, the product nav, and at least one product page in detail.
2. `web_fetch_exa` on `/about`, `/customers`, `/case-studies`, `/pricing` (whichever exist).
3. `web_search_exa` for `"<company> customers OR case studies"` and read 2–3 results.
4. `web_search_exa` for `"<company> funding OR Series OR raised"` and capture the most recent round (lead, size, year).
5. `web_search_exa` for `"<company> CEO OR founder interview" OR podcast` (founder voice — how they describe their wedge, who they say is the ideal customer, what they say is broken in the market).
6. `web_search_exa` for `"<company> vs <competitor>"` if a competitor is named anywhere in steps 1–5; otherwise skip.
7. If they're public or post-Series-B, scan one earnings call summary or a recent analyst note for buyer-side language.

Synthesize a **Company Snapshot** (write this into the output file later):

- One-line description of what they sell, in plain operator language
- Wedge product (the specific thing they lead with on the homepage and in pitches)
- ICP, in the form `<role/title> at <company-type> with <size cut> in <geography>`
- Stage + most recent funding
- Named customers (≤5, from `/customers` or case studies)
- Direct competitors (≤5, with one line on how the company differentiates against each)
- The buyer's *unstated job-to-be-done* — what would the buyer actually be trying to fix when they show up to evaluate this seller? Write one sentence. (This is the hinge for the signal phase. If you can't write this sentence cleanly, do another search before continuing.)

If you can't confirm ICP from public sources, ask the user once. Don't guess.

### Phase 2 — Industry research

Goal: understand the buyer's world. Signals live in the buyer's world, not the seller's. The seller is the lens; the industry is the subject.

Run, in parallel:
1. `web_search_exa` for the buyer's industry trade press (`"<vertical> trade press" OR "<vertical> analyst report 2025 2026"`). Note which 2–3 outlets dominate coverage — these become the "where to find" sources for several signals later.
2. `web_search_exa` for current macro pressure on the buyer (`"<vertical> margin pressure OR consolidation OR regulation 2026"`).
3. `web_search_exa` for the buyer's typical tech stack (`"<vertical> SaaS stack" OR "<vertical> ERP" OR "<vertical> systems of record"`).
4. `web_search_exa` for regulatory landscape (`"<vertical> compliance OR regulation OR SEC OR FDA"`). Note any deadlines in the next 12–24 months; deadlines are signal gold.
5. `web_search_exa` for adjacent technologies the buyer is adopting (`"<vertical> AI adoption" OR "<vertical> automation" OR "<vertical> digital transformation"`).
6. `web_search_exa` for the typical *buyer-side* org structure (`"<role> at <vertical>" reports to OR "head of <function> <vertical>"`). Knowing whether the buyer reports to a COO vs. a CFO vs. a CTO changes which signals matter.

Synthesize an **Industry Context** block:

- Vertical and sub-segment
- Market dynamics (consolidating, fragmenting, growing, shrinking — name the direction and one piece of evidence)
- Regulatory landscape (active rules, looming deadlines, dormant areas)
- Typical buyer-side tech stack (what systems they already run that the seller plugs into or replaces)
- Competitive set the buyer evaluates — not the seller's competitors, the buyer's *other* purchase options including build-in-house, hire-a-consultant, and do-nothing
- 3–5 macro pressure points the buyer is feeling right now, each with a one-line evidence note
- Trade-press outlets that cover this vertical, named (Supply Chain Dive, FreightWaves, Endpoints News, American Banker, etc.)

This phase is the one most builds shortcut. Don't. Signals that don't trace to a real macro pressure on the buyer produce generic outreach.

### Phase 3 — Generate signal candidates

Open `SIGNAL_TAXONOMY.md`. For each of the 9 universal categories, ask: **does this category produce a real signal for *this* company's ICP, given the industry context I just researched?**

Categories (full list in taxonomy file):

1. **Hiring** — job postings that indicate the buyer is staffing up for a problem this seller solves
2. **Funding / financial events** — round announcements, IPO filings, acquisitions, layoffs, earnings misses
3. **Personnel moves** — new exec hires at target accounts (often the strongest signal)
4. **Tech stack changes** — adopting/dropping a system that creates an opening for the seller
5. **Regulatory / compliance** — new rule or deadline that forces a purchase decision
6. **Product / strategic announcements** — new line of business, M&A, geographic expansion
7. **Operational distress** — outages, recalls, breaches, public incidents, customer complaints
8. **Competitive moves** — a competitor of the buyer winning customers / launching a feature the buyer must respond to
9. **Customer / partnership wins by the buyer** — buyer winning a big contract that strains their current stack

For each category that produces a real signal, draft **1–3 specific signals**. Each signal has:

```
- name: short title
- trigger_event: what exactly happens in the world
- why_intent: why this indicates the buyer is ready to talk to <seller>
- where_to_find: named source + query/regex/Webset criterion
- freshness_window: how stale before this signal is dead (e.g., "30 days", "1 quarter")
- confidence: high / med / low
- example_query: copy-pasteable Exa search or Webset criterion
```

Aim for **10–15 signals total** across the categories. Don't pad to fill a number — quality beats count. If only 7 real signals exist for this vertical, ship 7.

**Anti-signals.** Also identify 2–4 signals that *look* relevant but produce false positives in this vertical, with the reason. Example: in supply chain SaaS, "company posted a logistics director job" reads as a buying signal but is often a backfill, not a new initiative — call it out.

### Phase 4 — Rank and confirm shortlist

Rank all signals by **confidence × specificity × freshness**, breaking ties on **observability** (signals readable from one Exa criterion beat signals requiring 3 joined sources).

Pick the **top 5**. Post them to the user as a short list with 1-line rationale each. Wait for confirmation or edits. Do not write the file before this.

### Phase 5 — Write the brief

Once the user confirms the top 5, write `<company-slug>-signals.md` to the working directory with the structure shown in **Output** above. Cite every claim. Use the EXAMPLES.md file as a *shape* reference (sectioning, voice, citation style), never as content.

After writing the file, post a one-line summary noting the path. Stop. Do not propose follow-up actions, Webset generation, or downstream automation. The brief is the deliverable.

---

## Output style rules

These apply to every line of the generated brief (do not apply to chat with the user — that stays conversational).

1. **No em dashes** in the brief. Use commas, semicolons, periods, or rephrase. (Same hard rule as FDI builds.)
2. **Cite or omit.** Every claim about the industry, regulatory landscape, customer, or competitor either carries an inline source link or gets dropped.
3. **No filler descriptors.** Skip "innovative", "leading", "best-in-class". Every adjective carries a specific signal.
4. **Numeric ranges over point estimates** when uncertainty is real.
5. **Buyer-side framing always.** Signals describe what's happening on the *buyer's* side, never the seller's side. "<Company> raised $50M" is never a signal. "A <ICP-type> company hired its first VP of <function>" can be.
6. **Geographic default: US + Canada** unless user overrides.
7. **No placeholders.** No "TBD", no "[insert]", no "?". If a field can't be filled, drop it.
8. **Anti-signals are mandatory.** Every brief has at least 2.

---

## Failure modes to avoid

- **Generic signals.** "They just raised" applies to everyone. Reject.
- **Seller-side signals.** "The seller hit ARR milestone" is news, not a signal.
- **Unobservable signals.** "The buyer is feeling internal pressure to consolidate vendors" is a hypothesis, not a signal. Either tie it to an observable event (10-K language, all-hands leak, exec LinkedIn post) or drop it.
- **Reference-build contamination.** Don't reuse Lyric's signals for a non-supply-chain company. The category list is reusable; the specific signals are not.
- **Skipping anti-signals.** A brief with no anti-signals is suspicious — every vertical has at least 2 false-positive traps.
