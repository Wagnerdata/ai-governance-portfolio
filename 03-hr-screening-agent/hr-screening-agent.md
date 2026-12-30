# Use case: an agentic candidate-screening system — what the EU AI Act asks for, and what AuraComply can evidence

Last updated: 2026-12-30

**Fictitious case:** TalentFlow, its system and the scenario below are invented for illustration.

**Status:** draft v0.3.3 · **Date of source check:** 2026-12-26; author verification 2026-12-28 and 2026-12-30 (status of each claim in §7; kernel facts aligned with v0.6.0, commit `1c6c37b`, as described in `dpia.md` v0.5) · **Owner:** Wagner Campos
**Nature of this document:** technical interpretation, not legal advice. AuraComply is not certified against any framework, and using it does not make an organisation compliant.

**Why this document exists:** AuraComply's reference case is energy (`docs/use-cases/energy-nis2.md`). The kernel itself is sector-agnostic. This note applies it to a second, very different domain — HR — to show that the same evidence layer serves any high-risk AI use, and to work through the AI Act obligations that apply to employment.

All AI Act references are to the consolidated version of 27/07/2026 (`AIA-CONS`), as amended by Reg. (EU) 2026/1744 (`OMNIBUS`).

---

## 1. Scenario (fictitious)

**TalentFlow** (fictitious vendor) sells an agentic recruiting assistant to large employers in Spain. For each vacancy the agent:

1. reads applications and CVs from the customer's applicant-tracking system (ATS);
2. scores and ranks candidates against the job requirements, and proposes a shortlist with reasons;
3. a **recruiter** reviews the shortlist — approves, changes or rejects it;
4. the agent schedules interviews and sends status messages to candidates, some through a chat interface.

Roles under the AI Act:
- **TalentFlow = provider** (develops the system and places it on the market under its name).
- **The employer = deployer** (uses it under its authority).
- An employer becomes a provider if it puts its name or trademark on the system, makes a substantial modification that keeps it high-risk, or changes its intended purpose so that it becomes high-risk (Art. 25(1)) ⚠️ TO VERIFY. Whether this happens depends on the contract and the customisation; it is escalated to Legal (§6).

---

## 2. Classification

| Question | Answer | Basis |
|---|---|---|
| Is any practice prohibited? | Not as designed. **But:** AI systems that infer emotions of a natural person in the workplace are prohibited, except for medical or safety reasons. "Workplace" also covers candidates during selection and recruitment, according to the Commission guidelines (non-binding; authoritative interpretation: CJEU) (`GL-PROHIB`, section 7.2.2, para 254), which gives as an example that the use of emotion recognition systems during recruitment is prohibited. The design excludes emotion inference either way. | Art. 5(1)(f) (`AIA-CONS`, verified by author on 2026-12-28); applicable since 2 February 2025 (Art. 113(a), `AIA-CONS`); `GL-PROHIB` (verified by author on 2026-12-30) |
| Is it high-risk? | **Yes.** AI systems intended to be used for recruitment or selection — in particular to place targeted job advertisements, to analyse and filter applications and to evaluate candidates — are listed. | **Annex III, point 4(a)**; Art. 6(2) (`AIA-CONS`, both verified by author on 2026-12-30) |
| Can the provider use the "no significant risk" derogation? | **No.** An Annex III system is always high-risk when it performs profiling of natural persons (`AIA-CONS`, Art. 6(3), last subparagraph, unchanged by Reg. (EU) 2026/1744). Ranking candidates on their CV data evaluates personal aspects such as performance at work, which is profiling as defined in GDPR Art. 4(4) (`GDPR`; AI Act Art. 3(52) refers to it ⚠️ TO VERIFY). Treating the ranking as profiling is the author's interpretation. | Art. 6(3), last subparagraph |
| Transparency to candidates who chat with the agent? | Yes. The provider must design the system so that people are informed they are interacting with an AI system, unless this is obvious to a reasonably well-informed, observant and circumspect person in the context of use. | Art. 50(1) (`AIA-CONS`, verified by author on 2026-12-28); applicable since 2 August 2026 (Art. 113, `AIA-CONS`) |
| When do the high-risk obligations apply? | **2 December 2027** for Annex III systems (postponed from 2 August 2026 by Reg. (EU) 2026/1744). | Art. 113, point (c)(i) (`AIA-CONS`) |

**What already applies today, regardless of the postponement:** GDPR Art. 22 (solely automated decisions with legal or similarly significant effects) and Art. 35 (DPIA) (`GDPR`); in Spain, the works council's right to be informed of the parameters, rules and instructions on which algorithms or AI systems are based when they affect decisions that may bear on working conditions, access to and retention of employment, including profiling (Estatuto de los Trabajadores art. 64.4.d, added by RDL 9/2021 and Ley 12/2021, `ET`); Art. 4 AI literacy: take measures to support staff AI literacy; no specific level must be guaranteed (Art. 4(1), `AIA-CONS`); Art. 5 prohibitions; Art. 50.

**ET art. 64.4.d vs 64.5.f.** In the energy case, art. 64.4.d applies only if the records were used for decisions about staff (`dpia.md` §1). Here the system itself ranks candidates for access to employment, so art. 64.4.d applies to the screening system directly. The recruiter oversight events are records of staff actions; for them, as in `dpia.md`, the closest provision is art. 64.5.f (prior report on systems of work organisation and control) (`ET`). Author's reading; confirm with Legal.

Reg. (EU) 2026/1744 also adds new Art. 5 prohibitions: Art. 5(1), first subparagraph, points (b bis) and (b ter), and Art. 5(1 bis) and (1 ter) (labels of the Spanish text). They apply from 2 December 2026 (Art. 113(a), `AIA-CONS`). Their content, as read in `AIA-CONS` (ES; verified by author on 2026-12-30): point (b bis) covers AI systems that generate or manipulate realistic images, video or audio of the intimate parts of an identifiable natural person, or of an identifiable person taking part in sexually explicit activities, without that person's consent; point (b ter) covers AI systems that generate or manipulate material or performances within the meaning of Art. 2(c) and (e) of Directive 2011/93/EU; Art. 5(1 bis) limits when placing on the market, putting into service and use are prohibited; Art. 5(1 ter) excludes manipulation that does not increase the exposure of an intimate part or change the nature of the sexually explicit activity shown. They are not relevant to this system.

---

## 3. Obligations and the evidence each one needs

### 3.1 Provider (TalentFlow)

| Obligation | What an auditor would ask to see | AuraComply | Level |
|---|---|---|---|
| Risk management system (Art. 9) | Risk register, treatment, testing plan | Seal each approved version (hash + date) | R |
| Data and data governance: examination for possible biases (Art. 10(2)(f)) and measures to detect, prevent and mitigate them (Art. 10(2)(g)) ⚠️ TO VERIFY | Dataset description, bias examination results | Seal dataset hashes and bias-test results per model version | R |
| Technical documentation (Art. 11, Annex IV) | The document set per version | Seal the set per release | R |
| **Automatic logging capability (Art. 12)** | Logs that allow tracing the system's operation over its lifetime (`AIA-CONS`) | **Core function:** every ranking, shortlist and status message as a hash-chained event, with model version, `product`, `step` and regulatory tags in the hashed payload | **E** |
| Instructions for use (Art. 13) ⚠️ TO VERIFY | Instructions incl. human-oversight measures and log interpretation | — | — |
| **Human oversight by design (Art. 14)** — incl. the ability to disregard, override or reverse the output (14(4)(d)) ⚠️ TO VERIFY and to stop the system (14(4)(e), `AIA-CONS`) | Evidence that overrides and stops actually happen and are recorded | Approve / reject and override as typed oversight steps (`human_oversight_approval/v1`, `human_oversight_override/v1`), sealed and linked to the decision by `trace_id`. Kernel v0.6.0 has no halt or escalate step (mapping doc §9.3) | R → E once oversight metrics exist (see §5) |
| Accuracy, robustness, cybersecurity (Art. 15) | Test results, security measures | Seal test results; signed images and SBOMs for the logging component itself | R |
| Quality management system (Art. 17) | The QMS | — (ISO/IEC 42001 is the natural structure; see `iso42001-nist-mapping.md`. EN 18286:2026 is the harmonised standard cited for Art. 17, `HS-DEC`) | — |
| Keep logs under its control ≥ 6 months (Art. 19(1), `AIA-CONS`) | Retention evidence | Append-only chain: the kernel deletes no chain rows, so the six months are met while storage is kept. The kernel has no retention floor or expiry, and there is no documented expiry policy (roadmap, mapping doc §9.2); the period is the provider's policy | E (partial) |
| Conformity assessment + EU database registration (Art. 43, 49) ⚠️ TO VERIFY | Declaration, registration | — | — |
| Post-market monitoring (Art. 72) ⚠️ TO VERIFY, serious incidents (Art. 73, `AIA-CONS`) | Monitoring plan, incident reports with dates | Incident events sealed. Kernel v0.6.0 has no Art. 73 deadline metric (mapping doc §9.6) | E (partial) for Art. 72; R for Art. 73 |

### 3.2 Deployer (the employer)

| Obligation | What an auditor would ask to see | AuraComply | Level |
|---|---|---|---|
| Use according to the instructions (Art. 26(1)) ⚠️ TO VERIFY | Procedure | — | — |
| **Assign human oversight to competent people (Art. 26(2), `AIA-CONS`)** | Named role, training, and proof that the recruiter actually reviewed | Oversight event with a **pseudonymous** reviewer role ID and the time between proposal and human decision | R |
| Input data relevant and sufficiently representative, where the deployer controls it (Art. 26(4)) ⚠️ TO VERIFY | Data checks | — | — |
| Monitor operation, inform provider, report serious incidents (Art. 26(5)) ⚠️ TO VERIFY | Monitoring records | Incident events sealed; deadline metrics exist for the NIS2 and NCCS profiles, not for AI Act Art. 73 (mapping doc §9.6) | E (partial) |
| **Keep logs ≥ 6 months, to the extent they are under the deployer's control (Art. 26(6), `AIA-CONS`)** | Logs under the deployer's control | Per-tenant chain; the employer can verify it independently (`/verify`, `verify_chain.py`, client receipts). Append-only, with no retention floor or expiry in the kernel: the period is the employer's policy | **E** |
| **Inform workers' representatives and affected workers before use at the workplace (Art. 26(7), `AIA-CONS`)** | Dated notice | Seal the notice (hash + date) so the date is provable | R |
| DPIA using the provider's information under Art. 13 (Art. 26(9) ⚠️ TO VERIFY; GDPR Art. 35, `GDPR`) | DPIA | Seal the approved version | R |
| **Inform candidates that they are subject to the system (Art. 26(11), `AIA-CONS`)** | Notice text and when it was shown | Seal notice version; a "notice shown" event per application if required | R |
| Explanation of an individual decision on request (Art. 86(1), `AIA-CONS`) | Explanation of the AI's role and the main elements of the decision | The sealed decision event (scores, reasons, model version) plus the oversight event are the **record the explanation is built from** — not the explanation itself | R |
| FRIA (Art. 27) | — | **Not required for a private employer**, unless it is a private entity providing public services: Art. 27(1) covers public-law bodies, private entities providing public services, and deployers of Annex III 5(b)–(c) (credit, insurance) (`AIA-CONS`) | — |

Precisions from the text (`AIA-CONS`, ES version; verified by author on 2026-12-30):

- **Art. 26(7):** the information is given, where applicable, in accordance with Union and national rules and procedures and practice on informing workers. This is the article's own basis for channelling it in Spain through ET art. 64.4.d (§2).
- **Art. 26(11):** it applies without prejudice to Art. 50. The deployer's notice to candidates (26(11)) and the provider's design duty to disclose the AI system in the chat (50(1)) are separate duties that add up.
- **Art. 86:** the right in 86(1) applies when the person considers that the decision has an adverse effect on their health, safety or fundamental rights. It does not apply where Union or national law provides exceptions or restrictions (86(2)), and it applies only to the extent the right is not otherwise provided for under Union law (86(3)): it is a subsidiary right. The chapter of Art. 86 and any earlier date of application are not checked here (§7).

---

## 4. Event flow with AuraComply

```
ATS application ──► [1] screening decision event (agent)
                         model version, score band, reasons (codes, not free text),
                         candidate = pseudonymous reference, tags: aiact (Art. 12)
                    ──► [2] shortlist proposal event (agent)
                    ──► [3] human oversight event (recruiter)
                         approve / override / reject, pseudonymous reviewer role,
                         linked to the decision by trace_id
                    ──► [4] candidate notice / status message event
                    ──► (if something goes wrong) incident → report events
```

Design points that matter in HR:

- **Keep direct identifiers out of the chain — by design and policy, not guaranteed by the kernel.** Candidates and recruiters appear only as pseudonymous references; the key that links a reference to a person stays in the ATS. Kernel v0.6.0 does not enforce this (`dpia.md` §5–§6):
  - `find_pii` rejects structural PII (email, IBAN, card number, US SSN, Spanish NIF/NIE, E.164 phone) before anything is written. It is pattern-based, not a guarantee: a name or a free-text description of a person can pass. Measures: reason codes instead of free text; operator training.
  - `approver_ref` is not enforced as a pseudonym: it accepts any string and is only screened by `find_pii`, so a recruiter's name passes. The pseudonymous format is the operator's policy.
  - The SDK does not screen locally. An event the kernel refuses is kept in full on the client side until the controller erases it, so the client-side buffer and its backups belong in the erasure procedure.
- **Erasure: erase the key, not the chain.** Under GDPR Recital 26 (`GDPR-R26`), pseudonymised data are still personal data, so sealed records that carry candidate or recruiter references are in scope of the GDPR. Erasing the key in the ATS does not by itself make the records anonymous: Recital 26 counts all means reasonably likely to be used, including singling out. In HR this risk is higher than in the energy case: there are few candidates per vacancy, and event timestamps together with the data kept in the ATS can re-identify a candidate. ⚠️ TO VERIFY per deployment: anonymity after key erasure. This affects the DPIA, not the design.
- **Reasons as codes, not prose.** Free text is where personal data and bias leak in. Reason codes from a closed list are easier to audit and to explain (Art. 86).
- **Exact step names and tag terms** must come from AuraComply's typed schemas and `config/frameworks/aiact.yaml`; this note does not invent them.

---

## 5. Limits — what AuraComply does not do here

- It **does not detect bias** or measure fairness. Bias examination (Art. 10) and testing (Art. 15) are the provider's work; AuraComply only seals the results.
- It **does not decide what to log**. Choosing events that make the system traceable (Art. 12(2)) is a design decision.
- It **does not prove the review was meaningful**. A recruiter who approves 500 shortlists in 10 minutes still produces 500 valid oversight events. Detecting that needs oversight metrics — **override rate and time to human decision** — which are on the roadmap (mapping doc §9.3), not in the kernel today.
- It **does not write the explanation** (Art. 86) or the worker notices (Art. 26(7), ET 64.4.d); it makes their content and dates provable.
- It **does not guarantee that no personal data enters the chain**. `find_pii` screens structural patterns only, and pseudonymous references are the operator's policy (§4).
- It **does not enforce a retention period**. There is no retention floor or expiry in the kernel (§3.1).

---

## 6. Key points

- **The one-line classification:** recruitment and candidate evaluation = Annex III 4(a) = high-risk; profiling closes the Art. 6(3) door.
- **Provider vs deployer:** the vendor builds logging (Art. 12) and oversight features (Art. 14); the employer keeps the logs (26(6)), staffs the oversight (26(2)), and informs workers and candidates (26(7), 26(11)).
- **FRIA trap:** private employers are not obliged to do a FRIA (unless they provide public services) — but they do need a DPIA (GDPR Art. 35, referenced by Art. 26(9)).
- **Dates after the Omnibus:** prohibitions since Feb 2025; Art. 50 since Aug 2026; Annex III high-risk from 2 Dec 2027. Spanish ET 64.4.d and GDPR Art. 22 apply now.
- **Escalate to Legal:** whether a ranking is a "decision" under GDPR Art. 22 when a human approves it (depends on how meaningful the review is); provider vs deployer role after customer customisation (Art. 25); whether records stay personal data after the key is erased (Recital 26), which changes the DPIA.
- **Erasure:** erase the key, not the chain — but that alone does not make the records anonymous.

---

## 7. Source check

`AIA-CONS` items marked "Sourced" were checked by the author in the browser for folders 01 and 02 (see those documents). EUR-Lex cannot be read automatically, so every other AI Act item stays ⚠️ TO VERIFY until the author checks it in the browser. Items marked "Verified by author on 2026-12-28" were checked by the author in `AIA-CONS` for backlog B19; Art. 113 was read in the Spanish language version of the same consolidated text. Items marked "Verified by author on 2026-12-30" (B19 part 2) were read by the author in the Spanish language version of `AIA-CONS` or, for the Commission guidelines, in the Spanish version of `GL-PROHIB`.

| Claim | Source | Status |
|---|---|---|
| Art. 5(1)(f) emotion inference in the workplace | `AIA-CONS` | Verified by author on 2026-12-28 — base text (▼B), no ►M1 marks in point (f); full text, incl. the exception for medical or safety reasons, re-read by author on 2026-12-30 (ES) |
| Whether Art. 5(1)(f) covers candidates | `GL-PROHIB` (ES), section 7.2.2, para 254, p. 99 | Verified by author on 2026-12-30 — the "workplace" concept applies to candidates during selection and recruitment (power imbalance; intrusiveness already at the hiring stage). Example on the same page: «El uso de sistemas de IA de reconocimiento de emociones durante el proceso de contratación está prohibido.» Guidelines are non-binding; authoritative interpretation: CJEU |
| Art. 5 applies since 2.2.2025 (Art. 113(a)); new Omnibus prohibitions (Art. 5(1) points (b bis), (b ter); Art. 5(1 bis), (1 ter)) from 2.12.2026 | `AIA-CONS` (ES) | Verified by author on 2026-12-28 — Art. 113(a) (►M1): Chapters I–II from 2.2.2025, the new points and paragraphs from 2.12.2026 |
| Content of the new Omnibus prohibitions | `AIA-CONS` (ES) | Verified by author on 2026-12-30 — Art. 5(1) points (b bis), (b ter) and Art. 5(1 bis), (1 ter) read (▼M1). Replaces the secondary source `HOUTHOFF` for this point |
| Annex III point 4(a) | `AIA-CONS` (ES) | Verified by author on 2026-12-30 — wording matches (recruitment or selection, targeted job advertisements, analysing and filtering applications, evaluating candidates); no ▼M1 marks in point 4 (original text) |
| Art. 6(2) | `AIA-CONS` (ES) | Verified by author on 2026-12-30 — Annex III systems are also high-risk; base text (▼B; the ▼M1 marks in Art. 6 are in paragraphs 1 bis–1 quater) |
| Art. 6(3) last subparagraph: profiling is always high-risk | `AIA-CONS` | Sourced (checked for folder 02; unchanged by Reg. (EU) 2026/1744); re-read by author on 2026-12-30 (ES, ▼B) |
| Ranking = profiling (GDPR Art. 4(4); AI Act Art. 3(52)) | `GDPR`; `AIA-CONS` | Author's interpretation; Art. 3(52) ⚠️ TO VERIFY |
| Art. 10(2)(f)–(g), 13, 14(4)(d), 17, 25(1), 43, 49, 72 | `AIA-CONS` | ⚠️ TO VERIFY — not yet checked in `AIA-CONS` |
| Art. 12, 14(4)(e), 19(1), 73 | `AIA-CONS` | Sourced (checked for folders 01 and 02) |
| Art. 26(2), 26(6) | `AIA-CONS` | Sourced (checked for folder 02) |
| Art. 26(7), (11) | `AIA-CONS` | Verified by author on 2026-12-28 (text); no ▼M1 marks (original text), verified by author on 2026-12-30. Precisions in §3.2 (26(7) last part; 26(11) "without prejudice to Article 50") |
| Art. 26(1), (4), (5), (9) | `AIA-CONS` | ⚠️ TO VERIFY — not yet checked in `AIA-CONS` |
| Art. 27(1) scope: private employer not covered unless it provides public services | `AIA-CONS` | Sourced (checked for folder 02). Wording corrected in v0.2: the draft omitted the public-services case |
| Art. 27(1)(a)–(f) FRIA elements | `AIA-CONS` | Verified by author on 2026-12-28 — all six points; no ►M1 marks in 27(1) (►M1 marks are in 27(4)–(5)) |
| Art. 50(1) wording | `AIA-CONS` | Verified by author on 2026-12-28 — incl. the "reasonably well-informed, observant and circumspect person" exception and the criminal-law case. Wording corrected in v0.2: 50(1) is a provider design duty |
| Art. 50 applies from 2.8.2026 | `AIA-CONS` (ES), Art. 113 | Verified by author on 2026-12-28 — general date of application 2.8.2026; Art. 113 makes no exception for Art. 50 |
| Art. 86(1)–(3) explanation | `AIA-CONS` (ES) | Verified by author on 2026-12-30 — 86(1) wording matches, incl. the adverse effect on health, safety or fundamental rights; 86(2) exceptions or restrictions in Union or national law; 86(3) subsidiary right; no ▼M1 marks (original text) |
| Chapter of Art. 86 and any earlier date of application | `AIA-CONS` | ⚠️ TO VERIFY — not checked; no claim is made |
| Annex III high-risk from 2.12.2027 (Art. 113(c)(i)) | `AIA-CONS`; `OMNIBUS` | Sourced (checked for folders 01 and 02); Art. 113(c) (►M1) re-read by author on 2026-12-28 |
| GDPR Art. 4(4), 22, 35 | `GDPR` | Sourced (act verified in browser; text unchanged since 2016) |
| ET art. 64.4.d (screening system) and 64.5.f (recruiter oversight records) | `ET` | Sourced (verified in browser); art. 64.4.d verified by author on 2026-12-28 (literal text in the BOE consolidated text in force). Which provision applies to which records: author's reading, aligned with `dpia.md` §1; confirm with Legal |
| Art. 4(1) AI literacy: take measures to support; no specific level must be guaranteed | `AIA-CONS` | Sourced (wording as in folder 02 `ai-act-classification.md`). v0.3 removes the claim that the Omnibus "softened" Art. 4: no comparison with the earlier text is made here |
| Recital 26: pseudonymised data remain personal data; all means reasonably likely to be used, including singling out | `GDPR-R26` | Verified by author on 2026-11-05 on a secondary site; ⚠️ TO VERIFY against EUR-Lex (as in `dpia.md`) |
| Records anonymous after key erasure | — | ⚠️ TO VERIFY per deployment: depends on vacancy size, timestamps and ATS data |
| Kernel facts: `find_pii` structural only; SDK does not screen locally; `approver_ref` not enforced as a pseudonym; no retention floor or expiry; no halt or escalate step; no Art. 73 deadline metric | `dpia.md` v0.5 §5–§6; `iso42001-nist-mapping.md` §8–§9 (kernel v0.6.0, commit `1c6c37b`) | Aligned in v0.3 (T3.3) |

---

## Sources (accessed 2026-12-26 unless stated; IDs from `references.md`)

- Regulation (EU) 2024/1689 (AI Act), consolidated version of 27/07/2026, ELI http://data.europa.eu/eli/reg/2024/1689/2026-07-27 — https://eur-lex.europa.eu/legal-content/EN/AUTO/?uri=CELEX:02024R1689-20260727 (`AIA-CONS`) — Art. 3(52), 5(1)(f), 6(2), 6(3), 9–19, 25–27, 43, 49, 50, 72, 73, 86, 113; Annex III point 4. Status of each article in §7.
- Regulation (EU) 2026/1744 (Digital Omnibus on AI), ELI http://data.europa.eu/eli/reg/2026/1744/oj (`OMNIBUS`).
- Commission Implementing Decision (EU) 2026/2274 (harmonised standards; EN 18286:2026 for Art. 17) (`HS-DEC`).
- Regulation (EU) 2016/679 (GDPR), Art. 4(4), 22, 35 — https://eur-lex.europa.eu/eli/reg/2016/679/oj (`GDPR`); Recital 26 (`GDPR-R26`: read on privacy-regulation.eu on 2026-11-05, verified by author; ⚠️ TO VERIFY against EUR-Lex).
- European Commission, Guidelines on prohibited artificial intelligence practices established by Regulation (EU) 2024/1689 (AI Act), Spanish version, section 7.2.2, para 254, p. 99 — https://digital-strategy.ec.europa.eu/en/library/commission-publishes-guidelines-prohibited-artificial-intelligence-ai-practices-defined-ai-act (`GL-PROHIB`; read by the author on 2026-12-30). Non-binding.
- Estatuto de los Trabajadores, art. 64.4.d, 64.5.f — BOE consolidated text, https://www.boe.es/buscar/act.php?id=BOE-A-2015-11430 (`ET`).
- Houthoff, *AI Act: transparency obligations and the AI Omnibus Regulation* (1 September 2026), secondary source — https://www.houthoff.com/insights/news/ai-act-transparency-obligations-and-the-ai-omnibus-regulation/ (`HOUTHOFF`) (no longer relied on: the content of the new Art. 5 prohibitions and the Art. 50 date are now checked in `AIA-CONS`).
- Related project docs: `iso42001-nist-mapping.md` (folder 01); `dpia.md` v0.5 and `ai-act-classification.md` (folder 02).

## Change log

- v0.3.3 (2026-12-30, B19 part 4a): Art. 6(2) (▼B), Art. 6(3) last subparagraph and Art. 5(1)(f) full text (re-read), Art. 86 (no ▼M1 marks) and the content of the new Omnibus prohibitions (Art. 5(1)(b bis), (b ter), 5(1 bis), (1 ter)) marked as verified by the author on 2026-12-30 (`AIA-CONS`, ES); `HOUTHOFF` no longer relied on; chapter of Art. 86 stays ⚠️ TO VERIFY.
- v0.3.2 (2026-12-30, B19 part 2): author verification of 2026-12-30 recorded in §7 for Annex III point 4(a), Art. 26(7)/(11) (no ▼M1 marks) and Art. 86(1)–(3) (`AIA-CONS`, ES) and for candidates under Art. 5(1)(f) (`GL-PROHIB`, para 254); §2 and §3.2 updated, with precisions on 26(7), 26(11) and 86 taken from the text; Art. 6(2) and the chapter of Art. 86 stay ⚠️ TO VERIFY.
- v0.3.1 (2026-12-29, B19 part 1): author verification of 2026-12-28 recorded in §7 for Art. 5(1)(f), 26(7), 26(11), 27(1)(a)–(f), 50(1) and Art. 113 (dates of Art. 5, the new Omnibus prohibitions, Art. 50 and Annex III) (`AIA-CONS`) and for ET art. 64.4.d; inline markers removed for these points; ET 64.4.d scope widened (retention of employment, profiling); coverage of candidates under Art. 5(1)(f), content of the new prohibitions, ►M1 marks on Art. 26(7)/(11) and the other §7 items stay ⚠️ TO VERIFY.
- v0.3 (2026-12-26, T3.3): folder-02 lessons applied. Art. 4 worded as in `ai-act-classification.md` (unverified "softened" claim removed); Recital 26 limit added (key erasure ≠ anonymity; singling out; higher risk in HR); ET 64.4.d scope aligned with `dpia.md` and 64.5.f added for the oversight records. Kernel facts aligned with v0.6.0 as described in `dpia.md`: `find_pii` structural only, SDK does not screen locally, `approver_ref` not enforced, no retention floor or expiry. Claims that the kernel guarantees "no personal data in the chain", that a halt step exists, and that Art. 73 has deadline metrics are corrected; oversight link is `trace_id`.
- v0.2 (2026-12-26, T3.2): sources checked claim by claim (§7); AI Act link points to the consolidated text (`AIA-CONS`); secondary sources replaced by primary ones (Cuatrecasas removed; Houthoff kept, labelled secondary, for the Art. 50 date); five `todo-verify` markers closed or converted to ⚠️ TO VERIFY; Art. 27(1) and Art. 50(1) wording corrected; Art. 10(2)(g) and Art. 25(1) criteria added.
