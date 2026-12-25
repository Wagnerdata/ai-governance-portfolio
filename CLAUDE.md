# Rules for agents in this repository

Last updated: 2026-11-13

This repository is a public AI governance portfolio. These rules apply to any agent that works in it.

## Workflow

- Follow Spec-Driven Development: [`specs/spec.md`](specs/spec.md) → [`specs/plan.md`](specs/plan.md) → [`specs/tasks.md`](specs/tasks.md).
- At the start of each session, read `specs/tasks.md` and say which task is next.
- One task at a time. Show the diff and wait for the author's approval.
- Ask when information is missing. Never invent data about the author, their projects or their experience.
- Reply to the author in Spanish (or Portuguese if they write in Portuguese). Write repository files in English.

## Commits

- One governance document per commit. Setup and scaffolding files may be grouped in one commit.
- Conventional Commits in English (`docs:`, `feat:`, `chore:`, `fix:`).
- Commit only with the author's explicit approval.
- The author always does the push. Never push, and never remove or work around the `git push` deny rule in `.claude/settings.json`.
- `.claude/settings.json` stays versioned: it is evidence of the agent's controls.

## Sources

- Use primary sources: EUR-Lex for EU law, BOE for Spanish law, the official publisher for standards and frameworks.
- Record every source in [`references.md`](references.md) with its URL and the date it was consulted.
- For the AI Act, cite the consolidated version in force and state its date (currently 27/07/2026, see `AIA-CONS` in `references.md`).

## Unverified content

- Anything not verified against a primary source is marked exactly `⚠️ TO VERIFY`.
- This is the only marker allowed in the repository. Never present an unverified reference as certain.

## Legal and certification claims

- Never claim a certification, or compliance with any regulation or standard.
- Documents are a technical interpretation, not legal advice. Use this wording: "Technical interpretation, not legal advice."

## Paid standards

- Never quote or closely paraphrase the text of ISO/IEC or UNE standards.
- Use only clause or control IDs and short titles, with explanations in your own words.

## Privacy and confidentiality

- Never publish personal data: email, phone, address or local file paths.
- Contact appears only as LinkedIn and GitHub.
- No internal data from any employer or client.
- The HR case is fictitious and must always be labelled as such.
- Public-content rule: the repository contains only portfolio results. Never add training providers or course plans, job-search details, employment-agency or immigration matters, language-course status, personal contact data, or internal planning notes. If a task needs such context, keep it out of the files and commit messages.

## Files

- Every file starts with `Last updated: YYYY-MM-DD`. Update it on every change.
