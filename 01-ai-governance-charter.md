# Deliverable 1 — AI Governance Charter

**Organization:** Northstar State Hospital (fictional — sample data)
**Effective date:** October 2026 (sample)
**Owner:** AI Governance Lead
**Approver:** AI Governance Committee
**Review cycle:** Annual, or sooner after a serious AI incident or major regulatory change
**Status:** Sample implementation (fictional data) — not legal advice

## 1. Purpose

This charter establishes how Northstar State Hospital governs artificial intelligence: who decides, what must be reviewed before use, and how risk is monitored after deployment. Its goal is simple — AI that helps patients and staff, without exposing patient data, harming patients, or creating risks nobody owns.

## 2. Scope

**In scope:**
- Any AI system used clinically, operationally, or administratively, whether built internally, bought from a vendor, or embedded in an existing product (for example, an AI feature inside the electronic health record).
- Generative AI tools used by staff, including ambient scribes, chatbots, summarization, coding assistants, and scheduling tools.
- AI used in research involving hospital data or systems.

**Out of scope:**
- General, non-AI software with no learning, prediction, or generative component.
- Purely personal, non-work use of AI on personal devices with no hospital data (still covered by general staff conduct rules, but not by this charter).

**The one rule that matters most:** No AI system may be used with patient data, or in a way that affects patient care, until it is inventoried, risk-tiered, and approved under this charter. Discovery of an unapproved system triggers the intake process and, if patient data is involved, a privacy review.

## 3. Principles

1. **Patient safety first.** If an AI output could affect a diagnosis, treatment, or clinical record, a qualified human reviews it before it is relied upon.
2. **Privacy by design.** Minimum necessary data only. No patient data in unapproved tools, ever.
3. **Human oversight.** AI supports decisions; it does not replace clinical judgment. High-risk systems require a named human reviewer.
4. **Accountability.** Every AI system has one named owner. "The vendor" or "the committee" is not an owner.
5. **Transparency.** Staff and, where appropriate, patients can know when AI is involved and what it does.
6. **Equity.** High-risk systems are checked for performance differences across patient groups before approval and during monitoring.
7. **Evidence over claims.** Vendor marketing is not evidence. Approval requires documentation: data handling, testing, limitations, and monitoring.

## 4. AI Governance Committee

| Seat | Role in governance |
|------|--------------------|
| Executive sponsor — Chief Medical Information Officer (chair) | Accountable for the program; chairs decisions |
| AI Governance Lead (secretary) | Runs intake, inventory, assessments, dashboard |
| Chief Information Security Officer | Security review, vendor security, incident response |
| Privacy Officer | PHI, breach determination, patient privacy |
| Legal & Compliance | Contracts, regulatory obligations, policy approval |
| Clinical safety / Quality | Patient-safety review of clinical AI |
| Clinical informatics | Clinical workflow and EHR integration |
| Procurement | Ensures no AI purchase bypasses intake |
| Research representative | Research AI and data-use oversight |
| Nursing / frontline clinical representative | Workflow reality-check: will staff actually use this safely? |

**Quorum:** Chair (or delegate) + AI Governance Lead + Privacy or Security + Clinical safety (for clinical systems).
**Cadence:** Monthly committee meeting; quarterly executive report; ad hoc meeting within 5 business days for a High-risk decision or a serious incident.

## 5. Decision rights

| Decision | Who decides | Notes |
|----------|-------------|-------|
| Approve a Low-risk system | AI Governance Lead | Recorded in inventory; reported to committee |
| Approve a Medium-risk system | AI Governance Committee | Requires completed assessment |
| Approve a High-risk system | AI Governance Committee, with executive sponsor sign-off | Requires full assessment + vendor assessment (if third-party) |
| Conditional approval | AI Governance Committee | Conditions, owners, and due dates recorded; system reviewed again by the due date |
| Do not approve / suspend a system | AI Governance Committee or executive sponsor | Suspension may be immediate for a patient-safety or data-exposure risk |
| Accept a residual risk | System owner + committee | Residual risk must be written in the risk register, not assumed |
| Approve a policy or charter change | Committee + Legal & Compliance | Annual review at minimum |

**Appeals:** A system owner may appeal a decision with new evidence (for example, new vendor testing). Appeals go back to the committee; they do not bypass it.

## 6. Lifecycle — what happens at each stage

| Stage | Governance action | Evidence produced |
|-------|-------------------|-------------------|
| Intake | Owner submits use case, data types, vendor, purpose | Intake record in inventory |
| Tier | Committee (or Lead, for Low) assigns risk tier | Tier rationale recorded |
| Assess | Risk assessment completed; vendor assessment if third-party | Deliverables 4 and 5 |
| Decide | Approve / conditional / do not approve | Decision + conditions + review date |
| Deploy | Controls verified before go-live (access, logging, training, human review) | Go-live checklist signed |
| Monitor | Metrics, drift/bias reviews, incident tracking | Dashboard (Deliverable 8) |
| Review / retire | Annual review for High systems; re-assessment on material change | Review record; retired systems removed from active inventory |

**Material change triggers re-assessment:** new patient population, new data type, new vendor model version, new clinical use, new subprocessor, or a serious incident.

## 7. Escalation

- **Staff concern about an AI tool:** Report to the AI Governance Lead or Privacy Officer; concerns may be raised without retaliation.
- **Suspected data exposure or patient-safety event:** Follow the AI Incident Response Procedure (Deliverable 7) immediately — do not wait for the next committee meeting.
- **Vendor refuses to provide required evidence:** Escalate to Procurement and Legal; approval cannot proceed on missing evidence for a High-risk system.
- **Disagreement between clinical and security reviewers:** Chair decides, with dissent recorded.

## 8. Reporting

- Monthly: committee reviews new intakes, open conditions, incidents, and overdue items.
- Quarterly: executive dashboard (Deliverable 8) to executive leadership.
- Annually: full program review — charter, policy, inventory completeness, risk register, vendor currency, training completion.

## 9. Document control

| Version | Date | Change |
|---------|------|--------|
| 1.0 | October 2026 (sample) | Initial version |

*End of Deliverable 1.*
