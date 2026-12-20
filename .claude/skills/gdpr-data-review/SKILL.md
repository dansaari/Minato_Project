---
name: gdpr-data-review
description: Privacy review for any change that adds, alters, exposes, logs or shares personal data. Use on pull requests touching provider fields, forms, emails, logs, analytics or third-party services.
---

# GDPR data review

Personal data is anything relating to an identifiable person, including a name, an email address or a network address. GDPR expects us to collect little, for a stated reason, and to delete it when that reason ends.

This review catches problems early. It is not legal advice.

## 1. List what changed

For each field or data flow:

| Data | Whose | Why it is needed | Where it is stored or sent | Who can see it | When it is deleted |
| --- | --- | --- | --- | --- | --- |

An empty cell is a finding.

## 2. Check the no-patient-data line

**Allowed in Phase 1:** provider details and logins, open times, and daily totals per provider that cannot be traced to a person or a specific appointment.

**Never:** anything about a patient. That includes names, contact details, appointments, and who searched for or viewed what.

Look for indirect routes: contact forms, server logs, analytics, cookies, maps, fonts and other third-party scripts. A network address stored next to "searched for psychologists" can reveal something about a person's health.

Anything that crosses this line means **stop and ask the founder**, even if it seems harmless. In Finland, a healthcare booking appears to count as a patient record, with much heavier duties. The sources are in `docs/COMPANY_BRIEF.md`, under "Data scope and compliance stance".

## 3. Check the handling

- [ ] **Minimal:** the feature would not work without this data.
- [ ] **Lawful and explained:** the purpose has a recorded lawful basis, and the privacy policy mentions it.
- [ ] **Restricted:** each provider can change only their own data, enforced on the server and tested.
- [ ] **Encrypted** in transit and at rest.
- [ ] **Kept out of** logs, URLs, error messages and analytics.
- [ ] **Deletable:** it has a retention period, and can be exported, corrected and erased on request.
- [ ] **In the EU:** hosting, backups, and every outside service that receives it. Each such service needs a data processing agreement.
- [ ] **Synthetic** in every test and development environment.

## 4. Before opening to the public

These must all exist: a plain-language privacy notice, encryption in transit and at rest, a retention and deletion policy, EU hosting, and a lawyer's confirmation that the no-patient-data version stays outside health-record rules.

Storing patient data is a later phase with its own legal review. If a change would start it now, the verdict is "founder decision needed".

## 5. Report

Put this in the pull request:

- **Verdict:** pass, changes requested, or founder decision needed
- **Data table** from step 1
- **Findings:** file and line, what could go wrong, suggested fix
- **Not checked:** anything you could not verify
- **Questions for the lawyer**, if any
