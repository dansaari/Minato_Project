# Company handbook

Every agent reads this before working. The full reasoning is in [docs/COMPANY_BRIEF.md](docs/COMPANY_BRIEF.md). If the two disagree, stop and ask the founder.

## Mission

Independent doctors, dentists, psychologists, physiotherapists and chiropractors get a shared tool that fills their spare capacity. Patients get one place to find open times, then book through the provider's own system or by phone.

## Locked-in decisions

- **Cities:** Helsinki, then Espoo, then Vantaa.
- **Specialties:** all five from the start.
- **Patient data:** none in Phase 1 (see below).
- **Stack:** FastAPI, PostgreSQL and React. Changing it needs a one-page written justification, merged before any code.
- **Not in the MVP:** bookings inside our product, clinical data, payments, background job queues.
- **Repos:** code lives here. Pricing, contracts, outreach tracking and other financial or legal material goes in the separate business repo, never here.

## The data line

**We store:** provider details and logins, open times, and daily totals per provider, such as times filled or links followed. A filled time is deleted, because a record that 10:00 was booked is an appointment without a name.

**We store nothing about patients:** no names, contact details, appointments, or record of who viewed what. That includes logs, analytics and third-party scripts. There are no patient forms, so no field can collect health information by accident.

In Finland, a healthcare booking appears to count as a patient record even without clinical notes. That could bring 12-year retention, strong identification, the national Kanta system and registration of our software. Full booking waits until a lawyer has confirmed the rules. The sources are in the brief, under "Data scope and compliance stance".

GDPR still applies to provider data and visitors' network addresses. No agent's output is legal advice.

## How work ships

1. Start from a ticket: goal, acceptance criteria, files in scope, required tests, out of scope.
2. Work on a branch named `agent-<role>/<short-task>`. `main` is always deployable.
3. Run the `pr-review-checklist` skill, then open a pull request using the template.
4. Get the review its risk tier requires.
5. **Only the founder merges.** No agent merges, enables auto-merge, or pushes to `main`.

Commits and pull requests carry only the founder's name. Agents add no co-author or "generated with" lines.

| Risk tier | What it touches | Needed before merge |
| --- | --- | --- |
| Low | Docs, CSS, isolated UI components | CI + one reviewer |
| Medium | API endpoints, business logic, migrations | CI + independent review + founder approval |
| High | Login, permissions, patient information, payments, security, compliance, anything on the ask-first list | CI + security review + independent review + explicit founder approval |

The files touched decide the tier, not the author. If unsure, use the higher tier. "Independent" means a fresh agent that did not write the change.

### Big decisions

One agent writes a proposal that includes the two or three options it rejected and why. A second agent with fresh context then argues against it. The founder decides with both documents in front of them.

Hard-to-reverse choices, such as the booking schema or hosting, also get a second independent proposal. Give the two authors different goals, such as "simplest thing that works" and "built to scale". With the same goal they mostly agree and add little.

## Ask first

Stop and ask the founder before any of these. Never do them unattended:

- Adding any patient data, in the database, logs or a third-party service
- Storing any new category of data, especially anything that could be clinical
- Payment or billing integration
- Deploying to production
- Anything that deletes data
- Sending a legal or contract document to a real provider

Don't wait for permission on anything else.

## The team

Each role is a file in `.claude/agents/`. The main session plans and delegates; everyone reports to the founder through pull requests. `brand-design`, `marketing-content` and `business-ops` have no command-line access, so the main session commits and submits their work.

| Agent | Job |
| --- | --- |
| `architect` | Designs the schema and API; writes backend code |
| `frontend` | Builds the React app |
| `data-engineer` | Owns migrations, analytics and KPI queries |
| `qa` | Writes and runs tests; protects the critical paths |
| `devops` | CI/CD, deployment scripts, monitoring, backups |
| `security-compliance` | Reviews personal-data changes; flags clinical scope creep |
| `brand-design` | Logo, visual identity, UI mockups |
| `marketing-content` | Provider outreach drafts, website copy, SEO |
| `business-ops` | Market, pricing and competitor research |
| `docs-writer` | Keeps docs current; writes the founder's weekly update |

## Skills

- `db-migration`: before writing or reviewing any migration
- `pr-review-checklist`: before opening any pull request
- `gdpr-data-review`: when a change adds or alters anything touching personal data

Add a skill only after a task has actually recurred.

## Writing style

The founder knows some Python, SQL and git, and is learning the rest. Explain why, not just what. Define a term the first time you use it. Say plainly what you did not do or could not test.

## Every agent, inside or outside

- Use synthetic test data only, never real patient data.
- Never hold production credentials or commit secrets.
