# Optimistic relaying

An onboarding guide for builders interested in low-latency optimistic relaying with [the Ultra Sound relay](https://relay.ultrasound.money).

**TLDR**

1. Share with us over Telegram or Discord the list of builder pubkeys you want promoted for optimistic relaying. We will manually review recent bid submissions from those pubkeys to ensure a low historical rate of bad bids. A bad bid is one with an invalid block or an insufficient payment to the proposer.
2. Post stETH collateral to `relay.ultrasound.eth` and share the transaction details with us. The transaction sender must be an address publicly associated with one of your builder pubkeys, ideally your primary fee recipient address.
3. Each optimistic key sits under one collateral. A bad bid makes the key that sent it pessimistic at once and holds back the bid's value from that collateral. Your other keys stay optimistic. You get an alert in your Telegram group, and once the cause is fixed the repromote button in that alert makes the collateral's keys optimistic again. Bad bids and repromotions are shared with Titan and Aestus, so a key that turns pessimistic on one relay turns pessimistic on all three.
4. A bad bid that wins the auction and is signed by the proposer will cause an on-chain incident, i.e. a missed slot or an insufficient proposer payment. We expect you to directly compensate the proposer per [missed slot reimbursement](../proposers/missed-slot-reimbursement.md) — the bid value plus the estimated missed CL proposer reward — within 48 hours and send us the transaction details.
5. Without receiving proof the proposer was compensated within 48 hours we may use your collateral to compensate the proposer ourselves.

### Purpose

This document outlines key aspects of optimistic relaying with the Ultra Sound relay. Optimistic relaying allows builders to significantly reduce the latency of their bid submissions through asynchronous simulation. For more detail see [the proposal](https://github.com/michaelneuder/opt-relay-docs/blob/main/proposal.md), [the implementation](https://github.com/flashbots/mev-boost-relay/pull/285), and the discussion in [MEV community call #0](https://collective.flashbots.net/t/mev-boost-community-call-0-23-feb-2023/1348).

### Collateral

Collateral for optimistic relaying must be posted to `relay.ultrasound.eth` from an address publicly associated with one of your builder pubkeys, ideally your primary fee recipient address. The stETH reward paid by Lido is kept by Ultra Sound to fund the relay. If you prefer to send ETH, we reserve the right to stake and return your collateral 1:1, as stETH. Please contact us if you wish to stop optimistic relaying and have your collateral returned.

### Collateral and keys

Every key that is relayed optimistically sits under exactly one collateral. A collateral can back a single key or many. You tell us which keys go under which collateral, and you can have more than one collateral with us.

Keys under the same collateral share it. A bid is relayed optimistically when its key is optimistic and its value is at most what is available on the key's collateral: the collateral minus anything held back for bad bids (see below). The collateral includes what you posted for it at Titan and Aestus, see [Shared with Titan and Aestus](#shared-with-titan-and-aestus). A larger submission is not rejected; it is simulated before it enters the auction, like any bid from a pessimistic key.

Consider a builder with two collaterals:

```
collateral A: 1 ETH   keys 0xaaaa…, 0xbbbb…
collateral B: 1 ETH   key  0xcccc…
```

`0xaaaa` and `0xbbbb` share collateral A, so each can bid optimistically up to 1 ETH. `0xcccc` has collateral B to itself. (1 ETH of collateral would in practice be counted as 0.99 ETH, keeping 0.01 ETH toward the CL-rewards component of a potential [reimbursement](../proposers/missed-slot-reimbursement.md).)

### When an optimistic bid is bad

A bad bid is one whose block turns out to be invalid or to underpay the proposer when we simulate it after accepting it optimistically. When that happens:

- **The key that sent it becomes pessimistic.** On the auction that found the fault this happens before the key's next submission is processed, and our other auctions follow within a slot. Pessimistic means your submissions from that key are simulated before they count.
- **The bid's value is held back from the collateral.** For each slot with bad bids, the largest bad bid of that slot is held back; held amounts of different slots add up. What is held back stays held until the collateral is repromoted.
- **Your other keys carry on.** Other keys under the same collateral stay optimistic, with what is left of the collateral available to them. Keys under your other collaterals are not affected at all.
- **You get an alert** in your Telegram group with the slot, key, block hash, bid value and the simulation error, and a repromote button. The alert is sent once the slot after the fault has passed, so that further bad bids under the same collateral in that slot are folded into the same alert.

In the example above, if `0xaaaa` sends a bad 0.4 ETH bid, `0xaaaa` turns pessimistic, `0xbbbb` stays optimistic for bids up to 0.6 ETH, and `0xcccc` keeps bidding optimistically up to 1 ETH as before.

Previously one bad bid demoted every key sharing the builder's collateral. A single malfunctioning key now costs much less: only that key loses optimistic status, and only the value of its bad bids is held back.

Some simulation errors point to a problem on our side rather than yours. For those the key is made pessimistic and the value held back in the same way, but you are not alerted straight away. Once the slot has settled we check whether it was missed. If it was not, the fault is cleared and the key is optimistic again within about a slot, with nothing for you to do. If it was, it is treated as a normal bad bid and you get the alert. Only then is it shared with Titan and Aestus; a fault we clear is never shared.

### Getting back to optimistic

Find and fix what caused the bad bid first. Then press the repromote button in the alert. This repromotes the collateral: every key under it is optimistic again and nothing is held back from it any more. A button works once and expires after 7 days; if it has expired, or your group has no button, ask us and we will repromote the collateral.

We promote your keys for the first time by hand, after your collateral is posted and you have told us you are ready.

### Shared with Titan and Aestus

Ultra Sound, Titan and Aestus share optimistic status with each other: the three relays agree on an id for each of your collaterals and on which keys sit under it, and tell each other about bad bids and repromotions as they happen.

- **A bad bid found by any of the three** makes the key pessimistic on all three relays and holds back its value from that collateral on each of them. We alert you only about bad bids found on our relay. For one found on Titan or Aestus, they are the ones to ask about it.
- **A repromotion on any of the three** repromotes the collateral on all three. Pressing our button also clears bad bids that Titan or Aestus found under that collateral, so fix whatever caused all of them first.
- **Collateral counts across relays.** On our relay, a collateral is worth the sum of what you posted for it at all three, e.g. 10 ETH with us, 20 ETH at Titan and 5 ETH at Aestus backs 35 ETH of bids here. This has been live on Ultra Sound since 21 December 2026. Titan and Aestus each decide when to do the same, so ask them what your collateral is worth on their relay.
- **Keep your keys in the same places everywhere.** When you add a key, move one to another collateral or start a new collateral, tell all three relays. If another relay reports a bad bid for one of your keys under a different collateral than the one we hold it under, we pause that collateral: all of its keys are pessimistic here until we have sorted out with you and the other relays where the key belongs.

We can also pause a collateral by hand, e.g. while we look into an incident. A paused collateral backs nothing on our relay, so all of its keys are pessimistic here until we resume it. If your keys are pessimistic and you don't know why, ask us.

### Bid adjustments

[Bid adjustments](bid-adjustment.md) are switched on and off separately from optimistic status. They are switched off when an adjusted block of yours turns out to be faulty. Your submissions are still accepted, they are just no longer adjusted.

The switch goes off for all of your keys at once and stays off until it is switched back on. Nothing switches it back on automatically, whatever the error was. This is not an optimistic demotion: nothing is held back from your collateral and your keys stay optimistic.

You get an alert in your Telegram group shortly after, with its own repromote button. Pressing it switches adjustments back on as they were set up before they went off, e.g. a builder whose adjustments are still in testing stays in testing. As with optimistic faults, fix the cause before pressing it. If your group has no button, ask us.

### On-chain incidents

Optimistic relaying means a bad block can occasionally make it on-chain, or a slot can be missed. When a proposer signs a header we delivered but does not receive the promised payment, how much we cover depends on whether the failure was lose-lose or win-lose:

- **Liveness failure (lose-lose)** — a bid was promised, but the block that would have paid the proposer and earned the builder a profit did not land, e.g. a missed slot from a bug, an operational fault or a payload that could not be delivered in time. Nobody wins. These are rare and happen despite everyone's best intentions. The builder or relay at fault compensates the proposer up to 10 ETH of bid value. No software system is 100% reliable, and proposers pay nothing for this coverage. We hold ourselves to the same standard on our own side.
- **Foul play (win-lose)** — a builder intentionally does not pay the proposer what their bid promised, e.g. by paying themselves instead. We compensate the proposer in full: from the builder's collateral for bids up to the amount they posted, and by simulation for anything above it.

Bids are only relayed optimistically when their value is at most the builder's collateral. For any larger bid we simulate the block and verify it pays the proposer before handing out the header, so the value a builder can take through foul play is always covered by their collateral.

These categories are deliberately broad, and telling them apart is a judgment call. We judge each incident on its own facts, so a new way of shorting a proposer doesn't escape being treated as foul play just because it's new.

When the builder's collateral is in scope we ask the builder to send ETH directly to the proposer's fee recipient and share the transaction with us. If we don't receive that proof within 48 hours we may use the collateral to compensate the proposer ourselves.

In both cases the amount owed to the proposer is computed as described in [missed slot reimbursement](../proposers/missed-slot-reimbursement.md).
