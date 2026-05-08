<sub>[home](../../../README.md) · [programs](../../README.md) · [bonkswap_bonkswap](../README.md) · withdraw_shares</sub>

# BonkSwap · `withdraw_shares`

> **Instruction** · `solana.bonkswap_bonkswap.withdraw_shares`

Real-time decoded data for the `withdraw_shares` instruction on the **BonkSwap** Solana program — Community DEX built for the BONK ecosystem. Every time this instruction lands on Solana you receive the full decoded payload — 25 accounts and 1 argument in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `withdraw_shares` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/bonkswap_bonkswap/withdraw_shares) to see live samples.

## Stream details

| | |
|---|---|
| Program | [BonkSwap](../README.md) |
| Program ID | `BSwp6bEBihVLdqJRKGgzjcGLHkcTuzmSo1TQkHepzH8p` |
| Stream type | Instruction |
| Topic | `solana.bonkswap_bonkswap.withdraw_shares` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [BonkSwap withdraw_shares →](https://nolimitnodes.com/products/program-streams/bonkswap_bonkswap/withdraw_shares) |

## Accounts (25)

The `withdraw_shares` instruction takes 25 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `state` | `PublicKey` | · | · | · |
| 1 | `pool` | `PublicKey` | · | ✓ | · |
| 2 | `farm` | `PublicKey` | · | ✓ | · |
| 3 | `provider` | `PublicKey` | · | ✓ | · |
| 4 | `token_x` | `PublicKey` | · | · | · |
| 5 | `token_y` | `PublicKey` | · | · | · |
| 6 | `token_marco` | `PublicKey` | · | ✓ | · |
| 7 | `token_project_first` | `PublicKey` | · | ✓ | · |
| 8 | `token_project_second` | `PublicKey` | · | ✓ | · |
| 9 | `pool_x_account` | `PublicKey` | · | ✓ | · |
| 10 | `pool_y_account` | `PublicKey` | · | ✓ | · |
| 11 | `token_marco_account` | `PublicKey` | · | ✓ | · |
| 12 | `token_project_first_account` | `PublicKey` | · | ✓ | · |
| 13 | `token_project_second_account` | `PublicKey` | · | ✓ | · |
| 14 | `owner_x_account` | `PublicKey` | · | ✓ | · |
| 15 | `owner_y_account` | `PublicKey` | · | ✓ | · |
| 16 | `owner_marco_account` | `PublicKey` | · | ✓ | · |
| 17 | `owner_project_first_account` | `PublicKey` | · | ✓ | · |
| 18 | `owner_project_second_account` | `PublicKey` | · | ✓ | · |
| 19 | `owner` | `PublicKey` | ✓ | ✓ | · |
| 20 | `program_authority` | `PublicKey` | · | · | · |
| 21 | `system_program` | `PublicKey` | · | · | · |
| 22 | `token_program` | `PublicKey` | · | · | · |
| 23 | `associated_token_program` | `PublicKey` | · | · | · |
| 24 | `rent` | `PublicKey` | · | · | · |

## Arguments (1)

The `withdraw_shares` instruction takes 1 argument. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `shares` | `struct { v: u64 }` |

## Code examples

Subscribe to `solana.bonkswap_bonkswap.withdraw_shares` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.bonkswap_bonkswap.withdraw_shares","format":"JSON"}' \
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
        topic="solana.bonkswap_bonkswap.withdraw_shares",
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
  { topic: 'solana.bonkswap_bonkswap.withdraw_shares', format: 1 /* JSON */ },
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
            topic: "solana.bonkswap_bonkswap.withdraw_shares".into(),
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
        Topic:  "solana.bonkswap_bonkswap.withdraw_shares",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `bonkswap_bonkswap.withdraw_shares` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on BonkSwap

- [`create_pool`](./create_pool.md) — `solana.bonkswap_bonkswap.create_pool`
- [`create_provider`](./create_provider.md) — `solana.bonkswap_bonkswap.create_provider`
- [`create_state`](./create_state.md) — `solana.bonkswap_bonkswap.create_state`
- [`add_tokens`](./add_tokens.md) — `solana.bonkswap_bonkswap.add_tokens`
- [`withdraw_buyback`](./withdraw_buyback.md) — `solana.bonkswap_bonkswap.withdraw_buyback`
- [`swap`](./swap.md) — `solana.bonkswap_bonkswap.swap`
- [`withdraw_lp_fee`](./withdraw_lp_fee.md) — `solana.bonkswap_bonkswap.withdraw_lp_fee`
- [`withdraw_project_fee`](./withdraw_project_fee.md) — `solana.bonkswap_bonkswap.withdraw_project_fee`

## Related programs

- [Raydium AMM](../../raydium/README.md) — Solana's original and largest automated market maker
- [Jupiter Swap](../../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool

---

<sub>Reference for the `solana.bonkswap_bonkswap.withdraw_shares` stream. Live page: [https://nolimitnodes.com/products/program-streams/bonkswap_bonkswap/withdraw_shares](https://nolimitnodes.com/products/program-streams/bonkswap_bonkswap/withdraw_shares). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
