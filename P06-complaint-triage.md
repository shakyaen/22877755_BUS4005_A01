# P06 · Customer Complaint Triage and Classification

**Section:** 03 — Customer Service
**Workflow step:** Step 1 of 3
**Current version:** v1.2
**Status:** ✅ Tested
**Last updated:** March 2026

---

## 📌 Prompt Text (v1.2 — current)

```
You are a customer service triage system for StyleFlow Retail Group, a multi-store fashion retailer.

Classify the following customer complaint.

Choose EXACTLY ONE category from this approved list:
- Refund / Exchange
- Delivery / Dispatch
- Product Quality
- Staff Conduct
- Website / App
- In-Store Experience
- Other

Rate urgency as exactly one of: Low / Medium / High
Use "High" if the complaint mentions: personal injury, discrimination, significant financial loss (over $200), 
or threats of legal action or social media escalation.
Use "Medium" if the complaint mentions: repeated failed resolution attempts, damaged goods, or delays over 7 days.
Use "Low" for all other complaints.

Complaint text: [COMPLAINT_TEXT]

Respond in JSON only. Do not add any explanation, greeting, preamble, or text outside the JSON block.

{
  "category": "[chosen category from list above]",
  "urgency": "[Low / Medium / High]",
  "one_line_reason": "[One sentence explaining category and urgency choice]",
  "suggested_team": "[Refunds Team / Delivery Team / Quality Team / People Team / Tech Team / Store Team / Senior Agent]"
}
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[COMPLAINT_TEXT]` | Raw complaint from email inbox or web form | "I bought a jacket three weeks ago and the zip broke after one wear. I've emailed twice and nobody has replied. This is unacceptable." |

---

## 🏢 Intended Workflow or Task

This prompt is **Step 1** of the customer complaint handling chain. It runs automatically on every incoming complaint.

- **Trigger:** New complaint received via email inbox or website contact form
- **Integration:** JSON output is parsed by CRM to route ticket to correct team queue automatically
- **Timing:** Runs within seconds of complaint receipt (automated pipeline)
- **Next step:** P07 (Customer Response Draft) queued for the assigned team agent

```
Complaint arrives → [P06 RUNS] → JSON parsed by CRM system
                              → Ticket routed to correct team queue
                              → If urgency = High: manager alert triggered immediately
                              → P07 queued for assigned agent
```

---

## ❗ Problem Being Solved

StyleFlow's customer service team manually triages an average of **180–220 complaints per day** across all channels. Manual triage by a team leader takes 3–5 minutes per ticket.

At 200 complaints/day: that is **10–17 hours of triage time daily — eliminated by automation**.

Beyond time savings, manual triage creates routing inconsistency — different team leaders classify identical complaints differently, causing backlogs in some queues and idle capacity in others.

**Pain points addressed:**
- 10–17 hours of daily manual triage work across the customer service team
- Routing inconsistency causing unequal queue loads and slower resolution times
- High-urgency complaints (e.g. injury, legal threats) not always prioritised correctly

---

## ⚡ Automation Potential

**Level: Very High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Extremely high — same classification task for every complaint |
| Data availability | Input is the complaint text itself — always available |
| Human judgment needed | Very low for routine cases; "Other" and "High" flags trigger human review |
| Integration possibility | JSON output integrates directly with CRM routing rules via API |
| Estimated time saving | ~95% — from 3–5 min manual to near-instant automated triage |

**Human-in-the-loop role:** Weekly accuracy audit by team leader. Daily review of all "Other" category tickets. High-urgency flags reviewed by Customer Service Manager within 1 hour.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| Complaint spans two categories (e.g. delivery AND refund) | Medium | "Other" catch-all category captures ambiguous cases; senior agent reviews |
| Urgency misclassified — serious complaint marked Low | High | Explicit urgency criteria in prompt; weekly accuracy audit with correction loop |
| JSON format breaks if model adds extra text | Medium | "Do not add explanation outside JSON" constraint; API-side JSON schema validation |
| Customer data processed without adequate privacy controls | Medium | Complaint text not stored in LLM logs; enterprise/private deployment required |

**Overall risk rating: MEDIUM** — suitable for full automation with weekly accuracy audit and daily "Other" category review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 4 March 2025
**Prompt:** `Classify this customer complaint and rate its urgency: [COMPLAINT_TEXT]`
**Output:** Prose response — "This appears to be a delivery issue and seems moderately urgent."
**Observed effect:** Could not be parsed by CRM system. Required manual re-entry of every result. No time saving.
**Lesson learned:** For system integration, output must be machine-readable JSON from the start.

---

### v1.1 — JSON output enforced
**Date:** 10 March 2025
**Change:** Added JSON output requirement. Categories still undefined — model used its own labels.
**Output:** JSON returned but categories varied: "shipping", "logistics", "late delivery" all used for the same complaint type.
**Observed effect:** CRM routing broke — categories did not match routing rules. Required manual correction of ~40% of outputs.
**Lesson learned:** Must provide a fixed, constrained category list. The model cannot define its own taxonomy reliably.

---

### v1.2 — Constrained category list + explicit urgency criteria + suggested team field ✅ Current
**Date:** 16 March 2025
**Change:** Added approved category list with "In-Store Experience" added; explicit Low/Medium/High urgency criteria; added "suggested_team" field to output
**Output:** Consistent JSON matching CRM routing rules in 47 of 50 test cases (94% accuracy).
**Observed effect:** Misclassification rate: 6%. Weekly audit introduced. CRM integration successful.
**Lesson learned:** Constrained categories + explicit urgency criteria + team routing field = reliable, actionable output for automation.

---

## 📊 A/B Test Results

**Test date:** 18 March 2025 | **Sample:** 50 real complaints (anonymised) | **Evaluator:** Customer Service Manager

| Criteria | v1.0 | v1.2 |
|----------|------|------|
| Machine-parseable output | 0% | 100% |
| Category accuracy | N/A | 94% |
| Urgency accuracy | N/A | 92% |
| CRM integration success | Failed | Successful |

---

## 🔗 Related Prompts

- **Next in chain:** P07 — Customer Response Draft
- **If urgency = High:** P05 — Escalation Summary (adapted for customer complaints)
- **Parent section:** 03 — Customer Service
