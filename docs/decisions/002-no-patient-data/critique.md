> Written on 2026-12-15 about the first draft of the no-patient-data design. The nine defects have since been addressed, so the line numbers no longer match.

# The case against the no-patient-data design

**Verdict: changes requested.** Avoiding patient accounts and bookings is sensible. But "we store nothing about patients" is overstated, and the freshness rule can show patients false information. The `gdpr-data-review` result is **founder decision needed**, because of defect 2.

Line numbers refer to `ARCHITECTURE.md` unless stated.

## Defects to fix, most serious first

1. **Confirming one time confirms all of them (Keeping listings honest, line 135).** A provider closes Tuesday 9:00 and forgets that Thursday is full. Closing counts as confirming, so Thursday stays listed for three more days, marked "confirmed today".
   *Fix:* only "my times are correct", pressed beside the full list, updates `calendar_confirmed_at`.

2. **Filled times are appointment records without names (schema, line 74; Privacy, lines 217 and 228).** A `filled` row says someone has an appointment with this psychologist at 10:00, and we keep it for 13 months. `AGENTS.md` line 22 says we store no appointments. The legal reasoning covers only *open* times.
   *Fix:* after the start time, reduce closed rows to daily totals and delete them. Ask the lawyer about filled times specifically.

3. **Web addresses still reveal the provider viewed (API, lines 167 and 170).** Search uses `POST` to stay out of logs, but `GET /providers/12` follows. The host may log a visitor's IP address beside a psychologist's ID. Test 7 checks only our own logs, so it would pass.
   *Fix:* return the booking link and phone in the search results, keep provider IDs out of public page addresses, and make the host's logging terms a launch condition.

4. **Departing providers stay listed (Privacy, line 227).** Switching off the login does not change `status`, and search never checks the login. Their times can show for three more days, and their profile until deletion.
   *Fix:* set `status = 'paused'` in the same transaction.

5. **Login links may leak through logs (Login, line 203).** The design does not say where the token sits. In the normal part of the address, it reaches the host's logs and works until used or expired.
   *Fix:* put it after `#`, which browsers do not send to servers, and submit it by `POST`. The `DELETE` must also check `expires_at > now()`, because clean-up runs only daily.

6. **Changing a login email leaves old sessions alive (line 195).** If an inbox is hijacked and you change the address, the intruder keeps access for up to seven days.
   *Fix:* delete that account's sessions and links when its email changes.

7. **Results after the 50th are unreachable (search query, line 154).** The API promises pages, but the query has no way to continue.
   *Fix:* for later pages, add `AND (s.starts_at, s.id) > (:last_start, :last_id)`.

8. **The privacy table has gaps (lines 221-228).** It omits the email-sending service, backups and the lawful basis for provider data. "Everything deleted within 30 days" fails if backups last longer.
   *Fix:* add all three.

9. **The brief still contradicts the handbook.** Its correction note overrides only the kickoff prompt. `docs/COMPANY_BRIEF.md` still has the old ask-first rule (line 100), "booking-critical paths" (line 58), booking KPIs (line 82) and per-booking pricing (line 254), which we cannot measure. `AGENTS.md` tells agents to stop when the two disagree.
   *Fix:* make the note cover the whole brief, and correct those lines.

## Arguments against the choices

**The product asks providers for double entry.** Those with online booking already publish accurate times, so ours is a worse copy. Those without it must update us between patients. Last-minute gaps, the thing we sell, go stale fastest.

**Success cannot be proven.** Filled times include bookings we did not cause, and clicks are not bookings. Nothing measures how often a listed time was already taken, though the brief's pilot gate depends on it.

**What I would do instead:** build nothing yet. Pick one specialty and five providers. Collect their open times by daily call or message, publish a simple page, and check a sample of times with providers. After four weeks, build this only if providers kept replying and can name new patients. If several share a booking system, explore a connection before building manual entry.

**Legal wording:** the sources support the main claims, with two limits. The Ombudsman's decision concerned a clinic's own booking system and applied the earlier 2021 act. The 1 October 2026 deadline covers appointments *notified to the client*, and has already passed, so check the current text now.

## What held up

- By reading, the SQL is valid. The cascades, overlap rule, closing, reopening and clean-up statements work as described.
- Provider identity comes from the session, and other providers' slots return `404`.
- Admin-only booking links, hashed tokens and the button before login are good choices.

## What I could not check

- The SQL was not run.
- Later amendments to the act, and any host's real logging or backup periods.
- The linked `full-booking-design.md` was missing from the folder I reviewed; confirm it is in the pull request.
- Whether Phase 1 is outside health-record law. This needs a lawyer.
