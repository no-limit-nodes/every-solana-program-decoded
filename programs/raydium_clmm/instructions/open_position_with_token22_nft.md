<sub>[home](../../../README.md) · [programs](../../README.md) · [raydium_clmm](../README.md) · open_position_with_token22_nft</sub>

# Raydium CLMM · `open_position_with_token22_nft`

> **Instruction** · `solana.raydium_clmm.open_position_with_token22_nft`

Real-time decoded data for the `open_position_with_token22_nft` instruction on the **Raydium CLMM** Solana program — Raydium's concentrated liquidity for capital-efficient trading. Every time this instruction lands on Solana you receive the full decoded payload — 20 accounts and 9 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `open_position_with_token22_nft` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_clmm/open_position_with_token22_nft) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Raydium CLMM](../README.md) |
| Program ID | `CAMMCzo5YL8w4VFF8KVHrK22GGUsp5VTaW7grrKgrWqK` |
| Stream type | Instruction |
| Topic | `solana.raydium_clmm.open_position_with_token22_nft` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Raydium CLMM open_position_with_token22_nft →](https://nolimitnodes.com/products/program-streams/raydium_clmm/open_position_with_token22_nft) |

## Accounts (20)

The `open_position_with_token22_nft` instruction takes 20 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 1 | `position_nft_owner` | `PublicKey` | · | · | · |
| 2 | `position_nft_mint` | `PublicKey` | ✓ | ✓ | · |
| 3 | `position_nft_account` | `PublicKey` | · | ✓ | · |
| 4 | `pool_state` | `PublicKey` | · | ✓ | · |
| 5 | `protocol_position` | `PublicKey` | · | ✓ | · |
| 6 | `tick_array_lower` | `PublicKey` | · | ✓ | · |
| 7 | `tick_array_upper` | `PublicKey` | · | ✓ | · |
| 8 | `personal_position` | `PublicKey` | · | ✓ | · |
| 9 | `token_account0` | `PublicKey` | · | ✓ | · |
| 10 | `token_account1` | `PublicKey` | · | ✓ | · |
| 11 | `token_vault0` | `PublicKey` | · | ✓ | · |
| 12 | `token_vault1` | `PublicKey` | · | ✓ | · |
| 13 | `rent` | `PublicKey` | · | · | · |
| 14 | `system_program` | `PublicKey` | · | · | · |
| 15 | `token_program` | `PublicKey` | · | · | · |
| 16 | `associated_token_program` | `PublicKey` | · | · | · |
| 17 | `token_program2022` | `PublicKey` | · | · | · |
| 18 | `vault0_mint` | `PublicKey` | · | · | · |
| 19 | `vault1_mint` | `PublicKey` | · | · | · |

## Arguments (9)

The `open_position_with_token22_nft` instruction takes 9 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `tick_lower_index` | `i32` |
| `tick_upper_index` | `i32` |
| `tick_array_lower_start_index` | `i32` |
| `tick_array_upper_start_index` | `i32` |
| `liquidity` | `u128` |
| `amount0_max` | `u64` |
| `amount1_max` | `u64` |
| `with_metadata` | `bool` |
| `base_flag` | `Option<bool>` |

## Code examples

Subscribe to `solana.raydium_clmm.open_position_with_token22_nft` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.raydium_clmm.open_position_with_token22_nft","format":"JSON"}' \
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
        topic="solana.raydium_clmm.open_position_with_token22_nft",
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
  { topic: 'solana.raydium_clmm.open_position_with_token22_nft', format: 1 /* JSON */ },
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
            topic: "solana.raydium_clmm.open_position_with_token22_nft".into(),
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
        Topic:  "solana.raydium_clmm.open_position_with_token22_nft",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `raydium_clmm.open_position_with_token22_nft` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Raydium CLMM

- [`close_position`](./close_position.md) — `solana.raydium_clmm.close_position`
- [`collect_fund_fee`](./collect_fund_fee.md) — `solana.raydium_clmm.collect_fund_fee`
- [`collect_protocol_fee`](./collect_protocol_fee.md) — `solana.raydium_clmm.collect_protocol_fee`
- [`collect_remaining_rewards`](./collect_remaining_rewards.md) — `solana.raydium_clmm.collect_remaining_rewards`
- [`create_amm_config`](./create_amm_config.md) — `solana.raydium_clmm.create_amm_config`
- [`create_operation_account`](./create_operation_account.md) — `solana.raydium_clmm.create_operation_account`
- [`create_pool`](./create_pool.md) — `solana.raydium_clmm.create_pool`
- [`create_support_mint_associated`](./create_support_mint_associated.md) — `solana.raydium_clmm.create_support_mint_associated`

## Related events on Raydium CLMM

- [`collect_personal_fee_event`](../events/collect_personal_fee_event.md) — `solana.raydium_clmm.collect_personal_fee_event`
- [`collect_protocol_fee_event`](../events/collect_protocol_fee_event.md) — `solana.raydium_clmm.collect_protocol_fee_event`
- [`config_change_event`](../events/config_change_event.md) — `solana.raydium_clmm.config_change_event`
- [`create_personal_position_event`](../events/create_personal_position_event.md) — `solana.raydium_clmm.create_personal_position_event`

## Related programs

- [Raydium AMM](../../raydium/README.md) — Solana's original and largest automated market maker
- [Raydium CPMM](../../raydium_cpmm/README.md) — Raydium's constant product pools for broad token coverage
- [Orca Whirlpool](../../orca_whirlpool/README.md) — The concentrated liquidity DEX for Solana's biggest pairs

---

<sub>Reference for the `solana.raydium_clmm.open_position_with_token22_nft` stream. Live page: [https://nolimitnodes.com/products/program-streams/raydium_clmm/open_position_with_token22_nft](https://nolimitnodes.com/products/program-streams/raydium_clmm/open_position_with_token22_nft). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
