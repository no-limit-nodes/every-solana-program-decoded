<sub>[home](../../README.md) · [programs](../README.md) · vertigo</sub>

# Vertigo

> Token launchpad with custom pool mechanics

Stream every Vertigo interaction. Pool creation, token buys and sells, pool claiming, fee collection, and configuration. 9 decoded streams for Vertigo's launchpad infrastructure.

Stream every `vertigo` instruction and event over gRPC. 6 decoded instructions, 3 decoded events, 9 total topics under the `solana.vertigo.*` namespace. [View Vertigo on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/vertigo)

## Program facts

| | |
|---|---|
| Program ID | `vrTGoBuy5rYSxAfV3jaRJWHH6nN9WK4NRExGxsk1bCJ` |
| Topic prefix | `solana.vertigo.*` |
| Instructions | 6 |
| Events | 3 |
| Total streams | 9 |
| Category | Launchpad |
| Live page | [https://nolimitnodes.com/products/program-streams/vertigo](https://nolimitnodes.com/products/program-streams/vertigo) |

## Use cases

- New pool detection
- Trade monitoring on Vertigo
- Fee analytics
- Automated launch sniping

## Instructions (6)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`buy`](./instructions/buy.md) | `solana.vertigo.buy` | 13 | 1 |
| [`claim`](./instructions/claim.md) | `solana.vertigo.claim` | 7 | 0 |
| [`create`](./instructions/create.md) | `solana.vertigo.create` | 13 | 3 |
| [`quote_buy`](./instructions/quote_buy.md) | `solana.vertigo.quote_buy` | 6 | 1 |
| [`quote_sell`](./instructions/quote_sell.md) | `solana.vertigo.quote_sell` | 6 | 1 |
| [`sell`](./instructions/sell.md) | `solana.vertigo.sell` | 13 | 1 |

## Events (3)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`buy_event`](./events/buy_event.md) | `solana.vertigo.buy_event` | 7 |
| [`pool_created`](./events/pool_created.md) | `solana.vertigo.pool_created_event` | 7 |
| [`sell_event`](./events/sell_event.md) | `solana.vertigo.sell_event` | 7 |

## Related programs

- [PumpFun](../pump_fun/README.md) — The memecoin launchpad powering Solana's token economy
- [Moonshot](../moonshot/README.md) — Token launchpad with configurable bonding curves
- [DumpFun](../dumpfun_dump/README.md) — Token launchpad with unique dump mechanics

## Keywords

`vertigo solana` · `vertigo api` · `solana launchpad`

> ### Stream Vertigo in production
>
> Every Vertigo instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Vertigo on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/vertigo)

---

<sub>Reference for the Vertigo program (`vrTGoBuy5rYSxAfV3jaRJWHH6nN9WK4NRExGxsk1bCJ`). Live page: [https://nolimitnodes.com/products/program-streams/vertigo](https://nolimitnodes.com/products/program-streams/vertigo). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
