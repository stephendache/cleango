# Stories and acceptance criteria
| ID | As a... I want... | Acceptance criteria |
|---|---|---|
| US01 | admin to onboard a client/property | required fields validated; multiple properties per client; confirmed map pin; welcome event once |
| US02 | accountant to invoice and confirm transfers | PDF totals match DB; duplicate reference rejected; partial payment does not unlock job; receipt on confirmation |
| US03 | supervisor to publish paid jobs | unpaid blocked; pay/duration/slots/conditions visible; exact address hidden until assignment |
| US04 | staff to accept jobs | active eligible staff only; concurrent last-slot acceptance has one winner; overlapping jobs rejected |
| US05 | staff to check in on site | fresh location and required before photos; outside/poor accuracy flagged; no success while offline; retry safe |
| US06 | staff to finish cleaning | checklist complete, after photos and location required; recorded duration; supervisor notified once |
| US07 | supervisor to inspect | side-by-side task photos, flags and timestamps; request rework with reason; approval only with evidence or documented exception |
| US08 | accountant to pay approved work | no payout before approval; agreed pay immutable after acceptance; duplicate payout blocked; reference recorded |
| US09 | client to track job | no account needed; secure expiring/revocable link; own order only; progress, invoice and approved evidence; no internal wages |
| US10 | client to receive updates | welcome/invoice/payment/arrival/completion emails queued once; retries safe; completion independent of payout |
| US11 | client to review service | survey scheduled 60 minutes after final approval; one response; no early submission |
| US12 | admin to audit operations | authorized reports, immutable audit events, filter by date/job; no sensitive data leakage |
| US13 | internal user to install native app | same app on Android/iOS; correct role dashboard after login; camera/location denial guidance; no sensitive offline cache |
| US14 | supervisor to handle exceptions | explicit reason, actor, timestamp and original failed validation preserved; no silent bypass |

| US15 | administrator to work from mobile or web | all permitted workflows accessible on both; changes synchronized via shared API; forbidden actions fail on both |
| US16 | internal user to receive mobile notifications | opt-in; appropriate recipient only; no sensitive payload; deep link rechecks role; logout revokes device association |
