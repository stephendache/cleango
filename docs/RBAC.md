# Permissions
All records organization-scoped. Deny by default, enforce on server and RLS; UI hiding is not authorization. Super admin has all business permissions except immutable audit edits; sensitive override requires reason. Accountant cannot approve cleaning or modify evidence. Supervisor cannot confirm funds or mark payouts paid.

| Action | Super admin | Accountant | Supervisor | Staff | Client token |
|---|---|---|---|---|---|
| Manage users/roles/settings | yes | no | no | no | no |
| Onboard client/property | yes | read billing only | yes | assigned details only | own order summary |
| Issue invoice/confirm payment | yes | yes | status only | no | own invoice read |
| Set staff rates | yes | read | read | own offered rate | no |
| Publish/assign/cancel jobs | yes | read | yes | accept eligible | no |
| Capture attendance/evidence | no impersonation | no | review | own assignment | no |
| Approve/rework/override GPS | yes | no | yes | no | no |
| Record payout | yes | yes | no | own earnings read | no |
| View financial reports | yes | yes | limited ops | own earnings | own invoice |
| View approved evidence | yes | no | yes | own assignment | own order only |
| Submit review | no impersonation | no | no | no | own eligible order |
| Read audit | yes | finance subset | ops subset | no | no |

Client access uses scoped bearer token, not Supabase user role. Store token hash, expiry, revocation, purpose. Exchange token for restricted session where feasible; avoid token logging, analytics leakage and referrer leakage. Rotate/revoke on request. Private signed image URLs short-lived.

The same matrix applies to native iOS/Android and web admin. All four internal roles use one mobile app; admin roles additionally use web. Staff cannot access admin routes, and clients cannot use internal login. Default one role per organization membership; multiple simultaneous roles are not required in MVP. No role switching or self-assignment without an explicit future authorization model.
