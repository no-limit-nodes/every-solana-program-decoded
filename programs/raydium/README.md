<sub>[home](../../README.md) · [programs](../README.md) · raydium</sub>

# Raydium AMM

> Solana's original and largest automated market maker

Stream every Raydium AMM v4 interaction. Swaps, pool initialization, liquidity deposits and withdrawals, and admin operations. 19 decoded instruction streams for the DEX that processes billions in daily Solana volume.

Stream every `raydium` instruction and event over gRPC. 19 decoded instructions, 0 decoded events, 19 total topics under the `solana.raydium.*` namespace. [View Raydium AMM on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium)

## Program facts

| | |
|---|---|
| Program ID | `675kPX9MHTjS2zt1qfr1NYHuzeLXfQM9H24wFSUt1Mp8` |
| Topic prefix | `solana.raydium.*` |
| Instructions | 19 |
| Events | 0 |
| Total streams | 19 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/raydium](https://nolimitnodes.com/products/program-streams/raydium) |

## Use cases

- Cross-DEX arbitrage with real-time swap data
- LP position monitoring and rebalancing
- Volume and price analytics for Raydium pairs
- Automated market making strategies
- Slippage and price impact analysis
- New pool detection

## Instructions (19)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`initialize`](./instructions/initialize.md) | `solana.raydium.initialize` | 18 | 2 |
| [`initialize2`](./instructions/initialize2.md) | `solana.raydium.initialize2` | 21 | 4 |
| [`monitor_step`](./instructions/monitor_step.md) | `solana.raydium.monitor_step` | 19 | 3 |
| [`deposit`](./instructions/deposit.md) | `solana.raydium.deposit` | 14 | 3 |
| [`withdraw`](./instructions/withdraw.md) | `solana.raydium.withdraw` | 22 | 1 |
| [`migrate_to_open_book`](./instructions/migrate_to_open_book.md) | `solana.raydium.migrate_to_open_book` | 21 | 0 |
| [`set_params`](./instructions/set_params.md) | `solana.raydium.set_params` | 16 | 6 |
| [`withdraw_pnl`](./instructions/withdraw_pnl.md) | `solana.raydium.withdraw_pnl` | 17 | 0 |
| [`withdraw_srm`](./instructions/withdraw_srm.md) | `solana.raydium.withdraw_srm` | 6 | 1 |
| [`swap_base_in`](./instructions/swap_base_in.md) | `solana.raydium.swap_base_in` | 18 | 2 |
| [`swap_base_in_compact`](./instructions/swap_base_in_compact.md) | `solana.raydium.swap_base_in_compact` | 17 | 2 |
| [`pre_initialize`](./instructions/pre_initialize.md) | `solana.raydium.pre_initialize` | 14 | 1 |
| [`swap_base_out`](./instructions/swap_base_out.md) | `solana.raydium.swap_base_out` | 18 | 2 |
| [`simulate_info`](./instructions/simulate_info.md) | `solana.raydium.simulate_info` | 8 | 3 |
| [`admin_cancel_orders`](./instructions/admin_cancel_orders.md) | `solana.raydium.admin_cancel_orders` | 17 | 1 |
| [`create_config_account`](./instructions/create_config_account.md) | `solana.raydium.create_config_account` | 5 | 0 |
| [`update_config_account`](./instructions/update_config_account.md) | `solana.raydium.update_config_account` | 2 | 2 |
| [`swap_base_in_v2`](./instructions/swap_base_in_v2.md) | `solana.raydium.swap_base_in_v2` | 8 | 2 |
| [`swap_base_out_v2`](./instructions/swap_base_out_v2.md) | `solana.raydium.swap_base_out_v2` | 8 | 2 |

## Related programs

- [Raydium CLMM](../raydium_clmm/README.md) — Raydium's concentrated liquidity for capital-efficient trading
- [Raydium CPMM](../raydium_cpmm/README.md) — Raydium's constant product pools for broad token coverage
- [Raydium Launchpad](../raydium_launchpad/README.md) — Raydium's token launch platform with built-in liquidity

## Keywords

`raydium api` · `raydium swap data` · `raydium amm data` · `raydium solana dex` · `raydium arbitrage`

> ### Stream Raydium AMM in production
>
> Every Raydium AMM instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Raydium AMM on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium)

---

<sub>Reference for the Raydium AMM program (`675kPX9MHTjS2zt1qfr1NYHuzeLXfQM9H24wFSUt1Mp8`). Live page: [https://nolimitnodes.com/products/program-streams/raydium](https://nolimitnodes.com/products/program-streams/raydium). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
