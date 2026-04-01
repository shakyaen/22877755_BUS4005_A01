# P04 · Incident Report First Draft

**Section:** 02 — Operations
**Workflow step:** Step 1 of 3
**Current version:** v1.2
**Status:** ✅ Tested
**Last updated:** March 2026

---

## 📌 Prompt Text (v1.2 — current)

```
You are an operations analyst at StyleFlow Retail Group.

Using ONLY the information provided below, write a structured incident report.
Do not infer, assume, or add any information that is not explicitly stated in the notes provided.

Incident notes: [STAFF_NOTES]

Required sections:
1. Summary (2–3 sentences — what happened, when, where)
2. Timeline (bullet points with approximate times if stated in notes)
3. Root Cause (only if clearly stated in the notes — otherwise write exactly: "Root cause: Insufficient data — follow-up required")
4. Immediate Actions Taken (based only on notes provided)
5. Recommended Next Steps (practical, based on what is known)

Tone: factual, neutral, third-person.
Length: maximum 300 words.
If any section cannot be completed from the notes provided, write exactly: "Insufficient data — follow-up required."
Output this as plain structured text with clear section headers.
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[STAFF_NOTES]` | Staff member's verbal or written account entered by duty manager | "Customer slipped near the fitting rooms at approximately 3:15pm. Wet floor sign was not in place. First aid was called and an ice pack applied. Customer declined ambulance." |

---

## 🏢 Intended Workflow or Task

This prompt is **Step 1** of a 3-prompt incident management chain.

- **Trigger:** Staff member reports an incident in-store (verbal or via incident app)
- **Actor:** Duty manager enters staff notes and runs prompt; reviews draft report
- **Timing:** Within 2 hours of the incident occurring
- **Next step:** Duty manager verifies draft against CCTV and witness statements, then submits. If serious, P05 (Escalation Summary) is triggered.

```
Staff reports incident → Duty manager enters notes → [P04 RUNS]
    → Manager verifies against CCTV/witnesses → Signs off → Logged in system
    → If serious injury or legal risk: P05 triggered
```

---

## ❗ Problem Being Solved

Manual incident reports at StyleFlow take duty managers an average of **30 minutes** per incident — often under time pressure, at the end of a shift, with incomplete notes.

Across 12 stores with an estimated average of 3 incidents per week, this generates approximately **1,800 hours of report-writing annually**. With AI drafting (5 min) and human verification (10 min), total time per report drops to **15 minutes — a 50% saving of 900 hours per year**.

Beyond time savings, inconsistent reporting formats create compliance risk — reports vary in completeness and structure depending on who writes them.

**Pain points addressed:**
- Inconsistent report structure and completeness across stores and managers
- Duty managers under time pressure fabricating plausible-sounding causes not in evidence
- Reports submitted without adequate follow-up flagging, creating legal exposure

---

## ⚡ Automation Potential

**Level: Medium**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | High — same format required for every incident |
| Data availability | Dependent on quality of staff notes entered by duty manager |
| Human judgment needed | High — all factual claims must be verified before submission |
| Integration possibility | Output can be pasted into StyleFlow's incident management system |
| Estimated time saving | ~50% (30 min → 15 min per report including verification) |

**Human-in-the-loop role:** Duty manager must verify all factual claims against CCTV footage, witness statements, and system records before submitting. This is non-negotiable due to legal and insurance implications.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| Model infers causation not stated in notes | High | Grounding constraint: "ONLY the information provided below" + "do not infer or assume" added in v1.1 |
| Incomplete notes produce low-quality draft | Medium | "Insufficient data — follow-up required" fallback built into every section |
| Output submitted without human verification | High | Governance policy: manager sign-off mandatory; output watermarked DRAFT until approved |
| Legal/insurance implications from inaccurate report | High | Legal review required for any report involving injury, property damage, or threatened litigation |

**Overall risk rating: HIGH** — always requires human review and verification. Submission must never be automated.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 5 March 2025
**Prompt:** `Write an incident report based on these notes: [STAFF_NOTES]`
**Output:** Fluent and well-structured — but fabricated a probable cause ("likely caused by a cleaning schedule failure") not present in the notes.
**Observed effect:** Would have created a misleading legal record. Report had to be completely rewritten.
**Lesson learned:** Open-ended prompts allow the model to fill gaps with plausible-sounding but unverified claims. Grounding constraint is essential for legal/factual documents.

---

### v1.1 — Grounding constraint added
**Date:** 12 March 2025
**Change:** Added "Using ONLY the information provided" + "do not infer or assume" constraint
**Output:** Model no longer fabricates causes. Leaves gaps explicit. But output format was inconsistent across test runs.
**Observed effect:** 0 fabricated claims across 5 test runs. Manager review time ~12 min.
**Lesson learned:** Grounding constraint solves hallucination; explicit output format needed for consistency.

---

### v1.2 — Explicit fallback language and output format added ✅ Current
**Date:** 17 March 2025
**Change:** Added exact fallback phrase for incomplete sections; added "Output as plain structured text with clear section headers"
**Output:** Consistent format across all 6 test runs. Managers report significantly faster verification.
**Observed effect:** Manager review time down to ~10 min. Zero formatting issues in production testing.
**Lesson learned:** Specifying the exact fallback text prevents the model from paraphrasing it differently each time, which confused managers about what was missing vs. what was found.

---

## 🔗 Related Prompts

- **Next in chain:** P05 — Escalation Summary (triggered for serious incidents)
- **Parent section:** 02 — Operations
