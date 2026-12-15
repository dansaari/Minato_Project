> **Set aside on 2026-12-15. Do not build this.** Finnish rules appear to treat healthcare bookings as patient records, so the 30-day erasure, 13-month deletion and emailed codes below are not suitable. It is kept because the double-booking rules and the questions it raises will help when full booking is designed. `critique.md` argues against an earlier version of this document.

# Architecture: Phase 1 booking MVP

Proposed 2026-12-15. Merging this pull request approves the design; the open choices are listed under [Decisions for the founder](#decisions-for-the-founder).

**The SQL here has not been run.** PostgreSQL is not installed on the development machine yet. The first implementation ticket must run it against real PostgreSQL before any code depends on it.

## The design in brief

- One FastAPI process serves the API and the built React files from one domain. One PostgreSQL database stores everything.
- Patients book as guests after confirming their email with a short code. A secret link then lets them view, cancel or erase the booking.
- Providers log in with a one-time email link. The founder creates and checks each provider.
- PostgreSQL itself refuses to double-book a provider, so a bug in our code cannot cause it.
- The largest open question is legal: "Anna has a psychologist appointment" may count as health data even without clinical notes.

## Database schema

Requires PostgreSQL 15 or newer. Times use `timestamptz`, which stores an exact instant; screens show Europe/Helsinki time.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;  -- needed by slots_no_overlap

CREATE TABLE cities (
  slug     text PRIMARY KEY,
  is_live  boolean NOT NULL DEFAULT false   -- launch switch
);
INSERT INTO cities (slug, is_live) VALUES
  ('helsinki', true), ('espoo', false), ('vantaa', false);

CREATE TABLE specialties (
  slug  text PRIMARY KEY
);
INSERT INTO specialties (slug) VALUES
  ('doctor'), ('dentist'), ('psychologist'), ('physiotherapist'), ('chiropractor');

-- One row per human being, never one per specialty or address.
CREATE TABLE providers (
  id                  bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  city_slug           text NOT NULL REFERENCES cities (slug),
  specialty_slug      text NOT NULL REFERENCES specialties (slug),
  display_name        text NOT NULL CHECK (length(display_name) BETWEEN 1 AND 120),
  street_address      text NOT NULL CHECK (length(street_address) BETWEEN 1 AND 200),
  postal_code         text NOT NULL CHECK (postal_code ~ '^[0-9]{5}$'),
  status              text NOT NULL DEFAULT 'draft'
                      CHECK (status IN ('draft', 'active', 'paused')),
  licence_checked_on  date,   -- when we checked their right to practise
  created_at          timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT active_needs_licence_check
    CHECK (status <> 'active' OR licence_checked_on IS NOT NULL)
);
CREATE INDEX providers_browse_idx ON providers (city_slug, specialty_slug)
  WHERE status = 'active';

-- A slot that exists is offered. To withdraw it, delete it.
CREATE TABLE time_slots (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  provider_id  bigint NOT NULL REFERENCES providers (id),
  starts_at    timestamptz NOT NULL,
  ends_at      timestamptz NOT NULL,
  created_at   timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT slot_length_sane
    CHECK (ends_at >= starts_at + interval '5 minutes'
       AND ends_at <= starts_at + interval '4 hours'),
  -- Rule 1. '[)' includes the start but not the end, so 10:00-10:30
  -- and 10:30-11:00 can sit side by side.
  CONSTRAINT slots_no_overlap
    EXCLUDE USING gist (provider_id WITH =,
                        tstzrange(starts_at, ends_at, '[)') WITH &&),
  -- Looks redundant, but the foreign key in Rule 3 needs a unique target.
  CONSTRAINT slots_fk_target UNIQUE (id, provider_id, starts_at, ends_at)
);
CREATE INDEX time_slots_starts_idx ON time_slots (starts_at);

CREATE TABLE bookings (
  id                      uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  slot_id                 bigint,
  -- Copied from the slot; Rule 3 forces the copies to match.
  provider_id             bigint NOT NULL REFERENCES providers (id),
  starts_at               timestamptz NOT NULL,
  ends_at                 timestamptz NOT NULL,

  status                  text NOT NULL DEFAULT 'confirmed'
                          CHECK (status IN ('confirmed', 'cancelled')),
  cancelled_at            timestamptz,
  cancelled_by            text CHECK (cancelled_by IN ('patient', 'provider')),

  patient_name            text CHECK (length(patient_name) BETWEEN 1 AND 100),
  patient_email           text CHECK (length(patient_email) BETWEEN 3 AND 254
                                  AND patient_email = lower(patient_email)),
  patient_phone           text CHECK (patient_phone ~ '^\+[0-9]{7,15}$'),  -- optional
  manage_token_hash       bytea UNIQUE CHECK (octet_length(manage_token_hash) = 32),

  privacy_notice_version  text NOT NULL,
  consented_at            timestamptz NOT NULL,
  erased_at               timestamptz,
  created_at              timestamptz NOT NULL DEFAULT now(),

  -- Rule 3: a booked slot cannot move or disappear.
  CONSTRAINT booking_matches_slot
    FOREIGN KEY (slot_id, provider_id, starts_at, ends_at)
    REFERENCES time_slots (id, provider_id, starts_at, ends_at)
    ON DELETE SET NULL (slot_id),           -- naming the column needs PostgreSQL 15
  CONSTRAINT confirmed_needs_slot
    CHECK (status = 'cancelled' OR slot_id IS NOT NULL),

  CONSTRAINT cancel_fields_agree
    CHECK ((status = 'cancelled') = (cancelled_at IS NOT NULL)
       AND (status = 'cancelled') = (cancelled_by IS NOT NULL)),
  -- Personal details are all present, or all erased. Phone is optional.
  CONSTRAINT erasure_is_complete
    CHECK ((erased_at IS NULL) = (patient_name IS NOT NULL)
       AND (erased_at IS NULL) = (patient_email IS NOT NULL)
       AND (erased_at IS NULL) = (manage_token_hash IS NOT NULL)
       AND (erased_at IS NULL OR patient_phone IS NULL)),
  -- An upcoming booking must be cancelled before it is erased.
  CONSTRAINT no_anonymous_upcoming_booking
    CHECK (erased_at IS NULL OR status = 'cancelled' OR erased_at >= ends_at)
);
-- Rule 2: at most one confirmed booking per slot. Cancelled rows do not count.
CREATE UNIQUE INDEX one_confirmed_booking_per_slot
  ON bookings (slot_id) WHERE status = 'confirmed';
CREATE INDEX bookings_slot_idx     ON bookings (slot_id);
CREATE INDEX bookings_calendar_idx ON bookings (provider_id, starts_at);
CREATE INDEX bookings_email_idx    ON bookings (patient_email)
  WHERE patient_email IS NOT NULL;

-- Providers and the founder. Patients never appear here.
CREATE TABLE accounts (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email        text NOT NULL UNIQUE CHECK (email = lower(email)),
  role         text NOT NULL CHECK (role IN ('provider', 'admin')),
  provider_id  bigint UNIQUE REFERENCES providers (id),
  is_active    boolean NOT NULL DEFAULT true,
  created_at   timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT provider_role_has_provider
    CHECK ((role = 'provider') = (provider_id IS NOT NULL))
);

-- Only SHA-256 hashes are stored, so a leaked table contains no usable login.
CREATE TABLE login_tokens (
  token_hash  bytea PRIMARY KEY CHECK (octet_length(token_hash) = 32),
  account_id  bigint NOT NULL REFERENCES accounts (id) ON DELETE CASCADE,
  expires_at  timestamptz NOT NULL
);
CREATE TABLE sessions (
  token_hash  bytea PRIMARY KEY CHECK (octet_length(token_hash) = 32),
  account_id  bigint NOT NULL REFERENCES accounts (id) ON DELETE CASCADE,
  expires_at  timestamptz NOT NULL
);

-- Short-lived codes proving that a patient controls an email address.
CREATE TABLE email_codes (
  email          text PRIMARY KEY CHECK (email = lower(email)),
  code_hash      bytea NOT NULL,   -- HMAC: a hash that also needs a server secret
  attempts_left  smallint NOT NULL DEFAULT 5 CHECK (attempts_left >= 0),
  expires_at     timestamptz NOT NULL
);
```

Choices worth knowing:

- **There is no `patients` table.** It would gradually link one person's psychologist, dentist and doctor visits into a profile. We do not need that, and without it erasing someone is simple.
- **A phone number is optional.** Only the booked provider sees it. If a provider falls ill at 08:00, an email may not stop a 09:00 patient.
- **Each provider has one specialty, address and login.** A person never gets a second provider row, because overlaps are checked per row. Their specialty cannot change once they have bookings, or old bookings would appear to change too.
- **Some fields go beyond the brief's list:** consent, cancellation and erasure records. So does the short-lived table of email codes. None of it is clinical, but it needs your approval.

## Why double-booking is impossible

Three database rules work together:

1. **A provider's slots cannot overlap.** An *exclusion constraint* is like `UNIQUE`, except that it also rejects overlapping values.
2. **A slot has at most one confirmed booking.** A *partial unique index* checks uniqueness only among confirmed rows.
3. **A booked slot cannot move or vanish.** The booking's copy of the times must match the slot, so editing the slot is refused. Deleting it would blank `slot_id`, which `confirmed_needs_slot` refuses.

Booking is one statement inside a transaction:

```sql
INSERT INTO bookings (slot_id, provider_id, starts_at, ends_at, patient_name,
                      patient_email, patient_phone, manage_token_hash,
                      privacy_notice_version, consented_at)
SELECT s.id, s.provider_id, s.starts_at, s.ends_at,
       :name, :email, :phone, :token_hash, :notice_version, now()
FROM time_slots s
JOIN providers p ON p.id = s.provider_id
JOIN cities c    ON c.slug = p.city_slug
WHERE s.id = :slot_id AND s.starts_at > now() AND p.status = 'active' AND c.is_live
RETURNING id;
```

| Situation | Result |
| --- | --- |
| Two patients book the same slot together | The second waits for the first, then fails with `23505`, which the API reports as "slot taken" |
| A booking is cancelled and the slot rebooked | The cancelled row no longer counts, so a new booking succeeds |
| A provider publishes overlapping slots | Rejected with `23P01` |
| A provider deletes a slot while someone books it | Only one succeeds |

The brief describes locking the slot. Rule 2 gives the same protection: PostgreSQL makes the second booking wait, so a separate `SELECT ... FOR UPDATE` is unnecessary.

The API turns the remaining database errors into clear answers: `23503` (the slot was deleted during booking) becomes `slot_not_found`, and `23514` (deleting a booked slot) becomes `slot_booked`.

**What the database cannot see** is a provider's other calendar. If they also fill 10:00 by phone, that is a real-life double-booking. During the pilot, providers must reserve the slots they list for us.

## Phase 1 API

Paths start with `/api/v1`. Errors look like `{"code": "slot_taken", "message": "..."}`. Any endpoint can return `422` for invalid input, and protected ones return `401` without a valid login or token.

**Patients**

| Method and path | Access | Purpose | Main errors |
| --- | --- | --- | --- |
| `GET /cities`, `GET /specialties` | Public | Filter options | |
| `GET /slots?city=&specialty=&provider_id=&from=&to=` | Public | Open future slots, at most 31 days, paginated | `422 range_too_long` |
| `GET /providers/{id}` | Public | Active provider's profile | `404` |
| `POST /email-codes` | Public, rate-limited | Email a six-digit code, valid 10 minutes. Always returns `202` | `429` |
| `POST /bookings` | Email code | Book with slot, name, email, optional phone, consent and notice version. Returns the secret link once | `401 code_invalid`, `404 slot_not_found`, `409 slot_taken`, `409 booking_limit`, `422 consent_required` |
| `POST /bookings/links` | Email code | Lost link: issue new links for that address's bookings. Old links stop working | `401 code_invalid` |
| `GET /bookings/current` | Booking token | See everything held on the booking | |
| `PATCH /bookings/current` | Booking token | Correct the name or phone number | |
| `POST /bookings/current/cancel` | Booking token | Cancel; repeating it is harmless | `409 already_started` |
| `POST /bookings/current/erase` | Booking token | Cancel if upcoming, then erase personal details | `409 in_progress` |

**Login**

| Method and path | Access | Purpose | Main errors |
| --- | --- | --- | --- |
| `POST /auth/login-link` | Public, rate-limited | Email a link. Always returns `202`, so it never reveals who has an account | `429` |
| `POST /auth/session` | Login token | Exchange the link for a session | `401` |
| `GET /auth/session`, `DELETE /auth/session` | Session | Who am I; log out | |

**Providers**

| Method and path | Purpose | Main errors |
| --- | --- | --- |
| `GET /provider/calendar?from=&to=` | Own slots and bookings | |
| `POST /provider/slots` | Publish a date range: weekdays, start, end, slot length, at most 31 days. All slots or none | `409 slot_overlap` |
| `DELETE /provider/slots/{id}` | Withdraw an unbooked slot | `404`, `409 slot_booked` |
| `POST /provider/bookings/{id}/cancel` | Cancel and email the patient. Removes the slot unless `reopen_slot` is set. Reports whether the email was sent | `404`, `409 already_started` |
| `POST /provider/bookings/{id}/resend-cancellation` | Send the cancellation email again | `404`, `409 not_cancelled` |

**Onboarding (admin only)**

| Method and path | Purpose | Main errors |
| --- | --- | --- |
| `GET /admin/providers`, `POST /admin/providers` | List; create a draft with its login | `409 email_in_use` |
| `PATCH /admin/providers/{id}` | Edit, record the licence check, activate or pause, switch the login off or on | `404`, `409 licence_check_missing`, `409 has_bookings` |

The founder onboards providers, because self-registration adds risk for little gain with 10-20 of them. A command-line script creates the first admin account. Admin endpoints never return patient details.

**Emails** are sent straight after the booking is saved, with a short timeout. If sending fails, the booking stands and the page says so while still showing the link. Nothing retries automatically, which is the cost of having no job queue. If a provider's cancellation email fails, their screen warns them, shows the patient's contact details and offers to send it again.

## Login and permissions

**Patients** first enter a code sent to their email, so a mistyped address cannot hand the booking to a stranger. The slot is not held while they do this. A code is used up when the booking succeeds and allows five wrong attempts, and requests are limited per email and per network address.

They then receive a random 256-bit token per booking. It sits after the `#` in the link, which browsers do not send to servers, so it stays out of access logs. Anyone holding the link controls that booking. Emails therefore leave out the provider and specialty.

**Providers and admins** get a single-use link, valid for 15 minutes. The page asks for a button press first, because email scanners open links automatically. The session then uses a cookie that scripts cannot read (`HttpOnly`), sent only over HTTPS (`Secure`), with `SameSite=Lax`. Requests that change data also check the `Origin` header, which stops other websites from acting as the user.

A login link is used up by a single `DELETE ... RETURNING`, so two requests cannot both use it. Sessions last seven days. Every request checks `is_active`, and switching a login off also deletes its sessions. Login and code emails are sent after the response, so response time does not reveal who has an account.

We store no passwords, but each account is only as safe as its inbox. Admin inboxes must use two-factor login, though our system cannot enforce that. Admins should also need an authenticator-app code before real patient data arrives.

**Keeping providers apart:** provider identity always comes from the session, never from the request. Asking for another provider's record returns `404`, and a test must prove it.

**Abuse:** each email address can hold at most three upcoming bookings. The limit is checked only after the code is entered, so it reveals nothing to someone using another person's address.

## Options rejected

| Option | Why it lost | When it would win |
| --- | --- | --- |
| **Django** instead of FastAPI | You chose FastAPI, SQL stays visible, and emailed links and codes need custom code in either | You want a fuller back office, or want less of the login code to be ours |
| **Patient accounts** | They link one person's visits across specialties, and add passwords and recovery | Patients return often and ask for a history |
| **Calculating free times from working hours** instead of stored slots | Needs rules for breaks, holidays and visit lengths before one provider has asked | Providers need flexible appointment lengths |

**Django is the closest call.** Sessions, disabling users and protection against forged requests come built in, and the critique of this document leans towards it. Switching later means a rewrite, so decide before code exists. With FastAPI, migrations use Alembic, its usual companion.

## Hard-to-reverse choices: the second opinion

A second architect designed the schema and hosting with the goal "built to scale".

| Topic | This proposal | Built to scale | Recommendation |
| --- | --- | --- | --- |
| Overlap rule | On slots; bookings must match a slot | Also directly on bookings | Keep this one. Bookings already store provider and time, so the extra rule can be added later |
| Addresses | One, on the provider | Separate `locations` table | Keep this one, unless you already know providers who work at two addresses |
| Provider IDs | Numbers | Random UUIDs | Keep numbers. Booking IDs are already UUIDs; partners can be given a separate ID |
| One row per person | Adopted | Yes | Both agree |
| Hosting | Scalingo, Paris | UpCloud, Helsinki | Decide before the pilot, as below |

**The shared weak point is fixed-length slots.** A physiotherapist offering 60-minute first visits and 30-minute follow-ups must guess the mix in advance. Ask about three providers how they schedule before building the calendar.

### Hosting

Both options run PostgreSQL for you. Running it yourself on a cheaper server was rejected, because backups and updates are the jobs a solo founder is most likely to skip.

| | Scalingo, Paris | UpCloud, Helsinki |
| --- | --- | --- |
| You maintain | The app and its settings | The app and one server |
| Cost | [App and database each from €7.20 a month](https://scalingo.com/pricing) before tax, on 2026-12-15 | Not confirmed; get a quote |
| Restore window | [7 days on Starter](https://doc.scalingo.com/databases/about/backup-policies) | [3 days on Developer, 15 on Standard](https://upcloud.com/docs/products/managed-postgresql/configurations/) |
| Encryption at rest | Not confirmed for Starter | [Yes](https://upcloud.com/docs/products/managed-postgresql/encryption/) |
| Concern | Starter's 98% uptime target allows about 14 hours of downtime a month, and its [data agreement](https://scalingo.com/data-processing-agreement) lists US companies | You patch a server |

**Recommendation: Scalingo**, if its encryption and data agreement check out, because it leaves you no server to maintain. Compare the plans you would really run, not the cheapest ones. This can wait: nothing in the code depends on it, and moving means copying the database during a short outage.

## Privacy

This is engineering input, not legal advice.

**A booking may itself be health data.** In [case C-21/23](https://curia.europa.eu/jcms/upload/docs/application/pdf/2024-10/cp240159en.pdf), the EU's top court treated online orders of pharmacy-only medicine as health data. Applying that to a psychologist booking is our inference, but a cautious one. It would bring in GDPR's stricter Article 9 rules even though we store no clinical notes.

| Topic | Design |
| --- | --- |
| Consent | An unticked box. Without it the API refuses the booking. We store the time and notice version |
| Access | The manage page shows everything held on the booking |
| Erasure | The patient's link cancels if needed, then blanks name, email, phone and token |
| Retention | Personal details are blanked 30 days after the appointment; the remaining row is deleted after 13 months |
| Providers who leave | Their login is deleted at once, and their profile when their last booking row is deleted |
| Logs | Never contain names, emails, tokens or request bodies |
| Backups | Erased data survives until old backups expire, so the privacy notice must say so |

One scheduled command runs daily. This is a timer, not a job queue:

```sql
UPDATE bookings
   SET patient_name = NULL, patient_email = NULL, patient_phone = NULL,
       manage_token_hash = NULL, erased_at = now()
 WHERE erased_at IS NULL AND ends_at < now() - interval '30 days';
DELETE FROM bookings WHERE ends_at < now() - interval '13 months';
DELETE FROM time_slots s
 WHERE s.ends_at < now() - interval '13 months'
   AND NOT EXISTS (SELECT 1 FROM bookings b WHERE b.slot_id = s.id);
DELETE FROM login_tokens WHERE expires_at < now();
DELETE FROM sessions WHERE expires_at < now();
DELETE FROM email_codes WHERE expires_at < now();
```

Erased booking IDs are also logged outside the database, so a restored backup can have the same erasures applied again. An older backup may still show such a booking as confirmed, so the replay must cancel it and erase it in one `UPDATE`. Blanked rows still show the provider and time, so treat them as de-identified, not anonymous.

## Decisions for the founder

Merging accepts these recommendations unless you comment otherwise.

| Decision | Recommendation |
| --- | --- |
| Framework | Keep FastAPI; Django is close |
| One address per provider | Yes, unless you know early providers who need two |
| Patient fields, plus the consent, cancellation and erasure records and email codes | Name and email required, phone optional |
| Automatic deletion (on the ask-first list) | Blank after 30 days, delete after 13 months; patients can erase sooner |
| Guest booking, confirmed by an emailed code | Yes |
| Provider login | One-time email link |
| Who can book | Adults booking for themselves, until a lawyer advises otherwise |

**Can wait until before the pilot:** the hosting contract, an EU email provider, and who checks provider licences against which register.

**Ask a lawyer before any real patient:**

- Are these bookings health data, and is consent the right legal basis?
- Does Finnish law treat appointment records held for a provider as patient records? If so, the booking-only assumption needs rethinking.
- Who is the data controller, us or the provider?
- Are the retention periods right, and do we need a formal impact assessment?

## First tests to write

Each needs real PostgreSQL, and the simultaneous cases need two connections:

1. Two patients book one slot at the same moment, and exactly one succeeds.
2. A cancelled slot can be booked again.
3. Overlapping slots are refused.
4. A booked slot cannot be deleted or moved.
5. Provider A cannot see or cancel provider B's bookings.
6. A slot deleted during booking gives `slot_not_found`, and deleting a booked slot gives `slot_booked`.
7. An erasure replayed on a restored, still-confirmed booking succeeds.
8. Switching off a login ends its sessions at once.
