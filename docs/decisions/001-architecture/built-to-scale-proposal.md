# Booking schema and hosting: the "built to scale" proposal

**Recommendation:** six tables, with the double-booking rule attached to the *person providing care and the time*, and a managed PostgreSQL database at UpCloud in Helsinki.

A small booking system won't outgrow PostgreSQL soon. Even 1,000 providers taking 10 bookings a day (an invented example) is about 2.5 million rows a year, ordinary for one database. What forces painful rewrites is storing facts in the wrong shape, or not recording them at all. So I build in what is hard to repair, and defer what can simply be added.

## 1. The schema

**This DDL has not been run.** PostgreSQL is not installed here, so I checked it by reading only. Run it on an empty database, with the tests below, before relying on it.

```sql
-- Lets one constraint combine "same provider" (=) with "overlapping time" (&&).
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE cities (
    code text PRIMARY KEY,          -- 'helsinki'
    name text NOT NULL
);

CREATE TABLE specialties (
    code text PRIMARY KEY           -- display names are translated in the frontend
);

-- One row per human being, never one per specialty or address.
CREATE TABLE providers (
    id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    display_name   text NOT NULL,
    specialty_code text NOT NULL REFERENCES specialties (code),
    is_listed      boolean NOT NULL DEFAULT false,
    created_at     timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE locations (
    id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id    uuid NOT NULL REFERENCES providers (id),
    city_code      text NOT NULL REFERENCES cities (code),
    street_address text NOT NULL,
    postal_code    text NOT NULL,
    UNIQUE (id, provider_id)        -- target for the foreign key in slots
);

-- Time a provider offers. Withdraw a slot rather than editing or deleting it.
CREATE TABLE slots (
    id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id  uuid NOT NULL REFERENCES providers (id),
    location_id  uuid NOT NULL,
    starts_at    timestamptz NOT NULL,
    ends_at      timestamptz NOT NULL,
    withdrawn_at timestamptz,
    created_at   timestamptz NOT NULL DEFAULT now(),
    CHECK (ends_at > starts_at),
    FOREIGN KEY (location_id, provider_id)
        REFERENCES locations (id, provider_id),
    UNIQUE (id, provider_id, location_id, starts_at, ends_at),
    CONSTRAINT slots_no_overlap EXCLUDE USING gist (
        provider_id WITH =,
        tstzrange(starts_at, ends_at, '[)') WITH &&
    ) WHERE (withdrawn_at IS NULL)
);

CREATE INDEX slots_search_idx ON slots (starts_at) WHERE withdrawn_at IS NULL;

CREATE TABLE bookings (
    id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    slot_id       uuid NOT NULL,
    provider_id   uuid NOT NULL,
    location_id   uuid NOT NULL,
    starts_at     timestamptz NOT NULL,
    ends_at       timestamptz NOT NULL,

    status        text NOT NULL DEFAULT 'confirmed',
    created_at    timestamptz NOT NULL DEFAULT now(),
    cancelled_at  timestamptz,

    -- Personal data. Blanked by the retention routine.
    patient_name  text,
    patient_email text,
    patient_phone text,             -- international format: +358..., +46...
    erased_at     timestamptz,

    -- The booking's copied details must match its slot exactly.
    FOREIGN KEY (slot_id, provider_id, location_id, starts_at, ends_at)
        REFERENCES slots (id, provider_id, location_id, starts_at, ends_at),

    CONSTRAINT bookings_status_valid
        CHECK (status IN ('confirmed', 'cancelled')),
    CONSTRAINT bookings_cancelled_at_matches
        CHECK ((status = 'cancelled') = (cancelled_at IS NOT NULL)),
    CONSTRAINT bookings_name_length
        CHECK (char_length(patient_name) BETWEEN 1 AND 200),
    CONSTRAINT bookings_email_shape
        CHECK (char_length(patient_email) <= 254
               AND patient_email ~ '^[^[:space:]@]+@[^[:space:]@]+$'),
    CONSTRAINT bookings_phone_shape
        CHECK (patient_phone ~ '^\+[0-9]{6,15}$'),
    CONSTRAINT bookings_contact_or_erased CHECK (
        (erased_at IS NULL
         AND patient_name IS NOT NULL
         AND (patient_email IS NOT NULL OR patient_phone IS NOT NULL))
        OR
        (erased_at IS NOT NULL
         AND patient_name IS NULL
         AND patient_email IS NULL
         AND patient_phone IS NULL)
    ),

    -- THE DOUBLE-BOOKING RULE
    CONSTRAINT bookings_no_double_booking EXCLUDE USING gist (
        provider_id WITH =,
        tstzrange(starts_at, ends_at, '[)') WITH &&
    ) WHERE (status <> 'cancelled')
);

CREATE INDEX bookings_provider_calendar_idx ON bookings (provider_id, starts_at);

INSERT INTO cities (code, name) VALUES ('helsinki', 'Helsinki');
INSERT INTO specialties (code) VALUES
    ('doctor'), ('dentist'), ('psychologist'), ('physiotherapist'), ('chiropractor');
```

### How double-booking is prevented

An **exclusion constraint** is like a unique constraint with a smarter comparison. This one says: no two active bookings may have the same provider and overlapping times. PostgreSQL documents the [same pattern for meeting rooms](https://www.postgresql.org/docs/current/rangetypes.html).

- If two patients book at the same instant, the database accepts one. The other gets error `23P01`, which we show as "that time was just taken".
- `'[)'` includes the start and excludes the end, so 10:00-10:30 and 10:30-11:00 can both be booked.
- The condition is `<> 'cancelled'`, so any status added later blocks time by default.

The booking code must still lock the slot first:

```sql
SELECT provider_id, location_id, starts_at, ends_at
FROM slots WHERE id = $1 AND withdrawn_at IS NULL FOR UPDATE;
```

It then inserts the booking using those values, in the same transaction. The lock stops a provider withdrawing a slot while someone is booking it. Double-booking is prevented even without it. Code must also reject past slots and unlisted providers; the schema does not.

**Tests to run first:** two simultaneous bookings (one must fail), back-to-back slots, rebooking after cancellation, a withdrawn slot replaced by an overlapping one, and blanking a patient's details.

### What I added beyond the minimum

| Addition | Phase that needs it | Cost of adding it later |
| --- | --- | --- |
| Bookings own their provider and time, not just a slot link | 5: other ways to offer time, such as flexible lengths or calendar imports | **High.** Rewrites the most critical table and its safety rule while live |
| One provider row per human, with addresses separate | 3: one person working in Helsinki and Espoo | **High.** Duplicate people must be merged by hand, and duplicates defeat the double-booking rule |
| Random (UUID) ids | 4: ids given to partners | **High once shared.** Ids sit in links and partner systems. |
| Times with time zone (`timestamptz`) | 5: Sweden is an hour behind Finland | **High.** Old times become ambiguous. Costs nothing now |
| `created_at`, `cancelled_at` | 2: judging the pilot | **Impossible.** Unrecorded history can't be recovered |
| International phone format | 5: Sweden | Medium. Means cleaning real patient data |
| Location copied onto bookings | 5: bookings without a slot | Low. Included because the slot check covers it for free |

### What I deliberately left out

Each of these is an addition, not a rewrite:

- **Partner tracking (phase 4).** Add a partners table and an empty-by-default `partner_id` on bookings; empty means "direct". A link to an insurer could count as insurance detail, so it is an ask-first and lawyer question.
- **Clinics or organisations (phase 5).** Add the table, create one per provider, then link. Do it when the first multi-person clinic signs up.
- **Patient accounts.** Contact details stay on each booking, so we keep no patient profile. Add an optional account link later.
- **Multiple specialties per person.** Add a linking table and record the specialty on bookings in the same change. Until then, pick one, never create a second provider row, and don't change it once bookings exist.
- **Time zone and country on cities (phase 5).** Two columns with Finnish defaults. Until then, keep `Europe/Helsinki` in one place in the code.
- **Bookings without a slot.** Make `slot_id` optional. The double-booking rule carries on unchanged.

### Schema options I rejected

1. **A unique rule on `slot_id` alone.** Simplest, and correct while slots never overlap. But protection then depends on slots, so replacing them means rebuilding it.
2. **Storing working hours and calculating free times.** More flexible, but needs rules for breaks, holidays and visit lengths before one provider has asked. Bookings here don't block that move.
3. **A separate database or schema per clinic or country.** Every change repeats many times, and searching across providers, which is the product, gets harder.

## 2. Hosting

**Choose UpCloud Managed PostgreSQL in Helsinki (`fi-hel1`), plus one small UpCloud server running the app.** "Managed" means the host runs the database and its backups.

What I verified in UpCloud's documentation:

- It is offered in [Helsinki, Stockholm and other EU cities](https://upcloud.com/docs/products/managed-postgresql/availability/), so Sweden would not require a new host.
- It [supports `btree_gist`](https://upcloud.com/docs/products/managed-postgresql/supported-extensions/) on PostgreSQL 15-18. The double-booking rule depends on it.
- [Backups](https://upcloud.com/docs/products/managed-postgresql/backups/) run daily, with changes copied about every five minutes. You can restore to any moment in the retention window. Backups from `fi-hel1` are stored in `fi-hel2`, also Helsinki.
- Retention is [3 days on Developer plans and 15 on Standard](https://upcloud.com/docs/products/managed-postgresql/configurations/). Standard can run one to three copies; with several, a [standby takes over](https://upcloud.com/docs/products/managed-postgresql/high-availability/) if the main one fails.
- [Data and backups are encrypted at rest](https://upcloud.com/docs/products/managed-postgresql/encryption/), and [private network access is the default](https://upcloud.com/docs/products/managed-postgresql/connecting/).

**Grow in steps:** a Developer plan with fake data while building, single-copy Standard before real patients, and a second copy when an outage would cost more than it does. Three days of backups is too short for a mistake noticed late. The docs say you can [change resources and add copies](https://upcloud.com/docs/products/managed-postgresql/scaling/) later.

**The trade-off:** you still maintain the app server, including updates and deployment. If the app server dies, the site is down until it is rebuilt, but the data is safe.

### Hosting options I rejected

1. **Render, Frankfurt.** The strongest alternative, with less server work. But [Frankfurt is its only EU region, and a database can't change region](https://render.com/docs/regions) without a new one and a data move. Its [restore window is 3 or 7 days](https://render.com/docs/postgresql-backups), depending on plan. Choose it if server upkeep worries you more.
2. **One Hetzner server in [Helsinki](https://docs.hetzner.com/cloud/general/locations/), running PostgreSQL yourself.** You would own database updates, restores and failover. Hetzner's built-in backups are [daily, with seven kept](https://docs.hetzner.com/cloud/servers/backups-snapshots/overview/), so a failure could lose a day of bookings unless you build more.
3. **A large cloud such as AWS.** More to configure than a solo founder needs. This is my judgement; I did not compare prices or features.

Hosting is easier to reverse than the schema. With plain PostgreSQL, moving means copying the database during a short planned outage.

## 3. What I could not settle

- **Prices.** UpCloud's pricing pages refused my requests. Check its [calculator](https://calc.upcloud.com/cloud-servers?currency=EUR) before deciding; a Standard plan may feel expensive for a pilot.
- **Encryption between app and database.** The pages I read don't describe it. Confirm it before storing real data.
- **Legal status.** "This person booked a psychologist" may itself count as health data under GDPR, even without notes. Ask the lawyer that directly, along with how long to keep bookings. Erased details also remain in backups until those expire.
- **Insurer or county hosting demands.** Unknown until you talk to one.
