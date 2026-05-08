<sub>[home](../../../README.md) · [programs](../../README.md) · [boop_boop](../README.md) · split_post_graduation_trading_fees</sub>

# Boop · `split_post_graduation_trading_fees`

> **Instruction** · `solana.boop_boop.split_post_graduation_trading_fees`

Real-time decoded data for the `split_post_graduation_trading_fees` instruction on the **Boop** Solana program — Social token launchpad with Meteora-integrated liquidity. Every time this instruction lands on Solana you receive the full decoded payload — 24 accounts in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `split_post_graduation_trading_fees` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/boop_boop/split_post_graduation_trading_fees) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Boop](../README.md) |
| Program ID | `boop8hVGQGqehUK2iVEMEnMrL5RbjywRzHKBmBE7ry4` |
| Stream type | Instruction |
| Topic | `solana.boop_boop.split_post_graduation_trading_fees` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Boop split_post_graduation_trading_fees →](https://nolimitnodes.com/products/program-streams/boop_boop/split_post_graduation_trading_fees) |

## Accounts (24)

The `split_post_graduation_trading_fees` instruction takes 24 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `operator` | `PublicKey` | ✓ | ✓ | · |
| 1 | `mint` | `PublicKey` | · | · | · |
| 2 | `wsol` | `PublicKey` | · | · | · |
| 3 | `config` | `PublicKey` | · | · | · |
| 4 | `vault_authority` | `PublicKey` | · | · | · |
| 5 | `bonding_curve` | `PublicKey` | · | ✓ | · |
| 6 | `trading_fees_vault` | `PublicKey` | · | ✓ | · |
| 7 | `fee_splitter_program` | `PublicKey` | · | · | · |
| 8 | `system_program` | `PublicKey` | · | · | · |
| 9 | `token_program` | `PublicKey` | · | · | · |
| 10 | `associated_token_program` | `PublicKey` | · | · | · |
| 11 | `fee_splitter_config` | `PublicKey` | · | · | · |
| 12 | `fee_splitter_creator_vault` | `PublicKey` | · | ✓ | · |
| 13 | `fee_splitter_vault_authority` | `PublicKey` | · | ✓ | · |
| 14 | `fee_splitter_creator_vault_authority` | `PublicKey` | · | ✓ | · |
| 15 | `fee_splitter_staking_mint` | `PublicKey` | · | · | · |
| 16 | `fee_splitter_wsol_vault` | `PublicKey` | · | ✓ | · |
| 17 | `fee_splitter_creator_vault_authority_wsol_vault` | `PublicKey` | · | ✓ | · |
| 18 | `fee_splitter_treasury_wsol_vault` | `PublicKey` | · | ✓ | · |
| 19 | `fee_splitter_team_wsol_vault` | `PublicKey` | · | ✓ | · |
| 20 | `fee_splitter_reward_pool` | `PublicKey` | · | ✓ | · |
| 21 | `fee_splitter_reward_pool_staking_vault` | `PublicKey` | · | ✓ | · |
| 22 | `fee_splitter_reward_pool_reward_vault` | `PublicKey` | · | ✓ | · |
| 23 | `fee_splitter_reward_pool_program` | `PublicKey` | · | · | · |

## Arguments (0)

The `split_post_graduation_trading_fees` instruction takes no arguments.

_No arguments._

## Code examples

Subscribe to `solana.boop_boop.split_post_graduation_trading_fees` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.boop_boop.split_post_graduation_trading_fees","format":"JSON"}' \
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
        topic="solana.boop_boop.split_post_graduation_trading_fees",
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
  { topic: 'solana.boop_boop.split_post_graduation_trading_fees', format: 1 /* JSON */ },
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
            topic: "solana.boop_boop.split_post_graduation_trading_fees".into(),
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
        Topic:  "solana.boop_boop.split_post_graduation_trading_fees",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `boop_boop.split_post_graduation_trading_fees` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Boop

- [`add_operators`](./add_operators.md) — `solana.boop_boop.add_operators`
- [`buy_token`](./buy_token.md) — `solana.boop_boop.buy_token`
- [`cancel_authority_transfer`](./cancel_authority_transfer.md) — `solana.boop_boop.cancel_authority_transfer`
- [`close_bonding_curve_vault`](./close_bonding_curve_vault.md) — `solana.boop_boop.close_bonding_curve_vault`
- [`collect_meteora_trading_fees`](./collect_meteora_trading_fees.md) — `solana.boop_boop.collect_meteora_trading_fees`
- [`collect_meteora_trading_fees_v2`](./collect_meteora_trading_fees_v2.md) — `solana.boop_boop.collect_meteora_trading_fees_v2`
- [`collect_trading_fees`](./collect_trading_fees.md) — `solana.boop_boop.collect_trading_fees`
- [`collect_trading_fees_v2`](./collect_trading_fees_v2.md) — `solana.boop_boop.collect_trading_fees_v2`

## Related events on Boop

- [`authority_transfer_cancelled_event`](../events/authority_transfer_cancelled_event.md) — `solana.boop_boop.authority_transfer_cancelled_event`
- [`authority_transfer_completed_event`](../events/authority_transfer_completed_event.md) — `solana.boop_boop.authority_transfer_completed_event`
- [`authority_transfer_initiated_event`](../events/authority_transfer_initiated_event.md) — `solana.boop_boop.authority_transfer_initiated_event`
- [`bonding_curve_deployed_event`](../events/bonding_curve_deployed_event.md) — `solana.boop_boop.bonding_curve_deployed_event`

## Related programs

- [PumpFun](../../pump_fun/README.md) — The memecoin launchpad powering Solana's token economy
- [Meteora DLMM](../../meteora_dlmm/README.md) — Dynamic liquidity with dynamic fees that adapt to volatility
- [Meteora Dynamic Bonding Curve](../../meteora_dynamic_bonding_curve/README.md) — Token launches with dynamic bonding curves on Meteora

---

<sub>Reference for the `solana.boop_boop.split_post_graduation_trading_fees` stream. Live page: [https://nolimitnodes.com/products/program-streams/boop_boop/split_post_graduation_trading_fees](https://nolimitnodes.com/products/program-streams/boop_boop/split_post_graduation_trading_fees). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
