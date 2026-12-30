# Tasks

Last updated: 2026-12-30

One task per commit. Status: `done` · `in progress` · `pending`.

## Phase 0 – Setup

| ID | Task | Done when | Status |
|---|---|---|---|
| T0.1 | Scaffold repository structure | Folders, README and `.gitignore` committed | done (`0cd9ef3`) |
| T0.2 | Add specs, `CLAUDE.md` and `references.md`; fix spacing in README Spanish summary | Files committed after author approval | done (`c2dc879`) |

## 01 – AuraComply

| ID | Task | Done when | Status |
|---|---|---|---|
| T1.1 | Import mapping draft (ISO/IEC 42001 ↔ NIST AI RMF ↔ AI Act) | Draft committed as received | done |
| T1.2 | Update the mapping to kernel v0.6.0 (signed checkpoints) | Evidence column matches v0.6.0 | done |
| T1.3 | Close unverified points in the mapping | Each `⚠️ TO VERIFY` closed with a source in `references.md`, or kept with a reason | done (part 1: EUR-Lex amendment, dates, Arts. 12/14/19/26/73; part 2: Reg. (EU) 2026/1744, Art. 40, EN 18286:2026, ISO/IEC 42001 page, AIRC, GAICC). Kept open on purpose: Annex A short titles (requires a licensed copy); EN 18286 ↔ ISO/IEC 42001 (standard text paywalled); AI Act articles other than 12, 14, 19, 26, 40 and 73 (not checked for amendments); AIRC crosswalk FDIS vs published text (not stated on the listing page) |
| T1.4 | Spanish summary of the mapping | "Resumen (ES)" section added | done |

## 02 – Energy use case

| ID | Task | Done when | Status |
|---|---|---|---|
| T2.1 | Import AI Act classification draft (energy-nis2) | Draft committed as received | done |
| T2.2 | Update the classification to kernel v0.6.0 | Content matches v0.6.0 | done |
| T2.3 | Close unverified points in the classification | Each `⚠️ TO VERIFY` closed with a source in `references.md`, or kept with a reason | done (part 1: Art. 3(14), Recital 55, Art. 27, Art. 49, Art. 4; part 2: Art. 6(1a)/(1b), 6(3)–(5), Art. 43 + Annex VI, Commission draft guidelines, Spain NIS2 (BOE), EN 18286 news; conclusion revised to "borderline"). Kept open on purpose: Spain referral to the CJEU (secondary sources only); final Commission guidelines (not yet adopted); national CER identification status in Germany and Spain |
| T2.4 | Spanish summary of the classification | "Resumen (ES)" section added | done |
| T2.5 | Import DPIA draft (energy-nis2) | Draft committed as received | done |
| T2.6 | Update the DPIA to kernel v0.6.0 | Content matches v0.6.0 | done (kernel facts checked against v0.6.0; aligned with classification v0.5; FRIA not required under Art. 27(1)) |
| T2.7 | Close unverified points in the DPIA | Each `⚠️ TO VERIFY` closed with a source in `references.md`, or kept with a reason | done (part 1: ET art. 64.4.d/64.5.f, LOPDGDD art. 87, AEPD list, WP248 rev.01, BetrVG § 87(1) Nr. 6, gunicorn access log; part 2: GDPR Recital 26, BDSG § 26 status, CJEU C-34/21, Caddy access logging resolved). Kept open on purpose, moved to B17: NIS2 evidence retention period (depends on national transposition; Spain has no law in force); exact URL of the AEPD list PDF (aepd.es blocks direct access) |
| T2.8 | Spanish summary of the DPIA | "Resumen (ES)" section added | done |

## 03 – HR screening agent (fictitious)

This case doubles as practice for AI governance trainings.

Work order — Sequential: finish folder 03 (T3.2 → T3.9), then folder 04 (T5.1 → T5.8).

| ID | Task | Done when | Status |
|---|---|---|---|
| T3.0 | Plan folder 03 (HR screening case) | Folder-03 tasks added to `tasks.md` | done |
| T3.1 | Import HR screening draft (fictitious TalentFlow) as received | File added unchanged | done (only `Last updated` and the "Fictitious case" label added, as `CLAUDE.md` requires) |
| T3.2 | Verify sources: AI Act Art. 5(1)(f), 6(3), 26, 27(1), 50, 86 on EUR-Lex (consolidated text incl. Reg. 2026/1744); Omnibus dates; GDPR Art. 22 | Each claim sourced or `⚠️ TO VERIFY` with reason, and every `⚠️ TO VERIFY` in the draft closed or kept with a reason | done (v0.2: claim-by-claim source check in §7; AI Act cited as `AIA-CONS`; `todo-verify` markers closed or converted to `⚠️ TO VERIFY` with reason; Art. 27(1) and 50(1) wording corrected; `HOUTHOFF` added to references as secondary source) |
| T3.3 | Apply lessons from folder 02: remove the unverified Art. 4 "softened" claim; Recital 26 limit (key erasure ≠ anonymity, singling out); cite ET 64.4.d from `references.md`; align kernel facts with v0.6.0 (commit `1c6c37b`), as in T2.6: `find_pii` is structural only, no retention floor, `approver_ref` accepts any string | No claim contradicts `dpia.md` v0.5 or kernel v0.6.0 | done (v0.3: Art. 4 worded as in folder 02; Recital 26 limit; ET 64.4.d/64.5.f aligned with `dpia.md`; kernel facts aligned, incl. no halt step and no Art. 73 deadline metric) |
| T3.4 | AI risk register + Statement of Applicability for the deployer, mapped to the 38 Annex A controls as listed in [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md) §5 (paraphrased, no ISO text) | Each control applied/excluded with reason | done (`risk-register-soa.md` v0.1: scope; 13 risks on a 1–3 × 1–3 scale; SoA 26 yes / 6 via supplier / 5 split input-yes, training-via-supplier / 1 no, plus ORG.1–ORG.3; each supplier row names the evidence and the A.10.3 check) |
| T3.5 | Impact assessment combining DPIA (GDPR Art. 35) and a voluntary FRIA if Art. 27(1) does not apply to private employers (checked in T3.2) | Scope, affected groups, risks, measures | done (`impact-assessment.md` v0.1: DPIA required (Art. 35(3)(a) likely; 3 WP248 criteria); FRIA voluntary (Art. 27(1) scope, 27(4) link); risks linked to R01–R13; R02 high residual raises the Art. 36 question) |
| T3.6 | AI policy for the deployer (use of AI in recruitment: roles, permitted/forbidden uses incl. no emotion recognition, oversight, worker and candidate information) | Policy draft, each rule linked to its source | done (`ai-policy.md` v0.1: 22 rules P-01–P-22; Traceability annex links each rule to its legal reference, SoA control and risk ID) |
| T3.7 | Data documentation for the screening model (datasheet: sources, purpose, bias examination, retention; AI Act Art. 10) — fictitious provider data | Datasheet, open points marked | done (`datasheet.md` v0.1: provider declaration by Art. 10 elements (⚠️ TO VERIFY), illustrative figures; employer input data and tests; review "accepted with conditions" C1–C5) |
| T3.8 | Human oversight procedure with aggregate metrics (override rate, time to human decision); Art. 14, 26(2) | Procedure + metric definitions | done (`human-oversight-procedure.md` v0.1: 7-step procedure recorded as in kernel v0.6.0; override rate, time to decision (median, P10), share below Tmin, sample disagreement; aggregated only, min. size; R02 re-rating path under B.3) |
| T3.9 | Spanish summary of folder 03 (`⚠️ TO VERIFY` and "asesoramiento legal", as in T2.4/T2.8) | "Resumen (ES)" section added | done ("Resumen (ES)" in `03-hr-screening-agent/README.md`, covering the six documents; open points kept as `⚠️ TO VERIFY`) |

## 04 – AI audit exercise (fictitious)

Training exercise: audit of the fictitious deployer's AI management system built in folder 03, against ISO/IEC 42001 and AI Act Art. 26. Not an independent audit; evidence is synthetic and includes deliberately planted gaps. No ISO text quoted.

Work order — Sequential: finish folder 03 (T3.2 → T3.9), then folder 04 (T5.1 → T5.8).

| ID | Task | Done when | Status |
|---|---|---|---|
| T5.0 | Plan folder 04 (AI audit exercise) | Folder-04 tasks added to `tasks.md` | done |
| T5.1 | Audit programme: objectives, scope, criteria, 3-year cycle (stage 1, stage 2, surveillance, recertification), programme risks | Programme document | done (`04-ai-audit-exercise/audit-programme.md` v0.1: objectives, scope, criteria with status, illustrative cycle from G − 8 weeks to G + 33 months, methods incl. re-performance, programme risks) |
| T5.2 | Stage-2 audit plan: scope, criteria, agenda, team roles (lead auditor, technical expert), sampling | Plan document | done (`04-ai-audit-exercise/audit-plan-stage2.md` v0.1: two-day agenda, risk-based sampling (largest for R02), evidence requests E-01–E-18, finding grades) |
| T5.3a–e | Audit checklists, one per folder-03 document (risk register + SoA, impact assessment, AI policy, data documentation, human oversight): question, criterion, evidence to request, technique (interview, document review, observation, re-performance). Author drafts own questions first | Checklist per document | in progress (T5.3e done: `checklist-human-oversight.md` v0.1, 5 author + 3 added questions; T5.3a–d pending) |
| T5.4 | Synthetic audit evidence (records, interview notes, log extract), clearly labelled fictitious, with planted gaps (e.g. rubber-stamp oversight, undated worker notice, unjustified SoA exclusion) | Evidence set | pending |
| T5.5 | Findings: major/minor nonconformity, observation, opportunity for improvement; each with criterion, evidence, gap | Findings list | pending |
| T5.6 | Audit report in German (Auditbericht) + 5-minute presentation outline | Report | pending |
| T5.7 | Follow-up: auditee corrective-action plan (root cause, correction, corrective action) and effectiveness check | Follow-up record | pending |
| T5.8 | Summaries (ES/EN) of folder 04 | Summaries added | pending |

## Release

| ID | Task | Done when | Status |
|---|---|---|---|
| T4.0 | Polish wording for public release | No references to interviews or study notes in public documents: "Study notes (interview revision)" → "Key points" in 01 mapping §10, 02 classification §5, 02 DPIA §8 and 03 hr-screening-agent §6; neutral wording for "interviewers" (mapping §1) and "What to say about AuraComply" (mapping §10); "Re-checked…" note moved to a final "Change log" section; blank line between paragraphs in §1 | done |
| T4.1 | Update README folder status for reviewed folders | Status in README matches folder READMEs | done |
| T4.2 | Make the NEW repository (created in T4.3) public; this private repo stays private as archive (author, on GitHub) | 01 and 02 reviewed; the new repository is public | done (new repository made public on GitHub; old private repo kept as archive) |
| T4.3 | Publish from a fresh repository: after T4.0, T4.1 and T4.4 are done in this private repo, create a new public repo with a single initial commit (GitHub noreply email, no personal data in metadata); keep this private repo as archive | The public repo has one initial commit and `git log --all` there shows no personal email | done (fresh repo created; single initial commit 6b9997e with GitHub noreply email) |
| T4.4 | Responsible disclosure (before T4.2): rewrite DPIA rows "Access by the platform's own staff" and "Logs outside the chain" (§5) and B16 so they describe the risk without exploitable detail (no exact paths, route names or decision IDs); keep the technical detail only in the private kernel repo / issue | No unfixed kernel weakness is described in exploitable form | done |

## Backlog

| ID | Task | Status |
|---|---|---|
| B1 | Aura RAG folder | pending |
| B2 | Credit risk folder | pending |
| B3 | AuraIA folder | pending |
| B4 | Eco-Advisor folder | pending |
| B5 | Watch: harmonised standard on record keeping (Art. 12). Re-check the mapping when its reference is published in the OJ. | pending |
| B6 | Candidate case: energy and resource performance of AI systems (Art. 40(2)), linked to Eco-Advisor. | pending |
| B7 | Read: new prohibitions added by Reg. (EU) 2026/1744 (Art. 5(1)(ba), (bb), 5(1a), (1b)), applicable from 2 December 2026. | pending |
| B8 | Read: ISO/IEC 42005:2025 (AI system impact assessment), for the DPIA/FRIA of 02-energy-use-case. | pending |
| B9 | Use Art. 4a (bias detection with special categories of data) in 03-hr-screening-agent and in the credit risk case. | pending |
| B10 | Credit risk case: FRIA required for any deployer under Annex III point 5(b) (Art. 27(1)). | pending |
| B11 | Mapping (01): add Art. 3, 4, 27 and 49 to the list of articles checked for amendments (Art. 3 and 27 amended by ►M1; 49 unchanged). | pending |
| B12 | Use the Art. 6(3) profiling rule (always high-risk) in 03-hr-screening-agent and credit risk. | pending |
| B13 | Re-check the energy classification when the final Commission guidelines are adopted (expected end of 2026). | pending |
| B14 | Kernel `docs/use-cases/energy-nis2.md`: consider noting that, under the draft guidelines, the scenario is likely not high-risk unless the operator is a CER critical entity and the system directly performs a safety function. | pending |
| B15 | Verify the CER Directive (EU) 2022/2557 on EUR-Lex and add it to references.md. | pending |
| B16 | Kernel weaknesses found in the DPIA review (T2.6); details tracked privately in the kernel repository. | pending |
| B17 | DPIA (02) points left open in T2.7: NIS2 evidence retention period (depends on national transposition; Spain has no law in force); exact URL of the AEPD list PDF (aepd.es blocks direct access). | pending |
| B18 | German variant of the HR case (BetrVG § 87(1) Nr. 6, § 95, § 90). | pending |
| B19 | Author verification of the open AI Act/Charter/BOE points in folder 03 (list in hr-screening-agent.md §7). Part 1 (verified by the author on 2026-12-28): Art. 5(1)(f), 26(7), 26(11), 27(1)(a)–(f), 50(1), Art. 113 (dates) and ET art. 64.4.d; legal basis for candidate data recorded as the author's reasoning. Part 2 (verified by the author on 2026-12-30): Annex III point 4(a), Art. 26(7)/26(11) (no ▼M1 marks), Art. 86(1)–(3) (`AIA-CONS`, ES); candidates under Art. 5(1)(f) per Commission guidelines para 254 (`GL-PROHIB`). Part 3 (verified by the author on 2026-12-30): EU Charter Art. 7, 8, 15, 21, 27, 47 (official ES titles; `CFR` in references.md). Part 4a (verified by the author on 2026-12-30): Art. 6(2) (▼B), Art. 6(3) last subparagraph and Art. 5(1)(f) full text (re-read), Art. 86 (no ▼M1 marks), content of the new Omnibus Art. 5 prohibitions (`AIA-CONS`, ES). Still open (part 4b): AEPD employment guidance (URL known, https://www.aepd.es/guias/la-proteccion-de-datos-en-las-relaciones-laborales.pdf, not yet read); chapter of Art. 86. | pending |
| B20 | Commission draft addendum to the prohibited-practices guidelines (public consultation until 8 January 2027): check after adoption whether it changes `GL-PROHIB` as cited in folder 03. | pending |
| B21 | Author verified AI Act Art. 6(1 bis), (1 ter), (1 quater) (▼M1) on 2026-12-30 (`AIA-CONS`, ES): AI systems used only for non-safety aspects (user assistance, performance optimisation, service efficiency, automation, comfort, quality control) are not safety components, for the whole Regulation; unless their failure may endanger health and safety. Update the status of these paragraphs in folder 02 (`ai-act-classification.md`) in a separate task. | pending |
