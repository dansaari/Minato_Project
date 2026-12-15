---
name: db-migration
description: Safe pattern for writing and reviewing a PostgreSQL migration. Use before creating, editing or reviewing any database schema change.
---

# Database migration

A migration is a versioned script that changes the database's structure. It deserves extra care because code can be rolled back in seconds, while lost data may be gone for good.

## 1. Check whether to ask first

Stop and ask the founder if the migration:

- stores anything about a patient, which Phase 1 does not allow;
- stores a new category of data; or
- deletes anything, including dropping a column or table.

If it touches personal data, also run the `gdpr-data-review` skill.

## 2. Write it

- **One purpose per migration.** Small changes are easier to review and undo.
- **Never edit a migration that has been merged.** Other databases have already run it. Write a new one.
- **Provide a way back.** Every migration has a working downgrade. If the original data cannot be restored, say so clearly in the file and the pull request.
- **Let the database enforce the rules.** Use `NOT NULL`, foreign keys, unique and exclusion constraints. They hold even when two requests arrive together or the code has a bug.
- **Store moments in time as `timestamptz`.** Finland changes its clocks twice a year, and a plain timestamp becomes ambiguous.
- **Read generated migrations line by line.** Tools often mistake a rename for "drop this column, add another", which loses data.

## 3. Avoid blocking a live table

Some changes lock a table, so the site waits until they finish. Once there is real traffic:

- Set a short `lock_timeout`, so the migration gives up instead of queueing everyone behind it.
- Build indexes with `CREATE INDEX CONCURRENTLY`, which must run outside a transaction.
- Add foreign keys and checks as `NOT VALID`, then run `VALIDATE CONSTRAINT` separately.
- Rename or remove in stages: **expand** (add the new column), **migrate** (copy data and switch the code), **contract** (remove the old column in a later release).

## 4. Prove it

On a local database with synthetic data:

1. Upgrade.
2. Downgrade.
3. Upgrade again.
4. Try to break each new constraint and confirm that PostgreSQL refuses.
5. Run the test suite.

## 5. Report it

In the pull request, include what the change does in plain language, the results of step 4, what it locks and for how long, and how to undo it.

## Reviewer's questions

- Does the code currently running still work after this migration? Deployments are never perfectly simultaneous.
- What happens to rows that already exist?
- Does the downgrade really restore the previous state?
- Could any new column hold patient information, especially free text?
