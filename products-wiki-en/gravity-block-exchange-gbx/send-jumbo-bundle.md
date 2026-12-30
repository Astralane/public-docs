---
description: >-
  Send bundles of up to 10 transactions to the Gravity Block Exchange builder(s)
  over JSON-RPC with sendJumboBundle.
icon: layer-group
---

# Send Jumbo Bundle

{% hint style="info" %}
`sendJumboBundle` is an exclusive feature enabled per API key. Please create a ticket on Discord or contact us via Telegram to request access.
{% endhint %}

`sendJumboBundle` sends bundles of up to **10 transactions** to the GBX builder(s) through our [low-latency gateways](../low-latency/endpoints-and-configs/), authenticated with your API key.

### Endpoint

Use the `/gbx` path of any regional gateway (not the global edge endpoint):

```
https://fr.gateway.astralane.io/gbx?api-key=YOUR_API_KEY
```

### Rules

* Up to **10 transactions**, executed sequentially and atomically: if any transaction fails, the whole bundle is dropped.
* Transactions must be base64 encoded.
* Tip by including a SOL transfer of at least **1,000 lamports** to one of the [GBX builder tip accounts](#gbx-builder-tip-accounts), in any transaction of the bundle. Transfers to Astralane's tip wallets do not count towards this tip.
* Bundles of **6–10 transactions** must tip at least **0.1 SOL** (100,000,000 lamports) in total to the Bifrost tip accounts. The tip can be split across transactions and accounts.
  * Only plain SOL transfers count.
  * The Bifrost tip account must be in the transaction's static account keys, not loaded from an address lookup table.
  * Transfers to Titan Builder tip accounts do not count towards the 0.1 SOL.
* An optional second param, `{"targetSlot": <slot>}`, makes the bundle execute only in that slot. Use an upcoming GBX leader slot (see [Finding GBX leaders](submit-bundles.md#finding-gbx-leaders)): if that slot's leader is not a GBX leader, the bundle is not sent. Dropping indices and target accounts are only available when [submitting bundles over gRPC](submit-bundles.md).

### GBX builder tip accounts

**Titan Builder**

```
xk95T6h7nFSRZepEf6JGdv9BCvZLER6dDGXg2KmJ1t1
AEg8jYwFpEYXaVd3jMpxPu8V1HXvSvmZr9ms8wm4ub1a
HiLntniupDE3Y18j8BtoMtE6MxQdXRfJw3xYCKfBt3t5
8bXKHaeUzcYGr8ag8WJVdg2Etiy8vw3TCcb5f3dQ4xaq
HtmPJ2k1SzFzLE6Zdu7RXqGxgDPKx2C5Hkdu189B7TXe
5yjjgHRL8q4uuWXsg3CAvBJdLQ3NUDwJK17EjHHeCorX
DDceWhu2X1x38FWGzjPXnNGnKqJwPYHqTX4Xr2gd6xbW
2bERRYFDaZfMNN4TwiFLgm5wntZ457YnmpRBrpSUw9Aj
```

**Bifrost**

```
BifrU9xXTEebSVftkHTSLyLztJR4yJyHF3kaZ8aEAytZ
BiFr9udkWn26s4RLjMZ2iwugibPzRV6ZrXYsHFfHxByJ
BifrnpS6g6NUHWcwvTtLMV1D2rKPy28c3JuKdTf2ttEa
BifrDg5pq1Jfh3MiGA2YxmvmkpCL1PR4CMCgdaAERaqo
BifRXtNG6F5QN1sYDgKTgChd2dPc8okKVbUyp1pyi6cy
BifrXhZTj6iwBRVxtcanqf83zZiTDr9QCBoZ2nP6jC2T
BiFrewNddv4Ai4kDcDYUWfpZ5qxAfHUZvCDRLL3LsoTo
BifrDVX2ZZS3E5uFoqgc22zsdwY6LwrSjverK7xmqetw
```

### Example Request

```shellscript
curl --location 'https://fr.gateway.astralane.io/gbx?api-key=YOUR_API_KEY' \
--header 'Content-Type: application/json' \
--data '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "sendJumboBundle",
  "params": [
    ["base64_encoded_txn1", "base64_encoded_txn2", "base64_encoded_txn3"]
  ]
}'
```

With a target slot:

```shellscript
curl --location 'https://fr.gateway.astralane.io/gbx?api-key=YOUR_API_KEY' \
--header 'Content-Type: application/json' \
--data '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "sendJumboBundle",
  "params": [
    ["base64_encoded_txn1", "base64_encoded_txn2", "base64_encoded_txn3"],
    {"targetSlot": 123456789}
  ]
}'
```

### Response

The signatures of the bundle's transactions, in order.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    "5KtPn1LGuxhFiwjxErkxTb7XxtLVjFW9QjMpv3Y7gW1x...",
    "3Bxs4Th5BzV9nQuWaVjtPYAFNG4Sv7TxR8yA2Z5m3T7q...",
    "2TbHSaWwH6BKDD5A6zbTWxWbZMBZFAnw1bT8G65eQdBJ..."
  ]
}
```

### Common Errors

Returned as `Invalid Request: <reason>`:

| Condition | Reason |
| --------- | ------ |
| More than 10 transactions | `bundle must contain at most 10 transactions` |
| No tip of at least 1,000 lamports to a GBX builder tip account | `min tip not paid for any asset` |
| Bundle already submitted | `duplicate bundle` |
| `targetSlot` already passed | `targetSlot [N] is before the current slot [M]` |

An unknown field in the second param (anything other than `targetSlot`) is returned as an `Invalid params` error naming the field.
