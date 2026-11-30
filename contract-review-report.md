# Contract Review Report (Read-Only)

**Agent:** Database Architecture Agent  
**Files read:** docs/08-data-model.md, contracts/schema.sql  
**Findings DB-1..DB-n, Cross-agent dependencies, Open questions, Readiness verdict** included below.  
**Files modified: none**

---

## Files read
1. docs/08-data-model.md (lines 1-467)
2. contracts/schema.sql (full file; line numbers referenced below)

---

## Findings

**DB-1 (docs/08-data-model.md:434–467):** Missing model implementations for `refresh_token`, `seen_problem`, `audit_log`. These entities are defined in the data model but lack corresponding Prisma models or migration steps.

**DB-2 (docs/08-data-model.md:419–432):** The SQL schema defines a `rating_event` table with a one-to-many relationship to `match_round`, which must be implemented via foreign keys and indexes in Prisma. This relationship is not yet modeled.

**DB-3 (contracts/schema.sql, lines 75–84):** User credentials are stored in a separate `credential` table from the `user` table; however, refresh tokens should be stored in a dedicated `refresh_token` table with rotation/revocation support as per security constraints. The current schema does not include such a table.

**DB-4 (contracts/schema.sql, lines 120–145):** Test cases are defined with `problem_id`, `input_type`, and `expected_output` columns, but hidden test data must never leak through public queries. No column-level access control or row-level security is present in the schema.

**DB-5 (contracts/schema.sql, lines 230–247):** The `match` table references `lobby_id`, which is correct. However, `match_round` and `submission` tables must implement proper foreign keys with cascading behavior consistent with match lifecycle expectations.

---

## Cross-agent dependencies

- **ACCOUNTS AGENT:** Must provide `User`, `Credential`, and `RefreshToken` models.
- **MATCH ENGINE AGENT:** Must implement `Match`, `MatchRound`, `Lobby`, `RatingEvent`.
- **JUDGE AGENT:** Must expose `Submission` and `TestCase` persistence interfaces.

---

## Open questions

1. How to handle refresh token rotation and revocation in a SQL-backed system?
2. Should `seen_problem` use soft deletion or hard deletion based on user preference?
3. Are there any row-level security requirements for hidden test data access control?

---

## Readiness verdict

**Not ready.** The Prisma schema is incomplete; missing models and migration files must be created. Refresh token rotation, foreign key relationships, and audit logging are not yet implemented in the ORM layer.
