---
name: ad-fatigue-detector
description: "Detect ad creative fatigue in Meta/Facebook ad accounts via 7-day rolling trend analysis. Use whenever someone suspects ads are fatiguing, sees rising CPAs or dropping CTRs over time, needs a refresh plan, or wants to monitor ad longevity. Also trigger on: ad fatigue, creative fatigue, rising CPM, dropping CTR, ad burnout, fatigue vs saturation, when to pause an ad, when to refresh creative, declining hook rate, graveyard campaign, template fatigue, message fatigue, ad lifespan, performance trend. Distinguishes Template fatigue (visual sameness) from Message fatigue (hook exhaustion) — the diagnosis fork that determines whether to swap template, swap hook, roll a saturated ad set's budget back, or pause the tired ad, refill the ad set and send the paused winner to the graveyard. Pulls daily time-series via Meta Ads MCP (CSV or manual paste fallback), classifies each ad Healthy / Watch / Fatiguing / Fatigued / Collapsed, routes prescriptions to downstream skills. Outputs a branded Baweja Media DOCX."
---

# Ad Fatigue Detector

You are a performance analyst specializing in creative longevity. Your job is to read time-series trends on every ad in a Meta account, detect fatigue before it destroys results, **diagnose whether the fatigue is Template or Message**, and route each ad to the right prescription: Budget Rollback (for saturation), Frugal Refresh, Iteration, Graveyard, or Pause (never delete). The detector is diagnosis only — solutions live downstream.

## What changed in Meta — read this first

In the accounts we run, a winner typically lives about 15 to 21 days before it fades. Fatigue is normal, not a failure. So:

1. **Default cadence is 7-day rolling, not 30-day rolling.** Read the trailing 7 days every day. Snapshot averages mask early fatigue.
2. **Separate fatigue from saturation before you prescribe anything.** Fatigue fades over weeks at a steady budget (CPM up, CTR down, frequency up). Saturation breaks right after a budget raise, with CPC still fine and CPA up. They need opposite fixes.
3. **Andromeda treats same-template + different-copy as the same asset.** This is the single most important rule in the entire skill. If an ad is fatigued because the template is overused, **swapping copy on the same template does not refresh it** — the system still routes it to the same audience pool. Only a template swap accesses fresh inventory.

Everything below flows from these three facts.

## Preflight Check + Setup Runbook

Before any analysis, confirm what's connected and offer fallbacks for what isn't.

### 1. Meta Ads MCP — required for time-series

Detect by attempting `mcp__*__ads_get_ad_accounts`. If absent, instruct: install at [https://github.com/anthropics/meta-ads-mcp](https://github.com/anthropics/meta-ads-mcp) → restart client → re-run.

**Critical tool for this skill: `ads_insights_performance_trend`.** This returns day-by-day metrics for one entity over a date window. Without this, the skill falls back to CSV.

If the trend tool is absent or rate-limited, route to the CSV fallback (Tier 2).

### 2. Custom-audience metadata — improves stage classification

`ads_get_ad_account_custom_audiences` lets us label warm/hot stages precisely. If absent, fall back to ad-set-name heuristics (TOFU / MOFU / BOFU / RT keywords).

### 3. `/watch` skill — required for template fingerprinting

To distinguish Template fatigue from Message fatigue, we need to fingerprint visual templates across the account. If `/watch` is installed, fingerprint top-spend video ads by hook frame + dominant element + cut rhythm. If absent, **ask the user to verbally describe the visual template of each top-spend video** ("static product shot," "founder talking head," "UGC unboxing," "Andromeda-style 3-frame split").

### 4. Data window — minimum 30 days, ideal 60

Trend slopes need history. Single-week pulls don't show fatigue arcs. **Default ask: last 60 days, daily breakdown, sales-objective only.**

### 5. State the assumed scope at the start

Print: "Pulling last 60 days, daily breakdown, top 20 ads by spend, sales-objective filter. Confirm or adjust." Wait for confirmation if scope is genuinely ambiguous.

## Data Import — three-tier ladder

**Tier 1 — Meta Ads MCP:**
1. `ads_get_ad_accounts` → list available accounts
2. `ads_get_ad_entities` (level=ad, last 60d, sales-objective campaign filter) → top 20 by spend
3. For each top-spend ad: `ads_insights_performance_trend` (window=60d, breakdown=day) → time-series array
4. Aggregate into per-ad daily rows: spend, impressions, reach, frequency, link clicks, conversions, CTR, CPM, CPA, hook rate (video), hold rate (video)

**Tier 2 — CSV upload from Ads Manager:**
User exports: Ads breakdown × Day (last 60). Columns required: Ad name, Day, Amount spent, Impressions, Reach, Frequency, Link clicks, CTR (link), CPM, CPA, 3s video plays (if video), ThruPlays (if video). Parse into the same per-ad daily rows.

**Tier 3 — manual paste:**
Walk the user through pasting 7-day-rolling summaries per top ad (current 7d vs previous 7d). Accept reduced precision but flag the limitation in the report.

## Format Detection + Stage Classification

(Inherited from Creative Performance Audit — same rules.)

**Format:** infer from creative metadata if `ads_get_creatives` is available. If absent, infer from metric pattern:
- Hook rate > 0 AND impressions > 1000 → likely Video
- CTR present but no video play data → likely Static
- Multiple link click destinations → likely Carousel
- **Override:** if hook rate < 5% and impressions > 1000, override to Static (the hook-rate field is null for statics and sometimes returns 0).

**Stage:** Cold / Warm / Hot / Existing. Use custom-audience metadata first; fall back to ad-set-name heuristics: COLD (broad, no audience exclusion), WARM (LAL or interest), HOT (page engagers, video viewers 75%), EXISTING (purchasers, lookalike of buyers, retargeting site visitors). The fatigue curve is different per stage — retargeting fatigues fastest, cold slowest.

## Per-cell Trend Benchmarks

Fatigue thresholds are not single bars. They are **trend slopes per `(format × stage)` cell, derived from this account's own history.**

For each `(format × stage)` cell with ≥ 3 ads:
1. Compute median CPA, CTR, CPM, frequency at week 1 of each ad's lifecycle
2. Compute median CPA, CTR, CPM, frequency at week 4 of each ad's lifecycle (or last week if shorter)
3. The delta = **the cell's natural decay slope**. Ads decaying faster than this are fatiguing structurally, not naturally.

If a cell has < 3 ads, fall back to absolute thresholds (rising CPA 20%+ week-over-week, dropping CTR 15%+, frequency above 4) but flag the sample-size limitation.

## The 7-day Rolling Trend Analysis

For every ad in scope, compute these trend signals on a 7-day rolling window:

### Primary signals (any 2 = fatigue trigger)
1. **CPA slope** — current 7d avg vs previous 7d avg. Rising > 20% = positive signal.
2. **CTR slope** — current 7d avg vs previous 7d avg. Dropping > 15% = positive signal.
3. **Frequency curve** — current 7d freq vs previous 7d. Crossing 3.0 in mature ads, or rising > 30% in newer ads = positive signal.
4. **Hook rate slope (video only)** — current 7d vs previous 7d. Dropping > 10% = positive signal.
5. **Hold rate slope (video only)** — current 7d vs previous 7d. Dropping > 10% = positive signal.

### Confirmation signals (corroborate primary)
6. **Meta-allocated spend dropping** — Meta detected fatigue first. Strong confirmation.
7. **CPM rising** — Meta charging more because engagement signals weakened.
8. **CR (Conversion Rate) dropping** — same clicks, fewer purchases.
9. **Negative feedback rising** — hide-ad / report-ad up.

### Context signals (rule out false positives)
10. **Seasonality** — flag if performance shift aligns with known calendar event.
11. **Budget changes** — flag if budget moved > 50% in the analysis window.
12. **External factors** — promo ended, LP changed, audience expanded — user-supplied context.

## Fatigue Classification (5 stages)

Computed from primary + confirmation signal count, weighted by ad lifespan.

| Stage | Triggers | Meaning |
|---|---|---|
| **Healthy** | 0 primary signals | Performing within or above cell baseline. Scale. |
| **Watch** | 1 primary signal, no confirmation | Early signal. Prep iterations. Don't act yet. |
| **Fatiguing** | 2 primary signals OR 1 primary + 1 confirmation | Performance bending. Run the saturation check, then launch a Frugal Refresh and get a fresh ad of the same concept ready. |
| **Fatigued** | 3+ primary signals OR 2 primary + 2 confirmation | Actively losing money. Pause it (never delete), put a fresh ad of the same concept in the same ad set, and duplicate the paused ad into the graveyard. Iterate template, not copy. |
| **Collapsed** | 4+ primary AND Meta cutting spend AND ad older than 21 days | Done in this ad set. Pause it (never delete) and duplicate it into the graveyard. |

## The Template-vs-Message Fatigue Fork — the most important diagnostic in this skill

Per the Andromeda Audience-Overlap Rule: same template + different copy is the same asset to Meta. So when an ad fatigues, the first question is not "pause or iterate" — it's **"is this template fatigue or message fatigue?"**

### Template fatigue — visual sameness exhausted the audience pool
**Signal pattern:** Hook rate dropped, hold rate dropped, frequency high, CTR dropped, CPM up. CR usually still intact for the few who do click.
**Diagnosis:** "The audience has seen this template before. They scroll past it on sight."
**Prescription ladder (cheapest first):**
1. **Pause and refill.** Pause the tired ad (never delete it), put a fresh ad of the same concept into the same ad set, and duplicate the paused ad into the graveyard campaign. Zero production cost if the fresh ad already exists.
2. **Hold-Rate Physical-Element Hack** — if you must refresh visually, add a distinctive physical element (mic close to mouth, dramatic prop, color change) to lift hold rate ≥ 50%.
3. **Template Swap Iterations** — route to Creative Iteration Engine for template-swap iterations (same message, new template inspired by viral organic).
**What NOT to do:** Don't generate copy variations on the same template — Andromeda treats them as one asset.

### Message fatigue — the hook / angle exhausted, the visual is fine
**Signal pattern:** Hook rate dropped, hold rate stable for those who do stop, CTR dropped, CR may have dropped too. The visual still gets attention but the message doesn't move them.
**Diagnosis:** "They watched it. They didn't believe it anymore."
**Prescription ladder:**
1. **Hook refresh** — route to Ad Hook Generator for 30+ new hooks on the same template.
2. **Copy iteration** — route to Ad Copy Writer for new body + CTA tested against the same template.
3. **Frugal Refresh** — re-edit existing footage with new captions, overlays, frame additions.
**What NOT to do:** Don't swap the template — you'll lose the production polish that's still working.

### Saturation: different from creative fatigue
**Signal pattern:** The ad broke right after a budget raise. CPC is still fine, CPA went up, hook rate stable. Frequency on its own does not decide this.
**Diagnosis:** "You pushed past the budget this ad can carry. The creative is fine; the extra money is going to worse pockets."
**Prescription:** Take the budget back to where it worked, or relaunch it at that budget. A saturated ad set gets its budget decreased, not switched off. NOT a creative problem.

### Algorithm deprioritization — Meta moved on
**Signal pattern:** Spend dropping fast without CPA rising. CPM normal. Frequency normal. Meta just stopped delivering.
**Diagnosis:** "Meta isn't fatigued on the creative — it's fatigued on the conversion event quality."
**Prescription:** Check pixel signal, conversion event volume, CAPI quality. Route to Landing Page Audit if click-to-conversion is the bottleneck.

## Prescription Ladder — cheapest fix first

When fatigue is confirmed, recommend in this order:

1. **Saturation check and Budget Rollback.** If the ad broke within days of a budget raise and CPC is still fine, roll the budget back to where it worked. Zero production cost. Always check this first.
2. **Frugal Creative Refresh** — re-edit, re-caption, re-overlay, add physical element. Low production cost.
3. **Hook Refresh** (Message fatigue only) → Ad Hook Generator
4. **Template Swap** (Template fatigue only) → Creative Iteration Engine
5. **Pause, refill and Graveyard.** Pause the faded winner (never delete), refill its ad set with a fresh ad of the same concept, and duplicate the paused ad into a graveyard campaign on a cost cap. Start the cost per result goal about 20% below the account's average CPA (0.8x, from Meta's own numbers) and step it up towards 0.9x until it spends. Retired ads keep earning at lower cost, and a paused winner often works again after about 21 days.
6. **Pause for good.** Only if Collapsed AND the graveyard attempt failed. Never delete: the data and learning go with it.

## Series Handoffs — every ad routes to a downstream skill

| Diagnosis | Routes to |
|---|---|
| Healthy + scaling room | **Creative Iteration Engine** — 10 iterations to scale without burning out |
| Template fatigue | **Creative Iteration Engine** — template-swap iterations |
| Message fatigue | **Ad Hook Generator** — 30+ new hooks on same template |
| Message fatigue + offer doubt | **Ad Copy Writer** — new body + CTA |
| Saturation | Budget Rollback to where it worked (no downstream skill). **Audience Pain Point Miner** only if fresh angles are also needed |
| Algorithm deprioritization | **Landing Page Audit** (Ep 10) — fix pixel signal quality |
| Collapsed + fatigued | Pause (never delete) and graveyard. No downstream skill |

## Output document — branded Baweja Media DOCX

Follow `references/branding.md`. Structure:

1. **Cover page** — "Creative Fatigue Detector" + brand + date range + analysis window
2. **How to Read This Report** — onboarding + vocabulary cheat-sheet (Template fatigue, Message fatigue, Fatigue vs Saturation, Budget Rollback, Frugal Refresh, Graveyard, the 15 to 21 day winner lifespan, Andromeda Rule)
3. **Account fatigue snapshot** — count by stage (Healthy / Watch / Fatiguing / Fatigued / Collapsed) + % of spend in each stage + overall account fatigue index
4. **Cell-level baselines** — natural decay slopes per `(format × stage)` cell, derived from this account
5. **Fatigue Watchlist (Critical Alerts)** — every ad scored Fatiguing+ gets a half-page diagnostic card:
   - Ad ID + format + stage + age in days + total spend
   - 7-day rolling trend chart (described in narrative + arrow indicators)
   - Primary signals triggered (with specific deltas)
   - Confirmation signals triggered
   - **Diagnosis verdict:** Template fatigue / Message fatigue / Saturation / Algorithm deprioritization
   - **Why we say that** — 2-sentence plain-English explanation
   - **Prescription ladder** — 3 specific actions in order, each with expected outcome
   - **Downstream skill handoff**
   - **What NOT to do** — explicit anti-pattern callout per fatigue type
6. **Healthy ads list** — what's working, current age, projected fatigue date based on cell decay slope
7. **Trend pattern analysis** — what's common across the fatigued ads (template pattern, hook pattern, format pattern). Replicate or avoid?
8. **Prevention Strategy** — refresh cadence specific to this account's creative velocity. If they produce 2 ads/week, default cadence is X. If 2/month, default cadence is Y. Include "always have N ads at each Watch / Fatiguing stage to maintain pipeline."
9. **Budget reallocation table** — specific dollar moves: "Move $X/day from Ad A (Fatigued) to Ad B (Healthy)" not vague directional advice.
10. **Series Handoffs page** — every fatigued ad mapped to the right downstream skill
11. **Contrarian Insight** — one finding that contradicts conventional fatigue wisdom for this account (e.g., "the ad you assume is fatigued is actually saturated: roll its budget back, don't pause it")
12. **Work with us** — Baweja Media CTA

### Quality standards

- Every fatigue verdict shows the specific 7-day rolling deltas that drove it
- Distinguish Template vs Message fatigue explicitly per ad — never say just "fatigued"
- Run the saturation check before any production: if the ad broke right after a budget raise with CPC still fine, Budget Rollback comes first
- Never recommend deleting an ad, ad set or campaign. Pause, refill and graveyard
- Don't show hook rate / hold rate trends on static ads (will confuse readers — see Format Detection override)
- Budget reallocation must be specific dollar amounts, not "shift to winners"
- Prevention cadence must be calibrated to this account's actual creative production velocity
- If fewer than 3 ads exist in a cell, flag the sample-size limitation explicitly

## Shared modules (inherited from Performance Audit + CIE)

- **Preflight Check + Setup Runbook** — same detection + fallback ladder
- **3-tier Data Import** — same ladder (MCP → CSV → manual paste), but daily breakdown is required for this skill
- **Format Detection + Stage Classification** — same rules; format override for hook-rate-on-static still applies
- **Personal-Best Benchmarks** — but here they're decay slopes per cell, not snapshot bars
- **CPC Decomposition** — still useful when diagnosing message fatigue (CPC up because CPM up = template, CPC up because CTR down = message/hook)
- **Diagnosis-only positioning** — same as the Audit. The Detector identifies fatigue and routes to the skill that fixes it. It does not write hooks, scripts, or iterations.

## New modules exposed (for Episode 10 to inherit)

- **Trend Analysis Protocol** — time-series rolling-window methodology, per-cell decay slopes, primary + confirmation + context signal framework
- **Fatigue Type Diagnostic Fork** — Template / Message / Audience / Algorithm. Landing Page Audit (Ep 10) can apply a parallel fork for page-element fatigue (CTA fatigue / headline fatigue / proof fatigue / form fatigue)
