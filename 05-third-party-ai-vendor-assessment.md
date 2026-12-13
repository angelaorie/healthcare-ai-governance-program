# Deliverable 5 — Third-Party AI Vendor Assessment

**Vendor:** ScribeWorks AI (fictional — sample data)
**Product:** Ambient AI scribe — corresponds to inventory item AI-001
**Organization:** Northstar State Hospital (fictional)
**Assessment date:** October 2026 (sample)
**Assessor:** AI Governance Lead, with Chief Information Security Officer, Privacy Officer, and Legal & Compliance
**Overall score:** 78 / 100 — **Conditional approval** (see Section 7)
**Next re-assessment:** October 2027, or sooner on material change
**Status:** Portfolio demonstration — not legal advice

## 1. Vendor and scope summary

| Item | Detail (sample) |
|------|-----------------|
| Vendor | ScribeWorks AI, fictional vendor providing ambient clinical documentation |
| Product | Ambient scribe: conversation transcription + draft clinical notes |
| Data the vendor receives | Patient visit audio, draft notes, EHR context (patient, encounter, department) |
| Data the vendor must NOT receive | Full patient history, billing data, data from departments not in scope |
| Hospital departments in scope | Primary care, cardiology (pilot) |
| Subcontractors / subprocessors (as disclosed) | Cloud hosting provider (US region); transcription quality-review contractor (bound by contract, no independent use of data) |
| Certifications claimed | SOC 2 Type II (report reviewed, sample); HIPAA-aligned security program (vendor attestation) |

**Assessment rule used throughout:** A vendor claim without evidence is recorded as a gap, not as a pass. Where evidence was not provided, that is stated plainly.

## 2. Data handling — score: 18 / 25

| Question | Vendor response (sample) | Evidence | Finding |
|----------|--------------------------|----------|---------|
| What data is collected, and is it minimum necessary? | Audio + draft notes + encounter context only | Data-flow diagram provided | Pass, with scope enforcement (department allow-list) |
| Is data encrypted in transit and at rest? | Yes — TLS 1.2+ in transit; AES-256 at rest | SOC 2 report summary; configuration attestation | Pass |
| How long is data retained? | Audio 30 days for quality review, then deleted; drafts retained per EHR record rules | Retention policy provided | **Gap:** Hospital target is 7 days for audio. 30 days extends the exposure window. Condition 6 in Deliverable 4. |
| Is hospital data used to train the vendor's general models? | Vendor states no, under contract terms | Contract clause present; written attestation still outstanding | **Gap until attestation received** — Condition 1 in Deliverable 4 |
| Can the hospital retrieve and delete its data on termination? | Yes — export within 30 days; deletion certified within 60 days | Contract clause | Pass |
| Where is data processed/stored? | US region only, per contract | Contract clause | Pass |
| Are subprocessors disclosed, with notice of changes? | Two subprocessors disclosed; 60-day change notice in contract | Subprocessor list provided | Pass |

## 3. Model security and performance — score: 19 / 25

| Question | Vendor response (sample) | Evidence | Finding |
|----------|--------------------------|----------|---------|
| How is the model tested before release? | Internal accuracy testing; clinician pilot feedback | Summary test report provided | Partial — full test methodology not shared |
| Is subgroup performance available (accuracy across accents, age groups, languages)? | Aggregate accuracy provided; subgroup breakdown not yet provided | Aggregate report only | **Gap:** Subgroup data required — Condition 5 in Deliverable 4 |
| How are model updates handled? | Minor updates deployed with release notes; major updates notified in advance | Release-note process described | Pass, with re-assessment trigger for major updates |
| How are misuse and manipulation risks addressed? | Access controls; abuse monitoring; prompt/audio input validation described | Security summary provided | Pass at summary level; detailed testing evidence requested at re-assessment |
| What are the known limitations? | Vendor documents: overlapping speakers, heavy background noise, and strong accents reduce accuracy | Limitations document provided | Pass — limitations are fed into clinician training |
| Incident and vulnerability handling | Annual penetration test; vulnerability remediation SLAs stated | Pen-test summary (not full report) | Partial — full report or attestation requested at re-assessment |

## 4. Contractual obligations — score: 20 / 25

| Requirement | Status (sample) |
|-------------|-----------------|
| Business Associate Agreement (BAA) executed | Required before go-live — in final review at assessment date |
| Breach / security-incident notification | Contract requires notification without unreasonable delay and no later than 48 hours after discovery of a breach; 24 hours for a confirmed security incident affecting hospital data |
| Data-use prohibition | Hospital data may not be sold, shared, or used to train general models |
| Audit rights | Hospital may audit or receive audit evidence annually; vendor must cooperate with hospital investigations |
| Subcontractor flow-down | Subprocessors bound by equivalent protections |
| Change notice | 60 days' notice for material changes to model, data practices, or subprocessors |
| Termination / exit | Data return within 30 days; deletion certification within 60 days; continued protection obligations survive termination |
| Liability and insurance | Per hospital contracting standards — reviewed by Legal (detail not reproduced in this portfolio sample) |

**Gap:** BAA must be fully executed before go-live (Condition 2 in Deliverable 4). Assessment does not substitute for Legal review.

## 5. Oversight and monitoring — score: 21 / 25

| Oversight mechanism | Arrangement (sample) |
|---------------------|----------------------|
| Performance reporting | Vendor provides quarterly accuracy and availability reports |
| Hospital-side monitoring | Clinician edit rates, note-accuracy audits, incident tracking (see Deliverable 4, Section 5) |
| Access review | Vendor workforce access reviewed quarterly; hospital reviews its own user access monthly for pilot departments |
| Logging | Vendor provides access and processing logs on request for investigations; hospital retains EHR audit logs |
| Review meetings | Quarterly vendor review with AI Governance Lead, Security, and Clinical Informatics |
| Suspension right | Hospital may suspend use immediately for a patient-safety or data-exposure risk, without waiting for vendor agreement |

## 6. Score summary

| Domain | Score | Weight in this assessment |
|--------|-------|---------------------------|
| Data handling | 18 / 25 | 25% |
| Model security and performance | 19 / 25 | 25% |
| Contractual obligations | 20 / 25 | 25% |
| Oversight and monitoring | 21 / 25 | 25% |
| **Total** | **78 / 100** | |

**Scoring guide used:** 90–100 approve; 75–89 conditional approval (gaps tracked to closure); 60–74 conditional with restricted use only; below 60 do not approve. Scores are a governance aid, not a substitute for judgment — a single critical gap (e.g., no BAA) blocks go-live regardless of score.

## 7. Decision and conditions

**Decision: Conditional approval for pilot use only** (primary care and cardiology), subject to the conditions in Deliverable 4, Section 8 — in particular:

1. Written attestation: no hospital patient data used to train general models (before go-live).
2. BAA executed; notification SLAs in contract (before go-live).
3. Subgroup accuracy data received and reviewed (within 60 days).
4. Audio retention reduced to 7 days, or written risk acceptance by Privacy Officer + committee (within 90 days).
5. No expansion to additional departments until the pilot review in January 2027.

**Re-assessment triggers:** Model major version change; new subprocessor; change to data retention or training practices; any SEV-1/2 incident; annual anniversary.

*End of Deliverable 5.*
