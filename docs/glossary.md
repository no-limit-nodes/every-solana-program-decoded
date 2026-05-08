<sub>[home](../README.md) · docs · glossary</sub>

# Glossary

Quick definitions for terms used throughout this reference.

## Stream concepts

**Stream** — a single named gRPC topic that delivers decoded events for one Solana program operation. Example: `solana.pump_fun.buy` is one stream.

**Topic** — the dotted name you subscribe to. Topic names are stable and follow the pattern `solana.<program_slug>.<operation>`.

**Instruction** — a Solana program operation that's invoked by a transaction. Instructions take *accounts* and *arguments*. We emit one decoded message per instruction observed on chain.

**Event** — a structured message that a Solana program emits during execution (typically via Anchor's `emit!` macro or a similar log-encoded mechanism). Events have *fields*, not accounts.

**Stream type** — every stream in this reference is either an `instruction` or an `event`. Instructions describe inputs to a program. Events describe outcomes a program announces.

## Account flags

**Signer** — the account had to sign the transaction for this instruction to execute.

**Writable** — the instruction can mutate this account's data or lamports.

**Optional** — the account is allowed to be omitted from the call.

## Types

**PublicKey** — a 32-byte ed25519 public key encoded as base58 in JSON.

**u8 / u16 / u32 / u64 / u128** — unsigned integers. `u64` and `u128` arrive as JSON strings (to avoid 53-bit precision loss in JavaScript).

**i8 / i16 / i32 / i64 / i128** — signed integers, same JSON-string rule for the wide ones.

**Option<T>** — a Rust-style optional value. JSON: either `null` or the inner value.

**Vec<T>** — a variable-length array. JSON: a regular array.

**struct { ... }** — a nested object. The displayType column on each page shows the full structure inline.

**enum(a, b, c)** — a tagged union. JSON: a string matching one of the variants.

## Streaming

**gRPC** — the transport. Bidirectional streaming with HTTP/2 framing. We use server-streaming for subscriptions.

**TLS** — the connection is always encrypted. Don't use `-plaintext` against the production endpoint.

**Eventstream policy** — the JSON document, passed in the `x-eventstream-policy` metadata header, that authorizes which programs and topics your client can read. Issued by the [NoLimitNodes dashboard](https://app.nolimitnodes.com).

**Slot** — Solana's block index. Every event message includes the slot it was decoded from.

**Offset** — the position of the event within the per-topic stream. Use it to resume after disconnects.

---

> ### Get every Solana program decoded in real time
>
> 1,074 streams. 37 programs. One gRPC endpoint. Sub-50ms latency from block confirmation.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> Stop parsing transactions. Start consuming events.
