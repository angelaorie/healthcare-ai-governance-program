# Healthcare AI Governance Program

**Organization:** Northstar State Hospital
**Owner:** AI Governance Lead
**Version:** 1.0 — October 2026

> **Sample data note:** Northstar State Hospital, its vendors, people, systems, and figures in this program are fictional. The program is a reference implementation showing how AI governance operates in a hospital setting. It is not legal advice; adapting it for a real organization requires review by that organization's legal, privacy, clinical safety, and compliance teams.

## Overview

This program governs how artificial intelligence is introduced and used across the hospital: what must be reviewed before use, who decides, what evidence is required, and how risk is monitored after deployment. It covers clinical, operational, and administrative AI, whether built internally, bought from a vendor, or embedded in an existing product such as the electronic health record.

The operating rule is simple: no AI system is used with patient data, or in a way that affects patient care, until it is inventoried, risk-tiered, and approved. High-risk systems require a risk assessment, an impact assessment, vendor due diligence where applicable, enforced human review, and ongoing monitoring. Every system has one named owner; every risk has one named owner; residual risk is recorded and accepted explicitly, never assumed.

**Current state:** 10 AI systems inventoried — 4 High, 4 Medium, 2 Low. Approval status: 6 approved, 3 conditional, 1 under review. Twelve risks are tracked in the risk register, with no High residual risk after controls.

## Contents

| # | Document | File | Purpose |
|---|----------|------|---------|
| 1 | AI Governance Charter | [01-ai-governance-charter.md](01-ai-governance-charter.md) | Scope, principles, committee, decision rights, system lifecycle |
| 2 | AI Acceptable Use Policy | [02-ai-acceptable-use-policy.md](02-ai-acceptable-use-policy.md) | Approved and prohibited uses, staff responsibilities, escalation |
| 3 | AI System Inventory | [03-ai-system-inventory.md](03-ai-system-inventory.md) | All AI systems in use, with owners, purposes, data types, and risk tiers |
| 4 | AI Risk Assessment | [04-ai-risk-assessment-ambient-scribe.md](04-ai-risk-assessment-ambient-scribe.md) | Worked assessment of a high-risk use case: ambient AI scribe |
| 5 | Third-Party AI Vendor Assessment | [05-third-party-ai-vendor-assessment.md](05-third-party-ai-vendor-assessment.md) | Vendor due diligence: data handling, model security, contracts, oversight |
| 6 | AI Risk Register | [06-ai-risk-register.md](06-ai-risk-register.md) | Program risks with likelihood, impact, controls, owners, residual risk |
| 7 | AI Incident Response Procedure | [07-ai-incident-response-procedure.md](07-ai-incident-response-procedure.md) | Response to AI failures, data exposure, misuse, and security incidents |
| 8 | Executive Governance Dashboard | [08-executive-governance-dashboard.md](08-executive-governance-dashboard.md) | Key risk indicators, approval status, control gaps, decisions needed |

| Appendix | File | Purpose |
|----------|------|---------|
| A — Framework Crosswalk | [appendix-a-framework-crosswalk.md](appendix-a-framework-crosswalk.md) | Mapping to NIST AI RMF functions and ISO/IEC 42001 clauses |
| B — AI Impact Assessment | [appendix-b-ai-impact-assessment.md](appendix-b-ai-impact-assessment.md) | Impact assessment for the ambient AI scribe: affected groups, benefits, harms, equity, consent, redress |
| C — Controls & Evidence Matrix | [appendix-c-controls-evidence-matrix.md](appendix-c-controls-evidence-matrix.md) | Every program control with its owner, supporting evidence, and review frequency |

## Framework alignment

The program is structured on the NIST AI Risk Management Framework and ISO/IEC 42001, with HIPAA privacy and security requirements applied throughout for the healthcare context. Appendix A provides the full mapping; in brief:

| Framework element | Where it operates in this program |
|-------------------|-----------------------------------|
| NIST AI RMF — Govern | Charter and Acceptable Use Policy: policies, roles, accountability, training |
| NIST AI RMF — Map | Inventory, risk tiering, risk and impact assessments |
| NIST AI RMF — Measure | Monitoring metrics, note audits, vendor evidence review, dashboard KRIs |
| NIST AI RMF — Manage | Risk register, conditional approvals, incident response, quarterly review |
| ISO/IEC 42001 — Clauses 4–5 | Charter: scope, leadership, roles |
| ISO/IEC 42001 — Clause 6 | Risk assessment, impact assessment, risk register |
| ISO/IEC 42001 — Clauses 7–8 | Training, documented information, lifecycle operation, intake control |
| ISO/IEC 42001 — Clauses 9–10 | Dashboard, management review, post-incident improvement |

## Implementation roadmap (90 days)

**Phase 0 — Set up (Days 1–7).** Adopt the Charter and name the AI Governance Committee. Publish the Acceptable Use Policy and require acknowledgment from all staff who use AI tools. Announce a single intake route: no clinical or patient-data AI use before inventory and tiering. *Done when: committee named, charter signed, policy published, intake live.*

**Phase 1 — Inventory and tier (Days 8–21).** Discovery sweep across IT, clinical informatics, revenue cycle, research, and procurement, including unapproved "shadow AI." Record every system in the inventory and assign risk tiers by patient-safety impact, PHI exposure, and system autonomy. *Done when: 100% of known systems inventoried; every High system has a named owner.*

**Phase 2 — Assess the highest risks (Days 22–45).** Full risk assessment and impact assessment for each High system, starting with the ambient AI scribe. Record privacy, security, bias, patient-safety, operational, and legal risks; required controls; and a decision: approve, approve with conditions, or do not approve. Log all risks in the register. *Done when: every High system has both assessments and a recorded decision.*

**Phase 3 — Vendor assurance (Days 30–60).** Scored due diligence for every third-party AI system: data handling, model security, contractual obligations including a Business Associate Agreement where PHI is involved, and ongoing oversight. Conditions carry owners and due dates; re-assessment is annual and on material change. *Done when: every external vendor has a current assessment.*

**Phase 4 — Incident readiness (Days 46–60).** Adopt the incident response procedure alongside existing incident and breach-response processes. Run a tabletop exercise. Confirm that any AI incident can be reconstructed: system version, inputs and outputs, human reviewer. *Done when: tabletop completed, procedure tested, gaps assigned.*

**Phase 5 — Controls and evidence (Days 61–75).** Populate the controls and evidence matrix. Test it: sample controls at random and produce the evidence. A control whose evidence cannot be produced is aspirational, not operating. *Done when: every control has evidence on file or a dated plan to produce it.*

**Phase 6 — Report and sustain (Days 76–90, then quarterly).** Publish the first executive dashboard. Settle into rhythm: committee monthly, dashboard quarterly, full program review annually. *Done when: executives can answer from one page what AI is running, what the top risks are, and what decisions are needed.*

## Roles

| Role | Owns |
|------|------|
| Executive sponsor (Chief Medical Information Officer) | Program accountability, executive decisions |
| AI Governance Lead | Day-to-day program, inventory, assessments, dashboard |
| Privacy Officer | PHI, patient privacy, breach determination |
| Chief Information Security Officer | Security controls, vendor security review, incident response |
| Clinical safety / quality | Patient-safety review of clinical AI |
| Legal & compliance | Contracts, regulatory obligations, policy approval |
| Procurement | No AI purchase without governance intake |
| System owners (clinical/operational) | Their system's risks, monitoring, and review |

## Document control

| Version | Date | Change |
|---------|------|--------|
| 1.0 | October 2026 | Initial version: 8 deliverables and 3 appendices |
