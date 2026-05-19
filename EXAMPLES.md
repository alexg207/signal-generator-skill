# Worked Example — Lyric (lyric.tech)

This is the example the user gave when commissioning the skill. Use it as a shape reference for your own output: section sizing, tone, citation density, length of each signal entry. Do **not** copy these specific signals to a non-supply-chain company. They are anchored to Lyric's vertical and would read as off-target for, say, a fintech or biotech seller.

---

## Company snapshot

**Lyric** sells a composable supply chain optimization platform (Lyric Studio) combining a data layer, decision algorithms, ready-built apps (forecasting, routing, scheduling, inventory, network analysis), and customizable workflows. The pitch: democratize supply chain data science so business users, not just data scientists, can run optimization at scale.

- **Wedge product.** "Ready-apps" for forecasting and network optimization, served as the lowest-friction land path.
- **ICP.** VP / Director Supply Chain, S&OP, Operations, or Demand Planning at >$1B revenue CPG manufacturers, beverage producers, food & beverage distributors, and 3PL / logistics providers. Industrial manufacturers with multi-node networks.
- **Geography.** US-first, expanding into Canada and Mexico.
- **Stage.** Series B-stage SaaS, ~100 employees (approximate).
- **Named customers.** Coca-Cola Consolidated, BODYARMOR, Red Classic Transportation.
- **Direct competitors.** Kinaxis, o9 Solutions, Blue Yonder, OMP, John Galt Solutions. Build-in-house on Python + AnyLogic + custom data stack is the most common alternative.

## Industry context

Supply chain optimization software sits on top of a turbulent buyer landscape in 2026:

- **Macro pressure.** 24 months of inventory whiplash after the 2022–2023 over-build, persistent SKU complexity from omnichannel, and tariff/sourcing volatility from 2025 trade-policy changes. CFOs are hunting working-capital improvements; forecast accuracy and inventory days-on-hand are board-level metrics.
- **Tech stack reality.** Most buyers run a fragmented stack: SAP IBP or Oracle Demantra or Blue Yonder Demand for forecasting, separate tools for transportation (Manhattan Active TM, MercuryGate), separate WMS (Manhattan, Blue Yonder WMS, Korber), and Excel as the integration layer. Recent S/4HANA migrations have created procurement openings as customers re-evaluate their planning layer.
- **Adjacent adoption.** AI / agentic planning is the dominant 2026 narrative (Gartner Hype Cycle: "AI in supply chain planning" peaked Q4 2025). Buyers are getting board-level mandates to "do something with AI in supply chain."
- **Regulatory.** Uyghur Forced Labor Prevention Act enforcement intensifying, FSMA 204 (food traceability) Jan 2026 deadline, SEC climate disclosure rules now in effect for large filers. Each forces data-layer investment.
- **Competitive set the buyer evaluates.** Not Lyric's competitors. The buyer's competitive set is the *other CPG/logistics companies* who have already built or bought planning tools (e.g., AB InBev's BEES, Mars's Marspedia, Walmart's Element).

## Signal taxonomy (ranked, illustrative — 8 examples)

> Real output would carry 10–15 entries. Below is a truncated illustration of the shape and depth expected per signal.

### 1. [HIGH] New VP / Director Supply Chain or S&OP, ≥$1B CPG, joined past 90 days

- **Trigger.** A target-tier company posts or LinkedIn-confirms a new VP or Director of Supply Chain, Demand Planning, S&OP, or Integrated Business Planning in the past 90 days.
- **Why intent.** New supply chain leaders run a 100-day stack audit. Forecasting and S&OP tooling decisions are the most common "first 6 months" wins.
- **Where to find.** LinkedIn (`linkedin.com/search` filtered to "started new position as VP Supply Chain"), trade press exec-move beats (Supply Chain Dive's exec column, Food Dive Hire Report), Pitchbook executive changes feed.
- **Freshness window.** 30–120 days post-start.
- **Confidence.** High.
- **Example Exa query.** `started new position as "VP Supply Chain" OR "Director S&OP" 2026 site:linkedin.com/in` filtered to companies with >$1B revenue in F&B, CPG, or 3PL.

### 2. [HIGH] CPG / beverage manufacturer hiring Supply Chain Data Scientist or Decision Engineer with Python / OR experience

- **Trigger.** Job posting for "Supply Chain Data Scientist", "Operations Research Analyst", "Decision Scientist — Planning", "Forecast Analyst with Python + Anaplan/IBP" at a target-tier buyer.
- **Why intent.** Buyers post these roles when they're trying to build a custom optimization layer in-house. Lyric's pitch ("democratize data science so you don't need to keep hiring this person") lands when the team has been burned by 12 months of unfilled or unproductive in-house OR hires.
- **Where to find.** Greenhouse / Lever / Workday tenants of named buyers, LinkedIn Jobs filter, Sumble for stack inference.
- **Freshness window.** 60 days.
- **Confidence.** High.
- **Example Exa query.** Job title regex `(Supply Chain Data Scientist|Operations Research|Decision Scientist Planning)` at companies in F&B / CPG / 3PL, US + Canada, posted past 60 days, JD containing Python OR Anaplan OR IBP OR Demantra.

### 3. [HIGH] FSMA 204 January 2026 deadline forcing data-layer investment

- **Trigger.** Food and beverage manufacturer publicly discloses (10-K MD&A, trade press, sustainability report) that FSMA 204 traceability is a 2026 priority project.
- **Why intent.** FSMA 204 forces end-to-end lot-level traceability across the food supply chain. Most buyers are running multi-vendor data fragmentation that the rule exposes. Lyric's data layer + workflows pitch is a direct fit, and the deadline creates the urgency.
- **Where to find.** SEC 10-K and 10-Q risk-factor language, FDA FSMA 204 public registration list, trade press (Food Dive, Supply Chain Dive's FSMA coverage).
- **Freshness window.** Hot through Q1 2026 deadline; signal degrades fast post-deadline.
- **Confidence.** High for food and beverage; not relevant for non-food CPG.
- **Example Exa query.** `"FSMA 204" "traceability" "2026"` at F&B manufacturer or distributor, filtered to companies >$500M revenue.

### 4. [MED] Recent S/4HANA migration creating planning-layer evaluation window

- **Trigger.** Buyer completed or announced an SAP S/4HANA migration in the past 18 months.
- **Why intent.** S/4HANA migrations almost always trigger a separate planning-stack re-evaluation (IBP vs. third party). Buyers in months 6–18 post-go-live are the highest-confidence planning evaluators.
- **Where to find.** SAP customer announcements, system integrator press releases (Deloitte, Accenture, IBM Consulting case studies), buyer's own press, LinkedIn posts from the buyer's SAP team.
- **Freshness window.** 6–18 months post-go-live.
- **Confidence.** Medium (some buyers stay on IBP, but most evaluate at least one alternative).
- **Example Exa query.** `"S/4HANA" "go-live" OR "migration" 2024 2025` filtered to F&B / CPG / 3PL.

### 5. [MED] CPG win of a large national retail account (Walmart, Costco, Kroger, Target)

- **Trigger.** A target buyer announces or trade press reports a new shelf placement at a major national retailer.
- **Why intent.** Big retail wins force forecasting accuracy, fill-rate compliance, and on-shelf availability metrics that strain existing planning tools. Walmart's OTIF penalties alone can justify a planning system replacement.
- **Where to find.** Trade press (Modern Retail, Retail Dive, Food Dive), buyer's own press, retailer's vendor portal updates.
- **Freshness window.** 90–180 days.
- **Confidence.** Medium (some buyers absorb without re-tooling).
- **Example Exa query.** `"selected by Walmart" OR "Costco" OR "Kroger" OR "Target" 2026` filtered to F&B / CPG.

### 6. [MED] Logistics / 3PL company wins a major shipper contract (>$50M annual)

- **Trigger.** 3PL signs a contract with a named shipper.
- **Why intent.** Large 3PL contracts force routing optimization and network-design work within 6 months. Lyric's routing + scheduling apps land directly on this need.
- **Where to find.** Trade press (FreightWaves, Transport Topics, Logistics Management), buyer's own press.
- **Freshness window.** 90–180 days.
- **Confidence.** Medium.
- **Example Exa query.** `"awarded contract" OR "selected as logistics partner" 2026` filtered to 3PL / transportation companies.

### 7. [MED] Tariff or sourcing reshuffle disclosed in 10-K or earnings call

- **Trigger.** Public buyer discloses on earnings call or 10-K MD&A that 2025 tariff actions are forcing supplier rebalancing or footprint restructuring.
- **Why intent.** Sourcing changes destroy the assumptions baked into existing forecasting and network models. Buyers re-running their network design is high-confidence intent.
- **Where to find.** SEC 10-K / 10-Q MD&A, earnings call transcripts (Motley Fool, SeekingAlpha).
- **Freshness window.** 90 days post-disclosure.
- **Confidence.** Medium.
- **Example Exa query.** `"tariff" "supplier rebalancing" OR "network restructure" 10-K` filtered to CPG / industrial.

### 8. [LOW-MED] Buyer publishes a job posting naming a Lyric competitor (Kinaxis, Blue Yonder, o9, Anaplan IBP)

- **Trigger.** JD lists experience with a named Lyric competitor as a requirement or "nice to have".
- **Why intent.** Two interpretations: (a) buyer uses the named system and wants someone fluent, OR (b) buyer is evaluating or replacing the named system. Either way, the buyer is actively spending procurement attention in the category.
- **Where to find.** Greenhouse / Lever / LinkedIn Jobs JDs.
- **Freshness window.** 60 days.
- **Confidence.** Low-medium (interpretation ambiguity).
- **Example Exa query.** JD body contains `("Kinaxis" OR "Blue Yonder" OR "o9 Solutions" OR "Anaplan")` at F&B / CPG / 3PL.

---

## Top 5 to run now

1. New VP / Director Supply Chain at >$1B CPG (Signal 1) → fire LinkedIn + Pitchbook exec-move feed.
2. FSMA 204 traceability disclosures (Signal 3) → SEC + trade press scrape, urgent through Q1 2026.
3. Supply Chain Data Scientist hiring (Signal 2) → Webset criterion on job-posting bodies.
4. S/4HANA recent migrations (Signal 4) → SI press + SAP customer pages.
5. Retail / 3PL contract wins (Signals 5 + 6) → trade-press scrape.

## Anti-signals

- **"Company expanding warehouse footprint."** Reads like supply chain investment but is usually a real-estate decision driven by tax credits or proximity to a new retail customer, not by planning-stack pain. Skip unless paired with another signal.
- **"Backfill VP Supply Chain."** Same title, different intent. Backfills are not the 100-day-audit pattern; they inherit decisions. Filter by tenure-of-prior-incumbent or explicit "newly created" language.
- **"Company adopts AI in supply chain."** 2026 noise category. Generic announcements with no named platform, no named pilot, no investor disclosure — drop. The signal is operational, not narrative.
- **"CPG raised a Series C."** Funding rounds at established CPGs rarely correlate with planning-stack purchases; CFO controls the budget on operating tools and Series C money is usually earmarked for marketing or product launches.

## Sources

- Lyric homepage and customer roster, lyric.tech
- Gartner Hype Cycle for Supply Chain Planning 2025 (analyst commentary in supply chain trade press)
- FDA FSMA 204 regulatory page
- Food Dive, Supply Chain Dive, FreightWaves exec-move and contract-win beats
- SEC EDGAR for buyer-side 10-K MD&A and earnings disclosures
- Pitchbook executive changes feed
