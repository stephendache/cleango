# Product requirements
## Goal
Manage client onboarding, billing, workforce allocation, field execution, inspection and payouts in one platform. Admin desktop portal, staff mobile PWA and client account-free tracking page.
## Scope
- Admin registers client (name, email, phone), one or more properties (address, confirmed map pin, geofence, access instructions), service order (scope, checklist, schedule, cost, conditions).
- Invoice with line items, currency, total, due date, bank details and unique reference; send PDF and payment instructions. Accountant records and confirms cleared payment with reference; issue receipt. No job publication before full confirmed payment in MVP.
- Admin publishes jobs with estimated duration, date, approximate area, pay per worker, requirements, slots and conditions. Approved workers browse, accept or are directly assigned. Exact address only after assignment. Prevent concurrent overbooking and schedule conflicts. Allow cancellation/reassignment with reason and notification.
- Staff marks en route optionally; on arrival request fresh location and capture required before photos by room/task. Server validates evidence and commits check-in. Complete checklist, capture after photos, submit location and clock out. Each worker has own attendance; supervisor sees combined job evidence.
- Rule-based checks flag missing photos, low accuracy, outside radius, duplicate image hash, invalid session and implausible timestamps. No automatic claim of image authenticity or cleaning quality. Supervisor reviews side-by-side and approves or requests rework; record reason. Approval creates payable earnings exactly once per eligible worker.
- Accountant records manual payout with amount, date and transaction reference; track unpaid/paid/failed and reconciliation. No automated bank transfers.
- Clients receive welcome, invoice, payment confirmation, assignment, arrival, approved completion and feedback emails. Secure link shows status, invoice/receipt and approved photos; no wages/internal notes. Survey sent 60 minutes after approval; one response per order by default. Completion and payout independent.
- Dashboard: counts by status, outstanding invoices, approved unpaid earnings, revenue received, direct expenses and job-level gross margin. CSV export with role scoping.
## Nonfunctional requirements
HTTPS, mobile-first staff UI, accessible controls, private object storage, server authorization and RLS, audit trail, backups and restore testing, idempotent notifications, observable failures, safe retries, configurable retention. PWA offline shell only; no unverified offline clock-in/out. Provide upload retry without falsely claiming success.
## Out of scope
Public cleaner registration, native apps, live staff tracking, payment gateway automation, AI image recognition, recurring scheduling automation, multi-company billing, WhatsApp/SMS. Manual repeat orders supported.
## Client decisions required
Brand and design, invoice tax rules and numbering, refund/cancellation policy, pay rate and partial-work rules, staff eligibility, minimum photos, geofence thresholds per property, approval escalation, retention/consent, expected volume and hosting region.
