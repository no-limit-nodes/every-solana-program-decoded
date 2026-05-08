<sub>[home](../../../README.md) · [programs](../../README.md) · [kamino_lending](../README.md) · deposit_and_withdraw</sub>

# Kamino Lending · `deposit_and_withdraw`

> **Instruction** · `solana.kamino_lending.deposit_and_withdraw`

Real-time decoded data for the `deposit_and_withdraw` instruction on the **Kamino Lending** Solana program — Solana's largest lending and borrowing protocol. Every time this instruction lands on Solana you receive the full decoded payload — 33 accounts and 2 arguments in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `deposit_and_withdraw` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_lending/deposit_and_withdraw) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Kamino Lending](../README.md) |
| Program ID | `KLend2g3cP87fffoy8q1mQqGKjrxjC8boSyAYavgmjD` |
| Stream type | Instruction |
| Topic | `solana.kamino_lending.deposit_and_withdraw` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Kamino Lending deposit_and_withdraw →](https://nolimitnodes.com/products/program-streams/kamino_lending/deposit_and_withdraw) |

## Accounts (33)

The `deposit_and_withdraw` instruction takes 33 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `deposit_accounts_owner` | `PublicKey` | ✓ | ✓ | · |
| 1 | `deposit_accounts_obligation` | `PublicKey` | · | ✓ | · |
| 2 | `deposit_accounts_lending_market` | `PublicKey` | · | · | · |
| 3 | `deposit_accounts_lending_market_authority` | `PublicKey` | · | · | · |
| 4 | `deposit_accounts_reserve` | `PublicKey` | · | ✓ | · |
| 5 | `deposit_accounts_reserve_liquidity_mint` | `PublicKey` | · | · | · |
| 6 | `deposit_accounts_reserve_liquidity_supply` | `PublicKey` | · | ✓ | · |
| 7 | `deposit_accounts_reserve_collateral_mint` | `PublicKey` | · | ✓ | · |
| 8 | `deposit_accounts_reserve_destination_deposit_collateral` | `PublicKey` | · | ✓ | · |
| 9 | `deposit_accounts_user_source_liquidity` | `PublicKey` | · | ✓ | · |
| 10 | `deposit_accounts_placeholder_user_destination_collateral` | `PublicKey` | · | · | ✓ |
| 11 | `deposit_accounts_collateral_token_program` | `PublicKey` | · | · | · |
| 12 | `deposit_accounts_liquidity_token_program` | `PublicKey` | · | · | · |
| 13 | `deposit_accounts_instruction_sysvar_account` | `PublicKey` | · | · | · |
| 14 | `withdraw_accounts_owner` | `PublicKey` | ✓ | ✓ | · |
| 15 | `withdraw_accounts_obligation` | `PublicKey` | · | ✓ | · |
| 16 | `withdraw_accounts_lending_market` | `PublicKey` | · | · | · |
| 17 | `withdraw_accounts_lending_market_authority` | `PublicKey` | · | · | · |
| 18 | `withdraw_accounts_withdraw_reserve` | `PublicKey` | · | ✓ | · |
| 19 | `withdraw_accounts_reserve_liquidity_mint` | `PublicKey` | · | · | · |
| 20 | `withdraw_accounts_reserve_source_collateral` | `PublicKey` | · | ✓ | · |
| 21 | `withdraw_accounts_reserve_collateral_mint` | `PublicKey` | · | ✓ | · |
| 22 | `withdraw_accounts_reserve_liquidity_supply` | `PublicKey` | · | ✓ | · |
| 23 | `withdraw_accounts_user_destination_liquidity` | `PublicKey` | · | ✓ | · |
| 24 | `withdraw_accounts_placeholder_user_destination_collateral` | `PublicKey` | · | · | ✓ |
| 25 | `withdraw_accounts_collateral_token_program` | `PublicKey` | · | · | · |
| 26 | `withdraw_accounts_liquidity_token_program` | `PublicKey` | · | · | · |
| 27 | `withdraw_accounts_instruction_sysvar_account` | `PublicKey` | · | · | · |
| 28 | `deposit_farms_accounts_obligation_farm_user_state` | `PublicKey` | · | ✓ | ✓ |
| 29 | `deposit_farms_accounts_reserve_farm_state` | `PublicKey` | · | ✓ | ✓ |
| 30 | `withdraw_farms_accounts_obligation_farm_user_state` | `PublicKey` | · | ✓ | ✓ |
| 31 | `withdraw_farms_accounts_reserve_farm_state` | `PublicKey` | · | ✓ | ✓ |
| 32 | `farms_program` | `PublicKey` | · | · | · |

## Arguments (2)

The `deposit_and_withdraw` instruction takes 2 arguments. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `liquidity_amount` | `u64` |
| `withdraw_collateral_amount` | `u64` |

## Code examples

Subscribe to `solana.kamino_lending.deposit_and_withdraw` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.kamino_lending.deposit_and_withdraw","format":"JSON"}' \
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
        topic="solana.kamino_lending.deposit_and_withdraw",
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
  { topic: 'solana.kamino_lending.deposit_and_withdraw', format: 1 /* JSON */ },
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
            topic: "solana.kamino_lending.deposit_and_withdraw".into(),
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
        Topic:  "solana.kamino_lending.deposit_and_withdraw",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `kamino_lending.deposit_and_withdraw` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Kamino Lending

- [`init_lending_market`](./init_lending_market.md) — `solana.kamino_lending.init_lending_market`
- [`update_lending_market`](./update_lending_market.md) — `solana.kamino_lending.update_lending_market`
- [`update_lending_market_owner`](./update_lending_market_owner.md) — `solana.kamino_lending.update_lending_market_owner`
- [`init_reserve`](./init_reserve.md) — `solana.kamino_lending.init_reserve`
- [`clone_reserve_config`](./clone_reserve_config.md) — `solana.kamino_lending.clone_reserve_config`
- [`init_farms_for_reserve`](./init_farms_for_reserve.md) — `solana.kamino_lending.init_farms_for_reserve`
- [`update_reserve_config`](./update_reserve_config.md) — `solana.kamino_lending.update_reserve_config`
- [`redeem_fees`](./redeem_fees.md) — `solana.kamino_lending.redeem_fees`

## Related programs

- [Kamino Farms](../../kamino_farms/README.md) — Yield farming and reward distribution on Kamino
- [Kamino Vault](../../kamino_vault/README.md) — Automated yield strategies on Kamino
- [Kamino Limit Orders](../../kamino_limit_orders/README.md) — On-chain limit orders within the Kamino ecosystem

---

<sub>Reference for the `solana.kamino_lending.deposit_and_withdraw` stream. Live page: [https://nolimitnodes.com/products/program-streams/kamino_lending/deposit_and_withdraw](https://nolimitnodes.com/products/program-streams/kamino_lending/deposit_and_withdraw). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
