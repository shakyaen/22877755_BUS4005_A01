# P08 · Daily Sales Performance Summary

**Section:** 04 — Retail Analytics
**Workflow step:** Step 1 of 2
**Current version:** v1.2
**Status:** ✅ Tested
**Last updated:** March 2026

---

## 📌 Prompt Text (v1.2 — current)

```
You are a retail business analyst at StyleFlow Retail Group, a multi-store fashion retailer.

Using ONLY the data provided below, write a concise daily sales performance summary for store managers.

Store: [STORE_NAME]
Date: [REPORT_DATE]
Daily sales data:
- Total revenue: [TOTAL_REVENUE]
- Target revenue: [TARGET_REVENUE]
- Units sold: [UNITS_SOLD]
- Top-selling category: [TOP_CATEGORY]
- Worst-performing category: [WORST_CATEGORY]
- Customer transactions: [TRANSACTION_COUNT]
- Average transaction value: [AVG_TRANSACTION_VALUE]

Your summary must include:
1. Performance headline (one sentence — % above or below target, stated clearly)
2. Key highlights (2 bullet points — what went well)
3. Areas for attention (2 bullet points — what underperformed)
4. One specific, actionable recommendation for tomorrow based only on the data provided
5. Comparison note: state whether today's revenue is above or below the 7-day average if [7DAY_AVG] is provided; otherwise omit this section

Do not fabricate trends, add external context, or make recommendations not supported by the data.
Tone: direct, data-driven, practical. Written for a store manager, not a finance analyst.
Length: maximum 250 words.
Format: structured sections with bold headers.
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[STORE_NAME]` | POS system | Chadstone Shopping Centre |
| `[REPORT_DATE]` | System date | Tuesday 25 March 2025 |
| `[TOTAL_REVENUE]` | POS end-of-day report | $18,450 |
| `[TARGET_REVENUE]` | Store budget system | $17,000 |
| `[UNITS_SOLD]` | POS system | 312 |
| `[TOP_CATEGORY]` | POS category report | Outerwear |
| `[WORST_CATEGORY]` | POS category report | Accessories |
| `[TRANSACTION_COUNT]` | POS system | 198 |
| `[AVG_TRANSACTION_VALUE]` | Calculated: revenue ÷ transactions | $93.18 |
| `[7DAY_AVG]` | Analytics dashboard | $16,200 (optional) |

---

## 🏢 Intended Workflow or Task

This prompt runs automatically at end-of-day to generate the daily performance summary sent to store managers and the regional operations team.

- **Trigger:** POS system closes end-of-day batch at 10pm
- **Actor:** Regional Operations Manager receives report; Store Manager reviews at start of next shift
- **Timing:** Auto-generated nightly; delivered by 10:30pm
- **Next step:** P09 (Weekly Trend Report) aggregates seven daily summaries each Monday

```
POS batch closes → Data extracted from POS + budget system → [P08 RUNS]
    → Summary emailed to Store Manager + Regional Operations Manager by 10:30pm
    → Data stored for P09 weekly aggregation
```

---

## ❗ Problem Being Solved

Store managers at StyleFlow currently compile their own end-of-day performance notes manually — a process taking **20–30 minutes** and often done at the end of an already long shift. Quality varies significantly: some managers write detailed analyses; others write a single line.

With 12 stores generating daily reports, the company currently loses approximately **60–90 hours of management time weekly** to manual reporting that could be automated.

**Pain points addressed:**
- Inconsistent reporting quality making regional comparison impossible
- Manager time lost to reporting at end of exhausting shifts
- Regional Operations team receiving inconsistent data in different formats

---

## ⚡ Automation Potential

**Level: Very High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Extremely high — same format every night, every store |
| Data availability | All inputs available directly from POS and budget systems via API |
| Human judgment needed | Very low — grounding constraint prevents fabrication; manager reviews output |
| Integration possibility | Full API integration with POS and email system feasible; near-zero manual effort possible |
| Estimated time saving | ~90% (25 min → 2–3 min manager review) |

**Human-in-the-loop role:** Store manager reads summary at start of next shift. Regional Operations Manager reviews for anomalies. No routine editing expected.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| Incorrect POS data fed to prompt (e.g., system glitch) | Medium | Data validation check before prompt runs; anomaly threshold triggers human review flag |
| Model makes recommendations not supported by data | Medium | "Do not fabricate trends or recommendations not supported by data" constraint in v1.1 |
| Report distributed to wrong stakeholders | Low | Email distribution list managed by IT, not the prompt |
| Managers over-rely on AI summary and stop reading raw data | Medium | Summary explicitly states it is derived from POS data; raw report always attached |

**Overall risk rating: LOW** — high automation suitability with lightweight manager review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 7 March 2025
**Prompt:** `Write a daily sales summary for a retail store using this data: [DATA]`
**Output:** Readable narrative but added external context ("the current economic climate suggests...") not in the data. Inconsistent format across test runs.
**Observed effect:** Regional Operations Manager had to verify 3 of 5 test summaries against raw POS data.
**Lesson learned:** Must add grounding constraint and specify exact sections to prevent model from adding unsupported context.

---

### v1.1 — Grounding constraint and structured sections added
**Date:** 13 March 2025
**Change:** Added "ONLY the data provided below"; added five explicit sections; added "do not fabricate trends" instruction
**Output:** Accurate, structured output. No fabricated context. But recommendation section was often vague ("focus on top categories tomorrow").
**Observed effect:** Store managers found recommendations unhelpful without specificity tied to data.
**Lesson learned:** Recommendation must be explicitly tied to data in prompt — "based only on the data provided" added.

---

### v1.2 — Data-grounded recommendation + 7-day comparison field added ✅ Current
**Date:** 18 March 2025
**Change:** Added "one specific, actionable recommendation based only on the data provided"; added optional 7-day average comparison field
**Output:** Specific, data-grounded recommendations in all 5 test runs. Store managers rated summaries "useful" or "very useful" in all cases.
**Observed effect:** Manager review time under 3 minutes. Regional Operations team confirmed consistent format across all 12 store test reports.
**Lesson learned:** Optional fields with explicit handling instructions ("omit this section if not provided") prevent errors when data is missing.

---

## 🔗 Related Prompts

- **Next in chain:** P09 — Weekly Trend Report
- **Parent section:** 04 — Retail Analytics
