# DPIA screening and privacy-by-design review — energy use case and AuraComply

Last updated: 2026-11-13

**Status:** draft v0.5 · **Date of source check:** 2026-10-20 (kernel re-checked 2026-11-03 against v0.6.0, commit `1c6c37b`; Spanish, German, EDPB and gunicorn sources checked 2026-11-03; GDPR Recital 26, BDSG, CJEU C-34/21 and Caddy sources checked 2026-11-05) · **Owner:** Wagner Campos

**Nature of this document:** technical interpretation, not legal advice. A DPIA is the controller's (the energy operator's) responsibility, with its DPO's advice (GDPR Art. 35(2)).

**System:** `docs/use-cases/energy-nis2.md` (AuraComply repo, kernel v0.6.0) — wind forecast + curtailment recommendation, dispatcher approval, cyber incident and NIS2 reports, all sealed in AuraComply. AI Act class: borderline; under the Commission's draft guidelines probably not high-risk as described; high-risk if the operator is a CER critical entity and the system directly performs a safety function — see [`ai-act-classification.md`](ai-act-classification.md).

---

## 1. Bottom line

- **Whose personal data?** Not customers'. The only people in the records are **staff**: the dispatcher who approves a recommendation and the SOC analysts who detect, classify and report the incident.
- **Is a DPIA mandatory?** **Borderline.** None of the GDPR Art. 35(3) cases applies. Of the nine WP248 criteria, two can be argued: *vulnerable data subjects* (employees) and *systematic monitoring* (each approval is attributable to a person). Two criteria usually mean a DPIA is expected. The AEPD list (Art. 35(4)) gives a similar picture: two of its criteria are arguable (§2).
- **Recommendation:** do a **short DPIA** (sections 3–5 below are its skeleton). It is cheap, and the same analysis is needed anyway for the works council: in Germany, the introduction and use of technical systems intended to monitor employees' behaviour or performance is subject to co-determination (BetrVG § 87(1) Nr. 6); in Spain, ET art. 64.5.f (prior report on systems of work organisation and control) is the closest provision for the approval logs; art. 64.4.d (algorithms affecting working conditions) applies only if the records were used for decisions about staff (author's reading; confirm with Legal).
- **Design answer to the main tension** (immutable log vs. right to erasure): **keep personal data out of the chain.** People appear only as pseudonymous references; the mapping lives in the operator's identity system, which can delete it. The kernel does not enforce this: an actor reference is free text screened only for structural PII (§5), so the pseudonymous format is the operator's policy.

---

## 2. Screening (threshold assessment)

| Test | Result | Note |
|---|---|---|
| Art. 35(3)(a) systematic and extensive evaluation with legal or similarly significant effects | No | The AI evaluates wind, not people. |
| Art. 35(3)(b) large-scale special categories / criminal data | No | |
| Art. 35(3)(c) large-scale monitoring of publicly accessible areas | No | |
| WP248: evaluation or scoring | No | |
| WP248: automated decision with legal effect | No | |
| WP248: **systematic monitoring** | **Arguable** | Approvals and incident actions are logged per person, permanently. |
| WP248: sensitive data | No | |
| WP248: large scale | No | A handful of staff. |
| WP248: matching or combining datasets | No | Unless the pseudonym mapping is joined with HR performance data. **Prohibit that by policy.** |
| WP248: **vulnerable data subjects (employees)** | **Yes** | Power imbalance with the employer. |
| WP248: innovative technology | Arguable | AI system + tamper-evident ledger. |
| WP248: prevents exercise of a right | Partly | The chain cannot be edited; erasure must be designed around it (§5). |

**AEPD list (Art. 35(4)).** The list is based on WP248 and complements it; it is not exhaustive. A DPIA is needed in most cases where two or more criteria apply. Only the criteria relevant to this case are shown.

| Test | Result | Note |
|---|---|---|
| AEPD 3: systematic and exhaustive monitoring | Arguable | Approvals and incident actions are logged per person, permanently. |
| AEPD 8: combining or matching datasets | No (prohibited by policy) | No join of the pseudonym mapping with HR data. |
| AEPD 9: vulnerable data subjects | Not listed for employees (WP248 lists them) | The AEPD examples are children under 14, persons with disabilities, social services users and victims of gender-based violence. |
| AEPD 10: new technologies | Arguable | AI system + tamper-evident ledger. |

**Result of the screening:** a short DPIA stays recommended, because two AEPD criteria are arguable (3 and 10) and WP248 treats employees as vulnerable data subjects.

---

## 3. Description of the processing (Art. 35(7)(a))

| Element | Content |
|---|---|
| Purposes | (1) Accountability for AI-assisted operational decisions (AI Act Art. 12/14 as good practice unless high-risk applies; see classification). (2) Evidence of NIS2/NCCS incident handling and reporting deadlines (NIS2 Art. 23). |
| Data subjects | Dispatchers; SOC analysts; possibly the person who sent a report. |
| Personal data | Pseudonymous actor reference (`approver_ref` in `human_oversight_approval/v1` and `human_oversight_override/v1`; `classifier_ref` in `incident_classified/v1`), role, timestamps of actions, the action (approve / reject / override / classify / report). The approver's justification is stored as a hash (`justification_hash`), not as text. **No names, emails or free-text descriptions of people.** |
| Recipients | The operator's compliance and security teams; auditors; competent authorities on request (BSI, as in the kernel case; for Spain, no NIS2 transposition law published in the BOE (checked 2026-10-31)); AuraComply operator (processor, in SaaS mode). |
| Storage | Kernel: hash-chained table in PostgreSQL (per-tenant RLS), JSONL mirror (`AURACOMPLY_LOG_DIR`, D-017), signed head checkpoints (`audit_checkpoints`). Client side, in the SDK buffer directory on the operator's host: `pending.jsonl`, `sealed.jsonl`, `conflicts.jsonl`, `rejected.jsonl`, `checkpoints.jsonl`. |
| Retention | Chain: kept for the evidence period (AI Act Art. 19/26(6): at least six months if high-risk, `AIA-CONS`; NIS2 evidence: per national rules — ⚠️ TO VERIFY). The kernel deletes no chain rows and enforces no minimum or maximum: the period is the operator's policy. Pseudonym mapping: only as long as attribution is needed (e.g. employment + limitation period) — **set by the operator**. |
| Legal basis | ⚠️ TO VERIFY with Legal: Art. 6(1)(c) where a legal obligation requires the record (NIS2 reporting; AI Act if high-risk), otherwise Art. 6(1)(f) legitimate interest (security, accountability) with a balancing test; plus national employee-data rules (Art. 88 GDPR). **Germany:** see note below the table. **Spain:** LOPDGDD art. 87. |
| Processor | In SaaS mode the AuraComply operator processes on the operator's behalf → Art. 28 contract. On-prem: no processor. |

Note — Germany: under CJEU C-34/21, a national rule is a "more specific rule" under Art. 88(1) only if it meets Art. 88(2) (operative part 1; paras 74–75); it needs its own normative content and cannot merely repeat or refer to Arts. 5 and 6 GDPR (paras 65, 71). A rule that fails this test must be left unapplied, unless it is a legal basis under Art. 6(3) GDPR that meets the GDPR's requirements (operative part 2; paras 82, 88–89); without valid specific rules the GDPR applies directly, in the private and public sector alike (para 84). The Court ruled on § 23(1) HDSIG and § 86(4) HBG (Hesse), not on § 26 BDSG: it found that such necessity-based provisions appear to repeat Art. 6(1)(b) and left the final assessment to the national court (paras 80–81); § 26(1) BDSG, quoted in para 11, has near-identical wording. Applying the judgment to § 26(1) sentence 1 BDSG is the prevailing reading in German literature (author's interpretation), not the Court's holding. Consequence: do not rely on § 26(1) sentence 1 BDSG alone; base the processing on Art. 6(1) GDPR (c or f, as above) plus a works agreement (BetrVG § 87(1) Nr. 6) with its own specific safeguards, which must itself meet Art. 88(2). Confirm with Legal. **BDSG status — check before relying:** § 26 has no substantive change; the BDSG was last amended by Art. 3 of the law of 03.07.2026 (BGBl. 2026 I Nr. 199, §§ 62 and 70 only, in force 10.07.2026); an amendment by BGBl. 2026 I Nr. 139 applies from 20.11.2026 (⚠️ TO VERIFY: provisions not checked). No Beschäftigtendatengesetz is in force: the BMAS/BMI draft of 08.10.2024 lapsed and a new draft is announced but not adopted (`BESCHDG-2024`, `BESCHDG-2026`; secondary sources).

## 4. Necessity and proportionality (Art. 35(7)(b))

- **Why attribute actions to a person at all?** Human oversight is only evidence if it is clear *that a competent person* approved (AI Act Art. 14, 26(2) if high-risk; good practice otherwise); incident reports need an accountable author. Fully anonymous records would not serve the purpose.
- **Why pseudonymous and not named?** The chain is permanent and widely readable by auditors; the name is only needed when attribution is actually challenged.
- **Minimisation:** only the action, role, reference and time. No performance scores, no free text about people, no IP addresses in payloads. The kernel's demo uses shift or role references (`dispatcher-shift-b`, `soc-duty-manager`), not per-person ones.
- **Not used for performance evaluation** of dispatchers — written into policy and, in Germany, into the works agreement (Betriebsvereinbarung).

## 5. Risks and measures (Art. 35(7)(c)–(d))

| Risk to the data subject | Measure | Where in AuraComply |
|---|---|---|
| Personal data written into an immutable record by mistake | The kernel rejects structural PII (email, IBAN, card number, US SSN, Spanish NIF/NIE, E.164 phone) before the JSONL mirror and before any database connection; `rationale_summary` (free text, at most 2,000 characters) and customer `x-` tags (lowercase `[a-z0-9._-]`, value ≤ 64, at most 16 per event) are the only human-readable fields, and both are screened | `shared/pii_guards.py` (`find_pii`); `services/aura-compliance/app.py` (validation before any database work); `shared/schemas/agent_decision_v1.py` (`rationale_summary`); D-025; CLAUDE.md §5 |
| Residual: a name, address, non-Spanish ID or national phone number without `+` | Reason **codes** instead of prose; training for operators | `find_pii` is pattern-based, not a guarantee: semantic PII is out of scope by design (`shared/pii_guards.py`) |
| A name entered as an actor reference | Operator policy: a documented pseudonymous format for `approver_ref` and `classifier_ref` | `approver_ref` accepts any string of 1–128 characters and is only screened by `find_pii`, so a name passes (`shared/schemas/agent_decision_v1.py`); "never PII" for `classifier_ref` is a code comment, not a check (`shared/schemas/dora_events_v1.py`) |
| Personal data in the client-side buffer | Include the SDK buffer directory and its backups in the erasure procedure | The SDK does not run `find_pii` itself. Under `buffered`, an event is written to `pending.jsonl` before the kernel checks it; one the kernel refuses (e.g. `pii_pattern_detected`) is moved in full to `rejected.jsonl`, which is never compacted (D-027; `sdk/README.md`, "Note for the data controller") |
| Right to erasure vs. immutable chain | No direct identifiers in the chain; erase the mapping instead. Client side, a `rejected.jsonl` entry can be erased by its `line_id` (each line has its own HMAC, so the rest still verifies); the procedure also asks to check `pending.jsonl`, `conflicts.jsonl` and buffer backups | D-027 (GDPR Art. 17 erasure by `line_id`); `sdk/README.md`. `sealed.jsonl` and `checkpoints.jsonl` are append-only and never overwritten. Why the mapping and not the chain, and whether records become anonymous once it is gone: see §6, "Pseudonymisation" (Recital 26) |
| Access by other tenants | Row-level security per tenant; the app role cannot read other tenants or bypass RLS | D-021; FORCE RLS on `audit_logs`, `audit_log_idempotency` and `audit_checkpoints` (`config/init.sql`) |
| Access by the platform's own staff | Web tier does not hold the database superuser credential; least privilege; the checkpoint signing key is mounted only by a one-shot job | D-021, D-032. Open hardening item: one authentication mechanism grants broader read access than needed; least-privilege review tracked in the kernel repository |
| Function creep: logs used to evaluate staff | Policy + works agreement; no performance metrics per person in AuraComply | Oversight metrics on the roadmap must be **aggregated**, not per person |
| Staff not involved in, or not aware of, the logging | Usage criteria agreed with worker representatives (LOPDGDD art. 87.3); inform staff of what is logged and why (art. 87.3); in Spain, prior report of the works council (ET art. 64.5.f); in Germany, works agreement (BetrVG § 87(1) Nr. 6) | Organisational |
| Re-identification by joining with HR data | Prohibit the join by policy; separate custody of the mapping | Organisational |
| Retention longer than needed | Retention set per purpose; mapping deleted at end of attribution period | The kernel deletes no chain rows and has no retention floor or expiry (`docs/REGULATORY_MAP.md`, Art. 19(1)); local database backups are pruned after 30 days by default (`scripts/backup_pg.sh`, `BACKUP_RETENTION_DAYS`) |
| Logs outside the chain (reverse proxy, app logs) contain IPs or tokens | Set rotation and retention for container logs; restrict access to them; never carry credentials in URLs | The application server's access log can record request details, including credentials carried in URLs, and client IP addresses (default log format: `GUNICORN`); container log retention is not configured, so it depends on the host's configuration. The app never logs a rejected value (CLAUDE.md §5). Caddy enables access logging only through the `log` directive (`CADDY-LOG`); `config/Caddyfile` has none, so Caddy writes no access logs in this deployment, and request details reach logs via the application server only (B16). If a `log` directive with file output is added later, the defaults are `roll_keep` 10 and `roll_keep_for` 2160h (90 days) |
| Security of the records | Hash chain (tamper-evident); HMAC per line in client receipt files under a customer-held key; signed head checkpoints (Ed25519); releases only from tested commits on `main`, with signed images and SBOMs; tokens stored only as SHA-256 | D-003, D-018 (receipts); D-032–D-036 (checkpoints); D-019 and README (release workflow); CLAUDE.md §5 |

**Residual risk (draft assessment):** low, provided the policy measures (no join with HR data, no per-person performance use) are adopted. If not, consult the DPO again; Art. 36 prior consultation is only needed if a high residual risk remains.

---

## 6. Privacy-by-design review of AuraComply (Art. 25)

| Principle | How AuraComply implements it | Gap / next step |
|---|---|---|
| Data minimisation by design | Payloads hold references and hashes (e.g. `justification_hash`); `rationale_summary` and `x-` tags are the only human-readable fields, both screened and length-capped | Publish a "what not to log" guide with reason-code examples |
| Privacy by default | PII rejection at the kernel boundary is always on, not a setting | The SDK does not screen locally: a refused event stays in full in `rejected.jsonl` until the controller erases it |
| Pseudonymisation | Supported by design (actor references), not enforced: `approver_ref` accepts any string of up to 128 characters. Under GDPR Recital 26, pseudonymised data are still personal data; only anonymous data fall outside the GDPR. Sealed records carrying pseudonyms are therefore in scope, and the erasure strategy is to erase the mapping key, not to edit the hash chain | Document a recommended format and where the key lives. Erasing the key does not by itself make the records anonymous: Recital 26 counts all means reasonably likely to be used, including singling out, and application server access logs (IPs, timestamps) or the small number of staff could allow re-identification. ⚠️ TO VERIFY per deployment: anonymity after key erasure |
| Integrity and confidentiality (Art. 5(1)(f), 32) | Hash chain, RLS, least privilege, HMAC receipts, signed releases, signed head checkpoints (D-032–D-036, kernel v0.6.0) | Least-privilege review of one authentication mechanism's read access (tracked in the kernel repository) |
| Storage limitation | Erasure path for `rejected.jsonl` (D-027); database backups pruned after 30 days by default | Retention floor + documented expiry policy (roadmap) |
| Accountability (Art. 5(2)) | Every event sealed and verifiable; decision log in DECISIONS.md | This document, once reviewed |

---

## 7. DPIA vs FRIA (study note)

| | DPIA (GDPR Art. 35) | FRIA (AI Act Art. 27) |
|---|---|---|
| Who | Any controller whose processing is likely high-risk | Only certain deployers of high-risk AI: public-law bodies, private entities providing public services, and Annex III 5(b)–(c) (credit, insurance); Annex III point 2 systems are excluded (Art. 27(1), `AIA-CONS`) |
| Scope | Rights and freedoms affected by **processing personal data** | **All fundamental rights** affected by the AI system's use |
| Here | Short DPIA recommended (staff data) | Not required: Art. 27(1) excludes Annex III point 2 systems, even if high-risk |
| Link | Art. 27(4), as amended by Reg. (EU) 2026/1744, lets a FRIA cross-reference or include parts of a GDPR DPIA | |

## 8. Key points

- **First question in any DPIA:** *whose* personal data? Here the AI is about wind, but the **logs** are about people — the governance layer creates the privacy question.
- **WP248 rule of thumb:** two criteria → expect a DPIA. Employees are "vulnerable" because of the power imbalance.
- **Immutable logs and GDPR are compatible if you design for it:** no direct identifiers in the chain; erase the key, not the record.
- **Germany:** anything that *can* monitor employees needs the works council (BetrVG § 87(1) Nr. 6) — often the real blocker for logging projects, more than the GDPR itself.

---

## Resumen (ES)

Este documento es la EIPD (evaluación de impacto relativa a la protección de datos) del caso de uso energético; en el texto inglés se llama DPIA. Un modelo prevé la generación eólica y recomienda limitar la producción. Un operador (dispatcher) aprueba cada recomendación y el equipo SOC gestiona y notifica los incidentes cibernéticos. Todo queda sellado en AuraComply.

**Conclusión.** No hay datos de clientes. Los únicos datos personales son los del personal: el dispatcher que aprueba y los analistas SOC. La obligación de hacer una EIPD es dudosa: no se da ningún caso del art. 35(3) RGPD. Recomendación: hacer una EIPD breve. Es barata, y el mismo análisis hace falta para la representación de los trabajadores.

**Por qué.** De los nueve criterios de WP248, dos son defendibles: seguimiento sistemático (cada aprobación se atribuye a una persona, de forma permanente) y personas vulnerables (los empleados, por el desequilibrio de poder con el empleador). Con dos criterios, normalmente se espera una EIPD. En la lista de la AEPD (art. 35(4)) son defendibles el criterio 3 (seguimiento sistemático y exhaustivo) y el 10 (nuevas tecnologías). La lista de la AEPD no incluye a los empleados como colectivo vulnerable; WP248 sí.

**Base jurídica.** ⚠️ TO VERIFY con Legal: art. 6(1)(c) RGPD cuando una obligación legal exige el registro (notificación NIS2; AI Act si es de alto riesgo); si no, art. 6(1)(f), interés legítimo, con ponderación. Además se aplican las normas nacionales sobre datos de empleados (art. 88 RGPD).

- **España:** LOPDGDD art. 87. Los criterios de uso se acuerdan con los representantes de los trabajadores y se informa al personal de qué se registra y por qué (art. 87.3). Para los registros de aprobación, la norma más cercana es el informe previo del comité de empresa sobre sistemas de organización y control del trabajo (ET art. 64.5.f). El art. 64.4.d (algoritmos que afectan a las condiciones de trabajo) solo se aplica si los registros se usaran para decisiones sobre el personal (lectura del autor; confirmar con Legal).
- **Alemania:** la introducción y el uso de sistemas técnicos destinados a controlar el comportamiento o el rendimiento de los empleados requieren la codeterminación del comité de empresa (BetrVG § 87(1) Nr. 6). Según la sentencia C-34/21 del TJUE, una norma nacional solo es una "norma más específica" del art. 88(1) si cumple el art. 88(2); no basta con repetir o remitir a los arts. 5 y 6 RGPD. Si no lo cumple, no se aplica, salvo que sea una base jurídica del art. 6(3) RGPD que cumpla los requisitos del RGPD. El Tribunal se pronunció sobre normas de Hesse (§ 23(1) HDSIG y § 86(4) HBG), no sobre el § 26 BDSG. Aplicar la sentencia al § 26(1), frase 1, BDSG es la lectura dominante en la doctrina alemana (interpretación del autor), no lo que resolvió el Tribunal. Consecuencia: no apoyarse solo en el § 26(1), frase 1, BDSG; usar el art. 6(1) RGPD (c o f) más un acuerdo de empresa (Betriebsvereinbarung) con garantías propias, que también debe cumplir el art. 88(2). Confirmar con Legal. Una modificación del BDSG (BGBl. 2026 I Nr. 139) se aplica desde el 20.11.2026 y sus disposiciones no se han revisado (⚠️ TO VERIFY). No hay ninguna ley de datos de empleados (Beschäftigtendatengesetz) en vigor.

**Riesgos principales y medidas.**

- *Datos personales escritos por error en un registro inmutable.* El kernel rechaza PII estructural (email, IBAN, número de tarjeta, SSN de EE. UU., NIF/NIE, teléfono E.164) antes de guardar nada. Funciona por patrones y no es una garantía: un nombre o una dirección pueden pasar. Medida: códigos de motivo en lugar de texto libre, y formación de los operadores.
- *Un nombre usado como referencia de actor.* `approver_ref` acepta cualquier texto. Medida: política del operador con un formato seudónimo documentado.
- *Datos personales en el buffer del SDK, en el lado del cliente.* El SDK no filtra PII; un evento rechazado por el kernel se guarda completo en `rejected.jsonl`. Medida: incluir el directorio del buffer y sus copias en el procedimiento de supresión.
- *Uso de los registros para evaluar al personal, o cruce con datos de RR. HH.* Medida: prohibirlo por política y, en Alemania, en el acuerdo de empresa. Las métricas de supervisión deben ser agregadas, no por persona.
- *Logs fuera de la cadena.* El log de acceso del servidor de aplicaciones puede registrar detalles de las peticiones, incluidas credenciales que viajen en la URL, y la IP del cliente; la retención de los logs del contenedor no está configurada. Medida: rotación, retención y acceso restringido a esos logs; no llevar nunca credenciales en la URL.

Riesgo residual (borrador): bajo, si se adoptan las medidas de política (sin cruce con datos de RR. HH., sin uso para evaluar el rendimiento). Si no, volver a consultar al DPD.

**Seudonimización y supresión.** El registro inmutable choca con el derecho de supresión. La respuesta es de diseño: las personas aparecen solo como referencias seudónimas, y la tabla de correspondencia está en el sistema de identidades del operador, que puede borrarla. Se borra la clave, no la cadena. El kernel no impone el formato seudónimo: es política del operador. Según el considerando 26 RGPD, los datos seudonimizados siguen siendo datos personales. Borrar la clave no convierte por sí solo los registros en anónimos: cuentan todos los medios razonablemente probables, incluida la singularización, y los logs de acceso (IP, horas) o el pequeño número de empleados podrían permitir reidentificar a alguien.

**Puntos pendientes.**

- Base jurídica: confirmar con Legal (⚠️ TO VERIFY).
- BGBl. 2026 I Nr. 139: disposiciones no revisadas (⚠️ TO VERIFY).
- Anonimato tras borrar la clave: comprobarlo en cada despliegue (⚠️ TO VERIFY).
- Plazo de conservación de la evidencia NIS2: depende de las normas nacionales (⚠️ TO VERIFY). En España no hay ley de transposición de NIS2 publicada en el BOE (comprobado el 2026-10-31).
- Considerando 26 RGPD: leído en privacy-regulation.eu; falta cotejarlo con EUR-Lex (⚠️ TO VERIFY).

Interpretación técnica, no asesoramiento legal.

---

## Sources (accessed 2026-10-20 unless stated)

Consultation date per source in [`references.md`](../references.md).

- Regulation (EU) 2016/679 (GDPR), ELI http://data.europa.eu/eli/reg/2016/679/oj — https://eur-lex.europa.eu/eli/reg/2016/679/oj (`GDPR`) — Art. 5, 6, 17, 25, 28, 32, 35, 36, 88; Recital 26 (`GDPR-R26`: read on privacy-regulation.eu on 2026-11-05, verified by author; ⚠️ TO VERIFY against EUR-Lex).
- Article 29 Working Party, *Guidelines on DPIA* (WP248 rev.01), endorsed by the EDPB (Endorsement 1/2018, 25 May 2018) — https://www.edpb.europa.eu/our-work-tools/general-guidance/endorsed-wp29-guidelines_en (`WP248`), accessed 2026-11-03.
- AEPD, *Listas de tipos de tratamientos de datos que requieren evaluación de impacto relativa a protección de datos (art 35.4)* (`AEPD-LIST`), accessed 2026-11-03 — criteria 3, 8, 9, 10.
- Regulation (EU) 2024/1689 (AI Act), consolidated version of 27/07/2026, ELI http://data.europa.eu/eli/reg/2024/1689/2026-07-27 — https://eur-lex.europa.eu/legal-content/EN/AUTO/?uri=CELEX:02024R1689-20260727 (`AIA-CONS`) — Art. 12, 14, 19, 26(2), 26(6), 27(1), 27(4); Art. 27(4) as amended by Reg. (EU) 2026/1744 (`OMNIBUS`).
- Betriebsverfassungsgesetz § 87(1) Nr. 6 — https://www.gesetze-im-internet.de/betrvg/__87.html (`BETRVG`), accessed 2026-11-03.
- Bundesdatenschutzgesetz § 26: change list — https://www.buzer.de/gesetz/12636/l.htm (`BDSG-CHG`); last amendment, BGBl. 2026 I Nr. 199 — https://www.recht.bund.de/bgbl/1/2026/199/VO.html (`BGBL-2026-199`); accessed 2026-11-05.
- Beschäftigtendatengesetz status (secondary sources, law-firm blogs): Esche Schümann Commichau, 22.10.2024 — https://www.esche.de/news-wissen/esche-blog/es-tut-sich-was-referentenentwurf-fuer-ein-beschaeftigtendatengesetz-vorgelegt (`BESCHDG-2024`); Riehn Legal, 28.06.2026 — https://riehnlegal.blog/content/artikel/?item=beschaeftigtendatenschutz-2026-der-zweite-anlauf-zum-eigenen-gesetz-und-was-er-fuer-dich-bedeutet (`BESCHDG-2026`); accessed 2026-11-05.
- CJEU, judgment of 30 March 2023, C-34/21, EU:C:2023:270, InfoCuria (ES) — https://infocuria.curia.europa.eu/tabs/document/C/2021/C-0034-21-00000000RP-01-P-01/ARRET/272066-ES-1-html (`CJEU-C34-21`), accessed 2026-11-05, verified by author.
- Caddy documentation, `log` directive — https://caddyserver.com/docs/caddyfile/directives/log (`CADDY-LOG`), accessed 2026-11-05.
- Estatuto de los Trabajadores (Real Decreto Legislativo 2/2015, consolidated text), art. 64.4.d, 64.5.f, 64.6 — https://www.boe.es/buscar/act.php?id=BOE-A-2015-11430 (`ET`), accessed 2026-11-03.
- LOPDGDD (Ley Orgánica 3/2018), art. 87 — https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673 (`LOPDGDD`), accessed 2026-11-03.
- Gunicorn settings reference (`accesslog`, `access_log_format`) — https://gunicorn.org/reference/settings/ (`GUNICORN`), accessed 2026-11-03.
- AuraComply (kernel v0.6.0, commit `1c6c37b`, re-checked 2026-11-03): DECISIONS.md D-003, D-017, D-018, D-019, D-021, D-025, D-027, D-032–D-036; CLAUDE.md §5; `shared/pii_guards.py`; `shared/schemas/agent_decision_v1.py`; `shared/schemas/dora_events_v1.py`; `services/aura-compliance/app.py`; `config/Caddyfile`, `config/init.sql`; `scripts/backup_pg.sh`; `sdk/README.md`; `docs/REGULATORY_MAP.md`; `docs/use-cases/energy-nis2.md`, `scripts/demo_energy_nis2.py`.

---

## Change log

- 2026-11-13: wording of open kernel weaknesses made non-exploitable before publication (T4.4); risks and measures unchanged.
- v0.5 (2026-11-12): Spanish summary added (T2.8).
- v0.4 (2026-11-05): GDPR Recital 26, BDSG § 26 status, CJEU C-34/21 and Caddy access logging applied (T2.7 part 2).
