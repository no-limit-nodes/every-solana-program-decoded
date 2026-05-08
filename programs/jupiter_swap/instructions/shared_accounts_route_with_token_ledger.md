<sub>[home](../../../README.md) · [programs](../../README.md) · [jupiter_swap](../README.md) · shared_accounts_route_with_token_ledger</sub>

# Jupiter Swap · `shared_accounts_route_with_token_ledger`

> **Instruction** · `solana.jupiter_swap.shared_accounts_route_with_token_ledger`

Real-time decoded data for the `shared_accounts_route_with_token_ledger` instruction on the **Jupiter Swap** Solana program — Solana's leading DEX aggregator routing swaps across every pool. Every time this instruction lands on Solana you receive the full decoded payload — 14 accounts and 5 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `shared_accounts_route_with_token_ledger` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_swap/shared_accounts_route_with_token_ledger) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Jupiter Swap](../README.md) |
| Program ID | `JUP6LkbZbjS1jKKwapdHNy74zcZ3tLUZoi5QNyVTaV4` |
| Stream type | Instruction |
| Topic | `solana.jupiter_swap.shared_accounts_route_with_token_ledger` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Jupiter Swap shared_accounts_route_with_token_ledger →](https://nolimitnodes.com/products/program-streams/jupiter_swap/shared_accounts_route_with_token_ledger) |

## Accounts (14)

The `shared_accounts_route_with_token_ledger` instruction takes 14 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `token_program` | `PublicKey` | · | · | · |
| 1 | `program_authority` | `PublicKey` | · | · | · |
| 2 | `user_transfer_authority` | `PublicKey` | ✓ | · | · |
| 3 | `source_token_account` | `PublicKey` | · | ✓ | · |
| 4 | `program_source_token_account` | `PublicKey` | · | ✓ | · |
| 5 | `program_destination_token_account` | `PublicKey` | · | ✓ | · |
| 6 | `destination_token_account` | `PublicKey` | · | ✓ | · |
| 7 | `source_mint` | `PublicKey` | · | · | · |
| 8 | `destination_mint` | `PublicKey` | · | · | · |
| 9 | `platform_fee_account` | `PublicKey` | · | ✓ | ✓ |
| 10 | `token2022_program` | `PublicKey` | · | · | ✓ |
| 11 | `token_ledger` | `PublicKey` | · | · | · |
| 12 | `event_authority` | `PublicKey` | · | · | · |
| 13 | `program` | `PublicKey` | · | · | · |

## Arguments (5)

The `shared_accounts_route_with_token_ledger` instruction takes 5 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `id` | `u8` |
| `route_plan` | `Vec<struct { swap: enum(saber, saberAddDecimalsDeposit, saberAddDecimalsWithdraw, tokenSwap, sencha, step, cropper, raydium, ...), percent: u8, input_index: u8, output_index: u8 }>` |
| `quoted_out_amount` | `u64` |
| `slippage_bps` | `u16` |
| `platform_fee_bps` | `u8` |

## Code examples

Subscribe to `solana.jupiter_swap.shared_accounts_route_with_token_ledger` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.jupiter_swap.shared_accounts_route_with_token_ledger","format":"JSON"}' \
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
        topic="solana.jupiter_swap.shared_accounts_route_with_token_ledger",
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
  { topic: 'solana.jupiter_swap.shared_accounts_route_with_token_ledger', format: 1 /* JSON */ },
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
            topic: "solana.jupiter_swap.shared_accounts_route_with_token_ledger".into(),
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
        Topic:  "solana.jupiter_swap.shared_accounts_route_with_token_ledger",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `jupiter_swap.shared_accounts_route_with_token_ledger` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Jupiter Swap

- [`claim`](./claim.md) — `solana.jupiter_swap.claim`
- [`claim_token`](./claim_token.md) — `solana.jupiter_swap.claim_token`
- [`close_token`](./close_token.md) — `solana.jupiter_swap.close_token`
- [`create_token_ledger`](./create_token_ledger.md) — `solana.jupiter_swap.create_token_ledger`
- [`create_token_account`](./create_token_account.md) — `solana.jupiter_swap.create_token_account`
- [`close_wsol_token_account`](./close_wsol_token_account.md) — `solana.jupiter_swap.close_wsol_token_account`
- [`exact_out_route`](./exact_out_route.md) — `solana.jupiter_swap.exact_out_route`
- [`route`](./route.md) — `solana.jupiter_swap.route`

## Related events on Jupiter Swap

- [`fee_event`](../events/fee_event.md) — `solana.jupiter_swap.fee_event`
- [`swap_event`](../events/swap_event.md) — `solana.jupiter_swap.swap_event`
- [`swaps_event`](../events/swaps_event.md) — `solana.jupiter_swap.swaps_event`
- [`candidate_swap_results`](../events/candidate_swap_results.md) — `solana.jupiter_swap.candidate_swap_results_event`

## Related programs

- [Jupiter DCA](../../jupiter_dca/README.md) — Dollar cost averaging with automatic execution on Jupiter
- [Jupiter Limit Orders](../../jupiter_limit_order/README.md) — On-chain limit orders with Jupiter's liquidity
- [Jupiter Perpetuals](../../jupiter_perpetuals/README.md) — Leveraged perpetual trading powered by Jupiter's liquidity

---

<sub>Reference for the `solana.jupiter_swap.shared_accounts_route_with_token_ledger` stream. Live page: [https://nolimitnodes.com/products/program-streams/jupiter_swap/shared_accounts_route_with_token_ledger](https://nolimitnodes.com/products/program-streams/jupiter_swap/shared_accounts_route_with_token_ledger). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
