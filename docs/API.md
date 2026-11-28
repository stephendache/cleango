# API contract outline
JSON request/response, authenticated session for admin/staff, scoped client session for tracking, Zod validation. Errors {code,message,requestId,fieldErrors?}; 400 invalid, 401 unauthenticated, 403 forbidden, 404 inaccessible, 409 conflict, 422 business rule failure, 429 rate limit. No sensitive fields in errors. Mutations accept idempotency key for financial and workflow operations; persist key and request hash. Paginate lists; derive organization and actor from session.

| Method/path | Purpose / principal |
|---|---|
| POST /api/clients | onboard; admin/supervisor |
| POST /api/clients/:id/properties | property with confirmed coordinates |
| POST /api/orders | create service order |
| POST /api/orders/:id/invoices | issue invoice; admin/accountant |
| POST /api/invoices/:id/payments | record transfer reference and amount |
| POST /api/payments/:id/confirm | confirm cleared funds; accountant/admin |
| POST /api/orders/:id/jobs | create draft |
| POST /api/jobs/:id/publish | enforce payment and rate |
| GET /api/staff/jobs | eligible jobs, no full address |
| POST /api/jobs/:id/accept | atomic assignment |
| POST /api/jobs/:id/assign | supervisor direct assignment |
| POST /api/assignments/:id/en-route | optional status |
| POST /api/assignments/:id/capture-sessions | phase, location sample; returns nonce |
| POST /api/capture-sessions/:id/evidence | scoped upload and metadata validation |
| POST /api/assignments/:id/check-in | session ID, evidence IDs; commit attendance |
| PATCH /api/assignments/:id/tasks/:taskId | completion flag |
| POST /api/assignments/:id/check-out | session/evidence; validate checklist |
| POST /api/jobs/:id/review | approve/rework and reason |
| POST /api/assignments/:id/exceptions | supervisor reason and specific flagged check |
| POST /api/earnings/:id/payout | manual reference, amount, paid date |
| POST /api/tracking/exchange | token exchange; rate limited |
| GET /api/tracking/order | scoped order, status, approved photo links |
| POST /api/tracking/review | rating and survey; eligible completed order |
| GET /api/reports | authorized filtered CSV/JSON |

For check-in/out require assignment ownership, correct phase, fresh location sample, valid session, matching task evidence, no duplicate final submission. Reject invalid state transitions. Use private upload URLs or multipart server upload with limits. Define exact OpenAPI schemas during phase 1 before implementing endpoints; this is a contract outline, not a finished OpenAPI document.

## Mobile extensions
Mobile uses Authorization: Bearer access token; verify active membership on every request. Add GET /api/me (role and permissions), POST /api/devices (register/update own push token), DELETE /api/devices/:id (revoke own registration). Add role-scoped list/detail endpoints for each admin module, invoice PDF/receipt download, membership management, notification inbox and read acknowledgement. Define exact schemas in phase 1. Device registration must not permit associating tokens with arbitrary users. Push deep links contain opaque IDs only; authorize on open. Web and mobile call the same domain services.
