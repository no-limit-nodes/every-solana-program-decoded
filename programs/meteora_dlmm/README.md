<sub>[home](../../README.md) · [programs](../README.md) · meteora_dlmm</sub>

# Meteora DLMM

> Dynamic liquidity with dynamic fees that adapt to volatility

Stream every Meteora DLMM interaction. Swaps, bin management, position operations, reward claims, and fee collection. 99 decoded streams for Meteora's flagship dynamic liquidity market maker, which adjusts fees based on real-time market conditions.

Stream every `meteora_dlmm` instruction and event over gRPC. 74 decoded instructions, 25 decoded events, 99 total topics under the `solana.meteora_dlmm.*` namespace. [View Meteora DLMM on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_dlmm)

## Program facts

| | |
|---|---|
| Program ID | `LBUZKhRxPF3XUpBCjp4YzTKgLccjZhTSDM9YuVaPwxo` |
| Topic prefix | `solana.meteora_dlmm.*` |
| Instructions | 74 |
| Events | 25 |
| Total streams | 99 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/meteora_dlmm](https://nolimitnodes.com/products/program-streams/meteora_dlmm) |

## Use cases

- Dynamic fee arbitrage opportunities
- Bin-level position management
- Volatility-adjusted LP strategies
- Cross-DEX pricing comparison
- New DLMM pool detection
- Fee dynamics research

## Instructions (74)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`add_liquidity`](./instructions/add_liquidity.md) | `solana.meteora_dlmm.add_liquidity` | 16 | 1 |
| [`add_liquidity2`](./instructions/add_liquidity2.md) | `solana.meteora_dlmm.add_liquidity2` | 14 | 2 |
| [`add_liquidity_by_strategy`](./instructions/add_liquidity_by_strategy.md) | `solana.meteora_dlmm.add_liquidity_by_strategy` | 16 | 1 |
| [`add_liquidity_by_strategy2`](./instructions/add_liquidity_by_strategy2.md) | `solana.meteora_dlmm.add_liquidity_by_strategy2` | 14 | 2 |
| [`add_liquidity_by_strategy_one_side`](./instructions/add_liquidity_by_strategy_one_side.md) | `solana.meteora_dlmm.add_liquidity_by_strategy_one_side` | 12 | 4 |
| [`add_liquidity_by_weight`](./instructions/add_liquidity_by_weight.md) | `solana.meteora_dlmm.add_liquidity_by_weight` | 16 | 5 |
| [`add_liquidity_one_side`](./instructions/add_liquidity_one_side.md) | `solana.meteora_dlmm.add_liquidity_one_side` | 12 | 4 |
| [`add_liquidity_one_side_precise`](./instructions/add_liquidity_one_side_precise.md) | `solana.meteora_dlmm.add_liquidity_one_side_precise` | 12 | 2 |
| [`add_liquidity_one_side_precise2`](./instructions/add_liquidity_one_side_precise2.md) | `solana.meteora_dlmm.add_liquidity_one_side_precise2` | 10 | 4 |
| [`claim_fee`](./instructions/claim_fee.md) | `solana.meteora_dlmm.claim_fee` | 14 | 0 |
| [`claim_fee2`](./instructions/claim_fee2.md) | `solana.meteora_dlmm.claim_fee2` | 14 | 3 |
| [`claim_reward`](./instructions/claim_reward.md) | `solana.meteora_dlmm.claim_reward` | 11 | 1 |
| [`claim_reward2`](./instructions/claim_reward2.md) | `solana.meteora_dlmm.claim_reward2` | 10 | 4 |
| [`close_claim_fee_operator_account`](./instructions/close_claim_fee_operator_account.md) | `solana.meteora_dlmm.close_claim_fee_operator_account` | 3 | 0 |
| [`close_operator_account`](./instructions/close_operator_account.md) | `solana.meteora_dlmm.close_operator_account` | 3 | 0 |
| [`close_position`](./instructions/close_position.md) | `solana.meteora_dlmm.close_position` | 8 | 0 |
| [`close_position2`](./instructions/close_position2.md) | `solana.meteora_dlmm.close_position2` | 5 | 0 |
| [`close_position_if_empty`](./instructions/close_position_if_empty.md) | `solana.meteora_dlmm.close_position_if_empty` | 5 | 0 |
| [`close_preset_parameter`](./instructions/close_preset_parameter.md) | `solana.meteora_dlmm.close_preset_parameter` | 4 | 0 |
| [`close_preset_parameter2`](./instructions/close_preset_parameter2.md) | `solana.meteora_dlmm.close_preset_parameter2` | 4 | 0 |
| [`close_token_badge`](./instructions/close_token_badge.md) | `solana.meteora_dlmm.close_token_badge` | 4 | 0 |
| [`create_operator_account`](./instructions/create_operator_account.md) | `solana.meteora_dlmm.create_operator_account` | 5 | 1 |
| [`decrease_position_length`](./instructions/decrease_position_length.md) | `solana.meteora_dlmm.decrease_position_length` | 6 | 2 |
| [`for_idl_type_generation_do_not_call`](./instructions/for_idl_type_generation_do_not_call.md) | `solana.meteora_dlmm.for_idl_type_generation_do_not_call` | 1 | 6 |
| [`fund_reward`](./instructions/fund_reward.md) | `solana.meteora_dlmm.fund_reward` | 9 | 4 |
| [`go_to_a_bin`](./instructions/go_to_a_bin.md) | `solana.meteora_dlmm.go_to_a_bin` | 6 | 1 |
| [`increase_oracle_length`](./instructions/increase_oracle_length.md) | `solana.meteora_dlmm.increase_oracle_length` | 5 | 1 |
| [`increase_position_length`](./instructions/increase_position_length.md) | `solana.meteora_dlmm.increase_position_length` | 7 | 2 |
| [`increase_position_length2`](./instructions/increase_position_length2.md) | `solana.meteora_dlmm.increase_position_length2` | 7 | 1 |
| [`initialize_bin_array`](./instructions/initialize_bin_array.md) | `solana.meteora_dlmm.initialize_bin_array` | 4 | 1 |
| [`initialize_bin_array_bitmap_extension`](./instructions/initialize_bin_array_bitmap_extension.md) | `solana.meteora_dlmm.initialize_bin_array_bitmap_extension` | 5 | 0 |
| [`initialize_customizable_permissionless_lb_pair`](./instructions/initialize_customizable_permissionless_lb_pair.md) | `solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair` | 14 | 1 |
| [`initialize_customizable_permissionless_lb_pair2`](./instructions/initialize_customizable_permissionless_lb_pair2.md) | `solana.meteora_dlmm.initialize_customizable_permissionless_lb_pair2` | 17 | 1 |
| [`initialize_lb_pair`](./instructions/initialize_lb_pair.md) | `solana.meteora_dlmm.initialize_lb_pair` | 14 | 2 |
| [`initialize_lb_pair2`](./instructions/initialize_lb_pair2.md) | `solana.meteora_dlmm.initialize_lb_pair2` | 16 | 2 |
| [`initialize_permission_lb_pair`](./instructions/initialize_permission_lb_pair.md) | `solana.meteora_dlmm.initialize_permission_lb_pair` | 18 | 6 |
| [`initialize_position`](./instructions/initialize_position.md) | `solana.meteora_dlmm.initialize_position` | 8 | 2 |
| [`initialize_position2`](./instructions/initialize_position2.md) | `solana.meteora_dlmm.initialize_position2` | 7 | 2 |
| [`initialize_position_by_operator`](./instructions/initialize_position_by_operator.md) | `solana.meteora_dlmm.initialize_position_by_operator` | 11 | 4 |
| [`initialize_position_pda`](./instructions/initialize_position_pda.md) | `solana.meteora_dlmm.initialize_position_pda` | 9 | 2 |
| [`initialize_preset_parameter`](./instructions/initialize_preset_parameter.md) | `solana.meteora_dlmm.initialize_preset_parameter` | 5 | 11 |
| [`initialize_reward`](./instructions/initialize_reward.md) | `solana.meteora_dlmm.initialize_reward` | 11 | 3 |
| [`initialize_token_badge`](./instructions/initialize_token_badge.md) | `solana.meteora_dlmm.initialize_token_badge` | 6 | 0 |
| [`migrate_position`](./instructions/migrate_position.md) | `solana.meteora_dlmm.migrate_position` | 10 | 0 |
| [`rebalance_liquidity`](./instructions/rebalance_liquidity.md) | `solana.meteora_dlmm.rebalance_liquidity` | 17 | 13 |
| [`remove_all_liquidity`](./instructions/remove_all_liquidity.md) | `solana.meteora_dlmm.remove_all_liquidity` | 16 | 0 |
| [`remove_liquidity`](./instructions/remove_liquidity.md) | `solana.meteora_dlmm.remove_liquidity` | 16 | 1 |
| [`remove_liquidity2`](./instructions/remove_liquidity2.md) | `solana.meteora_dlmm.remove_liquidity2` | 15 | 2 |
| [`remove_liquidity_by_range`](./instructions/remove_liquidity_by_range.md) | `solana.meteora_dlmm.remove_liquidity_by_range` | 16 | 3 |
| [`remove_liquidity_by_range2`](./instructions/remove_liquidity_by_range2.md) | `solana.meteora_dlmm.remove_liquidity_by_range2` | 15 | 4 |
| [`reset_bin_array_tombstone_fields`](./instructions/reset_bin_array_tombstone_fields.md) | `solana.meteora_dlmm.reset_bin_array_tombstone_fields` | 4 | 0 |
| [`reset_pool_tombstone_fields`](./instructions/reset_pool_tombstone_fields.md) | `solana.meteora_dlmm.reset_pool_tombstone_fields` | 3 | 0 |
| [`reset_position_tombstone_fields`](./instructions/reset_position_tombstone_fields.md) | `solana.meteora_dlmm.reset_position_tombstone_fields` | 3 | 0 |
| [`set_activation_point`](./instructions/set_activation_point.md) | `solana.meteora_dlmm.set_activation_point` | 2 | 1 |
| [`set_pair_status`](./instructions/set_pair_status.md) | `solana.meteora_dlmm.set_pair_status` | 3 | 1 |
| [`set_pair_status_permissionless`](./instructions/set_pair_status_permissionless.md) | `solana.meteora_dlmm.set_pair_status_permissionless` | 2 | 1 |
| [`set_pre_activation_duration`](./instructions/set_pre_activation_duration.md) | `solana.meteora_dlmm.set_pre_activation_duration` | 2 | 1 |
| [`set_pre_activation_swap_address`](./instructions/set_pre_activation_swap_address.md) | `solana.meteora_dlmm.set_pre_activation_swap_address` | 2 | 1 |
| [`swap`](./instructions/swap.md) | `solana.meteora_dlmm.swap` | 15 | 2 |
| [`swap2`](./instructions/swap2.md) | `solana.meteora_dlmm.swap2` | 16 | 3 |
| [`swap_exact_out`](./instructions/swap_exact_out.md) | `solana.meteora_dlmm.swap_exact_out` | 15 | 2 |
| [`swap_exact_out2`](./instructions/swap_exact_out2.md) | `solana.meteora_dlmm.swap_exact_out2` | 16 | 3 |
| [`swap_with_price_impact`](./instructions/swap_with_price_impact.md) | `solana.meteora_dlmm.swap_with_price_impact` | 15 | 3 |
| [`swap_with_price_impact2`](./instructions/swap_with_price_impact2.md) | `solana.meteora_dlmm.swap_with_price_impact2` | 16 | 4 |
| [`update_base_fee_parameters`](./instructions/update_base_fee_parameters.md) | `solana.meteora_dlmm.update_base_fee_parameters` | 5 | 3 |
| [`update_dynamic_fee_parameters`](./instructions/update_dynamic_fee_parameters.md) | `solana.meteora_dlmm.update_dynamic_fee_parameters` | 5 | 5 |
| [`update_fees_and_reward2`](./instructions/update_fees_and_reward2.md) | `solana.meteora_dlmm.update_fees_and_reward2` | 3 | 2 |
| [`update_fees_and_rewards`](./instructions/update_fees_and_rewards.md) | `solana.meteora_dlmm.update_fees_and_rewards` | 5 | 0 |
| [`update_position_operator`](./instructions/update_position_operator.md) | `solana.meteora_dlmm.update_position_operator` | 4 | 1 |
| [`update_reward_duration`](./instructions/update_reward_duration.md) | `solana.meteora_dlmm.update_reward_duration` | 6 | 2 |
| [`update_reward_funder`](./instructions/update_reward_funder.md) | `solana.meteora_dlmm.update_reward_funder` | 5 | 2 |
| [`withdraw_ineligible_reward`](./instructions/withdraw_ineligible_reward.md) | `solana.meteora_dlmm.withdraw_ineligible_reward` | 10 | 2 |
| [`withdraw_protocol_fee`](./instructions/withdraw_protocol_fee.md) | `solana.meteora_dlmm.withdraw_protocol_fee` | 11 | 3 |
| [`zap_protocol_fee`](./instructions/zap_protocol_fee.md) | `solana.meteora_dlmm.zap_protocol_fee` | 8 | 2 |

## Events (25)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`add_liquidity`](./events/add_liquidity.md) | `solana.meteora_dlmm.add_liquidity_event` | 5 |
| [`claim_fee`](./events/claim_fee.md) | `solana.meteora_dlmm.claim_fee_event` | 5 |
| [`claim_fee2`](./events/claim_fee2.md) | `solana.meteora_dlmm.claim_fee2_event` | 6 |
| [`claim_reward`](./events/claim_reward.md) | `solana.meteora_dlmm.claim_reward_event` | 5 |
| [`claim_reward2`](./events/claim_reward2.md) | `solana.meteora_dlmm.claim_reward2_event` | 6 |
| [`composition_fee`](./events/composition_fee.md) | `solana.meteora_dlmm.composition_fee_event` | 6 |
| [`decrease_position_length`](./events/decrease_position_length.md) | `solana.meteora_dlmm.decrease_position_length_event` | 5 |
| [`dynamic_fee_parameter_update`](./events/dynamic_fee_parameter_update.md) | `solana.meteora_dlmm.dynamic_fee_parameter_update_event` | 6 |
| [`fee_parameter_update`](./events/fee_parameter_update.md) | `solana.meteora_dlmm.fee_parameter_update_event` | 3 |
| [`fund_reward`](./events/fund_reward.md) | `solana.meteora_dlmm.fund_reward_event` | 4 |
| [`go_to_a_bin`](./events/go_to_a_bin.md) | `solana.meteora_dlmm.go_to_a_bin_event` | 3 |
| [`increase_observation`](./events/increase_observation.md) | `solana.meteora_dlmm.increase_observation_event` | 2 |
| [`increase_position_length`](./events/increase_position_length.md) | `solana.meteora_dlmm.increase_position_length_event` | 5 |
| [`initialize_reward`](./events/initialize_reward.md) | `solana.meteora_dlmm.initialize_reward_event` | 5 |
| [`lb_pair_create`](./events/lb_pair_create.md) | `solana.meteora_dlmm.lb_pair_create_event` | 4 |
| [`position_close`](./events/position_close.md) | `solana.meteora_dlmm.position_close_event` | 2 |
| [`position_create`](./events/position_create.md) | `solana.meteora_dlmm.position_create_event` | 3 |
| [`rebalancing`](./events/rebalancing.md) | `solana.meteora_dlmm.rebalancing_event` | 15 |
| [`remove_liquidity`](./events/remove_liquidity.md) | `solana.meteora_dlmm.remove_liquidity_event` | 5 |
| [`swap`](./events/swap.md) | `solana.meteora_dlmm.swap_event` | 11 |
| [`update_position_lock_release_point`](./events/update_position_lock_release_point.md) | `solana.meteora_dlmm.update_position_lock_release_point_event` | 5 |
| [`update_position_operator`](./events/update_position_operator.md) | `solana.meteora_dlmm.update_position_operator_event` | 3 |
| [`update_reward_duration`](./events/update_reward_duration.md) | `solana.meteora_dlmm.update_reward_duration_event` | 4 |
| [`update_reward_funder`](./events/update_reward_funder.md) | `solana.meteora_dlmm.update_reward_funder_event` | 4 |
| [`withdraw_ineligible_reward`](./events/withdraw_ineligible_reward.md) | `solana.meteora_dlmm.withdraw_ineligible_reward_event` | 3 |

## Related programs

- [Meteora Pools](../meteora_pools/README.md) — Standard constant product pools on Meteora
- [Meteora AMM](../meteora_amm/README.md) — Meteora's automated market maker with multi-pool architecture
- [Meteora Vault](../meteora_vault/README.md) — Yield vaults and strategy management on Meteora

## Keywords

`meteora dlmm api` · `meteora dynamic liquidity` · `meteora solana` · `meteora dlmm data`

> ### Stream Meteora DLMM in production
>
> Every Meteora DLMM instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Meteora DLMM on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_dlmm)

---

<sub>Reference for the Meteora DLMM program (`LBUZKhRxPF3XUpBCjp4YzTKgLccjZhTSDM9YuVaPwxo`). Live page: [https://nolimitnodes.com/products/program-streams/meteora_dlmm](https://nolimitnodes.com/products/program-streams/meteora_dlmm). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
