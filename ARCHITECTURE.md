# Architecture: Phase 1, open times without patient data

Proposed 2026-12-15. Merging this pull request approves the design; the open choices are listed under [Decisions for the founder](#decisions-for-the-founder).

**The SQL here has not been run.** PostgreSQL is not installed on the development machine yet. The first implementation ticket must run it against real PostgreSQL before any code depends on it.

## The design in brief

- Providers publish open times. Patients search them, then book through the provider's own booking page or by phone.
- Our database holds nothing about patients. Finnish rules appear to treat a healthcare booking as a patient record, with duties too heavy for a first version.
- One FastAPI process serves the API and the built React files from one domain. One PostgreSQL database stores everything.
- Providers log in with a one-time email link. The founder creates and checks each provider.
- The main product risk is out-of-date times. Listings hide themselves when a provider stops confirming them.

## How it works

1. A provider publishes open times, such as Tuesday 9:00 to 12:00 in 30-minute slots.
2. A patient filters by city, specialty and date, and picks a time.
3. The patient follows the provider's booking link or calls the number shown. The page says clearly that the time is not reserved until the provider confirms it.
4. The provider marks the time as filled, which deletes it and adds one to a daily total.

Step 4 depends on the provider remembering. We cannot see their real calendar, so some listed times will already be taken. That is the price of holding no patient data.

## Database schema

Times use `timestamptz`, which stores an exact instant; screens show Europe/Helsinki time.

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
  id                     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  city_slug              text NOT NULL REFERENCES cities (slug),
  specialty_slug         text NOT NULL REFERENCES specialties (slug),
  display_name           text NOT NULL CHECK (length(display_name) BETWEEN 1 AND 120),
  street_address         text NOT NULL CHECK (length(street_address) BETWEEN 1 AND 200),
  postal_code            text NOT NULL CHECK (postal_code ~ '^[0-9]{5}$'),
  booking_url            text CHECK (booking_url ~ '^https://' AND length(booking_url) <= 500),
  booking_phone          text CHECK (booking_phone ~ '^\+[0-9]{7,15}$'),
  status                 text NOT NULL DEFAULT 'draft'
                         CHECK (status IN ('draft', 'active', 'paused')),
  licence_checked_on     date,          -- when we checked their right to practise
  calendar_confirmed_at  timestamptz,   -- when they last said "my times are correct"
  created_at             timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT active_needs_licence_check
    CHECK (status <> 'active' OR licence_checked_on IS NOT NULL),
  CONSTRAINT active_needs_a_way_to_book
    CHECK (status <> 'active' OR booking_url IS NOT NULL OR booking_phone IS NOT NULL)
);
CREATE INDEX providers_browse_idx ON providers (city_slug, specialty_slug)
  WHERE status = 'active';

-- Every row is an open time. Filling or withdrawing a time deletes its row, so
-- we never hold a record saying "someone has an appointment at 10:00".
CREATE TABLE time_slots (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  provider_id  bigint NOT NULL REFERENCES providers (id) ON DELETE CASCADE,
  starts_at    timestamptz NOT NULL,
  ends_at      timestamptz NOT NULL,
  created_at   timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT slot_length_sane
    CHECK (ends_at >= starts_at + interval '5 minutes'
       AND ends_at <= starts_at + interval '4 hours'),
  -- A provider's open times cannot overlap. '[)' includes the start but not
  -- the end, so 10:00-10:30 and 10:30-11:00 can sit side by side.
  CONSTRAINT slots_no_overlap
    EXCLUDE USING gist (provider_id WITH =,
                        tstzrange(starts_at, ends_at, '[)') WITH &&)
);
CREATE INDEX time_slots_starts_idx ON time_slots (starts_at, id);

-- One total per provider, day and event. No times, and nothing about visitors.
-- "day" is the day the event happened, not the day of the appointment.
CREATE TABLE daily_totals (
  provider_id  bigint NOT NULL REFERENCES providers (id) ON DELETE CASCADE,
  day          date NOT NULL,
  event        text NOT NULL CHECK (event IN
                 ('published', 'filled', 'withdrawn',
                  'link_click', 'phone_click', 'reported_taken')),
  total        integer NOT NULL DEFAULT 0 CHECK (total >= 0),
  PRIMARY KEY (provider_id, day, event)
);

-- Providers and the founder. Patients have no accounts.
CREATE TABLE accounts (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email        text NOT NULL UNIQUE CHECK (email = lower(email)),
  role         text NOT NULL CHECK (role IN ('provider', 'admin')),
  provider_id  bigint UNIQUE REFERENCES providers (id) ON DELETE CASCADE,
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
```

Choices worth knowing:

- **There is no bookings table.** Adding one later does not disturb these tables. The [earlier full-booking design](docs/decisions/001-architecture/full-booking-design.md) shows how, though its privacy rules must change first.
- **The database refuses overlapping open times.** This is an *exclusion constraint*: like `UNIQUE`, except that it also rejects overlapping values. It prevents confusing listings. It cannot prevent double-bookings, because bookings happen elsewhere.
- **Filled times are deleted, not marked.** Keeping "this psychologist was booked at 10:00" would be an appointment record without a name. Daily totals answer our questions without it.

## Keeping listings honest

A listing that is often wrong will lose patients quickly, so freshness is built in:

- A time appears only if it is in the future and its provider confirmed their calendar in the last three days.
- Only pressing "my times are correct", shown beside the full list, counts as confirming. Closing one time says nothing about the others.
- Each listing shows when it was last confirmed, such as "confirmed today at 9:15".
- Patients can press "this time was already taken". It adds one to a daily total and shows the founder which listings to check.
- Providers see a warning when their listings are about to disappear. Reminder emails can come later.

Search uses this query, which is also the definition of "open":

```sql
SELECT s.id, s.starts_at, s.ends_at, p.id AS provider_id, p.display_name,
       p.street_address, p.postal_code, p.booking_url, p.booking_phone,
       p.calendar_confirmed_at
  FROM time_slots s
  JOIN providers p ON p.id = s.provider_id
  JOIN cities c    ON c.slug = p.city_slug
 WHERE s.starts_at > now()
   AND s.starts_at >= :from_time AND s.starts_at < :to_time
   AND p.city_slug = :city AND p.specialty_slug = :specialty
   AND p.status = 'active' AND c.is_live
   AND p.calendar_confirmed_at > now() - interval '3 days'
   -- Later pages only: continue after the last row already shown.
   -- AND (s.starts_at, s.id) > (:last_start, :last_id)
 ORDER BY s.starts_at, s.id
 LIMIT 50;
```

## Phase 1 API

Paths start with `/api/v1`. Errors look like `{"code": "slot_overlap", "message": "..."}`. Any endpoint can return `422` for invalid input. Provider and admin endpoints return `401` without a login and `403` for the wrong role.

**Public**

| Method and path | Purpose | Main errors |
| --- | --- | --- |
| `GET /cities`, `GET /specialties` | Filter options | |
| `POST /slots/search` | Open times by city, specialty and date range, with the provider's booking link and phone; at most 31 days, paginated | `422 range_too_long` |
| `POST /events` | Add one to a provider's daily total: link click, phone click or "already taken" | `404`, `429` |

Search uses `POST`, with the filters in the request body, because web addresses are routinely written to logs. This keeps "searched for psychologists" out of them. For the same reason, there are no public provider pages yet: an address like `/providers/12` would record who looked at which psychologist. The React app must also keep filters and provider IDs out of its page addresses.

**Login**

| Method and path | Purpose | Main errors |
| --- | --- | --- |
| `POST /auth/login-link` | Email a link. Always returns `202`, so it never reveals who has an account | `429` |
| `POST /auth/session` | Exchange the link for a session | `401` |
| `GET /auth/session`, `DELETE /auth/session` | Who am I; log out | |

**Providers**

| Method and path | Purpose | Main errors |
| --- | --- | --- |
| `GET /provider/slots?from=&to=` | Own open times | |
| `POST /provider/slots` | Publish a date range: weekdays, start, end, slot length, at most 31 days. All times or none | `409 slot_overlap` |
| `POST /provider/slots/{id}/close` | Filled or withdrawn: delete the time and add one to the total. To undo, publish it again | `404` |
| `POST /provider/calendar/confirm` | "My times are correct" | |

**Admin**

| Method and path | Purpose | Main errors |
| --- | --- | --- |
| `GET /admin/providers`, `POST /admin/providers` | List with daily totals; create a draft with its login | `409 email_in_use` |
| `PATCH /admin/providers/{id}` | Edit, record the licence check, activate or pause, switch the login off or on | `404`, `409 not_ready` |

Only an admin can change a booking link or phone number. Otherwise, someone who broke into a provider's inbox could send patients to a fake site.

A command-line script creates the first admin account.

## Login and permissions

Providers and admins get a single-use link, valid for 15 minutes. The page asks for a button press first, because email scanners open links automatically. The link's secret sits after the `#`, which browsers do not send to servers, so it stays out of access logs. It is used up by one `DELETE ... WHERE expires_at > now() RETURNING`, so it cannot be used late or twice.

The session lasts seven days. It uses a cookie that scripts cannot read (`HttpOnly`), sent only over HTTPS (`Secure`), with `SameSite=Lax`. Requests that change data also check the `Origin` header, which stops other websites from acting as the user. Every request checks `is_active`, and switching a login off, or changing its email address, deletes its sessions and unused links.

We store no passwords, but each account is only as safe as its inbox. Admin inboxes must use two-factor login, though our system cannot enforce that.

**Keeping providers apart:** provider identity always comes from the session, never from the request. Using another provider's slot ID returns `404`, and a test must prove it.

## Privacy

This is engineering input, not legal advice.

**Why no patient data.** The Deputy Data Protection Ombudsman's [decision TSV/3/2019](https://www.edilex.fi/tsv/20232003) treats healthcare booking data as health data and patient records. It concerned a clinic's own booking system, under an earlier version of the act. The [Client Data Act](https://laki.ai/fi/lainsaadanto/saadoskokoelma/2023/703) sets a 12-year retention time for appointment documents and a 1 October 2026 deadline for healthcare providers to start storing those notified to the client in Kanta, the national health-record system. We read the act's original 2023 text, not later amendments.

**Our reading is that Phase 1 falls outside those duties**, because an open time says nothing about any patient. A lawyer should confirm this before the pilot.

GDPR still applies, because providers are people and every visitor has a network (IP) address:

| Topic | Design |
| --- | --- |
| Visitor addresses | Used in memory for rate limiting, never saved by our app. Our host may keep its own logs. Knowing what it stores, and for how long, is a condition for launch |
| Cookies and trackers | None for patients. No third-party analytics, fonts, maps or scripts |
| Leaving our site | Booking links send no information about the page the patient came from (`rel="noreferrer"`) |
| Providers' data | Proposed legal basis: our agreement with the provider. They can ask for a copy, a correction or deletion |
| Providers who leave | One action pauses the listing and switches off the login, so their times vanish at once. Their data is then deleted within 30 days, after the founder approves |
| Backups | Deleted data survives until old backups expire. The privacy notice must state the host's period |
| Login emails | The email service sees provider addresses. It must be in the EU, with a data processing agreement |
| Past times | Deleted daily |
| Daily totals | Deleted after 13 months, so a year can be compared with the last |

One scheduled command runs daily. This is a timer, not a job queue:

```sql
DELETE FROM time_slots WHERE ends_at < now();
DELETE FROM daily_totals WHERE day < current_date - interval '13 months';
DELETE FROM login_tokens WHERE expires_at < now();
DELETE FROM sessions WHERE expires_at < now();
```

## Measuring whether it works

- **Filled rate:** times marked filled, out of all times published. It includes times the provider filled without us.
- **Reported as taken:** how often patients found a listed time was gone. Not everyone will report it, so also check a sample with providers.
- **Clicks:** how often patients moved on to the provider. A click is not a booking, and bots and repeat clicks inflate it.
- **The honest check:** ask each pilot provider every two weeks how many new patients mentioned us.

## Options rejected

| Option | Why it lost | When it would win |
| --- | --- | --- |
| **Full booking now** | Likely needs strong identification, 12-year retention, Kanta and system registration before we know anyone wants it | The pilot shows demand and a lawyer has confirmed the rules |
| **Patients send a booking request** through us | A name and a chosen provider is still patient data, so the same rules are likely to apply | Same as above |
| **Connecting to providers' existing booking systems** | More accurate, but each system needs its own agreement and code | Several pilot providers use the same system and it offers a connection |
| **Django** instead of FastAPI | With no bookings, there is even less login and admin work to save, and you know Python and SQL already | You want a full back office soon |

The React frontend stays in either case.

## Hosting

Choose before the pilot; nothing in the code depends on it. Scalingo in Paris leaves no server to maintain. UpCloud in Helsinki keeps data in Finland but needs one server looked after. With no patient data, the simpler choice is easier to justify, so **Scalingo is recommended**.

If full booking comes later, review hosting again, because requirements for patient records may be stricter. The [earlier comparison](docs/decisions/001-architecture/full-booking-design.md#hosting) has the details and prices.

## Decisions for the founder

Merging accepts these recommendations unless you comment otherwise.

| Decision | Recommendation |
| --- | --- |
| **Test by hand before building?** | **Yes.** Pick one specialty and five providers, collect their open times by daily message, and publish a simple page. After four weeks, build this only if providers kept replying and can name new patients |
| Framework | FastAPI, with React for the frontend |
| Hide times not confirmed recently | After three days |
| Who edits booking links and phone numbers | Admin only |
| Automatic deletion (on the ask-first list) | Past times daily, totals after 13 months |

**Ask providers before building the calendar:**

1. What appointment lengths do you offer, and do first visits take longer?
2. Do you need breaks between patients?
3. Which booking and patient record system do you use, and is it connected to Kanta?
4. How many slots went unfilled last week?
5. Would you keep open times up to date here if patients booked through your own system?

If most answer no to question 5, this design does not work and should not be built.

**Ask a lawyer before the pilot:** does this version stay outside the Client Data Act, including our daily totals of filled times, and is our privacy notice enough? Questions about full booking can wait.

## First tests to write

These need real PostgreSQL:

1. Overlapping open times are refused, including when two requests arrive together.
2. Closing a time deletes it and adds one to the total, in one transaction. A new time can take its place.
3. Times disappear when the provider has not confirmed for three days. Closing one time does not count as confirming.
4. Provider A cannot close or list provider B's times.
5. A provider without a licence check, or without a link or phone number, cannot go live.
6. Switching off a login or changing its email ends its sessions at once, and an expired link is refused.
7. After a search and a click, no visitor address or search filter is in our database or our app's logs.
