# Cleaning operations platform — implementation starter
This repository is a specification pack, not a running application. It is intended for Codex to implement a single-company cleaning operations platform, with organization-scoped records for future expansion.

## Start
1. Extract this archive into a new Git repository or an empty project directory.
2. Open that directory in Codex. Give it the instructions in START_CODEX.md.
3. Review its plan and confirm scope before implementation. Provision Supabase, Resend and hosting when needed; use local development first.
4. Follow docs/IMPLEMENTATION_PLAN.md and docs/TEST_PLAN.md. Do not use real customer data during development.

## Working assumptions
Nigeria/NGN, one company, approved staff, manual bank transfer confirmation and manual payouts, no mandatory client account. Multiple workers per job supported; no continuous location tracking, AI cleaning-quality scoring or automatic bank disbursement in MVP. These are proposed defaults, not client-confirmed requirements. Confirm tax, cancellation, data retention, labor rules, branding, service areas and support arrangements before launch.

## Delivery surfaces
One native Expo app for all four internal roles (iOS and Android), Next.js admin web dashboard, and account-free client web tracker. Shared Supabase backend and API. This replaces the earlier web-only mobile architecture. Start with development builds, not store release. Organization-owned Apple/Google accounts and EAS configuration are required for distribution; budget and review requirements remain to be confirmed.
