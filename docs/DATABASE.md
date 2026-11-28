# Logical database schema
Use UUID PKs, timestamptz UTC, created_at/updated_at, org_id on business records, integer minor units for money (NGN kobo), ISO currency. Composite org-aware foreign keys prevent cross-tenant links. All tables require RLS or explicit server-only isolation. Add indexes to foreign keys, status, scheduled timestamps, spatial geography and outbox due time.

| Table | Key fields / constraints |
|---|---|
| organizations | name, settings, timezone |
| memberships | org_id, auth_user_id, role, active; unique org/user |
| staff_profiles | membership_id, eligibility, bank details encrypted/restricted, active |
| clients | name, email, phone, consent_at |
| properties | client_id, address, geography point SRID 4326, radius_m, access notes |
| service_orders | client_id, property_id, scope, status, scheduled date |
| invoices | order_id, number unique per org, currency, total_minor, status, due_at |
| invoice_items | invoice_id, description, quantity, unit_minor, tax_minor |
| payments | invoice_id, amount_minor, reference unique per org, confirmed_by, confirmed_at, status |
| jobs | order_id, schedule_start/end, slots, pay_per_worker_minor, status, conditions |
| assignments | job_id, staff_id, status, agreed_pay_minor; unique job/staff |
| job_tasks | job_id, room, description, required_before/after count |
| task_completions | task_id, assignment_id, completed_at; unique pair |
| attendance | assignment_id, attempt/session, phase, lat/lon, accuracy, distance, captured_at, received_at, result, exception_id |
| capture_sessions | assignment_id, phase, nonce_hash, expires_at, consumed_at |
| evidence | assignment_id, task_id, capture_session_id, phase, object_key unique, sha256, mime, bytes, received_at, validation_status |
| evidence_flags | evidence_id or attendance_id, rule, severity, details |
| quality_reviews | job_id, reviewer_id, decision, reason, evidence_version, created_at |
| exceptions | assignment_id, approver_id, reason, original_validation, created_at |
| earnings | assignment_id unique, amount_minor, status, approval_id |
| payouts | earning_id, reference unique per org, amount_minor, status, recorded_by, paid_at |
| expenses | job_id, category, amount_minor, reference |
| tracking_tokens | order_id, token_hash unique, expires_at, revoked_at |
| reviews | order_id unique, rating 1..5, answers, submitted_at |
| notification_outbox | event_key unique, recipient, template, payload, due_at, state, attempts, provider_id |
| audit_logs | actor_id, action, entity_id, redacted changes, timestamp, request_id; append only |

## Invariants
Invoice total calculated server-side; confirmed payments sum >= total before publish; no overpayment/refund automation. Lock job row when accepting, count active assignments and reject conflicts; use database exclusion constraint or serialized staff schedule check. Approval locks job and verifies all required assignments/evidence; create earnings and outbox in same transaction. Payout total cannot exceed earning; MVP full single payout, retries idempotent. Rework retains original evidence and creates new attempt, never overwrite. Tracking token only grants read of one order and one survey submission. Audit logs append-only. No hard deletion of financial history through UI.

## State machines
Invoice: draft -> issued -> paid; issued -> void (only unpaid; refund handling manual). Payment: pending -> confirmed/rejected. Job: draft -> open -> partially_assigned -> assigned -> in_progress -> under_review -> completed; open/assigned may cancel or reschedule by authorized actor; under_review -> rework_required -> in_progress -> under_review. Assignment: accepted -> en_route(optional) -> checked_in -> submitted -> approved; cancellation/reassignment before check-in; exceptions handled explicitly. Earning: payable -> paid or failed attempt -> payable. Track order status separately, aggregate multiple jobs; send order completion only when all required jobs approved. Partial payment and payout disputes require policy confirmation.

## Native additions
- device_registrations: org_id, membership_id, installation_id, platform, encrypted/restricted push_token, enabled, last_seen_at, revoked_at; unique installation association; revoke previous association atomically on shared-device sign-in.
- notification_inbox: org_id, recipient_membership_id, event_id, safe title/body, target_type/id, read_at; unique recipient/event. Outbox supports email/push channels with independent dedup keys. Device registrations and inbox are owner-scoped; worker uses narrow server-only access.
