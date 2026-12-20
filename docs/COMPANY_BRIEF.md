# Company Build Brief: Healthcare Booking Platform

Prepared 2026-12-15. Save this file as `docs/COMPANY_BRIEF.md` in the monorepo. The kickoff prompt at the end refers back to its sections by name.

> **Corrected 2026-12-15: Phase 1 stores no patient data.** The original brief assumed that a booking-only app stays outside Finland's health-record rules. Research suggests it does not (see "Data scope and compliance stance"). Phase 1 now shows open times and sends patients to the provider's own booking page or phone. Full booking moves to a later phase. The kickoff prompt below is kept as it was first used. Wherever this brief still describes patients booking inside our product, this note wins.

## Mission and locked-in decisions

Independent doctors, dentists, psychologists, physiotherapists and chiropractors in Helsinki, Espoo and Vantaa get a shared booking and practice tool that fills their spare capacity; patients get one place to find real, bookable availability across specialties. The MVP deliberately avoids the two things that make healthcare software slow to ship: clinical data handling and payment processing. Those come later, once the simpler version has proven itself.

| Decision | Locked in |
| --- | --- |
| Launch cities | Helsinki, then Espoo, then Vantaa, in that order |
| Specialties at launch | Doctors, dentists, psychologists, physiotherapists, chiropractors, all five from the start |
| Patient data | None in Phase 1: patients book through the provider's own system or by phone. Full booking comes later, built to health-record rules. Never clinical notes, diagnoses or health history |
| Tech stack | FastAPI + PostgreSQL + React by default; an agent may propose and justify an alternative in writing |
| Agent model | Claude Code's native sub-agents (`.claude/agents/`) plus custom Skills for recurring tasks |
| Repos | One private monorepo for code (personal GitHub); a separate private repo for business/financial documents |
| Workflow | Every change goes through a pull request you review and merge. No auto-merge |
| Documentation style | Teaching style: explains why, not just what |

One flag worth keeping in view: launching all five specialties at once is more ambitious than the single-niche wedge argued for earlier (a narrow focus is usually easier to win first). This brief builds for all five from day one, but the roadmap still sequences real provider outreach specialty by specialty, so the first paying customers are concentrated rather than spread thin.

## Tech stack and architecture

Default stack: FastAPI (Python) backend, PostgreSQL database, React frontend.

| Layer | Choice | Why |
| --- | --- | --- |
| API / backend | FastAPI (Python) | One language across backend and agent tooling; async-native; auto-generates an OpenAPI contract the frontend (and later a mobile app) builds against |
| Database | PostgreSQL | Relational data (providers, specialties, time slots, bookings) fits naturally; database-level constraints prevent double-booking, not just application-level checks |
| Frontend | React | The one piece of real interactivity an MVP needs: a live, filterable calendar of availability across many providers would feel clunky server-rendered |
| Background jobs | Not in MVP | A task queue (reminder emails, availability sync) comes once there's a reason to need one. Don't build it speculatively |
| Hosting | Undecided | See Open decisions |

The architecture agent may propose a different stack if it writes a one-page, reviewable justification before any code is written, for example Django instead of FastAPI if its built-in admin panel saves real time on provider-onboarding tools. The default above stands until that PR is merged.

Data flow in one sentence: a provider publishes open times on provider-only screens (FastAPI writes to Postgres), a patient browses them (React reads from FastAPI), and the patient then follows a link or calls the provider to book.

## Repo and GitHub structure

Two private repos under the personal GitHub account: one monorepo for everything that ships code, one separate repo for anything that is money or legal.

- **Monorepo** (e.g. `company-platform`): `backend/`, `frontend/`, `.claude/agents/`, `.claude/skills/`, `docs/`, `infra/` (deployment config), `tests/`
- **Business repo** (e.g. `company-business`, kept separate so a future contractor or hire with code access never sees financials): pricing models, contract templates, provider-outreach tracking, meeting notes
- Branch convention: `main` is always deployable; every change lands on a feature branch (`agent-<role>/<short-task>`) and opens a pull request into `main`
- `AGENTS.md` lives at the monorepo root, with a short `CLAUDE.md` that imports it. It is the company handbook, and its content is described under Governance and workflow

## Agent roster (the "employees")

Ten sub-agents, each a file in `.claude/agents/`, each scoped to one job and one set of allowed tools. All of them report to the founder through pull requests. There is no agent-to-agent reporting line to design.

| File | Role | Scope |
| --- | --- | --- |
| `architect.md` | Architecture & backend lead | Designs schema/API, writes backend code, proposes stack changes with written justification |
| `frontend.md` | Frontend engineer | Builds the React app: public search for open times, provider admin screens |
| `data-engineer.md` | Database & analytics engineer | Owns migrations, the analytics pipeline, weekly KPI queries |
| `qa.md` | QA / test engineer | Writes and runs automated tests; blocks PRs that weaken coverage of the critical paths listed in `qa.md` |
| `devops.md` | DevOps / release engineer | CI/CD, deployment scripts, monitoring, backups |
| `security-compliance.md` | Security & compliance reviewer | Runs the GDPR checklist on every PR touching personal data; flags clinical-data scope creep |
| `brand-design.md` | Brand & product design | Logo, visual identity, UI mockups |
| `marketing-content.md` | Marketing & outreach writer | Provider recruitment emails/scripts, website copy, SEO content |
| `business-ops.md` | Business operations & research | Market research, pricing, unit economics, competitive research |
| `docs-writer.md` | Documentation | Keeps README/docs/AGENTS.md current in teaching style; writes the plain-language update the founder reads |

Each file should contain, at minimum: its mission in one paragraph, what it is and isn't allowed to touch (the frontend agent shouldn't edit `backend/` without flagging why), its definition of done before opening a PR, and the one or two things it must always ask the founder before doing. See Governance and workflow.

## Skills library (recurring-task tools)

Skills live in `.claude/skills/<name>/SKILL.md`. Build them progressively, only once a task has actually recurred, starting with the first three.

**Build first (MVP-critical)**

- `db-migration`: the safe pattern for writing and reviewing a Postgres migration
- `pr-review-checklist`: the checklist every agent runs on itself before opening a PR: tests pass, migrations reversible, no clinical-data fields added, teaching-style description written
- `gdpr-data-review`: run on any PR that adds or changes a field touching personal data

**Build once there's a working MVP**

- `branding`: adapted from the idea in kaankiziltug/logo-design-skill; generates logo/colour/name options for review, never auto-applied
- `provider-outreach`: drafts recruitment emails and call scripts per specialty and city, in Finnish and English
- `weekly-kpi-report`: pulls provider signups, churn and daily totals from Postgres and writes a short report in teaching style explaining what moved and why

**Build with caution, later, if at all**

- `competitive-research`: understanding how Zocdoc, Doctolib or the Finnish chains structure their booking flow. Start with ordinary methods: using the product yourself, reading public help pages, watching how a booking widget behaves in a browser's own dev tools. morluto/rea is a legitimate security-research tool for inspecting app and binary behavior, but pointing it at a competitor's live production system risks breaching their terms of service even when the underlying action looks harmless. If this skill gets built, scope it to systems you own or sites with public API documentation, and have the security-compliance agent sign off before it is ever pointed at a third party.

**Not recommended for now**

- wycoconut/Prompts-For-Software-Engineers and the GODMODE family are useful as reading material for writing better agent prompts, not as skills to install directly. Claude Code's native sub-agents already do what a GODMODE-style multi-model orchestrator does, with far less to maintain. Revisit only if native sub-agents genuinely can't solve something you hit.

## Governance and workflow

Everything ships through a pull request; the founder is the only merge button, and every agent writes its PR description like it is teaching, not just reporting.

`AGENTS.md` (which `CLAUDE.md` imports) must state: the company mission and locked-in decisions, each agent's file and one-line job, the PR rule, and the ask-first list below.

**Ask-first list.** An agent stops and asks before doing any of these, and never does them unattended:

- Adding any patient data, in the database, logs or a third-party service
- Adding any new category of stored data (especially anything that could be clinical)
- Payment or billing integration
- Production deployment
- Anything that deletes data
- Any legal or contract document going to a real provider

**PR description template** (every agent uses it):

1. What changed and why, in teaching style
2. What was tested
3. What was deliberately *not* done, and why (keeps scope honest)
4. Any follow-up this creates

**Weekly (or per-milestone) board update:** a short note from the docs-writer agent covering what shipped, what's blocked, and one decision needed, so the founder can check in like with a small team without reading every PR line by line in a busy week.

## Multi-agent operating model (Claude first)

Claude is the main agent: the default orchestrator and the default worker. Other agents such as Devin are optional, and the founder chooses per ticket who takes it. Whichever agent does the work, it follows the same path: ticket, branch, pull request, checks proportional to risk. The founder is always the merge button. Agents are not asked to debate; the checks are what keep the work honest.

**Shared rulebook.** The company rules live in `AGENTS.md` at the repo root, a plain-text convention many coding agents read. `CLAUDE.md` stays as a short file that imports `AGENTS.md` (Claude Code reads `CLAUDE.md`, not `AGENTS.md`, so the import keeps one source of truth). Skills stay as plain markdown in the repo so they are portable between tools.

**Other agents are optional contractors.** The ten roles in the roster stay as they are; which agent fills a role is a per-ticket choice, not a new file, and any ticket can move between Claude and an outside agent at any time. Add Devin or another agent once CI and a test suite exist, because outside agents need objective gates before they are trusted.

**Model tiers (guidance, not a rule).** Match the Claude model to the job, and adjust as real costs show up:

| Work | Suggested model |
| --- | --- |
| Planning, ticket breakdown, architecture decisions | Strongest available (Fable or Opus) |
| High-tier review: security, compliance, patient data, payments | Strongest available, fresh context |
| Everyday implementation, tests, refactors | Sonnet |
| Docs, outreach drafts, reports, boilerplate | Sonnet |

- The main agent stays thin: it plans, delegates and reports rather than doing all the work itself, so its context stays clean.
- The agent that wrote a change never approves it; review comes from a fresh-context agent, with the founder as the final merge.
- Many parallel agents on the strongest models can use up plan usage limits quickly. Watch usage for a normal week before locking in tiers.
- If a model declines legitimate security-review work, use Opus for that role.

**Free-tier agents (a trial, low tier only).** Candidates to test: Google's Jules or Antigravity free tier, a free Mistral Vibe session, or open-source agents such as Cline or Aider paired with a free model. Devin's core agent is a paid product, so treat it as a later option for well-specified tickets, not as a free helper. Rules:

- Low-tier tickets only: documentation drafts, changelog drafts, boilerplate.
- Public or non-sensitive content only. Free tiers can use prompts and code to improve products, so nothing from the business repo, no secrets and no real data.
- Output goes through the normal PR path: CI first, then a Sonnet pass or the founder's own read.
- Trial one agent on documentation for two weeks. Record the review time each output needs, then keep or drop it on that evidence.
- Free tiers change often. Verify current terms and limits before each trial, and keep nothing in the workflow that breaks if one disappears.

**Risk-based review.** Not every change needs the same process. The tier is set by what the change touches, not by the author.

| Tier | Typical changes | Required before merge |
| --- | --- | --- |
| Low | CSS, documentation, isolated UI components | CI passes + one reviewer |
| Medium | API endpoints, business logic, database migrations | CI + independent code review + founder approval |
| High | Authentication, permissions, patient information, payments, security, compliance | CI + security review + independent review + explicit founder approval |

- **Classify by path, not by self-report.** Path rules (`CODEOWNERS` plus automatic labels) assign the tier, so an agent cannot mark its own risky change as low. Unsure means the higher tier.
- **High tier overlaps the ask-first list.** Anything on that list is automatically high.
- **"Independent" means a different agent run with fresh context, ideally a different vendor.** Different vendors do not guarantee independent thinking, because models share training data and blind spots. Cross-model review is a useful extra signal, not a substitute for automated tests, security scanning and human review, which stay in place.

**Task routing.** Well-specified, bounded, testable work can go to an autonomous agent. Ambiguous, architectural or high-tier work goes to the strongest model with close review from the founder. Tickets are GitHub issues with: goal, acceptance criteria, files in scope, required tests, out of scope.

**Big decisions.** For something like the architecture, the agent writes one proposal that includes the two or three options it rejected and why. A second agent with fresh context then critiques it, told to argue against it. The founder decides with both documents in front of them. A second independent proposal is reserved for hard-to-reverse choices (the booking schema, hosting), and each of the two agents gets a different goal, such as simplest thing that works versus built to scale. Two proposals with the same goal from the same model family mostly agree and add little.

**Hard limits for every external agent.**

- Synthetic test data only; never real patient data in any agent's environment.
- No production credentials; branch protection requires CI and founder approval to merge.
- Before relying on a new agent, give it and one other agent the same three tasks and compare quality, cost and review effort.

## Data scope and compliance stance

Phase 1 stores no patient data at all, which is meant to keep the business out of Finland's health-record rules until demand is proven.

**Stored:** provider names, practice addresses, booking links and phone numbers, login emails, open times, and daily totals per provider, such as times published, times filled and links followed.

**Not stored:** anything about a patient, including name, contact details, appointments, or who looked at which provider. Diagnoses, symptoms, treatment notes, prescriptions, referral letters, and insurance or Kela details stay out in every phase covered by this brief.

Why the line moved: bookings themselves appear to be regulated, even without clinical notes.

- The Deputy Data Protection Ombudsman's [decision TSV/3/2019](https://www.edilex.fi/tsv/20232003) (4 December 2023) treats healthcare booking data as health data and as patient records, and requires booking users to be reliably identified.
- The [Client Data Act 703/2023](https://laki.ai/fi/lainsaadanto/saadoskokoelma/2023/703) sets a 12-year retention time for appointment documents. Its section 102 set 1 October 2026 as the deadline for healthcare providers to start storing them in Kanta, the national health-record system.
- Systems that process patient documents must be [registered before use](https://lvv.fi/en/healthcare-and-social-welfare/registration-of-information-systems).

This comes from the act's original 2023 text and has not been checked by a lawyer. GDPR still applies in Phase 1, because providers are people and visitors have network addresses.

**Before full booking is built**, a lawyer must confirm who is the data controller, how patients must be identified, which providers must use Kanta, how long bookings are kept, and how our system must be classified and registered.

Before Phase 1 opens to the public, the site needs a plain-language privacy notice, encryption, a retention policy and EU hosting. Baseline GDPR steps the security-compliance agent must have in place before any real patient data is collected: a plain-language privacy policy, a clear lawful basis and consent step at booking, encryption in transit and at rest, a data retention and deletion policy, and hosting inside the EU.

This is not legal advice, and no agent's output on this topic is either. Before the pilot, have an actual lawyer confirm that the no-patient-data version stays outside Kanta and health-record obligations in Finland.

## Roadmap and phases

| Phase | Goal | Gate to move on |
| --- | --- | --- |
| 0. Setup | Repos, AGENTS.md, agents and skills scaffolded | AGENTS.md merged; dev environment runs locally |
| 1. MVP build | Searchable open times for all five specialties, provider admin panel, Helsinki-only data. No patient data | A real provider in Helsinki can list open times, and a visitor can get from a time to that provider's own booking page or phone |
| 2. Helsinki pilot | Onboard 10-20 real independent providers across the five specialties | Providers say we fill slots they'd keep paying for; listed times are really free when patients try them |
| 2b. Full booking | Patients book inside our product, built to health-record rules | Pilot shows demand, and a lawyer has confirmed the requirements listed under Data scope |
| 3. Espoo + Vantaa | Expand geography once Helsinki retention looks real | A clear signal from the pilot on which specialty and which providers want to keep paying |
| 4. Payer conversations (parallel, slower) | Approach one insurer or wellbeing county about routing patients to spare capacity in the network | Any real interest. This is the path to something bigger than a subscription-fee tool |
| 5. Scale decision | More Finnish cities, Sweden, or deeper per-provider software (billing, Kela/insurer claims) | Revenue and retention data from phases 2-4 tell you which |

## Notes on the repos linked

- **wycoconut/Prompts-For-Software-Engineers**: a prompt library organized by SDLC stage. Use it as reading material when writing the text inside `.claude/agents/` files; don't clone or run it as-is.
- **neuron-one/GODMODE** (and the GODMODE family generally): the publicly findable versions are multi-LLM chat front-ends, not a company-of-agents framework. Claude Code's native sub-agents already give named roles, task assignment and review. Skip it for now; revisit only if you hit something native sub-agents genuinely can't do.
- **kaankiziltug/logo-design-skill**: a packaged skill for generating a logo and brand identity. A good template for the brand-design agent's skill; adapt its structure rather than reusing its specific output, since the design should be your own.
- **AIshihzong/awesome-reverse-engineer-anything** and **morluto/rea**: REA is a real, actively maintained tool (a TypeScript MCP server/CLI) for having an agent investigate how an app or binary behaves. Legitimate use: your own app, or a system you have explicit permission to test. The caution under Skills library about not pointing it at a competitor's production system without permission applies here.
- Also see https://github.com/dietrichgebert/ponytail (added by the founder; not yet reviewed)

## Day-1 kickoff prompt

Open Claude Code in the monorepo folder (with this file saved as `docs/COMPANY_BRIEF.md`) and paste the block below as the first message.

```markdown
I am the founder, CEO and CTO of [company name — placeholder]. You are my founding
engineering and operations team: a small set of specialized sub-agents that build and
run a healthcare booking platform for independent doctors, dentists, psychologists,
physiotherapists and chiropractors in Helsinki, Espoo and Vantaa, in that order.

The full brief is in docs/COMPANY_BRIEF.md in this repo. Read all of it
before doing anything else. Then, in order:

1. Scaffold the monorepo exactly as described in "Repo and GitHub structure", including
   empty .claude/agents/ and .claude/skills/ directories.
2. Write AGENTS.md at the repo root (plus a short CLAUDE.md that imports it) using the content described in "Governance and
   workflow" — this is the company handbook. Keep it short enough that I will actually
   read it in full whenever it changes.
3. Create each file listed in "Agent roster" under .claude/agents/, with the mission,
   scope and definition-of-done described there.
4. Build the "Build first" skills listed in "Skills library" — db-migration,
   pr-review-checklist, gdpr-data-review — before any product code. These govern how
   every later pull request gets made.
5. Do not write product or application code yet. Instead, have the architecture agent
   open one pull request containing only ARCHITECTURE.md: the proposed database schema
   for booking-only data (providers, specialties, time slots, bookings, cities) and the
   API surface for Phase 1 of "Roadmap and phases". I review and merge that before any
   code is written.
6. After that, every piece of work follows the rule in "Governance and workflow": feature
   branch, pull request, a description of what and why in teaching style, nothing merged
   by an agent itself.
7. Ask me before doing anything on the ask-first list in "Governance and workflow" —
   don't wait for permission on anything else.

Treat me as someone who knows some Python, SQL and git, but is learning the rest as we
go. Explain the reasoning in pull request descriptions and docs, not just the result.
```

## Open decisions to revisit

- Company name and domain: not chosen yet
- Hosting provider and budget (needs an EU-region host; the architecture PR should weigh VPS vs. a managed platform)
- When, if ever, to build the competitive-research skill, and how tightly to scope it
- Whether to form a Finnish company (toiminimi vs. osakeyhtiö) before or after the Helsinki pilot: a question for an accountant or lawyer, not an agent
- Pricing model for providers (flat monthly fee vs. per-booking; Phase 1 cannot measure bookings, so per-booking pricing would have to wait): revisit once the architecture PR and pilot numbers exist
