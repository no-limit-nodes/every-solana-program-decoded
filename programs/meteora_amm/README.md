<sub>[home](../../README.md) · [programs](../README.md) · meteora_amm</sub>

# Meteora AMM

> Meteora's automated market maker with multi-pool architecture

Stream every Meteora AMM interaction. Swaps, pool operations, liquidity management, fee collection, and admin controls. 61 decoded streams for Meteora's core AMM infrastructure.

Stream every `meteora_amm` instruction and event over gRPC. 38 decoded instructions, 23 decoded events, 61 total topics under the `solana.meteora_amm.*` namespace. [View Meteora AMM on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_amm)

## Program facts

| | |
|---|---|
| Program ID | `cpamdpZCGKUy5JxQXB4dcpGPiikHawvSWAd6mEn1sGG` |
| Topic prefix | `solana.meteora_amm.*` |
| Instructions | 38 |
| Events | 23 |
| Total streams | 61 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/meteora_amm](https://nolimitnodes.com/products/program-streams/meteora_amm) |

## Use cases

- Swap monitoring and volume analytics
- Pool creation detection
- LP position management
- Fee optimization
- Arbitrage across Meteora pool types

## Instructions (38)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`add_liquidity`](./instructions/add_liquidity.md) | `solana.meteora_amm.add_liquidity` | 14 | 3 |
| [`claim_position_fee`](./instructions/claim_position_fee.md) | `solana.meteora_amm.claim_position_fee` | 15 | 0 |
| [`claim_protocol_fee`](./instructions/claim_protocol_fee.md) | `solana.meteora_amm.claim_protocol_fee` | 14 | 2 |
| [`claim_reward`](./instructions/claim_reward.md) | `solana.meteora_amm.claim_reward` | 11 | 2 |
| [`close_config`](./instructions/close_config.md) | `solana.meteora_amm.close_config` | 6 | 0 |
| [`close_operator_account`](./instructions/close_operator_account.md) | `solana.meteora_amm.close_operator_account` | 5 | 0 |
| [`close_position`](./instructions/close_position.md) | `solana.meteora_amm.close_position` | 10 | 0 |
| [`close_token_badge`](./instructions/close_token_badge.md) | `solana.meteora_amm.close_token_badge` | 6 | 0 |
| [`create_config`](./instructions/create_config.md) | `solana.meteora_amm.create_config` | 7 | 8 |
| [`create_dynamic_config`](./instructions/create_dynamic_config.md) | `solana.meteora_amm.create_dynamic_config` | 7 | 2 |
| [`create_operator_account`](./instructions/create_operator_account.md) | `solana.meteora_amm.create_operator_account` | 7 | 1 |
| [`create_position`](./instructions/create_position.md) | `solana.meteora_amm.create_position` | 11 | 0 |
| [`create_token_badge`](./instructions/create_token_badge.md) | `solana.meteora_amm.create_token_badge` | 8 | 0 |
| [`dummy_ix`](./instructions/dummy_ix.md) | `solana.meteora_amm.dummy_ix` | 3 | 3 |
| [`fix_config_fee_params`](./instructions/fix_config_fee_params.md) | `solana.meteora_amm.fix_config_fee_params` | 3 | 1 |
| [`fix_pool_fee_params`](./instructions/fix_pool_fee_params.md) | `solana.meteora_amm.fix_pool_fee_params` | 3 | 1 |
| [`fix_pool_layout_version`](./instructions/fix_pool_layout_version.md) | `solana.meteora_amm.fix_pool_layout_version` | 3 | 0 |
| [`fund_reward`](./instructions/fund_reward.md) | `solana.meteora_amm.fund_reward` | 8 | 3 |
| [`initialize_customizable_pool`](./instructions/initialize_customizable_pool.md) | `solana.meteora_amm.initialize_customizable_pool` | 19 | 1 |
| [`initialize_pool`](./instructions/initialize_pool.md) | `solana.meteora_amm.initialize_pool` | 20 | 3 |
| [`initialize_pool_with_dynamic_config`](./instructions/initialize_pool_with_dynamic_config.md) | `solana.meteora_amm.initialize_pool_with_dynamic_config` | 21 | 1 |
| [`initialize_reward`](./instructions/initialize_reward.md) | `solana.meteora_amm.initialize_reward` | 10 | 3 |
| [`lock_inner_position`](./instructions/lock_inner_position.md) | `solana.meteora_amm.lock_inner_position` | 6 | 1 |
| [`lock_position`](./instructions/lock_position.md) | `solana.meteora_amm.lock_position` | 9 | 1 |
| [`permanent_lock_position`](./instructions/permanent_lock_position.md) | `solana.meteora_amm.permanent_lock_position` | 6 | 1 |
| [`refresh_vesting`](./instructions/refresh_vesting.md) | `solana.meteora_amm.refresh_vesting` | 4 | 0 |
| [`remove_all_liquidity`](./instructions/remove_all_liquidity.md) | `solana.meteora_amm.remove_all_liquidity` | 15 | 2 |
| [`remove_liquidity`](./instructions/remove_liquidity.md) | `solana.meteora_amm.remove_liquidity` | 15 | 3 |
| [`set_pool_status`](./instructions/set_pool_status.md) | `solana.meteora_amm.set_pool_status` | 5 | 1 |
| [`split_position`](./instructions/split_position.md) | `solana.meteora_amm.split_position` | 9 | 8 |
| [`split_position2`](./instructions/split_position2.md) | `solana.meteora_amm.split_position2` | 9 | 1 |
| [`swap`](./instructions/swap.md) | `solana.meteora_amm.swap` | 14 | 2 |
| [`swap2`](./instructions/swap2.md) | `solana.meteora_amm.swap2` | 14 | 1 |
| [`update_pool_fees`](./instructions/update_pool_fees.md) | `solana.meteora_amm.update_pool_fees` | 5 | 1 |
| [`update_reward_duration`](./instructions/update_reward_duration.md) | `solana.meteora_amm.update_reward_duration` | 4 | 2 |
| [`update_reward_funder`](./instructions/update_reward_funder.md) | `solana.meteora_amm.update_reward_funder` | 4 | 2 |
| [`withdraw_ineligible_reward`](./instructions/withdraw_ineligible_reward.md) | `solana.meteora_amm.withdraw_ineligible_reward` | 9 | 1 |
| [`zap_protocol_fee`](./instructions/zap_protocol_fee.md) | `solana.meteora_amm.zap_protocol_fee` | 9 | 1 |

## Events (23)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`evt_claim_position_fee`](./events/evt_claim_position_fee.md) | `solana.meteora_amm.evt_claim_position_fee_event` | 5 |
| [`evt_claim_protocol_fee`](./events/evt_claim_protocol_fee.md) | `solana.meteora_amm.evt_claim_protocol_fee_event` | 3 |
| [`evt_claim_reward`](./events/evt_claim_reward.md) | `solana.meteora_amm.evt_claim_reward_event` | 6 |
| [`evt_close_config`](./events/evt_close_config.md) | `solana.meteora_amm.evt_close_config_event` | 2 |
| [`evt_close_position`](./events/evt_close_position.md) | `solana.meteora_amm.evt_close_position_event` | 4 |
| [`evt_create_config`](./events/evt_create_config.md) | `solana.meteora_amm.evt_create_config_event` | 9 |
| [`evt_create_dynamic_config`](./events/evt_create_dynamic_config.md) | `solana.meteora_amm.evt_create_dynamic_config_event` | 3 |
| [`evt_create_position`](./events/evt_create_position.md) | `solana.meteora_amm.evt_create_position_event` | 4 |
| [`evt_create_token_badge`](./events/evt_create_token_badge.md) | `solana.meteora_amm.evt_create_token_badge_event` | 1 |
| [`evt_fund_reward`](./events/evt_fund_reward.md) | `solana.meteora_amm.evt_fund_reward_event` | 9 |
| [`evt_initialize_pool`](./events/evt_initialize_pool.md) | `solana.meteora_amm.evt_initialize_pool_event` | 21 |
| [`evt_initialize_reward`](./events/evt_initialize_reward.md) | `solana.meteora_amm.evt_initialize_reward_event` | 6 |
| [`evt_liquidity_change`](./events/evt_liquidity_change.md) | `solana.meteora_amm.evt_liquidity_change_event` | 13 |
| [`evt_lock_position`](./events/evt_lock_position.md) | `solana.meteora_amm.evt_lock_position_event` | 9 |
| [`evt_permanent_lock_position`](./events/evt_permanent_lock_position.md) | `solana.meteora_amm.evt_permanent_lock_position_event` | 4 |
| [`evt_set_pool_status`](./events/evt_set_pool_status.md) | `solana.meteora_amm.evt_set_pool_status_event` | 2 |
| [`evt_split_position2`](./events/evt_split_position2.md) | `solana.meteora_amm.evt_split_position2_event` | 10 |
| [`evt_split_position3`](./events/evt_split_position3.md) | `solana.meteora_amm.evt_split_position3_event` | 10 |
| [`evt_swap2`](./events/evt_swap2.md) | `solana.meteora_amm.evt_swap2_event` | 12 |
| [`evt_update_pool_fees`](./events/evt_update_pool_fees.md) | `solana.meteora_amm.evt_update_pool_fees_event` | 3 |
| [`evt_update_reward_duration`](./events/evt_update_reward_duration.md) | `solana.meteora_amm.evt_update_reward_duration_event` | 4 |
| [`evt_update_reward_funder`](./events/evt_update_reward_funder.md) | `solana.meteora_amm.evt_update_reward_funder_event` | 4 |
| [`evt_withdraw_ineligible_reward`](./events/evt_withdraw_ineligible_reward.md) | `solana.meteora_amm.evt_withdraw_ineligible_reward_event` | 3 |

## Related programs

- [Meteora DLMM](../meteora_dlmm/README.md) — Dynamic liquidity with dynamic fees that adapt to volatility
- [Meteora Pools](../meteora_pools/README.md) — Standard constant product pools on Meteora
- [Meteora Vault](../meteora_vault/README.md) — Yield vaults and strategy management on Meteora

## Keywords

`meteora amm` · `meteora amm api` · `meteora pools data`

> ### Stream Meteora AMM in production
>
> Every Meteora AMM instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Meteora AMM on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_amm)

---

<sub>Reference for the Meteora AMM program (`cpamdpZCGKUy5JxQXB4dcpGPiikHawvSWAd6mEn1sGG`). Live page: [https://nolimitnodes.com/products/program-streams/meteora_amm](https://nolimitnodes.com/products/program-streams/meteora_amm). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
