# Continuing education enrollment

A community school offers free, single-session workshops. A learner picks a run, registers or joins its queue, then accepts a time-limited offer when a seat opens. A registrar publishes runs, adjusts capacity and checks who should attend. One school per installation. Exclude billing, credit, prerequisites, cross-run conflict enforcement and attendance tracking.

Begin with [deployment decisions](QUERIES.md) and [source comparisons](comparative.md). Keep research out of implementation context.

```mermaid
graph TD
  A[contracts.records] --> B[enrollment.seats]
  B --> C[screens.portal]
  B --> D[operations.service]
  B --> E[contracts.invariants]
  C --> F[verification.acceptance]
  D --> F
  E --> F
```

Use [records](contracts/records.md) and [allocation](enrollment/seats.md) to drive [screens](screens/portal.md), [operations](operations/service.md) and [proof targets](contracts/invariants.md). Finish with [acceptance](verification/acceptance.md).

Every seat belongs to at most one confirmed learner or live offer. Each learner holds at most one active attempt per run. Older waiting attempts always receive available seats first. Only registrars see the roster.
