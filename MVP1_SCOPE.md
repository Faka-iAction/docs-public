# MVP1 scope

**Status:** planned. Nothing on this page is built yet. See the [roadmap](ROADMAP.md).

**MVP1** is the name for the first release of FAKA iAction. MVP stands for "minimum viable product": the smallest version that is useful to real users.

MVP1 is one application, built with Symfony (a PHP framework), that serves both the web pages and the API. It is planned for a pilot with a small group of DJs, musicians and radio presenters in South Africa.

## In and out

| In MVP1 | Not in MVP1 |
|---|---|
| Self-managed creator profiles, guest participation, QR codes and deep links | Profiles managed by an organisation on someone's behalf, teams, agencies |
| Request, Vote (free), Bid, Shout-out, Tip | Donation, Feedback, paid votes, Contact Cards |
| Online card and instant bank transfer through one payment provider; cash paid in person | A second provider, e-wallets, vouchers, other countries |
| Ledger, mandatory cool-off, automatic refunds, reconciliation, payout by the provider | Wallets of any kind |
| Referral reward ledger, launch fee programme | Sponsorship marketplace, self-service advertising |
| Moderation, support tickets, email notifications, privacy controls | WhatsApp notifications, AI moderation |
| MySQL 8.4 LTS, Valkey, MySQL full-text search, PDF generation in PHP | A dedicated search engine, a message broker, a desktop overlay app |
| Flutter mobile app at parity with the web experience | A React client; Spring Boot, ASP.NET Core and Python backends (these follow the pilot) |

"Not in MVP1" means not in the first release. Several of these items are part of the longer-term design and are planned for later.

## Notes on the "in" column

Terms are defined in the [glossary](GLOSSARY.md).

**Self-managed creator profiles.** A creator sets up and runs their own profile. A member has one creator profile. Members can sign in by email, by phone number or through a social login. A **guest** is a participant without an account; guests can take part where the creator allows it. A **deep link** is a link that opens a specific page, such as one creator's request page, instead of a home page.

**Five Action types.** Request, Vote, Bid, Shout-out and Tip. Votes are free in MVP1, and a vote cannot be changed once it is submitted. See [What is FAKA iAction](WHAT_IS_FAKA_IACTION.md) for what each one means.

**Payments.** Card and instant bank transfer go through one payment provider. Cash handed over in person is not processed by the platform. The creator can record that they received it, and that record is kept apart from provider payments.

**Financial controls.**

- The **ledger** is an append-only record of every financial movement.
- The **cool-off** is a mandatory waiting period between a payment being collected and the creator being paid out.
- An **automatic refund** is issued when a paid Action is declined or is not fulfilled by its deadline.
- **Reconciliation** is a regular check of the ledger against the payment provider's records.
- **Payout** is made by the provider to the creator's verified details. There is no wallet.

**Referral reward ledger.** A member can refer others and earn rewards under programme rules. Rewards are recorded on the ledger and are paid to verified payout details. They are not a spendable balance. The **launch fee programme** is a set of introductory fee rules for the launch period.

**Operations.** Moderation of public text, report and block, support tickets, email notifications with preferences, and privacy controls including data export and account closure.

**Technology.** MySQL is the database and also provides search in MVP1. Valkey is an in-memory data store used for sessions, cache, locks and the job queue.

**Mobile.** The Flutter app is planned to match the web experience: everything a guest, fan or creator can do on the web, they can do in the app. The pilot starts on the web. The app joins once it matches.

## Why the "out" column is out

- **Organisation-managed profiles, teams and agencies** add roles and safeguards that are designed as a later phase.
- **Donation** is a different thing from a Tip and has its own rules. It is not offered through Tip.
- **Paid votes** are left out of the first release. The Action model allows them to be added later.
- **Wallets** are excluded by design, not postponed. See the [architecture overview](https://github.com/Faka-iAction/architecture-public/blob/main/OVERVIEW.md#7-money-a-non-custodial-ledger-and-no-wallet).
- **A dedicated search engine and a message broker** are deferred until measured need justifies running them.
- **The other three backends** (Spring Boot, ASP.NET Core, Python) are part of the project and are planned for after the pilot, built against contracts the pilot has proven.
