# Deliverable 2 — AI Acceptable Use Policy

**Organization:** Northstar State Hospital (fictional — sample data)
**Applies to:** All workforce members, contractors, volunteers, and trainees who use AI tools for hospital work
**Owner:** AI Governance Lead, with Privacy Officer and Chief Information Security Officer
**Effective date:** October 2026 (sample)
**Review cycle:** Annual
**Status:** Sample implementation (fictional data) — not legal advice

## 1. Purpose

This policy tells staff what AI use is allowed, what is prohibited, and what to do when unsure. It exists for one reason: AI tools are powerful, and the fastest way to cause harm is to paste patient information into a tool nobody has reviewed.

## 2. The short version (post this where staff will see it)

- **Use only approved AI tools for hospital work.** The approved list is maintained by the AI Governance Committee.
- **Never enter patient information into an unapproved AI tool.** This includes public chatbots and personal AI accounts, even if you remove the patient's name — notes, dates, and details can still identify a person.
- **Never rely on AI output for clinical decisions without human review.** AI drafts, summarizes, and suggests. Clinicians decide.
- **If you are unsure, stop and ask** the AI Governance Lead or Privacy Officer before proceeding.
- **Report problems immediately:** wrong AI output in a record, suspected data exposure, or a tool behaving unexpectedly.

## 3. Approved uses

Staff may use AI tools **only** as follows:

| Use | Condition |
|-----|-----------|
| Approved, inventoried AI systems (see Deliverable 3) | Use within the approved purpose and user group only |
| Hospital-approved internal AI assistant for general, non-patient work | No patient data, no confidential hospital data unless the tool is explicitly approved for it |
| AI features embedded in the EHR or other approved clinical systems | Within the approved clinical workflow, with required human review |
| Drafting, summarizing, and administrative help with non-patient content | Verify output before use; do not present AI output as your own verified work without checking it |
| Research AI | Only under an approved research protocol and governance review |

## 4. Prohibited uses

The following are prohibited:

1. Entering patient information — including names, medical record numbers, dates of birth, clinical notes, images, audio, or any combination that could identify a patient — into any AI tool that has not been approved for patient data.
2. Using personal AI accounts or public AI tools for hospital work involving patient or confidential data.
3. Using AI to make a clinical decision without the required human review, or to override a clinician's judgment without documentation.
4. Uploading confidential hospital information (contracts, security details, workforce data, financial data) to unapproved tools.
5. Using AI to generate false documentation, falsify a record, or misrepresent authorship.
6. Attempting to bypass AI safety controls, access restrictions, or monitoring ("jailbreaking" a hospital-approved tool).
7. Using AI output that you know or suspect is wrong without correcting it and, for clinical records, following the record-correction process.
8. Sharing AI-generated patient communications without the required clinical review.

**Note on de-identification:** Removing a name is not enough. If a note, image, or dataset could still identify a patient when combined with other information, treat it as patient data and do not enter it into an unapproved tool.

## 5. Responsibilities by role

| Role | Responsibilities |
|------|------------------|
| All staff | Follow this policy; complete required AI training; verify AI output before relying on it; report issues promptly |
| Clinicians | Review AI-generated clinical content before it enters the record or reaches a patient; document clinical decisions as their own |
| Managers | Ensure their teams know the approved tools; escalate unapproved use; do not pressure staff to use unapproved tools to "save time" |
| System owners | Own their system's risks, monitoring, and review; ensure users are trained for that system |
| AI Governance Lead | Maintain the approved-tools list and inventory; run intake; track training completion |
| Privacy Officer | Advise on patient-data questions; lead breach determination if exposure occurs |
| IT / Security | Enforce technical controls (access, logging, approved-tool enforcement where feasible); support incident response |

## 6. Human review requirements

| Risk tier | Human review required |
|-----------|----------------------|
| Low (e.g., internal scheduling optimization) | Spot-check outputs; owner reviews metrics periodically |
| Medium (e.g., coding assistant, patient scheduling chatbot) | Human reviews output before it affects a patient, a bill, or an external communication |
| High (e.g., ambient scribe, CDS, triage) | Qualified human reviews every clinically relevant output before it is relied upon or filed; review is documented in the workflow |

Automation bias is a real risk: when AI output looks confident, people stop checking. Training (see Section 8) explicitly covers this.

## 7. Escalation and reporting

| Situation | Report to | How fast |
|-----------|-----------|----------|
| You entered patient data into an unapproved tool | Privacy Officer + AI Governance Lead | Immediately — do not wait to see if anything happens |
| AI output in a patient record is wrong | Clinical safety + system owner; correct the record per record-correction process | Immediately for a safety-relevant error |
| A tool behaves unexpectedly or produces harmful output | AI Governance Lead + system owner | Same business day |
| You discover staff using an unapproved AI tool | Manager or AI Governance Lead | Promptly; good-faith reports are protected from retaliation |
| You are unsure whether a use is allowed | AI Governance Lead or Privacy Officer | Before proceeding |

Suspected data exposure or a patient-safety event also triggers the AI Incident Response Procedure (Deliverable 7).

## 8. Training

- All workforce members: AI literacy briefing at hire and annually — approved tools, prohibited uses, privacy, and how to report.
- Users of a High-risk system: system-specific training before access is granted, including limitations, bias risks, and the required human-review step.
- Managers: annual briefing on their escalation responsibilities.
- Training completion is tracked and reported on the Executive Dashboard (Deliverable 8).

## 9. Violations

Violations are handled under existing workforce conduct processes, proportionate to the risk and intent — from coaching and retraining for an accidental, promptly reported mistake, up to formal discipline for deliberate or repeated violations, especially any involving patient data. Prompt self-reporting is treated as a mitigating factor.

## 10. Approved tools list (sample)

| Tool / system | Approved for | Tier |
|---------------|--------------|------|
| ScribeWorks AI ambient scribe | Clinical documentation, approved departments only | High — conditional (see Deliverable 4) |
| Hospital-approved internal AI assistant | General non-patient administrative drafting | Low |
| EHR-embedded summarization | Discharge summary drafts, clinician review required | High — conditional |
| CareChat patient portal assistant | General information and scheduling only; no clinical advice | Medium |

Any tool not on this list is **not approved** until it completes governance intake.

*End of Deliverable 2.*
