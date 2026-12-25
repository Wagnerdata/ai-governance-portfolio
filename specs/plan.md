# Plan

Last updated: 2026-10-29

## Structure

```
ai-governance-portfolio/
├── README.md
├── CLAUDE.md                 # rules for any agent working in this repo
├── references.md             # sources with URL and consultation date
├── specs/
│   ├── spec.md
│   ├── plan.md
│   └── tasks.md              # task list and status (project memory)
├── 01-auracomply/
├── 02-energy-use-case/
├── 03-hr-screening-agent/
└── templates/
```

## Work order

1. **01-auracomply:** mapping ISO/IEC 42001 ↔ NIST AI RMF ↔ AI Act (R3). A draft exists.
2. **02-energy-use-case:** AI Act classification, then the DPIA of the energy-nis2 use case (R10). Drafts exist.
3. **03-hr-screening-agent:** fictitious HR case (R12). A draft exists.
4. **Later:** other systems, each in its own folder: Aura RAG, credit risk, AuraIA, Eco-Advisor.

## Cycle for each document

Each step is one commit and is tracked in [`tasks.md`](tasks.md).

1. **Import** the existing draft as it is.
2. **Update** anything out of date against the current AuraComply kernel (v0.6.0, which already includes signed checkpoints).
3. **Verify:** close every `⚠️ TO VERIFY` against a primary source and add the source to [`references.md`](../references.md), or keep the marker.
4. **Summarise** in Spanish (R13).
5. **Review** by the author, then change the folder status in the README.

## Release

The repository becomes public when `01-auracomply` and `02-energy-use-case` have been reviewed. The author changes the visibility on GitHub.
