# Deliverable 3 — AI System Inventory

**Organization:** Northstar State Hospital (fictional — sample data)
**Owner:** AI Governance Lead
**As of:** October 2026 (sample)
**Review cycle:** Monthly update; full completeness review quarterly
**Status:** Portfolio demonstration — not legal advice

## 1. How to read this inventory

Every AI system the hospital uses — or is considering — gets one row. If it is not in this inventory, it is not approved for use with patient data or in patient care. "Shadow AI" (tools staff found on their own) is recorded here too, in a separate section, so it can be governed rather than ignored.

**Risk tier definitions:**

| Tier | Meaning | Approval needed |
|------|---------|-----------------|
| **High** | Could directly affect patient safety, a diagnosis/treatment decision, or a clinical record; OR processes identifiable patient data with a generative or predictive model | Committee + executive sponsor sign-off |
| **Medium** | Affects patients, billing, or operations, but a human review step stands between the output and any patient or financial consequence | Committee |
| **Low** | Internal or administrative use with no direct patient-care effect and no identifiable patient data | AI Governance Lead |

Tier is set by the **highest** applicable factor: a system that is low-impact operationally but processes patient audio is High, not Low.

## 2. Active inventory (sample data)

| ID | System | Vendor / source | Owner | Purpose | Data used | Patient-data? | Risk tier | Approval status | Next review |
|----|--------|-----------------|-------|---------|-----------|---------------|-----------|-----------------|-------------|
| AI-001 | Ambient AI scribe | ScribeWorks AI (third-party) | Chief Medical Information Officer | Transcribe clinician–patient conversations and draft clinical notes | Patient visit audio, clinical notes, EHR context | Yes — audio + notes | **High** | Conditional approval | Jan 2027 |
| AI-002 | Radiology triage — chest X-ray prioritization | RadInsight (third-party) | Radiology Chair | Prioritize imaging worklists by likelihood of urgent findings | Medical images, order details | Yes — images | **High** | Under review | Dec 2026 |
| AI-003 | Sepsis prediction (clinical decision support) | EHR vendor (embedded) | Chief Quality Officer | Alert care teams to patients at risk of sepsis | Vitals, labs, medications, demographics | Yes — clinical data | **High** | Approved with monitoring | Jan 2027 |
| AI-004 | Patient portal chatbot | CareChat (third-party) | Patient Experience Director | Answer general questions; help with scheduling and portal navigation | Patient questions, appointment data | Yes — limited (no clinical advice) | Medium | Approved | Apr 2027 |
| AI-005 | Clinical note summarization — discharge summaries | EHR vendor (embedded) | Chief Medical Information Officer | Draft discharge summaries from visit notes for clinician review | Clinical notes, medication lists | Yes — notes | **High** | Conditional approval | Jan 2027 |
| AI-006 | Revenue cycle coding assistant | CodeRight (third-party) | Revenue Cycle Director | Suggest procedure/diagnosis codes from documentation for coder review | Clinical documentation, codes | Yes — documentation | Medium | Approved | Apr 2027 |
| AI-007 | No-show prediction & scheduling optimization | Internal analytics | Operations Director | Predict no-show risk and optimize appointment scheduling | Appointment history, demographics | Limited — scheduling data | Medium | Approved | Apr 2027 |
| AI-008 | Medical imaging segmentation (research only) | Research partner | Research Director | Segment images for research studies; not used for diagnosis | De-identified research images | No — de-identified research data only | Low | Approved (research only) | Jul 2027 |
| AI-009 | De-identification tool for research datasets | Internal | Privacy Officer | Remove identifiers from datasets before research use | Clinical datasets (pre-de-identification) | Yes — before processing | Medium | Conditional approval | Jan 2027 |
| AI-010 | Staff scheduling / workforce optimization | ShiftSmart (third-party) | Human Resources Director | Forecast staffing needs and optimize shift schedules | Staff schedules, credentials, availability | No patient data | Low | Approved | Jul 2027 |

**Portfolio summary (sample):** 10 systems — 4 High, 4 Medium, 2 Low. Approval: 6 approved, 3 conditional, 1 under review. These totals are carried into the Executive Dashboard (Deliverable 8).

## 3. What each column means (data dictionary)

- **System:** The product or internal tool, named as staff know it.
- **Vendor / source:** Who provides it. "Embedded" means an AI feature inside an existing system (e.g., the EHR) — it still needs its own row.
- **Owner:** One named role accountable for the system's risks and monitoring.
- **Purpose:** The approved use only. Any new purpose is a new intake.
- **Data used:** The actual data types, not "patient data" in general. Specificity is what makes privacy review possible.
- **Risk tier:** Per the criteria in Section 1.
- **Approval status:** Approved / Conditional approval / Under review / Not approved / Suspended.
- **Next review:** High systems at least annually; sooner on material change or incident.

## 4. Shadow AI discovered (sample)

These were found during the discovery sweep. Recording them is a success, not a failure — an inventory that only lists approved tools is hiding risk.

| Found tool | Reported use | Action taken |
|------------|--------------|--------------|
| Public chatbot (personal accounts) | Drafting patient letters | Prohibited for patient data per Deliverable 2; staff retrained; approved internal assistant offered as alternative |
| Public image-generation tool | Patient education handouts | Reviewed; approved for non-patient, non-clinical illustration only, with attribution and clinical review |
| Personal transcription app | Recording clinic visits | Prohibited; replaced by approved scribe pathway (AI-001) |

**Lesson for the portfolio:** Governance is not just approving good tools — it is finding the tools people already use and giving them a safe alternative. A ban with no alternative fails.

## 5. Intake — how a new system gets added

1. Requester submits: purpose, user group, data types, vendor, and intended patient-care effect.
2. AI Governance Lead records it here with status "Under review" and assigns a provisional tier.
3. Risk assessment (Deliverable 4) and, if third-party, vendor assessment (Deliverable 5) are completed.
4. Committee decides; status and next review date are updated here.
5. No go-live before approval is recorded in this inventory.

## 6. Completeness checks (quarterly)

- Ask each department head: "What AI tools is your team using that are not in this inventory?"
- Reconcile with procurement records: any AI purchase or subscription not in the inventory is flagged.
- Reconcile with IT: any AI-connected application or data feed not in the inventory is flagged.
- Report coverage on the dashboard: inventoried systems vs. systems discovered through checks.

*End of Deliverable 3.*
