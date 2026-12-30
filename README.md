<h1 align="center">The complete reference for every Solana program we decode in real time</h1>

<p align="center">
  <b>37 Solana programs · 1,074 decoded instructions and events · sub-50ms latency · gRPC over TLS</b><br>
  <sub>One markdown reference page for every instruction and event we decode. Account tables, argument types, payload fields, and ready-to-run gRPC client samples in Python, JavaScript, Rust, Go, and grpcurl. Powered by <a href="https://nolimitnodes.com">NoLimitNodes</a>.</sub>
</p>

<p align="center">
  <a href="./LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square"></a>
  <a href="#programs"><img alt="37 programs" src="https://img.shields.io/badge/programs-37-FBDE00?style=flat-square&labelColor=000000"></a>
  <a href="#programs"><img alt="1074 streams" src="https://img.shields.io/badge/streams-1,074-blue?style=flat-square"></a>
  <a href="#how-it-works"><img alt="gRPC TLS" src="https://img.shields.io/badge/transport-gRPC%2FTLS-brightgreen?style=flat-square"></a>
  <a href="https://solana.com"><img alt="Solana Mainnet" src="https://img.shields.io/badge/solana-mainnet-9945FF?style=flat-square"></a>
  <a href="https://nolimitnodes.com"><img alt="<50ms latency" src="https://img.shields.io/badge/latency-%3C50ms-critical?style=flat-square"></a>
  <a href="https://nolimitnodes.com"><img alt="Powered by NoLimitNodes" src="https://img.shields.io/badge/powered%20by-NoLimitNodes-FBDE00?style=flat-square&labelColor=000000"></a>
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> ·
  <a href="#programs">Programs</a> ·
  <a href="#what-you-get-on-every-page">Page format</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="./docs/glossary.md">Glossary</a> ·
  <a href="https://nolimitnodes.com">Live →</a>
</p>

---

## What this is

A complete markdown reference for every Solana program instruction and event in the [NoLimitNodes](https://nolimitnodes.com) Program Streams catalogue. 37 programs. 1,074 decoded streams. Every page tells you the gRPC topic, the accounts an instruction takes, the arguments it accepts, the fields an event emits, and gives you working subscriber code in five languages.

If you're trying to integrate any of these on Solana — without writing your own anchor IDL parser, your own borsh deserializer, or your own log scraper — start here, then go [stream it live](https://app.nolimitnodes.com/register).

**You're in the right place if you're looking for:**

- A **PumpFun decoder reference** — every instruction, every event, every account, with code samples
- A **Raydium AMM / CLMM / CPMM decoder reference** with full instruction and event coverage
- A **Meteora DLMM, DAMM, Pools, Vault, and Dynamic Bonding Curve reference**
- The **Orca Whirlpool instruction and event reference**
- A **Jupiter Swap, DCA, Limit Order, and Perpetuals reference**
- A **Kamino Lending, Vault, Farms, and Limit Orders reference**
- The **OpenBook v2 orderbook DEX reference**
- A **Boop, Moonshot, DumpFun, Vertigo, Virtuals launchpad reference**
- A **Solana gRPC streaming API** that delivers any of the above as decoded JSON or Protobuf

## Quickstart

### 1. Pick a stream

Browse the [Programs](#programs) section below. Click into any program (e.g. [PumpFun](./programs/pump_fun/README.md), [Raydium CLMM](./programs/raydium_clmm/README.md), [Meteora DLMM](./programs/meteora_dlmm/README.md)) and pick the instruction or event you need. Every stream has its own page with topic, schema, and code samples.

### 2. Get a NoLimitNodes account

Head to **[https://app.nolimitnodes.com/register](https://app.nolimitnodes.com/register)** and start a free trial. Once you're in, copy your eventstream policy from the dashboard.

### 3. Subscribe

Every stream page has copy-paste examples in five languages. Here's the universal grpcurl form:

```bash
grpcurl \
  -H 'x-eventstream-policy: <your-policy>' \
  -d '{"topic":"<topic>","format":"JSON"}' \
  events.nln.clr3.org:443 \
  nln.stream.v1.StreamService/Subscribe
```

Decoded JSON events stream back to you in under 50ms from block confirmation.

> Looking for production-grade gRPC client code? See the companion repo with working clients in 7 languages: [ultimate-solana-programs-streaming-reference](https://github.com/no-limit-nodes/ultimate-solana-programs-streaming-reference).

## What you get on every page

Every individual stream page (1,074 of them) follows the same format:

- **Topic** — the gRPC topic name (e.g. `solana.pump_fun.buy`)
- **Stream details** — program ID, type (instruction or event), endpoint, service, link to the live page
- **Accounts table** (instructions) — index, name, type, signer flag, writable flag, optional flag
- **Arguments table** (instructions) or **Fields table** (events) — name and decoded type for every parameter
- **Code examples** — copy-paste subscriber in grpcurl, Python, JavaScript (Node.js), Rust (tonic), and Go
- **Related streams** — the other instructions and events on the same program, plus related programs

## Programs

37 Solana programs. Click any program to see its full instruction and event reference.

### 🚀 Launchpads (8)

Bonding-curve token launches, post-graduation AMMs, and the surrounding fee infrastructure.

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [Boop](./programs/boop_boop/README.md) | 54 | `boop8hVGQGqe…` | Social token launchpad with Meteora-integrated liquidity | [live →](https://nolimitnodes.com/products/program-streams/boop_boop) |
| [PumpFun](./programs/pump_fun/README.md) | 52 | `6EF8rrecthR5…` | The memecoin launchpad powering Solana's token economy | [live →](https://nolimitnodes.com/products/program-streams/pump_fun) |
| [PumpSwap](./programs/pump_swaps/README.md) | 47 | `pAMMBay6oceH…` | The AMM where graduated PumpFun tokens trade | [live →](https://nolimitnodes.com/products/program-streams/pump_swaps) |
| [PumpFees](./programs/pump_fees/README.md) | 31 | `pfeeUxB6jkeY…` | Fee distribution and revenue tracking for the PumpFun ecosystem | [live →](https://nolimitnodes.com/products/program-streams/pump_fees) |
| [Virtuals](./programs/virtuals/README.md) | 12 | `5U3EU2ubXtK8…` | AI agent token launchpad on Solana | [live →](https://nolimitnodes.com/products/program-streams/virtuals) |
| [DumpFun](./programs/dumpfun_dump/README.md) | 9 | `DumpFunGAgW6…` | Token launchpad with unique dump mechanics | [live →](https://nolimitnodes.com/products/program-streams/dumpfun_dump) |
| [Vertigo](./programs/vertigo/README.md) | 9 | `vrTGoBuy5rYS…` | Token launchpad with custom pool mechanics | [live →](https://nolimitnodes.com/products/program-streams/vertigo) |
| [Moonshot](./programs/moonshot/README.md) | 6 | `MoonCVVNZFSY…` | Token launchpad with configurable bonding curves | [live →](https://nolimitnodes.com/products/program-streams/moonshot) |

### 🔁 DEX & AMM (21)

AMM v4, CLMM, CPMM, concentrated-liquidity, stable-swap, weighted-pool, orderbook, and aggregator programs.

#### Raydium

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [Raydium CLMM](./programs/raydium_clmm/README.md) | 36 | `CAMMCzo5YL8w…` | Raydium's concentrated liquidity for capital-efficient trading | [live →](https://nolimitnodes.com/products/program-streams/raydium_clmm) |
| [Raydium Launchpad](./programs/raydium_launchpad/README.md) | 29 | `LanMV9sAd7wA…` | Raydium's token launch platform with built-in liquidity | [live →](https://nolimitnodes.com/products/program-streams/raydium_launchpad) |
| [Raydium AMM](./programs/raydium/README.md) | 19 | `675kPX9MHTjS…` | Solana's original and largest automated market maker | [live →](https://nolimitnodes.com/products/program-streams/raydium) |
| [Raydium CPMM](./programs/raydium_cpmm/README.md) | 16 | `CPMMoo8L3F4N…` | Raydium's constant product pools for broad token coverage | [live →](https://nolimitnodes.com/products/program-streams/raydium_cpmm) |
| [Raydium Liquidity Locking](./programs/raydium_liquidity_locking/README.md) | 4 | `LockrWmn6K5t…` | LP token locking for Raydium pools | [live →](https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking) |

#### Meteora

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [Meteora DLMM](./programs/meteora_dlmm/README.md) | 99 | `LBUZKhRxPF3X…` | Dynamic liquidity with dynamic fees that adapt to volatility | [live →](https://nolimitnodes.com/products/program-streams/meteora_dlmm) |
| [Meteora AMM](./programs/meteora_amm/README.md) | 61 | `cpamdpZCGKUy…` | Meteora's automated market maker with multi-pool architecture | [live →](https://nolimitnodes.com/products/program-streams/meteora_amm) |
| [Meteora Dynamic Bonding Curve](./programs/meteora_dynamic_bonding_curve/README.md) | 51 | `dbcij3LWUppW…` | Token launches with dynamic bonding curves on Meteora | [live →](https://nolimitnodes.com/products/program-streams/meteora_dynamic_bonding_curve) |
| [Meteora Pools](./programs/meteora_pools/README.md) | 26 | `Eo7WjKq67rjJ…` | Standard constant product pools on Meteora | [live →](https://nolimitnodes.com/products/program-streams/meteora_pools) |
| [Meteora Vault](./programs/meteora_vault/README.md) | 14 | `24Uqj9JCLxUe…` | Yield vaults and strategy management on Meteora | [live →](https://nolimitnodes.com/products/program-streams/meteora_vault) |

#### Orca

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [Orca Whirlpool](./programs/orca_whirlpool/README.md) | 72 | `whirLbMiicVd…` | The concentrated liquidity DEX for Solana's biggest pairs | [live →](https://nolimitnodes.com/products/program-streams/orca_whirlpool) |

#### Jupiter

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [Jupiter Swap](./programs/jupiter_swap/README.md) | 23 | `JUP6LkbZbjS1…` | Solana's leading DEX aggregator routing swaps across every pool | [live →](https://nolimitnodes.com/products/program-streams/jupiter_swap) |

#### OKX

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [OKX DEX V3](./programs/okx_okx_v3/README.md) | 25 | `proVF4pMXVaY…` | Latest version of OKX's on-chain DEX on Solana | [live →](https://nolimitnodes.com/products/program-streams/okx_okx_v3) |
| [OKX DEX](./programs/okx_okx/README.md) | 16 | `6m2CDdhRgxpH…` | OKX's on-chain DEX aggregator on Solana | [live →](https://nolimitnodes.com/products/program-streams/okx_okx) |

#### Stabble

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [Stabble Stable Swap](./programs/stabble_stable_swap/README.md) | 21 | `swapNyd8XiQw…` | Low-slippage stablecoin swaps on Solana | [live →](https://nolimitnodes.com/products/program-streams/stabble_stable_swap) |
| [Stabble Weighted Swap](./programs/stabble_weighted_swap/README.md) | 15 | `swapFpHZwjEL…` | Weighted pool swaps for balanced portfolio trading | [live →](https://nolimitnodes.com/products/program-streams/stabble_weighted_swap) |

#### Other AMM & orderbook programs

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [PancakeSwap](./programs/pancakeswap_pancakeswap/README.md) | 38 | `HpNfyc2Saw7R…` | Multi-chain DEX now live on Solana | [live →](https://nolimitnodes.com/products/program-streams/pancakeswap_pancakeswap) |
| [OpenBook V2](./programs/openbook_v2/README.md) | 29 | `opnb2LAfJYbR…` | On-chain central limit order book for Solana | [live →](https://nolimitnodes.com/products/program-streams/openbook_v2) |
| [BonkSwap](./programs/bonkswap_bonkswap/README.md) | 19 | `BSwp6bEBihVL…` | Community DEX built for the BONK ecosystem | [live →](https://nolimitnodes.com/products/program-streams/bonkswap_bonkswap) |
| [DFlow Aggregator V4](./programs/dflow_aggregator_v4/README.md) | 19 | `DF1ow4tspfHX…` | Order flow aggregation for better execution | [live →](https://nolimitnodes.com/products/program-streams/dflow_aggregator_v4) |
| [Lifinity AMM V2](./programs/lifinity_amm_v2/README.md) | 3 | `2wT8Yq49kHgD…` | Oracle-based AMM with proactive market making | [live →](https://nolimitnodes.com/products/program-streams/lifinity_amm_v2) |

### 💰 DeFi: lending, vaults, perps, staking (8)

Lending markets, automated vaults, leverage perps, limit orders, and liquid staking.

#### Jupiter

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [Jupiter Perpetuals](./programs/jupiter_perpetuals/README.md) | 59 | `PERPHjGBqRHA…` | Leveraged perpetual trading powered by Jupiter's liquidity | [live →](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals) |
| [Jupiter DCA](./programs/jupiter_dca/README.md) | 12 | `DCA265Vj8a9C…` | Dollar cost averaging with automatic execution on Jupiter | [live →](https://nolimitnodes.com/products/program-streams/jupiter_dca) |
| [Jupiter Limit Orders](./programs/jupiter_limit_order/README.md) | 9 | `jupoNjAxXgZ4…` | On-chain limit orders with Jupiter's liquidity | [live →](https://nolimitnodes.com/products/program-streams/jupiter_limit_order) |

#### Kamino

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [Kamino Lending](./programs/kamino_lending/README.md) | 58 | `KLend2g3cP87…` | Solana's largest lending and borrowing protocol | [live →](https://nolimitnodes.com/products/program-streams/kamino_lending) |
| [Kamino Farms](./programs/kamino_farms/README.md) | 26 | `FarmsPZpWu9i…` | Yield farming and reward distribution on Kamino | [live →](https://nolimitnodes.com/products/program-streams/kamino_farms) |
| [Kamino Limit Orders](./programs/kamino_limit_orders/README.md) | 15 | `LiMoM9rMhrdY…` | On-chain limit orders within the Kamino ecosystem | [live →](https://nolimitnodes.com/products/program-streams/kamino_limit_orders) |
| [Kamino Vault](./programs/kamino_vault/README.md) | 12 | `kvauTFR8qm1d…` | Automated yield strategies on Kamino | [live →](https://nolimitnodes.com/products/program-streams/kamino_vault) |

#### Other DeFi programs

| Program | Streams | Program ID | Description | |
|---------|--------:|------------|-------------|---|
| [Marinade Finance](./programs/marinade_finance/README.md) | 28 | `MarBmsSgKXdr…` | Liquid staking protocol powering mSOL on Solana | [live →](https://nolimitnodes.com/products/program-streams/marinade_finance) |

## How it works

NoLimitNodes ingests every Solana block as it confirms, decodes every instruction and event using the program's IDL, and republishes the decoded payload over a gRPC streaming service. You subscribe to one or more topics and receive structured JSON or Protobuf in your client of choice.

- **Endpoint:** `events.nln.clr3.org:443` (gRPC over TLS)
- **Service:** `nln.stream.v1.StreamService`
- **Auth:** `x-eventstream-policy` metadata header (issued from the [dashboard](https://app.nolimitnodes.com))
- **Format:** JSON or Protobuf, your choice on the wire
- **Latency:** sub-50ms median from block confirmation to client

## FAQ

**Is this an alternative to Yellowstone gRPC, Helius, Shyft, or Triton?** Yes — for Solana streaming. NoLimitNodes delivers decoded events out of the box (no client-side anchor parsing, no borsh deserialization, no log regex). One connection covers every program in this reference.

**Do I need to write a proto client?** Only if you're using Rust, Go, or another typed language — and even then, you only generate it once from `stream_service.proto`. Python, JavaScript, and grpcurl all run from a single `.proto` file. The dashboard ships the `.proto`.

**Can I subscribe to all programs at once?** Yes. Use a wildcard topic like `solana.*` or filter your eventstream policy to only the programs you care about.

**How is this repo built?** Generated from the live program-streams catalogue. Whenever NoLimitNodes adds programs, this reference is regenerated and re-published.

> ### Get every Solana program decoded in real time
>
> 1,074 streams. 37 programs. One gRPC endpoint. Sub-50ms latency from block confirmation.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)**
>
> Stop parsing transactions. Start consuming events.

---

<sub>Generated reference for the [NoLimitNodes](https://nolimitnodes.com) Solana program-streams catalogue. 37 programs · 1,074 streams · last generated 2026-04-18. MIT licensed.</sub>

## Related repositories

More open-source tools from NoLimitNodes:

- [yellowstone-grpc-typescript-client](https://github.com/no-limit-nodes/yellowstone-grpc-typescript-client): Yellowstone gRPC client in TypeScript with filters, keepalive and reconnects
- [solana-programs-data-streaming-reference](https://github.com/no-limit-nodes/solana-programs-data-streaming-reference): Solana streaming gRPC clients in seven languages
- [hyperpipes-consumers](https://github.com/no-limit-nodes/hyperpipes-consumers): Read decoded Solana events from Kafka, Redpanda, Redis, NATS and ClickHouse
- [solana-new-pool-alert-bot](https://github.com/no-limit-nodes/solana-new-pool-alert-bot): Detect new Raydium, Meteora, Orca and PumpSwap pools over Yellowstone gRPC
- [solana-mev-data-reference](https://github.com/no-limit-nodes/solana-mev-data-reference): Definitions and a JSON Schema for Solana MEV, arbitrage and DEX data

See [all NoLimitNodes repositories](https://github.com/no-limit-nodes).
