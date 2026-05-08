<sub>[home](../../../README.md) · [programs](../../README.md) · [raydium_launchpad](../README.md) · initialize_with_token2022</sub>

# Raydium Launchpad · `initialize_with_token2022`

> **Instruction** · `solana.raydium_launchpad.initialize_with_token2022`

Real-time decoded data for the `initialize_with_token2022` instruction on the **Raydium Launchpad** Solana program — Raydium's token launch platform with built-in liquidity. Every time this instruction lands on Solana you receive the full decoded payload — 15 accounts and 5 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `initialize_with_token2022` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_launchpad/initialize_with_token2022) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Raydium Launchpad](../README.md) |
| Program ID | `LanMV9sAd7wArD4vJFi2qDdfnVhFxYSUg6eADduJ3uj` |
| Stream type | Instruction |
| Topic | `solana.raydium_launchpad.initialize_with_token2022` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Raydium Launchpad initialize_with_token2022 →](https://nolimitnodes.com/products/program-streams/raydium_launchpad/initialize_with_token2022) |

## Accounts (15)

The `initialize_with_token2022` instruction takes 15 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 1 | `creator` | `PublicKey` | · | · | · |
| 2 | `global_config` | `PublicKey` | · | · | · |
| 3 | `platform_config` | `PublicKey` | · | · | · |
| 4 | `authority` | `PublicKey` | · | · | · |
| 5 | `pool_state` | `PublicKey` | · | ✓ | · |
| 6 | `base_mint` | `PublicKey` | ✓ | ✓ | · |
| 7 | `quote_mint` | `PublicKey` | · | · | · |
| 8 | `base_vault` | `PublicKey` | · | ✓ | · |
| 9 | `quote_vault` | `PublicKey` | · | ✓ | · |
| 10 | `base_token_program` | `PublicKey` | · | · | · |
| 11 | `quote_token_program` | `PublicKey` | · | · | · |
| 12 | `system_program` | `PublicKey` | · | · | · |
| 13 | `event_authority` | `PublicKey` | · | · | · |
| 14 | `program` | `PublicKey` | · | · | · |

## Arguments (5)

The `initialize_with_token2022` instruction takes 5 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `base_mint_param` | `struct { decimals: u8, name: String, symbol: String, uri: String }` |
| `curve_param` | `enum(constant, fixed, linear)` |
| `vesting_param` | `struct { total_locked_amount: u64, cliff_period: u64, unlock_period: u64 }` |
| `amm_fee_on` | `enum(quoteToken, bothToken)` |
| `transfer_fee_extension_param` | `Option<struct { transfer_fee_basis_points: u16, maximum_fee: u64 }>` |

## Code examples

Subscribe to `solana.raydium_launchpad.initialize_with_token2022` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.raydium_launchpad.initialize_with_token2022","format":"JSON"}' \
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
        topic="solana.raydium_launchpad.initialize_with_token2022",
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
  { topic: 'solana.raydium_launchpad.initialize_with_token2022', format: 1 /* JSON */ },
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
            topic: "solana.raydium_launchpad.initialize_with_token2022".into(),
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
        Topic:  "solana.raydium_launchpad.initialize_with_token2022",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `raydium_launchpad.initialize_with_token2022` as typed JSON or Protobuf over gRPC in under 50ms.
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

<sub>Reference for the `solana.raydium_launchpad.initialize_with_token2022` stream. Live page: [https://nolimitnodes.com/products/program-streams/raydium_launchpad/initialize_with_token2022](https://nolimitnodes.com/products/program-streams/raydium_launchpad/initialize_with_token2022). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
