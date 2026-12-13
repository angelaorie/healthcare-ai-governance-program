# Appendix B — AI Impact Assessment: Ambient AI Scribe

**System:** AI-001 — Ambient AI scribe (ScribeWorks AI, third-party)
**Organization:** Northstar State Hospital (fictional — sample data)
**Assessment date:** October 2026 (sample)
**Assessor:** AI Governance Lead, with Privacy Officer, Clinical Safety, and Patient Experience
**Companion document:** Deliverable 4 (AI Risk Assessment) — read them together. The risk assessment asks "what could go wrong for the hospital"; this impact assessment asks "what does this system do to people."
**Recommendation:** Proceed under the conditional approval in Deliverable 4, subject to the mitigations in §7
**Next review:** January 2027 (with the pilot review), or sooner on material change
**Status:** Sample implementation (fictional data) — not legal advice

## 1. What is being assessed, and why it needs an impact assessment

The ambient scribe records clinician–patient conversations and drafts clinical notes. It is a High-tier system because it touches two things that matter enormously to patients: the privacy of what they say in an exam room, and the accuracy of their medical record. A risk assessment alone would capture the hospital's exposure; an impact assessment is needed because the people most affected — patients — are not the people deciding to deploy it.

## 2. Affected groups

| Group | How they are affected |
|-------|----------------------|
| Patients in pilot departments (primary care, cardiology) | Their conversations are recorded; their records are partly AI-drafted |
| Patients with accents, dialects, or speech patterns the system handles less well | Higher risk of transcription errors in their records |
| Patients with limited English proficiency or low digital literacy | May not fully understand consent to recording, or how to object |
| Patients discussing sensitive topics (mental health, substance use, sexual health, domestic safety) | Greater harm if a recording or note is mishandled or inaccurate |
| Clinicians | Workflow changes; new responsibility to review AI drafts; risk of automation bias |
| Downstream readers of the record (specialists, coders, future clinicians) | Inherit any errors that survive review |

## 3. Intended benefits

| Benefit | Who gains | How it will be checked |
|---------|-----------|------------------------|
| Less documentation burden; more clinician attention during visits | Patients and clinicians | Clinician time and satisfaction survey in pilot; visit-duration data |
| More complete, timely notes | Patients, downstream clinicians | Note-completion timeliness; audit of note completeness |
| Reduced after-hours documentation | Clinicians | Self-reported after-hours charting time |

Benefits are stated here so they can be weighed, not assumed. If the pilot shows no benefit, the case for accepting the impacts weakens — benefits are part of the assessment, not decoration.

## 4. Potential harms and impacts

### Privacy and confidentiality
- **Recording of intimate conversations** creates a new, sensitive data type (audio) that did not exist in the record before. Audio is harder to redact and more identifying than text.
- **Retention risk:** vendor audio retention of 30 days (vs. the hospital's 7-day target) extends the exposure window.
- **Secondary-use risk:** patient conversations used to improve vendor models would be a fundamental breach of the purpose patients consented to.

### Accuracy and patient safety
- **Transcription and drafting errors** (wrong medication, allergy, or plan) can enter the record and propagate to future care.
- **Automation bias:** clinicians under time pressure may sign drafts without reading them, converting a human-review control into a rubber stamp.

### Equity
- **Uneven performance:** if transcription accuracy is lower for some accents or speech patterns, those patients get lower-quality records — a fairness harm, not just a quality issue.
- **Consent equity:** patients who do not understand the recording consent process cannot meaningfully object, so the burden of opting out falls unevenly.

### Autonomy and transparency
- **Consent quality:** a patient who nods along to a consent explanation they did not understand has not really consented.
- **Transparency:** patients should know when a conversation is recorded, what happens to the recording, and that a human clinician remains responsible for the note.

### Access
- **No direct access effect in the pilot:** the scribe does not gate access to care. Noted explicitly so the absence is a finding, not an oversight. If the scribe were ever tied to triage or prioritization, this section would need revisiting.

## 5. Severity and likelihood (judgment-based, sample)

| Impact | Severity if it occurs | Likelihood without mitigations | Assessment |
|--------|----------------------|-------------------------------|------------|
| Sensitive audio exposed | High | Medium | Most serious privacy impact; drives the retention and BAA conditions |
| Wrong clinical content in a signed note | High | Medium | Most serious safety impact; drives the 100% clinician-review requirement |
| Uneven record quality across patient groups | Medium–High | Medium | Equity impact; drives the subgroup-data condition |
| Consent not truly informed | Medium | Medium | Autonomy impact; drives the consent-process requirements in §7 |
| Clinician burnout reduced (benefit) | Positive | Medium–High | Benefit to weigh against the above; verified in pilot, not assumed |

## 6. Alternatives considered

| Alternative | Why it was not chosen as the default |
|-------------|--------------------------------------|
| No scribe; manual documentation continues | Avoids all scribe impacts but keeps the documentation burden the scribe is meant to reduce; retained as the fallback during outages |
| Transcription only, no generative drafting | Lower impact (no drafted clinical content), but loses the drafting benefit; noted as a fallback if vendor conditions cannot be met |
| Scribe with patient opt-in per visit, prominently offered | **Adopted in part:** consent is confirmed per visit and documented; a patient may decline without affecting their care |
| Hospital-wide rollout at once | Rejected: pilot in two departments allows impacts to be observed before wider exposure |

## 7. Mitigations and conditions

| # | Mitigation | Linked risk-assessment condition | Owner |
|---|-----------|----------------------------------|-------|
| 1 | Consent confirmed and documented at each visit; declining has no effect on care; plain-language explanation of recording, retention, and who can access audio | New (impact-specific) | CMIO + Privacy Officer |
| 2 | 100% clinician review and sign-off before any note enters the record; clinician remains responsible for the note | Deliverable 4, §3 | CMIO |
| 3 | Vendor attestation: no hospital patient data used to train general models | Deliverable 4, Condition 1 | Legal & Compliance |
| 4 | BAA executed; breach notification SLA in contract | Deliverable 4, Condition 2 | Legal & Compliance |
| 5 | Subgroup accuracy data received and reviewed before expansion | Deliverable 4, Condition 5 | Clinical Safety |
| 6 | Audio retention reduced to 7 days, or written risk acceptance | Deliverable 4, Condition 6 | Privacy Officer |
| 7 | Consent materials reviewed for readability and translated for the pilot population's main languages | New (impact-specific) | Patient Experience + Privacy Officer |
| 8 | Pilot includes a patient-experience check: a sample of pilot patients asked whether they understood the recording and felt able to decline | New (impact-specific) | Patient Experience |

## 8. Transparency and redress

- **What patients are told:** that the visit may be recorded by an AI scribe, what the recording is used for, how long audio is kept, and that they may decline.
- **What staff are told:** that they remain responsible for signed notes, and how to report a suspected scribe error.
- **Redress:** a patient may request correction of their record through the existing record-amendment process; a scribe error discovered later is corrected and, if it affected care, handled under the clinical-safety process (Deliverable 7).
- **What is not promised:** that AI-drafted notes are error-free. The program promises review, monitoring, and correction — not perfection.

## 9. Overall judgment and sign-off

The scribe's benefits (clinician time, note completeness) are real but modest and unverified until the pilot reports. Its impacts (intimate audio, record accuracy, equity of performance, quality of consent) are significant but manageable under the mitigations above — **provided** the 100% clinician-review rule holds, the vendor conditions close, and the pilot actually measures patient understanding and subgroup performance rather than assuming them.

**If any of these fail, the judgment changes:** if edit rates collapse toward zero (review is not happening), if subgroup data shows a sustained accuracy gap with no fix, or if patients report they did not understand the recording — the pilot should pause and return to the committee before expanding.

| Role | Name (sample) | Judgment | Date |
|------|---------------|----------|------|
| AI Governance Lead | J. Alvarez | Proceed as conditioned | Oct 2026 |
| Privacy Officer | R. Chen | Concur, subject to mitigations 1, 3, 4, 6 | Oct 2026 |
| Clinical Safety | Dr. L. Patel | Concur, subject to mitigations 2, 5 | Oct 2026 |
| Patient Experience | K. Mensah | Concur, subject to mitigations 7, 8 | Oct 2026 |

*End of Appendix B.*
