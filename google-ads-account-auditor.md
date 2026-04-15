---
name: google-ads-account-auditor
description: Comprehensive Google Ads account audit framework specialized for B2B lead generation. Use when evaluating account health, reviewing campaign structure, analyzing bidding strategies, checking conversion tracking setup, assessing Quality Scores, reviewing ad extensions, or generating full audit reports. Trigger whenever the user mentions "audit", "account review", "account health", "campaign structure", "what's wrong with my account", "account checkup", "Google Ads review", "improve my account", "diagnose my campaigns", or any request to evaluate or improve overall Google Ads account performance. Also trigger when the user uploads Google Ads exports, performance reports, or change history logs and asks for analysis.
---

# Google Ads Account Auditor (B2B Specialist)

Complete audit framework for Google Ads accounts focused on B2B lead generation. Covers account structure, conversion tracking, bidding, Quality Score, ad extensions, audience strategy, and competitive positioning.

## When to Use This Skill

Run a full audit when:
- Onboarding a new B2B client
- Performance has declined without obvious cause
- CPA has increased or lead quality has dropped
- Before scaling budget significantly
- Quarterly strategic reviews
- The account hasn't been audited in 90+ days

## Audit Framework (10 Critical Components)

### 1. Conversion Tracking & Attribution

This is the foundation — if tracking is broken, everything else is meaningless.

**Critical checks:**
- Primary conversion actions correctly configured (lead form submissions, demo requests, phone calls — NOT page views or time on site)
- Secondary conversions properly tagged as "observe only" (not included in bidding)
- Enhanced Conversions for Leads enabled (offline conversion import from CRM)
- Google Ads tag + GA4 working in parallel with no double-counting
- Attribution model set to data-driven (or last-click if <300 conversions/month)
- Conversion window appropriate for B2B sales cycle (typically 30-90 days)
- Micro-conversions tracked separately (PDF downloads, pricing page views, chatbot engagement)

**B2B-specific red flags:**
- No offline conversion import (CRM data not flowing back)
- All conversions weighted equally (a whitepaper download ≠ a demo request)
- Conversion window too short for a long B2B sales cycle
- No conversion value differentiation between lead types

**API Query:**
```sql
SELECT 
  conversion_action.id,
  conversion_action.name,
  conversion_action.status,
  conversion_action.category,
  conversion_action.primary_for_goal,
  conversion_action.attribution_model_settings.attribution_model,
  conversion_action.click_through_lookback_window_days,
  conversion_action.value_settings.default_value
FROM conversion_action
WHERE conversion_action.status = 'ENABLED'
```

### 2. Account & Campaign Structure

B2B accounts need a clean, intent-aligned structure that respects limited budgets.

**Recommended B2B structure:**
- Separate campaigns by funnel stage (TOFU awareness / MOFU consideration / BOFU decision)
- Separate brand vs. non-brand campaigns (always)
- Separate by product line or service offering when budgets allow
- Geographic segmentation only if performance varies significantly by region

**Structure scoring:**
| Pattern | Score | Impact |
|---------|-------|--------|
| Intent-based segmentation (BOFU/MOFU/TOFU) | Excellent | Bid control per funnel stage |
| Brand isolated in own campaign | Excellent | Protects brand CPA metrics |
| Single campaign catch-all | Poor | No bid differentiation |
| Over-fragmented (20+ campaigns, <50 clicks/campaign/month) | Poor | Insufficient data per campaign |
| SKAGs (single keyword ad groups) | Outdated | Google's matching has evolved |

**Campaign count guidelines for B2B:**
- Small accounts (<€5k/month): 3-5 campaigns max
- Medium accounts (€5k-€20k/month): 5-10 campaigns
- Large accounts (€20k+/month): 10-20 campaigns, no more unless very justified

**Red flags:**
- Campaigns with <30 conversions/month on tCPA or tROAS bidding
- Multiple campaigns competing for the same keywords
- No brand campaign separation
- Geographic targeting overlaps between campaigns

### 3. Keyword Strategy & Match Types

In B2B, keyword strategy is where most budget waste happens due to B2C contamination.

**Audit checklist:**
- Keyword intent alignment: are keywords targeting buyers, not job seekers or students?
- Match type distribution: healthy B2B mix is ~40% exact, ~40% phrase, ~20% broad (with smart bidding only)
- Broad match usage: only acceptable with smart bidding + robust negative keyword lists
- Keyword overlap: check for cannibalization across ad groups/campaigns
- Low-volume keywords: identify and consolidate or pause
- Search term report review: look for B2C, informational, and irrelevant queries

**B2B keyword red flags:**
- "free", "template", "example", "job", "salary", "career", "internship", "cours", "formation" appearing in search terms
- Broad match without smart bidding = guaranteed waste
- No negative keyword lists applied
- Keywords with 0 conversions after 2x target CPA spend

**Keyword health scoring:**
| Metric | Poor | Acceptable | Strong |
|--------|------|------------|--------|
| % of keywords with impressions | <30% | 30-60% | >60% |
| % of budget on converting keywords | <40% | 40-70% | >70% |
| Avg keyword Quality Score | <5 | 5-7 | >7 |
| Search term relevance rate | <50% | 50-75% | >75% |

### 4. Bidding Strategy Assessment

Bidding errors are the #1 silent budget killer in B2B accounts.

**Strategy evaluation by scenario:**
| Scenario | Recommended Strategy | Why |
|----------|---------------------|-----|
| <15 conversions/month | Manual CPC or Maximize Clicks (capped) | Not enough data for smart bidding |
| 15-30 conversions/month | Maximize Conversions (no target) | Let Google learn |
| 30-50 conversions/month | Target CPA | Sufficient data |
| 50+ conversions/month + revenue data | Target ROAS | Optimize for value |
| Brand campaigns | Manual CPC or Target Impression Share | Control brand presence |

**Common B2B bidding mistakes:**
- Using tCPA with <30 conversions/month (learning phase never exits)
- Setting tCPA too low (starving campaigns of budget)
- Not differentiating bids by device (B2B = desktop-heavy)
- Using Maximize Conversions without a cap (Google will spend everything)
- Same bidding strategy on brand and non-brand campaigns

**API Query:**
```sql
SELECT 
  campaign.id,
  campaign.name,
  campaign.bidding_strategy_type,
  campaign.target_cpa.target_cpa_micros,
  metrics.conversions,
  metrics.cost_micros,
  metrics.average_cpc
FROM campaign
WHERE campaign.status = 'ENABLED'
  AND segments.date DURING LAST_30_DAYS
```

### 5. Quality Score Analysis

Quality Score directly impacts CPC and ad position. In B2B where CPCs are already high, poor QS is extremely costly.

**Component breakdown:**
- Expected CTR: How likely your ad is to be clicked
- Ad Relevance: How closely your ad matches the search intent
- Landing Page Experience: Post-click experience quality

**Audit actions by QS range:**
| Quality Score | Action |
|---------------|--------|
| 1-3 | Pause or completely restructure — these keywords are draining budget |
| 4-5 | Review ad copy relevance and landing page alignment |
| 6-7 | Optimize — test new ad copy, improve landing page speed |
| 8-10 | Protect and scale — these are your winners |

**B2B-specific QS issues:**
- Generic landing pages (homepage instead of dedicated landing page per service)
- Slow landing page load time (>3 seconds on mobile)
- Mismatch between keyword intent and ad copy messaging
- No clear CTA on landing page (B2B often buries the form)

**API Query:**
```sql
SELECT
  ad_group_criterion.keyword.text,
  ad_group_criterion.quality_info.quality_score,
  ad_group_criterion.quality_info.creative_quality_score,
  ad_group_criterion.quality_info.post_click_quality_score,
  ad_group_criterion.quality_info.search_predicted_ctr,
  metrics.impressions,
  metrics.cost_micros
FROM keyword_view
WHERE campaign.status = 'ENABLED'
  AND ad_group_criterion.status = 'ENABLED'
  AND segments.date DURING LAST_30_DAYS
```

### 6. Ad Copy & RSA Performance

**RSA audit checklist:**
- At least 1 RSA per ad group with "Good" or "Excellent" Ad Strength
- 15 unique headlines used (not repetitive variations)
- Headlines include: keyword insertion, benefit-driven, CTA, social proof, differentiation
- 4 unique descriptions covering different value propositions
- Pin usage: strategic only (don't over-pin, it kills optimization)
- Ad customizers used where relevant (location, countdown, audience)

**B2B ad copy must-haves:**
- Clear differentiation from B2C competitors on the same keywords
- Professional tone with concrete proof points (ROI stats, client logos, case studies)
- CTA adapted to funnel stage ("Get a Demo" for BOFU, "Download the Guide" for TOFU)
- No generic CTAs like "Learn More" or "Click Here" on BOFU campaigns

**Performance benchmarks (B2B):**
| Metric | Below Average | Average | Strong |
|--------|---------------|---------|--------|
| CTR (Search) | <2% | 2-4% | >4% |
| CTR (Brand) | <10% | 10-20% | >20% |
| Ad Strength | Poor/Average | Good | Excellent |

### 7. Ad Extensions / Assets

Extensions increase ad real estate and improve CTR by 10-15% on average.

**Required extensions for B2B:**
- Sitelinks (4+ with descriptions): pricing, case studies, demo, about us
- Callouts (4+): "Free Consultation", "ISO Certified", "24/7 Support", etc.
- Structured snippets: service catalog, industry list, product types
- Call extension: with business hours scheduling
- Lead form extension: test if it drives quality leads
- Image extensions: product screenshots, team photos, logos

**Often missing in B2B accounts:**
- Business name & logo assets
- Promotion extensions (even B2B runs promos: free audit, discounted onboarding)
- Location extensions (for companies with offices)

### 8. Audience Strategy

B2B audience targeting is massively underutilized in most accounts.

**Audit checklist:**
- Remarketing lists active (website visitors, converters, YouTube viewers)
- Customer Match uploaded (email lists from CRM)
- In-market audiences relevant to B2B vertical applied in observation mode
- Similar audiences / lookalikes based on converters
- Audience exclusions in place (existing customers, competitors, job seekers)
- RLSA campaigns set up for high-value remarketing

**B2B audience red flags:**
- No remarketing lists at all
- Remarketing window too short (<90 days for long B2B cycles)
- No Customer Match integration with CRM
- No audience bid adjustments on observation audiences
- Audiences applied in targeting mode on Search (too restrictive for B2B)

### 9. Device & Schedule Analysis

B2B has distinct usage patterns that must be reflected in bid adjustments.

**Typical B2B patterns:**
- Desktop dominates (60-80% of conversions)
- Mobile for awareness, desktop for conversion
- Business hours (Mon-Fri 8am-6pm) deliver best lead quality
- Evenings and weekends generate lower-quality leads at similar CPAs

**Audit actions:**
- Compare CPA and conversion rate by device — adjust bids accordingly
- Review hour-of-day performance — reduce or pause bids overnight if lead quality is poor
- Check day-of-week data — weekend performance often needs bid reduction in B2B
- Verify ad scheduling is set (not running 24/7 by default)

### 10. Competitive & Share of Voice Analysis

**Metrics to review:**
- Search Impression Share: what % of eligible impressions you're capturing
- Search Lost IS (Budget): how much you're losing due to budget constraints
- Search Lost IS (Rank): how much you're losing due to ad rank
- Overlap rate with key competitors
- Outranking share vs. competitors

**B2B benchmarks:**
| Metric | Concerning | Acceptable | Strong |
|--------|-----------|------------|--------|
| Brand Search IS | <80% | 80-95% | >95% |
| Non-brand Search IS | <10% | 10-30% | >30% |
| Lost IS (Budget) | >30% | 10-30% | <10% |
| Top of Page Rate (Brand) | <70% | 70-90% | >90% |

**API Query:**
```sql
SELECT 
  campaign.name,
  metrics.search_impression_share,
  metrics.search_budget_lost_impression_share,
  metrics.search_rank_lost_impression_share,
  metrics.search_top_impression_percentage,
  metrics.search_absolute_top_impression_percentage
FROM campaign
WHERE campaign.status = 'ENABLED'
  AND campaign.advertising_channel_type = 'SEARCH'
  AND segments.date DURING LAST_30_DAYS
```

## Health Score Calculation (100-Point System)

| Component | Weight | Scoring Criteria |
|-----------|--------|------------------|
| Conversion Tracking | 20 pts | Complete + offline import (20), Basic setup (12), Broken/missing (0) |
| Account Structure | 15 pts | Intent-aligned + brand separated (15), Functional (10), Messy (0) |
| Keyword Strategy | 15 pts | Clean + relevant SQR (15), Some waste (8), Major leaks (0) |
| Bidding Strategy | 10 pts | Aligned to data volume (10), Suboptimal (5), Wrong strategy (0) |
| Quality Score | 10 pts | Avg QS >7 (10), QS 5-7 (6), QS <5 (0) |
| Ad Copy & RSA | 10 pts | Good/Excellent strength (10), Average (5), Poor (0) |
| Extensions | 5 pts | All relevant active (5), Partial (3), None (0) |
| Audience Strategy | 5 pts | Full stack (5), Basic remarketing (3), None (0) |
| Device & Schedule | 5 pts | Optimized (5), Default (2), Wasteful (0) |
| Competitive Position | 5 pts | Strong IS + brand protected (5), Gaps (3), Losing IS (0) |

**Score interpretation:**
- 90-100: Excellent — fine-tune and scale
- 75-89: Good — targeted optimizations will compound
- 60-74: Fair — significant improvement opportunities exist
- 45-59: Poor — structural issues need fixing before spending more
- <45: Critical — stop scaling, fix foundations first

## Audit Report Structure

**Executive Summary:**
- Overall health score with visual gauge
- Top 3 critical findings
- Estimated impact of fixes (projected CPA reduction or lead volume increase)
- Priority action plan (immediate / this week / this month)

**Detailed Findings (per component):**
For each of the 10 components:
1. Current status with evidence
2. Score with justification
3. Specific issues found
4. Recommended fixes with step-by-step instructions
5. Expected impact of each fix

**B2B-Specific Recommendations:**
- Lead quality improvement strategies
- CRM integration optimization
- Sales alignment recommendations (MQL → SQL feedback loop)
- Budget reallocation proposal based on funnel stage

**Action Plan:**
- Immediate (this week): Critical fixes — tracking, budget leaks, major waste
- Short-term (2-4 weeks): Structural improvements — reorganize, test bidding, add audiences
- Medium-term (1-3 months): Growth plays — scale winners, test new channels, competitive moves

## Integration with Other Skills

- **search-terms:** Deep-dive into search term analysis during keyword strategy audit
- **negative-keywords:** Build and apply negative keyword lists based on audit findings
- **rsa-generator:** Rebuild RSAs for ad groups with Poor/Average Ad Strength
- **pmax-auditor:** If the account includes PMax campaigns, run dedicated PMax audit
- **shopping-feed:** If B2B e-commerce, audit product feed quality
