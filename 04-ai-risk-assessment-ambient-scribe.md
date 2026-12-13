# Deliverable 4 — AI Risk Assessment: Ambient AI Scribe

**System:** AI-001 — Ambient AI scribe (ScribeWorks AI, third-party)
**Organization:** Northstar State Hospital (fictional — sample data)
**Assessment date:** October 2026 (sample)
**Assessor:** AI Governance Lead, with Privacy Officer, Chief Information Security Officer, Clinical Safety, and Legal & Compliance
**Risk tier:** High
**Recommendation:** **Conditional approval** — see Section 8 for conditions
**Next review:** January 2027, or sooner on material change or serious incident
**Status:** Sample implementation (fictional data) — not legal advice
**Companion documents:** Appendix B (AI Impact Assessment — the people/equity side of this same system); Appendix A (Framework Crosswalk — NIST AI RMF / ISO 42001 mapping); Appendix C (Controls & Evidence Matrix).

## 1. System description

The ambient AI scribe listens to clinician–patient conversations (with patient consent per hospital process), transcribes them, and drafts a clinical note in the EHR. The clinician reviews, edits, and signs the note. The note does not enter the record until the clinician signs it.

**Approved use:** Drafting visit notes in approved outpatient departments only (primary care and cardiology in this sample). Not approved for emergency, psychiatry, or pediatrics until separately assessed.

**Out-of-scope uses (not approved):** Recording without consent; use in departments not listed above; using the scribe's output for billing coding without coder review; using conversation audio for any purpose other than note generation and the vendor's contracted quality checks.

## 2. Data flow (sample)

1. Clinician starts the scribe in the exam room; patient consent is confirmed and documented.
2. Audio is encrypted in transit to the vendor's environment.
3. Vendor transcribes and drafts the note; the draft returns to the EHR.
4. Clinician reviews, edits, and signs. The signed note becomes the record.
5. Audio is retained by the vendor for 30 days for quality review, then deleted (see vendor gap in Deliverable 5 — the hospital's target is 7 days).
6. No hospital patient data is used to train the vendor's general models under the contracted terms (to be verified in writing — see conditions).

## 3. Stakeholders and human oversight

- **Accountable owner:** Chief Medical Information Officer.
- **Human reviewer:** The treating clinician, for every note, before signing. This is the single most important control in this assessment.
- **Affected people:** Patients (whose conversations are recorded), clinicians (whose documentation workflow changes), coders and downstream readers of the note.
- **Oversight:** Clinical safety reviews a sample of signed notes monthly for the first quarter; the committee reviews accuracy and incident data quarterly.

## 4. Risk analysis

Likelihood and impact are rated Low / Medium / High **before** controls (inherent) and **after** planned controls (residual). Ratings are judgment-based sample assessments, not measured statistics.

### 4.1 Privacy risks

| Risk | Inherent | Controls | Residual |
|------|----------|----------|----------|
| Patient audio or notes exposed through vendor breach or misconfiguration | High likelihood? No — Medium likelihood, High impact | BAA; encryption in transit/at rest; vendor access controls; audit logging; breach notification SLA (see Deliverable 5) | Medium |
| Audio retained longer than necessary, increasing exposure window | Medium / High | Contracted retention limit; deletion attestation; move to 7-day retention as a condition | Medium |
| Staff use the scribe outside approved departments or without consent | Medium / High | Consent workflow; department allow-list; training; audit of usage by department | Low–Medium |
| Patient data used to train vendor models without authorization | Medium / High | Contractual prohibition; written vendor attestation required before go-live | Low |

### 4.2 Security risks

| Risk | Inherent | Controls | Residual |
|------|----------|----------|----------|
| Unauthorized access to audio/notes in the vendor environment | Medium / High | Vendor SOC 2 Type II; least-privilege access; MFA; logging reviewed quarterly | Medium |
| Prompt or audio manipulation causing incorrect transcription (e.g., background audio, overlapping speakers) | Medium / Medium | Clinician review before signing; accuracy sampling; incident reporting route | Low–Medium |
| Integration weakness between vendor and EHR (wrong patient, wrong encounter) | Medium / High | Patient/encounter matching checks; clinician verification step; go-live testing evidence | Low–Medium |
| Loss of availability (scribe outage during clinic) | Medium / Low | Fallback to manual documentation; downtime procedure communicated | Low |

### 4.3 Bias and equity risks

| Risk | Inherent | Controls | Residual |
|------|----------|----------|----------|
| Lower transcription accuracy for some accents, dialects, or speech patterns, producing uneven note quality | Medium / Medium | Require vendor subgroup accuracy data (condition); monitor correction rates by clinic population; clinician review | Medium |
| Clinicians with heavier documentation burden adopt the tool unevenly, creating inconsistent records | Low / Medium | Department-level adoption and correction-rate monitoring; targeted retraining | Low |

### 4.4 Patient-safety risks

| Risk | Inherent | Controls | Residual |
|------|----------|----------|----------|
| Hallucinated or omitted clinical content (wrong medication, allergy, or plan) enters the record | Medium / High | Clinician review and sign-off for every note; high-risk content checklist (medications, allergies, plan) in training; monthly note audits in quarter 1 | Medium |
| Automation bias: clinicians sign notes without reading them under time pressure | High / High | Training on automation bias; audit of edit rates and time-to-sign; feedback to departments with low edit rates | Medium |
| Delayed or missing documentation if the scribe fails silently | Low / Medium | Failure alerts; daily reconciliation of visits vs. signed notes; downtime procedure | Low |

### 4.5 Operational and legal risks

| Risk | Inherent | Controls | Residual |
|------|----------|----------|----------|
| Vendor changes its model, data practices, or subprocessors without notice | Medium / Medium | Contractual change-notice requirement (60 days); annual re-assessment; subprocessor list review | Low–Medium |
| Regulatory or contractual noncompliance (state AI and privacy rules, HIPAA) | Medium / High | Legal & Compliance review; BAA; state-law review recorded; conditions tracked to closure | Medium |
| Clinician dissatisfaction or workflow disruption | Medium / Low | Phased rollout; super-users; feedback loop; go/no-go review after pilot | Low |

## 5. What "good" looks like — monitoring plan

| Metric | Target (sample) | Frequency |
|--------|-----------------|-----------|
| Notes reviewed and signed by the treating clinician | 100% | Continuous (workflow-enforced) |
| Clinician edit rate (notes edited before signing) | Monitored, not gamed — a 0% edit rate triggers review | Monthly |
| Accuracy audit: sampled notes with a clinically significant error | < 2% | Monthly in Q1, then quarterly |
| Correction-rate differences across clinic populations | Investigated if a sustained gap appears | Quarterly |
| Audio retention compliance (deletion attestation) | 100% on schedule | Quarterly |
| Scribe-related incidents | Zero SEV-1/2; all incidents reviewed | Monthly |

## 6. Alternatives considered

- **Do nothing / manual documentation:** Avoids scribe risk but keeps the documentation burden the scribe is meant to reduce. Rejected as the default, but retained as the fallback during outages.
- **Internal transcription only (no generative drafting):** Lower risk, but loses the drafting benefit. Noted as a fallback if the vendor cannot meet the conditions.
- **Broader rollout (all departments at once):** Rejected. Phased rollout in two departments allows monitoring before wider use.

## 7. Overall judgment

The scribe offers real benefit (reduced documentation burden, potentially more complete notes) but carries High inherent risk because it handles patient conversations and drafts clinical records. The risk is manageable **only** with enforced clinician review, a tight vendor contract, phased rollout, and active monitoring. It is not approvable as an unsupervised or hospital-wide tool on the current evidence.

## 8. Recommendation: conditional approval

**Approved:** Pilot in primary care and cardiology, with the following conditions. Each condition has an owner and due date; the pilot does not expand until conditions 1–4 are closed.

| # | Condition | Owner | Due |
|---|-----------|-------|-----|
| 1 | Written vendor attestation: no hospital patient data used to train general models | Legal & Compliance | Before go-live |
| 2 | BAA executed; breach/incident notification SLA in contract (see Deliverable 5) | Legal & Compliance | Before go-live |
| 3 | Clinician training completed for pilot departments, including automation-bias and high-risk content checklist | AI Governance Lead + CMIO | Before go-live |
| 4 | Go-live checklist signed: patient/encounter matching tested, consent workflow verified, downtime procedure communicated | Clinical Informatics | Before go-live |
| 5 | Vendor subgroup accuracy data received and reviewed by Clinical Safety | Clinical Safety | Within 60 days |
| 6 | Audio retention reduced from 30 days to 7 days, or a written risk acceptance by Privacy Officer + committee | Privacy Officer | Within 90 days |
| 7 | Monthly note-accuracy audit in Q1; results reported to committee | Clinical Safety | Monthly |
| 8 | Full review of pilot data before any expansion to additional departments | AI Governance Committee | January 2027 |

**Sign-off (sample):**

| Role | Name (sample) | Decision | Date |
|------|---------------|----------|------|
| AI Governance Lead | J. Alvarez | Recommend conditional approval | Oct 2026 |
| Privacy Officer | R. Chen | Concur, subject to conditions 1, 2, 6 | Oct 2026 |
| Chief Information Security Officer | M. Okafor | Concur, subject to conditions 1, 2, 4 | Oct 2026 |
| Clinical Safety | Dr. L. Patel | Concur, subject to conditions 3, 5, 7 | Oct 2026 |
| Executive sponsor (CMIO) | Dr. S. Nguyen | Approve pilot as conditioned | Oct 2026 |

*End of Deliverable 4.*
