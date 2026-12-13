# Appendix A — Framework Crosswalk: NIST AI RMF + ISO/IEC 42001

**Organization:** Northstar State Hospital (fictional — sample data)
**Purpose:** Show, not just claim, how this program aligns to the two frameworks in the learning plan. A reviewer should be able to trace any framework requirement to the deliverable that satisfies it.
**Status:** Portfolio demonstration — function- and clause-level mapping, not a certification audit. Formal certification against ISO/IEC 42001 would require an accredited assessor.
**Companion documents:** Deliverables 1–8; Appendix C (Controls & Evidence Matrix).

## Part 1 — NIST AI Risk Management Framework (AI RMF 1.0)

The AI RMF organizes trustworthy-AI work into four functions. This program runs in that order: govern first, then map, then measure, then manage.

### GOVERN — Cultivate a culture of risk management

GOVERN asks: Are there policies, roles, accountability, and a culture that make AI risk management real rather than decorative?

| What GOVERN requires | Satisfied by | Evidence in this program |
|----------------------|--------------|--------------------------|
| AI governance policies, processes, and procedures | Deliverable 1 (Charter), Deliverable 2 (Acceptable Use Policy) | Signed charter; published policy; annual review cycle |
| Roles, responsibilities, and accountability structures | Deliverable 1, §4–§5 (Committee, decision rights) | Named committee seats; decision-rights table; one accountable owner per system |
| Workforce diversity and AI literacy | Deliverable 2, §8 (Training) | Role-based training requirements; completion tracked on the dashboard |
| Organizational culture of risk awareness | Deliverable 1, §7 (Escalation); Deliverable 2, §7 (Reporting) | No-retaliation reporting route; escalation paths that bypass the meeting cycle for serious events |
| Engagement with relevant stakeholders | Deliverable 1, §4 (Committee composition) | Clinical, privacy, security, legal, procurement, frontline clinical seats |

### MAP — Identify and categorize risks

MAP asks: What AI systems exist, in what context, for whom, and what could go wrong?

| What MAP requires | Satisfied by | Evidence in this program |
|-------------------|--------------|--------------------------|
| Inventory and categorization of AI systems | Deliverable 3 (Inventory) | 10 systems with owners, purposes, data types, risk tiers |
| Context and purpose of each system | Deliverable 3; Deliverable 4, §1–§2 | Approved-use statements; data-flow descriptions; out-of-scope uses listed |
| Identification of benefits and risks | Deliverable 4, §4; Deliverable 6 (Risk Register) | Risk analysis by domain: privacy, security, bias, patient safety, operational, legal |
| Characterization of affected people and groups | Appendix B (Impact Assessment) | Affected-group analysis for the ambient scribe |

### MEASURE — Assess, analyze, and track risks

MEASURE asks: How do you know whether the risks you identified are actually controlled — with metrics, not assertions?

| What MEASURE requires | Satisfied by | Evidence in this program |
|-----------------------|--------------|--------------------------|
| Metrics and evaluation of AI trustworthiness | Deliverable 4, §5 (Monitoring plan) | Note-accuracy audits, edit-rate monitoring, correction-rate monitoring |
| Independent evaluation where appropriate | Deliverable 5 (Vendor Assessment) | Vendor evidence reviewed and scored; gaps treated as findings, not footnotes |
| Tracking of metrics over time | Deliverable 8 (Dashboard) | Quarterly KRIs: assessments current, training completion, incidents, containment time |
| Human–AI interaction evaluation | Deliverable 4, §4.4 (Automation bias) | Edit-rate and time-to-sign monitoring; automation-bias training |

### MANAGE — Prioritize, respond, and monitor

MANAGE asks: What do you do about the risks, and how do you keep doing it?

| What MANAGE requires | Satisfied by | Evidence in this program |
|----------------------|--------------|--------------------------|
| Risk prioritization and response planning | Deliverable 6 (Risk Register) | Inherent vs. residual ratings; owners; statuses; review dates |
| Response to incidents and failures | Deliverable 7 (Incident Response Procedure) | Severity tiers, containment targets, return-to-service approvals, post-incident reviews |
| Monitoring, feedback, and continual improvement | Deliverable 8 (Dashboard); Deliverable 1, §8 (Reporting) | Monthly committee review; quarterly executive dashboard; annual program review |
| Third-party risk management | Deliverable 5 (Vendor Assessment) | Scored assessments; conditions with due dates; re-assessment triggers |

## Part 2 — ISO/IEC 42001 (AI Management System)

ISO/IEC 42001 uses the standard management-system structure (Clauses 4–10, shared with ISO 27001) plus AI-specific controls in Annex A. The Charter is the core of this management system; the other deliverables are its operating records.

### Clauses 4–10

| Clause | What it requires | Satisfied by |
|--------|------------------|--------------|
| 4 — Context of the organization | Scope of the AI management system; interested parties; their needs | Deliverable 1, §2 (Scope) and §4 (Committee/stakeholders) |
| 5 — Leadership | Leadership commitment; AI policy; roles and responsibilities | Deliverable 1, §3–§5; Deliverable 2 (Policy) |
| 6 — Planning | AI risk assessment; risk treatment; objectives | Deliverables 4 and 6; Appendix B (Impact Assessment) |
| 7 — Support | Resources, competence, awareness, communication, documented information | Deliverable 2, §8 (Training); this document set itself as documented information |
| 8 — Operation | Operational planning and control; AI system lifecycle processes | Deliverable 1, §6 (Lifecycle); Deliverable 3 (Intake and tiering) |
| 9 — Performance evaluation | Monitoring, measurement, internal audit, management review | Deliverable 8 (Dashboard); Deliverable 1, §8 (Reporting cadence) |
| 10 — Improvement | Nonconformity, corrective action, continual improvement | Deliverable 7, §8 (Post-incident review); Deliverable 1, §8 (Annual review) |

### Annex A — AI-specific controls (summary mapping)

| Annex A control area | What it covers | Satisfied by |
|----------------------|----------------|--------------|
| AI policies | Documented AI policy aligned to organizational objectives | Deliverables 1 and 2 |
| Internal organization | Roles, responsibilities, and reporting lines for AI | Deliverable 1, §4–§5 |
| Resources for AI systems | People, competence, and infrastructure needed to run AI responsibly | Deliverable 1, §4; Deliverable 2, §8 |
| Assessing impacts of AI systems | Impact assessments for AI systems, especially higher-risk ones | Appendix B |
| AI system lifecycle processes | Defined processes across the AI lifecycle | Deliverable 1, §6 |
| Data for AI systems | Responsible acquisition, quality, and handling of data used by AI | Deliverables 3, 4, 5 (data types, data flows, retention) |
| Information for interested parties | Transparency about AI use to those affected | Deliverable 2 (staff transparency); Appendix B (patient transparency) |
| Use of AI systems | Controls on how AI systems are actually used | Deliverable 2 (Approved/prohibited uses); Deliverable 4 (Human review requirements) |
| Third-party and customer relationships | Due diligence and oversight of external AI providers | Deliverable 5 |

## Part 3 — How the two frameworks fit together in this program

- **NIST AI RMF tells you what good risk management looks like** (govern, map, measure, manage). **ISO/IEC 42001 tells you how to run it as a repeatable system** (scope, leadership, planning, operation, evaluation, improvement). This program uses both: the RMF shapes the thinking, 42001 shapes the machinery.
- **HIPAA sits underneath both for healthcare:** it supplies the legal floor for privacy and security risk analysis. Where this program cites HIPAA concepts (minimum necessary data, BAA, breach determination), it is applying the frameworks to a healthcare context, not adding a third framework.
- **What this crosswalk is not:** It is not a claim of ISO certification, and it is not a clause-by-clause audit. It is a portfolio demonstration that the author can map real program artifacts to real framework requirements — which is exactly the skill employers test in AI governance interviews.

*End of Appendix A.*
