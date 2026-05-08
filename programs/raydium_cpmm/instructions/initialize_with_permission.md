<sub>[home](../../../README.md) · [programs](../../README.md) · [raydium_cpmm](../README.md) · initialize_with_permission</sub>

# Raydium CPMM · `initialize_with_permission`

> **Instruction** · `solana.raydium_cpmm.initialize_with_permission`

Real-time decoded data for the `initialize_with_permission` instruction on the **Raydium CPMM** Solana program — Raydium's constant product pools for broad token coverage. Every time this instruction lands on Solana you receive the full decoded payload — 21 accounts and 4 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `initialize_with_permission` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_cpmm/initialize_with_permission) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Raydium CPMM](../README.md) |
| Program ID | `CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C` |
| Stream type | Instruction |
| Topic | `solana.raydium_cpmm.initialize_with_permission` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Raydium CPMM initialize_with_permission →](https://nolimitnodes.com/products/program-streams/raydium_cpmm/initialize_with_permission) |

## Accounts (21)

The `initialize_with_permission` instruction takes 21 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 1 | `creator` | `PublicKey` | · | · | · |
| 2 | `amm_config` | `PublicKey` | · | · | · |
| 3 | `authority` | `PublicKey` | · | · | · |
| 4 | `pool_state` | `PublicKey` | · | ✓ | · |
| 5 | `token0_mint` | `PublicKey` | · | · | · |
| 6 | `token1_mint` | `PublicKey` | · | · | · |
| 7 | `lp_mint` | `PublicKey` | · | ✓ | · |
| 8 | `payer_token0` | `PublicKey` | · | ✓ | · |
| 9 | `payer_token1` | `PublicKey` | · | ✓ | · |
| 10 | `payer_lp_token` | `PublicKey` | · | ✓ | · |
| 11 | `token0_vault` | `PublicKey` | · | ✓ | · |
| 12 | `token1_vault` | `PublicKey` | · | ✓ | · |
| 13 | `create_pool_fee` | `PublicKey` | · | ✓ | · |
| 14 | `observation_state` | `PublicKey` | · | ✓ | · |
| 15 | `permission` | `PublicKey` | · | · | · |
| 16 | `token_program` | `PublicKey` | · | · | · |
| 17 | `token0_program` | `PublicKey` | · | · | · |
| 18 | `token1_program` | `PublicKey` | · | · | · |
| 19 | `associated_token_program` | `PublicKey` | · | · | · |
| 20 | `system_program` | `PublicKey` | · | · | · |

## Arguments (4)

The `initialize_with_permission` instruction takes 4 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `init_amount0` | `u64` |
| `init_amount1` | `u64` |
| `open_time` | `u64` |
| `creator_fee_on` | `enum(bothToken, onlyToken0, onlyToken1)` |

## Code examples

Subscribe to `solana.raydium_cpmm.initialize_with_permission` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.raydium_cpmm.initialize_with_permission","format":"JSON"}' \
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
        topic="solana.raydium_cpmm.initialize_with_permission",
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
  { topic: 'solana.raydium_cpmm.initialize_with_permission', format: 1 /* JSON */ },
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
            topic: "solana.raydium_cpmm.initialize_with_permission".into(),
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
        Topic:  "solana.raydium_cpmm.initialize_with_permission",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `raydium_cpmm.initialize_with_permission` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Raydium CPMM

- [`close_permission_pda`](./close_permission_pda.md) — `solana.raydium_cpmm.close_permission_pda`
- [`collect_creator_fee`](./collect_creator_fee.md) — `solana.raydium_cpmm.collect_creator_fee`
- [`collect_fund_fee`](./collect_fund_fee.md) — `solana.raydium_cpmm.collect_fund_fee`
- [`collect_protocol_fee`](./collect_protocol_fee.md) — `solana.raydium_cpmm.collect_protocol_fee`
- [`create_amm_config`](./create_amm_config.md) — `solana.raydium_cpmm.create_amm_config`
- [`create_permission_pda`](./create_permission_pda.md) — `solana.raydium_cpmm.create_permission_pda`
- [`deposit`](./deposit.md) — `solana.raydium_cpmm.deposit`
- [`initialize`](./initialize.md) — `solana.raydium_cpmm.initialize`

## Related events on Raydium CPMM

- [`lp_change_event`](../events/lp_change_event.md) — `solana.raydium_cpmm.lp_change_event`
- [`swap_event`](../events/swap_event.md) — `solana.raydium_cpmm.swap_event`

## Related programs

- [Raydium AMM](../../raydium/README.md) — Solana's original and largest automated market maker
- [Raydium CLMM](../../raydium_clmm/README.md) — Raydium's concentrated liquidity for capital-efficient trading

---

<sub>Reference for the `solana.raydium_cpmm.initialize_with_permission` stream. Live page: [https://nolimitnodes.com/products/program-streams/raydium_cpmm/initialize_with_permission](https://nolimitnodes.com/products/program-streams/raydium_cpmm/initialize_with_permission). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
