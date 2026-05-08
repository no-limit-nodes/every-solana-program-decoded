<sub>[home](../README.md) · docs · streaming-quickstart</sub>

# Streaming quickstart

Stream any of the 1,074 decoded topics in this reference in under 5 minutes.

## 1. Get an eventstream policy

Head to **[https://app.nolimitnodes.com/register](https://app.nolimitnodes.com/register)** and start a free trial. From the dashboard, copy your default eventstream policy (a small JSON document).

## 2. Pick a topic

Browse the [program reference](../README.md#programs). Every program has its own page; every instruction and event has its own page with the topic name at the top, e.g. `solana.pump_fun.buy`.

## 3. Subscribe with grpcurl (the fastest test)

```bash
grpcurl \
  -H 'x-eventstream-policy: <your-policy>' \
  -d '{"topic":"solana.pump_fun.buy","format":"JSON"}' \
  events.nln.clr3.org:443 \
  nln.stream.v1.StreamService/Subscribe
```

Decoded JSON events arrive on stdout. Every event includes the slot, signature, and full decoded payload.

## 4. Move to your language of choice

Every individual stream page in this reference has copy-paste subscriber code in:

- **grpcurl** — for one-shot smoke tests
- **Python** — `grpcio` / `grpcio-tools`
- **JavaScript (Node.js)** — `@grpc/grpc-js` / `@grpc/proto-loader`
- **Rust** — `tonic`
- **Go** — `google.golang.org/grpc`

For runnable, copy-and-deploy clients in 7 languages, see the companion repo: [ultimate-solana-programs-streaming-reference](https://github.com/no-limit-nodes/ultimate-solana-programs-streaming-reference).

## 5. Filter your policy

The default policy allows every program and every topic. In production you'll typically narrow it to the programs you care about (e.g. just PumpFun + Raydium + Meteora). Issue a scoped policy from the [dashboard](https://app.nolimitnodes.com).

## Endpoint reference

| Field | Value |
|-------|-------|
| Host | `events.nln.clr3.org` |
| Port | `443` |
| Protocol | gRPC over TLS |
| Service | `nln.stream.v1.StreamService` |
| Method | `Subscribe` (server-streaming) |
| Auth header | `x-eventstream-policy` |
| Format options | `JSON` or `PROTOBUF` |

---

> ### Get every Solana program decoded in real time
>
> 1,074 streams. 37 programs. One gRPC endpoint. Sub-50ms latency from block confirmation.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> Stop parsing transactions. Start consuming events.
