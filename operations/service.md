---
id: operations.service
domain: operations
depends_on: [enrollment.seats]
produces: [service_ports, recovery_plan]
---
# Service boundaries

- Identity resolves session to actor. Catalog(filters), Mine, Runs and Roster(run, tab) return authorized projections with snapshot time, revision per run and valid actions. Refresh on focus, after writes and every 30 seconds while visible. Clock changes never grant seats on the client.
- Submit(action, target, fields, request key, expected revision for existing registrar targets) returns receipt plus fresh projection. Check revision after settlement. Reject stale registrar input. Deduplicate actor and key atomically across runs, returning the original outcome for identical requests and conflict for different input. After timeout retry unchanged. Persist receipts through the run retention period. Return validation, missing, conflict, unavailable or success explicitly.
- Every 30 seconds settle published runs with due offers or unsettled closure. Scan overdue work immediately on restart. Each minute send due notices in event order per recipient and run. Claim exclusively for 120 seconds, reclaim timed-out claims, pass a stable notice key to the provider. Suppress stale state notices before dispatch. Include authenticated My classes link and absolute deadline. Mail cannot mutate enrollment. Retry temporary errors after 1, 5 and 30 minutes, then mark failed. Permanent errors fail immediately. Registrar retry resets failed current delivery only. Alert staff on failed notices or settlement lag above 90 seconds. Duplicate mail after uncertain delivery is possible.
- Restrict backups and audit access, redact identities from operational logs, use encrypted transport and persistent storage. Validate configuration before traffic, migrate on a backed-up store and check invariants before enabling writes. Take daily snapshots with continuous committed change recovery. On failure pause writes and mail, restore and replay through last acknowledged revision, reconcile provider references, settle and verify counts before reopening. Keep writes paused for unresolved receipt gaps. Purge completed run data together after approved retention, including linked receipts. Preserve nonreusable IDs.
