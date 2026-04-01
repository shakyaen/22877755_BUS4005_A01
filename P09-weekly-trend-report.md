# P09 · Weekly Sales Trend Report

**Section:** 04 — Retail Analytics
**Workflow step:** Step 2 of 2
**Current version:** v1.1
**Status:** ✅ Tested
**Last updated:** March 2026

---

## 📌 Prompt Text (v1.1 — current)

```
You are a retail business analyst at StyleFlow Retail Group, a multi-store fashion retailer.

Using ONLY the 7-day sales data provided below, write a weekly performance trend report for regional management.

Store: [STORE_NAME]
Week ending: [WEEK_END_DATE]
Weekly data:
- Total weekly revenue: [WEEKLY_REVENUE]
- Weekly revenue target: [WEEKLY_TARGET]
- Best performing day: [BEST_DAY] with $[BEST_DAY_REVENUE]
- Worst performing day: [WORST_DAY] with $[WORST_DAY_REVENUE]
- Week-on-week revenue change: [WOW_CHANGE] (e.g. +8% or -4%)
- Top category for the week: [TOP_CATEGORY]
- Categories below target this week: [UNDERPERFORMING_CATEGORIES]
- Customer transaction count for week: [WEEKLY_TRANSACTIONS]

Your report must include:
1. Weekly headline (one sentence — on/above/below target by what %, week-on-week direction)
2. Revenue trend analysis (3–4 sentences — describe what the data shows across the week, no external assumptions)
3. Category performance (bullet points — one line per category mentioned in data)
4. Three specific recommendations for next week (each must be directly tied to data above)
5. Risk flag: if weekly revenue is more than 10% below target, add a bold "⚠️ RISK FLAG" with one sentence explaining the shortfall

Do not add context beyond the data provided. Do not reference economic conditions, seasonality, or competitor activity unless provided in the data.
Tone: analytical, direct, actionable. Audience: Regional Operations Manager.
Length: maximum 350 words.
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[STORE_NAME]` | System | Chadstone Shopping Centre |
| `[WEEK_END_DATE]` | System date | Sunday 30 March 2025 |
| `[WEEKLY_REVENUE]` | POS aggregation | $112,400 |
| `[WEEKLY_TARGET]` | Budget system | $105,000 |
| `[BEST_DAY]` | POS aggregation | Saturday |
| `[BEST_DAY_REVENUE]` | POS aggregation | $24,800 |
| `[WORST_DAY]` | POS aggregation | Monday |
| `[WORST_DAY_REVENUE]` | POS aggregation | $9,100 |
| `[WOW_CHANGE]` | Analytics dashboard | +7.0% |
| `[TOP_CATEGORY]` | POS category report | Outerwear |
| `[UNDERPERFORMING_CATEGORIES]` | POS category report | Accessories, Footwear |
| `[WEEKLY_TRANSACTIONS]` | POS system | 1,204 |

---

## 🏢 Intended Workflow or Task

This prompt runs every Monday morning, aggregating the seven P08 daily summaries into a single weekly trend report.

- **Trigger:** Monday morning automated run using POS data from previous 7 days
- **Actor:** Regional Operations Manager reviews and uses for weekly planning meeting
- **Timing:** Auto-generated at 7am Monday; available before morning team meeting
- **Next step:** Regional Operations Manager uses report in weekly store performance review

```
7 × P08 daily data aggregated → [P09 RUNS each Monday 7am]
    → Weekly report emailed to Regional Operations Manager
    → Used in Monday morning store performance review meeting
```

---

## ❗ Problem Being Solved

Regional Operations Managers at StyleFlow currently compile weekly performance reports manually, pulling data from individual store POS exports, budget spreadsheets, and email summaries. This takes approximately **2–3 hours every Monday morning**.

With 12 stores each requiring a weekly report, the company loses approximately **24–36 hours of regional management time every Monday** — time that could be spent on strategy and coaching.

**Pain points addressed:**
- 2–3 hours of manual data aggregation per store per week, per regional manager
- Inconsistent report formats across stores preventing meaningful comparison
- Risk flags (stores significantly below target) sometimes missed due to data volume

---

## ⚡ Automation Potential

**Level: Very High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Extremely high — same format every Monday, every store |
| Data availability | All inputs aggregated automatically from POS and budget systems |
| Human judgment needed | Low — Regional Manager reviews risk flags and validates recommendations |
| Integration possibility | Full API integration feasible; report auto-emailed to distribution list |
| Estimated time saving | ~85% (2–3 hours → 15–20 min review per store) |

**Human-in-the-loop role:** Regional Operations Manager reviews risk flags and top-line numbers against own knowledge of store context before using in the weekly meeting.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| Data aggregation error from POS system produces incorrect weekly totals | Medium | Data validation check before prompt runs; totals cross-checked against raw export |
| Risk flag threshold (10%) may not reflect all business-critical shortfalls | Medium | Regional Manager can override flag threshold in system settings per store |
| Recommendations based only on sales data — ignores staffing, events, store issues | Medium | Regional Manager contextualises recommendations with store knowledge before acting |
| Report replaces rather than supplements manager judgment | Medium | Training documentation clarifies AI report is a decision-support tool, not a decision-maker |

**Overall risk rating: LOW** — high automation suitability; risk flag feature adds safety net for critical underperformance.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 10 March 2025
**Prompt:** `Write a weekly sales report for this retail store based on these 7 days of data: [DATA]`
**Output:** Readable narrative but recommendations were generic ("improve weekend performance") and no risk flagging for underperformance.
**Observed effect:** Regional Manager found report "informative but not actionable" — still needed to do their own analysis to identify priority stores.
**Lesson learned:** Recommendations must be explicitly data-grounded; risk threshold flag is essential for operational prioritisation.

---

### v1.1 — Data-grounded recommendations + risk flag added ✅ Current
**Date:** 17 March 2025
**Change:** Added "three specific recommendations each tied directly to data"; added 10% below target risk flag with ⚠️ symbol
**Output:** Regional Manager confirmed recommendations were "specific enough to act on" in 4 of 5 test reports. Risk flag correctly identified underperforming store in 1 test case.
**Observed effect:** Regional Manager prep time for Monday meeting reduced from 2–3 hours to approximately 20 minutes across all stores.
**Lesson learned:** Explicit risk thresholds with visual indicators (⚠️) ensure critical information is not missed when reviewing multiple store reports.

---

## 🔗 Related Prompts

- **Previous in chain:** P08 — Daily Sales Performance Summary
- **Parent section:** 04 — Retail Analytics
