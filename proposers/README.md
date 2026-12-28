# Proposers

Connect your proposer to the Ultra Sound relay to receive higher-paying blocks.

These docs cover ePBS, from the Glamsterdam fork on. For the setup before the fork, see the [pre-ePBS docs](legacy/).

> **Set a high trusted payment cap for us.** Clients default it to 0, which means trustless bids only. See the [connection guide](connection-guide.md#trusted-payment-cap).

## Relay URLs

```
# mainnet - unfiltered
https://0xa1559ace749633b997cb3fdacffb890aeebdb0f5a3b6aaa7eeeaf1a38af0a8fe88b9e4b1f61f236d2e64d95733327a62@relay.ultrasound.money

# mainnet - filtered (OFAC)
https://0xa1559ace749633b997cb3fdacffb890aeebdb0f5a3b6aaa7eeeaf1a38af0a8fe88b9e4b1f61f236d2e64d95733327a62@relay-filtered.ultrasound.money

# hoodi - unfiltered
https://0xb1559beef7b5ba3127485bbbb090362d9f497ba64e177ee2c8e7db74746306efad687f2cf8574e38d70067d40ef136dc@relay-hoodi.ultrasound.money

# hoodi - filtered (OFAC)
https://0xb1559beef7b5ba3127485bbbb090362d9f497ba64e177ee2c8e7db74746306efad687f2cf8574e38d70067d40ef136dc@relay-filtered-hoodi.ultrasound.money
```

Advanced operators can also use [direct regional connections](connection-guide.md#direct-regional-connections-advanced). For most operators, the default URLs above are recommended; choosing the wrong region or configuring multiple Ultra Sound endpoints is likely to hurt proposal performance and reduce rewards.

## Index

- [Connection guide](connection-guide.md) — configuring your client, choosing a URL, FAQ.
- [OFAC](ofac.md) — how the filtered URL is maintained.
- [execution_payload_bid endpoint](execution-payload-bid.md) — what to expect from `POST /eth/v1/builder/execution_payload_bid/...` and which response codes mean what.
- [Missed slot reimbursement](missed-slot-reimbursement.md) — what we pay if a payload is missing for a bid we delivered, and how it is calculated.
- [Pre-ePBS docs](legacy/) — MEV-Boost, Vouch and Commit-Boost before the fork.

## Questions?

Ping us on Telegram: [@ultrasoundrelay](https://t.me/ultrasoundrelay) or email [contact@ultrasound.money](mailto:contact@ultrasound.money).
