<sub>[home](../../../README.md) · [programs](../../README.md) · [virtuals](../README.md) · initialize_meteora_accounts</sub>

# Virtuals · `initialize_meteora_accounts`

> **Instruction** · `solana.virtuals.initialize_meteora_accounts`

Real-time decoded data for the `initialize_meteora_accounts` instruction on the **Virtuals** Solana program — AI agent token launchpad on Solana. Every time this instruction lands on Solana you receive the full decoded payload — 36 accounts in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `initialize_meteora_accounts` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/virtuals/initialize_meteora_accounts) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Virtuals](../README.md) |
| Program ID | `5U3EU2ubXtK84QcRjWVmYt9RaDyA8gKxdUrPFXmZyaki` |
| Stream type | Instruction |
| Topic | `solana.virtuals.initialize_meteora_accounts` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Virtuals initialize_meteora_accounts →](https://nolimitnodes.com/products/program-streams/virtuals/initialize_meteora_accounts) |

## Accounts (36)

The `initialize_meteora_accounts` instruction takes 36 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `vpool` | `PublicKey` | · | ✓ | · |
| 1 | `meteora_deployer` | `PublicKey` | · | ✓ | · |
| 2 | `meteora_deployer_virtuals_ata` | `PublicKey` | · | ✓ | · |
| 3 | `meteora_deployer_token_ata` | `PublicKey` | · | ✓ | · |
| 4 | `vpool_virtuals_ata` | `PublicKey` | · | ✓ | · |
| 5 | `vpool_token_ata` | `PublicKey` | · | ✓ | · |
| 6 | `lock_escrow` | `PublicKey` | · | ✓ | · |
| 7 | `escrow_vault` | `PublicKey` | · | ✓ | · |
| 8 | `pool` | `PublicKey` | · | ✓ | · |
| 9 | `config` | `PublicKey` | · | · | · |
| 10 | `lp_mint` | `PublicKey` | · | ✓ | · |
| 11 | `virtuals_mint` | `PublicKey` | · | · | · |
| 12 | `token_mint` | `PublicKey` | · | · | · |
| 13 | `virtuals_vault` | `PublicKey` | · | ✓ | · |
| 14 | `token_vault` | `PublicKey` | · | ✓ | · |
| 15 | `virtuals_token_vault` | `PublicKey` | · | ✓ | · |
| 16 | `token_token_vault` | `PublicKey` | · | ✓ | · |
| 17 | `virtuals_vault_lp_mint` | `PublicKey` | · | ✓ | · |
| 18 | `token_vault_lp_mint` | `PublicKey` | · | ✓ | · |
| 19 | `virtuals_vault_lp` | `PublicKey` | · | ✓ | · |
| 20 | `token_vault_lp` | `PublicKey` | · | ✓ | · |
| 21 | `pool_virtuals_ata` | `PublicKey` | · | ✓ | · |
| 22 | `pool_token_ata` | `PublicKey` | · | ✓ | · |
| 23 | `meteora_deployer_pool_lp` | `PublicKey` | · | ✓ | · |
| 24 | `protocol_virtuals_fee` | `PublicKey` | · | ✓ | · |
| 25 | `protocol_token_fee` | `PublicKey` | · | ✓ | · |
| 26 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 27 | `token_metadata` | `PublicKey` | · | ✓ | · |
| 28 | `rent` | `PublicKey` | · | · | · |
| 29 | `mint_metadata` | `PublicKey` | · | ✓ | · |
| 30 | `metadata_program` | `PublicKey` | · | · | · |
| 31 | `vault_program` | `PublicKey` | · | · | · |
| 32 | `token_program` | `PublicKey` | · | · | · |
| 33 | `associated_token_program` | `PublicKey` | · | · | · |
| 34 | `system_program` | `PublicKey` | · | · | · |
| 35 | `dynamic_amm_program` | `PublicKey` | · | · | · |

## Arguments (0)

The `initialize_meteora_accounts` instruction takes no arguments.

_No arguments._

## Code examples

Subscribe to `solana.virtuals.initialize_meteora_accounts` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.virtuals.initialize_meteora_accounts","format":"JSON"}' \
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
        topic="solana.virtuals.initialize_meteora_accounts",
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
  { topic: 'solana.virtuals.initialize_meteora_accounts', format: 1 /* JSON */ },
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
            topic: "solana.virtuals.initialize_meteora_accounts".into(),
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
        Topic:  "solana.virtuals.initialize_meteora_accounts",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `virtuals.initialize_meteora_accounts` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Virtuals

- [`buy`](./buy.md) — `solana.virtuals.buy`
- [`claim_fees`](./claim_fees.md) — `solana.virtuals.claim_fees`
- [`create_meteora_pool`](./create_meteora_pool.md) — `solana.virtuals.create_meteora_pool`
- [`initialize`](./initialize.md) — `solana.virtuals.initialize`
- [`launch`](./launch.md) — `solana.virtuals.launch`
- [`sell`](./sell.md) — `solana.virtuals.sell`
- [`update_pool_creator`](./update_pool_creator.md) — `solana.virtuals.update_pool_creator`

## Related events on Virtuals

- [`buy_event`](../events/buy_event.md) — `solana.virtuals.buy_event`
- [`graduation_event`](../events/graduation_event.md) — `solana.virtuals.graduation_event`
- [`launch_event`](../events/launch_event.md) — `solana.virtuals.launch_event`
- [`sell_event`](../events/sell_event.md) — `solana.virtuals.sell_event`

## Related programs

- [PumpFun](../../pump_fun/README.md) — The memecoin launchpad powering Solana's token economy
- [Boop](../../boop_boop/README.md) — Social token launchpad with Meteora-integrated liquidity

---

<sub>Reference for the `solana.virtuals.initialize_meteora_accounts` stream. Live page: [https://nolimitnodes.com/products/program-streams/virtuals/initialize_meteora_accounts](https://nolimitnodes.com/products/program-streams/virtuals/initialize_meteora_accounts). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
