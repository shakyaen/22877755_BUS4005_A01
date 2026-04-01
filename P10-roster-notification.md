# P10 · Staff Roster Change Notification

**Section:** 05 — Workforce Management
**Workflow step:** Standalone
**Current version:** v1.1
**Status:** ✅ Tested
**Last updated:** March 2026

---

## 📌 Prompt Text (v1.1 — current)

```
You are an HR coordinator at StyleFlow Retail Group, a multi-store fashion retailer.

Write a clear, professional notification message to inform a staff member of a change to their roster.

Staff member name: [STAFF_NAME]
Store location: [STORE_LOCATION]
Change type: [CHANGE_TYPE] — choose from: Shift Added / Shift Removed / Shift Time Changed / Day Changed
Original shift: [ORIGINAL_SHIFT] (e.g. Thursday 10 April, 9:00am–5:00pm)
New shift details: [NEW_SHIFT] (e.g. Thursday 10 April, 12:00pm–8:00pm) — leave blank if shift is removed
Reason for change: [CHANGE_REASON] — use "operational requirements" if no specific reason is to be shared
Manager approving change: [MANAGER_NAME]
Response required by: [RESPONSE_DEADLINE]

Your message must:
1. Address the staff member by first name
2. State the change clearly and specifically (date, time, nature of change)
3. Give the reason for the change (use the reason provided — do not embellish or add detail)
4. State the action required (confirm receipt by replying YES, or contact [MANAGER_NAME] if unable to accommodate)
5. Close with a professional, warm sign-off from [MANAGER_NAME]

Tone: clear, respectful, professional. Not overly formal.
Length: maximum 120 words.
Do not include: pay implications, disciplinary language, or reference to other staff members.
Format: plain text message suitable for SMS or workplace app (e.g. Deputy, Workforce.com).
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[STAFF_NAME]` | HRIS / roster system | Jordan |
| `[STORE_LOCATION]` | Roster system | Chadstone Shopping Centre |
| `[CHANGE_TYPE]` | Manager input | Shift Time Changed |
| `[ORIGINAL_SHIFT]` | Roster system | Thursday 10 April, 9:00am–5:00pm |
| `[NEW_SHIFT]` | Manager input | Thursday 10 April, 12:00pm–8:00pm |
| `[CHANGE_REASON]` | Manager input | Operational requirements |
| `[MANAGER_NAME]` | HRIS reporting line | Priya Sharma |
| `[RESPONSE_DEADLINE]` | Manager input | Wednesday 9 April, 5:00pm |

---

## 🏢 Intended Workflow or Task

This is a standalone prompt used by store managers when making individual roster changes outside of the automated scheduling cycle.

- **Trigger:** Store manager makes a roster change in the scheduling system and needs to notify the affected staff member
- **Actor:** Store manager runs prompt, reviews message, sends via workplace messaging app or SMS
- **Timing:** As soon as possible after roster change is confirmed — minimum 48 hours notice where possible
- **Next step:** Staff member confirms receipt; roster system updated with acknowledgement

```
Manager changes roster → [P10 RUNS] → Manager reviews message
    → Message sent via Deputy / SMS / workplace app
    → Staff member confirms receipt → Roster system updated
```

---

## ❗ Problem Being Solved

Store managers at StyleFlow handle an average of **15–25 individual roster change notifications per week** across a typical store. Drafting each message manually takes 5–8 minutes, particularly when managers need to word changes carefully to avoid employment relations issues.

At 20 notifications per week per store, across 12 stores: the company generates approximately **240 notifications weekly**, costing an estimated **20–32 management hours per week** in message drafting alone.

**Pain points addressed:**
- Inconsistent messaging tone — some managers too blunt, creating staff dissatisfaction
- Risk of inadvertently including pay implications or disciplinary language in roster messages
- Time pressure on managers to notify quickly without making communication errors

---

## ⚡ Automation Potential

**Level: High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same message structure for every roster change |
| Data availability | All inputs available from scheduling system and HRIS |
| Human judgment needed | Low — manager review for tone before sending; especially important for removals |
| Integration possibility | Could integrate directly with Deputy or Workforce.com messaging module |
| Estimated time saving | ~70% (5–8 min → 1–2 min review and send) |

**Human-in-the-loop role:** Store manager reads message before sending to confirm accuracy and appropriate tone — particularly for shift removals or contentious changes. Sending is never automated.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| Message sent with incorrect shift details | Medium | Manager must verify shift details against scheduling system before sending |
| Tone perceived as dismissive for sensitive changes (e.g. shift removal) | Medium | Manager review step; prompt specifies "respectful, professional" tone |
| Pay or penalty rate implications not communicated when legally required | High | Prompt output is communications only; pay implications addressed separately by payroll team |
| Message sent to wrong staff member | Low | Manager confirms recipient in scheduling app before sending |

**Overall risk rating: MEDIUM** — manager review before every send is mandatory; pay implications must be handled outside this prompt.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 8 March 2025
**Prompt:** `Write a message to tell a staff member their shift has changed: [DETAILS]`
**Output:** Overly casual ("Hey [name], just letting you know..."), no response deadline, no action required stated. Some outputs included pay rate implications not requested.
**Observed effect:** Managers had to rewrite messages significantly. One test output included a pay implication statement that would have been misleading.
**Lesson learned:** Must specify exact tone, required message components, response deadline, and explicit exclusions (pay, disciplinary language).

---

### v1.1 — Structured components + explicit exclusions + workplace app format added ✅ Current
**Date:** 15 March 2025
**Change:** Added five required message components; added response deadline field; added explicit exclusions (pay, disciplinary language, other staff names); specified plain text format for workplace apps
**Output:** Professional, clear, appropriately toned messages in all 6 test runs. Zero pay implication references. Managers rated output as "send-ready with minor personalisation" in 5 of 6 cases.
**Observed effect:** Manager drafting time reduced from 5–8 min to under 2 min including review.
**Lesson learned:** Specifying the output format (plain text for SMS/app) prevents the model from adding markdown formatting that breaks in messaging platforms.

---

## 🔗 Related Prompts

- **Related:** P01 — Welcome Email (same Onboarding/HR workflow family)
- **Parent section:** 05 — Workforce Management
