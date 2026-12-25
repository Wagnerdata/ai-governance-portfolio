# Use case: an agentic candidate-screening system — what the EU AI Act asks for, and what AuraComply can evidence

Last updated: 2026-11-13

**Fictitious case:** TalentFlow, its system and the scenario below are invented for illustration.

**Status:** draft v0.1 · **Date of source check:** 2026-10-20 · **Owner:** Wagner Campos
**Nature of this document:** technical interpretation, not legal advice. AuraComply is not certified against any framework, and using it does not make an organisation compliant.

**Why this document exists:** AuraComply's reference case is energy (`docs/use-cases/energy-nis2.md`). The kernel itself is sector-agnostic. This note applies it to a second, very different domain — HR — to show that the same evidence layer serves any high-risk AI use, and to work through the AI Act obligations that apply to employment.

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
- If an employer substantially modifies the system or puts its own name on it, it can become a provider (Art. 25). `todo-verify` against the case facts if this is ever used for a real client.

---

## 2. Classification

| Question | Answer | Basis |
|---|---|---|
| Is any practice prohibited? | Not as designed. **But:** inferring candidates' or employees' emotions (e.g. from video interviews) is prohibited in the workplace, except for medical or safety reasons. The design must exclude it. | Art. 5(1)(f), applicable since 2 February 2025 |
| Is it high-risk? | **Yes.** AI systems intended to be used for recruitment or selection — in particular to analyse and filter applications and to evaluate candidates — are listed. | **Annex III, point 4(a)**; Art. 6(2) |
| Can the provider use the "no significant risk" derogation? | **No.** An Annex III system is always high-risk when it profiles natural persons, and ranking candidates on their CV data is profiling. | Art. 6(3), last subparagraph |
| Transparency to candidates who chat with the agent? | Yes: people must be told they are interacting with an AI system unless it is obvious. | Art. 50(1), applicable since 2 August 2026 |
| When do the high-risk obligations apply? | **2 December 2027** for Annex III systems (postponed from 2 August 2026 by the Digital Omnibus on AI, Reg. (EU) 2026/1744). | Reg. 2026/1744 |

**What already applies today, regardless of the postponement:** GDPR Art. 22 (solely automated decisions with significant effects) and Art. 35 (DPIA); in Spain, the works council's right to be informed of the parameters, rules and instructions on which algorithms affecting access to employment are based (Estatuto de los Trabajadores art. 64.4.d, added by Ley 12/2021); Art. 4 AI literacy (softened by the Omnibus to "take measures to support" staff AI literacy rather than ensure a sufficient level); Art. 5 prohibitions; Art. 50.

---

## 3. Obligations and the evidence each one needs

### 3.1 Provider (TalentFlow)

| Obligation | What an auditor would ask to see | AuraComply | Level |
|---|---|---|---|
| Risk management system (Art. 9) | Risk register, treatment, testing plan | Seal each approved version (hash + date) | R |
| Data and data governance, incl. examination for possible biases (Art. 10(2)(f)–(g)) | Dataset description, bias examination results | Seal dataset hashes and bias-test results per model version | R |
| Technical documentation (Art. 11, Annex IV) | The document set per version | Seal the set per release | R |
| **Automatic logging capability (Art. 12)** | Logs that allow tracing the system's operation over its lifetime | **Core function:** every ranking, shortlist and status message as a hash-chained event, with model version, `product`, `step` and regulatory tags in the hashed payload | **E** |
| Instructions for use (Art. 13) | Instructions incl. human-oversight measures and log interpretation | — | — |
| **Human oversight by design (Art. 14)** — incl. the ability to disregard or override the output (14(4)(d)) and to stop the system (14(4)(e)) | Evidence that overrides and stops actually happen and are recorded | Oversight events (approve / override / reject / halt) sealed next to the decision they refer to | R → E once oversight metrics exist (see §5) |
| Accuracy, robustness, cybersecurity (Art. 15) | Test results, security measures | Seal test results; signed images and SBOMs for the logging component itself | R |
| Quality management system (Art. 17) | The QMS | — (ISO/IEC 42001 is the natural structure; see `iso42001-nist-mapping.md`) | — |
| Keep logs under its control ≥ 6 months (Art. 19) | Retention evidence | Append-only chain; retention floor `todo-verify` (see mapping doc §9.2) | E (partial) |
| Conformity assessment + EU database registration (Art. 43, 49) | Declaration, registration | — | — |
| Post-market monitoring (Art. 72), serious incidents (Art. 73) | Monitoring plan, incident reports with dates | Incident and report events; reporting-latency metrics | **E** |

### 3.2 Deployer (the employer)

| Obligation | What an auditor would ask to see | AuraComply | Level |
|---|---|---|---|
| Use according to the instructions (Art. 26(1)) | Procedure | — | — |
| **Assign human oversight to competent people (Art. 26(2))** | Named role, training, and proof that the recruiter actually reviewed | Oversight event with a **pseudonymous** reviewer role ID and the time between proposal and human decision | R |
| Input data relevant and representative, where the deployer controls it (Art. 26(4)) | Data checks | — | — |
| Monitor operation, inform provider, report serious incidents (Art. 26(5)) | Monitoring records | Incident events and deadline metrics | **E** |
| **Keep logs ≥ 6 months (Art. 26(6))** | Logs under the deployer's control | Per-tenant chain; the employer can verify it independently (`/verify`, `verify_chain.py`, client receipts) | **E** |
| **Inform workers' representatives and affected workers before use at the workplace (Art. 26(7))** | Dated notice | Seal the notice (hash + date) so the date is provable | R |
| DPIA using the provider's information (Art. 26(9); GDPR Art. 35) | DPIA | Seal the approved version | R |
| **Inform candidates that they are subject to the system (Art. 26(11))** | Notice text and when it was shown | Seal notice version; a "notice shown" event per application if required | R |
| Explanation of an individual decision on request (Art. 86) | Explanation of the AI's role and the main elements of the decision | The sealed decision event (scores, reasons, model version) plus the oversight event are the **record the explanation is built from** — not the explanation itself | R |
| FRIA (Art. 27) | — | **Not required for a private employer**: Art. 27 covers public-law bodies, private entities providing public services, and Annex III 5(b)–(c) (credit, insurance) | — |

---

## 4. Event flow with AuraComply

```
ATS application ──► [1] screening decision event (agent)
                         model version, score band, reasons (codes, not free text),
                         candidate = pseudonymous reference, tags: aiact (Art. 12)
                    ──► [2] shortlist proposal event (agent)
                    ──► [3] human oversight event (recruiter)
                         approve / override / reject, pseudonymous reviewer role,
                         links to [2] by log_id
                    ──► [4] candidate notice / status message event
                    ──► (if something goes wrong) incident → report events
```

Design points that matter in HR:

- **No personal data in the chain.** AuraComply rejects PII before anything is written (`find_pii`). Candidates and recruiters appear only as pseudonymous references; the key that links a reference to a person stays in the ATS. This is what lets an immutable log coexist with the GDPR right to erasure: deleting the mapping in the ATS leaves an anonymous record in the chain. `todo-verify`: whether a pseudonymous reference is still personal data for the controller (it usually is — GDPR Recital 26), which affects the DPIA but not the design.
- **Reasons as codes, not prose.** Free text is where personal data and bias leak in. Reason codes from a closed list are easier to audit and to explain (Art. 86).
- **Exact step names and tag terms** must come from AuraComply's typed schemas and `config/frameworks/aiact.yaml`; this note does not invent them.

---

## 5. Limits — what AuraComply does not do here

- It **does not detect bias** or measure fairness. Bias examination (Art. 10) and testing (Art. 15) are the provider's work; AuraComply only seals the results.
- It **does not decide what to log**. Choosing events that make the system traceable (Art. 12(2)) is a design decision.
- It **does not prove the review was meaningful**. A recruiter who approves 500 shortlists in 10 minutes still produces 500 valid oversight events. Detecting that needs oversight metrics — **override rate and time to human decision** — which are on the roadmap (mapping doc §9.3), not in the kernel today.
- It **does not write the explanation** (Art. 86) or the worker notices (Art. 26(7), ET 64.4.d); it makes their content and dates provable.

---

## 6. Key points

- **The one-line classification:** recruitment and candidate evaluation = Annex III 4(a) = high-risk; profiling closes the Art. 6(3) door.
- **Provider vs deployer:** the vendor builds logging (Art. 12) and oversight features (Art. 14); the employer keeps the logs (26(6)), staffs the oversight (26(2)), and informs workers and candidates (26(7), 26(11)).
- **FRIA trap:** private employers are not obliged to do a FRIA — but they do need a DPIA (GDPR Art. 35, referenced by Art. 26(9)).
- **Dates after the Omnibus:** prohibitions since Feb 2025; Art. 50 since Aug 2026; Annex III high-risk from 2 Dec 2027. Spanish ET 64.4.d and GDPR Art. 22 apply now.
- **Escalate to Legal:** whether a ranking is a "decision" under GDPR Art. 22 when a human approves it (depends on how meaningful the review is); provider vs deployer role after customer customisation; whether pseudonymised references in the chain change the DPIA.

---

## Sources (accessed 2026-10-20 unless stated)

- Regulation (EU) 2024/1689 (AI Act) — https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng (Art. 5(1)(f), 6, 9–19, 25–27, 43, 49, 50, 72, 73, 86; Annex III point 4). Article texts as verified in `docs/REGULATORY_MAP.md`; articles not in that map are `todo-verify` against EUR-Lex.
- Cuatrecasas, *The Digital Omnibus on AI: How Does It Impact Employment Relations?* — https://www.cuatrecasas.com/en/spain/labor-and-employment/art/digital-omnibus-on-ai-how-does-it-impact-employment-relations (Annex III employment obligations from 2 Dec 2027; Art. 4 softened; ET 64.4.d and GDPR Art. 22 apply now).
- Houthoff, *AI Act: transparency obligations and the AI Omnibus Regulation* — https://www.houthoff.com/insights/news/ai-act-transparency-obligations-and-the-ai-omnibus-regulation/ (Art. 50 applies since 2 Aug 2026).
- Estatuto de los Trabajadores, art. 64.4.d (as amended by Ley 12/2021) — BOE consolidated text. `todo-verify`: fetch and cite the BOE link directly.
- Regulation (EU) 2016/679 (GDPR), Art. 22, 35, Recital 26.
- Related project docs: `iso42001-nist-mapping.md`.
