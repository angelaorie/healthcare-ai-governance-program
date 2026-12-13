# Deliverable 8 — Executive Governance Dashboard

**Organization:** Northstar State Hospital (fictional — sample data)
**Reporting period:** Q3 2026 (sample) — as of October 2026
**Prepared by:** AI Governance Lead, for the AI Governance Committee and executive leadership
**Status:** Sample implementation (fictional data) — not legal advice

## How to read this dashboard

One page, four questions: What AI are we running? What are the top risks? Where are the gaps? What decisions do you need to make? Everything below traces back to the other deliverables — no number here appears from nowhere.

## 1. Program at a glance

| Measure | Value (sample) | Source |
|---------|----------------|--------|
| AI systems inventoried | 10 | Deliverable 3 |
| High-risk systems | 4 | Deliverable 3 |
| Medium-risk systems | 4 | Deliverable 3 |
| Low-risk systems | 2 | Deliverable 3 |
| Approved | 6 | Deliverable 3 |
| Conditional approval | 3 | Deliverable 3 |
| Under review | 1 (AI-002 radiology triage) | Deliverable 3 |
| Suspended / not approved | 0 | Deliverable 3 |
| Risks in register | 12 (0 High, 10 Medium, 2 Low residual) | Deliverable 6 |

## 2. Key risk indicators (KRIs)

| Indicator | This quarter (sample) | Target / threshold | Status |
|-----------|------------------------|--------------------|--------|
| Inventory coverage (known systems inventoried) | 100% | 100% | 🟢 On track |
| High-risk systems with a current risk assessment | 4 of 4 | 100% | 🟢 On track |
| High-risk systems with a current model card / limitations record | 3 of 4 | 100% | 🟡 Gap — AI-002 outstanding (under review) |
| External vendors with a current assessment | 6 of 7 | 100% | 🟡 Gap — RadInsight assessment in progress |
| Open conditions past due | 0 | 0 | 🟢 On track |
| Open conditions due next quarter | 2 (AI-001 subgroup data; AI-001 audio retention) | — | 🟡 Watch |
| Workforce AI training completion | 87% | 95% | 🟡 Gap — see Section 3 |
| AI incidents this quarter | 2 (1 SEV-3, 1 SEV-4) | 0 SEV-1/2 | 🟢 No serious incidents |
| Incidents with post-incident review within 14 days | 2 of 2 | 100% | 🟢 On track |
| Shadow AI reports this quarter | 5 | Downward trend desired | 🟡 Watch — all resolved; see Section 3 |

**Status key:** 🟢 On track · 🟡 Gap or watch item with an owner and due date · 🔴 Needs executive decision or immediate action. No red items this quarter (sample).

## 3. Control gaps and actions

| Gap | Linked deliverable | Owner | Due | Status |
|-----|--------------------|-------|-----|---------|
| AI-001 subgroup accuracy data not yet received from vendor | Deliverables 4, 5 | Clinical Safety | Dec 2026 | In progress |
| AI-001 audio retention at 30 days vs. 7-day target | Deliverables 4, 5 | Privacy Officer | Jan 2027 | In progress |
| AI-002 vendor assessment incomplete; system remains under review (not live) | Deliverables 3, 5 | AI Governance Lead | Dec 2026 | In progress |
| AI training completion at 87% vs. 95% target — two departments behind | Deliverable 2 | Department managers + AI Governance Lead | Nov 2026 | In progress |
| Shadow AI: 5 reports, all resolved with approved alternatives offered | Deliverable 3 | AI Governance Lead | Closed | Closed |

## 4. Top risks (from the risk register, Deliverable 6)

| Risk | Residual | Why it is on this page |
|------|----------|------------------------|
| R-02 — Hallucinated or omitted content in AI-drafted notes | Medium | Direct patient-record risk; pilot audits are the control |
| R-03 — Uneven AI performance across patient groups | Medium | Equity risk; subgroup data outstanding for two systems |
| R-06 — Vendor retains data too long or uses it beyond contract | Medium | Privacy risk; retention condition outstanding for AI-001 |
| R-07 — Automation bias: staff signing AI output without checking | Medium | Human-oversight risk; edit-rate monitoring in place |

## 5. Approval status — systems needing attention

| System | Status | Next step |
|--------|--------|-----------|
| AI-002 Radiology triage | Under review | Complete vendor assessment; committee decision due Dec 2026 |
| AI-001 Ambient scribe | Conditional (pilot) | Pilot review Jan 2027 before any expansion |
| AI-005 Discharge summary drafting | Conditional | Monthly accuracy audit in Q1; review Jan 2027 |
| AI-009 De-identification tool | Conditional | Re-validation of de-identification quality due Jan 2027 |

All other systems are approved and on routine monitoring.

## 6. Incidents this quarter (summary)

| Incident | System | Severity | Outcome (sample) |
|----------|--------|----------|------------------|
| Scribe draft omitted a medication change; caught by clinician before signing | AI-001 | SEV-3 | Corrected; added to accuracy audit sample; no patient impact |
| Scribe outage for 3 hours; manual documentation fallback used | AI-001 | SEV-4 | Downtime procedure worked; vendor root-cause report filed |

No SEV-1 or SEV-2 incidents this quarter. Full incident records follow Deliverable 7.

## 7. Decisions needed from executives

1. **Endorse the January 2027 pilot review gate:** No expansion of the ambient scribe beyond primary care and cardiology until the pilot review is complete. (No action needed now — for noting.)
2. **Support the training push:** Two departments are behind the 95% target; executive sponsorship of manager follow-up is requested for November 2026.
3. **Note the AI-002 position:** Radiology triage remains not live pending its vendor assessment. If the clinical case for earlier deployment is made, it must come back through the committee — it cannot be fast-tracked outside governance.

## 8. Reporting cadence

| Report | Audience | Frequency |
|--------|----------|-----------|
| Committee pack (intakes, conditions, incidents, overdue items) | AI Governance Committee | Monthly |
| This dashboard | Executive leadership | Quarterly |
| Full program review (charter, policy, inventory completeness, register, vendor currency, training) | Committee + executives | Annually |
| Incident notification (SEV-1/2) | Executives | Within 24 hours of classification |

## 9. How to update this dashboard (so it stays honest)

1. Pull approval status from the inventory (Deliverable 3) — never retype it from memory.
2. Pull risk counts from the risk register (Deliverable 6).
3. Pull incident counts from incident records (Deliverable 7).
4. List every gap with an owner and due date. A gap without an owner is not a gap — it is an unowned risk, and it goes in Section 3 as 🔴 until owned.
5. Keep one quarter of history so trends (training, incidents, shadow AI) are visible.

*End of Deliverable 8 — and of the program.*
