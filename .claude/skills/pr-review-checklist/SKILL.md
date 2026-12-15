---
name: pr-review-checklist
description: Self-check every agent runs on its own work before opening a pull request. Use when work on a branch is finished and about to be submitted.
---

# Pull request checklist

Run this on your own work before anyone else sees it. It does not replace independent review: you share your own blind spots.

Start by reading the full diff against `main`, not your memory of it: `git diff main...HEAD`

## Scope

- [ ] The branch is named `agent-<role>/<short-task>` and does one thing.
- [ ] Every changed file is within your role's scope, or the description explains why not.
- [ ] No leftover debugging code or unrelated edits.

## Safety

- [ ] **No patient data.** No field, form, log, cookie, analytics tool or third-party script collects anything about a patient.
- [ ] No secrets and no real personal data, including in tests and screenshots.
- [ ] Nothing on the ask-first list in `AGENTS.md` was done without the founder's answer. Link to that answer if there was one.
- [ ] If personal data is touched, `gdpr-data-review` was run and its result is included.

## Correctness

- [ ] Tests ran and pass. Quote the command and the result.
- [ ] New behaviour has tests, and no critical-path test was removed or weakened.
- [ ] Migrations followed `db-migration` and are reversible.
- [ ] Documentation that this change makes wrong was updated.

If a check does not apply, write "not applicable" and why. If one fails, fix it or say so openly. Never tick a box you did not check.

## Risk tier

Use the highest tier that any changed file falls into, following the table in `AGENTS.md`. When unsure, go higher.

## Description

Fill in every section of `.github/pull_request_template.md`. Write for a founder who knows some Python, SQL and git:

- Begin with the problem, then the solution.
- Explain why you chose this approach, and the main alternative you rejected.
- Define new terms in a few words.

Then open the pull request and stop. Only the founder merges.
