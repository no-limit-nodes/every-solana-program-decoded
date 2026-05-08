<sub>[home](../../../README.md) · [programs](../../README.md) · [pump_swaps](../README.md) · buy_exact_quote_in</sub>

# PumpSwap · `buy_exact_quote_in`

> **Instruction** · `solana.pump_swaps.buy_exact_quote_in`

Real-time decoded data for the `buy_exact_quote_in` instruction on the **PumpSwap** Solana program — The AMM where graduated PumpFun tokens trade. Every time this instruction lands on Solana you receive the full decoded payload — 23 accounts and 3 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `buy_exact_quote_in` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/pump_swaps/buy_exact_quote_in) to see live samples.

## Stream details

| | |
|---|---|
| Program | [PumpSwap](../README.md) |
| Program ID | `pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA` |
| Stream type | Instruction |
| Topic | `solana.pump_swaps.buy_exact_quote_in` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [PumpSwap buy_exact_quote_in →](https://nolimitnodes.com/products/program-streams/pump_swaps/buy_exact_quote_in) |

## Accounts (23)

The `buy_exact_quote_in` instruction takes 23 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `pool` | `PublicKey` | · | ✓ | · |
| 1 | `user` | `PublicKey` | ✓ | ✓ | · |
| 2 | `global_config` | `PublicKey` | · | · | · |
| 3 | `base_mint` | `PublicKey` | · | · | · |
| 4 | `quote_mint` | `PublicKey` | · | · | · |
| 5 | `user_base_token_account` | `PublicKey` | · | ✓ | · |
| 6 | `user_quote_token_account` | `PublicKey` | · | ✓ | · |
| 7 | `pool_base_token_account` | `PublicKey` | · | ✓ | · |
| 8 | `pool_quote_token_account` | `PublicKey` | · | ✓ | · |
| 9 | `protocol_fee_recipient` | `PublicKey` | · | · | · |
| 10 | `protocol_fee_recipient_token_account` | `PublicKey` | · | ✓ | · |
| 11 | `base_token_program` | `PublicKey` | · | · | · |
| 12 | `quote_token_program` | `PublicKey` | · | · | · |
| 13 | `system_program` | `PublicKey` | · | · | · |
| 14 | `associated_token_program` | `PublicKey` | · | · | · |
| 15 | `event_authority` | `PublicKey` | · | · | · |
| 16 | `program` | `PublicKey` | · | · | · |
| 17 | `coin_creator_vault_ata` | `PublicKey` | · | ✓ | · |
| 18 | `coin_creator_vault_authority` | `PublicKey` | · | · | · |
| 19 | `global_volume_accumulator` | `PublicKey` | · | · | · |
| 20 | `user_volume_accumulator` | `PublicKey` | · | ✓ | · |
| 21 | `fee_config` | `PublicKey` | · | · | · |
| 22 | `fee_program` | `PublicKey` | · | · | · |

## Arguments (3)

The `buy_exact_quote_in` instruction takes 3 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `spendable_quote_in` | `u64` |
| `min_base_amount_out` | `u64` |
| `track_volume` | `bool` |

## Code examples

Subscribe to `solana.pump_swaps.buy_exact_quote_in` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.pump_swaps.buy_exact_quote_in","format":"JSON"}' \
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
        topic="solana.pump_swaps.buy_exact_quote_in",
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
  { topic: 'solana.pump_swaps.buy_exact_quote_in', format: 1 /* JSON */ },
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
            topic: "solana.pump_swaps.buy_exact_quote_in".into(),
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
        Topic:  "solana.pump_swaps.buy_exact_quote_in",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `pump_swaps.buy_exact_quote_in` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on PumpSwap

- [`admin_set_coin_creator`](./admin_set_coin_creator.md) — `solana.pump_swaps.admin_set_coin_creator`
- [`admin_update_token_incentives`](./admin_update_token_incentives.md) — `solana.pump_swaps.admin_update_token_incentives`
- [`buy`](./buy.md) — `solana.pump_swaps.buy`
- [`claim_cashback`](./claim_cashback.md) — `solana.pump_swaps.claim_cashback`
- [`claim_token_incentives`](./claim_token_incentives.md) — `solana.pump_swaps.claim_token_incentives`
- [`close_user_volume_accumulator`](./close_user_volume_accumulator.md) — `solana.pump_swaps.close_user_volume_accumulator`
- [`collect_coin_creator_fee`](./collect_coin_creator_fee.md) — `solana.pump_swaps.collect_coin_creator_fee`
- [`create_config`](./create_config.md) — `solana.pump_swaps.create_config`

## Related events on PumpSwap

- [`admin_set_coin_creator_event`](../events/admin_set_coin_creator_event.md) — `solana.pump_swaps.admin_set_coin_creator_event`
- [`admin_update_token_incentives_event`](../events/admin_update_token_incentives_event.md) — `solana.pump_swaps.admin_update_token_incentives_event`
- [`buy_event`](../events/buy_event.md) — `solana.pump_swaps.buy_event`
- [`claim_cashback_event`](../events/claim_cashback_event.md) — `solana.pump_swaps.claim_cashback_event`

## Related programs

- [PumpFun](../../pump_fun/README.md) — The memecoin launchpad powering Solana's token economy
- [PumpFees](../../pump_fees/README.md) — Fee distribution and revenue tracking for the PumpFun ecosystem
- [Raydium AMM](../../raydium/README.md) — Solana's original and largest automated market maker

---

<sub>Reference for the `solana.pump_swaps.buy_exact_quote_in` stream. Live page: [https://nolimitnodes.com/products/program-streams/pump_swaps/buy_exact_quote_in](https://nolimitnodes.com/products/program-streams/pump_swaps/buy_exact_quote_in). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
