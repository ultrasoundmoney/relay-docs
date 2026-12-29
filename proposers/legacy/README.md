# Proposers before ePBS

_For slots before the Glamsterdam fork only. These pages will be removed some time after the mainnet fork. For ePBS see the [proposer docs](../)._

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

## Index

- [Connection guide](connection-guide.md) — picking a sidecar, choosing a URL, FAQ.
- [get_header endpoint](get-header.md) — what to expect from `GET /eth/v1/builder/header/...` and which response codes mean what.
- [Missed slot reimbursement](missed-slot-reimbursement.md) — what we pay if a slot is missed for a header we delivered, and how it is calculated.
