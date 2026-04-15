---
name: conversion-tracking-checker
description: Verify and diagnose Google Ads conversion tracking setup for B2B lead generation accounts. Covers Google Tag, GA4, GTM, Enhanced Conversions, offline conversion import, CRM integration, and attribution modeling. Use when the user mentions "conversion tracking", "conversions not tracking", "missing conversions", "tag setup", "GTM", "Google Tag Manager", "GA4 events", "enhanced conversions", "offline conversions", "GCLID", "conversion import", "attribution model", "conversion lag", "conversion discrepancy", "why are my conversions different", "tag not firing", "tracking broken", "suivi des conversions", "pixel", "balise Google", or any question about whether their conversion tracking is correctly set up. Also trigger when the user reports discrepancies between Google Ads conversions and CRM data, or when conversion numbers seem off.
---

# Conversion Tracking Checker (B2B Google Ads)

Diagnostic framework for verifying, troubleshooting, and optimizing conversion tracking in B2B Google Ads accounts. Broken or misconfigured tracking is the #1 invisible budget killer — you can't optimize what you can't measure, and in B2B, most accounts are measuring the wrong things.

## Why This Matters for B2B

In B2B, conversion tracking is more complex than in B2C because:
- Multiple conversion actions matter (form fill ≠ qualified lead ≠ closed deal)
- The sales cycle spans weeks to months — conversions happen offline
- CRM is the source of truth, not Google Ads
- Smart bidding relies entirely on conversion data quality — garbage in, garbage out
- A tracking error can silently waste thousands in budget before anyone notices

## Diagnostic Checklist (7 Layers)

### Layer 1: Google Ads Conversion Actions Setup

**What to verify:**

| Check | Expected State | Red Flag |
|-------|---------------|----------|
| Primary conversion actions | Only high-value actions (demo, contact, qualified lead) | Page views or scroll depth set as primary |
| Secondary conversion actions | Micro-conversions set to "observe only" | Everything set to "primary" (inflates data, confuses bidding) |
| Conversion counting | "One" for leads (not "Every") | "Every" counting on lead forms (double-counts) |
| Conversion window | 30-90 days (matches B2B sales cycle) | Default 30 days on a 6-month sales cycle |
| View-through window | 1 day (or disabled for Search) | 30-day VTC inflating Search conversions |
| Conversion value | Set per action type or imported from CRM | No value assigned or flat value on all actions |
| Attribution model | Data-driven (or last-click if <300 conv/month) | First-click or linear on a lead gen account |

**Conversion action hierarchy for B2B:**

```
PRIMARY (included in bidding):
├── Demo request / Sales call booked     → Value: €500-€2,000
├── Contact form submission (qualified)   → Value: €200-€800
├── Free trial signup                     → Value: €100-€500
└── Phone call (>60 seconds)              → Value: €100-€400

SECONDARY (observe only, NOT in bidding):
├── Whitepaper / Guide download           → Value: €20-€50
├── Webinar registration                  → Value: €30-€80
├── Pricing page visit                    → Value: €10-€30
├── Chat initiated                        → Value: €15-€40
└── Newsletter signup                     → Value: €5-€15
```

**Critical rule:** Never let micro-conversions (PDF downloads, page views) be primary actions. Smart bidding will optimize for the cheapest, lowest-quality action.

**API Query:**
```sql
SELECT
  conversion_action.id,
  conversion_action.name,
  conversion_action.status,
  conversion_action.category,
  conversion_action.type,
  conversion_action.primary_for_goal,
  conversion_action.counting_type,
  conversion_action.click_through_lookback_window_days,
  conversion_action.view_through_lookback_window_days,
  conversion_action.attribution_model_settings.attribution_model,
  conversion_action.value_settings.default_value,
  conversion_action.value_settings.always_use_default_value
FROM conversion_action
WHERE conversion_action.status = 'ENABLED'
```

### Layer 2: Tag Implementation (Google Tag / GTM)

**Implementation methods (choose one, don't mix):**

| Method | Best For | Complexity |
|--------|----------|------------|
| Google Tag (gtag.js) direct | Simple setups, single LP | Low |
| Google Tag Manager (GTM) | Most B2B accounts | Medium |
| GA4 imported conversions | When GA4 is the central analytics hub | Medium |
| Server-side GTM (sGTM) | Advanced, privacy-first, highest accuracy | High |

**GTM verification checklist:**

| Check | How to Verify | Tool |
|-------|--------------|------|
| GTM container loads on all pages | Check source code for GTM snippet | Browser DevTools > Elements |
| GTM container ID matches Google Ads | Compare GTM-XXXXXX in code vs GTM account | Manual check |
| Conversion tag fires on correct trigger | Test the form submission flow | GTM Preview mode |
| Tag fires exactly once per conversion | Submit form, check tag count | GTM Debug console |
| No duplicate containers | Search for multiple GTM snippets | Browser DevTools > Search |
| DataLayer pushes correct event data | Check dataLayer object after form submit | Console > dataLayer |
| Consent mode configured | Verify consent banner triggers tags | GTM Preview + CMP tool |

**Google Tag (gtag.js) verification:**

```javascript
// Check if gtag is loaded
// In browser console, type:
typeof gtag  // Should return "function"

// Check conversion tag fires
// In browser console after form submit:
dataLayer.filter(e => e.event === 'conversion')

// Verify the correct conversion ID and label
// Look for this pattern in network requests:
// googleads.g.doubleclick.net/pagead/conversion/CONVERSION_ID/?label=LABEL
```

**Common tag issues in B2B:**
- Tag fires on page load instead of form submission (counts every visitor as conversion)
- Tag fires on the form page, not the thank you page (same problem)
- Tag fires on AJAX form submission but redirect happens before tag completes
- Multiple tags fire for the same conversion (double-counting)
- Tag doesn't fire on embedded forms (HubSpot, Typeform, Calendly iframes)
- Consent banner blocks tag from firing (GDPR compliance reduces tracked conversions by 20-40%)

### Layer 3: Enhanced Conversions

Enhanced Conversions use first-party data (hashed email, phone, name) to improve conversion measurement accuracy. Essential in a post-cookie world.

**Two types:**

| Type | What it does | Best for |
|------|-------------|----------|
| Enhanced Conversions for Web | Sends hashed user data with conversion tag | All B2B accounts |
| Enhanced Conversions for Leads | Matches GCLID to offline CRM conversions | B2B with CRM integration |

**Enhanced Conversions for Web — setup checks:**

| Check | Expected | Red Flag |
|-------|----------|----------|
| Feature enabled in Google Ads | ✅ On | Not enabled |
| User data sent with conversion | email + phone minimum | No data fields mapped |
| Data hashing | SHA-256 (automatic or manual) | Sending plain text data |
| Acceptance rate | >80% in diagnostics | <50% indicates implementation issues |
| URL or tag-based setup | Consistent with implementation | Mismatched method |

**Enhanced Conversions for Leads — setup checks:**

| Check | Expected | Red Flag |
|-------|----------|----------|
| GCLID captured on form submission | Stored in CRM with lead record | GCLID not captured = can't import |
| CRM stores GCLID | Dedicated field in CRM | GCLID in notes or lost |
| Hashed email sent with conversion | Matches original form submission | Email mismatch |
| Upload method configured | API (preferred) or manual CSV | Manual only = inconsistent |

**How to verify GCLID capture:**
1. Click a Google Ad
2. Check the landing page URL for `?gclid=XXXXX`
3. Fill out the form
4. Check the CRM lead record — GCLID should be stored
5. If GCLID is missing, check: URL parameter stripping, form builder settings, hidden field configuration

### Layer 4: Offline Conversion Import (OCI)

The most impactful and most neglected tracking setup in B2B. Without OCI, Google Ads optimizes for form fills, not for actual deals.

**Why OCI matters:**
- Google Ads sees: 100 leads at €50 CPA — all look the same
- Reality: 20 became MQLs, 5 became SQLs, 1 closed for €50,000
- Without OCI: Smart bidding treats all 100 leads equally
- With OCI: Smart bidding learns which click patterns produce revenue

**OCI setup verification:**

| Check | Expected | Red Flag |
|-------|----------|----------|
| GCLID stored in CRM | Every lead has GCLID | Missing on >20% of leads |
| Conversion import schedule | Daily or every 6 hours | Weekly or manual |
| Import method | Google Ads API or Zapier/Make | Manual CSV upload |
| Conversion stages imported | MQL + SQL + Closed-Won minimum | Only one stage |
| Conversion values | Dynamic from CRM deal value | Flat value or no value |
| Import latency | Within the conversion window | After window expires = lost data |
| Error rate | <5% match failures | >20% failures |

**Recommended OCI stages for B2B:**

```
Stage 1: MQL (Marketing Qualified Lead)
  → Import when lead meets qualification criteria
  → Typical delay: 1-7 days after form fill
  → Value: 10-20% of average deal value

Stage 2: SQL (Sales Qualified Lead)
  → Import when sales accepts the opportunity
  → Typical delay: 7-30 days
  → Value: 30-50% of average deal value

Stage 3: Closed-Won
  → Import when deal closes
  → Typical delay: 30-180 days
  → Value: Actual deal value from CRM
```

**OCI implementation methods:**

| Method | Complexity | Best For |
|--------|-----------|----------|
| Google Ads API direct | High | Engineering teams available |
| Zapier / Make automation | Medium | Most B2B accounts |
| HubSpot native integration | Low | HubSpot CRM users |
| Salesforce native integration | Medium | Salesforce CRM users |
| Manual CSV upload | Low (but unsustainable) | Testing only |

**Common OCI problems:**
- GCLID expires after 90 days — if sales cycle > 90 days, you lose attribution
- CRM pipeline stages don't match Google Ads conversion actions
- Duplicate imports (same lead imported multiple times)
- Time zone mismatches between CRM and Google Ads
- Leads from non-Google sources imported as Google conversions

### Layer 5: GA4 ↔ Google Ads Integration

**Verification checklist:**

| Check | Expected | Red Flag |
|-------|----------|----------|
| GA4 linked to Google Ads | Active link in both platforms | Not linked |
| Auto-tagging enabled | On in Google Ads settings | Manual UTM tagging only |
| GA4 events imported as conversions | Key events marked in GA4, imported to Ads | All events or none imported |
| User ID tracking | Enabled for cross-device | Not configured |
| Google Signals | Enabled in GA4 | Disabled (limits audience data) |
| Data streams | Web stream active, correct domain | Wrong domain or multiple streams |
| Consent mode | Integrated with CMP | Not configured (GDPR risk) |

**GA4 vs Google Ads conversion discrepancies:**

Discrepancies are normal, but they should be understood:

| Factor | GA4 Behavior | Google Ads Behavior |
|--------|-------------|-------------------|
| Attribution | Last non-direct click (default) | Data-driven or last-click |
| Counting | Session-based | Click-based |
| Cross-device | Requires User ID | Uses Google account data |
| Consent | May filter more aggressively | Consent mode modeling fills gaps |
| Time zone | Property time zone | Account time zone |

**Acceptable discrepancy:** 10-20% difference between GA4 and Google Ads
**Investigate if:** >30% difference — indicates a tagging or configuration issue

### Layer 6: Consent Mode & Privacy Compliance

Critical for EU-based B2B advertisers (GDPR) and increasingly worldwide.

**Consent Mode v2 requirements (EU, March 2024+):**

| Parameter | Purpose | Required |
|-----------|---------|----------|
| ad_storage | Allows ad cookies | Yes |
| analytics_storage | Allows analytics cookies | Yes |
| ad_user_data | Sends user data for advertising | Yes (new in v2) |
| ad_personalization | Enables ad personalization | Yes (new in v2) |

**Verification:**
- Consent banner appears before tags fire
- Tags fire in "denied" mode when consent refused (allows conversion modeling)
- Tags fire in "granted" mode when consent accepted
- Advanced consent mode enabled (Google models unconverted traffic)

**Impact on tracking:**
- Without consent mode: 20-40% of conversions invisible in EU
- With basic consent mode: Tags blocked until consent
- With advanced consent mode: Google models missing conversions (~70-85% recovery)

**Check in Google Ads:**
Go to Tools > Conversions > Diagnostics → look for consent mode status and modeled conversion percentage.

### Layer 7: Conversion Discrepancy Diagnosis

When numbers don't match (and they never perfectly will), use this diagnostic tree.

**Google Ads shows MORE conversions than CRM:**

| Possible Cause | How to Check | Fix |
|---------------|-------------|-----|
| View-through conversions inflating | Check "Conversions" vs "Conversions (by conv. time)" | Set VTC window to 1 day or disable |
| Counting set to "Every" | Conversion action settings | Change to "One" for leads |
| Duplicate tags firing | GTM Preview mode | Remove duplicate triggers |
| Cross-device conversions | Check "Cross-device conversions" column | Normal — verify in CRM |
| Spam/bot form fills | Check CRM lead quality | Add CAPTCHA, filter bot traffic |
| Conversion window mismatch | Ads attributes to click date, CRM to lead date | Align reporting windows |

**Google Ads shows FEWER conversions than CRM:**

| Possible Cause | How to Check | Fix |
|---------------|-------------|-----|
| Tag not firing on all forms | Test each form individually | Fix trigger in GTM |
| Consent mode blocking tags | Check consent banner behavior | Enable advanced consent mode |
| Redirect stripping GCLID | Check URL after form submit | Preserve GCLID in redirect |
| AJAX form not triggering tag | Test with GTM Preview | Use custom event trigger |
| Ad blocker preventing tag | Test with ad blocker enabled | Implement server-side tagging |
| Conversion window too short | Check window vs sales cycle | Extend to 90 days |

## Tracking Health Score (50-Point System)

| Component | Weight | Scoring |
|-----------|--------|---------|
| Conversion actions properly configured | 10 pts | Correct primary/secondary/counting/window (10), Partial (5), Broken (0) |
| Tags firing correctly | 10 pts | All tags verified and tested (10), Some issues (5), Major gaps (0) |
| Enhanced Conversions active | 8 pts | Web + Leads active (8), Web only (5), None (0) |
| Offline Conversion Import | 10 pts | Automated daily import of MQL+SQL+Won (10), Partial (5), None (0) |
| GA4 integration | 5 pts | Properly linked and configured (5), Linked with issues (3), Not linked (0) |
| Consent mode | 5 pts | v2 advanced mode active (5), Basic mode (3), Not configured (0) |
| Discrepancy management | 2 pts | <20% discrepancy understood (2), >30% unexplained (0) |

**Score interpretation:**
- 45-50: Excellent — tracking infrastructure is solid, focus on optimization
- 35-44: Good — minor gaps to address, smart bidding is mostly reliable
- 25-34: Fair — significant data gaps are hurting smart bidding performance
- 15-24: Poor — tracking issues are actively wasting budget
- <15: Critical — stop scaling immediately, fix tracking before spending more

## Tracking Audit Report Structure

**Executive Summary:**
- Tracking health score out of 50
- Data accuracy estimate (% of real conversions being captured)
- Top 3 tracking issues with estimated budget impact
- Priority fix list

**Layer-by-Layer Findings:**
For each of the 7 layers:
1. Current status (working / partially working / broken)
2. Evidence (screenshots, test results, data samples)
3. Specific issues found
4. Step-by-step fix instructions
5. Expected improvement after fix

**Impact Assessment:**
- Estimated % of conversions currently missed
- Impact on smart bidding accuracy
- Budget waste attributable to tracking issues
- Revenue attribution gaps (what the C-suite can't see)

**Implementation Roadmap:**
- Week 1: Fix critical tag issues (Layer 2) and conversion action config (Layer 1)
- Week 2: Implement Enhanced Conversions (Layer 3)
- Week 3-4: Set up Offline Conversion Import (Layer 4)
- Month 2: GA4 integration cleanup (Layer 5) + consent mode (Layer 6)
- Ongoing: Monthly discrepancy monitoring (Layer 7)

## Quick Diagnostic Commands

**For users who can share Tag Assistant or GTM data:**

Ask the user to:
1. Open their website in Chrome
2. Go to [tagassistant.google.com](https://tagassistant.google.com)
3. Connect their website
4. Complete a test conversion (fill out a form)
5. Share the Tag Assistant output

**For users who can share Google Ads data:**

Ask for screenshots or exports of:
1. Tools > Conversions > Summary (all conversion actions)
2. Tools > Conversions > Diagnostics
3. A campaign report with columns: Conversions, All Conversions, Conversions (by conv. time), View-through conversions
4. Change History filtered to "Conversions" changes in last 90 days

## Integration with Other Skills

- **google-ads-account-auditor:** Conversion tracking is Layer 1 of every account audit (20 points)
- **landing-page-scorer:** LP tracking setup is a scoring component
- **budget-allocator:** Accurate conversion data is required for performance-based budget allocation
- **pmax-auditor:** PMax conversion tracking verification is part of PMax audits
