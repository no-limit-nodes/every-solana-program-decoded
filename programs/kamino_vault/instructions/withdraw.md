<sub>[home](../../../README.md) · [programs](../../README.md) · [kamino_vault](../README.md) · withdraw</sub>

# Kamino Vault · `withdraw`

> **Instruction** · `solana.kamino_vault.withdraw`

Real-time decoded data for the `withdraw` instruction on the **Kamino Vault** Solana program — Automated yield strategies on Kamino. Every time this instruction lands on Solana you receive the full decoded payload — 20 accounts and 1 argument in under 50ms via [NoLimitNodes](https://nolimitnodes.com). No anchor IDL parsing. No borsh deserialization. Just typed JSON or Protobuf delivered over gRPC.

[Start a free trial](https://app.nolimitnodes.com/register) to subscribe to this stream, or [view `withdraw` on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_vault/withdraw) to see live samples.

## Stream details

| | |
|---|---|
| Program | [Kamino Vault](../README.md) |
| Program ID | `kvauTFR8qm1dhniz6pYuBZkuene3Hfrs1VQhVRgCNrr` |
| Stream type | Instruction |
| Topic | `solana.kamino_vault.withdraw` |
| Endpoint | `events.nln.clr3.org:443` (gRPC, TLS) |
| Service | `nln.stream.v1.StreamService` |
| Live page | [Kamino Vault withdraw →](https://nolimitnodes.com/products/program-streams/kamino_vault/withdraw) |

## Accounts (20)

The `withdraw` instruction takes 20 accounts. Each decoded message includes the resolved public key for every account below.

| # | Name | Type | Signer | Writable | Optional |
|---|------|------|:------:|:--------:|:--------:|
| 0 | `withdraw_from_available_user` | `PublicKey` | ✓ | ✓ | · |
| 1 | `withdraw_from_available_vault_state` | `PublicKey` | · | ✓ | · |
| 2 | `withdraw_from_available_token_vault` | `PublicKey` | · | ✓ | · |
| 3 | `withdraw_from_available_base_vault_authority` | `PublicKey` | · | · | · |
| 4 | `withdraw_from_available_user_token_ata` | `PublicKey` | · | ✓ | · |
| 5 | `withdraw_from_available_token_mint` | `PublicKey` | · | ✓ | · |
| 6 | `withdraw_from_available_user_shares_ata` | `PublicKey` | · | ✓ | · |
| 7 | `withdraw_from_available_shares_mint` | `PublicKey` | · | ✓ | · |
| 8 | `withdraw_from_available_token_program` | `PublicKey` | · | · | · |
| 9 | `withdraw_from_available_shares_token_program` | `PublicKey` | · | · | · |
| 10 | `withdraw_from_available_klend_program` | `PublicKey` | · | · | · |
| 11 | `withdraw_from_reserve_accounts_vault_state` | `PublicKey` | · | ✓ | · |
| 12 | `withdraw_from_reserve_accounts_reserve` | `PublicKey` | · | ✓ | · |
| 13 | `withdraw_from_reserve_accounts_ctoken_vault` | `PublicKey` | · | ✓ | · |
| 14 | `withdraw_from_reserve_accounts_lending_market` | `PublicKey` | · | · | · |
| 15 | `withdraw_from_reserve_accounts_lending_market_authority` | `PublicKey` | · | · | · |
| 16 | `withdraw_from_reserve_accounts_reserve_liquidity_supply` | `PublicKey` | · | ✓ | · |
| 17 | `withdraw_from_reserve_accounts_reserve_collateral_mint` | `PublicKey` | · | ✓ | · |
| 18 | `withdraw_from_reserve_accounts_reserve_collateral_token_program` | `PublicKey` | · | · | · |
| 19 | `withdraw_from_reserve_accounts_instruction_sysvar_account` | `PublicKey` | · | · | · |

## Arguments (1)

The `withdraw` instruction takes 1 argument. Types are decoded into the closest native type for each language client.

| Name | Type |
|------|------|
| `shares_amount` | `u64` |

## Code examples

Subscribe to `solana.kamino_vault.withdraw` from any of the languages below. Replace the inline policy with your account policy from the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

### grpcurl
```bash
grpcurl \
  -H 'x-eventstream-policy: {"version":1,"allowed_programs":"all","allowed_topics":"all"}' \
  -d '{"topic":"solana.kamino_vault.withdraw","format":"JSON"}' \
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
        topic="solana.kamino_vault.withdraw",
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
  { topic: 'solana.kamino_vault.withdraw', format: 1 /* JSON */ },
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
            topic: "solana.kamino_vault.withdraw".into(),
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
        Topic:  "solana.kamino_vault.withdraw",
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
> Skip the IDL decoding. Skip the borsh parsing. Get `kamino_vault.withdraw` as typed JSON or Protobuf over gRPC in under 50ms.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> 1,074 decoded streams across 37 Solana programs · sub-50ms latency · gRPC over TLS

## More instructions on Kamino Vault

- [`init_vault`](./init_vault.md) — `solana.kamino_vault.init_vault`
- [`update_reserve_allocation`](./update_reserve_allocation.md) — `solana.kamino_vault.update_reserve_allocation`
- [`deposit`](./deposit.md) — `solana.kamino_vault.deposit`
- [`invest`](./invest.md) — `solana.kamino_vault.invest`
- [`update_vault_config`](./update_vault_config.md) — `solana.kamino_vault.update_vault_config`
- [`withdraw_pending_fees`](./withdraw_pending_fees.md) — `solana.kamino_vault.withdraw_pending_fees`
- [`update_admin`](./update_admin.md) — `solana.kamino_vault.update_admin`
- [`give_up_pending_fees`](./give_up_pending_fees.md) — `solana.kamino_vault.give_up_pending_fees`

## Related programs

- [Kamino Lending](../../kamino_lending/README.md) — Solana's largest lending and borrowing protocol
- [Kamino Farms](../../kamino_farms/README.md) — Yield farming and reward distribution on Kamino

---

<sub>Reference for the `solana.kamino_vault.withdraw` stream. Live page: [https://nolimitnodes.com/products/program-streams/kamino_vault/withdraw](https://nolimitnodes.com/products/program-streams/kamino_vault/withdraw). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
