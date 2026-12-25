# Android Termux Local Runtime Architecture

**Status:** Proposed architecture (documentation only)  
**Target:** Run the Superman application backend and PostgreSQL locally on one Android phone using Termux. The Android APK connects to the backend over loopback.  
**Non-goal of this change:** This document does not implement the migration, change runtime behavior, alter database schemas, or remove Supabase code.

## 1. Goals and constraints

1. A phone-only setup: no laptop, Docker, systemd, paid hosting, or always-on cloud service is required for the local deployment.
2. PostgreSQL data files live in Termux's private app storage, not shared storage.
3. The Node.js backend and PostgreSQL run as separate local processes managed by Termux scripts.
4. The APK talks to the backend at `http://127.0.0.1:<port>` when installed on the same phone. The backend binds to loopback by default.
5. Supabase must not be required at runtime after the migration is complete. The migration must replace both Supabase REST table access and every Supabase RPC used by backend routes/services.
6. Preserve existing application behavior: authentication/authorization, admin roles, wallet ledger, atomic bets, settlement idempotency, audit trail, referrals, casino games, cricket, football and exchange.
7. Cricket provider scores, scorecards, ball-by-ball deliveries and live-score snapshots are transient only. They must not be written to PostgreSQL. Persist only player bets and the minimum immutable references/fields required to settle and audit those bets.
8. Exclude softball fixtures from cricket provider discovery and fixture ingestion.
9. Do not silently create a second cricket wallet. Existing Main Wallet/token behavior remains the source of player balance.
10. The architecture PR must remain unmerged until implementation, migration, tests and an on-device validation pass are completed.

## 2. Target topology

```text
                 Same Android phone
┌────────────────────────────────────────────────────────────┐
│                                                            │
│  Superman APK (Capacitor/WebView)                           │
│       │                                                    │
│       │ HTTP JSON + WebSocket, loopback only               │
│       ▼                                                    │
│  Node.js / TypeScript backend (Termux)                      │
│  127.0.0.1:<API_PORT>                                      │
│       │                                                    │
│       ├── HTTP routes / auth / authorization               │
│       ├── domain services (wallet, games, bets, settlement)│
│       ├── provider adapters (cricket live data, etc.)      │
│       ├── in-memory TTL cache (live scores / scorecards)   │
│       └── PostgreSQL repository interface                 │
│                         │                                  │
│                         ▼                                  │
│              PostgreSQL (Termux process)                   │
│              127.0.0.1:<DB_PORT>                            │
│              $PREFIX/var/lib/superman-postgres             │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

Only the backend may connect to PostgreSQL. The APK must never contain database credentials or connect directly to the database. The default listener is loopback; LAN/public exposure is a separate, explicitly configured deployment profile and is not part of the phone-only default.

## 3. Runtime components and responsibilities

### 3.1 Termux runtime manager

A small set of shell scripts owns lifecycle operations:

- `termux/install.sh`: install supported Termux packages (Node.js, PostgreSQL, Git and required build tools), create app directories and initialize the database cluster once.
- `termux/start.sh`: validate configuration, start PostgreSQL, wait for readiness, apply pending migrations, then start the backend.
- `termux/stop.sh`: stop the backend cleanly, then stop PostgreSQL without deleting data.
- `termux/status.sh`: report process state, PostgreSQL readiness and backend health.
- `termux/backup.sh`: create a timestamped logical PostgreSQL backup and verify that the output is non-empty.
- `termux/restore.sh`: restore only after an explicit confirmation and a safety backup of the current database.
- Scripts must be idempotent, quote paths, fail fast, avoid root-only commands, and never run destructive database initialization over an existing data directory.

Termux package names and PostgreSQL commands must be verified against the supported Termux repository at implementation time. Do not assume systemd, Docker, `service`, or `pg_ctlcluster` exists.

### 3.2 Backend

The existing TypeScript backend remains the application server. The migration introduces a single persistence boundary:

- Domain services depend on repository/service interfaces, not Supabase URLs or PostgREST response shapes.
- A PostgreSQL implementation owns SQL, transactions and row locking.
- Provider adapters own external live-data fetching and normalization.
- The cache is explicitly non-durable and must never be used as the source of truth for balances, bets or settlements.
- The health endpoint reports API readiness and database readiness separately; it must not expose secrets or SQL details.

### 3.3 PostgreSQL

- One local database and one least-privilege application role.
- Bind PostgreSQL to loopback only.
- Use parameterized SQL for all queries.
- Use migrations tracked in source control, with an ordered version table and checksums.
- Use transactions and database constraints for wallet and bet invariants.
- Store monetary values as integer paise or an exact fixed-precision numeric type; never use JavaScript floating-point arithmetic for money.
- Use UTC timestamps in storage and convert only at presentation boundaries.
- Set bounded connection-pool size appropriate for a phone; do not open a connection per request.

## 4. Persistence boundary and domain ownership

The initial migration inventory must be generated from actual code references, not guessed from the current partial PostgreSQL schema.

| Domain | Durable PostgreSQL data | Transient only |
|---|---|---|
| Identity and access | users, credentials/identity references, roles, sessions or refresh-token records as required by current auth | request-local auth context |
| Wallet | account balances, immutable ledger entries, holds/escrow, transaction idempotency keys | computed display summaries |
| Casino games | rounds, bets, settlement records, engine configuration, worker leases/fencing tokens, audit events | animation state and live presentation |
| Cricket | player bets, market/bet references, accepted odds/terms, settlement status, minimal final result reference needed for settlement/audit | provider score, scorecard, deliveries, ball-by-ball feed, live snapshots and polling payloads |
| Football | fixtures/market references needed for bets, player bets, accepted odds, goals/results required for settlement and audit | transient provider polling payloads unless explicitly required for a settled audit record |
| Exchange | markets, orders, matched exposure, status, settlement and audit data | quote streams and derived UI snapshots |
| Referrals/promotions | referral attribution, eligible settled-bet aggregates/entries, bonus and payout ledger records | calculated UI totals |

The final table/column design is an implementation deliverable and must be reconciled with every route, RPC, migration, test and admin report before any legacy persistence path is removed.

## 5. Transaction and consistency rules

1. **Wallet mutations:** balance change, ledger entry, idempotency record and related bet/hold update commit in one database transaction.
2. **Bet placement:** validate account, market state, limits and available funds; lock the relevant wallet/market rows; write bet plus escrow/ledger atomically.
3. **Settlement:** use a unique settlement key and database uniqueness constraints. Replaying the same settlement must be safe and must not pay twice.
4. **Concurrency:** use row-level locks and explicit transaction isolation where required. Worker leases must have fencing tokens so a stale worker cannot write after losing ownership.
5. **Retries:** retry only known transient database failures and only when the operation is idempotent. Never retry a non-idempotent balance mutation blindly.
6. **Precision:** preserve paise exactly. API serialization must return two decimal places where the existing client contract expects rupees.
7. **Audit:** record actor, action, entity reference, outcome and timestamp for privileged changes without logging secrets or authentication tokens.

## 6. Cricket live-data lifecycle

The cricket provider remains an external read-only source for live score data.

- Fixture discovery may store the minimum fixture identity and schedule metadata required to list and reference a match.
- Live score, scorecard and delivery data are fetched on demand or polled into a bounded in-memory TTL cache.
- No score sync job may insert or update score, scorecard, delivery or live snapshot rows in PostgreSQL.
- Toss/innings/score display state sourced from the provider is transient unless a minimum final result reference is required to settle already accepted bets.
- At final result, persist only the result identifier/status and the minimum final outcome fields required to settle/audit bets; do not persist the full scorecard or ball-by-ball feed.
- Softball is excluded before fixtures enter the application.
- If the provider is unavailable, return a clear stale/unavailable response; do not fabricate scores or write stale snapshots as durable data.

## 7. API and APK connectivity

- Same-device base URL: `http://127.0.0.1:<API_PORT>`.
- WebSocket connections, if used, must use the same local backend and have bounded reconnect/backoff behavior.
- The APK must support a configurable API base URL for development/testing, with loopback as the local-device profile.
- Do not hardcode a cloud Render URL into the local profile.
- If the APK is later used from another phone, loopback will point to that other phone. Remote access requires a separate secured network deployment and is outside this local-only design.
- CORS and WebView origin handling must be tested with the actual Capacitor origin; do not weaken authentication to make local requests work.
- Android battery optimization may stop background processes. Document `termux-wake-lock` as an optional user-controlled aid, not a guarantee of continuous uptime.

## 8. Configuration and secrets

Use a local environment file stored in Termux private storage with restrictive permissions. Provide a safe `.env.termux.example` containing placeholders only.

Required configuration should include:

- API bind host and port
- PostgreSQL host, port, database, application role and password
- allowed frontend/WebView origins
- cache TTL and size limits
- log level and log rotation limits

No Supabase URL, service-role key, secret key or database password may be committed. Production credentials must never be copied into example files, APK assets, logs or GitHub Actions output.

## 9. Migration strategy

The migration is staged so that a partially converted application is never mistaken for a fully local one.

### Phase 0 — Architecture and inventory
- Approve this target architecture.
- Enumerate every Supabase REST table operation, RPC, auth dependency, storage dependency and background job across the repository.
- Map each call to a domain repository method and a PostgreSQL transaction contract.
- Produce a parity matrix linking old operation → new repository method → SQL migration → tests.

### Phase 1 — Local runtime foundation
- Add Termux installation/lifecycle/backup scripts.
- Add PostgreSQL config and health/readiness checks.
- Add migration runner and local environment validation.
- Add an integration test profile that runs against real PostgreSQL.

### Phase 2 — Persistence implementation
- Complete schema and constraints for every required domain.
- Implement PostgreSQL repositories and transactional RPC equivalents.
- Convert routes/services away from direct Supabase REST/RPC calls.
- Preserve authentication and role/permission behavior.
- Add data export/import tooling if existing hosted data must be moved to the phone.

### Phase 3 — Remove hosted dependency
- Prove no runtime route, worker, startup path or admin feature requires Supabase.
- Remove Supabase adapter and credentials only after parity tests pass.
- Ensure live cricket score data remains cache-only.
- Verify no provider score/scorecard/delivery persistence has been introduced.

### Phase 4 — Device validation
- Install from a clean Termux environment on Android.
- Start, stop and restart backend and database; verify data survives process and phone restarts.
- Test APK login, player/admin routes, WebSockets, wallet, all bet types, cancellation/refund and settlement.
- Test duplicate requests, concurrent bets, worker restart and settlement replay.
- Test backup/restore on a separate test database.
- Confirm operation without Supabase credentials and without internet for local app/database functions; provider live data naturally requires internet.
- Record device/Android/Termux versions and known limitations.

No phase may be marked complete based only on static code inspection.

## 10. Security, reliability and operational limits

- Bind API and PostgreSQL to loopback by default.
- Never expose PostgreSQL to the LAN or internet.
- Use password authentication for the local database role; keep secrets in Termux private storage.
- Add request size limits, rate limits where appropriate, input validation and authorization checks.
- Use bounded logs and cache to avoid filling phone storage or exhausting memory.
- Graceful shutdown must release DB connections and worker leases.
- Android may kill Termux in the background; this setup is suitable for local testing/personal operation but cannot promise server-grade 24/7 availability.
- A phone-local database is vulnerable to device loss, app-data clearing and storage failure. Backups must be copied to a separate safe location by the user; a backup on the same phone is not disaster recovery.
- Do not claim remote players can connect to a loopback-only service.

## 11. Acceptance criteria for the implementation PR

- [ ] Fresh Termux install can install dependencies and initialize PostgreSQL without Docker/root/systemd.
- [ ] Repeat install/start/stop operations are safe and preserve existing database data.
- [ ] Backend starts only after PostgreSQL readiness and migrations succeed.
- [ ] APK on the same phone reaches backend through loopback.
- [ ] Every Supabase REST/RPC dependency has a documented and tested PostgreSQL replacement.
- [ ] No Supabase credentials are required at runtime.
- [ ] Wallet and bet placement are atomic and idempotent under concurrency.
- [ ] Settlement is replay-safe and worker fencing is enforced.
- [ ] Cricket score, scorecard, delivery and live snapshot data are not persisted.
- [ ] Softball fixtures are excluded.
- [ ] Backup and restore are tested.
- [ ] Full existing automated test suite and PostgreSQL integration suite pass.
- [ ] On-device smoke test evidence is attached to the implementation PR.

## 12. Scope of this architecture PR

This PR adds the architecture document only. It intentionally does not:
- change `main` directly;
- merge itself;
- add or alter database migrations;
- switch the running backend from Supabase to PostgreSQL;
- change APK configuration;
- claim that the local Termux deployment is already operational.

The implementation should follow as a separately reviewed code change after this architecture is reviewed.