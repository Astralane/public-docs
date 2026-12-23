---
icon: signal-stream
---

# gRPC transaction submission

Submit single transactions and ordered batches over HTTP/2 gRPC.

If your trading engine already uses `tonic` or gRPC, you can send transactions directly to `grpc.az2.robinhood.astralane.io:443` using `evm.router.submission.v1.SubmissionService`.

{% hint style="info" %}
For the absolute lowest single-request wire latency, our HTTP/1.1 endpoints (`https://az2.robinhood.astralane.io` and `POST /v1/sendRawTransaction`) run on dedicated busy-polling cores that never sleep. Use the gRPC endpoint when you prefer typed protobuf calls over HTTP/2.
{% endhint %}

### Connection Details

<table><thead><tr><th width="146.8984375">Setting</th><th>Value</th></tr></thead><tbody><tr><td>Endpoint</td><td><code>grpc.az2.robinhood.astralane.io:443</code></td></tr><tr><td>Transport</td><td>TLS 1.3 with ALPN <code>h2</code></td></tr><tr><td>Package / Service</td><td><code>evm.router.submission.v1.SubmissionService</code></td></tr><tr><td>Auth Metadata</td><td><code>x-api-key: YOUR_API_KEY</code> or <code>authorization: Bearer YOUR_API_KEY</code></td></tr></tbody></table>

### Protobuf Definition (`submission.proto`)

Save this file as `submission.proto` in your project:

```
syntax = "proto3";
package evm.router.submission.v1;

// The API key travels in request metadata: `x-api-key`, or `authorization: Bearer <key>`.
service SubmissionService {
  rpc SendRawTransaction(SendRawTransactionRequest) returns (SendRawTransactionResponse);
  // 1 to 10 transactions, sent in order. Not atomic.
  rpc SendBatch(SendBatchRequest) returns (SendBatchResponse);
}

message SendRawTransactionRequest {
  // 0x-prefixed hex.
  string transaction = 1;
}

message SendRawTransactionResponse {
  string transaction_hash = 1;
}

message SendBatchRequest {
  repeated string transactions = 1;
}

message SendBatchResponse {
  // One per transaction, in request order.
  repeated SendBatchResult results = 1;
}

message SendBatchResult {
  oneof outcome {
    string transaction_hash = 1;
    SendError error = 2;
  }
}

message SendError {
  // The JSON-RPC error code for the same failure.
  int32 code = 1;
  string message = 2;
}
```

### Quick Test With `grpcurl`

#### `SendRawTransaction`

```
grpcurl -H "x-api-key: YOUR_API_KEY" \
  -import-path . -proto submission.proto \
  -d '{"transaction":"0x02f873821237..."}' \
  grpc.az2.robinhood.astralane.io:443 \
  evm.router.submission.v1.SubmissionService/SendRawTransaction
```

Response:

```
{
  "transactionHash": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a"
}
```

#### `SendBatch`

```
grpcurl -H "x-api-key: YOUR_API_KEY" \
  -import-path . -proto submission.proto \
  -d '{"transactions":["0x02f873821237...tx0","0x02f873821237...tx1"]}' \
  grpc.az2.robinhood.astralane.io:443 \
  evm.router.submission.v1.SubmissionService/SendBatch
```

Response:

```
{
  "results": [
    { "transactionHash": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a" },
    { "transactionHash": "0xb43e81755470b84e5bdd7d92e66042410994576e8050b0ae75f725d91d3e8f05" }
  ]
}
```

### Code Example&#x20;

{% tabs %}
{% tab title="Rust" %}
```rust
use tonic::{
    Request,
    metadata::MetadataValue,
    transport::{Channel, ClientTlsConfig},
};

pub mod submission_pb {
    tonic::include_proto!("evm.router.submission.v1");
}

use submission_pb::{
    SendBatchRequest, SendRawTransactionRequest,
    submission_service_client::SubmissionServiceClient,
};

pub async fn connect_grpc_client() -> anyhow::Result<SubmissionServiceClient<Channel>> {
    let tls = ClientTlsConfig::new().domain_name("grpc.az2.robinhood.astralane.io");
    let channel = Channel::from_static("https://grpc.az2.robinhood.astralane.io:443")
        .tls_config(tls)?
        .tcp_nodelay(true)
        .connect()
        .await?;
    Ok(SubmissionServiceClient::new(channel))
}

pub async fn send_tx_grpc(
    client: &mut SubmissionServiceClient<Channel>,
    api_key: &str,
    signed_tx_hex: String,
) -> anyhow::Result<String> {
    let mut req = Request::new(SendRawTransactionRequest {
        transaction: signed_tx_hex,
    });
    req.metadata_mut()
        .insert("x-api-key", MetadataValue::try_from(api_key)?);

    let resp = client.send_raw_transaction(req).await?;
    Ok(resp.into_inner().transaction_hash)
}

pub async fn send_batch_grpc(
    client: &mut SubmissionServiceClient<Channel>,
    api_key: &str,
    signed_txs: Vec<String>,
) -> anyhow::Result<Vec<submission_pb::SendBatchResult>> {
    let mut req = Request::new(SendBatchRequest {
        transactions: signed_txs,
    });
    req.metadata_mut()
        .insert("x-api-key", MetadataValue::try_from(api_key)?);

    let resp = client.send_batch(req).await?;
    Ok(resp.into_inner().results)
}
```
{% endtab %}
{% endtabs %}

### gRPC Status Code Mapping

<table><thead><tr><th width="106.01953125">gRPC Status Code</th><th width="130.80078125">Equivalent JSON-RPC Code</th><th>Cause</th></tr></thead><tbody><tr><td><code>UNAUTHENTICATED</code></td><td><code>-32001</code></td><td>Missing, unknown, inactive, or expired API key in request metadata.</td></tr><tr><td><code>RESOURCE_EXHAUSTED</code></td><td><code>-32005</code></td><td>Your API key's submission rate limit was exceeded.</td></tr><tr><td><code>INVALID_ARGUMENT</code></td><td><code>-32602</code> / <code>-32000</code> / <code>-32006</code></td><td>Invalid transaction hex, wrong chain ID, gas fee below floor, missing required tip, or up-front batch rejection (the status message lists every failing transaction index, e.g. <code>batch rejected, no transaction was sent: transaction 1: wrong or missing chain ID</code>).</td></tr></tbody></table>

<br>
