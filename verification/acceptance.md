---
id: verification.acceptance
domain: verification
depends_on: [contracts.invariants, screens.portal, operations.service]
produces: [release_evidence]
---
# Acceptance

Drive the headless commands with a controlled clock. Enumerate short traces with three learners and capacities one and two. Generate longer traces with concurrent actors, worker restarts, stale actions and key reuse. Check [predicates](../contracts/invariants.md) after every decision. Compare event replay and an independent ordered list oracle that assigns free slots to oldest pending entries in one batch. Require every transition, rejection class and nonempty queue to be observed. Fail on skipped scenarios, empty traces or invariant violations.

|Probe|Required result|
|---|---|
|Two concurrent seat requests for one place|One confirmation and one changed choice. Replaying the winner adds no record.|
|A confirmed, B then C queued, A leaves|B holds the only seat, C ranks first. At B deadline before close, B cannot accept and C receives a fresh offer.|
|Increase capacity by two with three waiting|First two offered, last ranks first. Shrink below occupied count fails.|
|Accept one second before deadline vs at close|First succeeds if still offered. Equal close clears remaining queue and offers. Confirmed withdrawal at start fails.|
|Cancel during delivery, retry after crash|No active attempts, stale links cannot accept, no duplicate seat or cancellation event.|
|Old attempt leave after rejoin, unauthorized roster, ambiguous local time|New attempt unchanged, no other learner data exposed, offset choice required.|

Run browser journeys with real persistence and isolated test identities. Publish, fill, queue, withdraw, accept, reload, verify roster and compare delivery records. Restore a snapshot plus changes and repeat reads. In production reject mock adapters and fixtures. Smoke-check the approved workshop through actual accounts, verify mail and release test seats before public opening to other participants.

Human review covers keyboard-only confirmation and Back, narrow layouts, screen-reader status updates, time zone changes, failed delivery retry and cancellation wording.
