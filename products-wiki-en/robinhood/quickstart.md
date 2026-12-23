---
icon: bullseye-arrow
---

# Quickstart

Low-latency Robinhood Chain sequencer feeds(soon) and transaction submission infrastructure, built for HFTs, market makers, and searchers who need sub-millisecond propagation to the sequencer.

### Endpoints at a Glance

<table><thead><tr><th width="152.89453125">Protocol</th><th>Endpoint</th><th>Auth</th></tr></thead><tbody><tr><td>HTTP JSON RPC</td><td><code>https://az2.robinhood.astralane.io</code></td><td><code>x-api-key</code> header, <code>Authorization: Bearer &#x3C;key></code>, or <code>?auth=&#x3C;key></code></td></tr><tr><td>HTTP Plain Text</td><td><code>https://az2.robinhood.astralane.io/v1/sendRawTransaction</code></td><td><code>x-api-key</code> header, <code>Authorization: Bearer &#x3C;key></code>, or <code>?auth=&#x3C;key></code></td></tr><tr><td>gRPC Submission</td><td><code>grpc.az2.robinhood.astralane.io:443</code></td><td><code>x-api-key</code> or <code>authorization: Bearer &#x3C;key></code> metadata</td></tr></tbody></table>

### Send a Transaction

**JSON RPC:** Pass a `0x`-prefixed signed transaction (Legacy, EIP-2930, or EIP-1559) to `eth_sendRawTransaction` with your `x-api-key` header:

```
curl -X POST https://az2.robinhood.astralane.io \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_sendRawTransaction","params":["0x02f8..."]}'
```

**Plain Text:** Or skip JSON framing altogether and send the raw `0x` hex string in plain text:

```
curl -X POST https://az2.robinhood.astralane.io/v1/sendRawTransaction \
  -H "Content-Type: text/plain" \
  -H "x-api-key: YOUR_API_KEY" \
  --data-raw '0x02f8...'
```
