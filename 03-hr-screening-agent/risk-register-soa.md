# AI risk register and Statement of Applicability — candidate screening with TalentFlow (deployer)

Last updated: 2026-12-30

**Fictitious case:** the employer, TalentFlow, its system and the scenario are invented for illustration. No real company or data.

**Status:** draft v0.1.3 · **Date of source check:** 2026-12-30 (legal references and their status taken from [`hr-screening-agent.md`](hr-screening-agent.md) v0.3.2 §7 and [`references.md`](../references.md); Annex A IDs and titles from [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md) §5) · **Owner:** Wagner Campos
**Nature of this document:** technical interpretation, not legal advice. It claims no certification and no compliance with any regulation or standard. Nothing here quotes ISO/IEC 42001: only control IDs and short paraphrased titles are used.

All AI Act references are to the consolidated version of 27/07/2026 (`AIA-CONS`), as amended by Reg. (EU) 2026/1744 (`OMNIBUS`).

---

## A. Scope of the AI management system

| Element | Content |
|---|---|
| Organisation | A large employer in Spain (fictitious), acting as **deployer** |
| In scope | Use of TalentFlow's agentic recruiting assistant in recruitment: reading applications from the ATS, scoring and ranking candidates, shortlist proposals, recruiter review, interview scheduling and status messages to candidates (scenario in [`hr-screening-agent.md`](hr-screening-agent.md) §1) |
| Out of scope | Design, development and training of the system (TalentFlow's work as provider; covered through supplier management, A.10.3); any other HR use of the system or of its logs, for example evaluating recruiters' performance (not permitted by policy) |
| Roles | **Employer = deployer.** **TalentFlow = provider.** The employer would become a provider if it put its name or trademark on the system, made a substantial modification that keeps it high-risk, or changed its intended purpose so that it becomes high-risk (Art. 25(1) ⚠️ TO VERIFY); avoiding this is risk R12 |
| Interfaces | **ATS** (source of applications; holds the key that links pseudonymous references to people). **TalentFlow** (the AI system). **AuraComply** (evidence layer: seals decision, oversight, notice and incident events in a hash chain; it is not a management system and does not decide what to log) |
| Classification | High-risk: Annex III point 4(a) (`AIA-CONS`, verified by author on 2026-12-30); Art. 6(3) derogation closed by profiling (`AIA-CONS`) — see [`hr-screening-agent.md`](hr-screening-agent.md) §2 |
| Timing | Annex III high-risk obligations apply from 2 December 2027 (Art. 113, point (c)(i), `AIA-CONS`). GDPR Art. 22 and 35 (`GDPR`) and ET art. 64.4.d (`ET`) apply now |

**State of this draft:** written before go-live. Every applicable control is therefore *planned*; nothing is claimed as implemented.

---

## B. AI risk register

### B.1 Rating scale

| Score | Likelihood | Impact |
|---|---|---|
| 1 | Unlikely: needs several controls to fail | Minor: easily corrected, no lasting effect on a person |
| 2 | Possible: has happened in similar systems or processes | Significant: affects a candidate's chances, or an obligation is missed but can be remedied |
| 3 | Likely: expected without a specific control | Severe: discrimination or loss of access to employment, or a prohibited practice or unremedied legal breach |

**Rating = likelihood × impact:** 1–2 low · 3–4 medium · 6–9 high. Ratings are illustrative judgements for the fictitious case.

### B.2 Register

| ID | Risk | Affected parties | Source | Inherent | Treatment | Controls | Owner | Residual |
|---|---|---|---|---|---|---|---|---|
| R01 | Bias or discrimination in the ranking (training data or features disadvantage groups of candidates) | Candidates, especially protected groups | Provider: Art. 10(2)(f)–(g) ⚠️ TO VERIFY; deployer: Art. 26(4) ⚠️ TO VERIFY (`AIA-CONS`); Charter Art. 21 (`CFR`) | 2×3 = 6 high | Mitigate: request bias-examination results from TalentFlow per model version; check the employer's own input data; review outcomes in the impact assessment; reporting channel for concerns | A.10.3, A.7.2, A.7.4, A.5.4, A.6.2.6, A.3.3 | Head of Talent Acquisition | 1×3 = 3 medium |
| R02 | Rubber-stamp oversight: recruiters approve shortlists without real review (automation bias) | Candidates; recruiters | Art. 14(4)(d) ⚠️ TO VERIFY; Art. 26(2) (`AIA-CONS`) | 3×3 = 9 high | Mitigate: named oversight roles with authority to override; training on automation bias; review of **aggregated** override rate and time to decision (not per person). **Compensating control until oversight metrics exist:** each month a second reviewer checks a random sample of shortlists; results are reported in aggregate and are not used to evaluate recruiters. Procedure and metrics: [`human-oversight-procedure.md`](human-oversight-procedure.md) | A.3.2, A.4.6, A.9.2, A.9.3 | Head of Talent Acquisition | 2×3 = 6 high — AuraComply records each review but cannot prove it was meaningful, and oversight metrics are not in the kernel yet ([`hr-screening-agent.md`](hr-screening-agent.md) §5). Go-live needs top-management approval (B.3), which does not replace GDPR Art. 36 prior consultation (`GDPR`; see B.3) |
| R03 | Emotion inference enters the system (e.g. a video-interview feature is enabled) | Candidates | Art. 5(1)(f) (`AIA-CONS`); "workplace" covers candidates during selection and recruitment according to the Commission guidelines (non-binding; authoritative interpretation: CJEU) (`GL-PROHIB`, section 7.2.2, para 254) | 2×3 = 6 high | Avoid: excluded in the contract and the requirements given to TalentFlow; prohibited in the AI policy; any new feature checked against intended use before deployment | A.2.2, A.6.2.2, A.9.4, A.6.2.5, A.10.2 | AI governance lead | 1×3 = 3 medium |
| R04 | Candidates not informed that they are subject to the system, or not told they are chatting with an AI system | Candidates | Art. 26(11); Art. 50(1) (`AIA-CONS`) | 2×2 = 4 medium | Mitigate: candidate notice in the application flow; AI disclosure in the chat; notice versions sealed | A.8.2, A.8.5 | Head of Talent Acquisition | 1×2 = 2 low |
| R05 | Workers' representatives and affected workers not informed before use | Works council; recruiters and other staff | Art. 26(7) (`AIA-CONS`); ET art. 64.4.d for the screening system, 64.5.f for the recruiter oversight records — author's reading, confirm with Legal (`ET`) | 2×2 = 4 medium | Mitigate: dated information to the works council before go-live; notice to staff; notice sealed so the date is provable | A.8.5, A.2.3, A.3.2 | Labour relations manager | 1×2 = 2 low |
| R06 | Provider instructions for use are insufficient (oversight measures, log interpretation, limits) | Recruiters; candidates | Art. 13 ⚠️ TO VERIFY; Art. 26(1) ⚠️ TO VERIFY (`AIA-CONS`) | 2×2 = 4 medium | Mitigate: instructions required in the contract and reviewed before go-live and for each new version | A.10.3, A.6.2.7, A.8.2, A.9.4, A.6.2.5 | Procurement / vendor manager | 1×2 = 2 low |
| R07 | Poor input data under the employer's control (job requirements, ATS fields, CV parsing) | Candidates | Art. 26(4) ⚠️ TO VERIFY (`AIA-CONS`); Charter Art. 21(1), ground "language": failed parsing of foreign qualifications ([`datasheet.md`](datasheet.md) 2.3), possible indirect discrimination — author's reading (`CFR`) | 2×2 = 4 medium | Mitigate: checks on job requirements and ATS data mapping before each vacancy goes live; fields the ranking does not need, such as photos and cover letters (free text, see [`ai-policy.md`](ai-policy.md) P-06), are removed before the CV reaches the model | A.4.3, A.7.3, A.7.4, A.7.5, A.7.6 | ATS system owner | 1×2 = 2 low |
| R08 | Logs not kept for at least six months | Candidates (explanations, complaints); the employer | Art. 26(6) (`AIA-CONS`) | 2×2 = 4 medium | Mitigate: retention period set in the employer's policy. The AuraComply chain is append-only and deletes no rows, but the kernel enforces no retention floor or expiry | A.6.2.8, A.2.2 | AI governance lead | 1×2 = 2 low |
| R09 | Personal data in the logs, or re-identification after the key is erased | Candidates; recruiters | GDPR Recital 26 (`GDPR-R26`; ⚠️ TO VERIFY against EUR-Lex); anonymity after key erasure ⚠️ TO VERIFY per deployment | 3×2 = 6 high | Mitigate: pseudonymous references with a documented format (`approver_ref` is not enforced as a pseudonym); reason codes, not free text (`find_pii` screens structural patterns only); client-side SDK buffer in the erasure procedure; erase the key, not the chain; no join of the key with other HR data; covered by the DPIA | A.5.2, A.5.3, A.2.2, A.4.6, A.6.2.8, A.7.2 | DPO | 2×2 = 4 medium — few candidates per vacancy, timestamps and ATS data can still re-identify ([`hr-screening-agent.md`](hr-screening-agent.md) §4) |
| R10 | A rejection becomes a solely automated decision (the recruiter review is not meaningful) | Candidates | GDPR Art. 22 (`GDPR`) | 2×3 = 6 high | Mitigate: no rejection without a recruiter decision; recruiter can change or reject the shortlist; Legal to confirm when a ranking is a "decision" | A.9.2, A.3.2, A.4.6, A.5.4 | DPO | 1×3 = 3 medium |
| R11 | Performance drift: ranking quality degrades over time or for new kinds of vacancy | Candidates | Art. 26(5) ⚠️ TO VERIFY; provider Art. 72 ⚠️ TO VERIFY (`AIA-CONS`) | 2×2 = 4 medium | Mitigate: periodic outcome review; monitoring information required from TalentFlow | A.6.2.6, A.10.3, A.9.3 | AI governance lead | 2×2 = 4 medium — AuraComply has no model-performance or drift signal yet (mapping §5, A.6.2.6) |
| R12 | The employer becomes a provider after customisation (own name, substantial modification, change of purpose) | The employer; candidates | Art. 25(1) ⚠️ TO VERIFY (`AIA-CONS`) | 2×3 = 6 high | Avoid: no own name or trademark on the system; any modification or new purpose reviewed by Legal before deployment; responsibilities set in the contract | A.10.2, A.6.2.5, A.2.2 | Legal | 1×3 = 3 medium |
| R13 | A serious incident is not reported, or reported late | Candidates; the employer | Art. 26(5) ⚠️ TO VERIFY; Art. 73 (`AIA-CONS`) | 2×3 = 6 high | Mitigate: incident procedure with roles and deadlines; incident events sealed. AuraComply has no Art. 73 deadline metric, so deadlines are tracked by the procedure | A.8.4, A.8.3, A.6.2.6, A.3.3 | AI governance lead | 1×3 = 3 medium |

### B.3 Risk acceptance criteria

Set before the assessment, and applied to the residual rating:

| Residual rating | Acceptance |
|---|---|
| Low (1–2) | Accepted by the risk owner |
| Medium (3–4) | Accepted by the AI governance lead, with a review date |
| High (6–9) | Not accepted for go-live unless top management approves it, with a compensating control and a dated treatment plan |

**Applied to the register:**

- **Low** (R04, R05, R06, R07, R08): accepted by each risk owner.
- **Medium** (R01, R03, R09, R10, R11, R12, R13): accepted by the AI governance lead, with a review date. R11 is also tracked with the provider until a drift signal exists; R09 needs the per-deployment re-identification check in the DPIA.
- **High** (R02): not accepted for go-live unless top management approves it. Compensating control: the monthly second-reviewer sample (R02 row). Treatment plan: dated at approval, running until oversight metrics (aggregated override rate and time to human decision) are available. **That approval does not replace Art. 36** (`GDPR`). If the DPO finds that R02 stays high after the compensating control, the employer consults the supervisory authority before go-live ([`impact-assessment.md`](impact-assessment.md) §7). Author's reading; confirm with Legal.

---

## C. Statement of Applicability

The controls were selected from the risks in Part B and then checked against all 38 Annex A controls. IDs and short titles are as in [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md) §5. **All short titles: ⚠️ TO VERIFY** (they come from a secondary register; checking them requires a licensed copy of ISO/IEC 42001). AuraComply levels are from the same mapping: `E` evidence produced by AuraComply, `R` AuraComply seals records the organisation produces, `—` organisational.

**Applicable:** `yes` = the employer implements it · `via supplier` = the control belongs to TalentFlow's development work; the employer gets evidence through A.10.3 (Suppliers) and does not exclude it · `yes (input) · via supplier (training)` = the employer implements it for the input data it controls (CVs and applications from the ATS, Art. 26(4) ⚠️ TO VERIFY) and gets evidence from TalentFlow for the training data · `no` = not applicable, with a reason.

**Supplier evidence check (A.10.3).** Every "via supplier" row names the evidence requested from TalentFlow. The deployer checks it in the same way each time:

1. **Contract:** the evidence and its delivery time are listed in the contract, per model or system version.
2. **Completeness and version:** on each delivery, the vendor manager checks that every listed item is there and that it refers to the version that will be deployed.
3. **Content review:** the AI governance lead reviews the content against the deployer's acceptance criteria (row-specific check below).
4. **Record:** the hash and date of each document received are sealed in AuraComply (R), so the version relied on is provable.
5. **Gate:** missing, late or failed evidence blocks the go-live or the new version (A.6.2.5).

### A.2 Policies related to AI

| Control | Applicable | Justification | Status | Evidence |
|---|---|---|---|---|
| A.2.2 AI policy | yes | Rules for using AI in recruitment: permitted and forbidden uses (no emotion inference), oversight, retention, pseudonym format ([`ai-policy.md`](ai-policy.md)) | planned | R03, R08, R09, R12 · — |
| A.2.3 Alignment with other organisational policies | yes | The AI policy must fit data protection, HR and labour-relations policies (DPIA, works-council information) | planned | R05, R09 · — |
| A.2.4 Review of the AI policy | yes | Review at set intervals and when TalentFlow releases a new version or the law changes | planned | — · — |

### A.3 Internal organisation

| Control | Applicable | Justification | Status | Evidence |
|---|---|---|---|---|
| A.3.2 AI roles and responsibilities | yes | Named roles for oversight and for each risk (owners in Part B) | planned | R02, R05, R10 · — (oversight events can carry a pseudonymous role ID) |
| A.3.3 Reporting of concerns | yes | Channel for recruiters and candidates to raise concerns, e.g. suspected bias or an incident | planned | R01, R13 · — |

### A.4 Resources for AI systems

| Control | Applicable | Justification | Status | Evidence |
|---|---|---|---|---|
| A.4.2 Resource documentation | yes | The employer documents the resources of its use (TalentFlow version, ATS integration, AuraComply, staff); the provider's technical documentation comes via A.10.3 | planned | R06 · — |
| A.4.3 Data resources | yes | The input data the employer controls: job requirements and applications in the ATS | planned | R07 · — |
| A.4.4 Tooling resources | yes | Tools used around the AI system (ATS connector, AuraComply SDK) | planned | — · E (component: AuraComply SBOMs and pinning) |
| A.4.5 System and computing resources | yes | Resources the employer operates for the integration and for AuraComply; TalentFlow's own infrastructure via A.10.3 | planned | — · E (component: AuraComply image digests, provenance) |
| A.4.6 Human resources | yes | Competent, trained recruiters for oversight; training on automation bias and on not entering free text about people | planned | R02, R09, R10 · — |

### A.5 Assessing impacts of AI systems

| Control | Applicable | Justification | Status | Evidence |
|---|---|---|---|---|
| A.5.2 AI system impact assessment process | yes | DPIA (GDPR Art. 35, `GDPR`; Art. 26(9) ⚠️ TO VERIFY) and a voluntary FRIA, because Art. 27(1) does not cover a private employer that provides no public services (`AIA-CONS`) (planned in T3.5) | planned | R01, R09, R10 · — |
| A.5.3 Documentation of impact assessments | yes | Each approved version kept and provable | planned | R09 · R |
| A.5.4 Impact on individuals or groups | yes | Candidates, including protected groups, are directly affected in access to employment | planned | R01, R10 · — |
| A.5.5 Societal impacts | yes | Limited but real: screening at scale shapes access to employment; assessed within the impact assessment | planned | R01 · — |

### A.6 AI system life cycle

| Control | Applicable | Justification | Status | Evidence |
|---|---|---|---|---|
| A.6.1.2 Objectives for responsible development | via supplier | TalentFlow develops the system. **Evidence requested:** the provider's statement of responsible-development objectives (e.g. non-discrimination, human oversight) and how they are measured. **Check (A.10.3):** steps 1–5; the objectives cover R01 and R02 | planned | R01, R02 · — |
| A.6.1.3 Processes for responsible design and development | via supplier | Provider's development process. **Evidence requested:** a description of the development process and its quality management (Art. 17 is the provider's duty), with any third-party assessment. **Check (A.10.3):** steps 1–5; the process includes bias examination and testing before each release | planned | R01 · — |
| A.6.2.2 Requirements and specification | via supplier | Provider's specification; the employer contributes its own requirements (intended use, no emotion inference) through the contract. **Evidence requested:** the system specification per version, showing intended use and the features enabled. **Check (A.10.3):** steps 1–5; no feature outside the intended use, no emotion inference | planned | R03, R06 · — |
| A.6.2.3 Documentation of design and development | via supplier | Provider's design records. **Evidence requested:** model card or AI bill of materials per version (model, components, datasets used, known limits) and change/version notices before each update. **Check (A.10.3):** steps 1–5; the model version in the documents matches the model version recorded in each sealed decision event | planned | R06, R12 · R (hashes of received documents sealed per version) |
| A.6.2.4 Verification and validation | via supplier | Testing is the provider's work (Art. 15). **Evidence requested:** test results per version, including accuracy and results by candidate group. **Check (A.10.3):** steps 1–5; the AI governance lead reviews the results against the deployer's acceptance criteria before go-live (A.6.2.5) | planned | R01, R11 · R |
| A.6.2.5 Deployment | yes | Go-live and each new TalentFlow version or feature approved before use | planned | R03, R06, R12 · E (deployment event with approver) |
| A.6.2.6 Operation and monitoring | yes | Deployer monitoring (Art. 26(5) ⚠️ TO VERIFY): outcomes, incidents, drift | planned | R01, R11, R13 · E (partial: incident metrics; no drift signal) |
| A.6.2.7 Technical documentation | via supplier | Provider's technical documentation and instructions for use (Art. 13 ⚠️ TO VERIFY). **Evidence requested:** technical documentation and instructions for use per version, including human-oversight measures and how to interpret the logs. **Check (A.10.3):** steps 1–5; recruiters can apply the instructions in training (A.4.6) | planned | R06 · R |
| A.6.2.8 Recording of event logs | yes | Deployer keeps the logs under its control ≥ 6 months (Art. 26(6), `AIA-CONS`); retention period set by the employer's policy (no retention floor in the kernel) | planned | R08, R09 · E |

### A.7 Data for AI systems

| Control | Applicable | Justification | Status | Evidence |
|---|---|---|---|---|
| A.7.2 Data for development and enhancement | yes (input) · via supplier (training) | **Input data (yes):** the contract states whether TalentFlow may use candidate data from the employer's ATS to enhance the model; not permitted unless the DPIA (A.5.2) covers it. **Training data (via supplier):** **evidence requested:** a description of the training data and the bias-examination results per model version. **Check (A.10.3):** steps 1–5; results cover the candidate groups relevant to the employer's vacancies Provider declaration and employer review: [`datasheet.md`](datasheet.md) | planned | R01, R09 · — |
| A.7.3 Acquisition of data | yes (input) · via supplier (training) | **Input data (yes):** applications and CVs reach the system only from the ATS, through the documented connector; the employer's collection of applications is covered by the DPIA (A.5.2). **Training data (via supplier):** **evidence requested:** the sources of the training data and the basis on which they were obtained. **Check (A.10.3):** steps 1–5 Provider declaration and employer review: [`datasheet.md`](datasheet.md) | planned | R01, R07 · — |
| A.7.4 Quality of data | yes (input) · via supplier (training) | **Input data (yes):** the employer checks that input data under its control is relevant and sufficiently representative (Art. 26(4) ⚠️ TO VERIFY): job requirements, ATS fields, CV parsing. **Training data (via supplier):** **evidence requested:** data-quality checks performed on the training data per model version. **Check (A.10.3):** steps 1–5 Provider declaration and employer review: [`datasheet.md`](datasheet.md) | planned | R01, R07 · — |
| A.7.5 Data provenance | yes (input) · via supplier (training) | **Input data (yes):** each ranking can be traced to the ATS record it used, through the pseudonymous candidate reference in the sealed decision event. **Training data (via supplier):** **evidence requested:** dataset names and versions per model version (in the model card or AI bill of materials). **Check (A.10.3):** steps 1–5; dataset versions match the model version deployed Provider declaration and employer review: [`datasheet.md`](datasheet.md) | planned | R01, R07 · R (decision events and dataset hashes sealed) |
| A.7.6 Data preparation | yes (input) · via supplier (training) | **Input data (yes):** the employer documents and tests how ATS fields are mapped and how CVs are parsed before they reach the model. **Training data (via supplier):** **evidence requested:** a description of the preparation steps for the training data (cleaning, labelling, feature selection). **Check (A.10.3):** steps 1–5; no feature that stands for a protected characteristic without a stated reason Provider declaration and employer review: [`datasheet.md`](datasheet.md) | planned | R01, R07 · — |

### A.8 Information for interested parties

| Control | Applicable | Justification | Status | Evidence |
|---|---|---|---|---|
| A.8.2 System documentation and information for users | yes | Information for recruiters (users) and candidates (Art. 26(11); Art. 50(1), `AIA-CONS`) | planned | R04, R06 · — |
| A.8.3 External reporting | yes | Candidates and others can report adverse impacts; reports recorded on intake | planned | R13 · R |
| A.8.4 Communication of incidents | yes | Serious incidents (Art. 26(5) ⚠️ TO VERIFY; Art. 73, `AIA-CONS`) | planned | R13 · E in the mapping for NIS2/NCCS/DORA; for AI Act Art. 73 only R here (incident events sealed, no Art. 73 deadline metric) |
| A.8.5 Information for interested parties | yes | Works council and staff (Art. 26(7), `AIA-CONS`; ET art. 64.4.d, `ET`) and candidates | planned | R04, R05 · E (partial: register of reporting obligations per framework; not a legal opinion) |

### A.9 Use of AI systems

| Control | Applicable | Justification | Status | Evidence |
|---|---|---|---|---|
| A.9.2 Processes for responsible use | yes | Recruiter oversight process (Art. 26(2), `AIA-CONS`): approve, change or reject each shortlist. Procedure: [`human-oversight-procedure.md`](human-oversight-procedure.md) §2 | planned | R02, R10 · R (typed approval and override steps, linked by `trace_id`) |
| A.9.3 Objectives for responsible use | yes | E.g. aggregated override-rate and time-to-decision objectives, reviewed by the AI governance lead. Metric definitions: [`human-oversight-procedure.md`](human-oversight-procedure.md) §3 | planned | R02, R11 · — |
| A.9.4 Intended use | yes | Use only for screening as instructed (Art. 26(1) ⚠️ TO VERIFY); no emotion inference; no other HR decisions | planned | R03, R06, R12 · R |

### A.10 Third-party and customer relationships

| Control | Applicable | Justification | Status | Evidence |
|---|---|---|---|---|
| A.10.2 Allocating responsibilities | yes | Provider and deployer duties set in the contract; role shift avoided (Art. 25(1) ⚠️ TO VERIFY) | planned | R03, R12 · — |
| A.10.3 Suppliers | yes | Supplier management for TalentFlow and for AuraComply. Runs the supplier evidence check (steps 1–5 above) for every "via supplier" row and for the training-data part of A.7.2–A.7.6. For TalentFlow it also requires change/version notices before each update and monitoring information (R11) | planned | R01, R06, R11 · E (supplier: for AuraComply only — signed images, SBOMs, chain spec) |
| A.10.4 Customers | no | The employer does not provide AI systems or AI-based services to customers. Candidates are data subjects, covered by A.8.2 and A.8.5 | not applicable | — |

**Totals:** 26 yes · 6 via supplier · 5 yes (input) · via supplier (training) · 1 no = 38.

### Organisation-defined controls (clause 6.1.3)

Annex A has no line for agents that act through tools. These are the organisation-defined controls from the mapping §7, applied here:

| Control | Applicable | Justification | Status | Evidence |
|---|---|---|---|---|
| ORG.1 Tool-permission limits per agent | via supplier | Enforced in TalentFlow's agent runtime; the employer defines which actions the agent may take (schedule interviews, send status messages). **Evidence requested:** the list of tools and actions the agent can use per version, and how the limits are configured. **Check (A.10.3):** steps 1–5; no action outside the list the employer approved | planned | R03, R12 · — |
| ORG.2 Human approval before named actions | yes | No shortlist leaves the system without a recruiter decision. Procedure: [`human-oversight-procedure.md`](human-oversight-procedure.md) §2 | planned | R02, R10 · R |
| ORG.3 Tested halt mechanism | yes | The provider designs the system so the overseer can stop it (Art. 14(4)(e), `AIA-CONS`); the employer tests that the stop works before go-live and periodically. Procedure: [`human-oversight-procedure.md`](human-oversight-procedure.md) §2, step 7 | planned | R13 · R (a halt has no dedicated step in kernel v0.6.0) |

---

## Sources (IDs from `references.md`)

- `AIA-CONS` — Regulation (EU) 2024/1689 (AI Act), consolidated version of 27/07/2026. Status of each article as in [`hr-screening-agent.md`](hr-screening-agent.md) §7.
- `OMNIBUS` — Regulation (EU) 2026/1744.
- `CFR` — Charter of Fundamental Rights of the European Union (ES), Art. 21 (verified by author on 2026-12-30).
- `GDPR` — Regulation (EU) 2016/679, Art. 22, 35; `GDPR-R26` — Recital 26 (⚠️ TO VERIFY against EUR-Lex).
- `GL-PROHIB` — Commission guidelines on prohibited AI practices (ES), section 7.2.2, para 254 (non-binding).
- `ET` — Estatuto de los Trabajadores, art. 64.4.d, 64.5.f.
- Related project docs: [`hr-screening-agent.md`](hr-screening-agent.md) v0.3.2; [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md) §5 and §7 (kernel v0.6.0, commit `1c6c37b`).

## Change log

- v0.1.3 (2026-12-30, B19 part 3): R01 and R07 cite Charter Art. 21 (`CFR`, verified by author on 2026-12-30); R07 links the ground "language" to the parsing test, as author's reading.
- v0.1.2 (2026-12-30, B19 part 2): Annex III point 4(a) marked as verified by the author on 2026-12-30 (`AIA-CONS`); R03 cites `GL-PROHIB` (para 254) for coverage of candidates under Art. 5(1)(f).
- v0.1.1 (2026-12-29, B19 part 1): R03, R04, R05, A.8.2 and A.8.5 cite Art. 5(1)(f), 26(7), 26(11) and 50(1) as verified by the author on 2026-12-28 (`AIA-CONS`); coverage of candidates under Art. 5(1)(f) stays ⚠️ TO VERIFY.
- 2026-12-26 (T3.8): R02, A.9.2, A.9.3, ORG.2 and ORG.3 link to [`human-oversight-procedure.md`](human-oversight-procedure.md).
- 2026-12-26 (T3.7): A.7.2–A.7.6 link to [`datasheet.md`](datasheet.md).
- 2026-12-26 (T3.6): A.2.2 links to [`ai-policy.md`](ai-policy.md).
- 2026-12-26 (T3.5): aligned with [`impact-assessment.md`](impact-assessment.md) — B.3 and R02 state that top-management approval does not replace GDPR Art. 36 prior consultation; R07 adds removal of fields the ranking does not need (e.g. photos) before the CV reaches the model.
- v0.1 (2026-12-26, T3.4): first draft — scope, risk register (13 risks) with risk acceptance criteria (B.3; R02 high residual: compensating control and top-management approval for go-live) and Statement of Applicability (38 Annex A controls + 3 organisation-defined). A.7.2–A.7.6 split into input data (deployer) and training data (via supplier); every "via supplier" row names the evidence requested from TalentFlow and the supplier evidence check (A.10.3).
