# Rate limits

Auction throughput is scarce. In the last second of a slot, every submission we process takes time we could spend on another builder's new top bid. So we give the most room to builders whose bids compete for the top bid, and keep everyone else to a level that doesn't slow the auction down.

There are three tiers. Limits apply per relay region (RBX, VIN, TYO).

| Tier | Who | Requests | Bytes per slot |
| --- | --- | --- | --- |
| Public | Anyone, with or without an API token | 50 per minute, burst of 5 per IP without a token, 50 with one | 16 MiB with a token |
| Standard | ≥0.1% market share, or $500/month | 120 per minute, burst of 120 | 32 MiB |
| Full | >1% market share | No request limit | 120 MiB |

Market share is measured over the last 30 days, across all relays, in two ways: your share of all mainnet blocks, and your share of the total value those blocks paid to proposers. Whichever is higher counts. A builder that wins fewer blocks, but valuable ones, qualifies on value.

### Public

Anyone can submit without an API token. Submissions are then limited per IP address, with a burst of 5. That is enough to try the relay out, e.g. to check your bids are valid, but not to compete.

We recommend getting an API token even on this tier. Ask us on [Telegram](https://t.me/ultrasoundrelay). With a token, the 50 per minute are counted per token instead of per IP, the burst goes up to 50, and you can send [dehydrated submissions](builder-getting-started.md#block-deltas). A burst of 50 means you can save up a minute of submissions and spend them in a single slot, i.e. compete properly in about one slot in five. The 16 MiB byte budget fits that easily with dehydrated submissions, less so with full blocks.

TCP submissions skip the per-minute request limits, so they start at the standard tier.

### Standard

Builders with at least 0.1% market share get an API token on the standard tier for free. Ask us on [Telegram](https://t.me/ultrasoundrelay).

Below 0.1% you can still get standard access at $500/month. If you are serious about building, the first month is free, so you can show what your builder does before paying anything.

A burst of 120 means you can send up to 120 submissions at once, e.g. in the last second of a slot, and then 2 per second as the burst refills. In practice that is a heavy slot every few slots, plus a steady stream of updates in between.

### Full

Builders with more than 1% market share get no request limit and a byte budget of 120 MiB per slot per region. The largest builders on the relay stay well within it. If you are competitive and still run into it, talk to us.

### Moving between tiers

We review market share once a month. A builder that crosses a threshold moves up. A builder that stays below its tier's threshold for a whole month moves down a tier, unless it pays for standard access.

### Authenticating

Send your API token in the `X-Api-Token` header on every submission. For TCP submissions, use the separate TCP key in the registration frame (see [tcp-submissions.md](tcp-submissions.md)).

### When you hit a limit

You get a `429 Too Many Requests`. When the byte budget is the limit, the response carries an `X-Rate-Limit-Reset` header with the start of the next slot in unix milliseconds. Please wait until then rather than retrying straight away: retries count against the same limits and only add load.

### Getting the most out of your limits

The byte budget counts bytes, not submissions, so the smaller your submissions, the more you can send. A dehydrated submission is often a tenth of the size of a full block, i.e. roughly ten times as many submissions within the same budget. We recommend:

1. Getting an API token and authenticating your submissions.
2. Using SSZ encoding for all submissions.
3. Sending [dehydrated submissions](builder-getting-started.md#block-deltas), ideally v2 over [TCP](tcp-submissions.md).
4. Handling 429s gracefully and respecting `X-Rate-Limit-Reset`.
5. Testing against our `hoodi` relays rather than spending your mainnet limits.

### Beyond the tiers

[TYO auction](tyo-auction.md) access and [dedicated TCP access](tcp-submissions.md) are priced separately. Reach out to [smilingalex](https://t.me/smilingalex) or the [Ultra Sound team](https://t.me/ultrasoundrelay) if you need something the tiers don't cover.
