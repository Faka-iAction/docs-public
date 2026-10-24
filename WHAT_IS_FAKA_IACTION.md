# What is FAKA iAction?

**Status:** nothing described on this page is built yet. This page describes the planned first release. See the [roadmap](ROADMAP.md) for what is in progress.

## In one paragraph

FAKA iAction is a platform, being built, that lets an audience interact with a creator by scanning a QR code or opening a link. A **creator** is anyone with an audience: a DJ, a musician, a radio presenter, a podcaster. The creator decides what the audience can do, such as request a song, vote, or send a tip. An audience member scans, picks what they want, pays if there is a price, and the creator sees it and responds. The audience member does not need to install an app or create an account.

## The names

- **FAKA iAction** is the platform: the shared system for profiles, QR codes, interactions, payments and records.
- **FAKA iRequest** is one product on that platform, focused on requests such as song requests. It is the first of what may become several products. The project calls each such product a **vertical**.

When this documentation talks about the whole system, it says FAKA iAction.

## The flow: scan → interact → pay → outcome

Every interaction follows the same four steps.

```mermaid
flowchart LR
    A["Scan<br/>a QR code or open a link"] --> B["Interact<br/>choose what to do"]
    B --> C["Pay<br/>only if there is a price"]
    C --> D["Outcome<br/>the creator responds"]
```

1. **Scan.** The audience member scans a QR code on a poster, a screen or a table card, or taps a link the creator shared. A web page opens. Nothing has to be installed.
2. **Interact.** The page shows what the creator offers. Each thing on offer is called a **Creator Action**. The audience member picks one and fills in what it needs, for example a song.
3. **Pay.** If the creator set a price, the audience member pays. If the Action is free, this step is skipped. The audience member can do all of this as a **guest**, meaning without an account.
4. **Outcome.** The creator sees the interaction and responds: plays the song, reads the message, or simply receives the tip. If the creator does not deliver something that was paid for, the money is refunded automatically.

## What a creator can offer

The first release is planned to include five kinds of Creator Action.

| Action | What it means for the audience member |
|---|---|
| **Request** | "I choose." Pick something the creator has made available, such as a song from their playlist. |
| **Vote** | "We choose." Vote among options the creator set, such as which song is next. Voting is free in the first release. A vote cannot be changed once it is submitted. |
| **Bid** | "I want priority." Make a paid offer for priority, ranked against other bids. |
| **Shout-out** | Send a message for the creator to read out or display. |
| **Tip** | "Thank you." Send an amount you choose. Nothing is owed in return. |

## Example 1: a song request to a DJ

A DJ is playing at a venue on a Friday night. Before the night, the DJ set up a Creator Action called "Request a song", limited to songs on the playlist for that night, with a price the DJ chose. Say the price is R20. The DJ printed the QR code for that Action and put it on the tables.

1. **Scan.** Thandi is at a table. She points her phone camera at the QR code. The DJ's request page opens in her browser.
2. **Interact.** She sees the playlist, searches for a song and selects it. The page shows the price and the **fulfilment deadline**: the time by which the DJ must play the song. Here the deadline is the end of the set.
3. **Pay.** Thandi pays R20 as a guest, by card or instant bank transfer. She does not create an account. She can leave an email address if she wants a receipt.
4. **Outcome.** The request appears in the DJ's queue once the payment is confirmed. From here there are two ways it can end:
   - The DJ plays the song and marks the request as fulfilled. Thandi's page shows that it was fulfilled.
   - The set ends and the DJ did not play it, or the DJ declined it. The request expires and Thandi's R20 is refunded in full. She does not have to ask.

The DJ is not paid the moment Thandi pays. The payment provider holds the money for a **cool-off period**: a waiting period that exists so refunds like the one above can be paid from money that has not yet left. After the cool-off, and once the request is fulfilled, the money is paid out to the DJ's verified bank details. Until then the DJ sees it as a **pending balance**, which is a read-only figure showing what has been collected and not yet paid out.

## Example 2: a tip

A guitarist is playing at a market. A card on the guitar case shows a QR code for a Tip.

1. **Scan.** Sipho scans the code. The guitarist's tip page opens.
2. **Interact.** The page shows a few suggested amounts and a box to enter another amount. Sipho picks one and adds a short message.
3. **Pay.** He pays as a guest.
4. **Outcome.** The guitarist sees the tip and the message. There is nothing to fulfil, because a tip is not a purchase. It is complete once the payment is confirmed.

A tip has no fulfilment deadline, so the automatic refund in the first example does not apply to it. It still waits out the cool-off period before it is paid out to the guitarist.

Sipho could also hand over cash. The platform does not process cash. The guitarist can record that they received it, and that record is kept apart from payments made through the platform.

## What FAKA iAction does not do

- It does not host video or audio streams. It works alongside whatever platform or venue the creator already uses.
- It does not hold money for anyone. There is no wallet, no balance to top up and nothing to withdraw. Payments are collected, held and paid out by a licensed payment provider. The platform keeps the record of what happened.
- It does not make anyone register. An audience member can take part as a guest. Registering is offered afterwards and is always a choice. A person who does register can sign in by email, by phone number or through a social login.
- It does not make a registered person choose between being a fan and being a creator. One account can be both.

## Who it is for first

The first release is planned for a small group of DJs, musicians and radio presenters in South Africa. The design is meant to serve other kinds of creator later.

## Why the project is public

The build is documented as it happens, so that others can learn from it. The public repositories explain the design and, later, show educational versions of the code at tagged versions. Production configuration, commercial terms and security-sensitive detail are kept private by design.

## How to follow the build

1. Read [MVP1_SCOPE.md](MVP1_SCOPE.md) to see what the first release includes and leaves out.
2. Check [ROADMAP.md](ROADMAP.md) for the milestones and their status.
3. Use [GLOSSARY.md](GLOSSARY.md) when a term is unfamiliar.
4. For the engineering detail, read the [architecture overview](https://github.com/Faka-iAction/architecture-public/blob/main/OVERVIEW.md) and the [contract-first approach](https://github.com/Faka-iAction/contracts-public/blob/main/CONTRACT_FIRST.md).
