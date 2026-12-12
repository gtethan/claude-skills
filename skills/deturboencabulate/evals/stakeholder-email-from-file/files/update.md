Subject: Postgres 16 cutover — status + revised plan

Cutover is slipping from the 14th to the 21st. TL;DR: logical replication lag on the two largest tables never converged under prod write load in the last rehearsal, so the planned <5 min write freeze would have blown out to ~40 min. Not shippable.

What happened in rehearsal 3
- Initial sync fine (~6h for 410GB). Lag held <2s for small tables.
- `events` and `audit_log` lag grew unbounded once we replayed prod traffic at 1x — apply worker is single-threaded per subscription and both tables are hot + have wide JSONB cols → TOAST churn.
- Tried `streaming = parallel` on the sub; helped (~35% throughput) but still net-negative at peak.

Revised approach
1. Split into 3 subscriptions (events / audit_log / everything else) so apply parallelizes across workers.
2. Partition `audit_log` by month pre-cutover; only the current partition needs to be in sync at freeze, cold partitions get backfilled after.
3. Rehearsal 4 on the 17th. Go/no-go gate: lag <5s sustained for 2h at 1.5x replay.

Asks
- Need a 2h maintenance window confirmed for the 21st, 02:00–04:00 UTC (actual freeze should be <5 min; rest is rollback headroom).
- CS heads-up: read-only mode banner during freeze; webhooks queue + replay, no loss.

Risk: if R4 fails the gate we fall back to pg_upgrade w/ a hard downtime window (~90 min). Would rather not.
