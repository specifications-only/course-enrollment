---
id: enrollment.seats
domain: enrollment
depends_on: [contracts.records]
produces: [command_rules, projections, promotion_events]
---
# Seat decisions

Serialize all changes to one run. At the decision point sample authoritative nondecreasing time t, settle deadlines, then evaluate the command. Commit settlement even on business rejection. Group each set of changes into one revision, recording ordered events, notices and receipt atomically. No change means no revision increment. Retry aborted transactions from fresh time. A read settles its run before returning a snapshot.

A published run is upcoming before opens, open on [opens, closes), closed until starts, in session until ends and finished thereafter. Cancellation overrides all labels. Active attempts are waiting, offered or confirmed. All other statuses are terminal. Let F = capacity − confirmed count − offered count.

**Settlement** on publication and on each access or worker tick

- For published runs at or past closes, mark all waiting and offered attempts closed. Keep confirmations as roster history.
- While open, mark offers with deadline ≤ t expired. Fill vacancies by repeatedly moving the lowest waiting sequence to offered while F > 0. Set offer time t and deadline min(t + offer seconds, closes). Each offer consumes exactly one vacancy.
- Other phases have no settlement effects. Reapply after a successful mutation. Cancellation clears active attempts and suppresses undelivered offers.

|Command|Guard and effect|
|---|---|
|Create, edit, discard|Registrar creates a complete valid draft, revises draft fields or marks draft discarded. Discarded is terminal.|
|Publish|Registrar with valid draft and t < closes fixes all fields except capacity and changes phase to published.|
|Resize|Registrar before closes on published run sets valid capacity ≥ confirmed + offered. Failure returns minimum allowed.|
|Cancel|Registrar before starts on published run gives nonblank reason, marks run cancelled and every active attempt cancelled.|
|Join(mode)|Open, no active attempt for caller. Allocate next sequence and increment it on success. Seat mode requires F > 0 and confirms. Queue mode requires F = 0 and waits. If availability reversed return updated options and require a fresh choice.|
|Accept|Owner of offered attempt before deadline changes it to confirmed, preserving offer history.|
|Leave|Owner withdraws waiting or confirmed attempt before starts or declines a live offer. Use withdrawn or declined respectively. Rejoining requires a new attempt at the tail.|

All omitted transitions reject with current status and reason. Target attempts by ID so a stale action cannot touch a later attempt. Waiting position = 1 + count of lower waiting sequences. When close and expiry coincide, closed takes precedence. A late acceptance reports the resulting terminal status. Send a notice for each learner transition including cancellation reason where relevant.
