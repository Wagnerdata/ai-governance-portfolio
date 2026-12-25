# AI Act classification — wind-generation forecast with curtailment recommendation (energy use case)

Last updated: 2026-11-13

**Status:** draft v0.5 · **Date of source check:** 2026-10-20 (kernel re-checked 2026-10-30 against v0.6.0, commit `1c6c37b`; EUR-Lex and Commission sources re-checked 2026-10-30/31) · **Owner:** Wagner Campos

**Nature of this document:** technical interpretation, not legal advice. The conclusion depends on facts that the operator must confirm, and the classification is flagged for Legal.

**System described in:** `docs/use-cases/energy-nis2.md` and the demo `scripts/demo_energy_nis2.py` (AuraComply repo, kernel v0.6.0) — an electricity producer's model forecasts wind generation and recommends curtailing park 7 because the "forecast exceeds grid capacity window" (confidence 0.82); a dispatcher approves each recommendation; the forecast API is later compromised (NIS2 incident, reported to the BSI).

---

## 1. Bottom line

| Question | Answer |
|---|---|
| Is it an AI system (Art. 3(1))? | Yes — a model that infers from input data how to generate forecasts and recommendations. |
| Prohibited (Art. 5)? | No. |
| **High-risk under Annex III, point 2?** | **Borderline.** As described (advisory recommendation, dispatcher approval, independent grid protection), the Commission's draft guidelines point to not high-risk (paras 181, 186; examples in section 3.2.7). It becomes high-risk if (a) the operator is identified as a critical entity under the CER Directive (paras 190, 204) and (b) the system directly performs a safety function (para 184), e.g. curtailment executed automatically or acting as the grid-protection mechanism. The author's expert reading (operational security chain) is kept as a counter-view for Legal. Draft guidelines are not binding; final version expected by end of 2026. v0.3 concluded "likely high-risk (reading A)"; this version adjusts that conclusion after checking it against the Commission's draft guidelines (§2.2). |
| High-risk under Annex I (product safety legislation)? | No product covered by Annex I is involved as described. |
| Transparency (Art. 50)? | No — it does not interact with natural persons as a chatbot or generate synthetic content for the public. |
| What applies anyway | Art. 4 AI literacy: take measures to support staff AI literacy; no specific level must be guaranteed (Art. 4(1), `AIA-CONS`); **NIS2 / NCCS / national law for the cyber incident, which do not depend on the AI Act class**; GDPR for the staff data in the logs (see `dpia-energy-use-case.md`, planned). |
| If it becomes high-risk, from when? | **2 December 2027** (Annex III; Art. 113, point (c)(i), consolidated AI Act of 27/07/2026 (`AIA-CONS`), as amended by Reg. (EU) 2026/1744). |

**Practical recommendation:** Prepare as if high-risk: the logging and human approval already exist, so the cost is low, and it avoids surprises if the design changes (e.g. automatic curtailment), if the operator is identified as a CER critical entity, or if the final guidelines differ. If Legal confirms not high-risk, keep them as voluntary good practice (Art. 95).

---

## 2. Reasoning

### 2.1 Annex III, point 2 — the decisive test: "safety component"

- Annex III point 2 lists AI systems intended to be used **as safety components** in the management and operation of critical digital infrastructure, road traffic, or in the supply of water, gas, heating or electricity.
- **Safety component** (Art. 3(14), as amended by Reg. (EU) 2026/1744): a component that fulfils a safety function for a product or AI system, or whose failure or malfunction endangers the health and safety of persons or property; a component fulfils a safety function where its intended purpose is to prevent or mitigate risks to health and safety of persons or property.
- **Art. 6(1a) and 6(1b)** (added by Reg. (EU) 2026/1744) make the test concrete. They apply "for the purposes of this Regulation", so also to Annex III point 2. An AI system used solely for non-safety aspects (user assistance, performance optimisation, service efficiency, automation, convenience, quality control) is not a safety component (6(1a)). A system whose failure or malfunctioning would endanger health and safety is one (6(1b)).
- The Commission's **draft** classification guidelines (Art. 6(5); published 19 May 2026; consultation closed 23 July 2026; not binding; `EC-HRGL`). Draft guidelines, Annex I document, paras (42)–(43), (49): optimisation or comfort systems are not safety components unless their failure is relevant for safety (consistent with Art. 6(1a)/(1b)). Their example: a thermostat that optimises heating for comfort or energy is not a safety component, because its failure only causes discomfort or higher bills.
- Draft guidelines, Annex III document, para (190): high-risk only if the deployer is identified as a critical entity under the CER Directive (EU) 2022/2557; para (204) for electricity.
- **Criteria for critical infrastructure** (draft guidelines, Annex III document, section 3.2), summarised:
  - (180)–(181): the question is whether the AI system itself directly protects the physical integrity of the infrastructure. Tools that only support, inform, organise or optimise (efficiency, cost) are out.
  - (184): a closed list of safety functions — detecting situations that may directly lead to physical harm; detecting a need for maintenance; preventing operations from starting; controlling or limiting harm; mitigating consequences (e.g. a safe stop); supervising another safety system.
  - (186): the assessment should consider whether a redundant or backup system directly protects the infrastructure.
  - (187): systems used solely for cybersecurity are out.
- Recital 55 (original act, CELEX 32024R1689; recitals are not in the consolidated text): components used **solely for cybersecurity** purposes are not safety components. It describes safety components of critical infrastructure by two tests: (a) they directly protect the physical integrity of critical infrastructure or the health and safety of persons and property, and (b) they are not necessary for the system to function. Examples: water-pressure monitoring; fire-alarm control in cloud data centres.

### 2.2 Applying it to this system

| Fact | Points towards | Why |
|---|---|---|
| Purpose: forecast wind generation and recommend curtailing park 7 because the "forecast exceeds grid capacity window" (kernel; confidence 0.82) | See the congestion / stability row | The stated reason is a grid-capacity constraint, not market optimisation. If it were only market optimisation, the main consequence of an error would be economic (imbalance costs, lost revenue), like the thermostat example. |
| Every recommendation needs dispatcher approval | Not high-risk | The AI output is advisory. **Check in practice:** if approval is a rubber stamp, the human gate does not change the analysis much. |
| Curtailment serves grid-capacity constraints — congestion or stability, incl. TSO/DSO instructions (e.g. redispatch in Germany) | Relevant only if the system directly performs a grid-safety function (para. 184) | A wrong forecast or recommendation can contribute to breaching a grid-security constraint. Under the draft guidelines this counts only where the system itself performs the safety function, not where it informs a human decision. |
| The operator is a critical entity under CER | **Condition for high-risk** (paras 190, 204) | Under the draft guidelines, point 2 covers only systems used by an entity identified as a critical entity under the CER Directive. National status: §4, question 2. |
| The model directly controls set-points without a human | **High-risk** (if the operator is a CER critical entity) | Failure acts on the physical system; this matches the safety functions in para. (184) (e.g. limiting harm). |

**Recital 55 tests and Art. 6(1a)/(1b) applied to this system.**

| Test | Points towards high-risk | Points against |
|---|---|---|
| (a) Directly protects physical integrity, or health and safety of persons and property | Curtailment protects the grid against overload | The protection is indirect: it passes through the dispatcher's approval |
| (b) Not necessary for the system to function | The park operates without the forecast | Curtailing for grid capacity can be seen as normal operation, not a separate safety function |
| Art. 6(1a)/(1b): used solely for non-safety aspects, or would its failure endanger health and safety? | If the curtailment serves grid security, a failure could contribute to grid overload (6(1b)) | The recommendation can be read as performance or service-efficiency optimisation (6(1a)); a wrong recommendation is stopped by the dispatcher and by independent grid protection |

Neither test settles the case on its own; the Commission's draft guidelines below are more concrete.

#### Commission draft guidelines applied to this system

Closest electricity examples in the draft guidelines (Annex III document, section 3.2.7; `EC-HRGL`), summarised:

| Example in the draft guidelines | Side | Similarity to this system |
|---|---|---|
| Physical perimeter protection | Inside high-risk | Low: the forecast does not protect the site. |
| Anomaly detection supporting decisions on critical functions such as power load distribution, grid stability or shutdown procedures | Inside high-risk | Partial: the recommendation concerns grid capacity, but it is a generation forecast, not anomaly detection on a critical function. |
| Grid optimisation by forecasting demand, with safety functions handled separately | Outside high-risk | High: a forecast used for operations, with grid protection handled separately. |
| Incident detection that warns the grid control centre while the operator decides ("only enriches the decision-making") | Outside high-risk | High: the dispatcher approves every recommendation. |
| Forecasts of grid imbalances supervised by a human (no direct link between the system and potential harm) | Outside high-risk | Closest example: a forecast followed by a human decision. |
| Consumption-forecasting assistant | Outside high-risk | Medium: forecasting, but of consumption. |

Why the case looks like the "outside" examples: (1) the output is a recommendation and the curtailment is a human decision (dispatcher approval), so the system enriches the decision rather than directly protecting the grid (paras 180–181); (2) the grid has independent protection systems that do not depend on this forecast, which para. (186) asks to take into account. The case would move to the "inside" side if the curtailment were executed automatically or the system acted as the grid-protection mechanism (para. 184), and only if the operator is a CER critical entity (paras 190, 204).

> **Expert reading (counter-view for Legal).** Author's judgement, 15+ years in regulated energy; not a legal source. "In electricity operations, any system — a forecasting algorithm, a control system or SCADA — whose outputs can interfere with, comply with or breach a direct set-point or instruction from a TSO/DSO intended to prevent grid collapse is treated as part of the operational security chain." Because the kernel gives grid capacity as the reason, the most realistic reading is that the recommendation serves to comply with grid-security constraints (reading A).

**Arguments for "not high-risk" (Commission draft guidelines).**

- Every recommendation needs dispatcher approval: the AI output is advisory and the curtailment is a human decision. The draft guidelines place systems that only enrich the operator's decision outside point 2 (section 3.2.7).
- The grid has independent protection systems that do not depend on this forecast; para. (186) asks whether a redundant or backup system directly protects the infrastructure.
- Optimisation-oriented systems are out unless the system itself directly protects the physical integrity of the infrastructure (paras 180–181).
- Open question: would a failure of the model endanger persons or property (Art. 3(14), Art. 6(1b)), or only cause economic loss?

### 2.3 Art. 6(3) derogation

Art. 6(3) matters only if the system falls under Annex III point 2 (§2.2). Art. 6(3)(a)–(d) are unchanged by Reg. (EU) 2026/1744 (`AIA-CONS`); a system that performs profiling of natural persons is always high-risk (not relevant to a wind forecast). The provider could argue the system only performs a "narrow procedural task" or a "preparatory task" (Art. 6(3)(a)/(d)). That is harder to defend if the recommendation serves to comply with grid constraints: the output then feeds a grid-security decision, not a narrow or preparatory step. Any such assessment must be documented before placing on the market (Art. 6(4)); Art. 49(2), unchanged by Reg. (EU) 2026/1744, requires the provider to register in the EU database. Annex III point 2 systems, however, are registered at national level (Art. 49(5)), not in the EU database (Art. 49(1)); where a point 2 system relying on Art. 6(3) registers is a question for Legal (§4). Art. 6(5) required Commission guidelines with practical examples by 2 February 2026; they are still a draft (19 May 2026).

### 2.4 Roles

If the operator develops the model in-house and uses it, it is **provider** (putting into service for its own use) **and deployer**. If it buys it, the vendor is the provider.

---

## 3. Obligations if high-risk applies (conditions in §1)

| Area | Obligation | Status in the use case |
|---|---|---|
| Risk management | Art. 9 | To do — organisational (see ISO 42001 6.1.2 in [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md)). |
| Data governance | Art. 10 | To do — weather and SCADA training data. |
| Logging | **Art. 12** | **Already done**: events 1–2 (`agent_decision`, `human_oversight_approval`) sealed with `aiact:art12` / `aiact:art14`, linked by `trace_id`. |
| Human oversight | **Art. 14** | **Done in design** (approval step); proof that it is meaningful needs oversight metrics (roadmap). |
| Accuracy, robustness, **cybersecurity** | Art. 15 — incl. resilience against manipulation of inputs (15(5)) | The incident (compromised forecast API) is exactly this risk. |
| Serious incident | **Art. 73** — includes a serious and irreversible disruption of the management or operation of critical infrastructure (Art. 3(49)(b)); report within 2 days for 3(49)(b) (Art. 73(3)) | The same incident could then be **reportable twice**: NIS2/NCCS (already measured; NIS2 report to the BSI) and AI Act Art. 73 (2 days for 3(49)(b)). Each regime has its own deadlines and authority. |
| Fundamental rights impact assessment | Art. 27 (FRIA) | Not required: Art. 27(1) excludes Annex III point 2 systems. Note: Art. 27(4), as amended by Reg. (EU) 2026/1744, lets a FRIA cross-reference or include parts of the GDPR DPIA (Art. 35). |
| Log retention | Art. 19, 26(6) — at least six months | Chain kept indefinitely; formal retention floor is a roadmap item. |
| Conformity, registration | Art. 43, 49 | Internal control (Annex VI), no notified body (Art. 43(2)). Substantial modification → new conformity assessment (Art. 43(4)); pre-determined changes documented under Annex IV point 2(f) are not a substantial modification; model drift needs monitoring (see mapping A.6.2.6 gap). Registration: at national level for Annex III point 2 (Art. 49(5)), not in the EU database (Art. 49(1)). |

---

## 4. Escalate to Legal

1. Does the curtailment serve grid security (operator instructions, redispatch) or only market optimisation? The kernel reason ("grid capacity window") points to grid security; under the draft guidelines this matters only if the system directly performs the safety function (para. 184).
2. Has a Member State identified the operator as a critical entity under the CER Directive? Under the draft guidelines (para. 190, 204) this is a condition for high-risk. ⚠️ TO VERIFY: the current national instruments and their status in Germany and Spain.
3. Final Commission guidelines not yet adopted (draft of 19.05.2026; final expected by end of 2026). Do they confirm the reading of "safety component" used here?
4. If high-risk: who notifies under Art. 73, and how is that coordinated with the NIS2 report to the BSI?
5. Spain: no NIS2 transposition law published in the BOE (checked 2026-10-31); Commission reasoned opinion of 7 May 2025. ⚠️ TO VERIFY (official source): referral to the CJEU on 8 July 2026.
6. Does the curtailment recommendation pass the two Recital 55 tests (direct protection; not necessary for the system to function)?
7. If the provider relied on Art. 6(3), where would a point 2 system register: EU database (Art. 49(2)) or national level (Art. 49(5))?
8. Does the system directly perform a safety function (para. 184), or does it only enrich the dispatcher's decision (section 3.2.7 examples)? Is the recommendation used solely for performance optimisation (Art. 6(1a)), or would its failure endanger health and safety (Art. 6(1b))?

---

## 5. Key points

- **Annex III point 2 is not "anything in energy"**: the key words are *safety component*. Forecasting for trading is usually out; forecasting that drives grid-security actions may be in.
- **A human in the loop does not, by itself, take a system out of Annex III** — but it is relevant to whether the AI output is a safety function and to Art. 6(3).
- **NIS2 is independent of the AI Act class**: the cyber incident must be reported under NIS2/NCCS whatever the AI Act says. If the system is high-risk, Art. 73 may add a second report.
- **Tagging `aiact:art12` is not a legal claim**: in AuraComply it means "this event serves record-keeping in the sense of Art. 12", which is useful even when the Act does not require it.

---

## Resumen (ES)

En un escenario de demostración del kernel AuraComply, un modelo prevé la generación eólica y recomienda reducir la producción de un parque porque la previsión supera la capacidad disponible de la red. Un operador (dispatcher) aprueba cada recomendación.

La clasificación es un caso dudoso. Según el borrador de directrices de la Comisión, tal como está descrito, el sistema probablemente no es de alto riesgo (Anexo III, punto 2). Pasaría a serlo si (a) un Estado miembro identifica al operador como entidad crítica según la Directiva CER y (b) el sistema realiza directamente una función de seguridad, por ejemplo si la limitación de producción (curtailment) se ejecuta de forma automática. La lectura experta del autor (el sistema forma parte de la cadena de seguridad operativa) se mantiene como contrapunto para Legal. Las directrices son un borrador no vinculante; la versión final está prevista para finales de 2026.

Si se confirmara el alto riesgo, las obligaciones se aplicarían desde el 2 de diciembre de 2027. No se exige evaluación de impacto en derechos fundamentales (Art. 27(1)), el registro es a nivel nacional (Art. 49(5)) y los incidentes graves que alteren la infraestructura crítica se notifican en un plazo máximo de 2 días (Art. 73(3)), además de la notificación prevista en NIS2.

Recomendación práctica: prepararse como si fuera de alto riesgo. El registro de eventos y la aprobación humana ya existen, así que el coste es bajo.

Interpretación técnica, no asesoramiento legal.

---

## Sources

First accessed 2026-10-20; re-checked 2026-10-29/31. Consultation date per source in [`references.md`](../references.md).

- Regulation (EU) 2024/1689 (AI Act), consolidated version of 27/07/2026, ELI http://data.europa.eu/eli/reg/2024/1689/2026-07-27 — https://eur-lex.europa.eu/legal-content/EN/AUTO/?uri=CELEX:02024R1689-20260727 (`AIA-CONS`) — Art. 3(1), 3(14), 3(49), 5, 6, 12, 14, 15, 19, 26, 27, 43, 49, 50, 73, 95, 113; Annex III point 2; Recital 55 from the original act (https://eur-lex.europa.eu/eli/reg/2024/1689/oj, `AIA`), as recitals are not in `AIA-CONS`. Articles outside `docs/REGULATORY_MAP.md` are ⚠️ TO VERIFY against EUR-Lex.
- European Commission, guidelines on high-risk AI systems (Art. 6(5)) — https://digital-strategy.ec.europa.eu/en/policies/guidelines-ai-high-risk-systems ; draft guidelines download (three documents: general principles, Annex I, Annex III) — https://digital-strategy.ec.europa.eu/en/library/draft-guidelines-high-risk ; AI Act Single Information Platform — https://ai-act-service-desk.ec.europa.eu/en (`EC-HRGL`). Draft of 19 May 2026; not binding; final version expected by end of 2026.
- European Commission, NIS2 transposition — https://digital-strategy.ec.europa.eu/en/policies/nis-transposition (`EC-NIS2`) — reasoned opinion to 19 Member States, incl. Spain, 7 May 2025.
- Reg. (EU) 2026/1744 (Digital Omnibus on AI), ELI http://data.europa.eu/eli/reg/2026/1744/oj (`OMNIBUS`) — dates as in [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md).
- `docs/use-cases/energy-nis2.md`, `scripts/demo_energy_nis2.py`, `docs/REGULATORY_MAP.md` (AuraComply repo, kernel v0.6.0, commit `1c6c37b`).
