<sub>[home](../../../README.md) · [programs](../../README.md) · [meteora_pools](../README.md) · initialize_permissionless_constant_product_pool_with_config2</sub>

# Meteora Pools · `initialize_permissionless_constant_product_pool_with_config2`

> **Instruction** · `solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config2`

Real-time decoded data for the `initialize_permissionless_constant_product_pool_with_config2` instruction on the **Meteora Pools** Solana program — Standard constant product pools on Meteora. Every time this instruction lands on Solana you receive the full decoded payload — 26 accounts and 3 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `initialize_permissionless_constant_product_pool_with_config2` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_pools/initialize_permissionless_constant_product_pool_with_config2) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Meteora Pools](../README.md) |
| Program ID | `Eo7WjKq67rjJQSZxS6z3YkapzY3eMj6Xy8X5EQVn5UaB` |
| Stream type | Instruction |
| Topic | `solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config2` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Meteora Pools initialize_permissionless_constant_product_pool_with_config2 →](https://nolimitnodes.com/products/program-streams/meteora_pools/initialize_permissionless_constant_product_pool_with_config2) |

## Accounts (26)

The `initialize_permissionless_constant_product_pool_with_config2` instruction takes 26 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `pool` | `PublicKey` | · | ✓ | · |
| 1 | `config` | `PublicKey` | · | · | · |
| 2 | `lp_mint` | `PublicKey` | · | ✓ | · |
| 3 | `token_a_mint` | `PublicKey` | · | · | · |
| 4 | `token_b_mint` | `PublicKey` | · | · | · |
| 5 | `a_vault` | `PublicKey` | · | ✓ | · |
| 6 | `b_vault` | `PublicKey` | · | ✓ | · |
| 7 | `a_token_vault` | `PublicKey` | · | ✓ | · |
| 8 | `b_token_vault` | `PublicKey` | · | ✓ | · |
| 9 | `a_vault_lp_mint` | `PublicKey` | · | ✓ | · |
| 10 | `b_vault_lp_mint` | `PublicKey` | · | ✓ | · |
| 11 | `a_vault_lp` | `PublicKey` | · | ✓ | · |
| 12 | `b_vault_lp` | `PublicKey` | · | ✓ | · |
| 13 | `payer_token_a` | `PublicKey` | · | ✓ | · |
| 14 | `payer_token_b` | `PublicKey` | · | ✓ | · |
| 15 | `payer_pool_lp` | `PublicKey` | · | ✓ | · |
| 16 | `protocol_token_a_fee` | `PublicKey` | · | ✓ | · |
| 17 | `protocol_token_b_fee` | `PublicKey` | · | ✓ | · |
| 18 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 19 | `rent` | `PublicKey` | · | · | · |
| 20 | `mint_metadata` | `PublicKey` | · | ✓ | · |
| 21 | `metadata_program` | `PublicKey` | · | · | · |
| 22 | `vault_program` | `PublicKey` | · | · | · |
| 23 | `token_program` | `PublicKey` | · | · | · |
| 24 | `associated_token_program` | `PublicKey` | · | · | · |
| 25 | `system_program` | `PublicKey` | · | · | · |

## Arguments (3)

The `initialize_permissionless_constant_product_pool_with_config2` instruction takes 3 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `token_a_amount` | `u64` |
| `token_b_amount` | `u64` |
| `activation_point` | `Option<u64>` |

## Code examples

Subscribe to `solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config2` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config2","format":"JSON"}' \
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
        topic="solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config2",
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
  { topic: 'solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config2', format: 1 /* JSON */ },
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
            topic: "solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config2".into(),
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
        Topic:  "solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config2",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `meteora_pools.initialize_permissionless_constant_product_pool_with_config2` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Meteora Pools

- [`initialize_permissioned_pool`](./initialize_permissioned_pool.md) — `solana.meteora_pools.initialize_permissioned_pool`
- [`initialize_permissionless_pool`](./initialize_permissionless_pool.md) — `solana.meteora_pools.initialize_permissionless_pool`
- [`initialize_permissionless_pool_with_fee_tier`](./initialize_permissionless_pool_with_fee_tier.md) — `solana.meteora_pools.initialize_permissionless_pool_with_fee_tier`
- [`enable_or_disable_pool`](./enable_or_disable_pool.md) — `solana.meteora_pools.enable_or_disable_pool`
- [`swap`](./swap.md) — `solana.meteora_pools.swap`
- [`remove_liquidity_single_side`](./remove_liquidity_single_side.md) — `solana.meteora_pools.remove_liquidity_single_side`
- [`add_imbalance_liquidity`](./add_imbalance_liquidity.md) — `solana.meteora_pools.add_imbalance_liquidity`
- [`remove_balance_liquidity`](./remove_balance_liquidity.md) — `solana.meteora_pools.remove_balance_liquidity`

## Related programs

- [Meteora DLMM](../../meteora_dlmm/README.md) — Dynamic liquidity with dynamic fees that adapt to volatility
- [Meteora AMM](../../meteora_amm/README.md) — Meteora's automated market maker with multi-pool architecture

---

<sub>Reference for the `solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config2` stream. Live page: [https://nolimitnodes.com/products/program-streams/meteora_pools/initialize_permissionless_constant_product_pool_with_config2](https://nolimitnodes.com/products/program-streams/meteora_pools/initialize_permissionless_constant_product_pool_with_config2). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
