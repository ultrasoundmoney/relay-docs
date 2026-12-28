# execution_payload_bid endpoint

Under ePBS, builders submit blocks to relays, and proposers call relays to get the best available bid. If the proposer includes the bid in its signed block, the corresponding payload is revealed to go on-chain.

When calling `POST /eth/v1/builder/execution_payload_bid/{slot}/{parent_hash}/{parent_root}/{proposer_pubkey}` you may see the following response codes:

```
1. 200 OK          - the top bid
2. 204 No Content  - we do not have any bid to give you
3. 400 Bad Request - the request is invalid, e.g. its signed auth does not match the slot or our URL
```

All 4xx responses have JSON bodies with a message explaining the same as written above. If you see these responses >1% of the time, when you are the proposer for the current slot and call us for a bid, then please come talk to us: https://t.me/ultrasoundrelay. We want to get you the best bid.

Our relay expects the proposer to call once, wait for a reply as long as they're comfortable, then either

1. Hit a deadline and use the best bid they do have
2. Receive all replies early and select the best of those.

If you prefer non-default behavior, or want more optimal bid requesting behavior, we're flexible–please come talk to us so we can collaborate.
