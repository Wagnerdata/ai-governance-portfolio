# Stage-2 audit plan — employer's AI management system for the use of TalentFlow

Last updated: 2026-12-26

**Training exercise on a fictitious organisation. Not an independent audit: the author also wrote the audited AI management system (folder 03). No certification is claimed.**

**Status:** draft v0.1 · **Owner:** Wagner Campos
**Nature of this document:** technical interpretation, not legal advice. No ISO/IEC 42001 or audit-guidance text is quoted. This plan is neutral: it contains no findings.

Part of the [audit programme](audit-programme.md). All AI Act references are to the consolidated version of 27/07/2026 (`AIA-CONS`), with the status given in [`hr-screening-agent.md`](../03-hr-screening-agent/hr-screening-agent.md) §7. Risk IDs, controls and owners are from [`risk-register-soa.md`](../03-hr-screening-agent/risk-register-soa.md). **All times, sizes and dates are illustrative.**

---

## 1. Objectives, scope, period and criteria

- **Objectives:** the programme's objectives 1–4 ([`audit-programme.md`](audit-programme.md) §1), with the stage-2 focus on **implementation and effectiveness**: are the folder-03 processes applied, and does human oversight work in practice.
- **Scope:** as in the programme §2: the six folder-03 documents and the processes they describe. Provider development is out of scope and is reviewed only through supplier evidence (A.10.3).
- **Period of records audited:** from go-live **G** to **G + 3 months**. The audit takes place shortly after G + 3 months.
- **Criteria:** as in the programme §3. Findings against a criterion that is still ⚠️ TO VERIFY are graded as observations until the author has verified it (B19; §6 below).

## 2. Team and auditee contacts

| Role | Who | Task in this audit |
|---|---|---|
| Lead auditor | The author (role-play) | Leads the audit; runs interviews; grades and reports findings |
| Technical expert, AI and data | Fictitious | Re-performance of the chain verification and the metrics; review of bias results and sampling; supports the lead auditor, does not issue findings alone |

**Auditee contacts** (roles from the risk register owners, not names):

| Role | Main topics |
|---|---|
| AI governance lead (main contact) | AIMS, B.3 acceptance, deployment approvals, metrics, incidents, suspension |
| Head of Talent Acquisition | Recruitment process, oversight, monthly sample, candidate information |
| Recruiters (sample) | How a shortlist is reviewed and decided |
| Second reviewer | Monthly sample |
| DPO | DPIA, Art. 36 decision, erasure |
| Labour relations manager | Works-council and staff information |
| Procurement / vendor manager | TalentFlow contract, supplier evidence check, conditions C1–C5 |
| ATS system owner | Input data, connector, field removal, pseudonym key |
| Legal | Provider-role questions (R12), if needed |
| Top management | Approval of the policy and of the R02 go-live under B.3 (at the closing meeting) |

Interviews with recruiters concern the **process**, not individual performance ([`ai-policy.md`](../03-hr-screening-agent/ai-policy.md) P-05).

## 3. Agenda (illustrative, two days)

**Day 1**

| Time | Session | Auditor | Auditee |
|---|---|---|---|
| 09:00 | Opening meeting: objectives, scope, criteria, agenda, grading, confidentiality | Lead auditor, technical expert | AI governance lead, Head of Talent Acquisition, DPO |
| 09:45 | Document review: scope, SoA, risk register and B.3 approvals, policy and its approval, DPIA and Art. 36 decision | Lead auditor | AI governance lead |
| 11:00 | Re-performance 1: verify the event chain with the kernel's verification (`/verify` or `verify_chain.py`), client receipts and signed head checkpoints | Technical expert | AI governance lead |
| 11:00 | Interview: Head of Talent Acquisition (process, training, escalations) | Lead auditor | Head of Talent Acquisition |
| 12:30 | Lunch | | |
| 13:30 | Interviews: sample of recruiters, one at a time | Lead auditor | Recruiters |
| 15:00 | **Observation:** a recruiter reviews a live shortlist, from proposal to decision and its sealed events | Lead auditor, technical expert | A recruiter |
| 16:00 | Interview: second reviewer (monthly sample) | Lead auditor | Second reviewer |
| 16:45 | Auditor team meeting: day-1 results, open questions | Lead auditor, technical expert | — |

**Day 2**

| Time | Session | Auditor | Auditee |
|---|---|---|---|
| 09:00 | Re-performance 2: **recompute the oversight metrics** from the export, with the employer's versioned calculation and independently from the definitions; compare with the monthly reports | Technical expert | AI governance lead |
| 09:00 | Interview: DPO (DPIA, Art. 36, erasure, retention) | Lead auditor | DPO |
| 10:00 | Interview: labour relations manager (works-council and staff notices) | Lead auditor | Labour relations manager |
| 10:45 | Supplier evidence follow-up: deliveries for the deployed version; datasheet conditions C1–C5 | Lead auditor, technical expert | Procurement / vendor manager |
| 11:45 | Interview: ATS system owner (input checks, field removal, connector, pseudonym key) | Lead auditor | ATS system owner |
| 12:30 | Lunch | | |
| 13:30 | Interview: AI governance lead (deployments, incidents and halts, exceptions, metrics, R02 re-rating) | Lead auditor | AI governance lead |
| 14:30 | Sample testing: remaining samples (§4) | Lead auditor, technical expert | As needed |
| 15:30 | Auditor team meeting: grading of findings | Lead auditor, technical expert | — |
| 16:30 | Closing meeting: findings and grades, next steps | Lead auditor, technical expert | AI governance lead, Head of Talent Acquisition, DPO, top management |

## 4. Sampling

Risk-based: larger samples where the residual risk is higher. R02 (rubber-stamp oversight) is the only high residual risk, so oversight events get the largest and most targeted samples. Pseudonymous references only; no figure is drawn per recruiter (P-05).

| Population (G to G + 3 months) | Method | Size (illustrative) | Why |
|---|---|---|---|
| Decision events: `agent_decision` that proposed a shortlist | Stratified: by month and by vacancy type, including the types the model handles poorly ([`datasheet.md`](../03-hr-screening-agent/datasheet.md) 1.4) | 60 (20 per month) | R02, R10, R01: each sampled decision is traced to its oversight event and to the candidate status messages |
| Oversight events linked to the sampled decisions | All linked | ≈ 60 | R02, R10: every sampled decision must have a recruiter decision |
| Fast decisions: oversight events below the minimum review time *T*min | Judgemental: from the fastest decile | 30 | **R02 high:** targets the events most likely to be rubber-stamps |
| Overrides and rejections (`human_oversight_override/v1`; `human_oversight_approval/v1` with "rejected") | Random | 25, or all if fewer | R10, R02: reason code present (procedure step 4) |
| Decisions without a human decision (open `trace_id`s) | All | All | R10: no rejection and no status message without a recruiter decision |
| Monthly second-reviewer samples | All | 3 months | R02: compensating control |
| Candidate notices: notice versions and chat disclosure | All versions | All | R04 |
| Candidate notices: "notice shown" per application | Random | 30 | R04 |
| Works-council and staff notices | All | All | R05 |
| Incidents, halts, halt tests and escalations | All | All | R13, ORG.3 |
| Supplier deliveries for the deployed version | All | All | R01, R06, R11: supplier evidence check and C1–C5 |
| Deployment approvals (go-live, new versions or features) | All | All | R03, R06, R12 |
| Policy exceptions | All | All | Exceptions must be documented, time-limited and sealed |
| Training records of recruiters assigned to oversight | All | All | R02, A.4.6 |
| Input-data checks before vacancies went live | Random | 15 vacancies | R07 |

If a sample shows a deviation, the auditor may extend it (for example, double the fast-decision sample) before grading.

## 5. Evidence request list

Sent to the AI governance lead **two weeks before the audit**. Each item is sealed in AuraComply on receipt (§7).

| ID | Evidence requested | Criterion | Risk |
|---|---|---|---|
| E-01 | Export of the tenant's sealed events G to G + 3 months, with the output of the chain verification | A.6.2.8; Art. 26(6) (`AIA-CONS`) | R08, R02 |
| E-02 | Client receipts and signed head checkpoints for the period | A.6.2.8; clause 7.5 ⚠️ TO VERIFY | R08 |
| E-03 | Monthly oversight-metric reports, the calculation (script or spreadsheet) with its version and sealed hash | A.9.3; human oversight procedure §3 | R02 |
| E-04 | Monthly second-reviewer samples: sample lists (`trace_id`s) and results | A.9.2; B.3; P-10 | R02 |
| E-05 | ATS list of vacancies and shortlists in the period (pseudonymous), for a completeness check against E-01 | A.6.2.8 | R10 |
| E-06 | Reason-code list and the justifications for the sampled overrides and rejections | A.9.2; procedure step 4 | R10, R02 |
| E-07 | Oversight assignments and training records of recruiters | A.3.2, A.4.6; Art. 26(2) (`AIA-CONS`); Art. 4(1) (`AIA-CONS`) | R02 |
| E-08 | Works-council and staff notices, with dates and sealed hashes | A.8.5; Art. 26(7) ⚠️ TO VERIFY; ET art. 64.4.d (`ET`) | R05 |
| E-09 | Candidate notice versions and chat disclosure text | A.8.2; Art. 26(11) ⚠️ TO VERIFY; Art. 50(1) ⚠️ TO VERIFY | R04 |
| E-10 | Approved DPIA and voluntary FRIA, DPO advice, and the documented Art. 36 decision | A.5.2, A.5.3; GDPR Art. 35, 36 (`GDPR`) | R02, R09, R10 |
| E-11 | Top-management approval of the R02 go-live under B.3, with the treatment plan; any R02 re-rating proposal | Clause 6.1.3 ⚠️ TO VERIFY; B.3 | R02 |
| E-12 | Supplier deliveries for the deployed version (model card or AI bill of materials, test results, change notices) and the employer's review records | A.10.3, A.6.2.3, A.7.2–A.7.6 | R01, R06, R11 |
| E-13 | Status of datasheet conditions C1–C5, with evidence of closure | A.10.3; [`datasheet.md`](../03-hr-screening-agent/datasheet.md) 3.2 | R01, R07 |
| E-14 | Deployment approvals for go-live and any new version or feature | A.6.2.5 | R03, R06, R12 |
| E-15 | Incident register, halt tests and suspensions | A.8.4, ORG.3; Art. 26(5) ⚠️ TO VERIFY; Art. 73 (`AIA-CONS`) | R13 |
| E-16 | Approved AI policy (sealed version) and the exceptions register | A.2.2, A.2.4; P-01–P-22 | R03, R09, R12 |
| E-17 | Input-data checks and field-removal tests per vacancy | A.7.4, A.7.6; Art. 26(4) ⚠️ TO VERIFY | R07 |
| E-18 | Retention schedule and erasure records, including the client-side SDK buffer | A.6.2.8; P-17, P-18; Art. 26(6) (`AIA-CONS`) | R08, R09 |

## 6. Finding grades

| Grade | Meaning, in plain words |
|---|---|
| **Major nonconformity** | A required element is missing or does not work at all, or a failure casts serious doubt on whether the system achieves its purpose. Example of the kind: candidates rejected with no recruiter decision |
| **Minor nonconformity** | A requirement is not met in a single or limited case, and the system as a whole still works |
| **Observation** | Not a nonconformity yet, but a weakness that could become one if nothing changes. **Every finding against a criterion that is still ⚠️ TO VERIFY is graded as an observation until B19 verifies it** ([`audit-programme.md`](audit-programme.md) §3) |
| **Opportunity for improvement** | No requirement is breached; a suggestion that would make the system better |

Every finding states the criterion, the evidence and the gap.

## 7. Confidentiality

- **Synthetic data only.** No real candidate, recruiter or employer data in this exercise; all evidence is labelled fictitious (T5.4).
- Every piece of evidence is **sealed in AuraComply on receipt** (hash and date), so it can be shown which version the auditor saw and when.
- Only pseudonymous references; no figure or finding is attributed to an individual recruiter.

---

## Sources (IDs from `references.md`)

- As in the [audit programme](audit-programme.md) (Sources): `ISO42001`, `GAICC`, `AIA-CONS`, `GDPR`, `ET`.
- Related project docs: the six folder-03 documents; [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md) (kernel verification tools, v0.6.0).

## Change log

- v0.1 (2026-12-26, T5.2): first draft — objectives, scope and period, team and contacts, two-day agenda, risk-based sampling, evidence request list E-01–E-18, finding grades, confidentiality.
