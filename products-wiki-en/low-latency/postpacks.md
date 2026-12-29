---
description: The fastest transaction feed on Solana.
icon: box-dollar
---

# Postpacks

### What are postpacks?

A post-pack is the leader's notification that a transaction has passed the point of no return in its execution path. The transaction hasn't been executed yet, but its account locks are already held, so no conflicting transaction can be ordered ahead of it. Under normal conditions, it can no longer be front-run. Post-packs are currently the fastest way to learn if a transaction is being included in a Solana block.

<table><thead><tr><th width="116.27734375"></th><th>Postpacks/Preconfs</th><th>Shreds</th><th width="155.5390625">Geyser (Yellowstone gRPC)</th></tr></thead><tbody><tr><td>Emitted at</td><td>Banking stage · Scheduled, account locks held · Pre-entry, pre-shred</td><td>Broadcast stage · Recorded into entries · Shredded</td><td>Replay stage · Shreds received, tx replayed by RPC node</td></tr><tr><td>Contents</td><td>Raw tx + slot · Leader, execution order, failure flag</td><td>Block entries · Raw txs in block order</td><td>Tx + metadata · Logs, balances, status</td></tr><tr><td>Execution Result</td><td>Absent</td><td>Absent</td><td>Present</td></tr><tr><td>Tx index in the block</td><td>Execution order in the slot (<code>execution_index</code>)</td><td>Present</td><td>Present</td></tr><tr><td>Landing probability</td><td>Relatively high · Front-run proof</td><td>High</td><td>High</td></tr><tr><td>Latency</td><td>Lowest. <br>~10–50 ms ahead of Geyser</td><td>Low<br>~6–12 ms ahead of Geyser (P50)</td><td>Highest<br>Baseline</td></tr></tbody></table>

### Connection Endpoints

<table><thead><tr><th width="189.0625">Region</th><th>Endpoint</th></tr></thead><tbody><tr><td>Frankfurt</td><td><a href="http://fr.relay.astralane.io:30001/">http://fr.relay.astralane.io:30001</a></td></tr><tr><td>Amsterdam</td><td><a href="http://ams.relay.astralane.io:30001/">http://ams.relay.astralane.io:30001</a></td></tr><tr><td>New York</td><td><a href="http://ny.relay.astralane.io:30001/">http://ny.relay.astralane.io:30001</a></td></tr><tr><td>Singapore</td><td><a href="http://sg.relay.astralane.io:30001/">http://sg.relay.astralane.io:30001</a></td></tr><tr><td>Tokyo</td><td><a href="http://jp.relay.astralane.io:30001/">http://jp.relay.astralane.io:30001</a></td></tr></tbody></table>

Auth: use `x-token` header with your API key to connect.

Protocol: based on the Harmonic preconfs proto, with Astralane's filters and fields added. Older clients keep working: [https://github.com/Astralane/postpack-conf-client/blob/main/protos/preconf.proto](https://github.com/Astralane/postpack-conf-client/blob/main/protos/preconf.proto)

Use our example client lib to get started: [https://github.com/Astralane/postpack-conf-client](https://github.com/Astralane/postpack-conf-client)

{% hint style="info" %}
Turn on postpacks on the [Postpacks page](https://portal.astralane.io/postpack) of the portal, with Enable Postpacks. No ticket is needed.

Postpacks cover slots led by validators connected to our Postpack relays. [Gravity Block Exchange (GBX)](https://gravityblocks.xyz/) is one of the sources: for GBX leaders, post-packs come straight from the GBX leader's relay. See which validators are connected, with their region and stake, on the [Postpacks page](https://portal.astralane.io/postpack) of the portal.
{% endhint %}



### Stream Filters

Filters decide which transactions reach you. You set them when you subscribe, and a transaction is sent only if it matches every filter you set.

<table><thead><tr><th width="150.16015625">Filter</th><th>What reaches you</th></tr></thead><tbody><tr><td><code>accounts</code>, <code>programs</code></td><td>Transactions that write any of the accounts, or reference any of the programs</td></tr><tr><td><code>accounts_required</code></td><td>Transactions that reference all of the accounts, in any position</td></tr><tr><td><code>excluded_accounts</code></td><td>Drops transactions that reference any of the accounts</td></tr><tr><td><code>signers</code></td><td>Transactions signed by any of the keys</td></tr><tr><td><code>excluded_signers</code></td><td>Drops transactions signed by any of the keys</td></tr><tr><td><code>leaders</code></td><td>Transactions from any of these validator identities</td></tr><tr><td><code>leader_regions</code></td><td>Transactions from validators in any of these regions</td></tr><tr><td><code>predicate</code></td><td>Transactions that match a JSON rule on instruction data, accounts by position, fees and more</td></tr><tr><td><code>include_votes</code></td><td>Also sends simple votes, which are left out by default</td></tr><tr><td><code>include_failed</code></td><td>Also sends transactions the leader reported as failed, which are left out by default</td></tr></tbody></table>

**How they combine.** Keys inside one list are OR, and the filter kinds are AND. `include_votes` and `include_failed` only add candidates, so every other filter still applies to them. Transactions with an unknown outcome are always sent.

**No filters means everything is sent and charged.** With no filters you receive every postpack the relay sees, and each one costs credits. Failed transactions cost credits like any other once you turn them on.

**Regions.** `frankfurt`, `amsterdam`, `london`, `dublin`, `new_york`, `salt_lake_city`, `singapore` and `tokyo`. A validator without a known region matches none. A relay only filters the transactions it receives itself, so connect to the relay nearest the region you filter on.

**Lookup tables.** An account behind an address lookup table the relay has not loaded never matches a filter and never excludes a transaction. Signers are not affected.

##### Predicates

The predicate is JSON for [transaction-predicate-matcher](https://github.com/Astralane/transaction-predicate-matcher) ([schema](https://github.com/Astralane/transaction-predicate-matcher/blob/master/docs/schema_v1.md)). It checks instruction data, accounts at a position, fees and more, on top-level instructions only, and `decoded_name` is not supported. This subscription sends pump.fun sells of 1M to 10M tokens from validators in Frankfurt:

```rust
let interests = Interests::new()
    .leader_regions(["frankfurt"])
    .predicate(r#"{"any_instruction":{"and":[
        {"program_id_is":"6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P"},
        {"or":[
            {"discriminator":{"offset":0,"bytes":"33e685a4017f83ad"}},
            {"discriminator":{"offset":0,"bytes":"5df6823ce7e940b2"}},
            {"discriminator":{"offset":0,"bytes":"1c92de7726c469d5"}}
        ]},
        {"data_slice":{"offset":8,"kind":"u64_le","op":"ge","value":1000000000000}},
        {"data_slice":{"offset":8,"kind":"u64_le","op":"le","value":10000000000000}}
    ]}}"#);
```

The three codes are pump.fun's `sell`, `sell_v2` and `sell_v3`, and all three are in use. A rule with only the first one catches well under half of all sells. The amount follows the code, in millionths of a token. Programs add new versions of their instructions, so check which codes are in use before you rely on a rule.

##### Filter examples

The examples use these constants:

```rust
const PUMP_FUN: Pubkey = pubkey!("6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P");
const MINT: Pubkey = pubkey!("<token mint>");
const BONDING_CURVE: Pubkey = pubkey!("<bonding curve of the token>");
const VALIDATOR: Pubkey = pubkey!("<validator identity>");
```

**New pump.fun tokens.** `create` and `create_v2`:

```rust
let interests = Interests::new().predicate(r#"{"any_instruction":{"and":[
    {"program_id_is":"6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P"},
    {"or":[
        {"discriminator":{"offset":0,"bytes":"181ec828051c0777"}},
        {"discriminator":{"offset":0,"bytes":"d6904cec5f8b31b4"}}
    ]}
]}}"#);
```

**A program and a high priority fee.** A predicate combines with the other filters. Pump.fun transactions that pay at least 0.001 SOL in priority fees:

```rust
let interests = Interests::new()
    .programs([PUMP_FUN])
    .predicate(r#"{"priority_fee_lamports":{"op":"ge","n":1000000}}"#);
```

**One token, including routed trades.** When a trade goes through a router, the pump.fun instruction runs inside the router's program and a predicate can't see it. Match on the accounts instead. This sends buys as well as sells, of any size:

```rust
let interests = Interests::new().accounts_required([PUMP_FUN, MINT]);
```

**Chosen validators.** A transaction from any of the validators or regions matches:

```rust
let interests = Interests::new()
    .programs([PUMP_FUN])
    .leaders([VALIDATOR])
    .leader_regions(["frankfurt", "amsterdam"]);
```

**Order and outcome of the trades on one pool.** `accounts` sends every transaction that can write the bonding curve, and `include_failed` adds the ones the leader reported as failed, which are charged like any other:

```rust
let interests = Interests::new()
    .accounts([BONDING_CURVE])
    .include_failed(true);
```

Within a slot, a lower `execution_index` runs first, so sort by it, because transactions can arrive out of order. `expected_to_fail` gives the outcome where the leader reports one.

More example rules, such as Raydium swaps and durable-nonce transactions, are in the [matcher's README](https://github.com/Astralane/transaction-predicate-matcher#example-rules).

##### What each postpack carries

An empty value means the relay doesn't know.

* `leader`: the identity key of the validator that produced it.
* `execution_index`: the leader's execution order within the slot. It is not the position in the block, but transactions that write the same account keep their block order. Expect gaps, because filtered and failed transactions also have an index.
* `expected_to_fail`: whether the leader reported the transaction as failed. This is best effort. Most postpacks are sent before the transaction runs, so the outcome usually isn't known yet. Don't read an empty value as success.

`execution_index` and `expected_to_fail` are only filled for slots led by [Gravity Block Exchange](https://gravityblocks.xyz/) validators. Validators that don't report an outcome don't report an index either. How much of each relay's stream this covers today:

<table><thead><tr><th width="191.03125">Relay</th><th>Covered</th></tr></thead><tbody><tr><td>Frankfurt</td><td>99%</td></tr><tr><td>Amsterdam</td><td>51%</td></tr><tr><td>Tokyo</td><td>36%</td></tr><tr><td>New York, Singapore</td><td>0%</td></tr></tbody></table>

##### Limits:

Per token, on each relay:

1. 50,000 public keys across all lists, 64 regions, and 4 MiB for the whole request.
2. A predicate of up to 64 KiB with a cost of up to 256. Most checks cost 1, account checks cost 4 and `data_contains` costs 16.
3. 5 open connections, and 120 new connections a minute.

A filter the relay refuses ends the stream with `InvalidInterest`, which says why.

The [example client](https://github.com/Astralane/postpack-conf-client) takes every filter from `.env`. The variable names are in its README.



### Pricing

Postpacks run on credits. Each postpack delivered costs <mark style="color:red;">10</mark> credits, and you're only charged for postpacks that pass your filters and reach you, so filtering out what you don't need lowers your bill too.

Credits are priced in dollars: 1M credits cost $5, which buys 100,000 postpacks. You pay in SOL at the spot market price.

**How are prices converted:**

| 1M  | $100 | 0.05 SOL  |
| --- | ---- | --------- |
| 1M  | $120 | 0.042 SOL |
| 10M | $90  | 0.556 SOL |

Credits have no 24-hour window like shred tiers. Your balance, and the credits you've used in the last 24 hours, are on the [Postpacks page](https://portal.astralane.io/postpack) of the portal.

**There are two ways to get Postpack credits:**

1. **Tip in your trades** (the main way): When a postpack is the reason you trade, add a tip to one of the postpack tip wallets inside that transaction. Land it through any provider, then send a copy of the signed transaction, with the slot that triggered it, to PostpackPay. The tip is added to your credits once it's registered. This functionality has been provided for users who want to combine txn prioritization capabilities and postpack payments into a **single unified payment.**
2. Top up in the portal. On the [Postpacks page](https://portal.astralane.io/postpack), choose Buy More Credits:
   1. pay in SOL from a connected wallet, between 0.1 and 3 SOL per top-up, in steps of 0.1;
   2. need more? Top up again;
   3. credits go on the API key you top up once the payment lands, usually within a minute.

#### **Request format:**

`POST` to your endpoint URL, JSON body (array):

```http
...
POST /postpack-pay?api-key=<your-api-key> HTTP/1.1
Host: edge.astralane.io
Content-Type: application/json

[{ "transaction": "<base64 bincode-encoded signed tx>", "slot": 123456789 }]
...
```

**Response format:**

```json
{ "accepted": ["<your transaction signature>"] }
```

You can land your transactions anywhere — Iris or any other provider. That part is entirely up to you.\


#### How to set up tipping&#x20;

The best use of such model is integrating tips into your searcher code:

```
// main searcher logic
...
if astralane_postpack_was_a_source_signal() {
    land_transaction()              // any provider
    send_tx_copy_to_postpackpay()     // registers the tip
}
```

#### Postpack pay tip wallet addresses:

* astgCFnATW3DGN7Pnfj51w3BdVy2TGeMoK5eV7bt4x1
* astk6J92kctKFznK4SD3jaKCSTKftSPUV4W2r529HUx
* ast5CxenCFBBv99pf8hhJSTG7V3oeCTLqpRrcLYj9Bs
* asteY6wTGTTQ8amUUa7xRxf4Nc3kGV9ritjX6yJLFi3

#### PostpackPay endpoints:

Send your [POST request](postpacks.md#how-your-tips-get-counted) to the endpoint closest to your infra:

<table><thead><tr><th width="170.22613525390625">Region</th><th>HTTP Endpoint</th></tr></thead><tbody><tr><td>Global Edge Endpoint</td><td><a href="https://edge.astralane.io/postpack-pay?api-key=xxxx">https://edge.astralane.io/postpack-pay?api-key=xxxx</a></td></tr><tr><td>Frankfurt (Recommended)</td><td><a href="http://fr.gateway.astralane.io/postpack-pay?api-key=xxxx">http://fr.gateway.astralane.io/postpack-pay?api-key=xxxx</a></td></tr><tr><td>Frankfurt</td><td><a href="http://fr2.gateway.astralane.io/postpack-pay?api-key=xxxx">http://fr2.gateway.astralane.io/postpack-pay?api-key=xxxx</a></td></tr><tr><td>Los Angeles</td><td><a href="http://la.gateway.astralane.io/postpack-pay?api-key=xxxx">http://la.gateway.astralane.io/postpack-pay?api-key=xxxx</a></td></tr><tr><td>Tokyo</td><td><a href="http://jp.gateway.astralane.io/postpack-pay?api-key=xxxx">http://jp.gateway.astralane.io/postpack-pay?api-key=xxxx</a></td></tr><tr><td>New York</td><td><a href="http://ny.gateway.astralane.io/postpack-pay?api-key=xxxx">http://ny.gateway.astralane.io/postpack-pay?api-key=xxxx</a></td></tr><tr><td>Amsterdam (Recommended)</td><td><a href="http://ams.gateway.astralane.io/postpack-pay?api-key=xxxx">http://ams.gateway.astralane.io/postpack-pay?api-key=xxx</a></td></tr><tr><td>Amsterdam 2</td><td><a href="http://ams2.gateway.astralane.io/postpack-pay?api-key=xxxx">http://ams2.gateway.astralane.io/postpack-pay?api-key=xxxx</a></td></tr><tr><td>Limburg</td><td><a href="http://lim.gateway.astralane.io/postpack-pay?api-key=xxxx">http://lim.gateway.astralane.io/postpack-pay?api-key=xxxx</a></td></tr><tr><td>Singapore</td><td><a href="http://sg.gateway.astralane.io/postpack-pay?api-key=xxxx">http://sg.gateway.astralane.io/postpack-pay?api-key=xxxx</a></td></tr><tr><td>Lithuania</td><td><a href="http://lit.gateway.astralane.io/postpack-pay?api-key=xxxx">http://lit.gateway.astralane.io/postpack-pay?api-key=xxxx</a></td></tr><tr><td>London</td><td><a href="http://lon.gateway.astralane.io/postpack-pay?api-key=xxxx">http://lon.gateway.astralane.io/postpack-pay?api-key=xxxx</a></td></tr></tbody></table>
