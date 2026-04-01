# P01 · New-Hire Welcome Email

**Section:** 01 — Onboarding
**Workflow step:** Step 1 of 3
**Current version:** v1.2
**Status:** ✅ Tested and approved
**Last updated:** March 2026

---

## 📌 Prompt Text (v1.2 — current)

```
You are an HR onboarding specialist at StyleFlow Retail Group, a multi-store fashion retail company.

Draft a warm, professional welcome email for a new [JOB_TITLE] joining [STORE_LOCATION] on [START_DATE].

Include the following sections:
1. A warm welcome expressing genuine excitement about the new hire joining the team
2. A brief overview of the role (2–3 sentences, no technical jargon)
3. A first-week schedule summary (orientation Day 1, floor shadowing Day 2–3, solo floor Day 4–5)
4. Key contacts: their line manager [MANAGER_NAME] and HR contact [HR_CONTACT_NAME]
5. One practical piece of advice for their first week

Tone: warm, encouraging, and professional.
Length: maximum 220 words.
Do not include: salary details, contract terms, or personal data beyond name, role, and start date.
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[JOB_TITLE]` | HRIS new hire record | Sales Associate |
| `[STORE_LOCATION]` | HRIS location field | Chadstone Shopping Centre |
| `[START_DATE]` | HRIS start date | Monday 7 April 2025 |
| `[MANAGER_NAME]` | HRIS reporting line | Priya Sharma |
| `[HR_CONTACT_NAME]` | Static — HR team roster | James Okafor |

---

## 🏢 Intended Workflow or Task

This prompt is **Step 1** of the onboarding communication chain at StyleFlow Retail Group.

- **Trigger:** New hire record confirmed and approved in HRIS system
- **Actor:** HR coordinator reviews draft and clicks send
- **Timing:** Within 24 hours of contract signing
- **Next step:** P02 (Induction Schedule) is generated and attached to this email

```
HRIS confirmation → [P01 RUNS] → HR coordinator reviews → Email sent to new hire
                                                         → P02 induction schedule attached
```

---

## ❗ Problem Being Solved

HR coordinators at StyleFlow Retail Group spend an average of **45 minutes per hire** drafting personalised welcome emails from scratch.

With a retail turnover rate of approximately 60% annually across 12 stores, and each store hiring an average of 3–4 staff per month, the company generates over **500 welcome emails per year**. At 45 minutes each, that represents **375 hours of HR coordinator time annually** — the equivalent of nearly 10 working weeks.

**Pain points addressed:**
- Inconsistent tone and missing information across different coordinators
- Key logistics (manager name, first-week schedule) sometimes omitted, creating confusion on Day 1
- Emails sometimes delayed 2–3 days post-contract signing, reducing new hire confidence

---

## ⚡ Automation Potential

**Level: High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same structure every hire, every store |
| Data availability | All placeholders exist in HRIS; API integration feasible |
| Human judgment needed | Low — tone review only before sending |
| Integration possibility | Could trigger automatically from HRIS new hire workflow |
| Estimated time saving | ~80% (45 min → ~8–10 min including review) |

**Human-in-the-loop role:** HR coordinator reads output, confirms placeholders resolved correctly, and clicks send. Editing is rarely required at v1.2.

**Scaling note:** Across 12 StyleFlow stores, this saves approximately **300 hours annually** compared to manual drafting.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| Hallucination if placeholders are empty or malformed | Medium | HRIS integration validates all fields before prompt runs; null fields block execution |
| Generic output that does not feel personalised | Low | Role assignment and specific section structure produce consistent personalisation at v1.2 |
| Confidential data included accidentally | Low | Prompt explicitly excludes salary/contract terms; HRIS integration does not pass financial fields |
| Tone mismatch for senior or specialist roles | Low | Prompt scoped to frontline retail only; separate template used for management hires |

**Overall risk rating: LOW** — suitable for near-full automation with lightweight human review step retained.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 3 March 2025
**Prompt:** `Write a welcome email for a new staff member starting at our store.`
**Output:** Generic, unstructured, 380 words, missing all key contacts and schedule details.
**Observed effect:** Required complete rewrite — no time saving achieved.
**Lesson learned:** Role assignment, structure, word limit, and explicit field list are all essential for usable output.

---

### v1.1 — Added role framing and structure
**Date:** 9 March 2025
**Change:** Added "You are an HR onboarding specialist" role + numbered section list
**Output:** Much better structure; coordinator only needed minor tone edits. No word limit — output ran to 300+ words.
**Observed effect:** Edit time reduced from 45 min to ~14 min.
**Lesson learned:** Word limits and explicit exclusion clauses are essential for production-ready output.

---

### v1.2 — Added word limit and exclusion constraints ✅ Current
**Date:** 15 March 2025
**Change:** Added 220-word cap; added explicit "do not include" clause for salary/contract terms
**Output:** Consistent, send-ready output in 4 of 5 test runs. Average coordinator edit time: under 3 minutes.
**Observed effect:** Rated "excellent" or "good" by 3 HR coordinators in blind review.
**Lesson learned:** Explicit exclusion constraints prevent the most common errors without requiring post-editing.

---

## 📊 A/B Test Results

**Test date:** 17 March 2025 | **Evaluators:** 3 HR coordinators (blind review)

| Criteria | v1.0 score | v1.2 score |
|----------|------------|------------|
| Readability | 2/5 | 4.7/5 |
| Completeness | 1/5 | 4.8/5 |
| Tone appropriateness | 3/5 | 4.5/5 |
| Send-ready without edit | 0/5 | 4.0/5 |
| **Overall** | **1.5/5** | **4.5/5** |

---

## 🔗 Related Prompts

- **Next in chain:** P02 — Induction Schedule
- **Parent section:** 01 — Onboarding
