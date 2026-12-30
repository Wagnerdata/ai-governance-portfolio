# Datasheet — TalentFlow screening model (provider declaration and employer review)

Last updated: 2026-12-30

**Fictitious case:** the employer, TalentFlow, its model, its datasets and every figure in this document are invented for illustration. No real company, dataset or person. **All figures are illustrative.**

**Status:** draft v0.1.1 · **Owner:** Wagner Campos
**Nature of this document:** technical interpretation, not legal advice. It claims no compliance with any regulation or standard.

Part 1 is what TalentFlow (provider) declares. Part 2 is the employer's own input data. Part 3 is the employer's review of Part 1 under the supplier evidence check ([`risk-register-soa.md`](risk-register-soa.md) Part C, step 3). Related: [`hr-screening-agent.md`](hr-screening-agent.md) v0.3, [`impact-assessment.md`](impact-assessment.md) v0.1, [`ai-policy.md`](ai-policy.md) v0.1. All AI Act references are to the consolidated version of 27/07/2026 (`AIA-CONS`).

---

## Part 1 — Provider declaration (fictitious)

Data governance is the provider's duty under Art. 10 ⚠️ TO VERIFY (`AIA-CONS`); for Annex III systems it applies from 2 December 2027 (Art. 113, point (c)(i), `AIA-CONS`). The headings follow the data-governance elements of Art. 10(2)–(3) ⚠️ TO VERIFY (only Art. 10(2)(f)–(g) are cited in [`hr-screening-agent.md`](hr-screening-agent.md), and they are not yet checked in `AIA-CONS`).

### 1.1 Model and intended purpose

| Item | Declaration |
|---|---|
| Model | TalentFlow ranking model, version 2.3 (illustrative) |
| Intended purpose | Score and rank applications against the requirements of a vacancy, to support a recruiter who decides each shortlist. Not for any other HR decision; no emotion inference |
| Output | Score band (A–D) and reason codes from a closed list per candidate (illustrative) |

### 1.2 Training-data sources and collection

| Source | Content | Collection period | How obtained |
|---|---|---|---|
| S1 | Applications and recruiter shortlisting outcomes from TalentFlow's pilot customers, about 180,000 applications for 2,400 vacancies (illustrative) | 2020–2024 (illustrative) | Under the pilot contracts with those customers; the provider states that candidates were informed by each customer |
| S2 | Set of CVs bought from a data supplier, about 40,000 CVs, used for parsing and skills extraction only (illustrative) | Not stated | Bought from a data supplier; the provider says the CVs are anonymised, without further detail |

### 1.3 Preparation

- **Cleaning:** duplicate applications and incomplete CVs removed; job titles normalised to a skills taxonomy (illustrative).
- **Labelling:** the target label is "shortlisted by a recruiter" in S1. S2 has no outcome labels.
- **Feature selection:** work experience (roles and durations), education level and field, skills, languages, certifications, match with the vacancy requirements.
- **Features excluded because they stand for protected characteristics, or are close proxies:** name, photo, date of birth, gender, nationality, marital status, address and postcode, graduation year (age proxy).

### 1.4 Assumptions and known limits

- Past shortlisting decisions are a good enough signal of fit. **Limit:** they can carry the bias of the recruiters who made them.
- **Under-represented vacancy types:** senior management and roles that need trade certificates are less than 3 % of S1 (illustrative); ranking quality is lower there.
- **Under-represented CVs:** CVs with foreign qualifications and CVs in languages other than Spanish and English are less than 5 % of S1 (illustrative).
- Long career breaks are kept as a feature (duration of experience) and can lower scores; the provider caps their effect (illustrative).

### 1.5 Bias examination and measures

| Item | Declaration |
|---|---|
| Method | Selection-rate ratio between groups on a held-out test set: share of candidates ranked in bands A–B in each group, divided by the share in the reference group (illustrative method) |
| Groups examined | Gender; age band (under 30, 30–49, 50 and over); nationality (Spanish / other EU / non-EU) |
| Results (illustrative) | Gender: 0.94 (women vs men). Age: 0.91 (30–49 vs under 30), **0.78 (50 and over vs under 30)**. Nationality: 0.92 (other EU), **0.81 (non-EU)** |
| Measures taken | Graduation year removed (age proxy); training sample re-weighted by age band; career-break effect capped. Age 50+ after the measures: 0.86 (illustrative) |
| Groups not examined | Disability, and racial or ethnic origin: the provider holds no data on them |

Processing special categories of personal data to detect and correct bias is governed by a specific AI Act provision ⚠️ TO VERIFY (article and its wording after Reg. (EU) 2026/1744 not checked in `AIA-CONS`). The provider does not claim to have relied on it.

### 1.6 Data gaps

- No data on disability or racial or ethnic origin (see 1.5).
- S2: collection period not stated.
- Few examples for the vacancy types and CVs listed in 1.4.

### 1.7 Retention on the provider's side

- S1 and S2 are kept for 5 years after the model version is retired, for audit (illustrative).
- The employer's candidate data are not used for training unless the contract and the DPIA allow it ([`ai-policy.md`](ai-policy.md) P-19).

---

## Part 2 — Employer's input data

The employer must check that input data under its control are relevant and sufficiently representative (Art. 26(4) ⚠️ TO VERIFY, `AIA-CONS`; [`ai-policy.md`](ai-policy.md) P-16; R07).

### 2.1 ATS fields sent to the model

Pseudonymous candidate reference and vacancy reference; work experience (roles and durations); education level and field; skills; languages; certifications; vacancy requirements.

### 2.2 Fields removed before the model

Name, contact data, photo, date of birth, gender, nationality, marital status, address and postcode, graduation year, cover letter (free text). The list matches the provider's excluded features (1.3), plus the cover letter (P-06, no free text about people).

### 2.3 Mapping and parsing tests (illustrative)

| Test | Result (illustrative) | Finding |
|---|---|---|
| Removed fields do not reach the model | 200 synthetic CVs: 0 removed fields passed | Pass |
| Field mapping ATS → model | 200 synthetic CVs: 98 % of fields mapped correctly | Pass; errors were in certification names |
| Parsing of CVs with foreign qualifications | 50 synthetic CVs: education level correct in 82 % | **Fail**: below the employer's acceptance criterion of 95 % (illustrative). Relates to the ground "language" in Charter Art. 21(1) (`CFR`): possible indirect discrimination (author's reading; R01, R07) |

### 2.4 Retention

Logs under the employer's control are kept for at least six months, with the exact period in the retention schedule ([`ai-policy.md`](ai-policy.md) P-17; Art. 26(6), `AIA-CONS`). Erasure: erase the key in the ATS, not the chain, including the client-side SDK buffer (P-18). ATS data: per the employer's retention schedule (open point).

---

## Part 3 — Employer's review (supplier evidence check, step 3)

Reviewed by the AI governance lead, with the DPO for the data-protection points (illustrative date: 2026-12-26).

### 3.1 Received vs requested

| Control | Requested | Received | Finding |
|---|---|---|---|
| A.6.2.3 | Model card or AI bill of materials per version; change/version notices | Model card for version 2.3; change-notice process described | **Version mismatch to check:** the acceptance-test decision events sealed in AuraComply carry model version 2.3.1, not 2.3 (illustrative) |
| A.7.2 | Description of training data; bias-examination results per model version | 1.2, 1.5 | **Partial:** no results for disability or racial or ethnic origin; age 50+ and non-EU nationality below the employer's acceptance criterion of 0.80 before measures; non-EU has no after-measures result |
| A.7.3 | Sources and the basis on which they were obtained | 1.2 | **Partial:** S2 basis described only as "bought, anonymised" |
| A.7.4 | Data-quality checks on training data | 1.3, 1.4 | Received; limits stated |
| A.7.5 | Dataset names and versions per model version | S1 and S2 named | **Partial:** S2 collection period not stated; dataset versions tied to 2.3, not 2.3.1 |
| A.7.6 | Preparation steps | 1.3 | Received; protected characteristics and graduation year excluded |
| A.7.4, A.7.6 (employer) | Input-data tests | 2.3 | **Fail** on foreign qualifications |

**Grounds of discrimination (Charter Art. 21 «No discriminación», `CFR`, verified by author on 2026-12-30).** Art. 21(1) lists among the grounds sex, ethnic or social origin, language, disability and age. The bias examination (1.5) covers gender and age band, including 50 and over; disability and ethnic origin are not examined (C4); language relates to the parsing test (2.3). Nationality: Art. 21(2) prohibits discrimination on grounds of nationality within the scope of application of the Treaties and mainly protects EU citizens; for the non-EU group the more direct ground may be ethnic or social origin under Art. 21(1). Author's reading; confirm with Legal.

### 3.2 Decision

**Accepted with conditions.** Go-live is blocked until conditions C1–C3 are met (supplier evidence check, step 5). C4 and C5 are dated follow-ups. R01 stays medium (residual accepted by the AI governance lead with a review date, B.3) only if C4 and C5 are met on time; otherwise R01 is re-rated.

| ID | Condition | Owner | Due (illustrative) |
|---|---|---|---|
| C1 | TalentFlow confirms which model version is deployed and delivers the model card and dataset versions for it | Procurement / vendor manager | Before go-live |
| C2 | TalentFlow states the S2 collection period and the basis on which S2 was obtained, and confirms whether S2 is anonymous; the DPO reviews it | DPO | Before go-live |
| C3 | Parsing of foreign qualifications reaches the 95 % criterion; re-test with new synthetic CVs | ATS system owner | Before go-live |
| C4 | TalentFlow delivers the non-EU after-measures result, and a plan for groups not examined (disability, racial or ethnic origin; grounds in Charter Art. 21(1), `CFR`), stating whether it relies on the AI Act provision on special categories for bias detection ⚠️ TO VERIFY | AI governance lead | 2027-03-31 |
| C5 | Outcome review by age band and nationality after the first three months of use, until C4 results are available | Head of Talent Acquisition | Three months after go-live |

### 3.3 Open points

- Art. 10(2)–(3) elements: ⚠️ TO VERIFY against `AIA-CONS`.
- Special categories for bias detection: provision and wording ⚠️ TO VERIFY.
- ATS data retention period: set in the employer's retention schedule.

---

## Sources (IDs from `references.md`)

- `AIA-CONS` — Regulation (EU) 2024/1689 (AI Act), consolidated version of 27/07/2026: Art. 10 ⚠️ TO VERIFY; Art. 26(4) ⚠️ TO VERIFY; Art. 26(6) and Art. 113(c)(i) as checked. Status as in [`hr-screening-agent.md`](hr-screening-agent.md) §7.
- `CFR` — Charter of Fundamental Rights of the European Union (ES), Art. 21 (verified by author on 2026-12-30).
- Related project docs: [`risk-register-soa.md`](risk-register-soa.md) v0.1 (A.6.2.3, A.7.2–A.7.6, supplier evidence check, B.3); [`ai-policy.md`](ai-policy.md) v0.1 (P-06, P-16–P-19); [`impact-assessment.md`](impact-assessment.md) v0.1.

## Change log

- v0.1.1 (2026-12-30, B19 part 3): Charter Art. 21 (`CFR`, verified by author on 2026-12-30) linked to the bias examination (age 50+ examined), condition C4 (disability and origin not examined) and the parsing test (language; possible indirect discrimination, author's reading); Art. 21(2) nationality as author's reading.
- v0.1 (2026-12-26, T3.7): first draft — provider declaration (fictitious, illustrative figures), employer's input data and tests, employer's review with decision "accepted with conditions" (C1–C5).
