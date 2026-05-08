<sub>[home](../../../README.md) · [programs](../../README.md) · [jupiter_perpetuals](../README.md) · instant_create_limit_order</sub>

# Jupiter Perpetuals · `instant_create_limit_order`

> **Instruction** · `solana.jupiter_perpetuals.instant_create_limit_order`

Real-time decoded data for the `instant_create_limit_order` instruction on the **Jupiter Perpetuals** Solana program — Leveraged perpetual trading powered by Jupiter's liquidity. Every time this instruction lands on Solana you receive the full decoded payload — 20 accounts and 7 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `instant_create_limit_order` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals/instant_create_limit_order) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Jupiter Perpetuals](../README.md) |
| Program ID | `PERPHjGBqRHArX4DySjwM6UJHiR3sWAatqfdBS2qQJu` |
| Stream type | Instruction |
| Topic | `solana.jupiter_perpetuals.instant_create_limit_order` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Jupiter Perpetuals instant_create_limit_order →](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals/instant_create_limit_order) |

## Accounts (20)

The `instant_create_limit_order` instruction takes 20 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `keeper` | `PublicKey` | ✓ | · | · |
| 1 | `api_keeper` | `PublicKey` | ✓ | · | · |
| 2 | `owner` | `PublicKey` | ✓ | ✓ | · |
| 3 | `funding_account` | `PublicKey` | · | ✓ | · |
| 4 | `perpetuals` | `PublicKey` | · | · | · |
| 5 | `pool` | `PublicKey` | · | · | · |
| 6 | `position` | `PublicKey` | · | ✓ | · |
| 7 | `position_request` | `PublicKey` | · | ✓ | · |
| 8 | `position_request_ata` | `PublicKey` | · | ✓ | · |
| 9 | `custody` | `PublicKey` | · | · | · |
| 10 | `custody_doves_price_account` | `PublicKey` | · | · | · |
| 11 | `custody_pythnet_price_account` | `PublicKey` | · | · | · |
| 12 | `collateral_custody` | `PublicKey` | · | · | · |
| 13 | `input_mint` | `PublicKey` | · | · | · |
| 14 | `referral` | `PublicKey` | · | · | ✓ |
| 15 | `token_program` | `PublicKey` | · | · | · |
| 16 | `associated_token_program` | `PublicKey` | · | · | · |
| 17 | `system_program` | `PublicKey` | · | · | · |
| 18 | `event_authority` | `PublicKey` | · | · | · |
| 19 | `program` | `PublicKey` | · | · | · |

## Arguments (7)

The `instant_create_limit_order` instruction takes 7 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `size_usd_delta` | `u64` |
| `collateral_token_delta` | `u64` |
| `side` | `enum(none, long, short)` |
| `trigger_price` | `u64` |
| `trigger_above_threshold` | `bool` |
| `counter` | `u64` |
| `request_time` | `i64` |

## Code examples

Subscribe to `solana.jupiter_perpetuals.instant_create_limit_order` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.jupiter_perpetuals.instant_create_limit_order","format":"JSON"}' \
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
        topic="solana.jupiter_perpetuals.instant_create_limit_order",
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
  { topic: 'solana.jupiter_perpetuals.instant_create_limit_order', format: 1 /* JSON */ },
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
            topic: "solana.jupiter_perpetuals.instant_create_limit_order".into(),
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
        Topic:  "solana.jupiter_perpetuals.instant_create_limit_order",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `jupiter_perpetuals.instant_create_limit_order` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Jupiter Perpetuals

- [`init`](./init.md) — `solana.jupiter_perpetuals.init`
- [`add_pool`](./add_pool.md) — `solana.jupiter_perpetuals.add_pool`
- [`add_custody`](./add_custody.md) — `solana.jupiter_perpetuals.add_custody`
- [`set_custody_config`](./set_custody_config.md) — `solana.jupiter_perpetuals.set_custody_config`
- [`set_pool_config`](./set_pool_config.md) — `solana.jupiter_perpetuals.set_pool_config`
- [`set_perpetuals_config`](./set_perpetuals_config.md) — `solana.jupiter_perpetuals.set_perpetuals_config`
- [`transfer_admin`](./transfer_admin.md) — `solana.jupiter_perpetuals.transfer_admin`
- [`withdraw_fees2`](./withdraw_fees2.md) — `solana.jupiter_perpetuals.withdraw_fees2`

## Related programs

- [Jupiter Swap](../../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool
- [OpenBook V2](../../openbook_v2/README.md) — On-chain central limit order book for Solana

---

<sub>Reference for the `solana.jupiter_perpetuals.instant_create_limit_order` stream. Live page: [https://nolimitnodes.com/products/program-streams/jupiter_perpetuals/instant_create_limit_order](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals/instant_create_limit_order). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
