# Glossary

**Status:** these terms describe a planned design. Nothing here is built yet. See the [roadmap](ROADMAP.md).

Terms are in alphabetical order. A term in **bold** inside a definition has its own entry.

## Product and people

**Bid** — A **Creator Action** type. A paid offer for priority, ranked against other bids. The detailed bid rules will be published with the contracts.

**Creator** — A **FAKA Member** who has added creator capability. A creator has one public profile and can publish **Creator Actions**. A creator is one kind of **Recipient**.

**Creator Action** — A configurable interaction that a creator publishes, such as "Request a song" or "Send a tip". The creator sets its type, price, options and rules. The first release has five types: **Request**, **Vote**, **Bid**, **Shout-out** and **Tip**.

**Creator Mode** — The view of the platform a **FAKA Member** uses when acting as a creator: the queue, Creator Actions, pending balances and profile settings. It is a view of the same account as **Fan Mode**.

**FAKA iAction** — The platform as a whole: shared identity, QR codes, Actions, payments, ledger, events and API.

**FAKA iRequest** — One **vertical** on FAKA iAction, focused on request-style interactions such as song requests. It is not a name for the platform.

**FAKA Member** — Any registered account. A member can sign in by email, by phone number or through a social login. A member is not permanently a fan or a creator. One account can be both.

**Fan Mode** — The view of the platform a **FAKA Member** uses when acting as audience: discover and follow creators, take part in Actions, see their own activity.

**Follow** — A **FAKA Member** subscribing to a creator so the creator appears in their Following list.

**Guest** — A participant without an account. A guest can take part, and pay, where the creator allows it. Taking part never creates an account without the person choosing to.

**Handle** — The short public name in a creator's page address, written with an @ sign. A creator can rename it. The old handle keeps working, redirects to the new one, and is not given to anyone else.

**MVP1** — The first release. MVP stands for "minimum viable product". See [MVP1_SCOPE.md](MVP1_SCOPE.md).

**Participant** — The person taking part in a Creator Action. A participant is either a **guest** or a **FAKA Member**.

**Recipient** — The generic term for whoever an Action is addressed to. A **creator** is one kind of Recipient and the only kind in the first release.

**Request** — A **Creator Action** type. The participant picks something the creator has made available, such as a song from a playlist. "I choose."

**Shout-out** — A **Creator Action** type. The participant sends a message for the creator to read out, display or deliver. It can be paid or free.

**Tip** (also Tip / Appreciation) — A **Creator Action** type. A voluntary amount sent to a recipient with nothing owed in return. It has no fulfilment step. "Thank you."

**Vertical** — A product built on the platform for one kind of use. **FAKA iRequest** is the first.

**Vote** — A **Creator Action** type. The audience picks among options the creator defined. "We choose." Votes are free in the first release. A vote cannot be changed once it is submitted.

## Actions and their lifecycle

**Action** (participant Action) — One person's use of a **Creator Action**: one specific song request, one bid, one tip. It has its own state, separate from the payment's state.

**Automatic refund** — A full refund issued without the participant asking, when a paid Action is declined by the creator or is not fulfilled by its **fulfilment deadline**.

**Fulfilment** — The creator doing what the Action asked for: playing the song, reading the message. The creator marks the Action as fulfilled.

**Fulfilment deadline** — The time by which the creator must fulfil a paid Action. It comes from the Creator Action's configuration, for example the end of a live session. It is shown to the participant before payment. If it passes without fulfilment, an **automatic refund** follows.

**State machine** — A defined set of states and the allowed moves between them. The platform keeps three separate ones for a paid interaction: the Action, the payment and the **settlement**.

## Money

**Cash receipt** — A record that a creator received cash in person. The creator confirms it while signed in. The platform does not process the cash, charges no fee on it, and never adds it to a **pending balance** or a payout.

**Cool-off** (cool-off period) — A mandatory waiting period between a payment being collected and the creator being paid out. The payment provider holds the funds during it. It exists so that refunds, disputes and reversals are paid from money that has not yet reached the creator.

**Entitlement** (creator entitlement) — The amount attributed to a creator for a payment, after fees, as recorded on the **ledger**.

**Ledger** — The platform's append-only record of financial movements. Entries are never edited or deleted; a correction is a new entry. The ledger is an accounting record. It is not an account that holds money.

**Non-custodial** — The platform does not hold participants' or creators' money. A licensed **payment provider** collects, holds and pays out.

**Payment provider** — The licensed company that processes payments, holds funds during the **cool-off**, and pays creators out.

**Payout** — The transfer of money from the payment provider to a creator's verified payout details.

**Pending balance** — A read-only figure shown to a creator: what has been collected for them and not yet settled. It is calculated from the **ledger**. It cannot be spent, topped up or withdrawn. It is not a **wallet**.

**Platform fee** — The fee the platform charges on a payment collected through the payment provider. It is recorded as its own ledger entry.

**Processing fee** — The payment provider's own fee for handling a payment. It is recorded as its own ledger entry.

**Reconciliation** — A regular check of the **ledger** against the payment provider's records. Differences go to an exceptions queue for a person to resolve.

**Referral Reward** — A reward allocated to an eligible **FAKA Member** who referred someone, under the rules of the referral programme. It is recorded on the ledger and paid to verified payout details. It is not a spendable balance.

**Settlement** — The transfer of a creator's eligible funds through the payment provider. A payment becomes eligible for settlement when the **cool-off** has passed, the Action has been fulfilled, and the creator has a verified **Settlement Profile**.

**Settlement Profile** — A creator's payout details, verified before any money is paid out. A creator can offer paid Actions before setting one up, but receives nothing until it is verified.

**Wallet** — A balance a user can top up, spend or withdraw from. FAKA iAction has none, by design.

## Engineering

**Block** — The project's name for a shared business module. Web controllers and API controllers both call Blocks, so business rules exist in one place.

**Conformance test** — A language-neutral test that checks a backend against the **contract**: given this input, expect this output, this state change, or this error.

**Contract** — The precise description of the API and events that every implementation must follow. See [CONTRACT_FIRST.md](https://github.com/Faka-iAction/contracts-public/blob/main/CONTRACT_FIRST.md).

**Deep link** — A link that opens a specific page or app screen, such as one creator's request page.

**Domain event** — A record that something meaningful happened, such as "payment confirmed". Events drive notifications, search indexing and live updates. They are not used to copy data between backends.

**Idempotent** — An operation that has the same effect whether it runs once or several times. Payment handling and refunds must be idempotent so that a repeated message cannot charge or refund twice.

**Outbox** (transactional outbox) — A database table where an event is written in the same transaction as the business change it describes. A separate process then publishes it. This prevents an event being lost, or published for a change that never happened.

**Polyglot** — Implemented in more than one programming language. Four backends are planned: Symfony (PHP), Spring Boot (Java), ASP.NET Core (C#) and FastAPI (Python). They share one database and one contract.

**QR resource** — The record behind a printed QR code. The code contains a short identifier; the server looks it up and redirects to the right page. The target can change, and the code can be suspended, revoked or replaced, without reprinting.

**Sandbox** — A payment provider's test environment, where no real money moves.

**Webhook** — A server-to-server message from the payment provider, for example to say a payment was confirmed.
