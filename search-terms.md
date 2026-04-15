---
name: search-terms
description: Analyze Google Ads search term reports to discover keyword opportunities and negative keyword candidates. Use when mining for high-value queries, identifying wasted spend, optimizing match types, expanding keyword lists, classifying search intent, or generating performance insights. Reveals actual user queries triggering ads and enables data-driven campaign optimization.
---

# Search Terms Analysis (B2B Specialist)

Analyze actual user queries triggering B2B ads to discover keyword opportunities, identify budget waste, detect B2C contamination, and optimize match types. In B2B, the search term report is the single most valuable optimization lever — low volumes mean every irrelevant click is proportionally more costly.

## Why Search Terms Matter More in B2B

- CPCs are 2-5x higher than B2C — one wasted click at €15 hurts
- Lower volumes mean each query represents a larger % of spend
- B2C contamination is constant (same keywords, different intent)
- Lead quality can only be assessed by analyzing what people actually searched
- Smart bidding learns from ALL conversions — including bad ones from irrelevant queries

## Core Analysis Framework

### Step 1: B2C Contamination Detection

**This is the #1 priority for any B2B search term analysis.** Before anything else, scan for non-buyer queries.

**Contamination categories to flag immediately:**

| Category | Trigger Patterns (EN) | Trigger Patterns (FR) | Action |
|----------|----------------------|----------------------|--------|
| Job seekers | job, career, salary, hiring, resume, interview, vacancy, position | emploi, recrutement, salaire, embauche, poste, offre d'emploi, CV, carrière | Negative immediately |
| Students / Academic | course, training, certification, tutorial, homework, thesis, degree, university | formation, cours, diplôme, mémoire, stage, étudiant, université, BTS, master | Negative immediately |
| Free / DIY seekers | free, open source, template, download free, DIY, homemade | gratuit, open source, modèle gratuit, télécharger, faire soi-même | Negative (unless freemium) |
| B2C consumers | personal, home, family, individual, for myself | particulier, maison, personnel, individuel, pour moi | Negative immediately |
| Competitor internal | [competitor] login, [competitor] support, [competitor] help desk, [competitor] careers | [concurrent] connexion, [concurrent] support, [concurrent] espace client | Negative immediately |
| Informational basic | what is, definition, meaning, Wikipedia, explained | c'est quoi, définition, signification, Wikipedia, explication | Evaluate — usually negative for paid |

**Quick contamination audit:** Calculate the % of spend going to these categories. In a healthy B2B account, contamination should be <5% of total spend. If >15%, it's an emergency.

### Step 2: Intent Classification

Every query falls into an intent category. In B2B, this determines whether the keyword deserves budget.

**BOFU — Transaction / Decision Intent (Fund aggressively):**
- Patterns: "pricing", "demo", "buy", "cost", "quote", "devis", "tarif", "compare", "vs", "alternative", "trial", "essai"
- Action: Add as exact match keyword, write dedicated ad copy, send to BOFU landing page
- Expected CVR: 5-15%

**MOFU — Commercial Investigation (Fund normally):**
- Patterns: "best", "top", "review", "comparison", "software", "tool", "platform", "solution", "meilleur", "comparatif", "avis", "logiciel", "outil"
- Action: Add as phrase match, comparison-focused ad copy, category landing page
- Expected CVR: 2-5%

**TOFU — Informational (Evaluate carefully):**
- Patterns: "how to", "what is", "guide", "benefits", "examples", "comment", "qu'est-ce que", "guide", "avantages", "exemples"
- Action: Only target if you have a content offer (whitepaper, webinar). Otherwise, add as negative for paid campaigns
- Expected CVR: 0.5-2%

**Non-intent — No commercial value (Exclude):**
- Patterns: job/career terms, academic terms, free/DIY terms, B2C terms (see Step 1)
- Action: Add as negative keyword immediately

### Step 3: Query Mining for Keyword Expansion

**Add as keyword when a query meets ALL these criteria:**
- 3+ conversions (or 2+ for very low volume B2B accounts)
- Conversion rate ≥ campaign average
- Cost per conversion ≤ 1.5x target CPA
- Intent is clearly commercial (BOFU or MOFU)
- Not already a keyword in the account

**Expansion priority matrix:**

| Priority | Criteria | Match Type | Action |
|----------|----------|------------|--------|
| Immediate | 5+ conversions, CVR > avg, CPA < target | Exact match | Add now, dedicated ad group if volume justifies |
| High | 3-4 conversions, CVR ≥ avg | Exact match | Add now in existing ad group |
| Medium | 1-2 conversions, CPA < target | Phrase match | Add and monitor for 2 weeks |
| Watch | 0 conversions but <€50 spend, relevant intent | — | Don't add yet, revisit after 30 more days of data |

**B2B-specific expansion considerations:**
- A query with 1 conversion at €80 CPA might be a winner if the deal value is €50,000
- Check with sales team: did this query produce a QUALIFIED lead?
- Long-tail queries in B2B often have very low volume (<10/month) but very high intent
- Don't dismiss a query just because Keyword Planner shows "low volume"

### Step 4: Negative Keyword Discovery

**High confidence — add immediately:**
- 50+ clicks AND 0 conversions AND €100+ spend
- Clearly B2C, job-seeker, student, or informational intent
- Pattern matches contamination categories from Step 1

**Medium confidence — review first:**
- 30-50 clicks AND 0 conversions
- CTR < 50% of campaign average (people click but don't convert)
- Ambiguous intent (could be B2B or B2C)

**Low confidence — monitor:**
- <30 clicks (insufficient data, especially in B2B)
- Recently appeared query
- Intent unclear

**Critical B2B rule:** Allow minimum 14-30 days of data before negativing a query. B2B conversion lag is real — someone who clicked 3 weeks ago may convert today. Check your conversion window setting.

### Step 5: N-Gram Analysis

Break queries into word fragments to find patterns at scale. Essential when you have 1,000+ unique search terms.

**How to run n-gram analysis:**
1. Export all search terms with metrics
2. Split each query into unigrams (1 word), bigrams (2 words), trigrams (3 words)
3. Aggregate metrics (impressions, clicks, cost, conversions) by n-gram
4. Sort by cost descending to find expensive patterns
5. Sort by conversions descending to find winning patterns

**What to look for:**

| N-gram Pattern | High Cost + 0 Conv | High Conv + Low CPA |
|---------------|-------------------|-------------------|
| "free" | → Negative keyword | (rare in B2B) |
| "enterprise" | Check relevance | → Scale this segment |
| "pricing" | Landing page problem | → BOFU winner, protect budget |
| "for SMB" | Wrong segment? | → Create dedicated ad group |
| "jobs" / "emploi" | → Negative immediately | (never a good sign) |

**N-gram output template:**
```
N-GRAM ANALYSIS REPORT
Period: [Date range]
Total unique search terms: ___
Total unique n-grams: ___

TOP 20 COSTLY N-GRAMS (0 conversions):
1. "free" — €___ spent, ___ clicks → NEGATIVE
2. "training" — €___ spent, ___ clicks → NEGATIVE (student intent)
...

TOP 20 CONVERTING N-GRAMS:
1. "enterprise" — ___ conversions, €___ CPA → EXPAND
2. "demo" — ___ conversions, €___ CPA → PROTECT
...
```

### Step 6: Match Type Effectiveness

Compare how each match type is contributing to performance.

```sql
SELECT 
  segments.keyword.info.match_type,
  COUNT(DISTINCT search_term_view.search_term) as unique_queries,
  SUM(metrics.clicks) as total_clicks,
  SUM(metrics.cost_micros) / 1000000 as total_cost,
  SUM(metrics.conversions) as total_conversions,
  SAFE_DIVIDE(SUM(metrics.cost_micros), SUM(metrics.conversions)) / 1000000 as cpa
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
GROUP BY segments.keyword.info.match_type
```

**Healthy B2B match type distribution:**
| Match Type | % of Spend | Expected CPA vs Avg |
|-----------|-----------|-------------------|
| Exact | 30-50% | 0.8x-1.0x (best efficiency) |
| Phrase | 30-40% | 1.0x-1.2x |
| Broad | 10-25% | 1.2x-1.8x (higher if no smart bidding) |

**Red flags:**
- Broad match > 50% of spend → too much waste likely
- Exact match CPA worse than broad → keyword selection issue
- One match type driving 90%+ of conversions → missing opportunities on other types

## Google Ads API Queries

### Full Search Term Report
```sql
SELECT 
  search_term_view.search_term,
  segments.keyword.info.text,
  segments.keyword.info.match_type,
  search_term_view.status,
  campaign.name,
  ad_group.name,
  metrics.clicks,
  metrics.impressions,
  metrics.ctr,
  metrics.cost_micros,
  metrics.conversions,
  metrics.conversions_value,
  metrics.average_cpc
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
  AND metrics.clicks > 0
ORDER BY metrics.cost_micros DESC
```

### High-Spend Zero-Conversion Queries
```sql
SELECT 
  search_term_view.search_term,
  campaign.name,
  metrics.clicks,
  metrics.cost_micros,
  metrics.conversions
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
  AND metrics.conversions = 0
  AND metrics.cost_micros > 50000000
ORDER BY metrics.cost_micros DESC
LIMIT 50
```

## Analysis Workflow Cadence

### Weekly (30 minutes)
1. Pull search terms sorted by cost, last 7 days
2. Scan top 30 queries for B2C contamination
3. Add emergency negatives
4. Flag expansion candidates for review

### Bi-weekly (1 hour)
1. Full search term export, last 30 days
2. Run n-gram analysis
3. Classify by intent (BOFU/MOFU/TOFU/Non-intent)
4. Generate negative keyword list
5. Generate keyword expansion list
6. Update match type analysis

### Monthly (2 hours)
1. Deep-dive n-gram analysis with full metrics
2. Cross-reference with CRM data (which queries produced SQLs?)
3. Match type effectiveness review
4. Campaign structure recommendations based on query patterns
5. Report to client with waste identified and budget saved

## Search Term Report Output Template

```
SEARCH TERM ANALYSIS REPORT
Account: [Name]
Period: [Date range]
Total queries analyzed: ___
Total spend analyzed: €___

B2C CONTAMINATION:
- Contamination rate: ___% of spend
- Wasted spend on non-buyer queries: €___
- Queries flagged: ___

KEYWORD EXPANSION OPPORTUNITIES:
| Query | Clicks | Conv | CPA | Recommended Match | Funnel |
|-------|--------|------|-----|------------------|--------|
| ... | ... | ... | ... | Exact | BOFU |

NEGATIVE KEYWORD CANDIDATES:
| Query | Clicks | Cost | 0 Conv | Category | Match Type |
|-------|--------|------|--------|----------|------------|
| ... | ... | €... | ✓ | Job seeker | Phrase |

MATCH TYPE ANALYSIS:
| Type | Spend % | CPA | Conv % | Recommendation |
|------|---------|-----|--------|----------------|
| Exact | ...% | €... | ...% | ... |

ESTIMATED MONTHLY SAVINGS: €___
```

## Common B2B Search Term Mistakes

1. **Not checking search terms weekly** — In B2B, one week of B2C contamination can waste €500+
2. **Negating too aggressively on low data** — 10 clicks and 0 conversions means nothing in B2B. Wait for 30+ clicks minimum
3. **Ignoring lead quality** — A query producing 5 "conversions" that are all junk is worse than a query producing 1 real opportunity
4. **Not cross-referencing with CRM** — Google Ads conversions ≠ qualified leads. Ask sales which queries produce real pipeline
5. **Missing French-specific contamination** — "formation", "stage", "emploi", "gratuit" are the top French B2B polluters
6. **Same analysis for Search and PMax** — PMax search terms are limited and behave differently. Analyze separately

## Integration with Other Skills

- **negative-keywords:** Primary source for negative keyword discovery and list management
- **keyword-research-b2b:** Search terms reveal real buyer language for keyword expansion
- **rsa-generator:** High-performing search terms inspire headline copy
- **google-ads-account-auditor:** Search term quality is a key audit component
- **budget-allocator:** Waste identified in search terms frees budget for reallocation
- **pmax-auditor:** Apply search term insights to PMax campaign optimization
