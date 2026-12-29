# Connection guide

With ePBS there are two ways to connect:[^pre-epbs]

1. **Directly**: add our URL as a builder URL in your validator client, with a trusted payment cap. Your beacon node then requests bids from us itself.
2. **Through a sidecar** such as [Commit-Boost](https://commit-boost.github.io/commit-boost-client/get_started/epbs) or [MEV-Boost](https://github.com/PBS-Foundation/mev-boost): your validator client points at the sidecar, which requests bids from the relays in its own config.[^sidecar]

Either way, you set the trusted payment cap in your validator client.

When selecting a URL two choices are required.

1. Which network is the proposer on?
2. Does this proposer require that every block offered has been filtered for OFAC transactions? For details on how we handle OFAC see [ofac.md](ofac.md).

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

## Trusted payment cap

A bid can pay you in two ways: trustless, from a builder's stake on the consensus layer, or trusted, inside the execution payload as before ePBS. Your client counts a trusted payment only up to the cap you set, and tells us that cap. Clients default it to 0, which means trustless bids only, limited by builder stake.

We recommend no limit: `18446744073709551615` (gwei), the largest value the field holds. See [our view on ePBS](../epbs/post-epbs.md#collateral-requirement-caps-bid-value-and-centralizes-the-builder-market) for why.

| Client | Relay URL | Trusted payment cap (gwei) | Also needed |
| --- | --- | --- | --- |
| [Lighthouse](https://lighthouse-book.sigmaprime.io/gloas_builder_config.html) | VC `--builder-urls`, or `builder_definitions.yml` | `--builder-max-execution-payment`, or `max_execution_payment` per builder | |
| [Teku](https://docs.teku.consensys.io/reference/cli) | `--builder-urls`, or `builder.builders` in the proposer config | `--builder-max-execution-payment`, or `max_execution_payment` per builder | |
| [Prysm](https://github.com/OffchainLabs/prysm/blob/v7.4.0/cmd/validator/flags/flags.go#L391) | VC `--builder-urls`, or `builder.builders` in proposer settings | `--builder-max-execution-payment`, or `max_execution_payment` | |
| [Lodestar](https://chainsafe.github.io/lodestar/run/validator-management/vc-configuration/) | VC `--builder.urls`, or `builder.builders` in the proposer config | `--builder.maxExecutionPayment` | `--allowDangerousTrustedPayments` |
| [Nimbus](https://github.com/status-im/nimbus-eth2/blob/v26.12.1/beacon_chain/conf.nim#L660) | `--payload-builder-url` | `--builder-max-execution-payment` | |
| [Grandine](https://github.com/grandinetech/grandine/blob/3.0.0-rc.5/runtime/src/grandine_args.rs#L947) | `--payload-builder-urls` | `--default-builder-max-execution-payment` | `--allow-trusted-payments` |
| [Vouch](https://github.com/attestantio/vouch/blob/master/docs/executionconfig.md) | `epbs_builder_config.builders` in the execution config | `max_execution_payment` | `auth_data`: the hex of our hostname |

## Bid timeout

When your slot comes up, your beacon node asks relays for bids and waits up to its bid timeout. It sends that timeout to us, and we answer just before it ends with the best bid we have by then. Bids keep rising during the auction, so a longer timeout means higher bids on average. The cost is that your block goes out later, and close to the deadline it risks being late, which is why clients cap how long they wait.

| Client | Bid timeout |
| --- | --- |
| Lighthouse | BN [`--builder-bid-timeout`](https://lighthouse-book.sigmaprime.io/help_bn.html) |
| Teku | Not configurable |
| Prysm | BN [`--builder-bid-timeout`](https://github.com/OffchainLabs/prysm/blob/v7.4.0/cmd/beacon-chain/flags/base.go#L128) |
| Lodestar | BN [`--builder.bidDeadline`](https://chainsafe.github.io/lodestar/run/beacon-management/beacon-cli/) |
| Nimbus | Not configurable |
| Grandine | Not configurable |
| Vouch | Set on the beacon node |

If you want help or data on tuning it, [talk to us](https://t.me/ultrasoundrelay).

## Direct regional connections (advanced)

For most operators, use `relay.ultrasound.money` or `relay-filtered.ultrasound.money`. Cloudflare attempts to route these hostnames to the appropriate region using geo-based DNS resolution.

Experienced staking operators who know which region is closest to the server their proposer connects from can instead configure a direct regional endpoint. The following hostnames are available on mainnet:

| Region | Unfiltered | Filtered (OFAC) |
| --- | --- | --- |
| Europe | `relay-eu.ultrasound.money` | `relay-filtered-eu.ultrasound.money` |
| United States | `relay-us.ultrasound.money` | `relay-filtered-us.ultrasound.money` |
| Japan | `relay-jp.ultrasound.money` | `relay-filtered-jp.ultrasound.money` |

Replace only the hostname in your mainnet relay URL, keeping `https://` and the same relay pubkey. For example, the unfiltered Europe URL is:

```text
https://0xa1559ace749633b997cb3fdacffb890aeebdb0f5a3b6aaa7eeeaf1a38af0a8fe88b9e4b1f61f236d2e64d95733327a62@relay-eu.ultrasound.money
```

Choose **only one Ultra Sound endpoint** per connecting server: either the default hostname or one regional hostname, with your intended filtering preference. Configuring the wrong region or adding multiple Ultra Sound endpoints is likely to hurt proposal performance and reduce rewards. A regional endpoint replaces the default endpoint in your configuration. Choose based on the location of the server making requests to the relay, not your operator's office or headquarters. If you're unsure, use the default hostname.

## FAQ

### Should I add filtered vs non-filtered?

Several parties, usually US staking operators, have asked us to, in their slots, only accept blocks from builders which have been filtered for transactions containing addresses on the US OFAC sanctions list. What violation or compliance looks like for you we cannot help you with. This is not legal advice. If you require filtering, the filtered URL is available.

### Is there a benefit to adding both filtered and non-filtered URLs?

No, please don't. The URL is treated as a stated preference. A config value if you will. Your client will send your preferences to our relay before each proposal. Adding both URLs means we see the same proposer pubkey sending both, conflicting, preferences. As we cannot follow both, our relay follows whichever arrives first for that slot.

### How many relays should I add, I see there are a handful available?

This is ultimately up to the operator. We'll offer our highest bid for a given slot and they'll offer theirs. Your client will automatically select the highest. We recommend adding several so we are forced to offer our best bids. Several public dashboards exist like [relayscan.io](https://relayscan.io/) or [rated.network](https://explorer.rated.network/relays?network=mainnet&timeWindow=30d) to show how many slots different relays have the highest bid.

This recommendation is about different relay operators. Use only one Ultra Sound endpoint, as explained under [direct regional connections](#direct-regional-connections-advanced).

### Why the long pubkey in the URL?

Before ePBS, your client used it to verify any bids it receives are signed with that pubkey, i.e. came from the same party that wrote these docs. With ePBS, your beacon node verifies every bid against the builder's pubkey registered on chain instead. MEV-Boost and Commit-Boost still require the pubkey in relay URLs, so we keep it.

### I have a different question

[https://t.me/ultrasoundrelay](https://t.me/ultrasoundrelay)

[^pre-epbs]: For MEV-Boost, Vouch and Commit-Boost before the fork, see the [pre-ePBS connection guide](legacy/connection-guide.md).

[^sidecar]: Commit-Boost adds features on top, such as one validator client entry for all relays, bid streaming and request timing settings. We support Commit-Boost's delegated auth and serve the bid stream: set `get_header = "stream"` on our relay entry. See the sidecars' docs for ePBS setup.
