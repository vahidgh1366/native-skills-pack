# PHP + SQLite Panel Engineering

## Fit the stack you have
- Plain PHP + SQLite panels and Telegram bots do not need a framework, Composer autoloading or a queue to be correct. Add tooling only when it removes real risk.
- In WordPress context add strict_types cautiously: core passes loose types and a blanket declaration can turn working hooks into TypeErrors. Test every screen after enabling.
- Model order/payment/registration states as an explicit enum or constant set with allowed transitions; never free-text status.
- Errors go to a log/tracker with context, never to the user screen; no error suppression to hide bugs.

## Schema as executable rules
- Constraints enforce the business rule: UNIQUE for one-owner-per-unit style invariants, CHECK for ranges, foreign keys ON (`PRAGMA foreign_keys=ON` on every connection).
- Money is INTEGER minor units, never float. Timestamps are UTC TEXT or INTEGER, formatted only at display.
- Explicit ON DELETE behavior on every relation; surrogate keys internally, natural identifiers never leak as primary keys.

## Migrations and operations
- Expand then contract: add new column/table, dual-write or backfill, switch reads, drop old only in a later deploy. Never rename/drop in the same deploy as the code change.
- SQLite table-rebuild pattern for constraint changes, inside a transaction, with a backup taken first.
- WAL mode for concurrent readers; respect the single-writer limit with short transactions and busy_timeout.
- Backups are tested restores, not just files: copy, open, run integrity_check, count key rows.
