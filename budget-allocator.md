---
name: budget-allocator
description: Allocate and optimize Google Ads budgets across campaigns for B2B lead generation. Use when the user asks about budget distribution, budget optimization, how to split budget between campaigns, scaling budget, reducing budget, reallocating spend, campaign prioritization, or mentions "budget", "spend", "allocation", "scaling", "how much should I spend", "budget split", "répartition budget", "where should I put my budget", "which campaign should I scale", "diminishing returns", or any request involving how to distribute advertising spend across campaigns or channels. Also trigger when the user shares performance data and asks which campaigns deserve more or less budget.
---

# Budget Allocator (B2B Google Ads)

Framework for distributing and optimizing Google Ads budgets across campaigns in B2B lead generation. Budget allocation is the highest-leverage decision a B2B advertiser makes — the same €10k spent differently can produce 2x-3x more pipeline.

## Core Principle

In B2B, the goal is not to maximize lead volume — it's to maximize qualified pipeline per euro spent. Budget allocation must account for lead quality, not just CPA.

## Budget Allocation Decision Framework

### Step 1: Define the Funnel Economics

Before allocating anything, establish the numbers that matter. Ask the user for (or help them calculate):

```
Monthly budget: €_____
Average CPC: €_____
Landing page conversion rate: ____%
Cost per lead (CPL): €_____ (= CPC / conversion rate)
Lead-to-MQL rate: ____%
Cost per MQL: €_____ (= CPL / MQL rate)
MQL-to-SQL rate: ____%
Cost per SQL: €_____ (= CPL / MQL rate / SQL rate)
SQL-to-Close rate: ____%
Cost per acquisition (CPA): €_____ (= full calculation)
Average deal value: €_____
Target ROAS or CAC payback: _____
```

**If the user doesn't have CRM data:**
Provide industry benchmarks for B2B SaaS / Services / Manufacturing / Professional Services to work from. Always flag that these are estimates and real CRM data is essential for accurate allocation.

**B2B SaaS benchmarks (indicative):**
| Metric | Low-ticket (<€10k ACV) | Mid-market (€10k-€50k) | Enterprise (>€50k) |
|--------|----------------------|----------------------|-------------------|
| Avg CPC (Search) | €3-€8 | €8-€20 | €15-€40 |
| LP Conversion Rate | 3-8% | 2-5% | 1-3% |
| CPL | €40-€150 | €100-€400 | €300-€1,000+ |
| Lead→MQL rate | 20-40% | 15-30% | 10-20% |
| MQL→SQL rate | 30-50% | 20-40% | 15-30% |
| SQL→Close rate | 15-25% | 10-20% | 5-15% |
| Sales cycle length | 1-3 months | 3-6 months | 6-18 months |

### Step 2: Classify Campaigns by Funnel Stage

Every campaign falls into one of these categories. Each has different economics and budget rules.

**BOFU — Bottom of Funnel (High Intent)**
- Brand campaigns
- Competitor campaigns
- "Demo", "pricing", "buy", "solution" keywords
- RLSA campaigns (remarketing on Search)
- Expected CVR: 5-15%
- Budget priority: ALWAYS fund first

**MOFU — Middle of Funnel (Consideration)**
- Product/service category keywords
- "Best", "comparison", "vs", "alternative" keywords
- In-market audience campaigns
- Expected CVR: 2-5%
- Budget priority: Fund after BOFU is fully covered

**TOFU — Top of Funnel (Awareness)**
- Informational/educational keywords
- Display campaigns
- YouTube campaigns
- Discovery/Demand Gen campaigns
- Expected CVR: 0.5-2%
- Budget priority: Only when BOFU+MOFU have sufficient budget

**Performance Max**
- Cross-funnel by nature
- Treat as MOFU for budget allocation purposes
- Requires minimum €50-€100/day to function properly

### Step 3: Apply the Allocation Model

#### Model A: Performance-Based Allocation (Recommended)

Allocate budget proportionally to each campaign's efficiency, weighted by lead quality.

**Formula:**
```
Campaign Budget Share = (Campaign Quality-Adjusted Conversions / Total Quality-Adjusted Conversions) × Total Budget
```

Where Quality-Adjusted Conversions = Conversions × Lead Quality Score

**Lead Quality Score by campaign type:**
| Campaign Type | Quality Multiplier | Rationale |
|--------------|-------------------|-----------|
| Brand Search | 1.5x | Highest intent, best close rate |
| BOFU non-brand | 1.3x | High intent, strong pipeline |
| Competitor campaigns | 1.0x | Good intent but lower close rate |
| MOFU category terms | 0.8x | Consideration stage, longer nurture |
| RLSA / Remarketing | 1.2x | Known audience, higher quality |
| PMax | 0.7x | Mixed quality, hard to control |
| TOFU / Display | 0.3x | Awareness, low direct conversion |
| YouTube / Demand Gen | 0.4x | Awareness with some intent |

**Example calculation:**
| Campaign | Conversions | Quality Multiplier | Quality-Adjusted | Budget Share |
|----------|-------------|-------------------|-----------------|-------------|
| Brand | 50 | 1.5x | 75 | 30% |
| BOFU non-brand | 30 | 1.3x | 39 | 16% |
| Competitor | 15 | 1.0x | 15 | 6% |
| MOFU category | 40 | 0.8x | 32 | 13% |
| RLSA | 20 | 1.2x | 24 | 10% |
| PMax | 35 | 0.7x | 24.5 | 10% |
| TOFU Display | 50 | 0.3x | 15 | 6% |
| YouTube | 30 | 0.4x | 12 | 5% |
| **Buffer/testing** | — | — | — | **4%** |

#### Model B: Funnel-Stage Allocation (When Data is Limited)

When there isn't enough conversion data for performance-based allocation, use this heuristic.

**Conservative B2B split (limited budget, <€10k/month):**
| Funnel Stage | Budget % | Focus |
|-------------|----------|-------|
| BOFU (Brand + High Intent) | 50-60% | Capture existing demand |
| MOFU (Category + Consideration) | 25-35% | Generate new demand |
| TOFU (Awareness) | 5-10% | Only if BOFU is maxed out |
| Testing / Experimentation | 5-10% | New keywords, audiences, LPs |

**Growth B2B split (sufficient budget, €10k-€50k/month):**
| Funnel Stage | Budget % | Focus |
|-------------|----------|-------|
| BOFU | 40-50% | Maximize high-intent capture |
| MOFU | 30-40% | Scale consideration pipeline |
| TOFU | 10-15% | Build future demand |
| Testing | 5-10% | Continuous experimentation |

**Scaling B2B split (aggressive growth, >€50k/month):**
| Funnel Stage | Budget % | Focus |
|-------------|----------|-------|
| BOFU | 30-40% | Likely hitting diminishing returns |
| MOFU | 30-35% | Major pipeline driver at scale |
| TOFU | 15-25% | Invest in demand creation |
| Testing | 5-10% | New channels, audiences, formats |

### Step 4: Identify Scaling & Cutting Signals

**When to INCREASE budget on a campaign:**
- Search Impression Share Lost (Budget) > 20%
- CPA below target with room to grow
- Consistent conversion volume (not spiky)
- Quality Score trending up
- Campaign has exited learning phase

**How to scale safely:**
- Increase by 15-20% maximum per adjustment
- Wait 7-14 days between increases (let smart bidding adapt)
- Monitor CPA for 2 weeks after each increase
- Watch for diminishing returns (CPA rising as budget increases)

**When to DECREASE budget on a campaign:**
- CPA > 2x target for 14+ days
- Lead quality feedback from sales is consistently poor
- Low Search Impression Share but high CPA (the problem isn't budget, it's relevance)
- Campaign stuck in learning phase for 30+ days

**When to PAUSE a campaign:**
- CPA > 3x target for 30+ days with no improvement trend
- Zero conversions after spending 3x target CPA
- Sales team confirms leads from this campaign never convert
- Keyword/audience cannibalization with a better-performing campaign

### Step 5: Account for Diminishing Returns

Every campaign hits a saturation point. In B2B, this happens faster because audiences are smaller.

**Diminishing returns signals:**
- CPA increases despite stable Quality Score and CTR
- Impression Share already >80% (limited room to grow)
- Frequency >3x/month on Display/YouTube (audience fatigue)
- Same users clicking multiple times (check click/user ratio)

**The diminishing returns curve:**

```
Efficiency
  ↑
  |  ●●●●
  |       ●●●
  |           ●●
  |              ●●
  |                 ●●●●●●● ← Diminishing returns zone
  |___________________________→ Budget
  
  Sweet spot: where CPA starts rising faster than volume
```

**Response to diminishing returns:**
- Don't keep pouring budget into a saturated campaign
- Redirect excess budget to the next funnel stage
- Open new keyword themes or audiences instead
- Consider geographic expansion or new campaign types

## Budget Reallocation Scenarios

### Scenario: "I need to cut budget by 30%"

**Cutting framework (preserve pipeline quality):**
1. Cut TOFU/Display first (lowest direct impact)
2. Reduce PMax budgets (mixed quality)
3. Trim MOFU campaigns starting with worst CPA
4. Never cut Brand (highest quality, lowest CPA)
5. Protect top 3 performing campaigns regardless of category

### Scenario: "I have extra budget to deploy"

**Scaling framework:**
1. Check if existing BOFU campaigns are budget-limited (Lost IS Budget > 10%)
2. If yes → increase BOFU budgets first (15-20% increments)
3. If BOFU is saturated → scale best MOFU campaigns
4. If both saturated → test new campaign types (PMax, Demand Gen, YouTube)
5. Always reserve 5-10% for testing new approaches

### Scenario: "New product launch"

**Launch allocation (first 30 days):**
| Campaign | Budget % | Goal |
|----------|----------|------|
| Brand + Product Name | 20% | Capture brand search |
| BOFU (demo/pricing keywords) | 30% | Capture ready buyers |
| Competitor conquesting | 15% | Steal market share |
| MOFU (category terms) | 20% | Build awareness |
| Remarketing / RLSA | 15% | Re-engage website visitors |

**After 30 days:** Re-evaluate with real data, shift to performance-based model.

### Scenario: "Seasonal B2B patterns"

Many B2B verticals have predictable cycles:
- **Q1 (Jan-Mar):** New budgets released, high intent — increase spend 10-20%
- **Q4 (Oct-Dec):** Budget flush + planning season — increase spend 15-25%
- **Summer (Jul-Aug):** Reduced activity — reduce spend 10-20% or shift to TOFU
- **Year-end (Dec):** Decisions delayed — reduce BOFU, maintain brand

## Budget Planning Calculator

When helping the user plan, use this template:

```
BUDGET PLANNING WORKSHEET

Total monthly budget: €_____

Campaign 1: [Name]
  - Funnel stage: BOFU / MOFU / TOFU
  - Current CPA: €_____
  - Target CPA: €_____
  - Current conversions/month: _____
  - Search IS Lost (Budget): _____%
  - Recommended budget: €_____ (___% of total)
  - Rationale: _____

Campaign 2: [Name]
  ... (repeat for each campaign)

SUMMARY:
  BOFU total: €_____ (___%)
  MOFU total: €_____ (___%)
  TOFU total: €_____ (___%)
  Testing: €_____ (___%)
  
PROJECTED OUTCOMES:
  Total leads: _____
  Blended CPA: €_____
  Estimated MQLs: _____
  Estimated SQLs: _____
  Estimated pipeline value: €_____
```

## Common Budget Mistakes in B2B

1. **Equal distribution across all campaigns** — Lazy and wasteful. A brand campaign and a display campaign should never get the same budget.
2. **All budget in TOFU** — Generates lots of cheap leads that never convert to pipeline.
3. **All budget in BOFU** — Captures existing demand but creates no new demand. Works until it doesn't.
4. **No testing budget** — The account stagnates. Always reserve 5-10% for experiments.
5. **Reacting to daily fluctuations** — B2B data is noisy with low volumes. Evaluate on 14-30 day windows minimum.
6. **Ignoring lead quality** — A €50 CPA with 5% SQL rate is worse than a €100 CPA with 20% SQL rate.
7. **Budget spread too thin** — 15 campaigns at €10/day each means none have enough data to optimize. Consolidate.

## Integration with Other Skills

- **google-ads-account-auditor:** Budget analysis is a component of the full account audit
- **pmax-auditor:** PMax budget adequacy assessment (minimum 3x CPA daily)
- **search-terms:** Identify budget waste from irrelevant search terms
- **negative-keywords:** Reduce wasted spend to free up budget for reallocation
