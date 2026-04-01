# P02 · Induction Schedule Generator

**Section:** 01 — Onboarding
**Workflow step:** Step 2 of 3
**Current version:** v1.2
**Status:** ✅ Tested and approved
**Last updated:** March 2026

---

## 📌 Prompt Text (v1.2 — current)

```
You are an HR coordinator at StyleFlow Retail Group, a multi-store fashion retail company.

Generate a structured 5-day induction schedule for a new [JOB_TITLE] starting at [STORE_LOCATION] on [START_DATE].

Use the following fixed framework:
- Day 1 (Monday): Company orientation, OH&S induction, meet the team, store tour, POS system login setup
- Day 2–3 (Tuesday–Wednesday): Floor shadowing with an experienced team member. Observe customer service, fitting room procedures, and stock management.
- Day 4 (Thursday): Supervised solo floor time, cash handling training, end-of-day procedures
- Day 5 (Friday): Independent floor shift, brief check-in with [MANAGER_NAME] at end of day to review first week

Format: a clear day-by-day table with two columns: Day and Activities.
Tone: professional and practical.
Maximum length: 250 words.
Do not include: pay rates, performance review details, or disciplinary information.
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[JOB_TITLE]` | HRIS new hire record | Sales Associate |
| `[STORE_LOCATION]` | HRIS location field | Chadstone Shopping Centre |
| `[START_DATE]` | HRIS start date | Monday 7 April 2025 |
| `[MANAGER_NAME]` | HRIS reporting line | Priya Sharma |

---

## 🏢 Intended Workflow or Task

This prompt is **Step 2** of the onboarding chain. It is triggered immediately after P01 (Welcome Email) and its output is attached to that email.

- **Trigger:** P01 welcome email approved and ready to send
- **Actor:** HR coordinator generates and attaches schedule to welcome email
- **Timing:** Same session as P01 — within 24 hours of contract signing
- **Next step:** Both P01 and P02 sent to new hire; P03 (Role Briefing) prepared for Day 1

```
P01 approved → [P02 RUNS] → Schedule attached to welcome email → Sent to new hire
                                                                → P03 queued for Day 1
```

---

## ❗ Problem Being Solved

Without a standardised induction schedule, new hires at StyleFlow have historically arrived on Day 1 with no structured plan — leading to inconsistent onboarding experiences, confusion about expectations, and higher early attrition.

Internal data shows that stores using structured induction schedules retain new staff at **23% higher rates in the first 90 days** compared to unstructured onboarding. Creating a tailored schedule manually takes HR coordinators approximately **20 minutes per hire**.

**Pain points addressed:**
- Inconsistent Day 1 experiences across 12 stores
- New hires unsure of expectations and activities, increasing anxiety and early resignation
- Store managers wasting floor time improvising induction activities

---

## ⚡ Automation Potential

**Level: Very High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Extremely high — same framework every hire |
| Data availability | All inputs available from HRIS |
| Human judgment needed | Very low — store manager may adjust Day 4–5 based on roster |
| Integration possibility | Direct HRIS integration feasible; output exportable as PDF |
| Estimated time saving | ~85% (20 min → 3 min including review) |

**Human-in-the-loop role:** Store manager reviews Day 4–5 activities and adjusts timing based on actual roster. No structural rewriting expected.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| Schedule generated for wrong role (e.g. stockroom vs floor) | Medium | Prompt uses job title placeholder — role-specific activities added in v1.2 |
| Store-specific processes not captured | Medium | Store manager reviews before sending; escalation path for complex stores |
| Model adds activities not in the framework | Low | Fixed framework in prompt constrains output to approved activities only |
| Privacy: schedule sent to wrong hire | Low | HR coordinator confirms recipient email before sending |

**Overall risk rating: LOW** — high automation suitability with brief manager review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 5 March 2025
**Prompt:** `Create a first week schedule for a new retail employee.`
**Output:** Vague, no table format, no day-by-day breakdown, included irrelevant HR policy text.
**Observed effect:** Output was not usable and required full manual rewrite.
**Lesson learned:** Must specify output format (table), exact day structure, and exclude irrelevant content explicitly.

---

### v1.1 — Added table format and day structure
**Date:** 11 March 2025
**Change:** Added table format requirement; specified Day 1–5 framework; added tone and length constraints
**Output:** Clean table output, correct structure, but activities were too generic ("work on the floor").
**Observed effect:** Usable as a template but required significant activity-level editing by coordinator.
**Lesson learned:** Specific activities must be listed in the prompt — model cannot infer retail-specific tasks reliably.

---

### v1.2 — Added specific activity list per day ✅ Current
**Date:** 16 March 2025
**Change:** Added specific activities for each day (POS login, OH&S, cash handling, etc.)
**Output:** Detailed, role-appropriate schedule ready for attachment with minimal editing.
**Observed effect:** Coordinator edit time reduced from 20 min to under 3 min. Tested across 5 hire scenarios.
**Lesson learned:** The more specific the activity list in the prompt, the less post-editing is required.

---

## 🔗 Related Prompts

- **Previous in chain:** P01 — Welcome Email
- **Next in chain:** P03 — Role Briefing (Day 1 document)
- **Parent section:** 01 — Onboarding
