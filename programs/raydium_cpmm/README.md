<sub>[home](../../README.md) · [programs](../README.md) · raydium_cpmm</sub>

# Raydium CPMM

> Raydium's constant product pools for broad token coverage

Stream every Raydium CPMM interaction. Swaps, pool creation, liquidity operations, and fee collection. 16 decoded streams for Raydium's constant product market maker pools.

Stream every `raydium_cpmm` instruction and event over gRPC. 14 decoded instructions, 2 decoded events, 16 total topics under the `solana.raydium_cpmm.*` namespace. [View Raydium CPMM on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_cpmm)

## Program facts

| | |
|---|---|
| Program ID | `CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C` |
| Topic prefix | `solana.raydium_cpmm.*` |
| Instructions | 14 |
| Events | 2 |
| Total streams | 16 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/raydium_cpmm](https://nolimitnodes.com/products/program-streams/raydium_cpmm) |

## Use cases

- New pool detection and early trading
- Swap monitoring and analytics
- LP performance tracking
- Arbitrage against AMM v4 and CLMM

## Instructions (14)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`close_permission_pda`](./instructions/close_permission_pda.md) | `solana.raydium_cpmm.close_permission_pda` | 4 | 0 |
| [`collect_creator_fee`](./instructions/collect_creator_fee.md) | `solana.raydium_cpmm.collect_creator_fee` | 14 | 0 |
| [`collect_fund_fee`](./instructions/collect_fund_fee.md) | `solana.raydium_cpmm.collect_fund_fee` | 12 | 2 |
| [`collect_protocol_fee`](./instructions/collect_protocol_fee.md) | `solana.raydium_cpmm.collect_protocol_fee` | 12 | 2 |
| [`create_amm_config`](./instructions/create_amm_config.md) | `solana.raydium_cpmm.create_amm_config` | 3 | 6 |
| [`create_permission_pda`](./instructions/create_permission_pda.md) | `solana.raydium_cpmm.create_permission_pda` | 4 | 0 |
| [`deposit`](./instructions/deposit.md) | `solana.raydium_cpmm.deposit` | 13 | 3 |
| [`initialize`](./instructions/initialize.md) | `solana.raydium_cpmm.initialize` | 20 | 3 |
| [`initialize_with_permission`](./instructions/initialize_with_permission.md) | `solana.raydium_cpmm.initialize_with_permission` | 21 | 4 |
| [`swap_base_input`](./instructions/swap_base_input.md) | `solana.raydium_cpmm.swap_base_input` | 13 | 2 |
| [`swap_base_output`](./instructions/swap_base_output.md) | `solana.raydium_cpmm.swap_base_output` | 13 | 2 |
| [`update_amm_config`](./instructions/update_amm_config.md) | `solana.raydium_cpmm.update_amm_config` | 2 | 2 |
| [`update_pool_status`](./instructions/update_pool_status.md) | `solana.raydium_cpmm.update_pool_status` | 2 | 1 |
| [`withdraw`](./instructions/withdraw.md) | `solana.raydium_cpmm.withdraw` | 14 | 3 |

## Events (2)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`lp_change_event`](./events/lp_change_event.md) | `solana.raydium_cpmm.lp_change_event` | 9 |
| [`swap_event`](./events/swap_event.md) | `solana.raydium_cpmm.swap_event` | 13 |

## Related programs

- [Raydium AMM](../raydium/README.md) — Solana's original and largest automated market maker
- [Raydium CLMM](../raydium_clmm/README.md) — Raydium's concentrated liquidity for capital-efficient trading

## Keywords

`raydium cpmm` · `raydium cpmm api` · `raydium constant product`

> ### Stream Raydium CPMM in production
>
> Every Raydium CPMM instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Raydium CPMM on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_cpmm)

---

<sub>Reference for the Raydium CPMM program (`CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C`). Live page: [https://nolimitnodes.com/products/program-streams/raydium_cpmm](https://nolimitnodes.com/products/program-streams/raydium_cpmm). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
