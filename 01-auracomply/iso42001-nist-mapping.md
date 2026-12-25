# ISO/IEC 42001 ↔ NIST AI RMF ↔ EU AI Act — what AuraComply evidences

Last updated: 2026-11-13

**Status:** draft v0.3 · **Date of source check:** 2026-10-20 (kernel re-checked 2026-10-29; EUR-Lex re-checked 2026-10-29/30) · **Owner:** Wagner Campos

**Nature of this document:** technical interpretation, not legal advice. AuraComply is not certified against any of these frameworks, and using it does not make an organisation conformant.

---

## 1. Bottom line

AuraComply is an **evidence layer**, not a management system.

Against the 38 reference controls of ISO/IEC 42001:2023 Annex A:

| Level | Meaning | Controls |
|---|---|---|
| **E — Evidence** | AuraComply itself produces the evidence (tamper-evident logs, chain verification, metrics computed from real events, signed artefacts). | **8** (5 about the AI system's operation, 3 about AuraComply as a component/supplier) |
| **R — Record support** | The organisation produces the content (an approval, an assessment, a test result); AuraComply seals it so it is time-ordered and tamper-evident. | **8** |
| **— Outside scope** | Organisational process: policy, roles, competence, impact assessment, data governance. No tool substitutes for it. | **22** |

So AuraComply strengthens roughly 40 % of Annex A, and only 8 controls directly. The other 60 % is the organisation's work. This is the honest message for anyone assessing it (auditors, reviewers): **a hash chain proves records were not altered; it does not prove the right things were recorded, or that the decisions behind them were good.**

---

## 2. How the three frameworks relate

| | ISO/IEC 42001:2023 | NIST AI RMF 1.0 (AI 100-1) | EU AI Act (Reg. (EU) 2024/1689, consolidated version of 27/07/2026; `AIA-CONS`) |
|---|---|---|---|
| Nature | Management-system standard (AIMS) | Voluntary risk-management framework | Binding regulation |
| Certifiable | Yes — the management system, not individual AI systems | No | Conformity assessment of high-risk systems (Art. 43) |
| Structure | Clauses 4–10 (mandatory) + Annex A: 38 controls in areas A.2–A.10, selected via the Statement of Applicability (cl. 6.1.3) | 4 functions — GOVERN, MAP, MEASURE, MANAGE — with categories and subcategories | Obligations by role (provider, deployer) and risk class |
| Role in this map | The control spine | Risk-process vocabulary and crosswalk column | The legal driver for organisations in the EU |

Two points that matter in practice:

- **ISO 42001 is not, by itself, a route to presumption of conformity under the AI Act.** That comes from harmonised standards whose references are published in the Official Journal (Art. 40(1)). The first one under the AI Act is EN 18286:2026 (quality management system, Art. 17), cited by Commission Implementing Decision (EU) 2026/2274, with presumption of conformity from 14 October 2026 (`HS-DEC`). The other harmonised standards, including the one on record keeping (Art. 12), are still in development (`EC-STD`). A 42001-certified AIMS is strong supporting evidence for Art. 17 (quality management system), not a substitute. ⚠️ TO VERIFY: how EN 18286 maps to ISO/IEC 42001 (standard text paywalled).
- **Timeline:** the Regulation generally applies from 2 August 2026. Chapter III, Sections 1, 2 and 3 (except Art. 6(5)) apply from **2 December 2027** for high-risk AI systems under Art. 6(2) and Annex III, and from **2 August 2028** for those under Art. 6(1) and Annex I (Art. 113, point (c)(i)–(ii), consolidated AI Act of 27/07/2026 (`AIA-CONS`), as amended by Reg. (EU) 2026/1744).

---

## 3. Method and sources

- **ISO/IEC 42001** is a paid standard. Control IDs and short titles come from a public register that reproduces only IDs and titles (GAICC, secondary source, updated 2026-10-12; re-checked 2026-10-30). The count (38 controls, areas A.2–A.10, A.6 split into two objectives) is consistent across several secondary sources. **All ISO wording, including the Annex A short titles: ⚠️ TO VERIFY (requires a licensed copy of ISO/IEC 42001).** Nothing here quotes the standard's text.
- **NIST AI RMF**: subcategory IDs checked against NIST AI 100-1 (January 2023) itself.
- **EU AI Act**: article references follow AuraComply's `docs/REGULATORY_MAP.md` (verified against EUR-Lex in PR #10). Verified 2026-10-29/30: Arts. 12, 14, 19, 26 and 73 unchanged by Reg. (EU) 2026/1744. Art. 40 amended by Reg. (EU) 2026/1744 (new subparagraph in 40(2) on joint compliance with Annex I legislation); no effect on the claims in this document. ⚠️ TO VERIFY: the other articles cited here.
- **Evidence base:** AuraComply kernel v0.6.0 (commit `1c6c37b`). The API accepts a closed list of 13 steps. R rows marked "no dedicated step" seal the document's hash in the free payload of a legacy step (e.g. `change_committed`).
- **Existing crosswalk:** NIST's AI Resource Center lists a NIST AI RMF → ISO 42001 crosswalk (contributed by Microsoft; maps the FDIS, not the published text, ⚠️ TO VERIFY: not stated on the AIRC listing page; listing does not imply NIST endorsement). The NIST column below is my own mapping, informed by it. It is indicative, not authoritative.

---

## 4. Clauses 4–10 (the management system)

These clauses are mandatory for any 42001 AIMS. Most of them are pure organisational process.

| Clause | Topic | NIST AI RMF | AI Act | AuraComply | Level |
|---|---|---|---|---|---|
| 4.1–4.4 | Context, roles (provider/producer/customer…), scope, AIMS | GOVERN 1.1, MAP 1.1, 1.3 | Art. 3 roles, Art. 25 value chain | — | — |
| 5.1–5.3 | Leadership, AI policy, roles and authorities | GOVERN 2.1, 2.3 | Art. 17(1)(m) accountability framework | — | — |
| 6.1.2 | AI risk assessment | MAP 1–5, MEASURE 1 | Art. 9 | — | — |
| 6.1.3 | AI risk treatment, Statement of Applicability | MANAGE 1.2–1.4 | Art. 9(2)(d), 9(5) | — | — |
| 6.1.4 | AI system impact assessment | MAP 5.1 | Art. 27 (FRIA, deployers) | Seal the assessment document's hash (`seal_file`) so the version that was approved is provable. No dedicated step: hash sealed in a legacy step's free payload. | R |
| 6.2 | AI objectives and plans | GOVERN 1.4, MAP 1.5 | — | Where an objective is operational (e.g. "notify within 24 h"), the deadline metrics measure it from real events. | R |
| 7.2–7.4 | Competence, awareness, communication | GOVERN 2.2 | Art. 4 (AI literacy), Art. 26(2) | — | — |
| 7.5 | Documented information, incl. protection of its integrity | GOVERN 1.4, 4.2 | Art. 18, 19 | Append-only SHA-256 chain; `/verify` and `verify_chain.py` detect any edit or deletion; client receipts detect an operator rewrite (`/verify_receipts`, PR #7). Since v0.6.0, daily Ed25519-signed head checkpoints: the tenant runs `fetch_checkpoints()` + `verify_checkpoints()` and detects a rewrite even if the operator re-signs (the key is held only by the one-shot checkpoint job). | **E** |
| 8.1 | Operational planning and control | MANAGE 1–2 | Art. 17(1)(d)–(e) | Operational events sealed as they happen. | R |
| 8.2–8.4 | Risk assessment, treatment, impact assessment at planned intervals | MEASURE 3.1, MANAGE 4.2 | Art. 9(2) | — | — |
| 9.1 | Monitoring, measurement, analysis, evaluation | MEASURE 1–4 | Art. 72 | `/metrics/delivery`, `/metrics/resilience`, `/frameworks/<id>/metrics`; return `null` instead of an invented `0.0` when data is insufficient. | **E** |
| 9.2 | Internal audit | MEASURE 1.3 | — (no direct equivalent; cf. Art. 17(1)(k) record-keeping) | Chain verification and the self-check report are **inputs** to an internal audit, not the audit. | **E** (input) |
| 9.3 | Management review | GOVERN 1.5 | — | — | — |
| 10.1–10.2 | Continual improvement, nonconformity and corrective action | MANAGE 2.3, 4.2 | Art. 20 (corrective actions) | Incident and corrective-action events sealed with their timestamps. | R |

---

## 5. Annex A controls (all 38)

`E` = evidence produced by AuraComply · `R` = AuraComply seals records the organisation produces · `—` = organisational process.

### A.2 Policies related to AI
| ID | Short title | NIST AI RMF | AI Act | AuraComply | Level |
|---|---|---|---|---|---|
| A.2.2 | AI policy | GOVERN 1.1–1.4 | Art. 17(1)(a) | — | — |
| A.2.3 | Alignment with other organisational policies | GOVERN 1.1 | — | — | — |
| A.2.4 | Review of the AI policy | GOVERN 1.5 | — | — | — |

### A.3 Internal organisation
| ID | Short title | NIST AI RMF | AI Act | AuraComply | Level |
|---|---|---|---|---|---|
| A.3.2 | AI roles and responsibilities | GOVERN 2.1, 3.2 | Art. 26(2) | — (oversight events can carry a pseudonymous role ID, which supports A.9.2) | — |
| A.3.3 | Reporting of concerns | GOVERN 4.3, 5.1 | Art. 87 | — | — |

### A.4 Resources for AI systems
| ID | Short title | NIST AI RMF | AI Act | AuraComply | Level |
|---|---|---|---|---|---|
| A.4.2 | Resource documentation | GOVERN 1.6 | Art. 11, Annex IV | — | — |
| A.4.3 | Data resources | MAP 2.3 | Art. 10 | — | — |
| A.4.4 | Tooling resources | GOVERN 1.6, MAP 4.1 | Annex IV | **For the logging component itself:** SPDX 2.3 SBOMs per architecture, `requirements` pinning. | E (component) |
| A.4.5 | System and computing resources | GOVERN 1.6 | Annex IV | **For the logging component itself:** image digests, multi-arch build, `PROVENANCE.md`. | E (component) |
| A.4.6 | Human resources | GOVERN 2.2 | Art. 4, 26(2) | — | — |

### A.5 Assessing impacts of AI systems
| ID | Short title | NIST AI RMF | AI Act | AuraComply | Level |
|---|---|---|---|---|---|
| A.5.2 | AI system impact assessment process | GOVERN 1.4, MAP 5.1 | Art. 27 | — | — |
| A.5.3 | Documentation of impact assessments | MAP 5.1 | Art. 27(3) | Seal each completed assessment (hash + date) to prove which version was in force. No dedicated step: hash sealed in a legacy step's free payload. | R |
| A.5.4 | Impact on individuals or groups | MAP 5.1, MEASURE 2.11 | Art. 27(1) | — | — |
| A.5.5 | Societal impacts | MAP 5.1 | — | — | — |

### A.6 AI system life cycle
| ID | Short title | NIST AI RMF | AI Act | AuraComply | Level |
|---|---|---|---|---|---|
| A.6.1.2 | Objectives for responsible development | GOVERN 1.2, MAP 1.6 | Art. 9, 17 | — | — |
| A.6.1.3 | Processes for responsible design and development | GOVERN 1.4, MAP 1.6 | Art. 17(1)(b)–(c) | — | — |
| A.6.2.2 | Requirements and specification | MAP 1.6, 3.3 | Art. 11, Annex IV | — | — |
| A.6.2.3 | Documentation of design and development | MAP 2.1–2.3 | Art. 11 | Seal hashes of model cards and design records at each version. No dedicated step: hash sealed in a legacy step's free payload. | R |
| A.6.2.4 | Verification and validation | MEASURE 2.1, 2.3, 2.5 | Art. 9(6)–(8), 15 | Seal test results; resilience-test pass rate computed from those events. | R |
| A.6.2.5 | Deployment | MANAGE 1.1 | Art. 17(1)(b)–(d) | Deployment event with approver (`step: deployment`); Deployment Frequency, Lead Time and Change Failure Rate computed from real events. | **E** |
| A.6.2.6 | Operation and monitoring | MEASURE 2.4, MANAGE 4.1 | Art. 26(5), 72 | Incident, recovery and notification-latency metrics (MTTR, RTO/RPO, detection → classification → report). **Gap:** no model-performance or drift signal yet. | **E** (partial) |
| A.6.2.7 | Technical documentation | MAP 2.2 | Art. 11, 13, Annex IV | Seal the document set per release. For AuraComply itself: `openapi.yaml`, `SEAL_CHAIN_SPEC.md` with test vectors. No dedicated step: hash sealed in a legacy step's free payload. | R |
| A.6.2.8 | Recording of event logs | MEASURE 2.4, 2.8, MANAGE 4.1 | **Art. 12, 19, 26(6)** | **Core function.** Append-only per-tenant chain, idempotent writes, verification from genesis, receipts on the client side, signed head checkpoints (v0.6.0), regulatory tags inside the hashed payload. What to log (Art. 12(2)) and the retention period remain the operator's decision. Retention: the kernel never deletes chain rows (the app role has only SELECT/INSERT on `audit_logs`), but it enforces no minimum period; retention is the operator's policy. | **E** |

### A.7 Data for AI systems
| ID | Short title | NIST AI RMF | AI Act | AuraComply | Level |
|---|---|---|---|---|---|
| A.7.2 | Data for development and enhancement | MAP 2.3 | Art. 10(2) | — | — |
| A.7.3 | Acquisition of data | MAP 4.1 | Art. 10(2)(b) | — | — |
| A.7.4 | Quality of data | MEASURE 2.1 | Art. 10(3) | — | — |
| A.7.5 | Data provenance | MAP 2.3, MEASURE 2.9 | Art. 10(2)(b) | Seal dataset hashes and versions at training time: a tamper-evident lineage anchor (not lineage itself). | R |
| A.7.6 | Data preparation | MAP 2.3 | Art. 10(2)(c) | — | — |

> AuraComply's *own* data handling (PII rejection before disk, RLS, least privilege, erasure of local receipts by `line_id`) belongs to its DPIA and privacy-by-design review of the deployment, not to A.7, which is about the AI system's data.

### A.8 Information for interested parties
| ID | Short title | NIST AI RMF | AI Act | AuraComply | Level |
|---|---|---|---|---|---|
| A.8.2 | System documentation and information for users | MAP 2.2, GOVERN 4.2 | Art. 13 | — | — |
| A.8.3 | External reporting | MEASURE 3.3, GOVERN 5.1 | Art. 26(5) | Seal each external report of an adverse impact on intake, so the receipt time is provable. No dedicated step: hash sealed in a legacy step's free payload. | R |
| A.8.4 | Communication of incidents | MANAGE 4.3 | **Art. 73**; NIS2 Art. 23; DORA Art. 19 | Deadline metrics from real events: NIS2 24 h / 72 h / 1 month, NCCS 4 h, DORA classification → report latency. On-time rate is `null` when there are no incidents. **Not for the AI Act:** the `aiact` profile has no Art. 73 tag or deadline metric, so the Art. 73 deadlines (15 days general, 73(2); 10 days death, 73(4); 2 days widespread infringement or Art. 3(49)(b), 73(3)) are not measured. | **E** |
| A.8.5 | Information for interested parties | GOVERN 1.1 | Art. 26, 73 | Framework profiles (`GET /frameworks`) and the closed, verified tag vocabulary act as a register of reporting obligations per framework. Not a legal opinion on which obligations apply. | **E** (partial) |

### A.9 Use of AI systems
| ID | Short title | NIST AI RMF | AI Act | AuraComply | Level |
|---|---|---|---|---|---|
| A.9.2 | Processes for responsible use | GOVERN 3.2, MAP 3.5 | **Art. 14**, 26(1)–(2) | Typed oversight steps: `human_oversight_approval/v1` (approved or rejected) and `human_oversight_override/v1`, linked to the `agent_decision` by `trace_id`. No escalate step. The *process* and the competence of the overseer are organisational. | R |
| A.9.3 | Objectives for responsible use | MANAGE 2.2 | — | — | — |
| A.9.4 | Intended use | MANAGE 1.1, MEASURE 2.4 | Art. 13(3)(b), 26(1) | Every decision carries `product`, `step` and model version, so the use can be traced to the system and version that produced it. Detecting use outside the intended purpose needs rules on top. | R |

### A.10 Third-party and customer relationships
| ID | Short title | NIST AI RMF | AI Act | AuraComply | Level |
|---|---|---|---|---|---|
| A.10.2 | Allocating responsibilities | GOVERN 6.1 | Art. 25 | — (AuraComply documents its own boundary: "supports, not certified"; SaaS vs on-prem roles) | — |
| A.10.3 | Suppliers | GOVERN 6.1, MANAGE 3.1 | Art. 25(4) | **AuraComply as a supplier** can be assessed: cosign-signed images verifiable by identity and issuer, SBOMs, release gate (only tested commits on `main` are built and signed), normative chain spec so the verifier can be reimplemented independently. | **E** (supplier) |
| A.10.4 | Customers | GOVERN 5.1 | — | — | — |

---

## 6. NIST subcategories with no dedicated Annex A line

| NIST AI RMF | Topic | AI Act | AuraComply |
|---|---|---|---|
| GOVERN 1.7 | Safe decommissioning | — | The chain outlives the system; a decommission record can be sealed in a legacy step's free payload; no dedicated step (R). |
| MANAGE 2.4 | Supersede, disengage or deactivate a system | Art. 14(4)(e) (stop) | Overrides have a typed step (`human_oversight_override/v1`, with `approver_ref`); a stop has no dedicated step and goes in a legacy step's free payload (R). |
| MEASURE 2.12 | Environmental impact | Art. 40(2) (standardisation request on resource performance, incl. energy; not a direct provider obligation) | — |

## 7. Organisation-defined controls for agentic AI

Annex A has no specific line for agents that act through tools. Clause 6.1.3 lets an organisation add its own controls. For an agentic system (e.g. the HR screening agent in [`03-hr-screening-agent/`](../03-hr-screening-agent/), a fictitious case study):

| ID | Control | AuraComply |
|---|---|---|
| ORG.1 | Tool-permission limits per agent | — (enforced in the agent runtime) |
| ORG.2 | Human approval before named actions | The MCP tool `seal_decision` seals the agent's `agent_decision` and then the human's `human_oversight_approval`, linked by `trace_id` (R). |
| ORG.3 | Tested halt mechanism | A halt can be sealed in a legacy step's free payload (e.g. `incident`). No dedicated step, so the kernel does not compute alert-to-halt time (R). |

---

## 8. AI Act article → where to look

| AI Act | ISO 42001 | NIST AI RMF | AuraComply |
|---|---|---|---|
| Art. 9 risk management | 6.1.2, 6.1.3, 8.2, 8.3 | MAP, MEASURE, MANAGE 1 | — |
| Art. 10 data governance | A.7 | MAP 2.3, MEASURE 2.11 | R (A.7.5) |
| Art. 11 technical documentation | A.6.2.3, A.6.2.7 | MAP 2.2 | R |
| **Art. 12 record-keeping** | **A.6.2.8** | MEASURE 2.4 | **E — core** |
| Art. 13 transparency | A.8.2 | MAP 2.2 | — |
| **Art. 14 human oversight** | A.9.2 | GOVERN 3.2, MAP 3.5, MANAGE 2.4 | R |
| Art. 15 accuracy, robustness, cybersecurity | A.6.2.4 | MEASURE 2.5–2.7 | R |
| Art. 17 quality management system (harmonised standard: EN 18286:2026, presumption of conformity from 14.10.2026) | Clauses 4–10 | GOVERN | — (supports 7.5, 9.1) |
| Art. 19 / 26(6) log retention ≥ 6 months | A.6.2.8 | — | E (append-only; no retention floor enforced, operator policy) |
| Art. 26(5) deployer monitoring | A.6.2.6 | MEASURE 2.4 | E (partial) |
| Art. 27 FRIA | A.5 | MAP 5 | R (A.5.3) |
| Art. 72 post-market monitoring (EN 18286:2026 covers post-market monitoring processes within the QMS; request C(2025) 3871, Annex I point 9) | A.6.2.6, 9.1 | MEASURE 3.1, MANAGE 4.1 | E (partial) |
| **Art. 73 serious incidents** | A.8.4 | MANAGE 4.3 | R (incident events sealed; no Art. 73 deadline metric, see §9.6) |

---

## 9. What would raise coverage (candidate roadmap)

1. **Signed head checkpoints (Ed25519, optional RFC 3161).** Anchors chain state outside the operator's control; strengthens 7.5 and A.6.2.8. **Done in kernel v0.6.0** (Ed25519, daily, pull-based). Still open: RFC 3161 timestamp (`tsa_token` reserved, always `null`) and key revocation.
2. **Retention floor.** Not present in v0.6.0: nothing deletes chain rows, but there is no enforced minimum. Candidate: a configurable floor (default ≥ 6 months) with a documented GDPR-erasure exception. Strengthens A.6.2.8 / Art. 19, 26(6).
3. **Oversight event vocabulary.** **Partly done:** approve/reject and override are typed steps (`human_oversight_approval/v1`, `human_oversight_override/v1`) linked by `trace_id`. AuraComply's `config/frameworks/aiact.yaml` only has the `aiact:art14` tag, no step vocabulary. Still missing: escalate and halt steps, and a metric (override rate, time to human decision). A.9.2 stays R: the content is the human's decision.
4. **Model-monitoring events.** A schema for drift or performance alerts, so A.6.2.6 covers the model and not only incidents.
5. **Dedicated evidence step.** *Candidate, not implemented in kernel v0.6.0.* Several R rows (6.1.4, A.5.3, A.6.2.3, A.6.2.7, A.8.3, GOVERN 1.7, MANAGE 2.4, ORG.3) currently rely on a legacy step's free payload. A dedicated typed step for sealing documents and operational actions (e.g. assessments, model cards, external reports, halts) would make these records unambiguous for an auditor.
6. **AI Act Art. 73 profile.** *Candidate, not implemented in kernel v0.6.0.* Add an `aiact:art73` tag and deadline metrics for serious-incident reports (2 / 10 / 15 days), on the same pattern as the NIS2 and NCCS profiles. This would give A.8.4 AI Act evidence, not only NIS2 / NCCS / DORA evidence.

None of these changes the main conclusion: about 22 controls stay organisational whatever the tool does.

---

## 10. Key points

- **42001 vs NIST:** 42001 is the auditable *wrapper* (who, what policy, which records, how reviewed); NIST AI RMF is the *risk method* (map, measure, manage). They complement each other; neither replaces the AI Act.
- **Statement of Applicability:** controls are selected from risks, then checked against Annex A — not the other way round. Every exclusion needs a traceable reason. Auditors look for risks without controls and controls without risks.
- **Role decides scope:** a buyer of AI usually excludes most A.6 build controls but keeps A.6.2.5–A.6.2.8, A.5, A.9 and A.10.
- **How to describe AuraComply:** it produces evidence for record-keeping, incident reporting and supplier assurance, and seals the records other controls need. It does not run the management system, and it should never be presented as making anyone compliant.

---

## Resumen (ES)

AuraComply es una **capa de evidencia**, no un sistema de gestión. De los 38 controles del Anexo A de ISO/IEC 42001:2023, genera evidencia propia en **8**, sella registros que produce la organización en **8** y deja **22** fuera de alcance, porque son procesos organizativos. Un hash prueba que los registros no se alteraron; no prueba que se registrara lo correcto ni que las decisiones fueran buenas.

Los tres marcos se complementan: ISO/IEC 42001 es el sistema de gestión auditable, NIST AI RMF aporta el método de gestión de riesgos y el AI Act (Reg. (UE) 2024/1689) es la obligación legal en la UE. ISO/IEC 42001 por sí sola no da presunción de conformidad: la primera norma armonizada del AI Act es EN 18286:2026 (sistema de gestión de la calidad, Art. 17). Las obligaciones de alto riesgo se aplican desde el 2 de diciembre de 2027 (Anexo III) y desde el 2 de agosto de 2028 (Anexo I).

La función central de AuraComply es el registro de eventos (Art. 12, A.6.2.8). Huecos principales de la hoja de ruta: un periodo mínimo de retención, pasos de escalado y parada en la supervisión humana, eventos de monitorización del modelo, un paso dedicado para sellar documentos y un perfil del Art. 73 con plazos de notificación.

Interpretación técnica, no asesoramiento legal.

---

## Sources

First accessed 2026-10-20; re-checked 2026-10-29/30. Consultation date per source in [`references.md`](../references.md).

- NIST, *AI RMF 1.0* (NIST AI 100-1), January 2023 — https://www.nist.gov/itl/ai-risk-management-framework (`NIST-RMF`)
- NIST AI Resource Center, crosswalks (incl. AI RMF → ISO/IEC FDIS 42001) — https://airc.nist.gov/airmf-resources/crosswalks/ (`AIRC`). ⚠️ TO VERIFY: FDIS vs published text, not stated on the listing page.
- GAICC, *ISO/IEC 42001 Annex A Controls* (secondary source; IDs and short titles only; updated 2026-10-12) — https://gaicc.org/blog/iso-42001-annex-a-controls/
- ISO, *ISO/IEC 42001:2023, Information technology — Artificial intelligence — Management system*, edition 1, 2023-12 (catalogue page, consulted 2026-10-30; text paywalled) — https://www.iso.org/standard/81230.html (`ISO42001`)
- Regulation (EU) 2024/1689 (AI Act) — https://eur-lex.europa.eu/eli/reg/2024/1689/oj (`AIA`)
- Regulation (EU) 2024/1689, consolidated version of 27/07/2026, ELI http://data.europa.eu/eli/reg/2024/1689/2026-07-27 — https://eur-lex.europa.eu/legal-content/EN/AUTO/?uri=CELEX:02024R1689-20260727 (`AIA-CONS`)
- Regulation (EU) 2026/1744 of the European Parliament and of the Council of 8 July 2026, OJ L 2026/1744, 24.7.2026, ELI http://data.europa.eu/eli/reg/2026/1744/oj; in force since 27 July 2026 — the only amending act (►M1) listed in `AIA-CONS` (`OMNIBUS`)
- Commission Implementing Decision (EU) 2026/2274 of 12 October 2026 (C/2026/7073), OJ L 2026/2274, 14.10.2026, citing EN 18286:2026 — http://data.europa.eu/eli/dec_impl/2026/2274/oj (`HS-DEC`)
- European Commission, *Standardisation of the AI Act* (consulted 2026-10-30) — https://digital-strategy.ec.europa.eu/en/policies/ai-act-standardisation (`EC-STD`)

---

## Change log

- Re-checked against kernel v0.6.0: no level changes. Signed checkpoints strengthen 7.5 and A.6.2.8, which were already E, so the count stays 8 / 8 / 22.
