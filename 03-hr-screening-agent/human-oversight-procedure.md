# Human oversight procedure — candidate screening with TalentFlow

Last updated: 2026-12-26

**Fictitious case:** the employer, TalentFlow, its system and the scenario are invented for illustration. No real company or data. **All thresholds and sample sizes are illustrative** and set by the employer.

**Status:** draft v0.1 · **Owner:** Wagner Campos
**Nature of this document:** technical interpretation, not legal advice. It claims no compliance with any regulation or standard.

Implements [`ai-policy.md`](ai-policy.md) P-04, P-05, P-09–P-11 and risks R02 and R10 in [`risk-register-soa.md`](risk-register-soa.md) (controls A.3.2, A.4.6, A.9.2, A.9.3, ORG.2, ORG.3). Kernel facts are those of AuraComply v0.6.0 (commit `1c6c37b`) as described in [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md) §5–§9 and [`dpia.md`](../02-energy-use-case/dpia.md). All AI Act references are to the consolidated version of 27/07/2026 (`AIA-CONS`).

---

## 1. Purpose, scope and roles

**Purpose:** every shortlist proposed by TalentFlow is decided by a competent person, and the employer can show, with aggregated figures, that the review is real and not a rubber stamp (R02).

**Scope:** every shortlist for every vacancy screened with TalentFlow.

| Role | Task | Authority |
|---|---|---|
| Recruiter (overseer) | Reviews and decides each shortlist; assigned as a competent person (Art. 26(2), `AIA-CONS`) | Approve, change or reject a shortlist; pause screening for their vacancy and escalate |
| Second reviewer | Reviews the monthly sample independently (§3.4) | None over the original decision; reports disagreements |
| Head of Talent Acquisition | Assigns recruiters; runs the monthly sample; first escalation point | Remove a recruiter from oversight duties until retrained |
| AI governance lead | Computes the metrics; reports monthly; handles threshold breaches | Suspend use of the system (P-11) |

**Competence and training** (P-09, P-22; A.4.6). Before a recruiter is assigned, and on each new TalentFlow version:

- how the ranking works and its known limits ([`datasheet.md`](datasheet.md) 1.4–1.6);
- the reason codes and how to read them;
- **automation bias**: the tendency to accept the system's proposal without checking it, and how this procedure counters it;
- no free text about people (P-06); candidates' rights to human review and to contest (P-15).

Training completion is kept by HR (§5).

---

## 2. Procedure per shortlist

| Step | What the recruiter does | How it is recorded in AuraComply (kernel v0.6.0) |
|---|---|---|
| 1 | TalentFlow proposes a shortlist with a score band and reason codes per candidate. | `agent_decision` event (model version, score band, reason codes, pseudonymous candidate references), with a `trace_id` |
| 2 | **Before deciding**, the recruiter looks at the vacancy's job requirements and at the reason codes of the shortlisted candidates **and** of a sample of those not shortlisted. | Not recorded as a separate event |
| 3 | The recruiter decides: **approve** the shortlist, **change** it (add or remove candidates) or **reject** it. | Approve or reject: `human_oversight_approval/v1` (approved or rejected). Change: `human_oversight_override/v1`. Both carry the pseudonymous `approver_ref` and are linked to the `agent_decision` by `trace_id`. The justification is stored only as a hash (`justification_hash`) |
| 4 | **Every change or rejection needs a reason code** from the employer's closed list. No free text about people (P-06). | The reason code is part of the justification whose hash is sealed. The exact field must come from the kernel's typed schemas; this procedure does not invent fields |
| 5 | **No candidate is rejected without a recruiter decision** (GDPR Art. 22, `GDPR`; P-04). A shortlist with no human decision stays open; no status message goes out. | No human-decision event = no decision. Open `trace_id`s are listed in the monthly report (§3) |
| 6 | **Escalate** to the Head of Talent Acquisition when the reason codes do not match the CV, bias is suspected, a candidate contests a result, or the recruiter is unsure. | Kernel v0.6.0 has **no escalate step**. The escalation is recorded in the ATS case; if it becomes an incident, through the incident procedure (P-20) |
| 7 | **Suspend.** A recruiter pauses screening for their vacancy and escalates; the AI governance lead suspends use of the system (P-11). The stop function is tested before go-live and periodically (ORG.3). | Kernel v0.6.0 has **no dedicated halt step**. A halt is recorded through the incident procedure, as an incident event; the kernel therefore does not compute alert-to-halt time |

The stop function is the provider's design duty (Art. 14(4)(e), `AIA-CONS`); the ability to disregard, override or reverse the output is Art. 14(4)(d) ⚠️ TO VERIFY.

---

## 3. Metrics

**The kernel has no oversight metrics yet** (roadmap, [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md) §9.3). The AI governance lead computes them each month from an export of the tenant's sealed events, after checking the chain with `/verify` or `verify_chain.py`. The calculation (script or spreadsheet) is versioned, and its hash is sealed with each report, so an auditor can recompute every figure from the same events.

**Common definitions**

- **Period:** calendar month.
- **Decision:** the first `human_oversight_approval/v1` or `human_oversight_override/v1` event linked by `trace_id` to an `agent_decision` that proposed a shortlist.
- **Aggregated only** (P-05, P-09). Figures are computed over all recruiters together. No figure is computed or reported per `approver_ref`.
- **Minimum aggregation size:** a monthly figure is reported only if it covers at least 30 decisions by at least 5 distinct recruiters (illustrative). Below that, the month is merged with the next one, so no result can point to one recruiter. Distinct recruiters are counted, but their references are never listed.
- **Never used to evaluate recruiters** (P-05). A breach leads to changes in training, workload or the system (§4), never to individual assessment.

### 3.1 Override rate

| Item | Definition |
|---|---|
| Formula | (decisions that change or reject the shortlist) ÷ (all decisions) |
| Unit | % |
| Data source | Change = `human_oversight_override/v1`; reject = `human_oversight_approval/v1` with "rejected"; all decisions = all first decision events in the period |
| Threshold (illustrative) | Below 2 % for two months in a row, or above 40 % in one month |
| Reading | Very low can mean rubber-stamping (R02); very high can mean the model ranks poorly (R11) |

### 3.2 Time to human decision

| Item | Definition |
|---|---|
| Formula | Per decision: timestamp of the decision event − timestamp of the `agent_decision` with the same `trace_id`. Reported as the **median** and the **10th percentile** over the period |
| Unit | Minutes |
| Data source | Event timestamps in the chain |
| Threshold (illustrative) | 10th percentile below the minimum review time *T*min (3.3) |
| Reading | A low 10th percentile shows that a share of shortlists is decided almost at once. The median alone hides this |

### 3.3 Share of decisions faster than the minimum review time

| Item | Definition |
|---|---|
| Formula | (decisions with time to human decision < *T*min) ÷ (all decisions) |
| Unit | % |
| *T*min (illustrative) | 3 minutes per shortlist, set by the employer for the usual shortlist size |
| Data source | As 3.2 |
| Threshold (illustrative) | Above 20 % |

### 3.4 Disagreement rate in the monthly sample (compensating control for R02)

| Item | Definition |
|---|---|
| Sample | Each month, a random sample of decided shortlists: 5 % of decisions, at least 30 (illustrative), drawn by the AI governance lead. The second reviewer sees the shortlist, the CVs' reason codes and the job requirements, **not** the original decision |
| Formula | (sampled shortlists where the second reviewer's decision differs from the original: approve vs change vs reject, or a different set of candidates) ÷ (shortlists in the sample) |
| Unit | % |
| Data source | Sample list (`trace_id`s) and the second reviewer's results. Kernel v0.6.0 has no dedicated step: the result document's hash is sealed in a legacy step's free payload |
| Threshold (illustrative) | Above 15 % |
| Duration | While R02 is rated high (P-10; register B.3) |

---

## 4. Review and escalation

**When a threshold is breached**, the AI governance lead:

1. checks the data: chain verified, export complete, minimum aggregation size met;
2. looks for a cause with the Head of Talent Acquisition, for example workload, a new TalentFlow version, training gaps or a vacancy type the model handles poorly ([`datasheet.md`](datasheet.md) 1.4);
3. agrees measures: retraining for all recruiters, a workload change, a higher sample rate, or a report to TalentFlow (R11);
4. suspends use (P-11) if the breach suggests that candidates are being rejected without a real review (R02, R10), and records it through the incident procedure.

**Monthly report to top management:** all four metrics with the month's figures, threshold breaches and measures taken, open `trace_id`s without a human decision (step 5), and the sample result. The report's hash is sealed in AuraComply.

**Re-rating R02 under B.3.** After three consecutive months with every metric within its threshold and the minimum aggregation size met, the AI governance lead may propose lowering R02's likelihood, for example from 2 to 1, which gives 1×3 = 3, medium. The proposal goes to top management with the three monthly reports, and the DPO reassesses the GDPR Art. 36 point ([`impact-assessment.md`](impact-assessment.md) §7). Until the register is updated and the new rating approved, R02 stays high and the monthly sample continues.

---

## 5. Records and evidence

| Record | Where | Kept for |
|---|---|---|
| Decision and oversight events (`agent_decision`, `human_oversight_approval/v1`, `human_oversight_override/v1`) | AuraComply chain | At least six months; exact period in the retention schedule (P-17; Art. 26(6), `AIA-CONS`). The kernel enforces no retention floor or expiry |
| Reason-code list and justifications | Employer's systems (e.g. the ATS); hash in the chain | Retention schedule |
| Monthly metric reports, calculation version, sample results | AI governance lead; hashes sealed in AuraComply | Retention schedule |
| Escalations | ATS case; incidents through the incident procedure | Retention schedule |
| Halt tests and suspensions | Incident procedure; incident events in AuraComply | Retention schedule |
| Training records | HR | Retention schedule |

Erasure follows P-18: erase the key in the ATS, not the chain.

---

## Sources (IDs from `references.md`)

- `AIA-CONS` — Regulation (EU) 2024/1689 (AI Act), consolidated version of 27/07/2026: Art. 14(4)(e), 26(2), 26(6) as checked; Art. 14(4)(d) ⚠️ TO VERIFY. Status as in [`hr-screening-agent.md`](hr-screening-agent.md) §7.
- `GDPR` — Regulation (EU) 2016/679, Art. 22, 36.
- Related project docs: [`risk-register-soa.md`](risk-register-soa.md) v0.1 (R02, R10, B.3, A.9.2, A.9.3, ORG.2, ORG.3); [`ai-policy.md`](ai-policy.md) v0.1; [`impact-assessment.md`](impact-assessment.md) v0.1; [`datasheet.md`](datasheet.md) v0.1; [`iso42001-nist-mapping.md`](../01-auracomply/iso42001-nist-mapping.md) §5–§9 (kernel v0.6.0, commit `1c6c37b`).

## Change log

- v0.1 (2026-12-26, T3.8): first draft — roles, competence and training; procedure per shortlist with the kernel v0.6.0 recording; four aggregated metrics with definitions and illustrative thresholds; review, escalation and R02 re-rating under B.3; records.
