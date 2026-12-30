# Impact assessment — DPIA and voluntary FRIA for candidate screening with TalentFlow

Last updated: 2026-12-30

**Fictitious case:** the employer, TalentFlow, its system and the scenario are invented for illustration. No real company or data.

**Status:** draft v0.1.3 · **Date of source check:** 2026-12-30 (legal references and their status taken from [`hr-screening-agent.md`](hr-screening-agent.md) v0.3.2 §7, [`dpia.md`](../02-energy-use-case/dpia.md) v0.5 and [`references.md`](../references.md)) · **Owner:** Wagner Campos
**Nature of this document:** technical interpretation, not legal advice. A DPIA is the controller's (the employer's) responsibility, with its DPO's advice (GDPR Art. 35(2), `GDPR`). It claims no compliance with any regulation.

**System:** TalentFlow's agentic recruiting assistant, used by a large employer in Spain to score and rank candidates; a recruiter reviews every shortlist; events are sealed in AuraComply — see [`hr-screening-agent.md`](hr-screening-agent.md) §1 and §4. AI Act class: high-risk, Annex III point 4(a) (`AIA-CONS`, verified by author on 2026-12-30). Risks and controls: [`risk-register-soa.md`](risk-register-soa.md) v0.1.3 (risk IDs R01–R13). Method and structure follow [`dpia.md`](../02-energy-use-case/dpia.md).

All AI Act references are to the consolidated version of 27/07/2026 (`AIA-CONS`), as amended by Reg. (EU) 2026/1744 (`OMNIBUS`).

---

## 1. Bottom line

- **Whose personal data?** **Candidates** (applications, CVs, scores, status messages, chat) and **recruiters** (who approve, change or reject each shortlist).
- **Is a DPIA mandatory?** **Yes.** Three WP248 criteria clearly apply (evaluation or scoring, vulnerable data subjects, innovative technology), and Art. 35(3)(a) is likely to apply on its own (§2).
- **Why a FRIA as well, and why voluntary?** Art. 27(1) covers public-law bodies, private entities providing public services, and deployers of Annex III 5(b)–(c) systems; a private employer that provides no public services is not covered (`AIA-CONS`). The employer does a FRIA anyway because the system affects access to employment, which goes beyond data protection. Art. 27(4), as amended by Reg. (EU) 2026/1744, lets a FRIA cross-reference or include parts of a GDPR DPIA (`AIA-CONS`), so both are combined in this document.
- **Residual risk:** high for one risk (R02, rubber-stamp oversight) until oversight metrics exist; medium or low for the rest. Whether this triggers GDPR Art. 36 prior consultation is the main open point (§7).

---

## 2. Screening (threshold assessment)

### 2.1 GDPR Art. 35(3)

| Test | Result | Reasoning |
|---|---|---|
| Art. 35(3)(a) systematic and extensive evaluation of personal aspects, including profiling, with decisions that produce legal or similarly significant effects | **Likely yes** | Every application is scored and ranked; ranking candidates on their CV data is profiling (author's interpretation, [`hr-screening-agent.md`](hr-screening-agent.md) §2). The shortlist decides who goes forward to interview, which significantly affects access to employment. Whether the decisions are "based on" the processing depends on how meaningful the recruiter review is (R02, R10) |
| Art. 35(3)(b) large-scale special categories / criminal data | Not by design | The system does not ask for special categories, but CVs can contain them (photos, health, beliefs). Treated as a risk (§6, R07), not as a purpose |
| Art. 35(3)(c) large-scale monitoring of publicly accessible areas | No | |

### 2.2 WP248 criteria

| Criterion | Result | Reasoning |
|---|---|---|
| **Evaluation or scoring** | **Yes** | The core function: candidates are scored and ranked against job requirements |
| Automated decision with legal or similarly significant effect | **Arguable** | A recruiter decides each shortlist, so the decision is not solely automated by design. If the review is not meaningful, it can become one (GDPR Art. 22, R10) |
| Systematic monitoring | Arguable (recruiters) | Each recruiter decision is sealed and attributable through a pseudonymous reference. Not monitoring of candidates |
| Sensitive data | Arguable | Not requested, but can appear in CVs (§2.1) |
| Large scale | Arguable | A large employer: many applications per year. Not quantified in this draft |
| Matching or combining datasets | No (prohibited by policy) | Unless the pseudonym key is joined with other HR data. **Prohibit that by policy**, as in `dpia.md` |
| **Vulnerable data subjects** | **Yes** | Power imbalance between the candidate and the employer, which decides on access to the job. WP248 lists employees; applying it to candidates is the author's reading |
| **Innovative technology** | **Yes** | An agentic AI system that ranks people, plus a tamper-evident ledger |
| Prevents exercise of a right or use of a service or contract | Arguable | A low rank can keep a candidate from the recruitment process; the chain cannot be edited, so erasure must be designed around it (§6, R09) |

**WP248 rule of thumb:** two criteria usually mean a DPIA is expected (`WP248`). Here three clearly apply and five more are arguable.

### 2.3 AEPD list (Art. 35(4))

The list is based on WP248 and complements it; it is not exhaustive; a DPIA is needed in most cases where two or more criteria apply (`AEPD-LIST`). Only criteria 3, 8, 9 and 10 were checked for folder 02 (`dpia.md` §2); the others are ⚠️ TO VERIFY.

| Test | Result | Note |
|---|---|---|
| AEPD criterion on profiling or evaluation of persons | Likely yes | ⚠️ TO VERIFY: number and wording not checked (not among the criteria checked for folder 02) |
| AEPD criterion on automated decisions with legal or significant effects | Arguable (as WP248) | ⚠️ TO VERIFY: number and wording not checked |
| AEPD 3: systematic and exhaustive monitoring | Arguable (recruiters) | Recruiter actions logged per person, permanently |
| AEPD 8: combining or matching datasets | No (prohibited by policy) | No join of the pseudonym key with other HR data |
| AEPD 9: vulnerable data subjects | Not listed for candidates | The AEPD examples are children under 14, persons with disabilities, social services users and victims of gender-based violence (`dpia.md` §2). WP248 counts the power imbalance |
| AEPD 10: new technologies | **Yes** | Agentic AI system ranking people |

**Result of the screening:** a DPIA is **required**. Art. 35(3)(a) is likely to apply by itself; independently of it, three WP248 criteria clearly apply (evaluation or scoring, vulnerable data subjects, innovative technology), and at least one verified AEPD criterion applies (10), with criterion 3 arguable.

---

## 3. Description of the processing (Art. 35(7)(a))

| Element | Content |
|---|---|
| Purposes | (1) Screening and ranking of applications for a vacancy, with a recruiter decision on each shortlist. (2) Interview scheduling and status messages to candidates. (3) Accountability: tamper-evident records of decisions, human oversight, notices and incidents (Art. 12, 26(6), `AIA-CONS`) |
| Data subjects | Candidates; recruiters |
| Personal data — candidates | In the ATS: identification and contact data, CV content (education, experience, skills), application status. In TalentFlow: CV content as read from the ATS, score band, reason codes, status messages, chat content. In AuraComply: pseudonymous candidate reference, model version, score band, reason codes, timestamps — **no names or contact data** by design ([`hr-screening-agent.md`](hr-screening-agent.md) §4) |
| Personal data — recruiters | Pseudonymous reviewer reference (`approver_ref`), role, action (approve / change / reject), timestamps. Not enforced as a pseudonym by the kernel: the format is the employer's policy |
| Recipients | Recruiters and hiring managers; the employer's DPO, compliance and AI governance roles; auditors; competent authorities on request. TalentFlow: processor if it processes candidate data on the employer's behalf (Art. 28 contract); the deployment mode is not stated in the scenario. AuraComply operator: processor in SaaS mode; on-premises, no processor (as in `dpia.md`). The works council receives information on the system's parameters, rules and instructions, not candidate data (ET art. 64.4.d, `ET`) |
| Systems | **ATS** (source of applications; holds the key linking pseudonymous references to people). **TalentFlow** (the AI system). **AuraComply** (hash-chained event log; client-side SDK buffer on the employer's host) |
| Retention | Chain: at least six months for logs under the deployer's control (Art. 26(6), `AIA-CONS`); the kernel deletes no chain rows and has no retention floor or expiry, so the period is the employer's policy. ATS and TalentFlow data, and the pseudonym key: set by the employer's retention policy (open point, not defined in this draft). Client-side buffer: included in the erasure procedure |
| Legal basis | Recruiter records: ⚠️ TO VERIFY with Legal, as in `dpia.md`. Art. 6(1)(c) where a legal obligation requires the record (AI Act, high-risk), otherwise Art. 6(1)(f) with a balancing test; plus national employee-data rules (Art. 88 GDPR); in Spain, LOPDGDD art. 87 (`LOPDGDD`). Candidate data — author's reasoning, to confirm with Legal: Art. 6(1)(b) (steps taken at the candidate's request before entering into a contract) for managing the application and its basic assessment; Art. 6(1)(f) (legitimate interest, with a balancing test) for internal analytical support or temporary retention, if applicable; if any decision were solely automated with legal or similarly significant effects, the Art. 22(2) exceptions and the Art. 22(3) safeguards would be assessed, following the AEPD guidance on employment (⚠️ TO VERIFY: URL not yet recorded) and the LOPDGDD (`LOPDGDD`) |

---

## 4. Necessity and proportionality (Art. 35(7)(b))

- **Why automated screening at all?** The employer's purpose (handling many applications consistently) must be documented and weighed against the impact on candidates. The ranking only supports the recruiter; it does not replace the decision.
- **Minimisation:** the chain holds references, codes and hashes only; reason codes from a closed list, not free text. Input fields that the ranking does not need (e.g. photos) should not reach the model (§6, R07).
- **Not used for other purposes:** candidate scores are not reused for other HR decisions, and recruiter records are not used to evaluate recruiters' performance (policy; `risk-register-soa.md` Part A). Oversight metrics, once available, are **aggregated**, not per person.
- **GDPR Art. 22 safeguards** (`GDPR`). The design keeps decisions from being solely automated: no rejection without a recruiter decision, and the recruiter can change or reject the shortlist (R10). If any decision were solely automated and allowed under Art. 22(2)(a) or (c), Art. 22(3) requires at least the right to obtain human intervention, to express one's point of view and to contest the decision; the employer provides these routes anyway (§5.5). Whether a ranking is a "decision" when a human approves it is escalated to Legal ([`hr-screening-agent.md`](hr-screening-agent.md) §6).
- **Data subject rights** (`GDPR`):
  - Information (Art. 13, 14): the candidate notice explains the use of the system (also Art. 26(11), `AIA-CONS`; R04). Art. 26(11) applies without prejudice to Art. 50: the AI disclosure in the chat (Art. 50(1), provider's design duty) is a separate duty that adds to the notice.
  - Access (Art. 15) and erasure (Art. 17): Charter Art. 8(2) also gives everyone the right of access to data collected about them and to have it rectified (`CFR`). Erase the key in the ATS, not the chain; include the client-side SDK buffer in the erasure procedure (R09).
  - Explanation of an individual decision (Art. 86(1), `AIA-CONS`): the right applies when the person considers that the decision has an adverse effect on their health, safety or fundamental rights; not where Union or national law provides exceptions or restrictions (86(2)); and only to the extent it is not otherwise provided for under Union law (86(3)). The sealed decision and oversight events are the record the explanation is built from, not the explanation itself.

---

## 5. Fundamental rights impact assessment (voluntary)

Structured on the elements listed in Art. 27(1)(a)–(f) (`AIA-CONS`, verified by author on 2026-12-28). Fundamental rights are named by their article and official Spanish title in the Charter of Fundamental Rights of the European Union (`CFR`, verified by author on 2026-12-30), with an English gloss.

### 5.1 Process and intended purpose

Screening and ranking of applications for each vacancy, followed by a recruiter decision, interview scheduling and status messages ([`hr-screening-agent.md`](hr-screening-agent.md) §1). Used only for this purpose; no emotion inference (Art. 5(1)(f), `AIA-CONS`; it covers candidates during recruitment according to the Commission guidelines (non-binding; authoritative interpretation: CJEU) (`GL-PROHIB`, section 7.2.2, para 254); R03).

### 5.2 Period and frequency of use

Assumption for the fictitious case: used for every vacancy from go-live, continuously; this assessment is reviewed at least once a year and before each new TalentFlow version or feature (`risk-register-soa.md`, A.6.2.5).

### 5.3 Categories of affected persons

- **Candidates**, including groups at risk of discrimination (e.g. by gender, age, origin or disability) and candidates whose CVs differ from the training data (career breaks, foreign qualifications).
- **Recruiters**, whose decisions are recorded.
- Indirectly, **current employees** whose internal applications go through the same system (assumption for the fictitious case).

### 5.4 Specific risks to fundamental rights

| Right | Risk of harm | Register |
|---|---|---|
| Art. 21 «No discriminación» (non-discrimination) | Biased ranking disadvantages groups of candidates; proxies in CVs (career breaks, postcodes, photos). Art. 21(1) lists among the grounds sex, ethnic or social origin, language, disability and age: age 50+ was examined, disability and origin were not ([`datasheet.md`](datasheet.md) 1.5, C4). The failed parsing of foreign qualifications (82 %, [`datasheet.md`](datasheet.md) 2.3) relates to the ground "language": possible indirect discrimination (author's reading) | R01, R07, R11 |
| Art. 7 «Respeto de la vida privada y familiar» (respect for private and family life); Art. 8 «Protección de datos de carácter personal» (protection of personal data) | Personal data in the logs; re-identification after key erasure; special categories in CVs | R09, R07 |
| Art. 15 «Libertad profesional y derecho a trabajar» (freedom to choose an occupation and right to work) | Art. 15(1), right to work: access to employment is the right affected by screening. A low rank keeps a candidate out of the process without a real human assessment | R02, R10, R11 |
| Art. 47 «Derecho a la tutela judicial efectiva y a un juez imparcial» (effective remedy and fair trial) | The candidate does not know the system was used, cannot get an explanation, or cannot contest the result | R04, R10, R13 |
| Art. 27 «Derecho a la información y consulta de los trabajadores en la empresa» (workers' right to information and consultation within the undertaking); ET art. 64.4.d (`ET`); AI Act Art. 26(7) (`AIA-CONS`) | Works council and staff not informed before use | R05 |

**Nationality (Art. 21(2), `CFR`):** Art. 21(2) prohibits discrimination on grounds of nationality within the scope of application of the Treaties, so it mainly protects EU citizens. For the non-EU group in the bias examination ([`datasheet.md`](datasheet.md) 1.5), the more direct ground may be ethnic or social origin under Art. 21(1). Author's reading; confirm with Legal.

### 5.5 Human oversight

Recruiters with the competence and authority to override (Art. 26(2), `AIA-CONS`); training on automation bias; typed approval and override events sealed and linked to the decision by `trace_id`. Until oversight metrics exist, a second reviewer checks a random sample of shortlists each month, reported in aggregate (R02, `risk-register-soa.md`).

### 5.6 Measures if the risks materialise

- **Complaints:** a channel for candidates to ask for human review, give their view and contest a result (Charter Art. 47, `CFR`; Art. 86, `AIA-CONS`; [`ai-policy.md`](ai-policy.md) P-15); a channel for recruiters and others to raise concerns (A.3.3, A.8.3).
- **Internal governance:** risk owners and acceptance rules as in `risk-register-soa.md` B.3; the AI governance lead can suspend use; the system can be stopped (Art. 14(4)(e), `AIA-CONS`; ORG.3).
- **Incidents:** serious incidents handled under the incident procedure (Art. 26(5) ⚠️ TO VERIFY; Art. 73, `AIA-CONS`; R13).
- **Correction:** affected candidates re-assessed by a recruiter without the ranking.

---

## 6. Risks and measures (Art. 35(7)(c)–(d))

Ratings, treatments, controls and owners are in [`risk-register-soa.md`](risk-register-soa.md) Part B; this table adds only the data-protection and fundamental-rights view, and the residual ratings are the register's. Rights are named in short; their Charter articles are in §5.4 (non-discrimination: Art. 21; private life: Art. 7; data protection: Art. 8; access to work: Art. 15; effective remedy: Art. 47; information and consultation of workers: Art. 27; `CFR`).

| Risk | Rights affected | Main measures (detail in the register) | Residual (B.3) |
|---|---|---|---|
| R01 Bias in the ranking | Non-discrimination; access to work | Supplier bias-examination results per version; outcome review; complaints channel | Medium |
| R02 Rubber-stamp oversight | Access to work; data protection (Art. 22) | Oversight roles and training; monthly second-reviewer sample until oversight metrics exist | **High** |
| R03 Emotion inference | Data protection; private life | Excluded in contract and policy; feature gate before deployment | Medium |
| R04 Candidates not informed | Data protection (Art. 13, 14); effective remedy | Candidate notice; AI disclosure in chat; notice versions sealed | Low |
| R05 Workers not informed | Information and consultation of workers | Dated information to the works council before go-live | Low |
| R06 Insufficient instructions | Access to work (indirect) | Instructions per version checked before go-live | Low |
| R07 Input data quality, incl. special categories in CVs | Non-discrimination; data protection | Checks on job requirements, ATS mapping and CV parsing; fields the ranking does not need, such as photos and cover letters (free text, see [`ai-policy.md`](ai-policy.md) P-06), are removed before the CV reaches the model | Low |
| R08 Logs not kept ≥ 6 months | Effective remedy | Retention period in the employer's policy | Low |
| R09 Personal data in logs, re-identification | Data protection; private life | Pseudonym format; reason codes; SDK buffer in the erasure procedure; erase the key, not the chain; no join with HR data. Anonymity after key erasure ⚠️ TO VERIFY per deployment | Medium |
| R10 Solely automated decision | Data protection (Art. 22); effective remedy | No rejection without a recruiter decision; Art. 22(3) routes provided | Medium |
| R11 Performance drift | Non-discrimination; access to work | Periodic outcome review; monitoring information from TalentFlow | Medium |
| R12 Provider-role shift | — (accountability) | No own name; Legal review of modifications | Medium |
| R13 Serious incident not reported | Effective remedy | Incident procedure; incident events sealed | Medium |

---

## 7. Consultation and residual risk

- **DPO (Art. 35(2), `GDPR`):** advice to be sought on this draft, in particular on the legal basis for candidate data, R02 and Art. 36.
- **Works council (`ET`):** information on the parameters, rules and instructions of the screening system under ET art. 64.4.d; for the recruiter oversight records, the closest provision is art. 64.5.f (prior report on systems of work organisation and control). Author's reading, as in [`hr-screening-agent.md`](hr-screening-agent.md) §2; confirm with Legal. Also Art. 26(7) (`AIA-CONS`), which provides that the information is given, where applicable, in accordance with Union and national rules and procedures and practice on informing workers.
- **Views of data subjects (Art. 35(9), `GDPR`):** where appropriate, seek candidates' views, for example by testing the candidate notice and the complaints route.
- **Residual risk:** medium overall, with **R02 high** until oversight metrics exist (register B.3).
- **Art. 36 prior consultation:** needed when the DPIA shows a high risk that the controller's measures do not reduce (as in `dpia.md`). Under B.3, R02 needs top-management approval for go-live; **that approval does not replace Art. 36.** If the DPO finds that R02 stays high after the compensating control, the employer consults the supervisory authority before go-live. Author's reading; confirm with Legal. Charter Art. 8(3) (compliance with data-protection rules is subject to control by an independent authority, `CFR`) is the basis for this point.

---

## 8. Key points

- **DPIA required:** scoring and ranking people, vulnerable data subjects and innovative technology — three WP248 criteria, and Art. 35(3)(a) likely on its own.
- **FRIA voluntary but useful:** Art. 27(1) does not cover this employer; Art. 27(4) lets one document serve both.
- **The real risk is the human:** R02 (rubber-stamp oversight) is the only high residual risk, and it drives both B.3 approval and the Art. 36 question.
- **Erase the key, not the chain** — and do not assume the records become anonymous.

---

## Sources (IDs from `references.md`)

- `GDPR` — Regulation (EU) 2016/679, Art. 6, 13, 14, 15, 17, 22, 28, 35, 36, 88; `GDPR-R26` — Recital 26 (⚠️ TO VERIFY against EUR-Lex).
- `WP248` — Article 29 Working Party, Guidelines on DPIA (WP248 rev.01), endorsed by the EDPB.
- `AEPD-LIST` — AEPD list of processing requiring a DPIA (Art. 35(4)); criteria 3, 8, 9, 10 checked; others ⚠️ TO VERIFY.
- `AIA-CONS` — Regulation (EU) 2024/1689 (AI Act), consolidated version of 27/07/2026: Art. 5(1)(f), 14(4)(e), 26(2), 26(6), 26(7), 26(11), 27(1) scope and (a)–(f), 27(4), 73, 86(1)–(3) and Annex III point 4(a) as checked; other articles' status as in [`hr-screening-agent.md`](hr-screening-agent.md) §7. `OMNIBUS` — Regulation (EU) 2026/1744.
- `GL-PROHIB` — Commission guidelines on prohibited AI practices (ES), section 7.2.2, para 254 (non-binding).
- `ET` — Estatuto de los Trabajadores, art. 64.4.d, 64.5.f. `LOPDGDD` — Ley Orgánica 3/2018, art. 87.
- `CFR` — Charter of Fundamental Rights of the European Union (ES), Art. 7, 8, 15, 21, 27, 47 (verified by author on 2026-12-30).
- Related project docs: [`hr-screening-agent.md`](hr-screening-agent.md) v0.3.2; [`risk-register-soa.md`](risk-register-soa.md) v0.1.3; [`datasheet.md`](datasheet.md) v0.1.1; [`dpia.md`](../02-energy-use-case/dpia.md) v0.5 (structure and method).

## Change log

- v0.1.3 (2026-12-30, B19 part 3): FRIA rights numbered with their Charter articles and official Spanish titles (Art. 7, 8, 15, 21, 27, 47; `CFR`, verified by author on 2026-12-30); Art. 21(1) grounds linked to the bias examination and the parsing test, Art. 21(2) nationality as author's reading, Art. 8(2) and 8(3), Art. 15(1) and Art. 47 added; Art. 27 cited with ET art. 64.4.d and AI Act Art. 26(7) for information and consultation of workers.
- v0.1.2 (2026-12-30, B19 part 2): Annex III point 4(a) and Art. 86(1)–(3) marked as verified by the author on 2026-12-30 (`AIA-CONS`); precisions on Art. 26(7), 26(11) and 86 taken from the text; coverage of candidates under Art. 5(1)(f) cited to `GL-PROHIB`; AEPD guidance and Charter articles still open.
- v0.1.1 (2026-12-29, B19 part 1): Art. 5(1)(f), 26(7), 26(11) and 27(1)(a)–(f) marked as verified by the author on 2026-12-28 (`AIA-CONS`); legal basis for candidate data recorded as the author's reasoning, to confirm with Legal (AEPD guidance URL ⚠️ TO VERIFY); Charter articles still open.
- 2026-12-26 (T3.8): R07 row adds cover letters to the fields removed before the model, as in the register and the policy.
- v0.1 (2026-12-26, T3.5): first draft — DPIA screening (Art. 35(3), WP248, AEPD list), description, necessity and proportionality, voluntary FRIA (Art. 27(1) scope, Art. 27(4) link), risks linked to R01–R13, consultation and Art. 36.
