<sub>[home](../../README.md) · [programs](../README.md) · orca_whirlpool</sub>

# Orca Whirlpool

> The concentrated liquidity DEX for Solana's biggest pairs

Stream every Orca Whirlpool interaction. Swaps, position opens and closes, liquidity operations, reward harvests, and tick management. 72 decoded streams for the DEX that dominates SOL/USDC and large cap Solana trading.

Stream every `orca_whirlpool` instruction and event over gRPC. 66 decoded instructions, 6 decoded events, 72 total topics under the `solana.orca_whirlpool.*` namespace. [View Orca Whirlpool on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/orca_whirlpool)

## Program facts

| | |
|---|---|
| Program ID | `whirLbMiicVdio4qvUfM5KAg6Ct8VwpYzGff3uctyCc` |
| Topic prefix | `solana.orca_whirlpool.*` |
| Instructions | 66 |
| Events | 6 |
| Total streams | 72 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/orca_whirlpool](https://nolimitnodes.com/products/program-streams/orca_whirlpool) |

## Use cases

- Large cap token arbitrage and price feeds
- Concentrated liquidity position management
- Whale trade tracking on major pairs
- Real-time SOL/USDC price oracles
- Fee and reward optimization for LPs
- Cross-DEX routing analysis

## Instructions (66)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`close_bundled_position`](./instructions/close_bundled_position.md) | `solana.orca_whirlpool.close_bundled_position` | 6 | 1 |
| [`close_position`](./instructions/close_position.md) | `solana.orca_whirlpool.close_position` | 7 | 0 |
| [`close_position_with_token_extensions`](./instructions/close_position_with_token_extensions.md) | `solana.orca_whirlpool.close_position_with_token_extensions` | 7 | 0 |
| [`collect_fees`](./instructions/collect_fees.md) | `solana.orca_whirlpool.collect_fees` | 10 | 0 |
| [`collect_fees_v2`](./instructions/collect_fees_v2.md) | `solana.orca_whirlpool.collect_fees_v2` | 14 | 1 |
| [`collect_protocol_fees`](./instructions/collect_protocol_fees.md) | `solana.orca_whirlpool.collect_protocol_fees` | 9 | 0 |
| [`collect_protocol_fees_v2`](./instructions/collect_protocol_fees_v2.md) | `solana.orca_whirlpool.collect_protocol_fees_v2` | 13 | 1 |
| [`collect_reward`](./instructions/collect_reward.md) | `solana.orca_whirlpool.collect_reward` | 8 | 1 |
| [`collect_reward_v2`](./instructions/collect_reward_v2.md) | `solana.orca_whirlpool.collect_reward_v2` | 10 | 2 |
| [`decrease_liquidity`](./instructions/decrease_liquidity.md) | `solana.orca_whirlpool.decrease_liquidity` | 12 | 3 |
| [`decrease_liquidity_v2`](./instructions/decrease_liquidity_v2.md) | `solana.orca_whirlpool.decrease_liquidity_v2` | 16 | 4 |
| [`delete_position_bundle`](./instructions/delete_position_bundle.md) | `solana.orca_whirlpool.delete_position_bundle` | 7 | 0 |
| [`delete_token_badge`](./instructions/delete_token_badge.md) | `solana.orca_whirlpool.delete_token_badge` | 7 | 0 |
| [`idl_include`](./instructions/idl_include.md) | `solana.orca_whirlpool.idl_include` | 3 | 0 |
| [`increase_liquidity`](./instructions/increase_liquidity.md) | `solana.orca_whirlpool.increase_liquidity` | 12 | 3 |
| [`increase_liquidity_by_token_amounts_v2`](./instructions/increase_liquidity_by_token_amounts_v2.md) | `solana.orca_whirlpool.increase_liquidity_by_token_amounts_v2` | 16 | 2 |
| [`increase_liquidity_v2`](./instructions/increase_liquidity_v2.md) | `solana.orca_whirlpool.increase_liquidity_v2` | 16 | 4 |
| [`initialize_adaptive_fee_tier`](./instructions/initialize_adaptive_fee_tier.md) | `solana.orca_whirlpool.initialize_adaptive_fee_tier` | 6 | 12 |
| [`initialize_config`](./instructions/initialize_config.md) | `solana.orca_whirlpool.initialize_config` | 4 | 4 |
| [`initialize_config_extension`](./instructions/initialize_config_extension.md) | `solana.orca_whirlpool.initialize_config_extension` | 6 | 0 |
| [`initialize_dynamic_tick_array`](./instructions/initialize_dynamic_tick_array.md) | `solana.orca_whirlpool.initialize_dynamic_tick_array` | 5 | 2 |
| [`initialize_fee_tier`](./instructions/initialize_fee_tier.md) | `solana.orca_whirlpool.initialize_fee_tier` | 6 | 2 |
| [`initialize_pool`](./instructions/initialize_pool.md) | `solana.orca_whirlpool.initialize_pool` | 12 | 3 |
| [`initialize_pool_v2`](./instructions/initialize_pool_v2.md) | `solana.orca_whirlpool.initialize_pool_v2` | 15 | 2 |
| [`initialize_pool_with_adaptive_fee`](./instructions/initialize_pool_with_adaptive_fee.md) | `solana.orca_whirlpool.initialize_pool_with_adaptive_fee` | 17 | 2 |
| [`initialize_position_bundle`](./instructions/initialize_position_bundle.md) | `solana.orca_whirlpool.initialize_position_bundle` | 10 | 0 |
| [`initialize_position_bundle_with_metadata`](./instructions/initialize_position_bundle_with_metadata.md) | `solana.orca_whirlpool.initialize_position_bundle_with_metadata` | 13 | 0 |
| [`initialize_reward`](./instructions/initialize_reward.md) | `solana.orca_whirlpool.initialize_reward` | 9 | 1 |
| [`initialize_reward_v2`](./instructions/initialize_reward_v2.md) | `solana.orca_whirlpool.initialize_reward_v2` | 10 | 1 |
| [`initialize_tick_array`](./instructions/initialize_tick_array.md) | `solana.orca_whirlpool.initialize_tick_array` | 5 | 1 |
| [`initialize_token_badge`](./instructions/initialize_token_badge.md) | `solana.orca_whirlpool.initialize_token_badge` | 8 | 0 |
| [`lock_position`](./instructions/lock_position.md) | `solana.orca_whirlpool.lock_position` | 10 | 1 |
| [`migrate_repurpose_reward_authority_space`](./instructions/migrate_repurpose_reward_authority_space.md) | `solana.orca_whirlpool.migrate_repurpose_reward_authority_space` | 2 | 0 |
| [`open_bundled_position`](./instructions/open_bundled_position.md) | `solana.orca_whirlpool.open_bundled_position` | 9 | 3 |
| [`open_position`](./instructions/open_position.md) | `solana.orca_whirlpool.open_position` | 11 | 3 |
| [`open_position_with_metadata`](./instructions/open_position_with_metadata.md) | `solana.orca_whirlpool.open_position_with_metadata` | 14 | 4 |
| [`open_position_with_token_extensions`](./instructions/open_position_with_token_extensions.md) | `solana.orca_whirlpool.open_position_with_token_extensions` | 11 | 3 |
| [`reposition_liquidity_v2`](./instructions/reposition_liquidity_v2.md) | `solana.orca_whirlpool.reposition_liquidity_v2` | 20 | 4 |
| [`reset_position_range`](./instructions/reset_position_range.md) | `solana.orca_whirlpool.reset_position_range` | 7 | 2 |
| [`set_adaptive_fee_constants`](./instructions/set_adaptive_fee_constants.md) | `solana.orca_whirlpool.set_adaptive_fee_constants` | 5 | 7 |
| [`set_collect_protocol_fees_authority`](./instructions/set_collect_protocol_fees_authority.md) | `solana.orca_whirlpool.set_collect_protocol_fees_authority` | 4 | 0 |
| [`set_config_extension_authority`](./instructions/set_config_extension_authority.md) | `solana.orca_whirlpool.set_config_extension_authority` | 5 | 0 |
| [`set_config_feature_flag`](./instructions/set_config_feature_flag.md) | `solana.orca_whirlpool.set_config_feature_flag` | 3 | 1 |
| [`set_default_base_fee_rate`](./instructions/set_default_base_fee_rate.md) | `solana.orca_whirlpool.set_default_base_fee_rate` | 4 | 1 |
| [`set_default_fee_rate`](./instructions/set_default_fee_rate.md) | `solana.orca_whirlpool.set_default_fee_rate` | 4 | 1 |
| [`set_default_protocol_fee_rate`](./instructions/set_default_protocol_fee_rate.md) | `solana.orca_whirlpool.set_default_protocol_fee_rate` | 3 | 1 |
| [`set_delegated_fee_authority`](./instructions/set_delegated_fee_authority.md) | `solana.orca_whirlpool.set_delegated_fee_authority` | 5 | 0 |
| [`set_fee_authority`](./instructions/set_fee_authority.md) | `solana.orca_whirlpool.set_fee_authority` | 4 | 0 |
| [`set_fee_rate`](./instructions/set_fee_rate.md) | `solana.orca_whirlpool.set_fee_rate` | 4 | 1 |
| [`set_fee_rate_by_delegated_fee_authority`](./instructions/set_fee_rate_by_delegated_fee_authority.md) | `solana.orca_whirlpool.set_fee_rate_by_delegated_fee_authority` | 4 | 1 |
| [`set_initialize_pool_authority`](./instructions/set_initialize_pool_authority.md) | `solana.orca_whirlpool.set_initialize_pool_authority` | 5 | 0 |
| [`set_preset_adaptive_fee_constants`](./instructions/set_preset_adaptive_fee_constants.md) | `solana.orca_whirlpool.set_preset_adaptive_fee_constants` | 4 | 7 |
| [`set_protocol_fee_rate`](./instructions/set_protocol_fee_rate.md) | `solana.orca_whirlpool.set_protocol_fee_rate` | 4 | 1 |
| [`set_reward_authority`](./instructions/set_reward_authority.md) | `solana.orca_whirlpool.set_reward_authority` | 4 | 1 |
| [`set_reward_authority_by_super_authority`](./instructions/set_reward_authority_by_super_authority.md) | `solana.orca_whirlpool.set_reward_authority_by_super_authority` | 5 | 1 |
| [`set_reward_emissions`](./instructions/set_reward_emissions.md) | `solana.orca_whirlpool.set_reward_emissions` | 4 | 2 |
| [`set_reward_emissions_super_authority`](./instructions/set_reward_emissions_super_authority.md) | `solana.orca_whirlpool.set_reward_emissions_super_authority` | 4 | 0 |
| [`set_reward_emissions_v2`](./instructions/set_reward_emissions_v2.md) | `solana.orca_whirlpool.set_reward_emissions_v2` | 4 | 2 |
| [`set_token_badge_attribute`](./instructions/set_token_badge_attribute.md) | `solana.orca_whirlpool.set_token_badge_attribute` | 6 | 1 |
| [`set_token_badge_authority`](./instructions/set_token_badge_authority.md) | `solana.orca_whirlpool.set_token_badge_authority` | 5 | 0 |
| [`swap`](./instructions/swap.md) | `solana.orca_whirlpool.swap` | 12 | 5 |
| [`swap_v2`](./instructions/swap_v2.md) | `solana.orca_whirlpool.swap_v2` | 16 | 6 |
| [`transfer_locked_position`](./instructions/transfer_locked_position.md) | `solana.orca_whirlpool.transfer_locked_position` | 9 | 0 |
| [`two_hop_swap`](./instructions/two_hop_swap.md) | `solana.orca_whirlpool.two_hop_swap` | 21 | 7 |
| [`two_hop_swap_v2`](./instructions/two_hop_swap_v2.md) | `solana.orca_whirlpool.two_hop_swap_v2` | 25 | 8 |
| [`update_fees_and_rewards`](./instructions/update_fees_and_rewards.md) | `solana.orca_whirlpool.update_fees_and_rewards` | 5 | 0 |

## Events (6)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`liquidity_decreased`](./events/liquidity_decreased.md) | `solana.orca_whirlpool.liquidity_decreased_event` | 9 |
| [`liquidity_increased`](./events/liquidity_increased.md) | `solana.orca_whirlpool.liquidity_increased_event` | 9 |
| [`liquidity_repositioned`](./events/liquidity_repositioned.md) | `solana.orca_whirlpool.liquidity_repositioned_event` | 18 |
| [`pool_initialized`](./events/pool_initialized.md) | `solana.orca_whirlpool.pool_initialized_event` | 10 |
| [`position_opened`](./events/position_opened.md) | `solana.orca_whirlpool.position_opened_event` | 4 |
| [`traded`](./events/traded.md) | `solana.orca_whirlpool.traded_event` | 10 |

## Related programs

- [Raydium CLMM](../raydium_clmm/README.md) — Raydium's concentrated liquidity for capital-efficient trading
- [Meteora DLMM](../meteora_dlmm/README.md) — Dynamic liquidity with dynamic fees that adapt to volatility
- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool

## Keywords

`orca whirlpool api` · `orca dex data` · `orca solana swap` · `orca concentrated liquidity` · `solana dex api`

> ### Stream Orca Whirlpool in production
>
> Every Orca Whirlpool instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Orca Whirlpool on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/orca_whirlpool)

---

<sub>Reference for the Orca Whirlpool program (`whirLbMiicVdio4qvUfM5KAg6Ct8VwpYzGff3uctyCc`). Live page: [https://nolimitnodes.com/products/program-streams/orca_whirlpool](https://nolimitnodes.com/products/program-streams/orca_whirlpool). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
