# AI audit programme — employer's AI management system for the use of TalentFlow

Last updated: 2026-12-26

**Training exercise on a fictitious organisation. Not an independent audit: the author also wrote the audited AI management system (folder 03). No certification is claimed.**

**Status:** draft v0.1 · **Owner:** Wagner Campos
**Nature of this document:** technical interpretation, not legal advice. Nothing here quotes ISO/IEC 42001 or any audit-guidance standard: clause and control IDs and short titles only, explanations in the author's own words.

The audited organisation is the fictitious employer of [`03-hr-screening-agent/`](../03-hr-screening-agent/). All AI Act references are to the consolidated version of 27/07/2026 (`AIA-CONS`), with the status given in [`hr-screening-agent.md`](../03-hr-screening-agent/hr-screening-agent.md) §7.

---

## 1. Objectives

1. Determine whether the employer's AI management system for the use of TalentFlow conforms to ISO/IEC 42001 (clauses 4–10 and the Annex A controls selected in the SoA).
2. Determine whether the employer meets, or is ready to meet, the deployer duties of AI Act Art. 26.
3. Determine whether human oversight is **effective**, not only documented: recruiters review shortlists for real (R02, R10).
4. Assess **readiness** before the Annex III high-risk obligations apply on 2 December 2027 (Art. 113, point (c)(i), `AIA-CONS`).

## 2. Scope

**In scope:** the six folder-03 documents and the processes they describe.

| Document | Processes audited |
|---|---|
| [`hr-screening-agent.md`](../03-hr-screening-agent/hr-screening-agent.md) | Classification, roles (provider / deployer), obligations and evidence |
| [`risk-register-soa.md`](../03-hr-screening-agent/risk-register-soa.md) | AIMS scope, risk assessment and treatment, acceptance (B.3), Statement of Applicability, supplier evidence check |
| [`impact-assessment.md`](../03-hr-screening-agent/impact-assessment.md) | DPIA and voluntary FRIA, consultation, Art. 36 decision |
| [`ai-policy.md`](../03-hr-screening-agent/ai-policy.md) | Policy rules, exceptions, approval and review |
| [`datasheet.md`](../03-hr-screening-agent/datasheet.md) | Input-data checks; review of provider data documentation; conditions C1–C5 |
| [`human-oversight-procedure.md`](../03-hr-screening-agent/human-oversight-procedure.md) | Oversight per shortlist, escalation, suspension, oversight metrics, monthly sample |

Sites and functions: recruitment, HR, the DPO, labour relations, the ATS owner, procurement, and the AI governance lead.

**Out of scope:**

- TalentFlow's design, development and training. These are reviewed **only through the supplier evidence the employer receives** (A.10.3) and the employer's own review of it; the auditor does not audit the provider.
- AuraComply's development. Its outputs are used as audit evidence and re-performed (§5), not audited as a product.
- Any other use of AI by the employer.

## 3. Criteria

| Criterion | Content | Status |
|---|---|---|
| ISO/IEC 42001 clauses 4–10 | Context and scope (4), leadership and policy (5), planning, risk assessment and treatment, SoA (6), support, competence and documented information (7), operation (8), monitoring, internal audit and management review (9), improvement (10) | Clause numbers and titles ⚠️ TO VERIFY, as in [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md) §3–§4 (`ISO42001`, catalogue page only) |
| ISO/IEC 42001 Annex A | The 38 controls and the organisation-defined controls ORG.1–ORG.3 as selected in the SoA ([`risk-register-soa.md`](../03-hr-screening-agent/risk-register-soa.md) Part C) | Control IDs and titles ⚠️ TO VERIFY, as in the mapping §5 (`GAICC`, secondary source) |
| AI Act, deployer duties | Art. 26(2) and 26(6) (`AIA-CONS`); Art. 26(1), (4), (5), (7), (9), (11) ⚠️ TO VERIFY | As in [`hr-screening-agent.md`](../03-hr-screening-agent/hr-screening-agent.md) §7 |
| AI Act, related articles | Art. 4(1), 14(4)(e), 27(1), 73 (`AIA-CONS`); Art. 5(1)(f), 14(4)(d), 50(1), 86(1) ⚠️ TO VERIFY | As in §7 |
| GDPR | Art. 22, 35, 36 (`GDPR`) | Verified act |
| Spanish labour law | ET art. 64.4.d (`ET`); art. 64.5.f for the recruiter oversight records (author's reading, confirm with Legal) | As in §7 |
| Internal criteria | [`ai-policy.md`](../03-hr-screening-agent/ai-policy.md) (P-01–P-22); [`human-oversight-procedure.md`](../03-hr-screening-agent/human-oversight-procedure.md) (steps, metrics, thresholds); risk acceptance criteria B.3; supplier evidence check (steps 1–5) | The employer's own rules |

Where a criterion is still ⚠️ TO VERIFY, a finding against it is raised only as an observation until the author has verified the article (backlog B19).

## 4. Cycle (illustrative)

Modelled on a certification cycle. **G** is the fictitious go-live date.

| Audit | When (illustrative) | Focus |
|---|---|---|
| Stage 1 — documentation and readiness | G − 8 weeks | Documents complete and approved; scope and SoA coherent; DPIA approved and Art. 36 decision documented; works council informed; B.3 approvals for R02; datasheet conditions C1–C3 closed; go-live gate ready |
| Stage 2 — implementation and effectiveness | G + 3 months | Records from three months of use: oversight events, monthly metrics and sample, notices, incidents, supplier evidence for the deployed version; C5 outcome review; R02 re-rating proposal, if any |
| Surveillance 1 | G + 12 months | Annual policy review; closure of stage-2 findings; C4; new TalentFlow versions; readiness for 2 December 2027 if not yet reached |
| Surveillance 2 | G + 24 months | Follow-up of surveillance-1 findings; drift and outcome reviews (R11); changes in law |
| Recertification | G + 33 months (year 3) | Whole AIMS again, with the results of the cycle |

Stage 2 should take place before 2 December 2027 where G allows, so the readiness objective (§1, objective 4) is tested on real records.

## 5. Audit methods

| Method | Used for (examples) |
|---|---|
| Interviews | Recruiters (how they review a shortlist), second reviewer, AI governance lead, DPO, labour relations manager, ATS owner, procurement |
| Document review | The six documents, approvals, works-council notice, DPIA versions, supplier evidence, monthly reports |
| Observation | A recruiter reviewing a live or replayed shortlist; a test of the stop function (ORG.3) |
| Sampling | Shortlists and their oversight events; candidate notices; training records; supplier deliveries. Sample sizes are set in the stage-2 plan (T5.2) |
| **Re-performance** | (1) Verify the event chain with the kernel's own verification (`/verify` or `verify_chain.py`), the client receipts and the signed head checkpoints, as described in the mapping §4 (7.5). (2) **Recompute the oversight metrics** from the exported log with the employer's versioned calculation, and compare them with the monthly reports ([`human-oversight-procedure.md`](../03-hr-screening-agent/human-oversight-procedure.md) §3) |

A verified chain proves that the records were not altered. It does not prove that the right events were recorded, or that the decisions behind them were good (mapping §1). Re-performance is therefore combined with interviews and observation.

## 6. Roles and competence

| Role | Who | Competence needed |
|---|---|---|
| Lead auditor | The author (role-play) | AI Act deployer duties; ISO/IEC 42001 structure (clauses and Annex A); audit planning and reporting; data protection (DPIA, Art. 22, 36); Spanish labour-law information duties; AuraComply verification tools |
| Technical expert, AI and data | Fictitious | Ranking models and their limits; bias review (selection-rate ratios, group sizes); statistics for sampling; reading the datasheet and the provider's test results |
| Auditee contacts | AI governance lead (main contact), Head of Talent Acquisition, DPO | — |

The technical expert works under the lead auditor's direction and does not issue findings alone.

## 7. Programme risks

| Risk | Effect | Handling |
|---|---|---|
| **Independence** | The author wrote the audited system and audits it | Declared at the top of every folder-04 document; findings are traced to written criteria and evidence so a reader can check them; no certification claimed |
| Access to provider evidence | TalentFlow's evidence may be late or partial (see datasheet C1–C4) | Audit only what the employer received and how it reviewed it (A.10.3); missing evidence is a finding against the employer's supplier control, not an audit of the provider |
| Sample sizes | Too small a sample can miss rubber-stamping (R02) | Sample sizes and selection method set in the stage-2 plan; the minimum aggregation size of the oversight metrics is respected |
| Confidentiality of candidate data | Real personal data in audit evidence | **Synthetic data only** (T5.4); no real candidate or recruiter data; pseudonymous references only |
| Auditor competence | Gaps in statistics or labour law | Technical expert for bias and sampling; labour-law points flagged for Legal |
| Unverified criteria | A criterion still ⚠️ TO VERIFY | Findings against it raised only as observations (§3) until verified (B19) |

## 8. Records and confidentiality

- Audit evidence received is **sealed in AuraComply** (hash and date) on receipt, so the chain of custody is provable: which version of a document or log extract the auditor saw, and when.
- Programme records kept: this programme, each audit plan, checklists, evidence index, findings, reports and follow-up records.
- **No real personal data.** All evidence in folder 04 is synthetic and labelled fictitious.

## 9. Monitoring and review of the programme

- The lead auditor reviews the programme after each audit: were the audits held as planned, were findings closed on time, did findings recur.
- The programme is updated when the scope changes (new TalentFlow version or feature, other uses of AI), when the law changes, when author verification (B19) changes the status of a criterion, and after the go-live date is fixed.
- Changes are recorded in the change log below.

---

## Sources (IDs from `references.md`)

- `ISO42001` — ISO/IEC 42001:2023, catalogue page only (standard text not consulted). `GAICC` — Annex A control IDs and short titles (secondary source).
- `AIA-CONS` — Regulation (EU) 2024/1689 (AI Act), consolidated version of 27/07/2026. Status of each article as in [`hr-screening-agent.md`](../03-hr-screening-agent/hr-screening-agent.md) §7.
- `GDPR` — Regulation (EU) 2016/679, Art. 22, 35, 36.
- `ET` — Estatuto de los Trabajadores, art. 64.4.d, 64.5.f.
- Related project docs: the six folder-03 documents; [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md) (clauses, Annex A, kernel verification tools, v0.6.0).

## Change log

- v0.1 (2026-12-26, T5.1): first draft — objectives, scope, criteria, illustrative three-year cycle, methods including re-performance, roles and competence, programme risks, records, monitoring.
