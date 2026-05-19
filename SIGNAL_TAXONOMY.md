# Signal Taxonomy

Universal categories of buyer-side sales signals. Use this as a checklist during Phase 3 — for each category, ask whether it produces a real signal for the company's specific ICP, given the industry context. If yes, draft 1–3 signals; if no, skip the category and move on.

The categories are universal across industries. The specific signals derived from them are not — they must be grounded in the buyer's vertical, the buyer's macro pressure, and the seller's wedge.

---

## 1. Hiring

**What it is.** The target account is opening, filling, or expanding a role tied to the problem the seller solves.

**Why it indicates intent.** Headcount asks survive a CFO review. A new req signals real budget allocation and a named owner about to be hired. The cleanest hiring signal is a *first*-of-a-role hire — "first Head of FP&A Automation" is stronger than the 4th VP of Engineering.

**Where to find it.**
- LinkedIn Jobs (`linkedin.com/jobs`)
- Greenhouse-hosted careers pages (`<company>.greenhouse.io`)
- Lever-hosted (`jobs.lever.co/<company>`)
- Ashby, Workable, SmartRecruiters mirrors
- Aggregators: builtin.com, wellfound.com, indeed.com
- Trade-specific job boards (e.g., dice.com for tech, biospace.com for biotech)

**Query / criterion patterns.**
- Title regex: `(VP|Director|Head) of (Supply Chain|Demand Planning|S&OP)` filtered by company size + geography
- Job description keyword regex: `("vendor consolidation"|"replatform"|"migrate from <competitor>"|"reduce manual processes")`
- "First-ever" or "newly created" role markers in the JD itself

**Freshness window.** 30–60 days. Stale jobs are often closed or filled.

**Anti-signal trap.** Backfill reqs read identical to new initiatives. Filter for "newly created", "first", "build the function", "expanding the team", or check whether the same title existed 12 months ago.

---

## 2. Funding / financial events

**What it is.** A capital event that changes the buyer's budget surface — new round, IPO, acquisition, layoff, earnings miss, debt issuance.

**Why it indicates intent.** Fresh capital relaxes procurement and shortens evaluation cycles. Layoffs accelerate vendor consolidation and "do more with less" tooling. Earnings misses force category-level reviews. Acquisitions create integration projects.

**Where to find it.**
- Crunchbase (round announcements with named lead)
- SEC EDGAR (10-K, 10-Q, S-1, 8-K)
- Pitchbook, CB Insights (paid)
- Earnings call transcripts (motleyfool, seekingalpha)
- General business press (Bloomberg, Reuters, TechCrunch, The Information)
- WARN Act filings (state-by-state US layoff disclosures)

**Query / criterion patterns.**
- "Series <X>" + ICP filters
- 10-K MD&A language matching the seller's pitch (e.g., "supply chain disruption", "inference costs", "compliance burden")
- Layoff announcement + verticalized job aggregator filter
- M&A close + integration team hiring within 90 days

**Freshness window.** 60–120 days for round-driven signals (budget unlocks over 1–2 quarters). 30 days for layoff-driven signals (urgency decays fast).

**Anti-signal trap.** Mega-rounds at very large companies (Series F+ at >5,000 headcount) often produce no procurement movement; the cap table changes, not the budget.

---

## 3. Personnel moves

**What it is.** A new executive joins the target account, or an existing exec is promoted into a role with new authority.

**Why it indicates intent.** New execs evaluate vendors in their first 90–180 days. They want a "Day 1 win" — visible procurement decisions to validate their hire. The strongest pattern is **new exec + the seller's category**: a new CIO inheriting a legacy ERP, a new VP Supply Chain inheriting a multi-source forecasting mess, a new CISO inheriting a fragmented identity stack.

**Where to find it.**
- LinkedIn `started new position`
- Company press releases ("X joins Y as VP of Z")
- Trade press exec-move columns (e.g., CIO Dive, Restaurant Dive's exec column)
- Pitchbook executive changes feed

**Query / criterion patterns.**
- LinkedIn search: "started new position as VP <function>" + company size filter
- Press release search: `"appointed" OR "joins" "<title>" "<company>"`
- Combine with company-tier ICP filter

**Freshness window.** 90–180 days post-start. Reach out before Day 30 (settling) or after Day 180 (priorities locked in) and you'll miss the window.

**Anti-signal trap.** Internal promotions read in LinkedIn the same as external hires. The intent is weaker for internal promotions — the new exec inherits relationships and may have built the current stack themselves. Filter on "joined <company>" vs "promoted to" when possible.

---

## 4. Tech stack changes

**What it is.** The buyer adds, removes, or replatforms a system that creates either a need or a window for the seller.

**Why it indicates intent.** Stack changes have rip-and-replace economics. A buyer who just adopted Snowflake is in market for downstream tools; a buyer migrating from Oracle to SAP S/4HANA is in market for everything that ran on Oracle; a buyer who just left Mixpanel is in market for a replacement.

**Where to find it.**
- Job posting tool stacks (jobs at the buyer naming the tools they use)
- Sumble (job-text aggregated tech stack inferences)
- BuiltWith, Wappalyzer (web tech detection — frontend / analytics)
- Stack Overflow / engineering blogs (engineering team writing about their stack)
- Vendor case studies (the new vendor announcing the buyer as a customer)
- LinkedIn skills tagged on engineering team

**Query / criterion patterns.**
- Sumble query: "uses Snowflake AND uses dbt AND hiring data engineer"
- Webset criterion: "company recently migrated from <legacy> to <modern> in past 12 months"
- Case study scrape: vendor's `/customers` pages listing the buyer

**Freshness window.** 3–9 months. Stack migrations are slow; the window is wider than personnel.

**Anti-signal trap.** Job postings listing a tool don't always mean the buyer uses it — sometimes they want a candidate familiar with it for an evaluation. Cross-reference with vendor case studies or engineering blog posts before treating it as adopted.

---

## 5. Regulatory / compliance

**What it is.** A new rule, deadline, or enforcement action forces the buyer to spend.

**Why it indicates intent.** Compliance spend is non-discretionary. Deadlines convert "interested" into "evaluating now." Examples: SEC cyber disclosure rules, FDA Quality System Regulation updates, EU AI Act, state-level privacy laws (CCPA, CPRA, Colorado, Texas), HIPAA modernization, DORA in EU financial services.

**Where to find it.**
- Regulator press feeds (SEC, FDA, FTC, FCC, EU Commission, state AG offices)
- Trade press regulatory beats (Law360, ABA Banking Journal, MedTech Dive, Endpoints News)
- Compliance vendor blogs (often track deadlines by sub-vertical)
- Enforcement action lists (SEC enforcement, FDA warning letters, DOJ press)

**Query / criterion patterns.**
- "<regulation name> deadline <year>" + buyer vertical
- "warning letter" + buyer name + product line
- "consent decree" + vertical
- 10-K risk factor language matching the regulation

**Freshness window.** Variable. Deadline-driven signals stay hot for 6–18 months before the deadline. Enforcement actions are hot for 30–90 days post-publication.

**Anti-signal trap.** Compliance signals at very large buyers (>$10B revenue) are absorbed by in-house teams and don't produce vendor purchases. They tend to convert at mid-market and lower-enterprise.

---

## 6. Product / strategic announcements

**What it is.** The buyer announces a new product line, geographic expansion, vertical move, M&A close, or strategic partnership that creates a procurement need.

**Why it indicates intent.** Strategic moves create surface area — new geographies need new compliance, new product lines need new manufacturing/supply chain capacity, M&A creates 12–18 months of integration work. The seller's pitch maps onto the friction the move creates.

**Where to find it.**
- Company press releases / investor relations pages
- Earnings calls (forward-looking statements section)
- Trade press strategy beats
- SEC 8-K filings (material event disclosures)

**Query / criterion patterns.**
- "announced expansion into <geography>" + ICP filter
- "launched <product line>" + ICP filter
- "completed acquisition of" + ICP filter, then look for integration job postings 60 days later

**Freshness window.** 90–180 days post-announcement.

**Anti-signal trap.** Pure marketing announcements ("we're committed to AI") with no concrete launch, no named partner, no SEC filing — drop. The signal is the *change in operations*, not the press release.

---

## 7. Operational distress

**What it is.** A public incident the buyer experienced: outage, data breach, product recall, safety incident, customer complaint surge, regulatory penalty.

**Why it indicates intent.** Distress signals are the highest-urgency and shortest-window. Post-breach a security buyer's evaluation timeline compresses from 9 months to 6 weeks. Post-recall an industrial buyer is in market for QA tooling. Post-outage a platform team is in market for reliability tooling.

**Where to find it.**
- Status pages (statuspage.io tenants, status.<company>.com)
- Breach notification feeds (state AG offices, HHS breach portal)
- FDA Enforcement Reports (recalls)
- CPSC recall portal (consumer products)
- Downdetector aggregate complaint feeds
- Trade press incident beats

**Query / criterion patterns.**
- "data breach" OR "ransomware" + ICP filter, last 30 days
- "Class I recall" + product category
- "service degradation" + ICP filter via status pages

**Freshness window.** 14–60 days. Distress signals die fast as the buyer either fixes the underlying issue, signs an emergency vendor, or moves on.

**Anti-signal trap.** Generic "outage" mentions in support threads are noise, not signal. Anchor on the company's own status page disclosure or a named trade-press story.

---

## 8. Competitive moves (buyer-side competitors)

**What it is.** A *competitor of the target buyer* wins a customer, launches a feature, or makes a move that the buyer must respond to.

**Why it indicates intent.** Buyers respond to competitor moves on a tighter timeline than to internal initiatives. A retailer whose competitor just launched same-day delivery is in market for last-mile tooling within a quarter. A bank whose competitor just shipped instant payments is in market for the same.

**Where to find it.**
- Vertical trade press coverage of the buyer's competitive set
- Earnings call mentions of competitors
- Analyst notes comparing the buyer to peers
- Industry analyst rankings (e.g., Forrester Wave, Gartner MQ for the buyer's industry)

**Query / criterion patterns.**
- "<buyer competitor name> launched <feature>" + ICP filter on similar companies
- "<buyer competitor> wins <customer>" + ICP filter

**Freshness window.** 60–120 days.

**Anti-signal trap.** The seller's competitors are not the buyer's competitors. Don't confuse the two. If the seller competes with Anaplan, that's not a signal — the *buyer's* competitor doing something is.

---

## 9. Customer / partnership wins by the buyer

**What it is.** The target account wins a major customer, signs a strategic partnership, or commits to a large contract that strains its current operating model.

**Why it indicates intent.** Big wins force capacity decisions. A logistics company that just won a Walmart contract is in market for routing/forecasting tooling. A pharma manufacturer that just signed a CMO contract is in market for QMS expansion. The signal is the *strain* the win creates on the existing stack.

**Where to find it.**
- Customer's own press release ("we selected <buyer> as our partner")
- Trade press contract-win beats
- Buyer's own customer logo updates
- LinkedIn announcements

**Query / criterion patterns.**
- "<buyer> selected as <category> partner for <large customer>"
- "<buyer> wins <contract size> contract"

**Freshness window.** 90–150 days.

**Anti-signal trap.** Logo additions to a customer page are often marketing flips of existing pilots, not new wins. Anchor on the named customer's own announcement, not the buyer's customer page.

---

## How to use this taxonomy in Phase 3

1. Read the company snapshot and industry context out loud (mentally).
2. Go through the 9 categories one at a time.
3. For each, ask: **"Given what this seller pitches and who the buyer is, what would a real signal in this category look like?"**
4. If a real signal exists, draft it with all 7 fields (name, trigger, why, where, freshness, confidence, query).
5. If a category produces no real signal for this seller, skip it and move on. Don't pad.
6. After all 9 categories, you should have 7–15 specific signals. Rank as instructed in SKILL.md Phase 4.
