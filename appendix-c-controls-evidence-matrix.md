# Appendix C — Controls & Evidence Matrix

**Organization:** Northstar State Hospital (fictional — sample data)
**Owner:** AI Governance Lead
**As of:** October 2026 (sample)
**Review cycle:** Monthly check by the AI Governance Lead; full review quarterly with the dashboard
**Purpose:** Turn "we have governance" into something auditable. Every control in this program appears here with one owner, the evidence that proves it operated, and how often that evidence is checked. A control without evidence is an aspiration, not a control.
**Status:** Sample implementation (fictional data) — not legal advice

## How to use this matrix

- **Control:** What must happen.
- **Framework ref:** Where the control comes from — NIST AI RMF function and/or ISO/IEC 42001 clause area (see Appendix A).
- **Owner:** One role. Shared ownership is listed only where two roles genuinely split the work, and the split is stated.
- **Evidence:** The artifact that proves the control operated. "Staff are aware" is never evidence.
- **Frequency:** How often the evidence is produced or checked.
- **Status (sample):** Operating / In progress / Gap — as of October 2026.

## The matrix

| ID | Control | Framework ref | Owner | Evidence | Frequency | Status |
|----|---------|---------------|-------|----------|-----------|--------|
| C-01 | Charter approved and reviewed on cycle | GOVERN; ISO 42001 Cl. 5 | Executive sponsor (CMIO) | Signed charter; review record | Annual | Operating |
| C-02 | Acceptable Use Policy published; staff acknowledgment required | GOVERN; ISO 42001 Cl. 5/7 | AI Governance Lead | Published policy; acknowledgment records | Annual + at hire | Operating |
| C-03 | Single intake route: no AI use with patient data before inventory + tiering | MAP; ISO 42001 Cl. 8 | AI Governance Lead | Intake records; inventory entries | Continuous | Operating |
| C-04 | Inventory complete: all known AI systems recorded with owner, purpose, data, tier | MAP; ISO 42001 Cl. 8 | AI Governance Lead | Inventory (Del. 3); quarterly completeness check | Monthly update; quarterly check | Operating |
| C-05 | Shadow AI discovered and dispositioned (approved, restricted, or prohibited) | MAP | AI Governance Lead + Privacy Officer | Discovery sweep notes; disposition records | Quarterly | Operating |
| C-06 | Risk tier assigned by documented criteria; High tier requires committee + sponsor sign-off | MAP; ISO 42001 Cl. 6 | AI Governance Committee | Tier rationale in inventory; decision records | Per intake | Operating |
| C-07 | Full risk assessment completed for every High system before approval | MAP/MEASURE; ISO 42001 Cl. 6 | AI Governance Lead | Risk assessment (Del. 4) per High system | Per system; on material change | Operating (4 of 4 High) |
| C-08 | Impact assessment completed for every High system before approval | MAP; ISO 42001 Annex A (impacts) | AI Governance Lead + Patient Experience | Impact assessment (App. B) per High system | Per system; on material change | In progress (1 of 4 High — scribe done; others queued) |
| C-09 | Vendor assessment completed and scored for every third-party AI system | MANAGE; ISO 42001 Annex A (third-party) | AI Governance Lead + CISO | Vendor assessment (Del. 5) per vendor | Annual; on material change | In progress (6 of 7 vendors current) |
| C-10 | BAA executed before any vendor processes PHI | GOVERN; HIPAA | Legal & Compliance | Executed BAA on file | Before go-live | Operating (pilot vendors); Gap: AI-002 vendor BAA pending (system not live) |
| C-11 | Human review enforced for High systems (clinician review before reliance) | MEASURE; ISO 42001 Annex A (use) | System owners + Clinical Safety | Workflow enforcement; edit-rate reports; note audits | Monthly (pilot); quarterly (steady state) | Operating |
| C-12 | Role-based AI training completed before access to High systems | GOVERN; ISO 42001 Cl. 7 | AI Governance Lead + managers | Training completion records | Before access; annual refresher | In progress (87% vs. 95% target) |
| C-13 | Vendor change control: model, data-practice, or subprocessor changes trigger re-assessment | MANAGE; ISO 42001 Cl. 8 | AI Governance Lead | Change notices; re-assessment records | On change | Operating |
| C-14 | Logging and evidence retention sufficient to reconstruct any AI incident (version, inputs/outputs, reviewer) | MANAGE; ISO 42001 Cl. 7/8 | CISO + system owners | Log samples; incident evidence files | Per incident; quarterly sample | Operating |
| C-15 | AI incident response procedure adopted, tested by tabletop, integrated with breach process | MANAGE | CISO + Privacy Officer | Procedure (Del. 7); tabletop record | Annual procedure review; quarterly tabletop | In progress (tabletop scheduled Dec 2026) |
| C-16 | Risk register maintained: every risk has likelihood, impact, controls, owner, residual rating | MANAGE; ISO 42001 Cl. 6 | AI Governance Lead | Risk register (Del. 6) | Monthly | Operating |
| C-17 | Residual risk accepted explicitly: Medium+ residual risks recorded with accepting body and date | MANAGE; GOVERN | AI Governance Committee | Committee minutes; register status | Per decision | Operating |
| C-18 | Monitoring metrics collected for High systems (accuracy, drift/bias, incidents) | MEASURE; ISO 42001 Cl. 9 | System owners + Clinical Safety | Monitoring reports; dashboard inputs | Monthly (pilot); quarterly | Operating |
| C-19 | Executive dashboard published with KRIs, gaps, and decisions needed | GOVERN; ISO 42001 Cl. 9 | AI Governance Lead | Dashboard (Del. 8) | Quarterly | Operating |
| C-20 | Annual program review: charter, policy, inventory, register, vendor currency, training | GOVERN; ISO 42001 Cl. 9/10 | AI Governance Committee | Annual review record; improvement actions | Annual | Operating (next due Oct 2027) |

## Summary (sample, October 2026)

- **Total controls:** 20 — 15 Operating, 4 In progress, 1 Gap contained (AI-002 BAA pending, system not live).
- **Rule that keeps this honest:** a control marked Operating must have evidence you could hand a reviewer today. The quarterly test in the README (pick 5 controls at random, produce the evidence) is how this matrix is audited.
- **What "In progress" means here:** the control exists and partially operates, with a named owner and due date — it is not a euphemism for "not started." C-08 is the clearest example: the scribe impact assessment is done; the other three High systems are queued, which is itself a tracked gap.

*End of Appendix C.*
