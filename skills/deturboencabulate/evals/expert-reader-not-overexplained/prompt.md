---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

This is going in our engineering handbook for new backend hires. They're experienced engineers (most have 5+ years) but brand new to our codebase and our names for things. The current version was written by Claude at the end of a big refactor and it's pure inside baseball. Deturboencabulate it, but don't explain things any senior backend engineer already knows.

# Order pipeline: how it works post-Lighthouse

Post-Lighthouse, order writes no longer go through the monolith's `OrderService` — the edge handler enqueues to `orders.intake` and returns 202; the intake consumer does validation + idempotency (dedupe key = `client_order_id` + tenant, 24h TTL in Redis) and writes to the outbox table in the same txn as the `orders` row. Relay tails the outbox via logical decoding → Kafka `orders.v2`. Everything downstream (fulfilment, billing, the Atlas projections) consumes `orders.v2`; nothing reads `orders` directly anymore except the legacy admin (see the Greenfield exception).

Gotchas
- At-least-once everywhere downstream. Consumers must be idempotent on `event_id`; the Relay can and does redeliver on rebalance.
- Ordering is per-tenant only (partition key = tenant_id). Cross-tenant ordering is not a thing, don't build on it.
- The 202 means "accepted", not "valid" — validation failures surface async on `orders.rejected`, and the client polls `/orders/{id}/status` or takes the webhook. This is the #1 source of confused support tickets.
- Hot tenants: 3 whales are ~40% of volume. They're pinned to dedicated partitions via the override map in `relay/partitioner.go`; if you add a whale, update the map or you'll starve the long tail.
- Backfills go through `orders.replay`, never by re-publishing to `orders.v2` (you'll double-bill — ask anyone who was around for the March incident).
- DLQ is `orders.intake.dlq`; redrive with `make redrive TOPIC=orders.intake` after fixing the poison pill. Alert pages at depth >100.

Still owed from Lighthouse: Phase 3 (kill dual-writes from the admin), and the Atlas lag SLO.
