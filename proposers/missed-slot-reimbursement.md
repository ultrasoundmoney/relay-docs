# Missed slot reimbursement

If a proposer includes a bid delivered by the Ultra Sound relay and the payload does not make it on chain, the slot is missed — the proposer can no longer propose a different block and loses the bid. The beacon block itself stays on chain, so the consensus-layer proposer reward is still paid: the protocol pays it when processing the beacon block, independent of the payload ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732#fork-choice), [Gloas block processing](https://github.com/ethereum/consensus-specs/blob/master/specs/gloas/beacon-chain.md#block-processing)). When the miss is caused by us or by a collateralized builder, we aim to make the proposer whole:

**Reimbursement = bid value**

With ePBS, this applies to trusted payments only. A trustless payment is paid from the builder's stake by the protocol, even if the payload is never revealed, as long as the block that includes the bid gets enough attestations.

### Bid value

The value of the bid we delivered — the same value your client logged from `execution_payload_bid`, verifiable via the [data API](../builders/data-api.md) (`proposer_payload_delivered`). How much of it we cover depends on whether the failure was lose-lose or win-lose:

- **Liveness failure (lose-lose)** — the payload that would have paid you did not land, e.g. a missed slot from a bug or operational fault. Nobody wins. Capped at 10 ETH.
- **Foul play (win-lose)** — the builder intentionally did not pay what their bid promised, e.g. by paying themselves instead. Covered in full: from the builder's collateral for bids up to the amount they posted, and by simulation before we deliver the bid for anything above it.

See [on-chain incidents](../builders/optimistic-relaying-builder-guide.md#on-chain-incidents) for detail.

### Insufficient proposer payment

If a bad payload lands on chain with a short proposer payment (instead of a missed slot), reimbursement is the payment shortfall. The same distinction applies: a shortfall the builder intended, e.g. paying themselves, is foul play; otherwise it is a liveness failure.

### Payment

Payment is made to the fee recipient in the bid for the missed slot, within 48 hours of the incident. When a builder is at fault we ask the builder to pay the proposer directly and share the transaction with us; without proof of payment within 48 hours we may use the builder's collateral — see [optimistic relaying](../builders/optimistic-relaying-builder-guide.md). We hold ourselves to the same standard for failures on our own side.

## Questions?

Ping us on Telegram: [@ultrasoundrelay](https://t.me/ultrasoundrelay) or email [contact@ultrasound.money](mailto:contact@ultrasound.money).
