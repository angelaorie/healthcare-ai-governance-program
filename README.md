# Healthcare AI Governance Program — Portfolio Project (v2, skills-aligned)

**Organization in this project:** Northstar State Hospital (fictional)
**Purpose:** A complete, practical AI governance program for a hospital, built as portfolio proof for an AI Governance & Security career pivot — and built explicitly around the 8 skills in the learning plan.
**Lane:** Governance, risk, compliance, and oversight. This is deliberately **not** an AI engineering project — no models are built or trained here.

> **Important notices**
> - All organizations, vendors, people, systems, dates, and numbers in this project are **fictional sample data** created for demonstration.
> - No real patient data, no real employee data, and no real employer documents are used.
> - This is a portfolio demonstration, not legal advice and not a substitute for legal, privacy, clinical, or compliance review.
> - If you adapt this for a real hospital, every decision must be reviewed by that hospital's legal, privacy, clinical safety, and compliance teams.

## Where the data comes from

You do not need real hospital data — reviewers should not want it. The sample data here is modeled on the kinds of AI systems a hospital actually runs: ambient scribes, radiology triage, sepsis prediction, chatbots, coding assistants, scheduling, and workforce tools. What reviewers judge is your judgment: how you classify risk, what controls you require, what evidence you demand, and how you make decisions. Every number in this program links across deliverables so it reads as one program, not eight disconnected documents.

## How this program covers the 8 skills

This is the difference from v1: every skill in the learning plan is mapped to the exact place it is demonstrated. A reviewer can check each skill in under a minute.

| # | Skill | Demonstrated in | How |
|---|-------|-----------------|-----|
| 1 | NIST AI RMF | Appendix A + all deliverables | Function-level crosswalk (Govern, Map, Measure, Manage) to each deliverable; the program runs in that order |
| 2 | ISO/IEC 42001 | Appendix A + Charter | Clause-level crosswalk (Clauses 4–10, Annex A) to each deliverable; Charter acts as the management-system core |
| 3 | AI system lifecycle | Deliverable 1, §6 | Intake → tier → assess → decide → deploy → monitor → review/retire, with material-change triggers |
| 4 | AI risk assessments | Deliverables 4 and 6 | Full assessment of the ambient scribe + 12-risk register with likelihood, impact, controls, owners, residual risk |
| 5 | AI use case inventories | Deliverable 3 | 10-system inventory with owners, purposes, data types, risk tiers, plus shadow AI findings |
| 6 | Third-party AI risk | Deliverable 5 | Scored vendor assessment (78/100, conditional) covering data handling, model security, contracts, oversight |
| 7 | AI impact assessments | Appendix B | Standalone impact assessment for the ambient scribe: affected groups, benefits, harms, equity, consent, redress, alternatives |
| 8 | Governance controls & evidence | Appendix C + Deliverable 8 | Controls-and-evidence matrix (control, owner, evidence, frequency) + dashboard that reports on it |

## The 8 deliverables

| # | Deliverable | File | What it proves |
|---|-------------|------|----------------|
| 1 | AI Governance Charter | `01-ai-governance-charter.md` | Scope, accountability, committee, decision rights, lifecycle |
| 2 | AI Acceptable Use Policy | `02-ai-acceptable-use-policy.md` | Approved/prohibited uses, responsibilities, escalation |
| 3 | AI System Inventory | `03-ai-system-inventory.md` | 10 sample AI systems, owners, purposes, risk tiers |
| 4 | AI Risk Assessment | `04-ai-risk-assessment-ambient-scribe.md` | Full assessment of one high-risk use case (privacy, security, bias, patient safety) |
| 5 | Third-Party AI Vendor Assessment | `05-third-party-ai-vendor-assessment.md` | Due diligence on a fictional scribe vendor |
| 6 | AI Risk Register | `06-ai-risk-register.md` | 12 risks with likelihood, impact, controls, owners, residual risk |
| 7 | AI Incident Response Procedure | `07-ai-incident-response-procedure.md` | Response to AI failures, exposure, misuse, security incidents |
| 8 | Executive Governance Dashboard | `08-executive-governance-dashboard.md` | KRIs, approval status, control gaps, reporting metrics |

**Supporting appendices (these close the skill gaps):**

| Appendix | File | Purpose |
|----------|------|---------|
| A — Framework Crosswalk | `appendix-a-framework-crosswalk.md` | NIST AI RMF + ISO/IEC 42001 mapping (Skills 1–2) |
| B — AI Impact Assessment | `appendix-b-ai-impact-assessment.md` | Standalone impact assessment (Skill 7) |
| C — Controls & Evidence Matrix | `appendix-c-controls-evidence-matrix.md` | Every control, its owner, its evidence, its review frequency (Skill 8) |

**Portfolio summary (sample):** 10 systems — 4 High, 4 Medium, 2 Low. Approval: 6 approved, 3 conditional, 1 under review. 12 risks in the register, 0 High residual. These totals are carried identically into the dashboard.

## The program, step by step (90 days)

### Phase 0 — Set up (Days 1–7)
1. Adopt the Charter (Deliverable 1) and name the AI Governance Committee. The Charter is the ISO 42001 management-system core: scope, leadership, roles, and review cycle.
2. Publish the Acceptable Use Policy (Deliverable 2) and require acknowledgment from all staff who use AI tools.
3. Announce one intake route: no AI system is used clinically or with patient data until it is inventoried and tiered.

**Done when:** Committee named, charter signed, policy published, intake form live.

### Phase 1 — Inventory and tier (Days 8–21)
4. Run a discovery sweep: ask IT, clinical informatics, revenue cycle, research, and procurement what AI tools are already in use — including "shadow AI" (unapproved tools).
5. Record every system in the Inventory (Deliverable 3) with owner, purpose, data types, and risk tier.
6. Classify risk with the tiering criteria in Deliverable 3: Low / Medium / High, based on patient-safety impact, PHI exposure, and autonomy of the system. This is NIST AI RMF **Map** in practice.

**Done when:** 100% of known systems inventoried; every High system has a named owner.

### Phase 2 — Assess the highest risks first (Days 22–45)
7. Complete a full Risk Assessment (Deliverable 4) for each High system, starting with the ambient AI scribe — the worked example in this project.
8. Complete an Impact Assessment (Appendix B) for each High system: who is affected, what benefits and harms fall on them, equity effects, consent and transparency, and what alternatives were considered. A risk assessment asks "what could go wrong for us"; an impact assessment asks "what does this do to people."
9. For each assessment, record privacy, security, bias/equity, patient-safety, operational, and legal risks, plus required controls and a recommendation: Approve, Approve with conditions, or Do not approve.
10. Log every risk in the Risk Register (Deliverable 6) with likelihood, impact, controls, owner, and residual risk.

**Done when:** Every High system has an assessment and an impact assessment, plus a recorded decision; no High system runs on an undocumented approval.

### Phase 3 — Vendor assurance (Days 30–60, overlapping)
11. For every third-party AI system, complete a Vendor Assessment (Deliverable 5): data handling, model security, contractual obligations (including a Business Associate Agreement where PHI is involved), and ongoing oversight.
12. Score vendors and attach conditions: e.g., "conditional approval until the vendor provides subgroup performance data and shortens audio retention."
13. Re-assess vendors at least annually, and whenever the vendor changes its model, data practices, or subprocessors.

**Done when:** Every external AI vendor has a current assessment; gaps have owners and due dates.

### Phase 4 — Incident readiness (Days 46–60)
14. Adopt the Incident Response Procedure (Deliverable 7) and integrate it with the hospital's existing incident and breach-response processes — AI incidents are not a separate universe.
15. Run a tabletop exercise using the scenario in Deliverable 7 (a scribe error reaches a patient record) and record lessons learned.
16. Confirm logging and evidence requirements: for any AI incident you must be able to retrieve the system version, the inputs/outputs involved, and the human reviewer.

**Done when:** Tabletop completed, procedure tested, gaps assigned.

### Phase 5 — Prove it with controls and evidence (Days 61–75)
17. Populate the Controls & Evidence Matrix (Appendix C): every control from the program, its owner, the evidence that proves it operated, and how often it is checked.
18. Test the matrix: pick 5 controls at random and produce the evidence. If you cannot, the control is aspirational, not operating — fix it or remove it.

**Done when:** Every control in the matrix has evidence attached or a dated plan to produce it.

### Phase 6 — Report and sustain (Days 76–90, then quarterly)
19. Publish the first Executive Governance Dashboard (Deliverable 8): approval status, key risk indicators, control gaps, and decisions needed.
20. Move to a quarterly rhythm: committee monthly, executive dashboard quarterly, full program review annually.
21. Track the metrics that matter: inventory coverage, High systems with current assessments, vendor assessments current, overdue control gaps, training completion, AI incidents, and time to contain.

**Done when:** The executive team can answer, from one page, "What AI are we running, what are the top risks, and what decisions do you need from us?"

## Roles (summary — full RACI in the Charter)

| Role | Owns |
|------|------|
| Executive sponsor (e.g., Chief Medical Information Officer) | Program accountability, executive decisions |
| AI Governance Lead | Day-to-day program, inventory, assessments, dashboard |
| Privacy Officer | PHI, patient privacy, breach determination |
| Chief Information Security Officer | Security controls, vendor security review, incident response |
| Clinical safety / quality | Patient-safety review of clinical AI |
| Legal & compliance | Contracts, regulatory obligations, policy approval |
| Procurement | No AI purchase without governance intake |
| System owners (clinical/operational) | Their system's risks, monitoring, and review |

## How to present this in your portfolio

- **GitHub:** Push this folder as a repository (steps below). The README is the landing page; each deliverable and appendix is a document a reviewer can open. The skill-coverage table at the top is the first thing a hiring reviewer sees.
- **Notion:** Create one case-study page — problem, approach, the 8 deliverables (linked to GitHub), hardest decisions, and what you would do next. Notion is the story; GitHub is the proof.
- **Resume/LinkedIn:** "Built a healthcare AI governance program (8 deliverables + framework crosswalk, impact assessment, and controls-evidence matrix): charter, policy, 10-system inventory, risk assessment, vendor assessment, risk register, incident response, executive dashboard — NIST AI RMF / ISO 42001 aligned, HIPAA-aware."

## Publish to GitHub

```bash
cd healthcare-ai-governance-program-v2
git init
git add .
git commit -m "Healthcare AI governance program: 8 deliverables + skill appendices (fictional sample data)"
git branch -M main
git remote add origin https://github.com/<your-username>/healthcare-ai-governance-program.git
git push -u origin main
```

Then add a short repo description on GitHub, for example: "Fictional healthcare AI governance program: charter, policy, inventory, risk assessment, vendor assessment, risk register, incident response, executive dashboard — plus NIST AI RMF / ISO 42001 crosswalk, AI impact assessment, and controls-evidence matrix."

## File index

- `01-ai-governance-charter.md`
- `02-ai-acceptable-use-policy.md`
- `03-ai-system-inventory.md`
- `04-ai-risk-assessment-ambient-scribe.md`
- `05-third-party-ai-vendor-assessment.md`
- `06-ai-risk-register.md`
- `07-ai-incident-response-procedure.md`
- `08-executive-governance-dashboard.md`
- `appendix-a-framework-crosswalk.md`
- `appendix-b-ai-impact-assessment.md`
- `appendix-c-controls-evidence-matrix.md`
