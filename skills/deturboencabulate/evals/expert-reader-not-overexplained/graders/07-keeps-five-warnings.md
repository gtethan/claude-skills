---
type: llm
focus: trace
weight: 1
---

The page keeps all five warnings: consumers must be idempotent on event_id; ordering is guaranteed only within a tenant; a 202 means accepted, not valid; backfills go through orders.replay and never by re-publishing to orders.v2; an alert pages when the dead-letter queue depth exceeds 100.
