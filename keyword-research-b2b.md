---
name: keyword-research-b2b
description: Research and build keyword lists for B2B Google Ads campaigns with focus on commercial intent, funnel stage mapping, and B2C exclusion. Use when the user asks to find keywords, build keyword lists, do keyword research, identify new keyword opportunities, expand campaigns, "find me keywords for", "what keywords should I target", "recherche de mots-clés", "keyword ideas", "keyword strategy", "keyword mapping", "which keywords to bid on", "keyword planning", "keyword expansion", or any request to discover, organize, or evaluate keywords for B2B paid search. Also trigger when the user describes their B2B product/service and wants keyword suggestions, or when they want to map keywords to landing pages or ad groups.
---

# Keyword Research B2B (Google Ads)

Framework for building high-quality keyword lists specifically for B2B Google Ads campaigns. B2B keyword research is fundamentally different from B2C — lower volumes, higher CPCs, longer sales cycles, and the critical need to filter out non-buyer intent.

## Core Principle

In B2B, the right 50 keywords outperform the wrong 500. Quality of intent beats quantity of traffic every time. Every keyword must pass one test: "Would a potential buyer with budget authority search this?"

## Keyword Research Process

### Step 1: Define the Buyer Context

Before generating any keywords, understand the business context. Ask the user:

**Required inputs:**
- What product/service do you sell? (be specific)
- Who is the buyer? (job title, seniority, department)
- What problem does it solve? (in the buyer's words, not marketing speak)
- Who are your top 3 competitors?
- What's the average deal value?
- What does the sales cycle look like?
- What geographic markets do you target?
- What languages do your buyers search in?

**Optional but valuable:**
- Existing Google Ads search term reports (goldmine for real query data)
- CRM data on closed-won deals (what keywords drove actual revenue?)
- Sales call recordings or FAQ from the sales team
- Competitor landing pages or ads

### Step 2: Map the Buyer Journey to Keyword Intent

Every keyword belongs to a funnel stage. This determines bidding, ad copy, landing page, and budget allocation.

**BOFU — Decision Stage (Highest value)**
The buyer knows what they want and is evaluating solutions.

| Intent Pattern | Examples | Signal |
|---------------|----------|--------|
| [Product] + pricing/cost/tarif | "crm pricing", "erp software cost" | Ready to buy |
| [Product] + demo/trial | "project management tool demo" | Evaluation mode |
| [Product] + vs/comparison/alternative | "hubspot vs salesforce", "alternative à monday" | Shortlist phase |
| [Competitor] + alternative | "jira alternative", "alternative zendesk" | Actively switching |
| [Product] + reviews/avis | "freshdesk reviews", "avis pipedrive" | Validation |
| Buy/purchase/achat + [product] | "buy crm software", "acheter logiciel rh" | Transaction intent |
| [Product] + for [industry/size] | "crm for startups", "erp pour pme" | Specific fit |
| [Product] + integration | "crm integration salesforce" | Technical evaluation |

**MOFU — Consideration Stage (Medium value)**
The buyer knows they have a problem and is exploring solution categories.

| Intent Pattern | Examples | Signal |
|---------------|----------|--------|
| Best + [category] | "best project management tools", "meilleur logiciel comptabilité" | Researching options |
| [Category] + software/tool/platform | "inventory management software", "outil de gestion de projet" | Category search |
| How to + [problem] + tool/solution | "how to automate invoicing", "comment automatiser facturation" | Problem-aware |
| [Category] + for [segment] | "accounting software for agencies" | Segment-specific need |
| Top/leading + [category] | "top HR platforms 2024" | List-building |
| [Problem] + solution | "employee onboarding solution" | Problem-solution match |

**TOFU — Awareness Stage (Lower value for paid, consider SEO instead)**
The buyer is exploring the problem space. Expensive to convert, use sparingly in paid.

| Intent Pattern | Examples | Signal |
|---------------|----------|--------|
| What is + [concept] | "what is a crm", "qu'est-ce qu'un erp" | Early education |
| How to + [broad problem] | "how to improve customer retention" | Problem discovery |
| [Industry] + trends/statistics | "saas churn statistics 2024" | Research phase |
| [Concept] + guide/definition | "data governance guide" | Learning mode |
| Benefits of + [concept] | "benefits of marketing automation" | Pre-consideration |

**Important:** TOFU keywords in paid search have CPAs 3-10x higher than BOFU. Only use them when BOFU is fully funded, or for content offers (whitepaper, webinar) with strong nurture sequences.

### Step 3: Generate Keywords Using the Seed-Expand-Filter Method

#### Phase A: Seed Keywords

Build seed keywords from 6 sources:

**1. Product/Service terms**
```
[Your product name]
[Product category]
[Product type] + software/tool/platform/solution
```

**2. Problem terms**
```
[Problem your product solves]
How to [solve problem]
[Problem] + solution/fix/improve
```

**3. Competitor terms**
```
[Competitor name]
[Competitor name] + alternative
[Competitor name] + vs
[Competitor name] + pricing
```

**4. Industry/vertical terms**
```
[Category] + for [industry]
[Category] + [industry] specific
[Industry] + [product type]
```

**5. Buyer role terms**
```
[Category] + for [job title]
[Job title] + tools
[Department] + software
```

**6. Use case terms**
```
[Specific use case] + software
[Workflow] + automation
[Task] + tool
```

#### Phase B: Keyword Expansion

For each seed, expand systematically:

**Modifier matrix:**
Apply these modifiers to each seed keyword to generate variations:

| Modifier Type | Examples | Purpose |
|--------------|----------|---------|
| Intent modifiers | buy, get, find, compare, pricing, demo, trial, free | Signal purchase intent |
| Quality modifiers | best, top, leading, professional, enterprise | Filter for quality seekers |
| Segment modifiers | for SMB, for enterprise, for startups, pour PME | Target company size |
| Industry modifiers | for SaaS, for manufacturing, for healthcare | Target verticals |
| Geography modifiers | [city], [country], [region] | Local targeting |
| Time modifiers | 2024, 2025, new, latest | Freshness intent |
| Feature modifiers | with API, cloud-based, open source, integrations | Technical requirements |
| Comparison modifiers | vs, versus, compared to, alternative, or | Competitive research |

**Expansion formula:**
```
For each seed keyword:
  → Add intent modifiers (pricing, demo, buy)
  → Add quality modifiers (best, top, enterprise)
  → Add segment modifiers (for SMB, for startups)
  → Add industry modifiers (for SaaS, for retail)
  → Cross with match types (exact, phrase, broad)
```

#### Phase C: Filter and Qualify

This is the critical B2B step. Remove everything that doesn't pass the buyer intent test.

**Mandatory exclusion patterns (B2C / non-buyer intent):**

| Category | Keywords to Exclude | Why |
|----------|-------------------|-----|
| Job seekers | job, career, salary, hiring, recrutement, emploi, offre, poste | Not buyers |
| Students | course, training, certification, tutorial, formation, cours, gratuit, free | Not buyers (usually) |
| DIY/Free seekers | free, open source, template, gratuit, excel, google sheets | Won't pay |
| Internal info | [competitor] login, [competitor] support, [competitor] careers | Wrong intent |
| B2C variations | personal, home, family, individual, particulier | Wrong market |
| How-to (basic) | how to use excel, what is a spreadsheet | Too basic |
| Academic | research paper, thesis, study, academic, mémoire | Not commercial |

**Intent scoring matrix:**

Score each keyword 1-5 on buyer intent:

| Score | Intent Level | Example | Action |
|-------|-------------|---------|--------|
| 5 | Ready to buy | "crm software pricing enterprise" | Bid aggressively, BOFU LP |
| 4 | Evaluating | "best crm for B2B sales teams" | Strong bid, comparison LP |
| 3 | Problem-aware | "how to improve sales pipeline management" | Moderate bid, content offer |
| 2 | Exploring | "sales pipeline best practices" | Low bid or SEO only |
| 1 | Informational | "what is a sales pipeline" | Skip for paid, use for SEO |

**Only keywords scoring 3+ should enter your paid campaigns.** Scores 1-2 belong in SEO or content marketing.

### Step 4: Organize into Campaign/Ad Group Structure

**Grouping principles:**
- Group by intent (not by keyword similarity)
- Each ad group should contain keywords that deserve the same ad copy and landing page
- 5-20 keywords per ad group is the sweet spot
- Never mix BOFU and TOFU keywords in the same ad group

**Recommended structure template:**

```
Campaign: [Product] - Brand
  └── AG: Brand Exact
  └── AG: Brand + Modifiers (pricing, demo, reviews)

Campaign: [Product] - BOFU Non-Brand
  └── AG: [Category] + Pricing/Cost
  └── AG: [Category] + Demo/Trial
  └── AG: [Category] + For [Segment]
  └── AG: [Competitor] Alternatives

Campaign: [Product] - MOFU Category
  └── AG: Best [Category]
  └── AG: [Category] Software/Tools
  └── AG: [Problem] Solution

Campaign: [Product] - Competitor
  └── AG: [Competitor 1] Name
  └── AG: [Competitor 2] Name
  └── AG: [Competitor 3] Name
```

### Step 5: Estimate Volume and Feasibility

**For each keyword group, estimate:**
- Monthly search volume (Google Keyword Planner or third-party tools)
- Estimated CPC (top of page bid)
- Competition level (low/medium/high)
- Estimated monthly cost (volume × CPC × estimated CTR)
- Expected conversions (monthly cost / target CPA)

**B2B reality check:**
- Many B2B keywords have <100 searches/month — this is normal
- Low volume ≠ low value. A keyword with 30 searches/month at €2,000 deal value is worth targeting
- Aggregate low-volume keywords into phrase/broad match ad groups
- Don't discard a keyword just because Keyword Planner shows low volume

**Volume thresholds for B2B:**
| Monthly Volume | Strategy |
|---------------|----------|
| 0-10 | Combine with related terms in broad/phrase match |
| 10-50 | Phrase match, monitor closely |
| 50-200 | Exact + phrase match, dedicated ad group |
| 200-1000 | Full ad group with RSA variations |
| 1000+ | Rare in B2B niche — verify it's not B2C leaking in |

## Keyword Research Output Template

Deliver keyword research in this structured format:

```
KEYWORD RESEARCH DELIVERABLE

Client: [Name]
Product/Service: [Description]
Target Market: [Geo + Segment]
Date: [Date]

SUMMARY:
- Total keywords identified: ___
- BOFU keywords: ___ (estimated monthly volume: ___)
- MOFU keywords: ___ (estimated monthly volume: ___)
- Competitor keywords: ___ (estimated monthly volume: ___)
- Negative keywords: ___ terms to exclude

CAMPAIGN 1: [Name]
  Ad Group 1: [Theme]
    Keywords:
    - [keyword 1] | Match: Exact | Vol: ___ | CPC: €___ | Intent: 5/5
    - [keyword 2] | Match: Phrase | Vol: ___ | CPC: €___ | Intent: 4/5
    Recommended LP: [URL or description]
    Recommended CTA: [Demo / Guide / Trial]
    
  Ad Group 2: [Theme]
    ...

NEGATIVE KEYWORD LIST:
  - [term 1] — reason: job seeker
  - [term 2] — reason: B2C
  - [term 3] — reason: student/free
  ...

ESTIMATED MONTHLY PROJECTIONS:
  Total spend: €___
  Total clicks: ___
  Total conversions: ___
  Blended CPA: €___
  BOFU CPA: €___
  MOFU CPA: €___
```

## Language-Specific Considerations

### French B2B keyword nuances
- "Logiciel" vs "software" — both are searched in France, test both
- "Outil" (tool) — very common modifier in French B2B
- "Solution" — overused but still searched
- "Gratuit" — add as negative unless offering a freemium model
- "Avis" — French equivalent of "reviews", strong BOFU signal
- "Comparatif" — stronger than "vs" in French search behavior
- "Pour entreprise" / "pour PME" / "pour TPE" — segment modifiers
- "Devis" (quote request) — extremely high intent in French B2B

### English B2B keyword nuances
- "Enterprise" vs "SMB" vs "startup" — critical segmentation
- "Platform" vs "software" vs "tool" — different perceived scale
- "ROI" as modifier — strong B2B signal
- "Workflow" — increasingly searched in B2B automation

### Multilingual accounts
- Never assume direct translation works — search behavior differs by market
- Run separate keyword research per language
- CPCs vary dramatically by language/market (FR keywords often cheaper than EN)
- Match type behavior differs — broad match in FR is less reliable due to smaller datasets

## Common B2B Keyword Research Mistakes

1. **Starting with Keyword Planner only** — KP hides long-tail B2B queries. Supplement with search term reports, competitor analysis, and buyer interviews.
2. **Ignoring competitor brand keywords** — In B2B, conquesting works when your product has a clear differentiator.
3. **Targeting B2C-heavy terms** — "CRM" alone is mostly B2C traffic. "CRM for B2B sales teams" is the real keyword.
4. **Volume obsession** — The best B2B keywords often have <100 monthly searches. That's fine.
5. **No negative keyword planning** — Do negatives research at the same time as positive research, not after.
6. **Same keywords for SEO and PPC** — Different strategies. Paid should focus on high-intent, SEO on informational.
7. **Forgetting branded variations** — Misspellings, abbreviations, and product line names are easy wins.
8. **No funnel stage mapping** — Mixing "what is CRM" and "CRM pricing" in the same campaign kills performance.

## Integration with Other Skills

- **search-terms:** Analyze existing search term reports to discover new keyword opportunities
- **negative-keywords:** Build negative keyword lists alongside positive keyword research
- **rsa-generator:** Generate ad copy aligned with keyword themes per ad group
- **google-ads-account-auditor:** Keyword strategy is a key component of the full account audit
- **budget-allocator:** Use keyword estimates to project budget needs per campaign
