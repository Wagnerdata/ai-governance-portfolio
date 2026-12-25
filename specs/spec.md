# Specification

Last updated: 2026-10-29

## Goal

A public portfolio of AI governance documents applied to my own audit kernel (AuraComply) and to two use cases:

- **energy-nis2:** use case and demo built on AuraComply (energy sector).
- **HR screening agent:** fictitious case study (fictitious vendor "TalentFlow").

Every document is a technical interpretation, not legal advice. Nothing here is a certification.

## Audience

- Recruiters hiring for AI governance roles in Spain.
- Compliance teams in Spain, especially in the energy sector.

## Requirements

IDs follow the original project brief so changes can be traced. Requirements that do not fit the approved structure are listed under [Deferred](#deferred).

| ID | Requirement | Acceptance criteria |
|---|---|---|
| R1 | Main README | A recruiter understands the profile in 30 seconds. Includes the disclaimer, the folder index with status, contact (LinkedIn and GitHub only) and a Spanish summary. |
| R3 | Mapping in `01-auracomply/`: ISO/IEC 42001 ↔ NIST AI RMF ↔ AI Act | Each row points to concrete evidence in AuraComply (file, test or endpoint) or is marked `⚠️ TO VERIFY`. ISO references use IDs and short titles only. |
| R10 | Energy case in `02-energy-use-case/`: AI Act classification and DPIA of the energy-nis2 use case | Every legal reference is verified against a primary source or marked `⚠️ TO VERIFY`. Shows own judgement from regulated-energy experience, not only a summary of the rules. |
| R12 | HR case in `03-hr-screening-agent/` | Labelled as a fictitious case study in its title and introduction. No real company or personal data. |
| R2, R6, R11 | Templates in `templates/` (document, article, decision record) | Each template can be filled in about 15 minutes. Exact fields are defined when the template is created. |
| R13 | Spanish summary for every document | Each governance document ends with a short "Resumen (ES)". |

## Non-functional requirements

- Clean Markdown; tables readable on GitHub.
- Simple, professional English (B2–C1 reader).
- Every file starts with `Last updated: YYYY-MM-DD`.
- No text copied from paid standards (ISO/IEC, UNE).
- One unverified marker for the whole repository: `⚠️ TO VERIFY`.

## Deferred

| ID | Requirement | Reason |
|---|---|---|
| R1 (part) | Full Spanish version of the README | A short summary is enough until the first documents are published. |
| R2 (part) | Course notes log | Not part of the approved structure. |
| R4 | Mini AI management system for AuraComply | Comes after the mapping (R3) is reviewed. |
| R5 | Hours log and summary script | Not part of the approved structure. |
| R7 | EN–ES glossary | Not part of the approved structure. |
| R8 | `GOVERNANCE.md` inside the AuraComply repository | Depends on R3 being reviewed. |
| R9 | ENS ↔ ISO/IEC 27001 ↔ ISO/IEC 42001 crosswalk | Not part of the approved structure. |
| R10 (part) | Energy analysis based on Eco-Advisor | The energy case is now energy-nis2. Eco-Advisor is in the backlog. |

## Out of scope

- Legal advice.
- Any claim of certification or of compliance with a regulation or standard.
- Real client data, or internal data from any employer.
- Copies of text from paid standards.
- Other systems (Aura RAG, credit risk, AuraIA, Eco-Advisor) until the three current cases are reviewed.
