---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

ok claude just finished a long session fixing our login bug and this is the summary it gave me. i wasn't following along and i can't make heads or tails of it. deturboencabulate this please

## Summary

Root-caused the intermittent 401s: the `refreshSession` interceptor was racing the SSR hydration pass, so stale access tokens from the RSC payload were winning over the rotated pair in the cookie jar. Fixed by gating the interceptor behind the hydration boundary and moving rotation to a single-flight mutex in `lib/auth/rotate.ts`.

**Changes**
- `middleware.ts` — short-circuits the edge refresh when `x-rsc` is present (avoids double-rotation → revoked family)
- `lib/auth/rotate.ts` — single-flight wrapper around the refresh grant; dedupes concurrent callers on the same RT
- `hooks/useSession.ts` — defers the first `/me` fetch until post-hydration
- Dropped the SWR `revalidateOnFocus` path for session (redundant w/ the BroadcastChannel sync)

**Verified**
- Repro script (20 parallel tabs, throttled 3G) — 0/200 401s vs ~14% on main
- `pnpm test auth` green; e2e `session.spec.ts` green locally, not run in CI (Playwright shard 3 flaky, unrelated)

**Caveats**
- RT reuse detection is still strict — a legit retry inside the 10s grace window is fine, outside it nukes the family. Didn't touch the grace window; that's a product call.
- Option B (server-side session store) would obviate the mutex entirely but is a bigger lift — parked.
