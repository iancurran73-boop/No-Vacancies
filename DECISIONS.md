# Decisions

Each significant choice and why, in plain English. Newest at the bottom.

Entries marked **Proposed** are waiting for the owner's approval of the [Phase 0 plan](docs/phase-0/PLAN.md). They become **Agreed** or are replaced once approved.

| No. | Date | Decision | Why | Status |
| --- | --- | --- | --- | --- |
| 1 | 2026-11-26 | Follow the brief's Phase 0 instruction: plan, then stop. No application code until approval | The brief requires it | Agreed (from the brief) |
| 2 | 2026-11-26 | TypeScript throughout, Next.js with React, PostgreSQL | Owner's stated preference; all mainstream and well documented | Proposed |
| 3 | 2026-11-26 | Drizzle for database access, with migrations kept as readable SQL files | The double-booking guarantee lives in database rules, so staying close to plain SQL keeps it visible and reviewable | Proposed |
| 4 | 2026-11-26 | pg-boss for scheduled and background work | Uses the existing PostgreSQL database; no extra service to run | Proposed |
| 5 | 2026-11-26 | In-house login module from standard parts (Argon2id, authenticator-app codes, database sessions) | No outside login service, so no lock-in; every role and two-factor rule is directly testable | Proposed |
| 6 | 2026-11-26 | Caddy as the reverse proxy | Automatic HTTPS certificates with minimal configuration | Proposed |
| 7 | 2026-11-26 | Two applications in one repository: `booking` (guest flow and admin portal) and `site` (starter website) | The brief requires the booking app to be separate from the website so it can attach to an existing site | Proposed |
| 8 | 2026-11-26 | One web address by default: website at `/`, booking at `/book`, admin at `/admin`. Subdomain as a setting | Makes the single-address demo work and keeps set-up simple | Proposed |
| 9 | 2026-11-26 | Every hold, booking and block claims specific room-nights; the database allows one claim per room per night | Makes a double booking impossible at database level, not just unlikely | Proposed |
| 10 | 2026-11-26 | Pricing rules and base rates live in versioned rule sets (draft, then published); each booking records its version | Gives preview-before-publish and lets any past price be explained exactly | Proposed |
| 11 | 2026-11-26 | Guest prices are locked for 30 minutes from the results screen | Guarantees the total never rises between steps, even when the occupancy rule would move it | Proposed |
| 12 | 2026-11-26 | A booking is confirmed when our server has checked the result with the provider, however that check was triggered | A lost notification must not leave a paying guest without a booking | Proposed |
| 13 | 2026-11-26 | Payment keys entered in the portal are stored encrypted, using a master key from the environment file | Reconciles "secrets in the environment file" with "the hotelier connects the provider" | Proposed |
| 14 | 2026-11-26 | The audit log stores who changed which field, not personal values | Lets the log stay append-only while guest erasure still works | Proposed |
| 15 | 2026-11-26 | Build Stripe first, SumUp second, with SumUp's unproven points tested in the sandbox before its screens are built | Stripe's support is fully documented; SumUp's has gaps (see the plan, section 4) | Proposed |
| 16 | 2026-11-26 | Payment tests run on GitHub Actions, not in the build workspace | The build workspace cannot reach Stripe or SumUp | Agreed (a constraint, not a choice) |
