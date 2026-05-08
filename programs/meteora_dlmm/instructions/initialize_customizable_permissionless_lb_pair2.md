<sub>[home](../../../README.md) · [programs](../../README.md) · [meteora_dlmm](../README.md) · initialize_customizable_permissionless_lb_pair2</sub>

# Meteora DLMM · `initialize_customizable_permissionless_lb_pair2`

> **Instruction** · `solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair2`

Real-time decoded data for the `initialize_customizable_permissionless_lb_pair2` instruction on the **Meteora DLMM** Solana program — Dynamic liquidity with dynamic fees that adapt to volatility. Every time this instruction lands on Solana you receive the full decoded payload — 17 accounts and 1 argument in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `initialize_customizable_permissionless_lb_pair2` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_dlmm/initialize_customizable_permissionless_lb_pair2) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Meteora DLMM](../README.md) |
| Program ID | `LBUZKhRxPF3XUpBCjp4YzTKgLccjZhTSDM9YuVaPwxo` |
| Stream type | Instruction |
| Topic | `solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair2` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Meteora DLMM initialize_customizable_permissionless_lb_pair2 →](https://nolimitnodes.com/products/program-streams/meteora_dlmm/initialize_customizable_permissionless_lb_pair2) |

## Accounts (17)

The `initialize_customizable_permissionless_lb_pair2` instruction takes 17 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `lb_pair` | `PublicKey` | · | ✓ | · |
| 1 | `bin_array_bitmap_extension` | `PublicKey` | · | ✓ | ✓ |
| 2 | `token_mint_x` | `PublicKey` | · | · | · |
| 3 | `token_mint_y` | `PublicKey` | · | · | · |
| 4 | `reserve_x` | `PublicKey` | · | ✓ | · |
| 5 | `reserve_y` | `PublicKey` | · | ✓ | · |
| 6 | `oracle` | `PublicKey` | · | ✓ | · |
| 7 | `user_token_x` | `PublicKey` | · | · | · |
| 8 | `funder` | `PublicKey` | ✓ | ✓ | · |
| 9 | `token_badge_x` | `PublicKey` | · | · | ✓ |
| 10 | `token_badge_y` | `PublicKey` | · | · | ✓ |
| 11 | `token_program_x` | `PublicKey` | · | · | · |
| 12 | `token_program_y` | `PublicKey` | · | · | · |
| 13 | `system_program` | `PublicKey` | · | · | · |
| 14 | `user_token_y` | `PublicKey` | · | · | · |
| 15 | `event_authority` | `PublicKey` | · | · | · |
| 16 | `program` | `PublicKey` | · | · | · |

## Arguments (1)

The `initialize_customizable_permissionless_lb_pair2` instruction takes 1 argument. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `params` | `struct { active_id: i32, bin_step: u16, base_factor: u16, activation_type: u8, has_alpha_vault: bool, activation_point: Option<u64>, creator_pool_on_off_control: bool, base_fee_power_factor: u8, function_type: u8, padding: bytes[61] }` |

## Code examples

Subscribe to `solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair2` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair2","format":"JSON"}' \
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
        topic="solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair2",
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
  { topic: 'solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair2', format: 1 /* JSON */ },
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
            topic: "solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair2".into(),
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
        Topic:  "solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair2",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `meteora_dlmm.initialize_customizable_permissionless_lb_pair2` as typed JSON or Protobuf over gRPC in under 50ms.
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

<sub>Reference for the `solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair2` stream. Live page: [https://nolimitnodes.com/products/program-streams/meteora_dlmm/initialize_customizable_permissionless_lb_pair2](https://nolimitnodes.com/products/program-streams/meteora_dlmm/initialize_customizable_permissionless_lb_pair2). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
