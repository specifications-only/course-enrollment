---
id: screens.portal
domain: screens
depends_on: [enrollment.seats]
produces: [learner_portal, registrar_console]
---
# Portal

Five routes. Shared navigation has Catalog, My classes, authorized Runs and Sign out. Preserve filters on back. All dates include zone and offset. Every action displays its outcome in a focusable status region. While loading, show progress and disable writes. On network loss mark data stale, hide roster details and retry with the same request key. On changed state refresh and offer only valid actions. Keyboard and touch must expose all controls without color cues.

## Entry

```
Community school
[Sign in with school account]
```

Redirect to the identity provider and return to the requested authorized view. Missing verified email or denied access shows correction guidance, retry and switch account. Session expiry clears private views and returns here.

## Catalog

```
[Search] [Date] [Open only] [Cards | Table]
Clay  Wed 18:00  Studio 2  2 free  [Details]
```

List published runs by start then ID, excluding cancelled and ended. Search title or code by case-insensitive substring and date by local start. Compare locations and openings in table mode. No results offers reset or My classes. Expand inline for description, start/end, registration window and exact seat counts. Show disabled reason outside the window, link active attempt to My classes, otherwise show Register or Join queue per availability. Confirm inline with run and time, then open My classes. Warn that concurrent sessions are permitted.

## My classes

```
[Current | History]
Clay  Offered until Wed 14:00  [Accept] [Decline]
Print Waiting #3                [Leave queue]
```

Current shows active attempts until end, history includes terminal and finished records with reasons. Show venue, schedule and close time. Confirm withdrawals and declines inline with loss of place warning and Back. Confirmed rows allow withdrawal until start. Display absolute deadline alongside seconds remaining and refresh at zero. Empty lists link to Catalog.

## Runs

```
[New] [All | Draft | Published | Cancelled]
Clay  7 confirmed  1 offered  3 waiting [Roster]
[Code Title Description Location Zone]
[Open Close Start End Capacity Offer seconds]
[Save draft] [Publish] [Discard]
```

Select draft to edit, show discarded records read-only under All. First use opens blank editor. Highlight invalid fields and preserve input. Preview interpreted times before publishing. Confirm discard or publication inline, allow Back. Published and cancelled rows open roster.

## Roster

```
Clay  7 + 1 / 8   [Capacity] [Cancel run]
[Confirmed | Offered | Waiting | History | Events]
Name  Email  Sequence  Deadline  Mail [Retry]
```

List by sequence with exact status and waiting rank. History shows terminal attempts. Events show revision order, actor and changes. Empty tabs show zero with link to Runs. Confirm resize with projected offer count. Cancellation requires reason and affected counts before confirmation. Allow Back. Disable unavailable actions with explanation. Retry only failed current notices and show result. A stale revision prompts review of updated totals before resubmission.
