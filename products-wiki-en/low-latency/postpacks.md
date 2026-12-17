---
description: The fastest transaction feed on Solana.
icon: box-dollar
---

# Postpacks

### What are postpacks?

A post-pack is the leader's notification that a transaction has passed the point of no return in its execution path. The transaction hasn't been executed yet, but its account locks are already held, so no conflicting transaction can be ordered ahead of it. Under normal conditions, it can no longer be front-run. Post-packs are currently the fastest way to learn if a transaction is being included in a Solana block.

<table><thead><tr><th width="162.29296875"></th><th>Postpacks/Preconfs</th><th>Shreds</th><th width="199.65234375">Geyser (Yellowstone gRPC)</th></tr></thead><tbody><tr><td><strong>Emitted at</strong></td><td>Banking stage · Scheduled, account locks held · Pre-entry, pre-shred</td><td>Broadcast stage · Recorded into entries · Shredded</td><td>Replay stage · Shreds received, tx replayed by RPC node</td></tr><tr><td>Contents</td><td>Raw tx + slot</td><td>Block entries · Raw txs in block order</td><td>Tx + metadata · Logs, balances, status</td></tr><tr><td>Execution Result</td><td>Absent</td><td>Absent</td><td>Present</td></tr><tr><td>Tx index in the block</td><td>Absent</td><td>Present</td><td>Present</td></tr><tr><td>Landing probability</td><td>Relatively high · Front-run proof</td><td>High</td><td>High</td></tr><tr><td>Latency</td><td>Lowest · ~10–50 ms ahead of Geyser</td><td>Low · ~6–12 ms ahead of Geyser (P50)</td><td>Highest · Baseline</td></tr></tbody></table>



### Connection

Endpoint addresses

<table><thead><tr><th width="189.0625">Region</th><th>Endpoint</th></tr></thead><tbody><tr><td>Frankfurt</td><td><a href="http://fr.relay.astralane.io:30001/">http://fr.relay.astralane.io:30001</a></td></tr><tr><td>Amsterdam</td><td><a href="http://ams.relay.astralane.io:30001/">http://ams.relay.astralane.io:30001</a></td></tr><tr><td>New York</td><td><a href="http://ny.relay.astralane.io:30001/">http://ny.relay.astralane.io:30001</a></td></tr><tr><td>Singapore</td><td><a href="http://sg.relay.astralane.io:30001/">http://sg.relay.astralane.io:30001</a></td></tr><tr><td>Tokyo</td><td><a href="http://jp.relay.astralane.io:30001/">http://jp.relay.astralane.io:30001</a></td></tr></tbody></table>

Auth: use `x-token` header with your API key to connect.

Protocol: same as original harmonic preconfs proto: [https://github.com/Astralane/postpack-conf-client/blob/main/protos/preconf.proto](https://github.com/Astralane/postpack-conf-client/blob/main/protos/preconf.proto)

Use our example client lib to get started: [https://github.com/Astralane/postpack-conf-client](https://github.com/Astralane/postpack-conf-client)

{% hint style="info" %}
Turn on postpacks on the [Postpacks page](https://portal.astralane.io/postpack) of the portal, with Enable Postpacks. No ticket is needed.

Postpacks cover slots led by validators connected to our Postpack relays. [Gravity Block Exchange (GBX)](https://gravityblocks.xyz/) is one of the sources: for GBX leaders, post-packs come straight from the leader's GBX connector. See which validators are connected, with their region and stake, on the [Postpacks page](https://portal.astralane.io/postpack) of the portal.
{% endhint %}



### Stream Filters&#x20;

Filters decide which transactions reach you. You set them when you subscribe.

<table data-header-hidden><thead><tr><th width="205.41015625">Filter</th><th>What reaches you</th></tr></thead><tbody><tr><td>accounts</td><td>Transactions that touch any of these accounts</td></tr><tr><td>programs</td><td>Transactions that call any of these programs</td></tr><tr><td>signers</td><td>Transactions signed by any of these keys</td></tr><tr><td>excluded_signers</td><td>Drops transactions signed by any of these keys</td></tr><tr><td>excluded_accounts</td><td>Drops transactions that reference any of these accounts</td></tr></tbody></table>

**How they can be used together.** Keys inside one list are OR, and the filter kinds are AND. A transaction reaches you only if all of these hold:

* it touches one of your accounts or programs, if you named any;
* it's signed by one of your signers, if you named any;
* it's signed by none of your excluded\_signers;
* it references none of your excluded\_accounts.

**No accounts or programs means everything.** If you name none, you receive every postpack the relay sees.

**Slot leader specific.** Each postpack carries leader, the identity key of the validator that produced it, when the relay knows it. Check for an empty value.

In the [example client](https://github.com/Astralane/postpack-conf-client), set these in .env as PRECONF\_ACCOUNTS, PRECONF\_PROGRAMS, PRECONF\_SIGNERS, PRECONF\_EXCLUDED\_SIGNERS and PRECONF\_EXCLUDED\_ACCOUNTS, as comma-separated public keys.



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
