# Verification plan
Use Vitest for domain logic, local Supabase integration tests for RLS/transactions, Cypress web E2E, React Native Testing Library and Maestro mobile E2E for journeys. CI runs lint, typecheck, unit, integration, build and E2E. Use synthetic data, mock email provider in tests; no real money/email. Record actual command output and pass/fail, not assumed success.

| Test | Expected |
|---|---|
| Role matrix across every endpoint | forbidden roles rejected even via direct API |
| Cross-org and cross-worker IDs | no data leak or mutation |
| Invoice amount/reference tampering | server recomputes totals; duplicate references rejected |
| Publish unpaid/partially paid | blocked |
| Concurrent acceptance for last slot | exactly one success |
| Conflicting worker schedules | second acceptance blocked |
| GPS inside/outside/boundary/poor accuracy/stale | deterministic pass or flag according to policy |
| Denied permissions/offline | clear guidance; no false attendance |
| Evidence missing/wrong job/duplicate/oversize | reject or flag per rule |
| Replayed capture nonce | rejected; idempotent finalization |
| Rework then approval | prior evidence retained; one earning per assignment |
| Approval before all assignments submitted | blocked |
| Payout before approval / duplicate payout | blocked |
| Client expired/revoked/other order token | denied |
| Client response payload | no wages, access instructions, internal comments |
| Email worker retry/restart | dedup key enforced; failures visible |
| Survey timing with fake clock | not before approval + 60 minutes; one response |
| Multiple jobs per order | completion only after all approved |
| Private image URL/cache | expired/unauthorized requests fail |
| Backup restore | test restore documented |

Manual real-device gate: Physical iPhone and Android devices running signed Expo preview/release builds; Safari and Chrome for client tracking/admin web. Test actual property interior/entrance/outside, permission denial/revocation, camera, large photos, weak network, screen lock, retry, timezone, app update, secure session expiry, logout and draft cleanup. Measure false reject/accept rates; calibrate radius and accuracy threshold with client. Test screen reader/keyboard, invoice PDF and real email deliverability in approved staging. UAT roles sign off end-to-end. No production readiness claim before these gates.

## Native/mobile parity and release gates
Test all four roles on both OSes: login, revoked membership, expired token, restricted navigation/deep links, direct API denial, mobile admin onboarding/invoice/approval/payout and mobile-to-web synchronization. Test foreground location permission including approximate-only and revoked access, camera denial, low storage, interrupted upload, process termination and retry; no false attendance. Test push opt-in/out, device token rotation, shared-device logout, foreground/background notification handling and no sensitive payload. Test native accessibility, dynamic text, touch targets and safe areas. Verify build profiles, signed artifacts, TestFlight/Play test install and upgrade; record OS/device matrix. Emulators do not replace real property tests. Store acceptance remains external.
