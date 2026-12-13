# Deliverable 6 — AI Risk Register

**Organization:** Northstar State Hospital (fictional — sample data)
**Owner:** AI Governance Lead
**As of:** October 2026 (sample)
**Review cycle:** Monthly by the committee; High residual risks reviewed quarterly by executives
**How to read it:** Likelihood × Impact gives the rating before controls (inherent) and after controls (residual). "Residual" is what the hospital actually lives with — it must be owned and reviewed, not just accepted silently.
**Status:** Portfolio demonstration — not legal advice

## Register

| ID | Risk | Linked systems | Likelihood (inherent) | Impact (inherent) | Inherent | Key controls | Owner | Residual | Status | Next review |
|----|------|----------------|------------------------|-------------------|----------|--------------|-------|----------|--------|-------------|
| R-01 | Patient data entered into unapproved public AI tools (shadow AI) | All | High | High | **High** | Acceptable Use Policy (Del. 2); approved-tools list; staff training; discovery sweeps (Del. 3) | Privacy Officer | Medium | Open — controls operating, monitoring ongoing | Monthly |
| R-02 | Hallucinated or omitted clinical content enters the patient record via AI-drafted notes | AI-001, AI-005 | Medium | High | **High** | Clinician review before signing; high-risk content checklist; monthly note audits | Clinical Safety | Medium | Open — pilot monitoring | Jan 2027 |
| R-03 | Bias: AI performs unevenly across patient groups (sepsis prediction, triage, transcription) | AI-002, AI-003, AI-001 | Medium | High | **High** | Subgroup performance evidence required; correction-rate monitoring; equity review before approval | Clinical Safety | Medium | Open — subgroup data outstanding for AI-001, AI-002 | Jan 2027 |
| R-04 | Manipulation of AI through crafted inputs (e.g., misleading text pasted into a note or chatbot prompt) | AI-004, AI-001 | Medium | Medium | Medium | Input handling in approved tools; human review; incident reporting route | CISO | Medium | Open | Quarterly |
| R-05 | Model drift: accuracy degrades over time as patient mix or practice changes | AI-002, AI-003 | Medium | High | **High** | Scheduled performance reviews; drift/bias review cadence; re-assessment trigger | System owners + Clinical Safety | Medium | Open | Quarterly |
| R-06 | Vendor retains patient data too long or uses it beyond the contract | AI-001, AI-002, AI-004, AI-006 | Medium | High | **High** | BAA; retention limits; deletion attestation; vendor assessments (Del. 5) | Privacy Officer | Medium | Open — AI-001 retention condition outstanding | Jan 2027 |
| R-07 | Automation bias: staff stop checking AI output under time pressure | AI-001, AI-003, AI-005, AI-006 | High | High | **High** | Automation-bias training; edit-rate monitoring; feedback to departments | AI Governance Lead + CMIO | Medium | Open — pilot monitoring | Jan 2027 |
| R-08 | Excessive access: too many people or systems can reach AI tools and their data | All | Medium | Medium | Medium | Least-privilege access; periodic access reviews; MFA for admin access | CISO | Low | Controlled | Quarterly |
| R-09 | Missing documentation: no model card, limitations, or decision record for an AI system | All | Medium | Medium | Medium | Inventory completeness checks; model-card requirement for High systems | AI Governance Lead | Low | Controlled | Quarterly |
| R-10 | AI incident detected late or handled inconsistently | All | Medium | High | **High** | Incident Response Procedure (Del. 7); tabletop exercise; logging requirements | CISO + Privacy Officer | Medium | Open — tabletop scheduled | Dec 2026 |
| R-11 | Regulatory or contractual noncompliance (state AI rules, HIPAA, FDA boundaries for clinical software) | AI-001, AI-002, AI-003 | Medium | High | **High** | Legal & Compliance review per assessment; contract terms; annual program review | Legal & Compliance | Medium | Open | Quarterly |
| R-12 | Patient-safety event from a wrong or delayed AI recommendation (alert fatigue, missed triage) | AI-002, AI-003 | Low | High | Medium | Human review; alert-performance monitoring; clinical safety review of overrides | Clinical Safety | Medium | Open | Quarterly |

## Summary (sample)

- **Total risks:** 12 — 7 High inherent, 5 Medium inherent.
- **Residual after controls:** 0 High, 10 Medium, 2 Low.
- **Top residual risks for executives:** R-02 (note accuracy), R-03 (bias/equity), R-06 (vendor data handling), R-07 (automation bias). These four are the standing items on the Executive Dashboard (Deliverable 8).
- **Risks with overdue conditions:** R-03 (subgroup data for AI-001/AI-002), R-06 (AI-001 audio retention). Both have January 2027 due dates and named owners.

## Register discipline

1. **Every risk has one owner.** Shared ownership means no ownership.
2. **Controls must be verifiable.** "Staff are aware" is not a control. Training records, audit results, and attestations are.
3. **Residual risk is a decision.** If residual risk is Medium or above, the committee records who accepted it and when.
4. **New risks enter here first.** An incident, a vendor change, or a new system creates a register entry before it creates a meeting discussion.
5. **Closed risks stay visible.** When a risk is closed, record why and keep the entry in the archive — reviewers want to see that risks actually get closed, not deleted.

*End of Deliverable 6.*
