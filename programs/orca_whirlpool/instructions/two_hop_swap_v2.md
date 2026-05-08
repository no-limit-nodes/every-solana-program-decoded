<sub>[home](../../../README.md) · [programs](../../README.md) · [orca_whirlpool](../README.md) · two_hop_swap_v2</sub>

# Orca Whirlpool · `two_hop_swap_v2`

> **Instruction** · `solana.orca_whirlpool.two_hop_swap_v2`

Real-time decoded data for the `two_hop_swap_v2` instruction on the **Orca Whirlpool** Solana program — The concentrated liquidity DEX for Solana's biggest pairs. Every time this instruction lands on Solana you receive the full decoded payload — 25 accounts and 8 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `two_hop_swap_v2` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/orca_whirlpool/two_hop_swap_v2) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Orca Whirlpool](../README.md) |
| Program ID | `whirLbMiicVdio4qvUfM5KAg6Ct8VwpYzGff3uctyCc` |
| Stream type | Instruction |
| Topic | `solana.orca_whirlpool.two_hop_swap_v2` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Orca Whirlpool two_hop_swap_v2 →](https://nolimitnodes.com/products/program-streams/orca_whirlpool/two_hop_swap_v2) |

## Accounts (25)

The `two_hop_swap_v2` instruction takes 25 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `whirlpool_one` | `PublicKey` | · | ✓ | · |
| 1 | `whirlpool_two` | `PublicKey` | · | ✓ | · |
| 2 | `token_mint_input` | `PublicKey` | · | · | · |
| 3 | `token_mint_intermediate` | `PublicKey` | · | · | · |
| 4 | `token_mint_output` | `PublicKey` | · | · | · |
| 5 | `token_program_input` | `PublicKey` | · | · | · |
| 6 | `token_program_intermediate` | `PublicKey` | · | · | · |
| 7 | `token_program_output` | `PublicKey` | · | · | · |
| 8 | `token_owner_account_input` | `PublicKey` | · | ✓ | · |
| 9 | `token_vault_one_input` | `PublicKey` | · | ✓ | · |
| 10 | `token_vault_one_intermediate` | `PublicKey` | · | ✓ | · |
| 11 | `token_vault_two_intermediate` | `PublicKey` | · | ✓ | · |
| 12 | `token_vault_two_output` | `PublicKey` | · | ✓ | · |
| 13 | `token_owner_account_output` | `PublicKey` | · | ✓ | · |
| 14 | `token_authority` | `PublicKey` | ✓ | · | · |
| 15 | `tick_array_one0` | `PublicKey` | · | ✓ | · |
| 16 | `tick_array_one1` | `PublicKey` | · | ✓ | · |
| 17 | `tick_array_one2` | `PublicKey` | · | ✓ | · |
| 18 | `tick_array_two0` | `PublicKey` | · | ✓ | · |
| 19 | `tick_array_two1` | `PublicKey` | · | ✓ | · |
| 20 | `tick_array_two2` | `PublicKey` | · | ✓ | · |
| 21 | `oracle_one` | `PublicKey` | · | ✓ | · |
| 22 | `oracle_two` | `PublicKey` | · | ✓ | · |
| 23 | `memo_program` | `PublicKey` | · | · | · |
| 24 | `whirlpool_program` | `PublicKey` | · | · | · |

## Arguments (8)

The `two_hop_swap_v2` instruction takes 8 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `amount` | `u64` |
| `other_amount_threshold` | `u64` |
| `amount_specified_is_input` | `bool` |
| `a_to_b_one` | `bool` |
| `a_to_b_two` | `bool` |
| `sqrt_price_limit_one` | `u128` |
| `sqrt_price_limit_two` | `u128` |
| `remaining_accounts_info` | `Option<struct { slices: Vec<struct { accounts_type: enum(transferHookA, transferHookB, transferHookReward, transferHookInput, transferHookIntermediate, transferHookOutput, supplementalTickArrays, supplementalTickArraysOne, ...), length: u8 }> }>` |

## Code examples

Subscribe to `solana.orca_whirlpool.two_hop_swap_v2` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.orca_whirlpool.two_hop_swap_v2","format":"JSON"}' \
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
        topic="solana.orca_whirlpool.two_hop_swap_v2",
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
  { topic: 'solana.orca_whirlpool.two_hop_swap_v2', format: 1 /* JSON */ },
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
            topic: "solana.orca_whirlpool.two_hop_swap_v2".into(),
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
        Topic:  "solana.orca_whirlpool.two_hop_swap_v2",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `orca_whirlpool.two_hop_swap_v2` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Orca Whirlpool

- [`close_bundled_position`](./close_bundled_position.md) — `solana.orca_whirlpool.close_bundled_position`
- [`close_position`](./close_position.md) — `solana.orca_whirlpool.close_position`
- [`close_position_with_token_extensions`](./close_position_with_token_extensions.md) — `solana.orca_whirlpool.close_position_with_token_extensions`
- [`collect_fees`](./collect_fees.md) — `solana.orca_whirlpool.collect_fees`
- [`collect_fees_v2`](./collect_fees_v2.md) — `solana.orca_whirlpool.collect_fees_v2`
- [`collect_protocol_fees`](./collect_protocol_fees.md) — `solana.orca_whirlpool.collect_protocol_fees`
- [`collect_protocol_fees_v2`](./collect_protocol_fees_v2.md) — `solana.orca_whirlpool.collect_protocol_fees_v2`
- [`collect_reward`](./collect_reward.md) — `solana.orca_whirlpool.collect_reward`

## Related events on Orca Whirlpool

- [`liquidity_decreased`](../events/liquidity_decreased.md) — `solana.orca_whirlpool.liquidity_decreased_event`
- [`liquidity_increased`](../events/liquidity_increased.md) — `solana.orca_whirlpool.liquidity_increased_event`
- [`liquidity_repositioned`](../events/liquidity_repositioned.md) — `solana.orca_whirlpool.liquidity_repositioned_event`
- [`pool_initialized`](../events/pool_initialized.md) — `solana.orca_whirlpool.pool_initialized_event`

## Related programs

- [Raydium CLMM](../../raydium_clmm/README.md) — Raydium's concentrated liquidity for capital-efficient trading
- [Meteora DLMM](../../meteora_dlmm/README.md) — Dynamic liquidity with dynamic fees that adapt to volatility
- [Jupiter Swap](../../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool

---

<sub>Reference for the `solana.orca_whirlpool.two_hop_swap_v2` stream. Live page: [https://nolimitnodes.com/products/program-streams/orca_whirlpool/two_hop_swap_v2](https://nolimitnodes.com/products/program-streams/orca_whirlpool/two_hop_swap_v2). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
