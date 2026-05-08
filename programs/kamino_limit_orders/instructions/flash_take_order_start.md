<sub>[home](../../../README.md) · [programs](../../README.md) · [kamino_limit_orders](../README.md) · flash_take_order_start</sub>

# Kamino Limit Orders · `flash_take_order_start`

> **Instruction** · `solana.kamino_limit_orders.flash_take_order_start`

Real-time decoded data for the `flash_take_order_start` instruction on the **Kamino Limit Orders** Solana program — On-chain limit orders within the Kamino ecosystem. Every time this instruction lands on Solana you receive the full decoded payload — 23 accounts and 3 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `flash_take_order_start` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_limit_orders/flash_take_order_start) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Kamino Limit Orders](../README.md) |
| Program ID | `LiMoM9rMhrdYrfzUCxQppvxCSG1FcrUK9G8uLq4A1GF` |
| Stream type | Instruction |
| Topic | `solana.kamino_limit_orders.flash_take_order_start` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Kamino Limit Orders flash_take_order_start →](https://nolimitnodes.com/products/program-streams/kamino_limit_orders/flash_take_order_start) |

## Accounts (23)

The `flash_take_order_start` instruction takes 23 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `taker` | `PublicKey` | ✓ | ✓ | · |
| 1 | `maker` | `PublicKey` | · | ✓ | · |
| 2 | `global_config` | `PublicKey` | · | ✓ | · |
| 3 | `pda_authority` | `PublicKey` | · | ✓ | · |
| 4 | `order` | `PublicKey` | · | ✓ | · |
| 5 | `input_mint` | `PublicKey` | · | · | · |
| 6 | `output_mint` | `PublicKey` | · | · | · |
| 7 | `input_vault` | `PublicKey` | · | ✓ | · |
| 8 | `taker_input_ata` | `PublicKey` | · | ✓ | · |
| 9 | `taker_output_ata` | `PublicKey` | · | ✓ | · |
| 10 | `intermediary_output_token_account` | `PublicKey` | · | ✓ | ✓ |
| 11 | `maker_output_ata` | `PublicKey` | · | ✓ | ✓ |
| 12 | `express_relay` | `PublicKey` | · | · | · |
| 13 | `express_relay_metadata` | `PublicKey` | · | · | · |
| 14 | `sysvar_instructions` | `PublicKey` | · | · | · |
| 15 | `permission` | `PublicKey` | · | · | ✓ |
| 16 | `config_router` | `PublicKey` | · | · | · |
| 17 | `input_token_program` | `PublicKey` | · | · | · |
| 18 | `output_token_program` | `PublicKey` | · | · | · |
| 19 | `system_program` | `PublicKey` | · | · | · |
| 20 | `rent` | `PublicKey` | · | · | · |
| 21 | `event_authority` | `PublicKey` | · | · | · |
| 22 | `program` | `PublicKey` | · | · | · |

## Arguments (3)

The `flash_take_order_start` instruction takes 3 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `input_amount` | `u64` |
| `min_output_amount` | `u64` |
| `tip_amount_permissionless_taking` | `u64` |

## Code examples

Subscribe to `solana.kamino_limit_orders.flash_take_order_start` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.kamino_limit_orders.flash_take_order_start","format":"JSON"}' \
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
        topic="solana.kamino_limit_orders.flash_take_order_start",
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
  { topic: 'solana.kamino_limit_orders.flash_take_order_start', format: 1 /* JSON */ },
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
            topic: "solana.kamino_limit_orders.flash_take_order_start".into(),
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
        Topic:  "solana.kamino_limit_orders.flash_take_order_start",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `kamino_limit_orders.flash_take_order_start` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Kamino Limit Orders

- [`initialize_global_config`](./initialize_global_config.md) — `solana.kamino_limit_orders.initialize_global_config`
- [`initialize_vault`](./initialize_vault.md) — `solana.kamino_limit_orders.initialize_vault`
- [`create_order`](./create_order.md) — `solana.kamino_limit_orders.create_order`
- [`update_order`](./update_order.md) — `solana.kamino_limit_orders.update_order`
- [`close_order_and_claim_tip`](./close_order_and_claim_tip.md) — `solana.kamino_limit_orders.close_order_and_claim_tip`
- [`take_order`](./take_order.md) — `solana.kamino_limit_orders.take_order`
- [`flash_take_order_end`](./flash_take_order_end.md) — `solana.kamino_limit_orders.flash_take_order_end`
- [`update_global_config`](./update_global_config.md) — `solana.kamino_limit_orders.update_global_config`

## Related programs

- [Kamino Lending](../../kamino_lending/README.md) — Solana's largest lending and borrowing protocol
- [Jupiter Limit Orders](../../jupiter_limit_order/README.md) — On-chain limit orders with Jupiter's liquidity

---

<sub>Reference for the `solana.kamino_limit_orders.flash_take_order_start` stream. Live page: [https://nolimitnodes.com/products/program-streams/kamino_limit_orders/flash_take_order_start](https://nolimitnodes.com/products/program-streams/kamino_limit_orders/flash_take_order_start). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
