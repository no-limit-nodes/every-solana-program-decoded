<sub>[home](../../README.md) · [programs](../README.md) · moonshot</sub>

# Moonshot

> Token launchpad with configurable bonding curves

Stream every Moonshot interaction. Token mints, buys, sells, fund migrations, and configuration updates. 6 decoded instruction streams covering the complete Moonshot token lifecycle.

Stream every `moonshot` instruction and event over gRPC. 6 decoded instructions, 0 decoded events, 6 total topics under the `solana.moonshot.*` namespace. [View Moonshot on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/moonshot)

## Program facts

| | |
|---|---|
| Program ID | `MoonCVVNZFSYkqNXP6bxHLPL6QQJiMagDL3qcqUQTrG` |
| Topic prefix | `solana.moonshot.*` |
| Instructions | 6 |
| Events | 0 |
| Total streams | 6 |
| Category | Launchpad |
| Live page | [https://nolimitnodes.com/products/program-streams/moonshot](https://nolimitnodes.com/products/program-streams/moonshot) |

## Use cases

- New Moonshot token detection
- Trade monitoring on Moonshot curves
- Migration event tracking
- Automated trading strategies
- Launchpad analytics

## Instructions (6)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`token_mint`](./instructions/token_mint.md) | `solana.moonshot.token_mint` | 11 | 8 |
| [`buy`](./instructions/buy.md) | `solana.moonshot.buy` | 11 | 1 |
| [`sell`](./instructions/sell.md) | `solana.moonshot.sell` | 11 | 1 |
| [`migrate_funds`](./instructions/migrate_funds.md) | `solana.moonshot.migrate_funds` | 12 | 0 |
| [`config_init`](./instructions/config_init.md) | `solana.moonshot.config_init` | 3 | 1 |
| [`config_update`](./instructions/config_update.md) | `solana.moonshot.config_update` | 2 | 1 |

## Related programs

- [PumpFun](../pump_fun/README.md) — The memecoin launchpad powering Solana's token economy
- [DumpFun](../dumpfun_dump/README.md) — Token launchpad with unique dump mechanics
- [Vertigo](../vertigo/README.md) — Token launchpad with custom pool mechanics

## Keywords

`moonshot solana` · `moonshot api` · `moonshot token launch` · `moonshot dex`

> ### Stream Moonshot in production
>
> Every Moonshot instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Moonshot on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/moonshot)

---

<sub>Reference for the Moonshot program (`MoonCVVNZFSYkqNXP6bxHLPL6QQJiMagDL3qcqUQTrG`). Live page: [https://nolimitnodes.com/products/program-streams/moonshot](https://nolimitnodes.com/products/program-streams/moonshot). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
