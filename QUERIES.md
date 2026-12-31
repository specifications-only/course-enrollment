# Decisions before delivery

Record answers per environment. Proposed defaults apply to local evaluation only.

- Which language, framework, runtime and supported browsers? Is a machine-checked proof required, and in which assistant? Default to responsive web and executable invariant checks.
- Which hosting account, region, public domain, transactional database tier, backup retention and monthly ceiling? Local default is one persistent store, no object storage or cache, zero paid services.
- Which identity issuer, redirect origin and registrar group? Supply secret-manager references for ENROLL_CLIENT_ID, ENROLL_CLIENT_SECRET, ENROLL_SESSION_KEY, ENROLL_DATABASE_URL and ENROLL_MAIL_KEY. Set ENROLL_ISSUER, ENROLL_REGISTRARS, ENROLL_ORIGIN and ENROLL_FROM per environment. Keep secret values outside the tree.
- Confirm school zone, offer duration (default 24 hours), record retention, privacy contact, email provider and sender. Will registrars enter real runs directly? Default to manual entry, verified identity profiles and outbound mail only. No sample identities, fake mail, seeded courses or mock connectors in live builds.
- Deliver a runnable local instance or live URL? Name the smoke-test registrar and consenting learners, designated real workshop and rollback contact. Require [acceptance](verification/acceptance.md) before release.
