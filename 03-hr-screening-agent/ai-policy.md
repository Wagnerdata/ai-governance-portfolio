# AI policy — use of TalentFlow in recruitment

Last updated: 2026-12-30

**Fictitious case:** the employer, TalentFlow, its system and the scenario are invented for illustration. No real company or data.

**Status:** draft v0.1.3, not yet approved · **Owner:** Wagner Campos
**Nature of this document:** technical interpretation, not legal advice. It claims no compliance with any regulation or standard.

Background: [`hr-screening-agent.md`](hr-screening-agent.md) v0.3.1 (legal analysis), [`risk-register-soa.md`](risk-register-soa.md) v0.1.1 (risks R01–R13, controls), [`impact-assessment.md`](impact-assessment.md) v0.1.1 (DPIA and voluntary FRIA). All AI Act references are to the consolidated version of 27/07/2026 (`AIA-CONS`).

---

## 1. Purpose and scope

This policy sets the rules for using TalentFlow's recruiting assistant to screen candidates. It applies to everyone who uses, oversees, configures or buys the system: recruiters, hiring managers, HR, IT and the roles in §2. It does not cover any other use of AI.

## 2. Roles

| Role | Responsible for |
|---|---|
| Top management | Approves this policy, and go-live while a high residual risk remains |
| AI governance lead | Runs this policy; approves deployments; suspends use if needed; accepts medium risks |
| Head of Talent Acquisition | The recruitment process, recruiter oversight and candidate information |
| Recruiters | Review every shortlist and decide |
| DPO | Advises on the DPIA, data protection and erasure |
| Labour relations manager | Informs the works council and staff |
| ATS system owner | Input data, the ATS connector and the pseudonym key |
| Procurement / vendor manager | The TalentFlow contract and the supplier evidence check |
| Legal | Provider-role questions and legal interpretation |

## 3. Rules

The source of each rule (legal reference, SoA control and risk) is in the [Traceability](#traceability) annex.

### Permitted and prohibited use

| ID | Rule | Owner |
|---|---|---|
| P-01 | You **must** use TalentFlow only to screen and rank applications, schedule interviews and send status messages, as described in TalentFlow's instructions for use. | Head of Talent Acquisition |
| P-02 | You **must not** use the system, its scores or its logs for any other HR decision. | AI governance lead |
| P-03 | You **must not** infer candidates' or staff's emotions, or enable any feature that does (e.g. video analysis). | AI governance lead |
| P-04 | You **must not** reject a candidate without a recruiter's decision. | Head of Talent Acquisition |
| P-05 | You **must not** use the logs or oversight data to evaluate recruiters' performance. | AI governance lead |
| P-06 | You **must not** write free text about people in the system, or join the pseudonym key with other HR data. Use the reason codes, and the documented pseudonymous format for reviewer references. | DPO |
| P-07 | You **must not** put the employer's name or trademark on the system, modify it substantially or use it for a new purpose without Legal's approval. | Legal |
| P-08 | You **must not** use a new TalentFlow version or feature before the AI governance lead has approved its deployment. | AI governance lead |

### Human oversight

| ID | Rule | Owner |
|---|---|---|
| P-09 | Only named, trained recruiters with the authority to change or reject a shortlist **may** review it. Before deciding, recruiters **must** also review the reason codes of a sample of candidates who were not shortlisted. Oversight metrics (override rate, time to decision) **must** be reported in aggregate only, never per person. | Head of Talent Acquisition |
| P-10 | While R02 is rated high, a second reviewer **must** check a random sample of shortlists each month. Results are reported in aggregate and are not used to evaluate recruiters. | Head of Talent Acquisition |
| P-11 | The AI governance lead **may** suspend use at any time. The stop function **must** be tested before go-live and periodically. | AI governance lead |

### Information

| ID | Rule | Owner |
|---|---|---|
| P-12 | Candidates **must** be told before screening that the system is used, and the chat **must** say that it is an AI system. | Head of Talent Acquisition |
| P-13 | The works council and staff **must** be informed before use. The notice is dated and sealed. | Labour relations manager |
| P-14 | The DPIA **must** be approved before go-live and updated on each change. If the DPO finds that a high risk remains, the supervisory authority **must** be consulted before go-live; top-management approval does not replace this. | DPO |
| P-15 | Candidates **must** be able to ask for human review, give their view and contest a result, and to get an explanation on request. | Head of Talent Acquisition |

### Data

| ID | Rule | Owner |
|---|---|---|
| P-16 | Input data (job requirements, ATS fields, CV parsing) **must** be checked before each vacancy goes live. Fields the ranking does not need, such as photos and cover letters (free text, see P-06), **must** be removed before the CV reaches the model. | ATS system owner |
| P-17 | Logs under the employer's control **must** be kept for at least six months. The exact period is set in the employer's retention schedule. | AI governance lead |
| P-18 | To erase a person's data, erase the key in the ATS, not the chain, and erase their entries in the client-side SDK buffer and its backups. Do not assume the records are then anonymous. | DPO |
| P-19 | TalentFlow **must not** use candidate data from the ATS to enhance its model unless the contract and the DPIA allow it. | DPO |

### Incidents

| ID | Rule | Owner |
|---|---|---|
| P-20 | You **must** report any suspected incident, malfunction or bias to the AI governance lead at once. Serious incidents **must** be handled under the incident procedure, within its deadlines. | AI governance lead |

### Suppliers

| ID | Rule | Owner |
|---|---|---|
| P-21 | The supplier evidence check **must** be passed before each go-live or new TalentFlow version. | Procurement / vendor manager |

### AI literacy

| ID | Rule | Owner |
|---|---|---|
| P-22 | The employer **must** take measures to support the AI literacy of staff who use or oversee the system: training before access and on each new version. No specific level must be guaranteed. | AI governance lead |

## 4. Breaches and exceptions

- **Breaches:** report them to the AI governance lead, who decides on corrective action with the rule's owner. Consequences follow the employer's existing HR rules.
- **Exceptions:** request them in writing from the AI governance lead. The AI governance lead decides together with the DPO for data rules and with Legal for legal rules. Every exception is documented, has an end date no later than the next policy review, and is sealed in AuraComply.
- **No exceptions** to P-03 (emotion inference), P-04 (rejection without a recruiter decision) or P-14 (DPIA and prior consultation).

## 5. Approval and review

- Approved by top management.
- Reviewed every year, and on each new TalentFlow version or change in the law (A.2.4).
- Each approved version is sealed in AuraComply (hash + date), so the version in force on any date can be proved.

---

## Traceability

One row per rule. Legal references and their status are as in [`hr-screening-agent.md`](hr-screening-agent.md) §7; controls and risks are in [`risk-register-soa.md`](risk-register-soa.md). "—" means an internal rule with no legal reference.

| Rule | Legal reference (status) | SoA control | Risk |
|---|---|---|---|
| P-01 | Art. 26(1) ⚠️ TO VERIFY; Art. 13 ⚠️ TO VERIFY (`AIA-CONS`) | A.9.4 | R06 |
| P-02 | Art. 25(1) ⚠️ TO VERIFY (`AIA-CONS`) | A.9.4 | R12 |
| P-03 | Art. 5(1)(f) (`AIA-CONS`); covers candidates during selection and recruitment according to the Commission guidelines (non-binding; authoritative interpretation: CJEU) (`GL-PROHIB`, section 7.2.2, para 254) | A.2.2, A.9.4 | R03 |
| P-04 | GDPR Art. 22 (`GDPR`) | A.9.2, ORG.2 | R10 |
| P-05 | — | A.9.2 | R02, R09 |
| P-06 | GDPR Recital 26 (`GDPR-R26`, ⚠️ TO VERIFY against EUR-Lex) | A.2.2, A.4.6 | R09 |
| P-07 | Art. 25(1) ⚠️ TO VERIFY (`AIA-CONS`) | A.10.2 | R12 |
| P-08 | — | A.6.2.5 | R03, R06, R12 |
| P-09 | Art. 26(2) (`AIA-CONS`); Art. 14(4)(d) ⚠️ TO VERIFY; non-shortlisted sample: — ([`human-oversight-procedure.md`](human-oversight-procedure.md) §2, step 2) | A.3.2, A.4.6, A.9.2, A.9.3 | R01, R02 |
| P-10 | — (`risk-register-soa.md` B.3) | A.9.2 | R02 |
| P-11 | Art. 14(4)(e) (`AIA-CONS`) | ORG.3 | R13 |
| P-12 | Art. 26(11); Art. 50(1) (`AIA-CONS`); GDPR Art. 13, 14 (`GDPR`) | A.8.2 | R04 |
| P-13 | Art. 26(7) (`AIA-CONS`); ET art. 64.4.d for the screening system, 64.5.f for the recruiter oversight records — author's reading, confirm with Legal (`ET`) | A.8.5 | R05 |
| P-14 | GDPR Art. 35, 36 (`GDPR`); Art. 26(9) ⚠️ TO VERIFY (`AIA-CONS`) | A.5.2, A.5.3 | R02, R09, R10 |
| P-15 | GDPR Art. 22 (`GDPR`); Art. 86(1) (`AIA-CONS`; subsidiary right, 86(3)); Charter Art. 47 (`CFR`) | A.8.3, A.3.3 | R10 |
| P-16 | Art. 26(4) ⚠️ TO VERIFY (`AIA-CONS`); cover letters: as P-06 | A.7.4, A.7.6 | R07, R09 |
| P-17 | Art. 26(6) (`AIA-CONS`) | A.6.2.8 | R08 |
| P-18 | GDPR Art. 17 (`GDPR`); Recital 26 (`GDPR-R26`, ⚠️ TO VERIFY against EUR-Lex); anonymity after key erasure ⚠️ TO VERIFY per deployment | A.6.2.8 | R09 |
| P-19 | — | A.7.2 | R09 |
| P-20 | Art. 26(5) ⚠️ TO VERIFY; Art. 73 (`AIA-CONS`) | A.3.3, A.8.4 | R01, R13 |
| P-21 | — (`risk-register-soa.md` Part C, steps 1–5) | A.10.3 | R01, R06, R11 |
| P-22 | Art. 4(1) (`AIA-CONS`) | A.4.6 | R02 |

## Sources (IDs from `references.md`)

- `AIA-CONS` — Regulation (EU) 2024/1689 (AI Act), consolidated version of 27/07/2026. Status of each article as in [`hr-screening-agent.md`](hr-screening-agent.md) §7.
- `CFR` — Charter of Fundamental Rights of the European Union (ES), Art. 47 (verified by author on 2026-12-30).
- `GDPR` — Regulation (EU) 2016/679, Art. 13, 14, 17, 22, 35, 36; `GDPR-R26` — Recital 26 (⚠️ TO VERIFY against EUR-Lex).
- `GL-PROHIB` — Commission guidelines on prohibited AI practices (ES), section 7.2.2, para 254 (non-binding).
- `ET` — Estatuto de los Trabajadores, art. 64.4.d, 64.5.f.
- Related project docs: [`hr-screening-agent.md`](hr-screening-agent.md) v0.3.2; [`risk-register-soa.md`](risk-register-soa.md) v0.1.3; [`impact-assessment.md`](impact-assessment.md) v0.1.3.

## Change log

- v0.1.3 (2026-12-30, B19 part 3): Traceability annex — P-15 cites Charter Art. 47 (`CFR`, verified by author on 2026-12-30) together with AI Act Art. 86.
- v0.1.2 (2026-12-30, B19 part 2): Traceability annex — P-03 cites `GL-PROHIB` (para 254) for coverage of candidates; P-15 cites Art. 86(1) as verified by the author on 2026-12-30 (`AIA-CONS`).
- v0.1.1 (2026-12-29, B19 part 1): Traceability annex — P-03, P-12 and P-13 cite Art. 5(1)(f), 26(7), 26(11) and 50(1) as verified by the author on 2026-12-28 (`AIA-CONS`); coverage of candidates stays ⚠️ TO VERIFY.
- v0.1 (2026-12-26, T3.6): first draft — scope, roles, 22 rules (staff tables: ID, rule, owner); Traceability annex with one row per rule (legal reference and status, SoA control, risk); breaches and exceptions; approval and review.
