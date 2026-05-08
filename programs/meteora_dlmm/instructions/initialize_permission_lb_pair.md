<sub>[home](../../../README.md) · [programs](../../README.md) · [meteora_dlmm](../README.md) · initialize_permission_lb_pair</sub>

# Meteora DLMM · `initialize_permission_lb_pair`

> **Instruction** · `solana.meteora_dlmm.initialize_permission_lb_pair`

Real-time decoded data for the `initialize_permission_lb_pair` instruction on the **Meteora DLMM** Solana program — Dynamic liquidity with dynamic fees that adapt to volatility. Every time this instruction lands on Solana you receive the full decoded payload — 18 accounts and 6 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `initialize_permission_lb_pair` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_dlmm/initialize_permission_lb_pair) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Meteora DLMM](../README.md) |
| Program ID | `LBUZKhRxPF3XUpBCjp4YzTKgLccjZhTSDM9YuVaPwxo` |
| Stream type | Instruction |
| Topic | `solana.meteora_dlmm.initialize_permission_lb_pair` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Meteora DLMM initialize_permission_lb_pair →](https://nolimitnodes.com/products/program-streams/meteora_dlmm/initialize_permission_lb_pair) |

## Accounts (18)

The `initialize_permission_lb_pair` instruction takes 18 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `base` | `PublicKey` | ✓ | · | · |
| 1 | `lb_pair` | `PublicKey` | · | ✓ | · |
| 2 | `bin_array_bitmap_extension` | `PublicKey` | · | ✓ | ✓ |
| 3 | `token_mint_x` | `PublicKey` | · | · | · |
| 4 | `token_mint_y` | `PublicKey` | · | · | · |
| 5 | `reserve_x` | `PublicKey` | · | ✓ | · |
| 6 | `reserve_y` | `PublicKey` | · | ✓ | · |
| 7 | `oracle` | `PublicKey` | · | ✓ | · |
| 8 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 9 | `operator` | `PublicKey` | · | · | · |
| 10 | `signer` | `PublicKey` | ✓ | · | · |
| 11 | `token_badge_x` | `PublicKey` | · | · | ✓ |
| 12 | `token_badge_y` | `PublicKey` | · | · | ✓ |
| 13 | `token_program_x` | `PublicKey` | · | · | · |
| 14 | `token_program_y` | `PublicKey` | · | · | · |
| 15 | `system_program` | `PublicKey` | · | · | · |
| 16 | `event_authority` | `PublicKey` | · | · | · |
| 17 | `program` | `PublicKey` | · | · | · |

## Arguments (6)

The `initialize_permission_lb_pair` instruction takes 6 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `active_id` | `i32` |
| `bin_step` | `u16` |
| `base_factor` | `u16` |
| `base_fee_power_factor` | `u8` |
| `activation_type` | `u8` |
| `protocol_share` | `u16` |

## Code examples

Subscribe to `solana.meteora_dlmm.initialize_permission_lb_pair` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.meteora_dlmm.initialize_permission_lb_pair","format":"JSON"}' \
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
        topic="solana.meteora_dlmm.initialize_permission_lb_pair",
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
  { topic: 'solana.meteora_dlmm.initialize_permission_lb_pair', format: 1 /* JSON */ },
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
            topic: "solana.meteora_dlmm.initialize_permission_lb_pair".into(),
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
        Topic:  "solana.meteora_dlmm.initialize_permission_lb_pair",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `meteora_dlmm.initialize_permission_lb_pair` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Meteora DLMM

- [`add_liquidity`](./add_liquidity.md) — `solana.meteora_dlmm.add_liquidity`
- [`add_liquidity2`](./add_liquidity2.md) — `solana.meteora_dlmm.add_liquidity2`
- [`add_liquidity_by_strategy`](./add_liquidity_by_strategy.md) — `solana.meteora_dlmm.add_liquidity_by_strategy`
- [`add_liquidity_by_strategy2`](./add_liquidity_by_strategy2.md) — `solana.meteora_dlmm.add_liquidity_by_strategy2`
- [`add_liquidity_by_strategy_one_side`](./add_liquidity_by_strategy_one_side.md) — `solana.meteora_dlmm.add_liquidity_by_strategy_one_side`
- [`add_liquidity_by_weight`](./add_liquidity_by_weight.md) — `solana.meteora_dlmm.add_liquidity_by_weight`
- [`add_liquidity_one_side`](./add_liquidity_one_side.md) — `solana.meteora_dlmm.add_liquidity_one_side`
- [`add_liquidity_one_side_precise`](./add_liquidity_one_side_precise.md) — `solana.meteora_dlmm.add_liquidity_one_side_precise`

## Related events on Meteora DLMM

- [`add_liquidity`](../events/add_liquidity.md) — `solana.meteora_dlmm.add_liquidity_event`
- [`claim_fee`](../events/claim_fee.md) — `solana.meteora_dlmm.claim_fee_event`
- [`claim_fee2`](../events/claim_fee2.md) — `solana.meteora_dlmm.claim_fee2_event`
- [`claim_reward`](../events/claim_reward.md) — `solana.meteora_dlmm.claim_reward_event`

## Related programs

- [Meteora Pools](../../meteora_pools/README.md) — Standard constant product pools on Meteora
- [Meteora AMM](../../meteora_amm/README.md) — Meteora's automated market maker with multi-pool architecture
- [Meteora Vault](../../meteora_vault/README.md) — Yield vaults and strategy management on Meteora

---

<sub>Reference for the `solana.meteora_dlmm.initialize_permission_lb_pair` stream. Live page: [https://nolimitnodes.com/products/program-streams/meteora_dlmm/initialize_permission_lb_pair](https://nolimitnodes.com/products/program-streams/meteora_dlmm/initialize_permission_lb_pair). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
