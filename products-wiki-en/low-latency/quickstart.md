---
icon: bullseye-arrow
---

# QuickStart

Every product starts with an account on [portal.astralane.io](https://portal.astralane.io). Pick what you want to do first:

| You want to                                         | Use                                                                             |
| --------------------------------------------------- | ------------------------------------------------------------------------------- |
| Land Solana transactions fast                       | [Iris (Solana)](submit-transactions/)                                           |
| See blocks as the leader produces them              | [Shreds](shreds/)                                                               |
| Get those transactions already decoded and filtered | [Decoded Shreds](shreds/decoded-shreds.md)                                      |
| Know a transaction is going in before it executes   | [Postpacks](postpacks.md)                                                       |
| Land transactions on Robinhood Chain                | [Iris (RH)](../robinhood/submit-transactions/)                                  |
| Land bundles on GBX leaders                         | [Gravity Block Exchange (GBX)](../gravity-block-exchange-gbx/submit-bundles.md) |

### Iris (Solana)

Copy your API key from the portal. A new key starts on the free tier: 5 TPS and a minimum tip of 0.001 SOL, paid as a SOL transfer to one of the tip wallets inside your transaction. Then send it to the endpoint nearest your servers:

```bash
curl "http://fr.gateway.astralane.io/iris?api-key=$ASTRALANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"sendTransaction",
       "params":["<base64 transaction>",{"encoding":"base64","skipPreflight":true}]}'
```

**Next:** Endpoints and Configs for every region, Send Txn Fee Tiers for the VIP tiers, and Submit Transactions for QUIC, WebSocket and bundles.

### Shreds

Shreds are paid for with tips registered through ShredPay in the last 24 hours: 0.2 SOL for tier-1 and 0.5 SOL for tier-2, or a top-up on the [Shreds page](https://portal.astralane.io/shreds). Connect your stream on the portal with your region and the `ip:port` where you'll receive the raw UDP packets.

**Next:** Shreds for the receiver example, tip wallets and ShredPay endpoints.

### Decoded Shreds

Included with tier-2 shreds. Connect over gRPC, for example to `http://fr1.shreds.astralane.io:12000`, with your shreds API key in the `x-token` header:

```bash
git clone https://github.com/Astralane/shred-tools && cd shred-tools/deshred-example
cargo run --release -- --url http://fr1.shreds.astralane.io:12000 \
  --x-token "$ASTRALANE_SHREDS_KEY" --account-include <ACCOUNT> --vote false
```

**Next:** Decoded Shreds for every endpoint and the proto.

### Postpacks

Turn on postpacks on the [Postpacks page](https://portal.astralane.io/postpack) of the portal and buy credits. Each postpack delivered costs 10 credits. Set your filters in the example client, then connect to the nearest relay, such as `http://fr.relay.astralane.io:30001`:

```bash
git clone https://github.com/Astralane/postpack-conf-client && cd postpack-conf-client
cp .env.example .env   # add your endpoint, PRECONF_TOKEN and filters
cargo run --example subscribe
```

{% hint style="warning" %}
With no filters you receive every postpack the relay sees, and each one is charged.
{% endhint %}

**Next:** Postpacks for every filter, the relays and PostpackPay.

### Iris (Robinhood Chain)

Keys are issued through a ticket in [our Discord](https://discord.gg/2UfWGtUDtN) or request admins to whitelist the same api key you have from [portal.astralane.io](https://portal.astralane.io)&#x20;

Send signed transactions to `https://az2.robinhood.astralane.io` with your key in the `x-api-key` header, ideally from servers in AWS `us-east-2`.

**Next:** the Robinhood Chain quickstart and Endpoints and Configs.

### Gravity Block Exchange (GBX)

Authenticate with any keypair through the Jito searcher auth flow, then send bundles over gRPC to the nearest region, such as `http://fra-gbx.astralane.io:5064`. Bundles of up to 5 transactions pay in priority fees, at least 5,000 lamports. Existing Jito client code works with the new endpoint and the [GBX protos](https://github.com/Astralane/gbx-protos).

**Next:** Submit Bundles, and Send Jumbo Bundle for bundles of 6 to 10.

### Need help?

Open a ticket in [Discord](https://discord.gg/2UfWGtUDtN) or message us on [Telegram](https://t.me/astralanecommunity).
