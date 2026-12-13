# Deliverable 7 — AI Incident Response Procedure

**Organization:** Northstar State Hospital (fictional — sample data)
**Owner:** Chief Information Security Officer, with Privacy Officer and AI Governance Lead
**Applies to:** All AI systems in the inventory (Deliverable 3)
**Effective date:** October 2026 (sample)
**Review cycle:** Annual, and after every SEV-1 or SEV-2 incident
**Status:** Sample implementation (fictional data) — not legal advice

## 1. Purpose

AI incidents are not a separate universe from hospital incidents. A wrong AI-generated note is a patient-safety issue. A patient-data exposure through an AI tool is a privacy incident. This procedure connects AI events to the hospital's existing incident, clinical-safety, and breach-response processes, and adds the AI-specific steps those processes miss: preserving model version and inputs/outputs, assessing whether the AI itself caused the harm, and deciding whether the system stays live.

**This procedure does not replace** the hospital's general incident response plan, clinical event reporting system, or breach determination process. It sits alongside them: if any of those processes applies, it applies too.

## 2. What counts as an AI incident

Any of the following, involving an inventoried AI system or an unapproved AI tool used for hospital work:

1. **Patient-safety event:** AI output that is wrong, missing, or misleading in a way that reaches (or could reach) a patient record, a clinical decision, or a patient communication.
2. **Data exposure:** Patient or confidential data accessed by, sent to, or retained by an unauthorized party or unapproved tool.
3. **Misuse:** Deliberate abuse of an AI tool — for example, attempting to bypass controls, or using AI to falsify documentation.
4. **Security event:** Unauthorized access to an AI system, its data, or its vendor environment; suspected compromise of model, prompts, or integrations.
5. **Serious malfunction:** An AI system produces systematically wrong output, stops working in a way that disrupts care, or behaves in a way nobody can explain and nobody signed off on.
6. **Vendor incident:** A vendor notifies the hospital of a breach, outage, or material change affecting a hospital AI system.

**If in doubt, report it.** A report that turns out to be minor costs minutes. An unreported incident can cost far more.

## 3. Severity tiers

| Tier | Definition (sample) | Examples |
|------|---------------------|----------|
| **SEV-1 — Critical** | Patient harmed or at imminent risk, OR large-scale patient-data exposure | Wrong allergy/medication in a signed note that reached care; bulk audio/data exposure |
| **SEV-2 — Major** | Patient-safety risk contained before harm, OR limited data exposure | Hallucinated note caught before signing but affecting multiple patients; small set of records exposed to an unapproved tool |
| **SEV-3 — Moderate** | Single-patient or single-record issue, contained | One incorrect draft corrected before signing; one staff member pasted de-identified-but-re-identifiable notes into an unapproved tool |
| **SEV-4 — Minor** | No patient impact, no data exposure; process or quality issue | Scribe outage with manual fallback working; inaccurate non-clinical output caught in review |

Severity is set by the incident commander (see Section 5) and may be raised at any point. It is never lowered without documented rationale.

## 4. Response phases and time targets (sample)

| Phase | Actions | Target |
|-------|---------|--------|
| **1. Detect & report** | Anyone who spots an issue reports to the AI Governance Lead + CISO/Privacy (per type). Preserve what you have; do not delete logs, drafts, or messages. | Immediately on discovery |
| **2. Triage & classify** | Incident commander assigned; severity set; clinical-safety and privacy notified if relevant; incident logged with ID, system (inventory ID), and time discovered. | Within 1 hour (SEV-1/2); same business day (SEV-3/4) |
| **3. Contain** | Stop the harm from spreading: suspend the AI system or feature if needed (the committee chair or executive sponsor may order immediate suspension); revoke access; block the unapproved tool; correct or quarantine affected records per clinical process. | Within 4 hours (SEV-1/2); 1 business day (SEV-3/4) |
| **4. Preserve evidence** | Capture: system and model version, date/time, inputs and outputs involved, user and patient/encounter identifiers (handled under privacy rules), logs, vendor communications, and the human reviewer's actions. Do not re-run the AI on the same patient data to "see what happens" outside the investigation. | During containment |
| **5. Investigate** | Determine: what happened, root cause (data, model, integration, workflow, human review failure), scope (how many patients/records), and whether the AI system itself, its configuration, or its use caused it. Vendor cooperation required for third-party systems. | SEV-1/2: preliminary findings in 3 business days; full report in 14 days |
| **6. Clinical-safety & privacy review** | Clinical Safety assesses patient impact and whether disclosure or record correction is needed. Privacy Officer determines whether a breach occurred and what notifications are required, under the hospital's breach process and applicable law. | In parallel with investigation; breach determination per legal timelines |
| **7. Recover** | System returns to service only when: root cause addressed or mitigated, controls verified, and the committee (or incident commander for SEV-3/4) approves return. Return conditions are written down. | Only after approval |
| **8. Learn** | Post-incident review within 14 days: what failed, what worked, risk-register update, policy/process change, training change, vendor action. Lessons are reported to the committee and, for SEV-1/2, to executives. | Within 14 days of closure |

## 5. Roles (RACI — summary)

| Activity | Responsible | Accountable | Consulted | Informed |
|----------|-------------|-------------|-----------|----------|
| Triage & severity | AI Governance Lead | CISO (security) / Privacy Officer (privacy) | System owner | Committee chair |
| Containment / suspension | CISO + system owner | Executive sponsor or committee chair | Clinical Safety | Executives (SEV-1/2) |
| Clinical impact assessment | Clinical Safety | Chief Quality Officer | Treating clinicians | Committee |
| Breach determination & notification | Privacy Officer | Legal & Compliance | CISO | Executives; affected individuals per law |
| Vendor coordination | AI Governance Lead | CISO | Legal | Committee |
| Return to service | System owner | AI Governance Committee | Clinical Safety, Security | All users of the system |
| Post-incident review | AI Governance Lead | Committee chair | All involved | Executives (SEV-1/2) |

## 6. Communication

- **Staff:** Users of the affected system are told what happened (at an appropriate level of detail), what to do now (e.g., "do not use the scribe until further notice; document manually"), and where to report related issues.
- **Patients:** Any patient notification follows the hospital's disclosure and breach-notification processes, led by Clinical Safety, Privacy, and Legal — never by the AI team alone.
- **Vendor:** Formal written notice with incident ID, scope, evidence requested, and response deadline. Vendor responses are filed with the incident record.
- **Executives:** SEV-1/2 incidents are reported to executives within 24 hours of classification, with updates until closure.
- **Regulators:** Only through Legal & Compliance, per applicable requirements.

## 7. Tabletop exercise (sample scenario — run quarterly)

**Scenario:** A clinician discovers that an ambient scribe note, already signed, attributes a penicillin allergy to the wrong patient because two encounters were open at once. The allergy appears in the second patient's record.

**Exercise questions:**
1. Who is notified first, and how is the record corrected?
2. Is this SEV-1 or SEV-2, and who decides?
3. Is the scribe suspended for all users or only the affected department? Who can order that?
4. What evidence must be preserved (model version, audio, draft, sign-off trail)?
5. How many patients are in scope, and how do you find out?
6. Does this trigger a breach analysis, a safety disclosure, both, or neither — and who decides?
7. What changes before the scribe returns to service?

**Record:** Attendance, decisions made, gaps found, and actions with owners and due dates. Gaps feed the risk register (Deliverable 6).

## 8. Post-incident review template

- Incident ID, system (inventory ID), severity, dates (discovered / contained / closed)
- Summary: what happened, in plain language
- Patient impact and data impact (separately — an incident can have one without the other)
- Root cause and contributing factors (data, model, integration, workflow, training, oversight)
- Controls that worked / failed
- Risk-register updates (new or changed risks)
- Actions: what, owner, due date, status
- Return-to-service conditions and approval
- Lessons for the program (policy, training, vendor, monitoring changes)

## 9. Metrics (reported on the dashboard, Deliverable 8)

- Number of AI incidents by severity, per quarter
- Mean time to contain (SEV-1/2)
- Percentage of incidents with a post-incident review completed within 14 days
- Repeat incidents for the same system (a repeat means the fix failed)

*End of Deliverable 7.*
