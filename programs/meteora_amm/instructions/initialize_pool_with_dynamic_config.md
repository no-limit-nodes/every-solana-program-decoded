<sub>[home](../../../README.md) · [programs](../../README.md) · [meteora_amm](../README.md) · initialize_pool_with_dynamic_config</sub>

# Meteora AMM · `initialize_pool_with_dynamic_config`

> **Instruction** · `solana.meteora_amm.initialize_pool_with_dynamic_config`

Real-time decoded data for the `initialize_pool_with_dynamic_config` instruction on the **Meteora AMM** Solana program — Meteora's automated market maker with multi-pool architecture. Every time this instruction lands on Solana you receive the full decoded payload — 21 accounts and 1 argument in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `initialize_pool_with_dynamic_config` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_amm/initialize_pool_with_dynamic_config) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Meteora AMM](../README.md) |
| Program ID | `cpamdpZCGKUy5JxQXB4dcpGPiikHawvSWAd6mEn1sGG` |
| Stream type | Instruction |
| Topic | `solana.meteora_amm.initialize_pool_with_dynamic_config` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Meteora AMM initialize_pool_with_dynamic_config →](https://nolimitnodes.com/products/program-streams/meteora_amm/initialize_pool_with_dynamic_config) |

## Accounts (21)

The `initialize_pool_with_dynamic_config` instruction takes 21 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `creator` | `PublicKey` | · | · | · |
| 1 | `position_nft_mint` | `PublicKey` | ✓ | ✓ | · |
| 2 | `position_nft_account` | `PublicKey` | · | ✓ | · |
| 3 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 4 | `pool_creator_authority` | `PublicKey` | ✓ | · | · |
| 5 | `config` | `PublicKey` | · | · | · |
| 6 | `pool_authority` | `PublicKey` | · | · | · |
| 7 | `pool` | `PublicKey` | · | ✓ | · |
| 8 | `position` | `PublicKey` | · | ✓ | · |
| 9 | `token_a_mint` | `PublicKey` | · | · | · |
| 10 | `token_b_mint` | `PublicKey` | · | · | · |
| 11 | `token_a_vault` | `PublicKey` | · | ✓ | · |
| 12 | `token_b_vault` | `PublicKey` | · | ✓ | · |
| 13 | `payer_token_a` | `PublicKey` | · | ✓ | · |
| 14 | `payer_token_b` | `PublicKey` | · | ✓ | · |
| 15 | `token_a_program` | `PublicKey` | · | · | · |
| 16 | `token_b_program` | `PublicKey` | · | · | · |
| 17 | `token2022_program` | `PublicKey` | · | · | · |
| 18 | `system_program` | `PublicKey` | · | · | · |
| 19 | `event_authority` | `PublicKey` | · | · | · |
| 20 | `program` | `PublicKey` | · | · | · |

## Arguments (1)

The `initialize_pool_with_dynamic_config` instruction takes 1 argument. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `params` | `struct { pool_fees: struct { base_fee: struct { data: bytes[27] }, compounding_fee_bps: u16, padding: u8, dynamic_fee: Option<struct { bin_step: u16, bin_step_u128: u128, filter_period: u16, decay_period: u16, reduction_factor: u16, max_volatility_accumulator: u32, variable_fee_control: u32 }> }, sqrt_min_price: u128, sqrt_max_price: u128, has_alpha_vault: bool, liquidity: u128, sqrt_price: u128, activation_type: u8, collect_fee_mode: u8, activation_point: Option<u64> }` |

## Code examples

Subscribe to `solana.meteora_amm.initialize_pool_with_dynamic_config` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.meteora_amm.initialize_pool_with_dynamic_config","format":"JSON"}' \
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
        topic="solana.meteora_amm.initialize_pool_with_dynamic_config",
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
  { topic: 'solana.meteora_amm.initialize_pool_with_dynamic_config', format: 1 /* JSON */ },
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
            topic: "solana.meteora_amm.initialize_pool_with_dynamic_config".into(),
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
        Topic:  "solana.meteora_amm.initialize_pool_with_dynamic_config",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `meteora_amm.initialize_pool_with_dynamic_config` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Meteora AMM

- [`add_liquidity`](./add_liquidity.md) — `solana.meteora_amm.add_liquidity`
- [`claim_position_fee`](./claim_position_fee.md) — `solana.meteora_amm.claim_position_fee`
- [`claim_protocol_fee`](./claim_protocol_fee.md) — `solana.meteora_amm.claim_protocol_fee`
- [`claim_reward`](./claim_reward.md) — `solana.meteora_amm.claim_reward`
- [`close_config`](./close_config.md) — `solana.meteora_amm.close_config`
- [`close_operator_account`](./close_operator_account.md) — `solana.meteora_amm.close_operator_account`
- [`close_position`](./close_position.md) — `solana.meteora_amm.close_position`
- [`close_token_badge`](./close_token_badge.md) — `solana.meteora_amm.close_token_badge`

## Related events on Meteora AMM

- [`evt_claim_position_fee`](../events/evt_claim_position_fee.md) — `solana.meteora_amm.evt_claim_position_fee_event`
- [`evt_claim_protocol_fee`](../events/evt_claim_protocol_fee.md) — `solana.meteora_amm.evt_claim_protocol_fee_event`
- [`evt_claim_reward`](../events/evt_claim_reward.md) — `solana.meteora_amm.evt_claim_reward_event`
- [`evt_close_config`](../events/evt_close_config.md) — `solana.meteora_amm.evt_close_config_event`

## Related programs

- [Meteora DLMM](../../meteora_dlmm/README.md) — Dynamic liquidity with dynamic fees that adapt to volatility
- [Meteora Pools](../../meteora_pools/README.md) — Standard constant product pools on Meteora
- [Meteora Vault](../../meteora_vault/README.md) — Yield vaults and strategy management on Meteora

---

<sub>Reference for the `solana.meteora_amm.initialize_pool_with_dynamic_config` stream. Live page: [https://nolimitnodes.com/products/program-streams/meteora_amm/initialize_pool_with_dynamic_config](https://nolimitnodes.com/products/program-streams/meteora_amm/initialize_pool_with_dynamic_config). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
