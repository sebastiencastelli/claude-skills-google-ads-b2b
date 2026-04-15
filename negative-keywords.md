---
name: negative-keywords
description: Manage Google Ads negative keywords to prevent ads from showing for irrelevant searches. Use when analyzing search terms, reducing wasted spend, improving CTR and conversion rates, managing negative keyword lists, or implementing automated negative keyword discovery. Improves CTR by 10-25% and reduces wasted spend by 10-20%.
---

# Negative Keywords Management (B2B Specialist)

Prevent ads from showing for irrelevant searches through strategic negative keyword implementation. In B2B, negative keywords are as important as positive keywords — they're your first line of defense against B2C contamination, job seekers, students, and freebie hunters that inflate CPCs and pollute smart bidding data.

## Why Negatives Are Critical in B2B

- B2B keywords overlap heavily with B2C queries ("CRM" = business buyer OR person managing their contacts)
- Job seekers use the same terms as buyers ("marketing automation" = looking for a tool OR looking for a job)
- Students research the same topics ("supply chain management" = buying software OR writing a thesis)
- Every unqualified click teaches smart bidding the wrong lesson
- A €15 CPC wasted on a student is budget that could have reached a VP with a €100k deal

## Match Type Behavior (Critical — Different from Positive Keywords)

Negative keywords do NOT match close variants, synonyms, or misspellings. You must add every variation explicitly.

| Match Type | Syntax | What it Blocks | What it Doesn't Block |
|------------|--------|---------------|----------------------|
| Negative Broad | keyword | Queries containing ALL terms (any order) | Queries missing one or more terms |
| Negative Phrase | "keyword" | Queries containing the exact phrase in order | Queries with words inserted between terms |
| Negative Exact | [keyword] | Only that precise query | Any variation, even adding one word |

**Example:** Negative broad `free software` blocks "free crm software" and "software free trial guide" but does NOT block "free crm" or "software pricing"

**Critical rule:** Negative keywords don't catch misspellings. If you negative "training", queries for "traning" or "trainning" still trigger your ads. Add common misspellings for high-volume negatives.

## B2B Negative Keyword Starter Lists

Apply these lists on Day 1 of any B2B account. They prevent the most common sources of wasted spend.

### List 1: Job Seekers & Careers (Apply to ALL campaigns)

**English:**
```
job, jobs, career, careers, salary, salaries, hiring, hire, recruit, recruiting, recruitment, recruiter, resume, CV, cover letter, interview, interviews, vacancy, vacancies, position, positions, employment, employer, employee, intern, internship, apprentice, apprenticeship, work from home, remote job, job description, job posting, glassdoor, indeed, linkedin jobs, ziprecruiter, job application, apply for job, working at, work at
```

**French:**
```
emploi, emplois, recrutement, recruter, salaire, salaires, embauche, embaucher, carrière, carrières, offre d'emploi, offres d'emploi, poste, postes, CV, lettre de motivation, entretien d'embauche, candidature, candidater, postuler, stage, stages, stagiaire, alternance, alternant, intérim, CDI, CDD, travailler chez, fiche de poste, annonce emploi, pôle emploi, indeed, linkedin emploi
```

### List 2: Students & Education (Apply to ALL campaigns)

**English:**
```
course, courses, training, tutorial, tutorials, certification, certifications, class, classes, degree, university, college, school, student, students, homework, assignment, thesis, dissertation, academic, study, studies, learn, learning, education, educational, exam, exams, textbook, syllabus, lecture, scholarship, MBA, masters, bachelor, professor, curriculum
```

**French:**
```
formation, formations, cours, tutoriel, certification, diplôme, université, école, étudiant, étudiants, BTS, DUT, licence, master, mémoire, thèse, stage étudiant, exercice, examen, examens, apprendre, apprentissage, scolaire, académique, professeur, programme scolaire, bourse, bac, brevet
```

### List 3: Free & DIY (Apply to non-brand campaigns)

**English:**
```
free, freeware, open source, opensource, template, templates, free download, free trial, free version, free alternative, cheap, cheapest, budget, low cost, DIY, do it yourself, homemade, how to build, how to make, how to create yourself, excel template, google sheets, spreadsheet
```

**French:**
```
gratuit, gratuits, gratuite, gratuites, open source, modèle gratuit, template gratuit, télécharger gratuitement, version gratuite, alternative gratuite, pas cher, bon marché, économique, low cost, faire soi-même, à faire soi-même, bricolage, modèle Excel, tableau Excel, Google Sheets
```

**Note:** Be careful with "free trial" / "essai gratuit" — if you offer a free trial, do NOT negative these terms. Only negative "free" in isolation or "free alternative."

### List 4: B2C / Personal Use (Apply to ALL campaigns)

**English:**
```
personal, home, family, individual, consumer, residential, household, for myself, my own, home use, personal use, small business (evaluate — may be relevant for some B2B), hobby, hobbyist
```

**French:**
```
particulier, particuliers, personnel, maison, famille, individuel, consommateur, résidentiel, pour moi, usage personnel, à domicile, loisir, loisirs, amateur
```

### List 5: Informational / Wikipedia (Apply to BOFU campaigns only)

**English:**
```
what is, definition, meaning, Wikipedia, explain, explained, history of, overview, introduction, basics, beginner, beginners guide, for dummies, 101, fundamentals
```

**French:**
```
c'est quoi, définition, signification, Wikipedia, expliquer, explication, histoire de, introduction, bases, débutant, pour les nuls, fondamentaux
```

**Important:** Do NOT apply this list to MOFU or TOFU campaigns — informational queries can be valuable if you have content offers.

### List 6: Industry-Specific Negatives

Customize per client's industry. Common examples:

**SaaS / Software:**
```
crack, cracked, pirate, pirated, hack, keygen, serial number, torrent, warez, nulled, jailbreak
```

**Professional Services (consulting, agencies):**
```
salary, how much do, how much does a, day rate, hourly rate, freelance rate
```

**Manufacturing / Industrial:**
```
DIY, homemade, craft, arts and crafts, hobby, miniature, toy, scale model
```

## List Management Strategy

### List Architecture

Organize negatives into shared lists by category, not by campaign.

```
Shared Lists:
├── [UNIVERSAL] Job Seekers & Careers      → Applied to ALL campaigns
├── [UNIVERSAL] Students & Education        → Applied to ALL campaigns
├── [UNIVERSAL] B2C & Personal              → Applied to ALL campaigns
├── [NON-BRAND] Free & DIY                  → Applied to non-brand campaigns
├── [BOFU-ONLY] Informational Queries       → Applied to BOFU campaigns only
├── [INDUSTRY] Industry-Specific            → Applied to ALL campaigns
├── [BRAND] Brand Traffic Sculpting         → Applied to non-brand campaigns
└── [CUSTOM] Account-Specific Discoveries   → Applied per campaign
```

### Platform Limits
- 5,000 keywords per shared list
- 20 shared lists per account
- 10,000 campaign-level negatives
- 5,000 ad group-level negatives

### Campaign vs. Ad Group Level

**Campaign-level negatives:**
- Universal exclusions (job seekers, students, B2C)
- Brand terms in non-brand campaigns
- Competitor terms in brand campaigns

**Ad group-level negatives:**
- Traffic sculpting between ad groups (prevent internal competition)
- Funnel-stage separation within the same campaign
- High-granularity control for tight keyword themes

**Example traffic sculpting:**
Ad Group "CRM Pricing" → negative exact [best crm software] (belongs in "CRM Comparison" ad group)
Ad Group "CRM Comparison" → negative exact [crm pricing] (belongs in "CRM Pricing" ad group)

## Discovery Workflow

### Proactive (Before Launch)
1. Apply all 6 starter lists from above
2. Research competitor names for brand protection negatives
3. Review client's past search term reports if available
4. Google the primary keywords and note irrelevant autocomplete suggestions

### Reactive (Ongoing — Weekly)
1. Pull search term report (last 7 days)
2. Sort by cost descending
3. Flag queries matching contamination categories
4. Check queries with high spend + 0 conversions
5. Add new negatives from discoveries

### Data-Driven Thresholds

| Confidence | Criteria | Action |
|------------|----------|--------|
| Auto-add | Matches starter list categories (job, student, free, B2C) | Add immediately regardless of data |
| High | 50+ clicks, 0 conversions, €100+ spend, clearly irrelevant | Add as phrase or broad negative |
| Medium | 30-50 clicks, 0 conversions, ambiguous intent | Review with client, then decide |
| Low | <30 clicks, 0 conversions | Monitor for 2 more weeks |

**B2B caution:** Conversion lag is real. A query with 0 conversions after 7 days may convert in week 3. For queries with ambiguous intent, wait minimum 14-30 days before adding as negative. Only auto-add negatives for clearly non-buyer queries.

## Google Ads API Integration

### Retrieve Existing Negatives
```sql
SELECT 
  shared_criterion.keyword.text,
  shared_criterion.keyword.match_type,
  shared_set.id,
  shared_set.name
FROM shared_criterion
WHERE shared_set.type = 'NEGATIVE_KEYWORDS'
```

### Campaign-Level Negatives
```sql
SELECT
  campaign_criterion.keyword.text,
  campaign_criterion.keyword.match_type,
  campaign_criterion.negative,
  campaign.name
FROM campaign_criterion
WHERE campaign_criterion.negative = TRUE
  AND campaign.status = 'ENABLED'
```

### Conflict Detection
```sql
SELECT
  campaign_criterion.keyword.text,
  campaign_criterion.keyword.match_type,
  ad_group_criterion.keyword.text,
  ad_group_criterion.keyword.match_type
FROM campaign_criterion
JOIN ad_group_criterion
  ON campaign_criterion.keyword.text = ad_group_criterion.keyword.text
WHERE campaign_criterion.negative = TRUE
  AND ad_group_criterion.negative = FALSE
```

**Critical:** A negative keyword that conflicts with a positive keyword will completely block your ad from showing. Run conflict detection before every bulk negative upload.

## Common Pitfalls

### 1. Over-Aggressive Blocking
Adding single-word broad negatives like "free" can block legitimate queries like "free trial CRM" (which is high intent if you offer trials).

**Rule:** For single-word negatives, prefer phrase or exact match. Use broad match only for clearly irrelevant multi-word terms.

### 2. Negative Keyword Conflicts
A campaign-level negative that matches one of your active keywords kills that keyword entirely. Always check for conflicts.

### 3. Forgetting Misspellings and Variations
Negative "training" doesn't block "trainings", "traning", or "e-training". Add variations for high-impact negatives.

### 4. Never Reviewing Existing Negatives
Negatives added 2 years ago may now block relevant queries. Review shared lists quarterly — remove negatives that no longer apply.

### 5. Same Negatives on Brand and Non-Brand
Brand campaigns need different negatives than non-brand. Don't apply "free" as a negative on brand campaigns if people search "yourproduct free trial."

### 6. The Position 16 Limitation
Google doesn't evaluate negative keywords against words appearing after the 16th position in a query. Very long-tail queries may slip through.

## Performance Impact Expectations

After implementing a comprehensive negative keyword strategy:

| Metric | Expected Improvement | Timeline |
|--------|---------------------|----------|
| CTR | +10-25% | 1-2 weeks |
| Wasted spend reduction | -10-30% | Immediate |
| Conversion rate | +5-20% | 2-4 weeks |
| Quality Score | +0.5-1.5 points average | 4-8 weeks |
| CPA reduction | -10-25% | 2-4 weeks (after smart bidding adjusts) |

## Negative Keyword Report Template

```
NEGATIVE KEYWORD REPORT
Account: [Name]
Period: [Date range]

CURRENT STATE:
- Shared lists: ___ / 20
- Total negatives across lists: ___
- Campaign-level negatives: ___
- Conflicts detected: ___

NEW NEGATIVES ADDED THIS PERIOD:
| Keyword | Match Type | List | Category | Estimated Monthly Savings |
|---------|------------|------|----------|--------------------------|
| ... | Phrase | Job Seekers | B2C contamination | €___ |

WASTED SPEND PREVENTED: €___/month
PROJECTED ANNUAL SAVINGS: €___

RECOMMENDATIONS:
- Lists to create: ___
- Lists to clean up: ___
- Conflicts to resolve: ___
```

## Integration with Other Skills

- **search-terms:** Primary data source for discovering new negatives
- **keyword-research-b2b:** Build negative lists alongside positive keyword research
- **google-ads-account-auditor:** Negative keyword coverage is an audit scoring component
- **budget-allocator:** Budget freed from waste can be reallocated to high-performing campaigns
- **pmax-auditor:** Apply negative keywords to PMax account-level exclusions
