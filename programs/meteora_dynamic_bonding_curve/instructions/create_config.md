<sub>[home](../../../README.md) · [programs](../../README.md) · [meteora_dynamic_bonding_curve](../README.md) · create_config</sub>

# Meteora Dynamic Bonding Curve · `create_config`

> **Instruction** · `solana.meteora_dynamic_bonding_curve.create_config`

Real-time decoded data for the `create_config` instruction on the **Meteora Dynamic Bonding Curve** Solana program — Token launches with dynamic bonding curves on Meteora. Every time this instruction lands on Solana you receive the full decoded payload — 8 accounts and 1 argument in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `create_config` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_dynamic_bonding_curve/create_config) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Meteora Dynamic Bonding Curve](../README.md) |
| Program ID | `dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN` |
| Stream type | Instruction |
| Topic | `solana.meteora_dynamic_bonding_curve.create_config` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Meteora Dynamic Bonding Curve create_config →](https://nolimitnodes.com/products/program-streams/meteora_dynamic_bonding_curve/create_config) |

## Accounts (8)

The `create_config` instruction takes 8 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `config` | `PublicKey` | ✓ | ✓ | · |
| 1 | `fee_claimer` | `PublicKey` | · | · | · |
| 2 | `leftover_receiver` | `PublicKey` | · | · | · |
| 3 | `quote_mint` | `PublicKey` | · | · | · |
| 4 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 5 | `system_program` | `PublicKey` | · | · | · |
| 6 | `event_authority` | `PublicKey` | · | · | · |
| 7 | `program` | `PublicKey` | · | · | · |

## Arguments (1)

The `create_config` instruction takes 1 argument. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `config_parameters` | `struct { pool_fees: struct { base_fee: struct { cliff_fee_numerator: u64, first_factor: u16, second_factor: u64, third_factor: u64, base_fee_mode: u8 }, dynamic_fee: Option<struct { bin_step: u16, bin_step_u128: u128, filter_period: u16, decay_period: u16, reduction_factor: u16, max_volatility_accumulator: u32, variable_fee_control: u32 }> }, collect_fee_mode: u8, migration_option: u8, activation_type: u8, token_type: u8, token_decimal: u8, partner_liquidity_percentage: u8, partner_permanent_locked_liquidity_percentage: u8, creator_liquidity_percentage: u8, creator_permanent_locked_liquidity_percentage: u8, migration_quote_threshold: u64, sqrt_start_price: u128, locked_vesting: struct { amount_per_period: u64, cliff_duration_from_migration_time: u64, frequency: u64, number_of_period: u64, cliff_unlock_amount: u64 }, migration_fee_option: u8, token_supply: Option<struct { pre_migration_token_supply: u64, post_migration_token_supply: u64 }>, creator_trading_fee_percentage: u8, token_update_authority: u8, migration_fee: struct { fee_percentage: u8, creator_fee_percentage: u8 }, migrated_pool_fee: struct { collect_fee_mode: u8, dynamic_fee: u8, pool_fee_bps: u16 }, pool_creation_fee: u64, partner_liquidity_vesting_info: struct { vesting_percentage: u8, bps_per_period: u16, number_of_periods: u16, cliff_duration_from_migration_time: u32, frequency: u32 }, creator_liquidity_vesting_info: struct { vesting_percentage: u8, bps_per_period: u16, number_of_periods: u16, cliff_duration_from_migration_time: u32, frequency: u32 }, migrated_pool_base_fee_mode: u8, migrated_pool_market_cap_fee_scheduler_params: struct { number_of_period: u16, sqrt_price_step_bps: u16, scheduler_expiration_duration: u32, reduction_factor: u64 }, enable_first_swap_with_min_fee: bool, compounding_fee_bps: u16, padding: bytes[2], curve: Vec<struct { sqrt_price: u128, liquidity: u128 }> }` |

## Code examples

Subscribe to `solana.meteora_dynamic_bonding_curve.create_config` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.meteora_dynamic_bonding_curve.create_config","format":"JSON"}' \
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
        topic="solana.meteora_dynamic_bonding_curve.create_config",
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
  { topic: 'solana.meteora_dynamic_bonding_curve.create_config', format: 1 /* JSON */ },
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
            topic: "solana.meteora_dynamic_bonding_curve.create_config".into(),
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
        Topic:  "solana.meteora_dynamic_bonding_curve.create_config",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `meteora_dynamic_bonding_curve.create_config` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Meteora Dynamic Bonding Curve

- [`claim_creator_trading_fee`](./claim_creator_trading_fee.md) — `solana.meteora_dynamic_bonding_curve.claim_creator_trading_fee`
- [`claim_partner_pool_creation_fee`](./claim_partner_pool_creation_fee.md) — `solana.meteora_dynamic_bonding_curve.claim_partner_pool_creation_fee`
- [`claim_protocol_fee`](./claim_protocol_fee.md) — `solana.meteora_dynamic_bonding_curve.claim_protocol_fee`
- [`claim_protocol_pool_creation_fee`](./claim_protocol_pool_creation_fee.md) — `solana.meteora_dynamic_bonding_curve.claim_protocol_pool_creation_fee`
- [`claim_trading_fee`](./claim_trading_fee.md) — `solana.meteora_dynamic_bonding_curve.claim_trading_fee`
- [`close_claim_protocol_fee_operator`](./close_claim_protocol_fee_operator.md) — `solana.meteora_dynamic_bonding_curve.close_claim_protocol_fee_operator`
- [`close_operator_account`](./close_operator_account.md) — `solana.meteora_dynamic_bonding_curve.close_operator_account`
- [`create_locker`](./create_locker.md) — `solana.meteora_dynamic_bonding_curve.create_locker`

## Related events on Meteora Dynamic Bonding Curve

- [`evt_claim_creator_trading_fee`](../events/evt_claim_creator_trading_fee.md) — `solana.meteora_dynamic_bonding_curve.evt_claim_creator_trading_fee_event`
- [`evt_claim_pool_creation_fee`](../events/evt_claim_pool_creation_fee.md) — `solana.meteora_dynamic_bonding_curve.evt_claim_pool_creation_fee_event`
- [`evt_claim_protocol_fee`](../events/evt_claim_protocol_fee.md) — `solana.meteora_dynamic_bonding_curve.evt_claim_protocol_fee_event`
- [`evt_claim_protocol_liquidity_migration_fee`](../events/evt_claim_protocol_liquidity_migration_fee.md) — `solana.meteora_dynamic_bonding_curve.evt_claim_protocol_liquidity_migration_fee_event`

## Related programs

- [Meteora DLMM](../../meteora_dlmm/README.md) — Dynamic liquidity with dynamic fees that adapt to volatility
- [PumpFun](../../pump_fun/README.md) — The memecoin launchpad powering Solana's token economy
- [Boop](../../boop_boop/README.md) — Social token launchpad with Meteora-integrated liquidity

---

<sub>Reference for the `solana.meteora_dynamic_bonding_curve.create_config` stream. Live page: [https://nolimitnodes.com/products/program-streams/meteora_dynamic_bonding_curve/create_config](https://nolimitnodes.com/products/program-streams/meteora_dynamic_bonding_curve/create_config). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
