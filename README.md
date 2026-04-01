# 📂 StyleFlow Retail Group — AI Prompt Library
### BUS4005 Assessment 1 — Prompt Library & Consultancy Pitch

**Business field:** Retail (Multi-store Fashion Retail)
**Organisation:** StyleFlow Retail Group (12-store fashion retailer)
**Trigger:** High-volume, repetitive operational workflows across HR, Operations, Customer Service, Analytics, and Workforce Management
**Total prompts:** 10 (across 5 sections)

---

## 🏢 Organisation Overview

StyleFlow Retail Group is a 12-store Australian fashion retailer facing common operational scaling challenges: high staff turnover (~60% annually), growing complaint volumes (~200/day), and manual reporting processes that consume significant management time. This prompt library proposes AI-assisted automation across five core business functions to reduce manual processing time, improve consistency, and free staff for higher-value work.

---

## 📋 Section Overview

| Section | Business Function | Trigger | Prompts |
|---------|------------------|---------|---------|
| [01 — Onboarding](#01--onboarding) | HR / People | New hire confirmed in HRIS | P01, P02, P03 |
| [02 — Operations](#02--operations) | Incident Management | Staff reports an incident | P04, P05 |
| [03 — Customer Service](#03--customer-service) | Complaint Handling | Complaint received via email/web | P06, P07 |
| [04 — Retail Analytics](#04--retail-analytics) | Sales Reporting | POS end-of-day batch closes | P08, P09 |
| [05 — Workforce Management](#05--workforce-management) | Roster Management | Manager makes a roster change | P10 |

---

## 01 — Onboarding

**Business function:** HR / People Operations
**Trigger:** New hire record confirmed and approved in HRIS system
**Purpose:** Automate the three core onboarding communications — welcome email, induction schedule, and Day 1 role briefing — to reduce HR coordinator time per hire from ~80 minutes to under 15 minutes, and ensure consistency across all 12 stores.

### Chain Diagram

```
HRIS confirms new hire
        │
        ▼
[P01 RUNS] — Welcome Email drafted
        │
        ├──► HR coordinator reviews → sends email to new hire
        │
        ▼
[P02 RUNS] — Induction Schedule generated → attached to P01 email
        │
        ▼
[P03 RUNS] — Role Briefing document → printed for Day 1 handover
        │
        ▼
New hire arrives Day 1 → receives P03 document → P02 schedule followed
```

### Prompts

| File | Prompt Name | Version | Status |
|------|-------------|---------|--------|
| [P01-welcome-email.md](P01-welcome-email.md) | New-Hire Welcome Email | v1.2 | ✅ Tested |
| [P02-induction-schedule.md](P02-induction-schedule.md) | Induction Schedule Generator | v1.2 | ✅ Tested |
| [P03-role-briefing.md](P03-role-briefing.md) | Day 1 Role Briefing Document | v1.1 | ✅ Tested |

---

## 02 — Operations

**Business function:** Store Operations / Incident Management
**Trigger:** Staff member reports an in-store incident (verbal or via incident app)
**Purpose:** Reduce manual incident report drafting time from 30 minutes to 15 minutes per report while eliminating fabricated causal claims through grounding constraints. Serious incidents are escalated via a structured executive summary.

### Chain Diagram

```
Staff reports incident (verbal/app)
        │
        ▼
Duty manager enters staff notes
        │
        ▼
[P04 RUNS] — Incident Report first draft generated (DRAFT watermark)
        │
        ▼
Manager verifies against CCTV + witnesses → signs off
        │
        ├──► Logged in incident management system (MEDIUM/LOW incidents)
        │
        └──► [P05 RUNS] — Escalation Summary for senior management (HIGH/CRITICAL only)
                  │
                  ▼
        Operations Manager reviews → Legal/Communications notified if CRITICAL
```

### Prompts

| File | Prompt Name | Version | Status |
|------|-------------|---------|--------|
| [P04-incident-report.md](P04-incident-report.md) | Incident Report First Draft | v1.2 | ✅ Tested |
| [P05-escalation-summary.md](P05-escalation-summary.md) | Incident Escalation Summary | v1.1 | ✅ Tested |

---

## 03 — Customer Service

**Business function:** Customer Experience / Complaint Handling
**Trigger:** New customer complaint received via email inbox or website contact form
**Purpose:** Replace 10–17 hours of daily manual triage with near-instant automated classification (P06), and reduce agent response drafting time by 70% (P07). Target: 200 complaints per day handled with consistent tone, accurate routing, and appropriate urgency prioritisation.

### Chain Diagram

```
Customer complaint received (email / web form)
        │
        ▼
[P06 RUNS] — Complaint classified + urgency rated → JSON output
        │
        ▼
CRM parses JSON → routes ticket to correct team queue
        │
        ├──► If urgency = High: Customer Service Manager alerted immediately
        │
        ▼
Agent assigned → [P07 RUNS] — Response draft generated using P06 data
        │
        ▼
Agent reviews → personalises → sends
        │
        ▼
CRM updated → ticket closed or escalated
```

### Prompts

| File | Prompt Name | Version | Status |
|------|-------------|---------|--------|
| [P06-complaint-triage.md](P06-complaint-triage.md) | Customer Complaint Triage | v1.2 | ✅ Tested |
| [P07-complaint-response.md](P07-complaint-response.md) | Customer Complaint Response Draft | v1.2 | ✅ Tested |

---

## 04 — Retail Analytics

**Business function:** Sales Performance Reporting
**Trigger:** POS system closes end-of-day batch (nightly); Monday morning weekly aggregation
**Purpose:** Eliminate 20–30 minutes of nightly manual report writing per store (P08), and 2–3 hours of weekly aggregation per regional manager (P09). Deliver consistent, data-grounded performance summaries with automatic risk flagging for stores significantly below target.

### Chain Diagram

```
POS end-of-day batch closes (10pm nightly)
        │
        ▼
Data extracted from POS + budget system
        │
        ▼
[P08 RUNS] — Daily Sales Summary generated per store
        │
        ▼
Summary emailed to Store Manager + Regional Operations Manager by 10:30pm
        │
        ▼ (every Monday, 7am)
7 × daily P08 data aggregated
        │
        ▼
[P09 RUNS] — Weekly Trend Report generated per store
        │
        ▼
Report emailed to Regional Operations Manager → used in Monday morning review meeting
```

### Prompts

| File | Prompt Name | Version | Status |
|------|-------------|---------|--------|
| [P08-daily-sales-summary.md](P08-daily-sales-summary.md) | Daily Sales Performance Summary | v1.2 | ✅ Tested |
| [P09-weekly-trend-report.md](P09-weekly-trend-report.md) | Weekly Sales Trend Report | v1.1 | ✅ Tested |

---

## 05 — Workforce Management

**Business function:** Roster / Scheduling Communications
**Trigger:** Store manager makes an individual roster change outside the automated scheduling cycle
**Purpose:** Replace 5–8 minutes of manual message drafting per roster change notification with a 1–2 minute review-and-send workflow. Across 12 stores averaging 20 notifications per week, this saves approximately 20–32 hours of management time weekly.

### Chain Diagram

```
Manager makes roster change in scheduling system
        │
        ▼
[P10 RUNS] — Roster change notification drafted
        │
        ▼
Manager reviews message → sends via Deputy / SMS / workplace app
        │
        ▼
Staff member confirms receipt → roster system updated
```

### Prompts

| File | Prompt Name | Version | Status |
|------|-------------|---------|--------|
| [P10-roster-notification.md](P10-roster-notification.md) | Staff Roster Change Notification | v1.1 | ✅ Tested |

---

## 📊 Library Summary

| Metric | Value |
|--------|-------|
| Total prompts | 10 |
| Business sections | 5 |
| Chained prompt sequences | 3 (Onboarding, Operations, Customer Service) |
| Standalone prompts | 2 (P08 Daily Summary, P10 Roster Notification) |
| Prompts with 2+ documented versions | 10/10 |
| Highest automation potential | P06 Complaint Triage (Very High — 95% time reduction) |
| Highest risk rating | P04 Incident Report / P05 Escalation (HIGH — human review mandatory) |
| Estimated total annual hours saved | 1,600+ hours across 12 stores |

---

## 🔑 Key Prompting Techniques Used

| Technique | Prompts | Purpose |
|-----------|---------|---------|
| Role framing (RACE) | All prompts | Anchors tone, expertise, and organisational context |
| Grounding constraints | P04, P05, P08, P09 | Prevents hallucination in factual/legal documents |
| Constrained output format | P06, P07, P08 | Enables CRM/system integration via JSON or structured text |
| Explicit exclusions | P01, P03, P07, P10 | Prevents liability language, confidential data, or irrelevant content |
| Prompt chaining | P01→P02→P03, P04→P05, P06→P07, P08→P09 | Creates automated pipelines with human checkpoints |
| Fallback language | P04, P05 | Handles incomplete inputs without fabrication |

---

## ⚠️ Governance Principles

All prompts in this library follow these governance rules:

1. **Human-in-the-loop at every step** — no prompt auto-submits any output
2. **AI drafts, humans decide** — all outputs require human review before use
3. **Grounding over generation** — factual prompts use "ONLY the information provided" constraints
4. **Version control** — every prompt has a minimum of 2 documented versions with lessons learned
5. **Risk-rated** — each prompt carries an explicit risk rating (LOW / MEDIUM / HIGH) with mitigation strategies

---

> 📁 **Portfolio structure:** Each prompt file follows the standard template with all 5 required fields: Prompt Text, Intended Workflow, Problem Being Solved, Automation Potential, and Risks & Limitations — plus Version History documenting iterative improvement.
