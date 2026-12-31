---
id: contracts.invariants
domain: contracts
depends_on: [enrollment.seats]
produces: [inductive_predicates, progress_obligations]
---
# Proof obligations

Model finite maps of runs, attempts, receipts and notices with an append-only event sequence per retained run. Initial maps are empty. For every reachable committed run snapshot at decision time t, write C, O and W for confirmed, offered and waiting sets.

- 0 ≤ |C| + |O| ≤ capacity. Every attempt references its run. Projection of C ∪ O ∪ W onto learners is injective. Sequence is injective per run and every assigned sequence is below next.
- O ∪ W nonempty implies open at t. Every member of O has offer time ≤ t < deadline ≤ closes. W nonempty implies |C| + |O| = capacity. Unpublished or cancelled implies no active attempts.
- Each offer event selects the least sequence in W immediately before that event. Direct confirmation requires empty W. Event replay reconstructs the retained run. Receipt keys are functional and replay adds no command events.
- Show preservation by induction over settlement followed by each legal action and settlement. Use the fact that acceptance exchanges one O for one C and resize guards their sum. For settlement termination use finite scans and decreasing |W| on every promotion. Prove settlement at fixed time is idempotent.
- Under advancing time and fair worker scheduling every offer eventually leaves O, even without mail delivery. A continuously waiting learner with k predecessors is offered by the (k + 1)th vacancy allocated while open, provided the run stays open and the learner stays queued through those allocations. At close the next tick clears any remainder. Whole-run retention deletion preserves predicates by restriction.
