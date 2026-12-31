# Evidence and decisions

|Source|Pattern|Role|Pitfall and response|
|---|---|---|---|
|[Attendize](research/notes/attendize.md)|Subtract both sold units and holds|Seat ledger|Never show a sentinel as a real seat count or authorize writes from cached display values.|
|[Eventyay](research/notes/eventyay.md)|Separate unclaimed offers from accepted seats|Roster filters|Assigned vouchers can expire unclaimed. Count only live offers as holds.|
|[Indico](research/notes/indico.md)|Unique live identity|Attempt history|Key the roster by immutable learner ID so edits to display email cannot manufacture an extra seat.|
|[Frappe LMS](research/notes/lms.md)|Validate actor and window together|Command authorization|A failed confirmation email can leave learners uncertain. Display committed status independently of delivery.|
|[MITx Online](research/notes/mitxonline.md)|Separate run dates from catalog identity|Run search|Require both instants for a visible countdown and share one end-exclusive predicate across views and writes.|
|[Moodle](research/notes/moodle.md)|Explain availability by reason|Learner actions|Reject zero capacity and settle equality explicitly to avoid disagreement with run filters.|
|[pretalx](research/notes/pretalx.md)|Show capacity and remaining places|Catalog display|Show exact counts including holds and flag invalid totals.|
|[pretix](research/notes/pretix.md)|Stable ordering and accounted holds|Promotion rule|Without a stable tie-break, simultaneous joins can swap places. Assign a unique sequence inside the seat transaction.|

Scope is single-store transactional bookkeeping and FIFO ordering. No optimization model or distributed protocol is required. Source links pin the inspected revisions.
