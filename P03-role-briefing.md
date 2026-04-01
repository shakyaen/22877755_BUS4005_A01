# P03 · Day 1 Role Briefing Document

**Section:** 01 — Onboarding
**Workflow step:** Step 3 of 3
**Current version:** v1.1
**Status:** ✅ Tested
**Last updated:** March 2026

---

## 📌 Prompt Text (v1.1 — current)

```
You are an HR onboarding specialist at StyleFlow Retail Group, a multi-store fashion retail company.

Write a one-page role briefing document for a new [JOB_TITLE] to read on their first day at [STORE_LOCATION].

Include the following sections:
1. Your Role at a Glance — 3 bullet points summarising key responsibilities
2. What Good Looks Like — 3 examples of excellent performance in this role (customer service, teamwork, presentation standards)
3. Who to Ask — a short list of who to go to for: product questions, rosters, HR issues, and urgent incidents
4. Your First 30 Days — 3 milestones the new hire should aim to reach (e.g., knows product range, can process returns independently, completes OH&S training)

Tone: practical, friendly, and direct. Written as if speaking to the new hire.
Length: maximum 300 words.
Do not include: pay details, KPI targets with numbers, or disciplinary procedures.
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[JOB_TITLE]` | HRIS new hire record | Sales Associate |
| `[STORE_LOCATION]` | HRIS location field | Chadstone Shopping Centre |

---

## 🏢 Intended Workflow or Task

This prompt produces the document handed to the new hire at the start of Day 1, after completing their store tour.

- **Trigger:** New hire arrives for Day 1; document printed or emailed ahead of orientation
- **Actor:** Store manager hands document to new hire at start of Day 1
- **Timing:** Printed and ready before 9am on start date
- **Next step:** New hire retains document; manager references it during end-of-week check-in (see P02 Day 5)

```
New hire arrives Day 1 → Store manager provides [P03 document]
                      → Used as reference throughout first 30 days
                      → Referenced at Day 5 check-in with manager
```

---

## ❗ Problem Being Solved

Without a structured role briefing, new StyleFlow hires spend their first days uncertain about expectations, who to ask for help, and what success looks like in their first month. This creates anxiety, slows productivity, and increases early attrition.

Managers currently spend approximately **15–20 minutes per hire** verbally walking through role expectations — often inconsistently and without documentation. A printed or emailed briefing document eliminates repetition and gives new hires a persistent reference.

**Pain points addressed:**
- New hires unsure what is expected of them in the first 30 days
- Managers inconsistently communicating role standards across 12 stores
- No written reference for new hires to return to when uncertain

---

## ⚡ Automation Potential

**Level: High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | High — same roles hired repeatedly across stores |
| Data availability | Role title and store location are always available in HRIS |
| Human judgment needed | Low — manager may add one store-specific note |
| Integration possibility | Output can be auto-formatted as PDF for printing or emailing |
| Estimated time saving | ~75% (15–20 min manager briefing → 4 min doc review + print) |

**Human-in-the-loop role:** Store manager reads and optionally adds one store-specific detail (e.g., "our store uses XYZ stock system") before printing.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| Responsibilities described inaccurately for specific role variant | Medium | Manager review step catches role-specific errors before printing |
| "Who to Ask" section names not updated for each store | Medium | Placeholder design forces coordinator to specify contacts; blank fields block print |
| Document becomes outdated as store processes change | Low | Version date included on document; quarterly review process recommended |
| New hire overwhelmed by information on Day 1 | Low | 300-word cap keeps document concise and scannable |

**Overall risk rating: LOW** — with manager review, risk is minimal.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 7 March 2025
**Prompt:** `Write a briefing document for a new retail employee on their first day.`
**Output:** Overly long (500+ words), included performance review timelines and HR policy language inappropriate for Day 1.
**Observed effect:** Output confused new hires — too much compliance language, not enough practical guidance.
**Lesson learned:** Must specify sections explicitly and exclude compliance/HR policy content from Day 1 document.

---

### v1.1 — Structured sections + exclusions added ✅ Current
**Date:** 14 March 2025
**Change:** Added four explicit sections; added 300-word cap; excluded pay, KPIs with numbers, disciplinary content
**Output:** Clean, practical one-page document. Tested with 4 new hires across two stores — rated "helpful" or "very helpful" by all four.
**Observed effect:** Manager verbal briefing time reduced from 15–20 min to approximately 5 min Q&A.
**Lesson learned:** Structured sections with explicit exclusions produce a document that is immediately usable without editing.

---

## 🔗 Related Prompts

- **Previous in chain:** P02 — Induction Schedule
- **Parent section:** 01 — Onboarding
