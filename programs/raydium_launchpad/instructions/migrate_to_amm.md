<sub>[home](../../../README.md) · [programs](../../README.md) · [raydium_launchpad](../README.md) · migrate_to_amm</sub>

# Raydium Launchpad · `migrate_to_amm`

> **Instruction** · `solana.raydium_launchpad.migrate_to_amm`

Real-time decoded data for the `migrate_to_amm` instruction on the **Raydium Launchpad** Solana program — Raydium's token launch platform with built-in liquidity. Every time this instruction lands on Solana you receive the full decoded payload — 32 accounts and 3 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `migrate_to_amm` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_launchpad/migrate_to_amm) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Raydium Launchpad](../README.md) |
| Program ID | `LanMV9sAd7wArD4vJFi2qDdfnVhFxYSUg6eADduJ3uj` |
| Stream type | Instruction |
| Topic | `solana.raydium_launchpad.migrate_to_amm` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Raydium Launchpad migrate_to_amm →](https://nolimitnodes.com/products/program-streams/raydium_launchpad/migrate_to_amm) |

## Accounts (32)

The `migrate_to_amm` instruction takes 32 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 1 | `base_mint` | `PublicKey` | · | · | · |
| 2 | `quote_mint` | `PublicKey` | · | · | · |
| 3 | `openbook_program` | `PublicKey` | · | · | · |
| 4 | `market` | `PublicKey` | · | ✓ | · |
| 5 | `request_queue` | `PublicKey` | · | ✓ | · |
| 6 | `event_queue` | `PublicKey` | · | ✓ | · |
| 7 | `bids` | `PublicKey` | · | ✓ | · |
| 8 | `asks` | `PublicKey` | · | ✓ | · |
| 9 | `market_vault_signer` | `PublicKey` | · | · | · |
| 10 | `market_base_vault` | `PublicKey` | · | ✓ | · |
| 11 | `market_quote_vault` | `PublicKey` | · | ✓ | · |
| 12 | `amm_program` | `PublicKey` | · | · | · |
| 13 | `amm_pool` | `PublicKey` | · | ✓ | · |
| 14 | `amm_authority` | `PublicKey` | · | · | · |
| 15 | `amm_open_orders` | `PublicKey` | · | ✓ | · |
| 16 | `amm_lp_mint` | `PublicKey` | · | ✓ | · |
| 17 | `amm_base_vault` | `PublicKey` | · | ✓ | · |
| 18 | `amm_quote_vault` | `PublicKey` | · | ✓ | · |
| 19 | `amm_target_orders` | `PublicKey` | · | ✓ | · |
| 20 | `amm_config` | `PublicKey` | · | · | · |
| 21 | `amm_create_fee_destination` | `PublicKey` | · | ✓ | · |
| 22 | `authority` | `PublicKey` | · | ✓ | · |
| 23 | `pool_state` | `PublicKey` | · | ✓ | · |
| 24 | `global_config` | `PublicKey` | · | · | · |
| 25 | `base_vault` | `PublicKey` | · | ✓ | · |
| 26 | `quote_vault` | `PublicKey` | · | ✓ | · |
| 27 | `pool_lp_token` | `PublicKey` | · | ✓ | · |
| 28 | `spl_token_program` | `PublicKey` | · | · | · |
| 29 | `associated_token_program` | `PublicKey` | · | · | · |
| 30 | `system_program` | `PublicKey` | · | · | · |
| 31 | `rent_program` | `PublicKey` | · | · | · |

## Arguments (3)

The `migrate_to_amm` instruction takes 3 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `base_lot_size` | `u64` |
| `quote_lot_size` | `u64` |
| `market_vault_signer_nonce` | `u8` |

## Code examples

Subscribe to `solana.raydium_launchpad.migrate_to_amm` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.raydium_launchpad.migrate_to_amm","format":"JSON"}' \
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
        topic="solana.raydium_launchpad.migrate_to_amm",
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
  { topic: 'solana.raydium_launchpad.migrate_to_amm', format: 1 /* JSON */ },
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
            topic: "solana.raydium_launchpad.migrate_to_amm".into(),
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
        Topic:  "solana.raydium_launchpad.migrate_to_amm",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `raydium_launchpad.migrate_to_amm` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Raydium Launchpad

- [`buy_exact_in`](./buy_exact_in.md) — `solana.raydium_launchpad.buy_exact_in`
- [`buy_exact_out`](./buy_exact_out.md) — `solana.raydium_launchpad.buy_exact_out`
- [`claim_creator_fee`](./claim_creator_fee.md) — `solana.raydium_launchpad.claim_creator_fee`
- [`claim_platform_fee`](./claim_platform_fee.md) — `solana.raydium_launchpad.claim_platform_fee`
- [`claim_platform_fee_from_vault`](./claim_platform_fee_from_vault.md) — `solana.raydium_launchpad.claim_platform_fee_from_vault`
- [`claim_vested_token`](./claim_vested_token.md) — `solana.raydium_launchpad.claim_vested_token`
- [`close_platform_global_access`](./close_platform_global_access.md) — `solana.raydium_launchpad.close_platform_global_access`
- [`collect_fee`](./collect_fee.md) — `solana.raydium_launchpad.collect_fee`

## Related events on Raydium Launchpad

- [`claim_vested_event`](../events/claim_vested_event.md) — `solana.raydium_launchpad.claim_vested_event`
- [`create_vesting_event`](../events/create_vesting_event.md) — `solana.raydium_launchpad.create_vesting_event`
- [`pool_create_event`](../events/pool_create_event.md) — `solana.raydium_launchpad.pool_create_event`
- [`trade_event`](../events/trade_event.md) — `solana.raydium_launchpad.trade_event`

## Related programs

- [Raydium AMM](../../raydium/README.md) — Solana's original and largest automated market maker
- [Raydium CLMM](../../raydium_clmm/README.md) — Raydium's concentrated liquidity for capital-efficient trading
- [Raydium CPMM](../../raydium_cpmm/README.md) — Raydium's constant product pools for broad token coverage

---

<sub>Reference for the `solana.raydium_launchpad.migrate_to_amm` stream. Live page: [https://nolimitnodes.com/products/program-streams/raydium_launchpad/migrate_to_amm](https://nolimitnodes.com/products/program-streams/raydium_launchpad/migrate_to_amm). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
