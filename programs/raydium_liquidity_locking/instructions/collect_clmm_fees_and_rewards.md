<sub>[home](../../../README.md) · [programs](../../README.md) · [raydium_liquidity_locking](../README.md) · collect_clmm_fees_and_rewards</sub>

# Raydium Liquidity Locking · `collect_clmm_fees_and_rewards`

> **Instruction** · `solana.raydium_liquidity_locking.collect_clmm_fees_and_rewards`

Real-time decoded data for the `collect_clmm_fees_and_rewards` instruction on the **Raydium Liquidity Locking** Solana program — LP token locking for Raydium pools. Every time this instruction lands on Solana you receive the full decoded payload — 20 accounts in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `collect_clmm_fees_and_rewards` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking/collect_clmm_fees_and_rewards) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Raydium Liquidity Locking](../README.md) |
| Program ID | `LockrWmn6K5twhz3y9w1dQERbmgSaRkfnTeTKbpofwE` |
| Stream type | Instruction |
| Topic | `solana.raydium_liquidity_locking.collect_clmm_fees_and_rewards` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Raydium Liquidity Locking collect_clmm_fees_and_rewards →](https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking/collect_clmm_fees_and_rewards) |

## Accounts (20)

The `collect_clmm_fees_and_rewards` instruction takes 20 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `authority` | `PublicKey` | · | · | · |
| 1 | `fee_nft_owner` | `PublicKey` | ✓ | · | · |
| 2 | `fee_nft_account` | `PublicKey` | · | · | · |
| 3 | `locked_position` | `PublicKey` | · | · | · |
| 4 | `clmm_program` | `PublicKey` | · | · | · |
| 5 | `locked_nft_account` | `PublicKey` | · | ✓ | · |
| 6 | `personal_position` | `PublicKey` | · | ✓ | · |
| 7 | `pool_state` | `PublicKey` | · | ✓ | · |
| 8 | `protocol_position` | `PublicKey` | · | ✓ | · |
| 9 | `token0_vault` | `PublicKey` | · | ✓ | · |
| 10 | `token1_vault` | `PublicKey` | · | ✓ | · |
| 11 | `tick_array_lower` | `PublicKey` | · | ✓ | · |
| 12 | `tick_array_upper` | `PublicKey` | · | ✓ | · |
| 13 | `recipient_token0_account` | `PublicKey` | · | ✓ | · |
| 14 | `recipient_token1_account` | `PublicKey` | · | ✓ | · |
| 15 | `token_program` | `PublicKey` | · | · | · |
| 16 | `token_program2022` | `PublicKey` | · | · | · |
| 17 | `memo_program` | `PublicKey` | · | · | · |
| 18 | `vault0_mint` | `PublicKey` | · | · | · |
| 19 | `vault1_mint` | `PublicKey` | · | · | · |

## Arguments (0)

The `collect_clmm_fees_and_rewards` instruction takes no arguments.

_No arguments._

## Code examples

Subscribe to `solana.raydium_liquidity_locking.collect_clmm_fees_and_rewards` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.raydium_liquidity_locking.collect_clmm_fees_and_rewards","format":"JSON"}' \
  events.nln.clr3.org:443 \
  nln.stream.v1.StreamService/Subscribe
```

### Python
```python
import grpc, json
import stream_service_pb2 as pb
import stream_service_pb2_grpc as rpc

channel = grpc.secure_channel(
    "events.nln.clr3.org:443", grpc.ssl_channel_credentials())
stub = rpc.StreamServiceStub(channel)

policy = '{"version":1,"allowed_programs":"all","allowed_topics":"all"}'

for msg in stub.Subscribe(
    pb.SubscribeRequest(
        topic="solana.raydium_liquidity_locking.collect_clmm_fees_and_rewards",
        format=pb.OutputFormat.JSON),
    metadata=[("x-eventstream-policy", policy)]):
    event = json.loads(msg.payload)
    print(f"slot={msg.slot}", event)
```

### JavaScript (Node.js)
```javascript
const grpc = require('@grpc/grpc-js')
const protoLoader = require('@grpc/proto-loader')

const def = protoLoader.loadSync('stream_service.proto')
const pkg = grpc.loadPackageDefinition(def).nln.stream.v1

const client = new pkg.StreamService(
  'events.nln.clr3.org:443',
  grpc.credentials.createSsl()
)

const metadata = new grpc.Metadata()
metadata.set('x-eventstream-policy', '{"version":1,"allowed_programs":"all","allowed_topics":"all"}')

const stream = client.Subscribe(
  { topic: 'solana.raydium_liquidity_locking.collect_clmm_fees_and_rewards', format: 1 /* JSON */ },
  metadata
)

stream.on('data', (msg) => {
  const event = JSON.parse(msg.payload)
  console.log(`slot=${msg.slot}`, event)
})
stream.on('error', (err) => console.error(err))
```

### Rust (tonic)
```rust
use tonic::{transport::{Channel, ClientTlsConfig}, Request};
use tonic::metadata::MetadataValue;
// pb mod generated by tonic_build from stream_service.proto
use pb::stream_service_client::StreamServiceClient;
use pb::{SubscribeRequest, OutputFormat};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let tls = ClientTlsConfig::new().domain_name("events.nln.clr3.org");
    let channel = Channel::from_static("https://events.nln.clr3.org:443")
        .tls_config(tls)?
        .connect()
        .await?;

    let policy: MetadataValue<_> = r#"{"version":1,"allowed_programs":"all","allowed_topics":"all"}"#.parse()?;
    let mut client = StreamServiceClient::with_interceptor(channel, move |mut req: Request<()>| {
        req.metadata_mut().insert("x-eventstream-policy", policy.clone());
        Ok(req)
    });

    let mut stream = client
        .subscribe(SubscribeRequest {
            topic: "solana.raydium_liquidity_locking.collect_clmm_fees_and_rewards".into(),
            format: OutputFormat::Json as i32,
        })
        .await?
        .into_inner();

    while let Some(msg) = stream.message().await? {
        let payload = std::str::from_utf8(&msg.payload)?;
        println!("slot={} {}", msg.slot, payload);
    }
    Ok(())
}
```

### Go
```go
package main

import (
    "context"
    "crypto/tls"
    "log"

    pb "your.module/streampb" // generated from stream_service.proto

    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials"
    "google.golang.org/grpc/metadata"
)

func main() {
    creds := credentials.NewTLS(&tls.Config{ServerName: "events.nln.clr3.org"})
    conn, err := grpc.Dial("events.nln.clr3.org:443", grpc.WithTransportCredentials(creds))
    if err != nil { log.Fatal(err) }
    defer conn.Close()

    client := pb.NewStreamServiceClient(conn)
    ctx := metadata.AppendToOutgoingContext(context.Background(),
        "x-eventstream-policy", `{"version":1,"allowed_programs":"all","allowed_topics":"all"}`)

    stream, err := client.Subscribe(ctx, &pb.SubscribeRequest{
        Topic:  "solana.raydium_liquidity_locking.collect_clmm_fees_and_rewards",
        Format: pb.OutputFormat_JSON,
    })
    if err != nil { log.Fatal(err) }

    for {
        msg, err := stream.Recv()
        if err != nil { log.Fatal(err) }
        log.Printf("slot=%d payload=%s", msg.Slot, string(msg.Payload))
    }
}
```

> ### Stream this in production
>
> Skip the IDL decoding. Skip the borsh parsing. Get `raydium_liquidity_locking.collect_clmm_fees_and_rewards` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Raydium Liquidity Locking

- [`lock_clmm_position`](./lock_clmm_position.md) — `solana.raydium_liquidity_locking.lock_clmm_position`
- [`lock_cp_liquidity`](./lock_cp_liquidity.md) — `solana.raydium_liquidity_locking.lock_cp_liquidity`
- [`collect_cp_fees`](./collect_cp_fees.md) — `solana.raydium_liquidity_locking.collect_cp_fees`

## Related programs

- [Raydium AMM](../../raydium/README.md) — Solana's original and largest automated market maker
- [Raydium CPMM](../../raydium_cpmm/README.md) — Raydium's constant product pools for broad token coverage

---

<sub>Reference for the `solana.raydium_liquidity_locking.collect_clmm_fees_and_rewards` stream. Live page: [https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking/collect_clmm_fees_and_rewards](https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking/collect_clmm_fees_and_rewards). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
