# Phased delivery
Every phase: update progress, migrations, tests, demo instructions and open issues; stop for approval. No calendar promises.

1. Foundation: scaffold Next.js, lint/typecheck/CI, local Supabase, org/memberships/RLS, role guards, synthetic users, design shell, exact API schemas. Exit: role isolation integration tests and reproducible local setup.
2. Clients/billing: properties, orders, invoice PDF, manual payment confirmation, audit/outbox. Exit: US01–02; unpaid gating tested.
3. Workforce: staff eligibility, jobs, slots, publish/accept/direct assignment, scheduling, cancellation. Exit: US03–04 with race test.
4. Field operations: PWA shell, geofence, capture sessions, private uploads, before/after checklist and attendance. Exit: US05–06, simulated location tests; preliminary actual device checks.
5. QA: evidence flags, supervisor review, rework, audited exceptions, payable earnings. Exit: US07/14, idempotent approval.
6. Client experience: token exchange, timeline, invoice/receipt, approved images, email worker and scheduled feedback. Exit: US09–11, token isolation and retry tests.
7. Finance/reports: payout records, reconciliation, expenses, CSV and audit. Exit: US08/12, duplicate payout tests.
8. Release: full regression, actual device field tests, accessibility, security/privacy review, backups/restore, staging deliverability, client UAT, runbook and deployment approval. Exit: signed release checklist; no unresolved critical defects.

Dependencies: approved brand and business policies, Supabase project, verified Resend sender/domain DNS, hosting account, map tile/geocoding provider terms, real Android/iOS devices and property test access. Production secrets provided by owner, never in repository.
