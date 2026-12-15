# The case against ARCHITECTURE.md

## Overall position

**Changes requested.** Tracing the SQL by hand, I found no way to double-book a slot. The weak parts surround the database: unverified email, failed notifications, access removal and privacy requests. Fix defects 1-6 before merging. Of the main choices, I would change how availability is modelled, add email verification, and lean towards Django.

## Defects to fix

1. **A mistyped email exposes a booking** (Login and permissions). Anna types the wrong address. A stranger receives her secret link, opens it, and sees her name and psychologist. They can also cancel. *Fix:* email a short code and confirm the booking only after it is entered.

2. **A provider's cancellation can go unnoticed** (API, Emails). The email fails, nothing retries, and the patient travels to a cancelled appointment. *Fix:* tell the provider that sending failed, show the patient's contact details, and offer "send again".

3. **The three-booking limit leaks information** (Abuse). Someone tries to book with Anna's email. An early refusal reveals that she already has bookings. They can also use up her allowance to block her. *Fix:* apply the limit only after the email code is entered. Until then, limit by network address.

4. **Reapplying erasures after a restore can fail** (Privacy). Anna erases an upcoming booking, which also cancels it. An older backup still says `confirmed`. The external log holds only IDs, so blanking her details breaks `no_anonymous_upcoming_booking`. *Fix:* the replay must cancel any upcoming confirmed booking and erase it in one `UPDATE`.

5. **No defined way to cut off a login** (Login, API). A provider leaves or their inbox is hacked. `is_active` exists, but no endpoint clearly sets it, no rule says sessions check it, and session length is unstated. *Fix:* set a session lifetime, check `is_active` on every request, and let admins deactivate an account and delete its sessions. Also state that a login token is used up by one `DELETE ... RETURNING`, so two requests cannot both use it.

6. **Some privacy requests have no route** (API, Privacy). A patient who loses the link cannot view or erase the booking, and nobody can correct a misspelt name. Provider names and emails have no deletion rule. *Fix:* add a "resend my links" request that always gives the same answer, a correction action, and a provider retention period.

7. **Two races lack a defined error** (API). If a slot is deleted during booking, PostgreSQL returns `23503` (missing reference). Deleting a booked slot returns `23514` (failed check). *Fix:* map them to `slot_not_found` and `slot_booked`, and test both.

8. **Two claims are too strong.** Overlaps are checked per provider *row*, so one person with two profiles can be double-booked. And `202` for every login request does not fully hide who has an account if sending email makes real accounts respond more slowly. *Fix:* narrow the first claim; send login emails after responding.

## Arguments against the choices, strongest first

**Schema simplifications: the biggest product risk.** Every slot is a fixed row, published a day at a time. A physiotherapist offering 60-minute first visits and 30-minute follow-ups must guess the mix in advance. Publishing daily is a chore, so calendars will go stale. *Instead:* keep slot rows, because they make the double-booking protection simple, but add "copy this week". Ask three providers about appointment lengths before merging. Also copy the specialty onto each booking, because editing a provider's specialty currently changes how old bookings appear.

**Email-only contact.** A provider who falls ill at 08:00 cannot rely on email to stop a 09:00 patient. *Instead:* offer an optional phone number, shown only to that provider and erased with the rest. The brief already allows it. The cost is more personal data.

**FastAPI over Django.** The document says little is left for Django to replace. Defect 5 suggests otherwise: sessions, deactivating users and protection against forged requests come built in, and here they would be written by someone still learning. Django also supports overlap constraints. *Instead:* I would lean towards Django with the same React screens. It is close: emailed login links need extra code either way, the composite foreign key (one spanning several columns) would probably need raw SQL, and Django's admin could expose patient details unless restricted.

**Email-link login.** If email delivery fails, no provider can log in. A stolen admin inbox opens the admin area, and "must use two-factor" is a policy the system cannot enforce. *Instead:* keep links for providers, but require an authenticator-app code for admins.

**Scalingo.** Its pricing page gives the single-node Starter database a 98% availability commitment, which permits roughly 14 hours of downtime a month. The multi-node plan promises 99.96%, so "from €7.20" may not be the price you need. Its data agreement lists US companies, including Cloudflare, which handles IP addresses and traffic data. *Instead:* still choose managed hosting, but price the plan you would really run. I found no good argument for a solo founder running their own server.

**No patient accounts or patients table.** I tried and found no good argument against this for the MVP. Repeat patients retype two fields, and lost links need defect 6's fix. Both beat holding a cross-specialty profile of each person.

**Founder-only onboarding.** I found no good argument against this for 10-20 providers.

## What held up

- Simultaneous bookings, rebooking after cancellation, and deleting a slot during booking all end safely.
- Cancel, erase and the daily clean-up satisfy the constraints, including in-progress appointments, cancelled bookings and removed slots. Defect 4 is the exception.
- A booking cannot point to another provider's slot.
- There are no clinical or free-text patient fields.
- Scalingo lists `btree_gist` as supported.

## What I could not check

- The SQL has not been run.
- Scalingo's prices and encryption at rest: the pages I could read did not show them.
- The court ruling's text, and every legal question. These need a lawyer.
- Whether Scalingo routes customer apps through Cloudflare.
