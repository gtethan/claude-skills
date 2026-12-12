---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

claude wrote this readout of our pricing test and I have to walk our CEO through it tomorrow. she's very sharp but she's not a stats person and she hasn't been following the test at all. can you deturboencapsulate it so she can read it once and get it

**Readout: annual-plan discount test (wk 6)**

Net: Variant C wins on LTV-weighted revenue but not on raw conversion, and the win is concentrated in the SMB-self-serve cohort. Recommend shipping C to self-serve only and holding enterprise on control pending the Halverson renewal.

- Conversion to paid (trial→paid, 14d): Control 11.2%, B 12.9%, C 12.1%. B's lift is stat-sig (p=0.03); C's isn't (p=0.21).
- Annual mix: Control 18%, B 22%, C 41%. That's the whole story — C's 20%-off-annual framing pulls mix hard, and annual churns at roughly a third the rate of monthly.
- Blended 12-mo LTV (using trailing churn curves, 8% discount rate): Control $412, B $431, C $498. C's CI is wide (±$61) because annual cohorts haven't hit first renewal; the estimate leans on the FY24 annual retention curve holding.
- Cash: C pulls ~$38k/mo of collections forward at current volume. Helps the runway math; deferred rev treatment unchanged.
- Cannibalization check: no evidence C pulled would-be Enterprise leads down-tier (PQL→SQL rate flat), but n is small.

Watch-outs: (1) the Tier-2 geo exclusion from the Q2 pricing memo wasn't applied to B, so B's conversion number is slightly flattered; (2) novelty effect not ruled out — wk 5–6 C mix is 3 pts below wk 1–2.
