---
id: contracts.records
domain: contracts
depends_on: []
produces: [run_schema, attempt_history, access_rules]
---
# Records and access

Use opaque immutable identifiers, exact natural counts and UTC instants in whole seconds. Render run times with the stored IANA zone and numeric offset. Reject nonexistent local times and require an explicit offset for ambiguous input.

|Record|Required facts|
|---|---|
|Actor|ID bound uniquely to issuer and subject, verified email, display name, current registrar grant|
|Run|ID, revision, course code, title, description, location, zone, opens, closes, starts, ends, capacity, offer seconds, phase, next sequence|
|Attempt|ID, run, learner, sequence, joined instant, status, optional offer and deadline instants, last change|
|Event|run, revision, ordinal, actor or system, instant, action, affected IDs, prior and resulting states, changed fields and reason|
|Receipt|actor, request key, canonical input, outcome, revision|
|Notice|event ID and recipient, template, next due, try count, delivery state, optional provider reference|

Require nonblank text, opens < closes ≤ starts < ends, capacity 1–10000 and offer seconds 60–604800. One run is one class occurrence. Course code groups alternatives. Revisions start at zero and sequence at one. No key reuse within the installation.

Authenticated people see published summaries and their own attempts. Only registrars can manage runs, inspect rosters, events and delivery status. Registrar privileges give no learner override. Self-service always uses the authenticated subject. The worker can settle deadlines and deliver notices only. Check current access before every read, replay and write. Conceal inaccessible IDs as missing.
