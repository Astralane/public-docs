---
description: >-
  Everything you need to connect your trading infrastructure to Astralane's
  Robinhood Chain gateway.
icon: wrench
---

# Endpoints and Configs

### Endpoints

<table><thead><tr><th width="154.17578125">Region</th><th width="134.88671875">Protocol</th><th>Endpoint</th></tr></thead><tbody><tr><td>US-East (us-east-2 / az2)</td><td>HTTP/1.1 JSON-RPC</td><td><code>https://az2.robinhood.astralane.io</code></td></tr><tr><td>US-East (us-east-2 / az2)</td><td>HTTP/1.1 Plain Text</td><td><code>https://az2.robinhood.astralane.io/v1/sendRawTransaction</code></td></tr><tr><td>US-East (us-east-2 / az2)</td><td>HTTP/2 gRPC (TLS 1.3)</td><td><code>grpc.az2.robinhood.astralane.io:443</code></td></tr></tbody></table>

{% hint style="info" %}
1. Colocate your servers in AWS `us-east-2` (`az2`) for the lowest wire latency to our gateway.
2. Keep persistent connections (`Connection: keep-alive`) with `TCP_NODELAY` enabled so you never pay a TCP or TLS handshake when firing a trade.
3. This is a dedicated transaction-landing endpoint, not a general-purpose read RPC. Use a separate read RPC for state queries, gas estimation, and receipt polling.
{% endhint %}

### API Keys and Rate Limits

Access to Robinhood Chain API keys and TPS rate limits is available through Discord only. To get an API key, upgrade your TPS allowance, or enable priority routing tiers, open a ticket in [our Discord](https://discord.gg/2UfWGtUDtN).

### Authentication

Every request must carry your API key (up to 512 bytes).

{% tabs %}
{% tab title="HTTP Endpoints" %}
##### HTTP Endpoints (JSON-RPC and Plain Text)

You can pass your key in any of three ways. The gateway checks them in this order and uses the first one present:

1.  **`x-api-key` header (Recommended):**

    <pre><code><strong>x-api-key: YOUR_API_KEY
    </strong></code></pre>
2.  **`Authorization: Bearer` header:**

    ```
    Authorization: Bearer YOUR_API_KEY
    ```
3.  **`auth` query parameter:**

    ```
    https://az2.robinhood.astralane.io/?auth=YOUR_API_KEY
    ```

{% hint style="info" %}
Avoid putting your API key in the `?auth=` URL query string unless your client library cannot set custom HTTP headers. Query strings can show up in local proxy and client access logs.
{% endhint %}
{% endtab %}

{% tab title="gRPC Endpoint" %}
##### gRPC Endpoint (grpc.az2.robinhood.astralane.io:443)

Pass your API key in gRPC request metadata using either key:

* `x-api-key: YOUR_API_KEY`
* `authorization: Bearer YOUR_API_KEY`
{% endtab %}
{% endtabs %}

### Available Calls

{% tabs %}
{% tab title="HTTP JSON-RPC" %}
##### HTTP JSON-RPC (https://az2.robinhood.astralane.io)

* `eth_sendRawTransaction`: Submit a single `0x`-prefixed signed transaction.
* `eth_sendBatch`: Submit 1 to 10 signed transactions in order, paced 5 ms apart.
* `eth_chainId`: Returns `"0x1237"` (`4663`). Use this to keep your connection pool warm.
{% endtab %}

{% tab title="HTTP Plain Text" %}
##### HTTP Plain Text (`https://az2.robinhood.astralane.io/v1/sendRawTransaction`)

`POST /v1/sendRawTransaction`: Submit one `0x`-prefixed signed transaction as raw text with no JSON wrapper.
{% endtab %}

{% tab title="gRPC" %}
#### gRPC (`grpc.az2.robinhood.astralane.io:443`)

Service: `evm.router.submission.v1.SubmissionService`

* `SendRawTransaction`: gRPC equivalent of `eth_sendRawTransaction`.
* `SendBatch`: gRPC equivalent of `eth_sendBatch`.
{% endtab %}
{% endtabs %}

### Tip wallets

Astralane Txn sending clients on Robinhood can opt to pay for the service in two modes

{% tabs %}
{% tab title="Tip wallets" %}
You can include a transfer to one of the below wallets in native ETH or one of the supported Tip tokens:

```
0x3F769d6C354F8f8252a07EbEB3f72E78001fe983
0x58dA62379ee62596261A4886142f06bA01058f58
0x4Bee9B75b0CdDD968af65c6Bd221AeEF9459615a
0xC5847eb3A7770E4B72d56562fEf6fC74dE6eBA62
```

##### **Other Supported Tip Tokens**

If your API key policy uses direct tipping or you want to route through reserved priority lanes by tipping in-transaction, the following 6-decimal stablecoin contracts on Robinhood Chain are supported alongside native ETH transfers:

1. USDC: 0x80e0e24718dbFcad49ECAA6F1e6C89A190586cA8 (6 decimals)
2. USDT: 0xE246BC49b0598d7Cd9f0eAD48B885034f1254380 (6 decimals)
3. USDG 0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168 (6 decimals)

See [Tip in ETH or Tokens](https://github.com/Astralane/evm-tx-router/blob/fix/main-eira-fastpath/docs/submit-transactions/tip-in-eth-or-tokens.md) for encoding rules.
{% endtab %}

{% tab title="Fixed Payment on Portal" %}
Coming Soon - reach out on discord for fixed pricing plans for now [Discord](https://discord.gg/2UfWGtUDtN)
{% endtab %}
{% endtabs %}
