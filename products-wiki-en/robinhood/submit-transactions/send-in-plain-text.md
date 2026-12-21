---
icon: fire
---

# Send in plain text

Skip JSON serialization and send one signed transaction as a raw `0x`-prefixed hex body.

`POST /v1/sendRawTransaction` accepts your `0x`-prefixed signed transaction directly in the HTTP body: no JSON object, no quotes, and no JSON-RPC wrapper. It runs the exact same admission checks and routes through the same pre-ranked sequencer lanes as `eth_sendRawTransaction`.

{% hint style="info" %}
* Send a `POST` request to `https://az2.robinhood.astralane.io/v1/sendRawTransaction`
* Pass your API key in `x-api-key: YOUR_API_KEY` (or `Authorization: Bearer YOUR_API_KEY` / `?auth=YOUR_API_KEY`)
* Put the raw `0x`-prefixed signed transaction hex directly in the request body (leading and trailing ASCII whitespace is trimmed automatically)
{% endhint %}

### Example Request

```
curl -X POST https://az2.robinhood.astralane.io/v1/sendRawTransaction \
  -H "Content-Type: text/plain" \
  -H "x-api-key: YOUR_API_KEY" \
  --data-raw '0x02f873821237...'
```

{% tabs %}
{% tab title="Rust" %}
```rust
use reqwest::Client;
use serde_json::Value;

pub async fn send_plain_text(
    client: &Client,
    api_key: &str,
    signed_tx_hex: &str,
) -> anyhow::Result<String> {
    let resp = client
        .post("https://az2.robinhood.astralane.io/v1/sendRawTransaction")
        .header("Content-Type", "text/plain")
        .header("x-api-key", api_key)
        .body(signed_tx_hex.to_owned())
        .send()
        .await?;

    let status = resp.status();
    let payload: Value = resp.json().await?;

    if !status.is_success() || payload.get("error").is_some() {
        anyhow::bail!("plain-text send failed ({status}): {payload}");
    }

    payload["result"]
        .as_str()
        .map(str::to_owned)
        .ok_or_else(|| anyhow::anyhow!("missing result in response: {payload}"))
}
```
{% endtab %}

{% tab title="Typescript" %}
```typescript
export async function sendPlainText(
  apiKey: string,
  signedTxHex: string
): Promise<string> {
  const response = await fetch(
    "https://az2.robinhood.astralane.io/v1/sendRawTransaction",
    {
      method: "POST",
      headers: {
        "Content-Type": "text/plain",
        "x-api-key": apiKey,
      },
      body: signedTxHex,
    }
  );

  const data = await response.json();
  if (!response.ok || data.error) {
    throw new Error(
      `sendRawTransaction failed (${response.status}): ${
        data.error ? `${data.error.code} ${data.error.message}` : response.statusText
      }`
    );
  }
  return data.result;
}
```


{% endtab %}

{% tab title="Go" %}
```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"strings"
)

func sendPlainText(client *http.Client, apiKey string, signedTxHex string) (string, error) {
	req, err := http.NewRequest(
		"POST",
		"https://az2.robinhood.astralane.io/v1/sendRawTransaction",
		strings.NewReader(signedTxHex),
	)
	if err != nil {
		return "", err
	}
	req.Header.Set("Content-Type", "text/plain")
	req.Header.Set("x-api-key", apiKey)

	resp, err := client.Do(req)
	if err != nil {
		return "", err
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return "", err
	}
	if resp.StatusCode != http.StatusOK {
		return "", fmt.Errorf("HTTP %d: %s", resp.StatusCode, string(body))
	}
	return string(body), nil
}
```


{% endtab %}
{% endtabs %}

### Expected Response

**Success (`HTTP 200 OK`)**

```
{
  "jsonrpc": "2.0",
  "id": null,
  "result": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a"
}
```

**Error Response**

Errors return a JSON object with `"id": null` and the same `code` and `message` fields as JSON-RPC, paired with the matching HTTP status code:

```
{
  "jsonrpc": "2.0",
  "id": null,
  "error": {
    "code": -32005,
    "message": "API-key submission rate exceeded"
  }
}
```

<table><thead><tr><th width="142.16796875">HTTP Status Code</th><th width="122.71875">Error Code</th><th>When It Happens</th></tr></thead><tbody><tr><td><code>200 OK</code></td><td>None</td><td>Transaction accepted and forwarded.</td></tr><tr><td><code>401 Unauthorized</code></td><td><code>-32001</code></td><td>Missing, unknown, inactive, or expired API key.</td></tr><tr><td><code>429 Too Many Requests</code></td><td><code>-32005</code></td><td>Your API key's submission rate limit was exceeded.</td></tr><tr><td><code>413 Payload Too Large</code></td><td><code>-32600</code></td><td>Request body exceeds the maximum allowed byte size (<code>request body too large</code>).</td></tr><tr><td><code>400 Bad Request</code></td><td><code>-32600</code> / <code>-32602</code> / <code>-32000</code> / <code>-32006</code></td><td>Invalid hex, wrong chain ID, gas fee below floor, missing required tip, or unreadable body.</td></tr></tbody></table>
