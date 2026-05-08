<sub>[home](../../README.md) · [programs](../README.md) · raydium_clmm</sub>

# Raydium CLMM

> Raydium's concentrated liquidity for capital-efficient trading

Stream every Raydium CLMM interaction. Swaps, position management, tick operations, reward claims, and protocol fees. 36 decoded streams covering Raydium's concentrated liquidity pools used by the most active Solana traders.

Stream every `raydium_clmm` instruction and event over gRPC. 25 decoded instructions, 11 decoded events, 36 total topics under the `solana.raydium_clmm.*` namespace. [View Raydium CLMM on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_clmm)

## Program facts

| | |
|---|---|
| Program ID | `CAMMCzo5YL8w4VFF8KVHrK22GGUsp5VTaW7grrKgrWqK` |
| Topic prefix | `solana.raydium_clmm.*` |
| Instructions | 25 |
| Events | 11 |
| Total streams | 36 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/raydium_clmm](https://nolimitnodes.com/products/program-streams/raydium_clmm) |

## Use cases

- Concentrated liquidity position management
- Tick-level price analytics
- Fee and reward optimization
- Cross-DEX CL arbitrage (vs Orca Whirlpool)
- Automated range rebalancing

## Instructions (25)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`close_position`](./instructions/close_position.md) | `solana.raydium_clmm.close_position` | 6 | 0 |
| [`collect_fund_fee`](./instructions/collect_fund_fee.md) | `solana.raydium_clmm.collect_fund_fee` | 11 | 2 |
| [`collect_protocol_fee`](./instructions/collect_protocol_fee.md) | `solana.raydium_clmm.collect_protocol_fee` | 11 | 2 |
| [`collect_remaining_rewards`](./instructions/collect_remaining_rewards.md) | `solana.raydium_clmm.collect_remaining_rewards` | 8 | 1 |
| [`create_amm_config`](./instructions/create_amm_config.md) | `solana.raydium_clmm.create_amm_config` | 3 | 5 |
| [`create_operation_account`](./instructions/create_operation_account.md) | `solana.raydium_clmm.create_operation_account` | 3 | 0 |
| [`create_pool`](./instructions/create_pool.md) | `solana.raydium_clmm.create_pool` | 13 | 2 |
| [`create_support_mint_associated`](./instructions/create_support_mint_associated.md) | `solana.raydium_clmm.create_support_mint_associated` | 4 | 0 |
| [`decrease_liquidity`](./instructions/decrease_liquidity.md) | `solana.raydium_clmm.decrease_liquidity` | 12 | 3 |
| [`decrease_liquidity_v2`](./instructions/decrease_liquidity_v2.md) | `solana.raydium_clmm.decrease_liquidity_v2` | 16 | 3 |
| [`increase_liquidity`](./instructions/increase_liquidity.md) | `solana.raydium_clmm.increase_liquidity` | 12 | 3 |
| [`increase_liquidity_v2`](./instructions/increase_liquidity_v2.md) | `solana.raydium_clmm.increase_liquidity_v2` | 15 | 4 |
| [`initialize_reward`](./instructions/initialize_reward.md) | `solana.raydium_clmm.initialize_reward` | 10 | 3 |
| [`open_position`](./instructions/open_position.md) | `solana.raydium_clmm.open_position` | 19 | 7 |
| [`open_position_v2`](./instructions/open_position_v2.md) | `solana.raydium_clmm.open_position_v2` | 22 | 9 |
| [`open_position_with_token22_nft`](./instructions/open_position_with_token22_nft.md) | `solana.raydium_clmm.open_position_with_token22_nft` | 20 | 9 |
| [`set_reward_params`](./instructions/set_reward_params.md) | `solana.raydium_clmm.set_reward_params` | 6 | 4 |
| [`swap`](./instructions/swap.md) | `solana.raydium_clmm.swap` | 10 | 4 |
| [`swap_router_base_in`](./instructions/swap_router_base_in.md) | `solana.raydium_clmm.swap_router_base_in` | 6 | 2 |
| [`swap_v2`](./instructions/swap_v2.md) | `solana.raydium_clmm.swap_v2` | 13 | 4 |
| [`transfer_reward_owner`](./instructions/transfer_reward_owner.md) | `solana.raydium_clmm.transfer_reward_owner` | 2 | 1 |
| [`update_amm_config`](./instructions/update_amm_config.md) | `solana.raydium_clmm.update_amm_config` | 2 | 2 |
| [`update_operation_account`](./instructions/update_operation_account.md) | `solana.raydium_clmm.update_operation_account` | 3 | 2 |
| [`update_pool_status`](./instructions/update_pool_status.md) | `solana.raydium_clmm.update_pool_status` | 2 | 1 |
| [`update_reward_infos`](./instructions/update_reward_infos.md) | `solana.raydium_clmm.update_reward_infos` | 1 | 0 |

## Events (11)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`collect_personal_fee_event`](./events/collect_personal_fee_event.md) | `solana.raydium_clmm.collect_personal_fee_event` | 5 |
| [`collect_protocol_fee_event`](./events/collect_protocol_fee_event.md) | `solana.raydium_clmm.collect_protocol_fee_event` | 5 |
| [`config_change_event`](./events/config_change_event.md) | `solana.raydium_clmm.config_change_event` | 7 |
| [`create_personal_position_event`](./events/create_personal_position_event.md) | `solana.raydium_clmm.create_personal_position_event` | 10 |
| [`decrease_liquidity_event`](./events/decrease_liquidity_event.md) | `solana.raydium_clmm.decrease_liquidity_event` | 9 |
| [`increase_liquidity_event`](./events/increase_liquidity_event.md) | `solana.raydium_clmm.increase_liquidity_event` | 6 |
| [`liquidity_calculate_event`](./events/liquidity_calculate_event.md) | `solana.raydium_clmm.liquidity_calculate_event` | 9 |
| [`liquidity_change_event`](./events/liquidity_change_event.md) | `solana.raydium_clmm.liquidity_change_event` | 6 |
| [`pool_created_event`](./events/pool_created_event.md) | `solana.raydium_clmm.pool_created_event` | 8 |
| [`swap_event`](./events/swap_event.md) | `solana.raydium_clmm.swap_event` | 12 |
| [`update_reward_infos_event`](./events/update_reward_infos_event.md) | `solana.raydium_clmm.update_reward_infos_event` | 1 |

## Related programs

- [Raydium AMM](../raydium/README.md) — Solana's original and largest automated market maker
- [Raydium CPMM](../raydium_cpmm/README.md) — Raydium's constant product pools for broad token coverage
- [Orca Whirlpool](../orca_whirlpool/README.md) — The concentrated liquidity DEX for Solana's biggest pairs

## Keywords

`raydium clmm` · `raydium concentrated liquidity` · `raydium clmm api` · `solana concentrated liquidity`

> ### Stream Raydium CLMM in production
>
> Every Raydium CLMM instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Raydium CLMM on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_clmm)

---

<sub>Reference for the Raydium CLMM program (`CAMMCzo5YL8w4VFF8KVHrK22GGUsp5VTaW7grrKgrWqK`). Live page: [https://nolimitnodes.com/products/program-streams/raydium_clmm](https://nolimitnodes.com/products/program-streams/raydium_clmm). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
