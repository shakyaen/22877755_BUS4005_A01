# P05 · Incident Escalation Summary

**Section:** 02 — Operations
**Workflow step:** Step 2 of 3
**Current version:** v1.1
**Status:** ✅ Tested
**Last updated:** March 2026

---

## 📌 Prompt Text (v1.1 — current)

```
You are an operations analyst at StyleFlow Retail Group.

Using ONLY the verified incident report below, write a concise escalation summary for senior management.

Verified incident report: [VERIFIED_INCIDENT_REPORT]

Your escalation summary must include:
1. Incident headline (one sentence — type, location, date/time)
2. Severity rating: choose exactly one — CRITICAL / HIGH / MEDIUM — with a one-sentence justification
   Use CRITICAL if: injury requiring hospitalisation, threatened litigation, or media/reputational risk
   Use HIGH if: injury treated on-site, significant property damage, or regulatory breach possible
   Use MEDIUM if: near-miss, minor injury, or contained operational disruption
3. Current status (what has been done so far, in 2–3 sentences)
4. Recommended management action (specific, actionable — not generic)
5. Escalation deadline: the date by which management must respond

Do not add information not present in the verified report.
Tone: direct, factual, executive-level.
Length: maximum 200 words.
Format: structured sections with bold headers.
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[VERIFIED_INCIDENT_REPORT]` | Output of P04 after manager verification and sign-off | Full text of verified P04 report |

---

## 🏢 Intended Workflow or Task

This prompt is **Step 2** of the incident management chain, triggered only for HIGH or CRITICAL incidents.

- **Trigger:** Duty manager flags incident as requiring senior escalation after P04 sign-off
- **Actor:** Operations Manager receives and reviews escalation summary
- **Timing:** Within 4 hours of incident sign-off for HIGH; within 1 hour for CRITICAL
- **Next step:** Operations Manager approves escalation response; legal or external affairs notified if CRITICAL

```
P04 verified & signed → Duty manager flags for escalation → [P05 RUNS]
    → Escalation summary sent to Operations Manager
    → CRITICAL: Legal + Communications team notified within 1 hour
```

---

## ❗ Problem Being Solved

When serious incidents occur, duty managers must manually draft a separate escalation email to senior management — often while managing the ongoing situation on the floor. This dual burden leads to delayed escalations, inconsistent severity ratings, and incomplete information reaching decision-makers.

At StyleFlow, delayed escalation has previously resulted in **two regulatory compliance notices in FY2024**, both involving incidents that were not communicated to senior management within required timeframes.

**Pain points addressed:**
- Duty managers unsure how to frame severity for senior audiences
- Escalation emails written inconsistently — some too detailed, some missing critical facts
- Management unable to act promptly due to unclear or delayed communication

---

## ⚡ Automation Potential

**Level: Medium**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Moderate — only triggered for serious incidents (~20% of all reports) |
| Data availability | Input is the verified P04 report — always available when triggered |
| Human judgment needed | High — severity rating and management action require human sign-off |
| Integration possibility | Output can be auto-routed to Operations Manager via incident management system |
| Estimated time saving | ~60% (25 min manual escalation email → 10 min review of AI draft) |

**Human-in-the-loop role:** Operations Manager reviews severity rating and recommended action before approving distribution. Duty manager must confirm the verified report used as input is accurate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| Incorrect severity rating (under-rating a CRITICAL incident) | High | Explicit severity criteria in prompt; Operations Manager always reviews before distribution |
| Escalation sent before incident report is verified | High | Prompt chain requires verified P04 as input — unverified reports must not be used |
| Confidential incident details distributed too widely | Medium | Escalation summary distributed only to named senior stakeholders via secure channel |
| Recommended action is too generic to be useful | Low | v1.1 prompt specifies "specific, actionable" instruction; tested output reviewed by Operations Manager |

**Overall risk rating: HIGH** — severity misclassification has direct legal and regulatory consequences. Human review is mandatory at every step.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 10 March 2025
**Prompt:** `Summarise this incident report for senior management: [VERIFIED_INCIDENT_REPORT]`
**Output:** Readable but used undefined severity labels ("moderate", "fairly serious") that meant different things to different managers.
**Observed effect:** Operations Manager had to follow up with duty manager in 3 of 5 test cases to clarify severity. No time saving achieved.
**Lesson learned:** Severity ratings must be constrained to a defined list with explicit criteria — ambiguous language creates more work, not less.

---

### v1.1 — Constrained severity ratings + escalation deadline added ✅ Current
**Date:** 16 March 2025
**Change:** Added CRITICAL/HIGH/MEDIUM classification with explicit trigger criteria; added escalation deadline field; specified "direct, executive-level" tone
**Output:** Consistent severity ratings in 5 of 5 test runs. Operations Manager confirmed output was "immediately actionable" in all cases.
**Observed effect:** Escalation communication time reduced from 25 min to ~10 min. Zero follow-up clarification requests in testing.
**Lesson learned:** Constrained severity classifications with explicit criteria are the single most important element for executive-level escalation prompts.

---

## 🔗 Related Prompts

- **Previous in chain:** P04 — Incident Report First Draft
- **Next in chain:** P06 — Complaint Triage (separate workflow)
- **Parent section:** 02 — Operations
