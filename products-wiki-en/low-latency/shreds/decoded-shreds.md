---
description: Get rid of raw shreds decoding overhead
---

# Decoded Shreds

## Deshred Service

#### What is the Deshred Service?

Raw shreds arrive in a huge stream of raw encoded UDP packets - turning them into usable transactions requires reconstruction, decoding, filtration and ALT resolution on every client.

Our **Decoded Shreds Service** does this work for you. Instead of receiving raw UDP shreds and doing the boilerplate work yourself, you receive **already decoded and filtered transactions**, streamed to you at the shreds speed.

**Why it matters**

Building your own deshred pipeline means handling:

* FEC set reconstruction (erasure coding recovery);
* Merkle proof validation;
* Entry deserialization;
* Duplicate/out-of-order shred handling;
* Filtering out unrelated transactions (vote, unimportant programs);
* Resolving Address Lookup Table addresses.

Getting this wrong costs latency - sometimes more than you gain from receiving raw shreds early in the first place. The Deshred Service centralizes this work on infrastructure tuned for it, so clients get decoded transactions at the same speed (or faster) than a naive in-house implementation, without maintaining the reconstruction logic themselves.

***

#### Get Access

To get access, you need to establish GRPC connection to one of our endpoints:

<table><thead><tr><th width="203.71484375">Location</th><th>URL</th></tr></thead><tbody><tr><td>Fra (Teraswitch)</td><td>http://fr1.shreds.astralane.io:12000</td></tr><tr><td>Fra (Cherry Servers)</td><td>http://fr2.shreds.astralane.io:12000</td></tr><tr><td>NY (Teraswitch)</td><td>http://ny1.shreds.astralane.io:12000</td></tr><tr><td>Amsterdam (Teraswitch)</td><td>http://am1.shreds.astralane.io:12000</td></tr><tr><td>Tokyo (TeraSwitch)</td><td>http://jp1.shreds.astralane.io:12000</td></tr></tbody></table>

To authorise, provide `x-token` header with value of your shreds API key.

Proto file available here: [https://github.com/Astralane/shred-tools/blob/main/proto/geyser.proto#L9](https://github.com/Astralane/shred-tools/blob/main/proto/geyser.proto#L9)

Example client: [https://github.com/Astralane/shred-tools/tree/main/deshred-example](https://github.com/Astralane/shred-tools/tree/main/deshred-example)

#### Pricing

Decoded Shreds are available for all active [tier-2 shred users](./#pricing-and-tips-setup).&#x20;

***

#### FAQ

<details>

<summary>1. How is this different from raw Shreds?</summary>

Raw Shreds gives you UDP packets you reconstruct yourself. Deshred Service gives you already-decoded transactions, trading a small amount of latency for zero reconstruction overhead on your side.

</details>

<details>

<summary>2. Can I use Deshred Service and raw Shreds together?</summary>

Yes, as they have different use cases. For example, with raw Shreds you can feed your own RPC to get processed transactions faster.&#x20;

</details>

<details>

<summary>3. Which regions are supported?</summary>

Please refer to [section](decoded-shreds.md#get-access) for colo details

</details>

<details open>

<summary>4.Can i connect to several regions at once?</summary>

Yes. One API key can connect to every region at the same time, with up to 4 connections on each endpoint. Connecting to more than one region also keeps the feed running if one region has network trouble.

</details>

<details open>

<summary>5.Is there any discounts available on pricing?</summary>

Discounts are processed via tip rebates for clients who pay for Shreds via ShredPay endpoints on a monthly basis.

</details>

