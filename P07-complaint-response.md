# P07 · Customer Complaint Response Draft

**Section:** 03 — Customer Service
**Workflow step:** Step 2 of 3
**Current version:** v1.2
**Status:** ✅ Tested
**Last updated:** March 2026

---

## 📌 Prompt Text (v1.2 — current)

```
You are a customer service agent at StyleFlow Retail Group, a multi-store fashion retailer known for quality and care.

Draft a professional, empathetic response to the following customer complaint.

Complaint category: [COMPLAINT_CATEGORY]
Urgency level: [URGENCY_LEVEL]
Original complaint: [COMPLAINT_TEXT]

Your response must:
1. Open with a genuine, specific acknowledgement of the customer's experience (do not use "I understand your frustration" — use different language)
2. Apologise clearly without admitting legal liability
3. State the specific next step StyleFlow will take to resolve the issue (choose the appropriate resolution based on category):
   - Refund / Exchange: "We will process a full refund to your original payment method within 3–5 business days."
   - Delivery / Dispatch: "We are investigating your order with our dispatch team and will provide an update within 24 hours."
   - Product Quality: "We would like to arrange a replacement or full refund — please reply with your order number."
   - Staff Conduct: "We take this feedback seriously and will review it with our store management team within 2 business days."
   - In-Store Experience / Other: "We would like to make this right — a team member will contact you within 1 business day."
4. Close with a warm, forward-looking statement that does not overpromise

Tone: warm, professional, empathetic. Never defensive.
Length: maximum 180 words.
Do not include: discount offers, admission of legal fault, specific staff names, or internal process details.
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[COMPLAINT_CATEGORY]` | P06 JSON output — "category" field | Product Quality |
| `[URGENCY_LEVEL]` | P06 JSON output — "urgency" field | Medium |
| `[COMPLAINT_TEXT]` | Original complaint text | "The zip on my jacket broke after one wear..." |

---

## 🏢 Intended Workflow or Task

This prompt is **Step 2** of the customer complaint handling chain, triggered after P06 triage is complete.

- **Trigger:** P06 JSON output parsed; ticket routed to correct team queue; agent assigned
- **Actor:** Customer service agent reviews and personalises draft before sending
- **Timing:** Within SLA — High urgency: 2 hours; Medium: 24 hours; Low: 48 hours
- **Next step:** Agent sends response; ticket status updated in CRM; P08 triggered if unresolved after follow-up

```
P06 routes ticket to agent → [P07 RUNS with P06 data] → Agent reviews draft
    → Agent personalises and sends → CRM updated with response
    → If unresolved after 48 hours: escalation triggered
```

---

## ❗ Problem Being Solved

StyleFlow agents currently spend an average of **12–15 minutes drafting each customer response** from scratch — a significant time cost at 200 complaints per day.

With AI drafting, agent time per response drops to **3–5 minutes** (reading, personalising, and sending). Across 200 daily complaints, this saves approximately **24–40 agent-hours per day** — the equivalent of 3–5 full-time positions.

Beyond time, inconsistent tone across agents creates reputational risk. Some agents are too formal; others make implicit admissions of liability.

**Pain points addressed:**
- High agent time per response reducing capacity to handle complaint volume
- Tone and liability risk inconsistency across the customer service team
- New agents struggling to craft appropriate responses without extensive training

---

## ⚡ Automation Potential

**Level: High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same response structure for each complaint category |
| Data availability | Inputs come directly from P06 output and original complaint text |
| Human judgment needed | Medium — agent review required; personalisation expected for High urgency |
| Integration possibility | Direct integration with CRM email/response module feasible |
| Estimated time saving | ~70% (12–15 min → 3–5 min per response) |

**Human-in-the-loop role:** Agent reads full draft, confirms resolution statement matches actual CRM records (e.g., order status), personalises opening if needed, and clicks send. No rewriting expected for Low/Medium complaints at v1.2.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| Resolution statement does not match actual system records (e.g., refund already processed) | Medium | Agent must verify resolution statement against CRM before sending |
| Draft sounds templated — customer notices it is AI-generated | Medium | Agent personalisation step required; v1.2 instruction bans "I understand your frustration" cliché |
| Implicit liability admission in apology language | High | "Apologise without admitting legal liability" constraint; legal team reviewed approved resolution statements |
| High-urgency complaints handled with Low-urgency tone | Medium | Urgency level passed as input; prompt adjusts resolution statement accordingly |

**Overall risk rating: MEDIUM** — suitable for agent-assisted automation with mandatory review before send.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 6 March 2025
**Prompt:** `Write a polite response to this customer complaint: [COMPLAINT_TEXT]`
**Output:** Generic, opened with "I understand your frustration" in every response. No category-specific resolution. No word limit.
**Observed effect:** Agents rewrote 80% of the draft before sending. No meaningful time saving.
**Lesson learned:** Must specify banned phrases, category-specific resolutions, and tone constraints explicitly.

---

### v1.1 — Category-specific resolutions added
**Date:** 12 March 2025
**Change:** Added complaint category as input; added category-specific resolution statements; added 180-word limit
**Output:** Noticeably better. Correct resolution for category in 9 of 10 test runs. Still opened with generic acknowledgements.
**Observed effect:** Agent edit time reduced from ~14 min to ~7 min.
**Lesson learned:** Banning specific clichéd phrases produces more natural-sounding output than requesting "empathetic tone" alone.

---

### v1.2 — Banned clichés + liability constraint + urgency input added ✅ Current
**Date:** 17 March 2025
**Change:** Banned "I understand your frustration"; added "apologise without admitting legal liability"; added urgency level as input to adjust response framing
**Output:** Agents report draft is "send-ready with minor personalisation" in 8 of 10 cases.
**Observed effect:** Average agent edit time: ~4 min. Legal reviewed approved resolution statements — no liability exposure found.
**Lesson learned:** Explicit banned phrases and liability constraints are the most impactful changes for customer-facing response drafts.

---

## 🔗 Related Prompts

- **Previous in chain:** P06 — Complaint Triage
- **Parent section:** 03 — Customer Service
