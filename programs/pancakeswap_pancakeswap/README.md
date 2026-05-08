<sub>[home](../../README.md) · [programs](../README.md) · pancakeswap_pancakeswap</sub>

# PancakeSwap

> Multi-chain DEX now live on Solana

Stream every PancakeSwap interaction on Solana. Swaps, pool operations, liquidity management, farming, and reward distribution. 38 decoded streams for PancakeSwap's Solana deployment.

Stream every `pancakeswap_pancakeswap` instruction and event over gRPC. 27 decoded instructions, 11 decoded events, 38 total topics under the `solana.pancakeswap_pancakeswap.*` namespace. [View PancakeSwap on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/pancakeswap_pancakeswap)

## Program facts

| | |
|---|---|
| Program ID | `HpNfyc2Saw7RKkQd8nEL4khUcuPhQ7WwY1B2qjx8jxFq` |
| Topic prefix | `solana.pancakeswap_pancakeswap.*` |
| Instructions | 27 |
| Events | 11 |
| Total streams | 38 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/pancakeswap_pancakeswap](https://nolimitnodes.com/products/program-streams/pancakeswap_pancakeswap) |

## Use cases

- PancakeSwap volume tracking on Solana
- Cross-DEX arbitrage
- LP analytics
- Farm reward monitoring
- New pool detection

## Instructions (27)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`close_position`](./instructions/close_position.md) | `solana.pancakeswap_pancakeswap.close_position` | 6 | 0 |
| [`collect_fund_fee`](./instructions/collect_fund_fee.md) | `solana.pancakeswap_pancakeswap.collect_fund_fee` | 11 | 2 |
| [`collect_protocol_fee`](./instructions/collect_protocol_fee.md) | `solana.pancakeswap_pancakeswap.collect_protocol_fee` | 11 | 2 |
| [`collect_remaining_rewards`](./instructions/collect_remaining_rewards.md) | `solana.pancakeswap_pancakeswap.collect_remaining_rewards` | 8 | 1 |
| [`create_amm_config`](./instructions/create_amm_config.md) | `solana.pancakeswap_pancakeswap.create_amm_config` | 3 | 5 |
| [`create_operation_account`](./instructions/create_operation_account.md) | `solana.pancakeswap_pancakeswap.create_operation_account` | 3 | 0 |
| [`create_permissionless_farm_switch`](./instructions/create_permissionless_farm_switch.md) | `solana.pancakeswap_pancakeswap.create_permissionless_farm_switch` | 3 | 0 |
| [`create_pool`](./instructions/create_pool.md) | `solana.pancakeswap_pancakeswap.create_pool` | 13 | 2 |
| [`create_support_mint_associated`](./instructions/create_support_mint_associated.md) | `solana.pancakeswap_pancakeswap.create_support_mint_associated` | 4 | 0 |
| [`decrease_liquidity`](./instructions/decrease_liquidity.md) | `solana.pancakeswap_pancakeswap.decrease_liquidity` | 12 | 3 |
| [`decrease_liquidity_v2`](./instructions/decrease_liquidity_v2.md) | `solana.pancakeswap_pancakeswap.decrease_liquidity_v2` | 16 | 3 |
| [`increase_liquidity`](./instructions/increase_liquidity.md) | `solana.pancakeswap_pancakeswap.increase_liquidity` | 12 | 3 |
| [`increase_liquidity_v2`](./instructions/increase_liquidity_v2.md) | `solana.pancakeswap_pancakeswap.increase_liquidity_v2` | 15 | 4 |
| [`initialize_reward`](./instructions/initialize_reward.md) | `solana.pancakeswap_pancakeswap.initialize_reward` | 11 | 3 |
| [`open_position`](./instructions/open_position.md) | `solana.pancakeswap_pancakeswap.open_position` | 19 | 7 |
| [`open_position_v2`](./instructions/open_position_v2.md) | `solana.pancakeswap_pancakeswap.open_position_v2` | 22 | 9 |
| [`open_position_with_token22_nft`](./instructions/open_position_with_token22_nft.md) | `solana.pancakeswap_pancakeswap.open_position_with_token22_nft` | 20 | 9 |
| [`set_reward_params`](./instructions/set_reward_params.md) | `solana.pancakeswap_pancakeswap.set_reward_params` | 6 | 4 |
| [`swap`](./instructions/swap.md) | `solana.pancakeswap_pancakeswap.swap` | 10 | 4 |
| [`swap_router_base_in`](./instructions/swap_router_base_in.md) | `solana.pancakeswap_pancakeswap.swap_router_base_in` | 6 | 2 |
| [`swap_v2`](./instructions/swap_v2.md) | `solana.pancakeswap_pancakeswap.swap_v2` | 13 | 4 |
| [`toggle_permissionless_farm_switch`](./instructions/toggle_permissionless_farm_switch.md) | `solana.pancakeswap_pancakeswap.toggle_permissionless_farm_switch` | 3 | 1 |
| [`transfer_reward_owner`](./instructions/transfer_reward_owner.md) | `solana.pancakeswap_pancakeswap.transfer_reward_owner` | 2 | 1 |
| [`update_amm_config`](./instructions/update_amm_config.md) | `solana.pancakeswap_pancakeswap.update_amm_config` | 2 | 2 |
| [`update_operation_account`](./instructions/update_operation_account.md) | `solana.pancakeswap_pancakeswap.update_operation_account` | 3 | 2 |
| [`update_pool_status`](./instructions/update_pool_status.md) | `solana.pancakeswap_pancakeswap.update_pool_status` | 2 | 1 |
| [`update_reward_infos`](./instructions/update_reward_infos.md) | `solana.pancakeswap_pancakeswap.update_reward_infos` | 1 | 0 |

## Events (11)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`collect_personal_fee_event`](./events/collect_personal_fee_event.md) | `solana.pancakeswap_pancakeswap.collect_personal_fee_event` | 5 |
| [`collect_protocol_fee_event`](./events/collect_protocol_fee_event.md) | `solana.pancakeswap_pancakeswap.collect_protocol_fee_event` | 5 |
| [`config_change_event`](./events/config_change_event.md) | `solana.pancakeswap_pancakeswap.config_change_event` | 7 |
| [`create_personal_position_event`](./events/create_personal_position_event.md) | `solana.pancakeswap_pancakeswap.create_personal_position_event` | 10 |
| [`decrease_liquidity_event`](./events/decrease_liquidity_event.md) | `solana.pancakeswap_pancakeswap.decrease_liquidity_event` | 9 |
| [`increase_liquidity_event`](./events/increase_liquidity_event.md) | `solana.pancakeswap_pancakeswap.increase_liquidity_event` | 6 |
| [`liquidity_calculate_event`](./events/liquidity_calculate_event.md) | `solana.pancakeswap_pancakeswap.liquidity_calculate_event` | 9 |
| [`liquidity_change_event`](./events/liquidity_change_event.md) | `solana.pancakeswap_pancakeswap.liquidity_change_event` | 6 |
| [`pool_created_event`](./events/pool_created_event.md) | `solana.pancakeswap_pancakeswap.pool_created_event` | 8 |
| [`swap_event`](./events/swap_event.md) | `solana.pancakeswap_pancakeswap.swap_event` | 12 |
| [`update_reward_infos_event`](./events/update_reward_infos_event.md) | `solana.pancakeswap_pancakeswap.update_reward_infos_event` | 1 |

## Related programs

- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool
- [Raydium AMM](../raydium/README.md) — Solana's original and largest automated market maker

## Keywords

`pancakeswap solana api` · `pancakeswap solana data` · `pancakeswap dex solana`

> ### Stream PancakeSwap in production
>
> Every PancakeSwap instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View PancakeSwap on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/pancakeswap_pancakeswap)

---

<sub>Reference for the PancakeSwap program (`HpNfyc2Saw7RKkQd8nEL4khUcuPhQ7WwY1B2qjx8jxFq`). Live page: [https://nolimitnodes.com/products/program-streams/pancakeswap_pancakeswap](https://nolimitnodes.com/products/program-streams/pancakeswap_pancakeswap). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
