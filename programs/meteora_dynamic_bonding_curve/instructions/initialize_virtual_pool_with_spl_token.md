<sub>[home](../../../README.md) · [programs](../../README.md) · [meteora_dynamic_bonding_curve](../README.md) · initialize_virtual_pool_with_spl_token</sub>

# Meteora Dynamic Bonding Curve · `initialize_virtual_pool_with_spl_token`

> **Instruction** · `solana.meteora_dynamic_bonding_curve.initialize_virtual_pool_with_spl_token`

Real-time decoded data for the `initialize_virtual_pool_with_spl_token` instruction on the **Meteora Dynamic Bonding Curve** Solana program — Token launches with dynamic bonding curves on Meteora. Every time this instruction lands on Solana you receive the full decoded payload — 16 accounts and 1 argument in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `initialize_virtual_pool_with_spl_token` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_dynamic_bonding_curve/initialize_virtual_pool_with_spl_token) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Meteora Dynamic Bonding Curve](../README.md) |
| Program ID | `dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN` |
| Stream type | Instruction |
| Topic | `solana.meteora_dynamic_bonding_curve.initialize_virtual_pool_with_spl_token` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Meteora Dynamic Bonding Curve initialize_virtual_pool_with_spl_token →](https://nolimitnodes.com/products/program-streams/meteora_dynamic_bonding_curve/initialize_virtual_pool_with_spl_token) |

## Accounts (16)

The `initialize_virtual_pool_with_spl_token` instruction takes 16 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `config` | `PublicKey` | · | · | · |
| 1 | `pool_authority` | `PublicKey` | · | · | · |
| 2 | `creator` | `PublicKey` | ✓ | · | · |
| 3 | `base_mint` | `PublicKey` | ✓ | ✓ | · |
| 4 | `quote_mint` | `PublicKey` | · | · | · |
| 5 | `pool` | `PublicKey` | · | ✓ | · |
| 6 | `base_vault` | `PublicKey` | · | ✓ | · |
| 7 | `quote_vault` | `PublicKey` | · | ✓ | · |
| 8 | `mint_metadata` | `PublicKey` | · | ✓ | · |
| 9 | `metadata_program` | `PublicKey` | · | · | · |
| 10 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 11 | `token_quote_program` | `PublicKey` | · | · | · |
| 12 | `token_program` | `PublicKey` | · | · | · |
| 13 | `system_program` | `PublicKey` | · | · | · |
| 14 | `event_authority` | `PublicKey` | · | · | · |
| 15 | `program` | `PublicKey` | · | · | · |

## Arguments (1)

The `initialize_virtual_pool_with_spl_token` instruction takes 1 argument. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `params` | `struct { name: String, symbol: String, uri: String }` |

## Code examples

Subscribe to `solana.meteora_dynamic_bonding_curve.initialize_virtual_pool_with_spl_token` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.meteora_dynamic_bonding_curve.initialize_virtual_pool_with_spl_token","format":"JSON"}' \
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
        topic="solana.meteora_dynamic_bonding_curve.initialize_virtual_pool_with_spl_token",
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
  { topic: 'solana.meteora_dynamic_bonding_curve.initialize_virtual_pool_with_spl_token', format: 1 /* JSON */ },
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
            topic: "solana.meteora_dynamic_bonding_curve.initialize_virtual_pool_with_spl_token".into(),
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
        Topic:  "solana.meteora_dynamic_bonding_curve.initialize_virtual_pool_with_spl_token",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `meteora_dynamic_bonding_curve.initialize_virtual_pool_with_spl_token` as typed JSON or Protobuf over gRPC in under 50ms.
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
- [`create_config`](./create_config.md) — `solana.meteora_dynamic_bonding_curve.create_config`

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

<sub>Reference for the `solana.meteora_dynamic_bonding_curve.initialize_virtual_pool_with_spl_token` stream. Live page: [https://nolimitnodes.com/products/program-streams/meteora_dynamic_bonding_curve/initialize_virtual_pool_with_spl_token](https://nolimitnodes.com/products/program-streams/meteora_dynamic_bonding_curve/initialize_virtual_pool_with_spl_token). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
