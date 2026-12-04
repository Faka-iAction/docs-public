# Roadmap

**Nothing is live yet.** There is no running service and no app to download. Much of the first release (MVP1) is built and tested on developers' machines; none of it is deployed. This page lists the milestones and what each has and still needs.

Last updated: 2026-12-04.

## How to read this page

- **Planned** means work has not started.
- **In progress** means work has started and is not finished. Where the work is built and tested locally, the milestone stays *In progress* until its exit check has been run and recorded.
- **Done** will be used only when a milestone's exit check has evidence behind it, not when its code exists.

Milestones are numbered M0 to M8. They are listed in order, but some overlap, as noted. No dates are given.

## Status at a glance

| Milestone | Name | Status | Where it stands |
|---|---|---|---|
| M0 | Working baseline | In progress | Repositories, branch policy, secret checks and the public documents are in place. |
| M1 | Contracts | In progress | API contract `1.0.0-alpha.4`, event envelope, domain model and state machines published; not yet tagged; conformance fixtures still being written. |
| M2 | Symfony foundation | In progress | Built and tested locally. Continuous integration is written but has not run yet. |
| M3 | Profiles, QR codes and free Actions | In progress | Built and tested locally, including printable QR codes, search, reports and blocking a member. The public website (about, audiences, developers, legal and cookie pages) and the installable web app are built; not deployed. |
| M4 | Payments and ledger in a provider sandbox | In progress | Built and tested locally against a simulated provider; not yet run in the provider's own sandbox. |
| M5 | Settlement, referrals and operations features | In progress | Payout details, payouts, support tickets and the admin payments screens are built. A referral page with each member's invite link exists, but the referral programme, email notifications, privacy controls, the starter pack and disputes are not started. |
| M6 | Flutter mobile app | In progress | The app's screens are built and tested, matching the web; the parity matrix is not complete. |
| M7 | Production operations | In progress | The deployment pipeline is written; it has never run, and no server is set up. |
| M8 | Private beta and creator pilot | Planned | |

Terms such as Creator Action, ledger and cool-off are defined in the [glossary](GLOSSARY.md).

## M0 — Working baseline

**Status: In progress**

Set up the ground the rest stands on: the repositories, the branch and tag policy, checks that stop secrets being committed, written records of the design decisions, and this first set of public documentation.

**Exit check:** the baseline documents are in place in every repository, and a commit containing a test secret is rejected.

**Published at this milestone:** the architecture overview, the design decisions, this documentation set, and the contract-first explanation.

## M1 — Contracts

**Status: In progress**

Write the contract before the code. A **contract** is a precise description of the API and events that every implementation must follow.

- The domain model: the entities and how they relate.
- The API specification (OpenAPI v1) for the MVP1 capabilities, including the error format, idempotency, pagination and how money is represented.
- The state machine for each of the five Action types, and the canonical payment and settlement states.
- The event envelope and the MVP1 event schemas.
- The first conformance fixtures: input, expected output, state change and error for each contract operation.

**Exit check:** the contracts are tagged as a first alpha version, and every MVP1 user journey can be traced to contract operations.

**Published at this milestone:** the API specification and event schemas at a tagged version, with a walkthrough of the conventions.

## M2 — Symfony foundation

**Status: In progress**

Build the base of the reference implementation.

- The Symfony application with its database, cache and job queue, and a reproducible local setup.
- One owner for database schema changes.
- Members, capabilities and the creator extension; sign-in by email, phone number or social login; web sessions and API tokens; a narrowly scoped guest identity.
- Shared business modules, with thin web and API controllers on top.
- Country configuration with South Africa as the base; translation and language switching.
- The transactional outbox, idempotency keys, audit log, rate limiting and request correlation.
- An administration shell with role checks.
- Continuous integration: unit tests, contract tests against the API specification, and static analysis.

**Exit check:** a member can register, sign in on the web and by API token, and become a creator; contract tests run in continuous integration.

**Published at this milestone:** the foundation as an educational example, with a tutorial linked to a tagged version.

## M3 — Profiles, QR codes and free Actions

**Status: In progress**

The first complete journey, without money.

- Creator onboarding through to a published public profile.
- QR codes that resolve through a short identifier, with a lifecycle (active, suspended, revoked, replaced) and downloadable, printable QR assets.
- Creator Action configuration; playlists for song requests.
- Guest flows for Request, Vote and Shout-out with no payment; the creator's queue and activity views.
- Follow, basic discovery and search, and page metadata for search engines.
- Moderation of public text; report and block.

**Exit check:** a guest scans a printed QR code, lands on the right page and submits a free request; the creator sees it and fulfils it. Renaming a creator's handle does not break the printed code, and the old handle still leads to the creator. A revoked code fails safely.

**Published at this milestone:** QR resolution, the guest journey and the Action model.

## M4 — Payments and ledger in a provider sandbox

**Status: In progress**

Add money, in a **sandbox**: a payment provider's test environment, where no real money moves.

- A payment provider adapter behind a provider-neutral interface; server-side pricing.
- Guest checkout on the web.
- Durable, idempotent handling of provider notifications, with retry and dead-letter handling.
- The ledger with balanced entries for payments, fees, entitlements, refunds and reversals.
- The creator's pending balance as a read-only view derived from the ledger.
- Paid Request and Shout-out; Tip; Bid with ranking and position display.
- Fulfilment deadlines and automatic refunds.
- Cash paid in person, recorded by the creator and kept out of balances and payouts.
- Transaction controls and a reconciliation run with an exceptions queue.

**Exit check:** the financial acceptance tests pass in the sandbox. They include a duplicate notification, an unknown provider outcome, bid ranking, a retried refund, and a balanced ledger after every scenario.

**Published at this milestone:** the payment architecture in generic form: provider abstraction, notification inbox, ledger entries and automatic refunds.

## M5 — Settlement, referrals and operations features

**Status: In progress**

- Settlement Profiles (a creator's verified payout details) and creator onboarding with the provider.
- The cool-off, settlement eligibility, payout by the provider, and dispute handling.
- Referral codes, attribution, the reward ledger, reversal, payout and expiry.
- Support tickets, email notifications with preferences, and receipts.
- Privacy controls: export, closure and deletion.
- Creator starter pack generation.
- Administration screens for payments, refunds, disputes, reconciliation exceptions, moderation and configuration.

**Exit check:** in the sandbox, a payment moves from confirmed, through the cool-off, to a payout on a verified profile. A creator with no payout details builds up a pending balance and receives nothing. A referral reward accrues, reverses and expires correctly.

**Published at this milestone:** the settlement model in generic form, and the referral ledger design.

## M6 — Flutter mobile app

**Status: In progress**

The mobile app for Android and iOS. It must match the web experience: everything a guest, fan or creator can do on the web, they can do in the app, with the same rules and wording. The app adds camera QR scanning, push notifications and native sharing. Links into the app open the same destinations as on the web.

A parity matrix tracks this: one row per user-facing capability, with a column for web and a column for mobile.

**Exit check:** every row of the parity matrix is tested on both web and mobile.

**Sequencing:** M6 runs alongside M5, M7 and the web pilot. The pilot does not wait for the app, and the app is not released as a partial client.

**Published at this milestone:** the Flutter client structure and deep-link handling.

## M7 — Production operations

**Status: In progress**

Make the system safe to run for real users.

- Scripted provisioning, deployment, health checks, backup, restore and rollback, with their failure paths tested.
- Encrypted off-site backups and a restore drill into an isolated target.
- Monitoring, alerting and runbooks.
- A security review and an abuse-readiness review.
- The approvals required before real payments are switched on.

**Exit check:** the operations checks have recorded evidence, and a restore has been timed against the recovery targets.

**Published at this milestone:** deployment and recovery concepts, without infrastructure detail.

## M8 — Private beta and creator pilot

**Status: Planned**

A small group of invited creators use the platform with real payments.

- Reconciliation reviewed daily; support and moderation exercised for real.
- Measurement of how many first interactions succeed, how many scans turn into interactions, and the refund rate.
- The pilot starts on the web. The mobile app joins once it matches the web.

**Exit check:** recorded pilot evidence, the mobile app at parity and used in the pilot, and a go or no-go decision on a public release.

**Published at this milestone:** a pilot write-up.

## After the pilot

**Status: Planned**

The Spring Boot (Java), ASP.NET Core (C#) and FastAPI (Python) implementations of the API, built against the contracts and conformance fixtures the pilot has proven. See [CONTRACT_FIRST.md](https://github.com/Faka-iAction/contracts-public/blob/main/CONTRACT_FIRST.md).

## How this page is kept up to date

This page is updated at every milestone, together with a changelog. Each tutorial or post names the exact tagged version it describes, so a reader can reproduce the project at a known point. The public repositories never run ahead of the work: a feature is described as existing only once it does.
