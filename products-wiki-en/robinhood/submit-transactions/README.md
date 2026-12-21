---
icon: paper-plane
---

# Submit Transactions

Low-latency transaction submission infrastructure for Robinhood Chain (`chain_id = 4663`, `0x1237`). Built for HFTs, market makers, and searchers who need sub-millisecond propagation to the Robinhood sequencer.

Every transaction you send routes through warm, pre-ranked execution lanes colocated in `us-east-2` (`az2`). High-tier API keys and transactions carrying a direct tip get access to reserved fastest lanes that standard traffic cannot occupy.

{% hint style="info" %}
Robinhood Chain API keys and custom TPS rate limits are issued through Discord only. Open a ticket in [our Discord](https://discord.gg/2UfWGtUDtN) to get your API key.
{% endhint %}

How to submit single and batch transactions over JSON-RPC.

Astralane's JSON-RPC gateway at `https://az2.robinhood.astralane.io` is a drop-in replacement for standard Ethereum transaction submission. Swap your submission URL, add your `x-api-key` header, and send signed transactions the same way you already do.

***

### `eth_sendRawTransaction`

{% hint style="info" %}
For the lowest payload overhead on single transactions, you can also use [Send in Plain Text](https://github.com/Astralane/evm-tx-router/blob/fix/main-eira-fastpath/docs/submit-transactions/send-in-plain-text.md) (`POST /v1/sendRawTransaction`).
{% endhint %}

Submits one `0x`-prefixed signed transaction (Legacy, EIP-2930, or EIP-1559) through Astralane's latency-ranked sequencer lanes.

#### Parameters

<table><thead><tr><th width="120.3203125">Parameter</th><th width="83.7734375">Type</th><th width="86.19921875">Required</th><th>Description</th></tr></thead><tbody><tr><td><code>raw_hex</code> (<code>params[0]</code>)</td><td><code>string</code></td><td>Yes</td><td>A <code>0x</code>-prefixed hex-encoded signed transaction for <code>chain_id = 4663</code> (<code>0x1237</code>).</td></tr></tbody></table>

#### Example Request

```
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "eth_sendRawTransaction",
  "params": [
    "0x02f873821237..."
  ]
}
```

#### Example Success Response

Returns the 32-byte `0x`-prefixed transaction hash:

```
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a"
}
```

#### Example Error Response

```
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32005,
    "message": "API-key submission rate exceeded"
  }
}
```

#### Code Examples

{% tabs %}
{% tab title="Rust" %}
```rust
use reqwest::{
    Client,
    header::{CONTENT_TYPE, HeaderMap, HeaderValue},
};
use serde_json::{Value, json};
use std::time::Duration;

pub fn build_client(api_key: &str) -> anyhow::Result<Client> {
    let mut headers = HeaderMap::new();
    headers.insert(CONTENT_TYPE, HeaderValue::from_static("application/json"));
    headers.insert("x-api-key", HeaderValue::from_str(api_key)?);

    Ok(Client::builder()
        .default_headers(headers)
        .tcp_nodelay(true)
        .pool_idle_timeout(Duration::from_secs(85))
        .pool_max_idle_per_host(8)
        .build()?)
}

pub async fn send_raw_transaction(
    client: &Client,
    signed_tx_hex: &str,
) -> anyhow::Result<String> {
    let body = json!({
        "jsonrpc": "2.0",
        "id": 1,
        "method": "eth_sendRawTransaction",
        "params": [signed_tx_hex]
    });

    let resp: Value = client
        .post("https://az2.robinhood.astralane.io")
        .json(&body)
        .send()
        .await?
        .json()
        .await?;

    if let Some(err) = resp.get("error") {
        anyhow::bail!("RPC error: {err}");
    }

    resp["result"]
        .as_str()
        .map(str::to_owned)
        .ok_or_else(|| anyhow::anyhow!("missing result field in response: {resp}"))
}
```
{% endtab %}

{% tab title="typescript" %}
```typescript
interface JsonRpcResponse<T> {
  jsonrpc: "2.0";
  id: number;
  result?: T;
  error?: { code: number; message: string; data?: unknown };
}

export async function sendRawTransaction(
  apiKey: string,
  signedTxHex: string
): Promise<string> {
  const response = await fetch("https://az2.robinhood.astralane.io", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": apiKey,
    },
    body: JSON.stringify({
      jsonrpc: "2.0",
      id: 1,
      method: "eth_sendRawTransaction",
      params: [signedTxHex],
    }),
  });

  const data: JsonRpcResponse<string> = await response.json();
  if (data.error) {
    throw new Error(`eth_sendRawTransaction failed (${data.error.code}): ${data.error.message}`);
  }
  return data.result!;
}
```
{% endtab %}

{% tab title="Go" %}
```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)

type rpcRequest struct {
	JSONRPC string   `json:"jsonrpc"`
	ID      int      `json:"id"`
	Method  string   `json:"method"`
	Params  []string `json:"params"`
}

type rpcError struct {
	Code    int    `json:"code"`
	Message string `json:"message"`
}

type rpcResponse struct {
	JSONRPC string    `json:"jsonrpc"`
	ID      int       `json:"id"`
	Result  string    `json:"result"`
	Error   *rpcError `json:"error,omitempty"`
}

func sendRawTransaction(client *http.Client, apiKey string, signedTxHex string) (string, error) {
	payload, err := json.Marshal(rpcRequest{
		JSONRPC: "2.0",
		ID:      1,
		Method:  "eth_sendRawTransaction",
		Params:  []string{signedTxHex},
	})
	if err != nil {
		return "", err
	}

	req, err := http.NewRequest("POST", "https://az2.robinhood.astralane.io", bytes.NewReader(payload))
	if err != nil {
		return "", err
	}
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("x-api-key", apiKey)

	resp, err := client.Do(req)
	if err != nil {
		return "", err
	}
	defer resp.Body.Close()

	var out rpcResponse
	if err := json.NewDecoder(resp.Body).Decode(&out); err != nil {
		return "", err
	}
	if out.Error != nil {
		return "", fmt.Errorf("rpc error %d: %s", out.Error.Code, out.Error.Message)
	}
	return out.Result, nil
}

func main() {
	client := &http.Client{Timeout: 5 * time.Second}
	hash, err := sendRawTransaction(client, "YOUR_API_KEY", "0x02f873821237...")
	if err != nil {
		panic(err)
	}
	fmt.Println("Submitted transaction hash:", hash)
}
```
{% endtab %}
{% endtabs %}

***

### `eth_sendBatch`

Submits an ordered list of **1 to 10** signed transactions in a single call.

Use `eth_sendBatch` when you are firing a sequence of ascending-nonce transactions from the same wallet (for example, an approval followed by a swap, or a multi-step rebalance) and need them delivered to the sequencer in order.

#### How `eth_sendBatch` Works

1. **Ordered 5 ms pacing:** Once the up-front checks pass, the gateway sends the transactions in order with a **5 ms gap** between consecutive sends so they reach the sequencer in the exact order you listed them. A full 10-transaction batch returns in about 45 ms.
2. **Rate limit and halt-on-failure:** Each transaction consumes 1 unit of your API key's rate limit at send time. If a transaction fails during sending (for example, if your rate limit runs out mid-batch or signature recovery fails), the gateway stops immediately and does not send the remaining transactions in the batch. Earlier transactions that were already sent stay sent: **batches are ordered, not atomic**.

#### Parameters

<table><thead><tr><th width="136.25">Parameter</th><th width="103.03515625">Type</th><th width="83.875">Required</th><th>Description</th></tr></thead><tbody><tr><td><code>transactions</code> (<code>params[0]</code>)</td><td><code>string[]</code></td><td>Yes</td><td>Array of <strong>1 to 10</strong> <code>0x</code>-prefixed signed transactions.</td></tr></tbody></table>

#### Example Request

```
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "eth_sendBatch",
  "params": [
    [
      "0x02f873821237...tx0",
      "0x02f873821237...tx1",
      "0x02f873821237...tx2"
    ]
  ]
}
```

#### Example Response

Returns an array with one entry per transaction, in the same order:

```
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    { "hash": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a" },
    { "hash": "0xb43e81755470b84e5bdd7d92e66042410994576e8050b0ae75f725d91d3e8f05" },
    { "hash": "0x6f007650bf90d30a4468f2fe20d1bd48c8e261d4160f79af6588e21f2f1bfe00" }
  ]
}
```

**Mid-Batch Send Failure**

If transaction `0` and `1` succeed, and transaction `2` hits your API key rate limit, any transaction after `2` is not sent and returns `-32000` (`"not sent: an earlier transaction in the batch failed"`):

```
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    { "hash": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a" },
    { "hash": "0xb43e81755470b84e5bdd7d92e66042410994576e8050b0ae75f725d91d3e8f05" },
    { "error": { "code": -32005, "message": "API-key submission rate exceeded" } },
    { "error": { "code": -32000, "message": "not sent: an earlier transaction in the batch failed" } }
  ]
}
```

**Up-Front Batch Rejection**

If any transaction fails the pre-send validation check, no transaction is sent and the top-level JSON-RPC error lists every failing transaction index:

```
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32602,
    "message": "batch rejected: no transaction was sent",
    "data": [
      {
        "index": 1,
        "code": -32602,
        "message": "wrong or missing chain ID"
      }
    ]
  }
}
```

#### Code Examples

{% tabs %}
{% tab title="Rust" %}
```rust
use reqwest::Client;
use serde_json::{Value, json};

pub async fn send_batch(
    client: &Client,
    signed_txs: &[&str],
) -> anyhow::Result<Vec<Value>> {
    let body = json!({
        "jsonrpc": "2.0",
        "id": 1,
        "method": "eth_sendBatch",
        "params": [signed_txs]
    });

    let resp: Value = client
        .post("https://az2.robinhood.astralane.io")
        .json(&body)
        .send()
        .await?
        .json()
        .await?;

    if let Some(err) = resp.get("error") {
        anyhow::bail!("batch rejected: {err}");
    }

    resp["result"]
        .as_array()
        .cloned()
        .ok_or_else(|| anyhow::anyhow!("missing result array in response: {resp}"))
}
```


{% endtab %}

{% tab title="TypeScript" %}
```typescript
type BatchItemResult =
  | { hash: string; error?: never }
  | { hash?: never; error: { code: number; message: string } };

interface JsonRpcBatchResponse {
  jsonrpc: "2.0";
  id: number;
  result?: BatchItemResult[];
  error?: {
    code: number;
    message: string;
    data?: Array<{ index: number; code: number; message: string }>;
  };
}

export async function sendBatch(
  apiKey: string,
  signedTransactions: string[]
): Promise<BatchItemResult[]> {
  const response = await fetch("https://az2.robinhood.astralane.io", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": apiKey,
    },
    body: JSON.stringify({
      jsonrpc: "2.0",
      id: 1,
      method: "eth_sendBatch",
      params: [signedTransactions],
    }),
  });

  const data: JsonRpcBatchResponse = await response.json();
  if (data.error) {
    throw new Error(
      `eth_sendBatch rejected (${data.error.code}): ${data.error.message} ${
        data.error.data ? JSON.stringify(data.error.data) : ""
      }`
    );
  }
  return data.result!;
}
```
{% endtab %}
{% endtabs %}

### Error Reference

Every submission method uses the exact same error codes and messages:

<table data-search="false"><thead><tr><th width="84.4921875">Code</th><th width="163.8125">Message</th><th>Cause and How to Fix</th></tr></thead><tbody><tr><td><code>-32001</code></td><td><code>unauthorized</code></td><td>Missing, unknown, inactive, or expired API key. Verify your <code>x-api-key</code> header or contact us in Discord.</td></tr><tr><td><code>-32005</code></td><td><code>API-key submission rate exceeded</code></td><td>You exceeded your key's RPS or burst allowance. Open a Discord ticket to increase your rate limit.</td></tr><tr><td><code>-32006</code></td><td><code>required direct tip missing or below API-key minimum</code></td><td>Your API key policy requires an in-transaction tip transfer that is missing or below your configured minimum. See <a href="https://github.com/Astralane/evm-tx-router/blob/fix/main-eira-fastpath/docs/submit-transactions/tip-in-eth-or-tokens.md">Tip in ETH or Tokens</a>.</td></tr><tr><td><code>-32602</code></td><td><code>expected 0x-prefixed signed transaction</code></td><td>The transaction string does not start with <code>0x</code>.</td></tr><tr><td><code>-32602</code></td><td><code>transaction exceeds configured size limit</code></td><td>The hex string has an odd number of characters or decodes to more than <code>16,384</code> bytes.</td></tr><tr><td><code>-32602</code></td><td><code>invalid transaction hex</code></td><td>The string after <code>0x</code> contains non-hexadecimal characters.</td></tr><tr><td><code>-32602</code></td><td><code>supported transaction types: legacy, EIP-2930, EIP-1559</code></td><td>Unsupported EIP-2718 transaction type byte. Use Legacy, EIP-2930 (<code>0x01</code>), or EIP-1559 (<code>0x02</code>).</td></tr><tr><td><code>-32602</code></td><td><code>invalid signed transaction encoding</code></td><td>Malformed RLP / EIP-2718 transaction payload.</td></tr><tr><td><code>-32602</code></td><td><code>wrong or missing chain ID</code></td><td>The signed transaction's chain ID is missing or is not <code>4663</code> (<code>0x1237</code>).</td></tr><tr><td><code>-32602</code></td><td><code>invalid transaction signature</code></td><td>Signature <code>r</code> or <code>s</code> is out of bounds (<code>s</code> must be low-S <code>&#x3C;= secp256k1_n / 2</code>), or signer recovery failed.</td></tr><tr><td><code>-32602</code></td><td><code>a batch holds 1 to 10 transactions</code></td><td><code>eth_sendBatch</code> was called with an empty array or more than 10 transactions.</td></tr><tr><td><code>-32602</code></td><td><code>batch rejected: no transaction was sent</code></td><td>One or more transactions in <code>eth_sendBatch</code> failed pre-send validation; see <code>error.data</code> for the failing indices.</td></tr><tr><td><code>-32000</code></td><td><code>max priority fee per gas exceeds max fee per gas</code></td><td>EIP-1559 <code>maxPriorityFeePerGas</code> is greater than <code>maxFeePerGas</code>.</td></tr><tr><td><code>-32000</code></td><td><code>gas limit below minimum of 21000</code></td><td>Transaction gas limit is less than <code>21,000</code>.</td></tr><tr><td><code>-32000</code></td><td><code>transaction nonce would overflow</code></td><td>Transaction nonce is <code>u64::MAX</code>.</td></tr><tr><td><code>-32000</code></td><td><code>transaction fee cap below configured min_gas_price_wei</code></td><td><code>maxFeePerGas</code> (or <code>gasPrice</code>) is below <code>30,000,000</code> wei (<code>0.03</code> gwei).</td></tr><tr><td><code>-32000</code></td><td><code>not sent: an earlier transaction in the batch failed</code></td><td>Returned in <code>eth_sendBatch</code> for transactions that follow a mid-batch send failure.</td></tr><tr><td><code>-32000</code></td><td><code>dispatch queue full</code></td><td>Internal router queue is temporarily full under extreme burst load.</td></tr><tr><td><code>-32000</code></td><td><code>router shutting down</code></td><td>The gateway node is draining for maintenance.</td></tr></tbody></table>

{% hint style="info" %}
A returned transaction hash means your transaction passed all checks and was handed off to our sequencer forwarding lanes (or written directly to our fastest pre-ranked sequencer sockets). It does **not** mean the transaction has been included in a block on-chain.
{% endhint %}
