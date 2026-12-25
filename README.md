# Ad Fatigue Detector — Catch Creative Burnout Before It Burns Your Budget

**Detect ad creative fatigue in your Meta/Facebook account via 7-day rolling trend analysis. Distinguishes Template fatigue from Message fatigue — the diagnostic fork that determines whether to swap template, swap hook, roll a saturated ad set's budget back, or pause the tired ad and send it to the graveyard before producing any new creative.**

## Install

**Claude Desktop (Cowork):** download [`ad-fatigue-detector.skill`](https://github.com/the-baweja/ad-fatigue-detector/releases/latest) → Settings → Skills → drop it in.

**Claude Code:**

```
git clone https://github.com/the-baweja/ad-fatigue-detector.git ~/.claude/skills/ad-fatigue-detector
```

**Manual:** clone this repo into any skills directory your Claude setup reads from.

## Why this skill exists

In the accounts we run, a winner typically lives about **15 to 21 days** before it fades. Snapshot averages mask the early signal. Most accounts pause ads too late, refresh the wrong way, call saturation "fatigue", or burn production budget refreshing an ad that only needed its budget rolled back.

This skill catches fatigue on trend, not on snapshot — and routes every fatigued ad to the cheapest possible fix first.

## The Andromeda Rule

Andromeda treats `same template + different copy` as the **same asset**. So when an ad fatigues because the audience has seen the template too much, swapping copy on the same template doesn't refresh it — the system still routes it to the same audience pool.

Only a template swap accesses fresh inventory. This is the single most important rule in fatigue response, and it's the reason most copy-iteration refreshes fail.

## What it does

1. **Preflight Check + Setup Runbook** — detects what's connected (Meta Ads MCP, trend tool, `/watch` skill), gives install paths for anything missing, offers fallback paths so you're never blocked
2. **3-tier Data Import** — Meta Ads MCP `ads_insights_performance_trend` → CSV from Ads Manager (Day breakdown) → manual paste of 7-day rolling summaries
3. **Format + Stage Classification** — Video / Static / Carousel × Cold / Warm / Hot / Existing. Static-ad hook-rate override prevents misclassification.
4. **Per-cell Decay Slopes** — natural fatigue rate derived from this account's own ad history, segmented by `(format × stage)`. Sample-size fallbacks built in.
5. **7-day Rolling Trend Analysis** — primary signals (CPA, CTR, frequency, hook rate, hold rate slopes) + confirmation signals (Meta-allocated spend, CPM, CR, negative feedback) + context signals (seasonality, budget changes, external factors)
6. **5-Stage Fatigue Classification** — Healthy / Watch / Fatiguing / Fatigued / Collapsed
7. **Template-vs-Message Fatigue Fork** — the diagnostic that determines prescription. Template fatigue gets a template swap (after pause and refill). Message fatigue gets a hook refresh. Saturation (broke right after a budget raise) gets its budget rolled back. Algorithm deprioritization gets a pixel audit.
8. **Cheapest-Fix-First Prescription Ladder**: Budget Rollback (saturation) → Frugal Refresh → Hook Refresh → Template Swap → Pause, refill and Graveyard → Pause for good. Never delete
9. **Series handoffs** — every diagnosis routes to the downstream skill that fixes it

## The Fatigue Type Diagnostic Fork

| Diagnosis | Signal pattern | Prescription | Downstream skill |
|---|---|---|---|
| **Template fatigue** | Hook ↓, hold ↓, frequency ↑, CTR ↓, CPM ↑ | Pause and refill → Hold-rate physical-element hack → Template swap | Creative Iteration Engine |
| **Message fatigue** | Hook ↓, hold stable, CTR ↓, CR may ↓ | Hook refresh → Copy iteration → Frugal refresh | Ad Hook Generator / Ad Copy Writer |
| **Saturation** | Broke right after a budget raise; CPC fine, CPA ↑ | Roll the budget back to where it worked | None (Audience Pain Point Miner only for new angles) |
| **Algorithm deprioritization** | Spend ↓ without CPA ↑ | Check pixel signal quality | Landing Page Audit (Ep 10) |

## Output

A branded DOCX report with:

- Account fatigue snapshot (count + % spend per stage)
- Cell-level decay-slope baselines
- Fatigue Watchlist — half-page diagnostic card per Fatiguing+ ad: signals triggered, diagnosis verdict, why we say that, prescription ladder, downstream handoff, what NOT to do
- Healthy ads with projected fatigue dates
- Pattern analysis across fatigued ads (template / hook / format DNA)
- Prevention Strategy calibrated to your creative production velocity
- Specific dollar-amount budget reallocation table
- Series Handoffs page
- Contrarian Insight

## Customize Your Branding

Edit `references/branding.md` with your own brand colors, typography, and document structure. The skill reads this file to generate reports that match your brand identity.

## Example

Prompt:

```
Detect ad fatigue in my Meta ad account.
Last 60 days, daily breakdown, top 20 ads by spend, sales-objective only.
```

Output: Preflight Check confirmed Meta Ads MCP + `ads_insights_performance_trend` available. Pulled 20 ads at ad level, daily breakdown over 60 days, sales-objective filter. Derived decay slopes for 3 cells (VIDEO × COLD, STATIC × COLD, VIDEO × EXISTING). Classified: 3 Healthy (scaling room), 4 Watch (prep iterations), 6 Fatiguing, 5 Fatigued, 2 Collapsed. Diagnosed: 7 Template fatigue → Creative Iteration Engine + sibling-rotation candidates first. 3 Message fatigue → Ad Hook Generator. 2 Audience saturation → sibling expansion. 1 Algorithm deprioritization → Landing Page Audit (pixel quality). Specific reallocation: $124/day moves from 7 fatigued ads to 3 healthy ads. Contrarian insight: the top-spend ad you assumed was your champion is actually 4 days from Fatigued — the second-place ad is the real workhorse and is being budget-starved.

## Who this is for

Media buyers, creative strategists, brand owners, and performance marketers running Meta ads who want to know exactly which ads are fatiguing, whether the fatigue is Template or Message, and which downstream skill to use to fix each one — before burning a single dollar on the wrong refresh.

This is skill 9 of 10 in the **AI Skills for Media Buyers** series by [Baweja Media](https://bawejamedia.com).

---

## Want to work with us?

We'll understand where your business is right now, where you want to take it, and what it will take. Then we'll tell you straight how working together would look.

[Book a Discovery Call →](https://sannidhyabaweja.com/go/c/gh-ad-fatigue-detector)

---

Built by [Baweja Media](https://bawejamedia.com) · MIT License
