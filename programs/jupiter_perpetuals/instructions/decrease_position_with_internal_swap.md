<sub>[home](../../../README.md) · [programs](../../README.md) · [jupiter_perpetuals](../README.md) · decrease_position_with_internal_swap</sub>

# Jupiter Perpetuals · `decrease_position_with_internal_swap`

> **Instruction** · `solana.jupiter_perpetuals.decrease_position_with_internal_swap`

Real-time decoded data for the `decrease_position_with_internal_swap` instruction on the **Jupiter Perpetuals** Solana program — Leveraged perpetual trading powered by Jupiter's liquidity. Every time this instruction lands on Solana you receive the full decoded payload — 22 accounts in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `decrease_position_with_internal_swap` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals/decrease_position_with_internal_swap) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Jupiter Perpetuals](../README.md) |
| Program ID | `PERPHjGBqRHArX4DySjwM6UJHiR3sWAatqfdBS2qQJu` |
| Stream type | Instruction |
| Topic | `solana.jupiter_perpetuals.decrease_position_with_internal_swap` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Jupiter Perpetuals decrease_position_with_internal_swap →](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals/decrease_position_with_internal_swap) |

## Accounts (22)

The `decrease_position_with_internal_swap` instruction takes 22 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `keeper` | `PublicKey` | ✓ | · | · |
| 1 | `owner` | `PublicKey` | · | ✓ | · |
| 2 | `transfer_authority` | `PublicKey` | · | · | · |
| 3 | `perpetuals` | `PublicKey` | · | · | · |
| 4 | `pool` | `PublicKey` | · | ✓ | · |
| 5 | `position_request` | `PublicKey` | · | ✓ | · |
| 6 | `position_request_ata` | `PublicKey` | · | ✓ | · |
| 7 | `position` | `PublicKey` | · | ✓ | · |
| 8 | `custody` | `PublicKey` | · | ✓ | · |
| 9 | `custody_doves_price_account` | `PublicKey` | · | · | · |
| 10 | `custody_pythnet_price_account` | `PublicKey` | · | · | · |
| 11 | `collateral_custody` | `PublicKey` | · | ✓ | · |
| 12 | `collateral_custody_doves_price_account` | `PublicKey` | · | · | · |
| 13 | `collateral_custody_pythnet_price_account` | `PublicKey` | · | · | · |
| 14 | `collateral_custody_token_account` | `PublicKey` | · | ✓ | · |
| 15 | `dispensing_custody` | `PublicKey` | · | ✓ | · |
| 16 | `dispensing_custody_doves_price_account` | `PublicKey` | · | · | · |
| 17 | `dispensing_custody_pythnet_price_account` | `PublicKey` | · | · | · |
| 18 | `dispensing_custody_token_account` | `PublicKey` | · | ✓ | · |
| 19 | `token_program` | `PublicKey` | · | · | · |
| 20 | `event_authority` | `PublicKey` | · | · | · |
| 21 | `program` | `PublicKey` | · | · | · |

## Arguments (0)

The `decrease_position_with_internal_swap` instruction takes no arguments.

_No arguments._

## Code examples

Subscribe to `solana.jupiter_perpetuals.decrease_position_with_internal_swap` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.jupiter_perpetuals.decrease_position_with_internal_swap","format":"JSON"}' \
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
        topic="solana.jupiter_perpetuals.decrease_position_with_internal_swap",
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
  { topic: 'solana.jupiter_perpetuals.decrease_position_with_internal_swap', format: 1 /* JSON */ },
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
            topic: "solana.jupiter_perpetuals.decrease_position_with_internal_swap".into(),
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
        Topic:  "solana.jupiter_perpetuals.decrease_position_with_internal_swap",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `jupiter_perpetuals.decrease_position_with_internal_swap` as typed JSON or Protobuf over gRPC in under 50ms.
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

<sub>Reference for the `solana.jupiter_perpetuals.decrease_position_with_internal_swap` stream. Live page: [https://nolimitnodes.com/products/program-streams/jupiter_perpetuals/decrease_position_with_internal_swap](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals/decrease_position_with_internal_swap). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
