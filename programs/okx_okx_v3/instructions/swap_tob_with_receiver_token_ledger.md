<sub>[home](../../../README.md) · [programs](../../README.md) · [okx_okx_v3](../README.md) · swap_tob_with_receiver_token_ledger</sub>

# OKX DEX V3 · `swap_tob_with_receiver_token_ledger`

> **Instruction** · `solana.okx_okx_v3.swap_tob_with_receiver_token_ledger`

Real-time decoded data for the `swap_tob_with_receiver_token_ledger` instruction on the **OKX DEX V3** Solana program — Latest version of OKX's on-chain DEX on Solana. Every time this instruction lands on Solana you receive the full decoded payload — 18 accounts and 4 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `swap_tob_with_receiver_token_ledger` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/okx_okx_v3/swap_tob_with_receiver_token_ledger) to see live samples.

## Stream details

| | |
|---|---|
| Program | [OKX DEX V3](../README.md) |
| Program ID | `proVF4pMXVaYqmy4NjniPh4pqKNfMmsihgd4wdkCX3u` |
| Stream type | Instruction |
| Topic | `solana.okx_okx_v3.swap_tob_with_receiver_token_ledger` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [OKX DEX V3 swap_tob_with_receiver_token_ledger →](https://nolimitnodes.com/products/program-streams/okx_okx_v3/swap_tob_with_receiver_token_ledger) |

## Accounts (18)

The `swap_tob_with_receiver_token_ledger` instruction takes 18 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `payer` | `PublicKey` | ✓ | ✓ | · |
| 1 | `source_token_account` | `PublicKey` | · | ✓ | · |
| 2 | `destination_token_account` | `PublicKey` | · | ✓ | · |
| 3 | `source_mint` | `PublicKey` | · | · | · |
| 4 | `destination_mint` | `PublicKey` | · | · | · |
| 5 | `commission_account` | `PublicKey` | · | ✓ | ✓ |
| 6 | `platform_fee_account` | `PublicKey` | · | ✓ | ✓ |
| 7 | `sa_authority` | `PublicKey` | · | ✓ | ✓ |
| 8 | `source_token_sa` | `PublicKey` | · | ✓ | ✓ |
| 9 | `destination_token_sa` | `PublicKey` | · | ✓ | ✓ |
| 10 | `source_token_program` | `PublicKey` | · | · | ✓ |
| 11 | `destination_token_program` | `PublicKey` | · | · | ✓ |
| 12 | `associated_token_program` | `PublicKey` | · | · | ✓ |
| 13 | `system_program` | `PublicKey` | · | · | ✓ |
| 14 | `sol_receiver` | `PublicKey` | · | ✓ | ✓ |
| 15 | `token_ledger` | `PublicKey` | · | · | · |
| 16 | `event_authority` | `PublicKey` | · | · | · |
| 17 | `program` | `PublicKey` | · | · | · |

## Arguments (4)

The `swap_tob_with_receiver_token_ledger` instruction takes 4 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `args` | `struct { order_id: u64, expect_amount_out: u64, slippage: u16, routes: Vec<struct { dex: enum(splTokenSwap, stableSwap, whirlpool, meteoraDynamicpool, raydiumSwap, raydiumStableSwap, raydiumClmmSwap, aldrinExchangeV1, ...), weight: u16, index: u8 }> }` |
| `commission_info` | `u32` |
| `platform_fee_rate` | `u16` |
| `trim_rate` | `u8` |

## Code examples

Subscribe to `solana.okx_okx_v3.swap_tob_with_receiver_token_ledger` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.okx_okx_v3.swap_tob_with_receiver_token_ledger","format":"JSON"}' \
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
        topic="solana.okx_okx_v3.swap_tob_with_receiver_token_ledger",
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
  { topic: 'solana.okx_okx_v3.swap_tob_with_receiver_token_ledger', format: 1 /* JSON */ },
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
            topic: "solana.okx_okx_v3.swap_tob_with_receiver_token_ledger".into(),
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
        Topic:  "solana.okx_okx_v3.swap_tob_with_receiver_token_ledger",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `okx_okx_v3.swap_tob_with_receiver_token_ledger` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on OKX DEX V3

- [`claim`](./claim.md) — `solana.okx_okx_v3.claim`
- [`claim_cashback_pumpfun`](./claim_cashback_pumpfun.md) — `solana.okx_okx_v3.claim_cashback_pumpfun`
- [`claim_cashback_pumpswap`](./claim_cashback_pumpswap.md) — `solana.okx_okx_v3.claim_cashback_pumpswap`
- [`create_token_account`](./create_token_account.md) — `solana.okx_okx_v3.create_token_account`
- [`create_token_account_with_seed`](./create_token_account_with_seed.md) — `solana.okx_okx_v3.create_token_account_with_seed`
- [`init_token_ledger`](./init_token_ledger.md) — `solana.okx_okx_v3.init_token_ledger`
- [`proxy_swap`](./proxy_swap.md) — `solana.okx_okx_v3.proxy_swap`
- [`set_token_ledger`](./set_token_ledger.md) — `solana.okx_okx_v3.set_token_ledger`

## Related events on OKX DEX V3

- [`swap_cpi_event2`](../events/swap_cpi_event2.md) — `solana.okx_okx_v3.swap_cpi_event2_event`
- [`swap_event`](../events/swap_event.md) — `solana.okx_okx_v3.swap_event`
- [`swap_tob_v2_cpi_event2`](../events/swap_tob_v2_cpi_event2.md) — `solana.okx_okx_v3.swap_tob_v2_cpi_event2_event`
- [`swap_toc_v2_cpi_event2`](../events/swap_toc_v2_cpi_event2.md) — `solana.okx_okx_v3.swap_toc_v2_cpi_event2_event`

## Related programs

- [OKX DEX](../../okx_okx/README.md) — OKX's on-chain DEX aggregator on Solana
- [Jupiter Swap](../../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool

---

<sub>Reference for the `solana.okx_okx_v3.swap_tob_with_receiver_token_ledger` stream. Live page: [https://nolimitnodes.com/products/program-streams/okx_okx_v3/swap_tob_with_receiver_token_ledger](https://nolimitnodes.com/products/program-streams/okx_okx_v3/swap_tob_with_receiver_token_ledger). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
