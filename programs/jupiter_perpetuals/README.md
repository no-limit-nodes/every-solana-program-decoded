<sub>[home](../../README.md) · [programs](../README.md) · jupiter_perpetuals</sub>

# Jupiter Perpetuals

> Leveraged perpetual trading powered by Jupiter's liquidity

Stream every Jupiter Perpetuals interaction. Position opens, closes, and updates, liquidations, funding rate changes, and pool operations. 59 decoded streams for Solana's largest perpetuals platform.

Stream every `jupiter_perpetuals` instruction and event over gRPC. 59 decoded instructions, 0 decoded events, 59 total topics under the `solana.jupiter_perpetuals.*` namespace. [View Jupiter Perpetuals on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals)

## Program facts

| | |
|---|---|
| Program ID | `PERPHjGBqRHArX4DySjwM6UJHiR3sWAatqfdBS2qQJu` |
| Topic prefix | `solana.jupiter_perpetuals.*` |
| Instructions | 59 |
| Events | 0 |
| Total streams | 59 |
| Category | DeFi |
| Live page | [https://nolimitnodes.com/products/program-streams/jupiter_perpetuals](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals) |

## Use cases

- Liquidation monitoring and front-running detection
- Open interest analytics
- Funding rate tracking
- Position size and leverage analysis
- Perpetuals volume dashboards
- Risk management and alerting

## Instructions (59)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`init`](./instructions/init.md) | `solana.jupiter_perpetuals.init` | 8 | 7 |
| [`add_pool`](./instructions/add_pool.md) | `solana.jupiter_perpetuals.add_pool` | 8 | 4 |
| [`add_custody`](./instructions/add_custody.md) | `solana.jupiter_perpetuals.add_custody` | 10 | 16 |
| [`set_custody_config`](./instructions/set_custody_config.md) | `solana.jupiter_perpetuals.set_custody_config` | 3 | 25 |
| [`set_pool_config`](./instructions/set_pool_config.md) | `solana.jupiter_perpetuals.set_pool_config` | 3 | 7 |
| [`set_perpetuals_config`](./instructions/set_perpetuals_config.md) | `solana.jupiter_perpetuals.set_perpetuals_config` | 2 | 1 |
| [`transfer_admin`](./instructions/transfer_admin.md) | `solana.jupiter_perpetuals.transfer_admin` | 3 | 0 |
| [`withdraw_fees2`](./instructions/withdraw_fees2.md) | `solana.jupiter_perpetuals.withdraw_fees2` | 10 | 0 |
| [`create_token_metadata`](./instructions/create_token_metadata.md) | `solana.jupiter_perpetuals.create_token_metadata` | 9 | 3 |
| [`create_token_ledger`](./instructions/create_token_ledger.md) | `solana.jupiter_perpetuals.create_token_ledger` | 3 | 0 |
| [`realloc_custody`](./instructions/realloc_custody.md) | `solana.jupiter_perpetuals.realloc_custody` | 4 | 0 |
| [`realloc_pool`](./instructions/realloc_pool.md) | `solana.jupiter_perpetuals.realloc_pool` | 4 | 0 |
| [`create_and_delegate_stake_account`](./instructions/create_and_delegate_stake_account.md) | `solana.jupiter_perpetuals.create_and_delegate_stake_account` | 18 | 2 |
| [`unstake`](./instructions/unstake.md) | `solana.jupiter_perpetuals.unstake` | 9 | 0 |
| [`withdraw_stake`](./instructions/withdraw_stake.md) | `solana.jupiter_perpetuals.withdraw_stake` | 13 | 0 |
| [`redeem_stake`](./instructions/redeem_stake.md) | `solana.jupiter_perpetuals.redeem_stake` | 6 | 0 |
| [`operator_set_custody_config`](./instructions/operator_set_custody_config.md) | `solana.jupiter_perpetuals.operator_set_custody_config` | 2 | 21 |
| [`operator_set_pool_config`](./instructions/operator_set_pool_config.md) | `solana.jupiter_perpetuals.operator_set_pool_config` | 2 | 6 |
| [`test_init`](./instructions/test_init.md) | `solana.jupiter_perpetuals.test_init` | 6 | 7 |
| [`set_test_time`](./instructions/set_test_time.md) | `solana.jupiter_perpetuals.set_test_time` | 2 | 1 |
| [`set_token_ledger`](./instructions/set_token_ledger.md) | `solana.jupiter_perpetuals.set_token_ledger` | 3 | 0 |
| [`swap2`](./instructions/swap2.md) | `solana.jupiter_perpetuals.swap2` | 17 | 2 |
| [`swap_with_token_ledger`](./instructions/swap_with_token_ledger.md) | `solana.jupiter_perpetuals.swap_with_token_ledger` | 17 | 1 |
| [`instant_increase_position_pre_swap`](./instructions/instant_increase_position_pre_swap.md) | `solana.jupiter_perpetuals.instant_increase_position_pre_swap` | 16 | 2 |
| [`add_liquidity2`](./instructions/add_liquidity2.md) | `solana.jupiter_perpetuals.add_liquidity2` | 14 | 3 |
| [`remove_liquidity2`](./instructions/remove_liquidity2.md) | `solana.jupiter_perpetuals.remove_liquidity2` | 14 | 2 |
| [`create_increase_position_market_request`](./instructions/create_increase_position_market_request.md) | `solana.jupiter_perpetuals.create_increase_position_market_request` | 16 | 6 |
| [`create_decrease_position_request2`](./instructions/create_decrease_position_request2.md) | `solana.jupiter_perpetuals.create_decrease_position_request2` | 18 | 9 |
| [`create_decrease_position_market_request`](./instructions/create_decrease_position_market_request.md) | `solana.jupiter_perpetuals.create_decrease_position_market_request` | 16 | 6 |
| [`update_decrease_position_request2`](./instructions/update_decrease_position_request2.md) | `solana.jupiter_perpetuals.update_decrease_position_request2` | 8 | 2 |
| [`close_position_request2`](./instructions/close_position_request2.md) | `solana.jupiter_perpetuals.close_position_request2` | 13 | 0 |
| [`close_position_request3`](./instructions/close_position_request3.md) | `solana.jupiter_perpetuals.close_position_request3` | 14 | 0 |
| [`increase_position4`](./instructions/increase_position4.md) | `solana.jupiter_perpetuals.increase_position4` | 16 | 0 |
| [`increase_position_pre_swap`](./instructions/increase_position_pre_swap.md) | `solana.jupiter_perpetuals.increase_position_pre_swap` | 11 | 0 |
| [`increase_position_with_internal_swap`](./instructions/increase_position_with_internal_swap.md) | `solana.jupiter_perpetuals.increase_position_with_internal_swap` | 20 | 0 |
| [`decrease_position4`](./instructions/decrease_position4.md) | `solana.jupiter_perpetuals.decrease_position4` | 18 | 0 |
| [`decrease_position_with_internal_swap`](./instructions/decrease_position_with_internal_swap.md) | `solana.jupiter_perpetuals.decrease_position_with_internal_swap` | 22 | 0 |
| [`decrease_position_with_tpsl`](./instructions/decrease_position_with_tpsl.md) | `solana.jupiter_perpetuals.decrease_position_with_tpsl` | 16 | 0 |
| [`decrease_position_with_tpsl_and_internal_swap`](./instructions/decrease_position_with_tpsl_and_internal_swap.md) | `solana.jupiter_perpetuals.decrease_position_with_tpsl_and_internal_swap` | 19 | 0 |
| [`liquidate_full_position4`](./instructions/liquidate_full_position4.md) | `solana.jupiter_perpetuals.liquidate_full_position4` | 13 | 0 |
| [`refresh_assets_under_management`](./instructions/refresh_assets_under_management.md) | `solana.jupiter_perpetuals.refresh_assets_under_management` | 4 | 0 |
| [`set_max_global_sizes`](./instructions/set_max_global_sizes.md) | `solana.jupiter_perpetuals.set_max_global_sizes` | 3 | 6 |
| [`instant_create_tpsl`](./instructions/instant_create_tpsl.md) | `solana.jupiter_perpetuals.instant_create_tpsl` | 20 | 7 |
| [`instant_create_limit_order`](./instructions/instant_create_limit_order.md) | `solana.jupiter_perpetuals.instant_create_limit_order` | 20 | 7 |
| [`instant_increase_position`](./instructions/instant_increase_position.md) | `solana.jupiter_perpetuals.instant_increase_position` | 20 | 5 |
| [`instant_decrease_position`](./instructions/instant_decrease_position.md) | `solana.jupiter_perpetuals.instant_decrease_position` | 22 | 5 |
| [`instant_decrease_position2`](./instructions/instant_decrease_position2.md) | `solana.jupiter_perpetuals.instant_decrease_position2` | 22 | 6 |
| [`instant_update_limit_order`](./instructions/instant_update_limit_order.md) | `solana.jupiter_perpetuals.instant_update_limit_order` | 10 | 3 |
| [`instant_update_tpsl`](./instructions/instant_update_tpsl.md) | `solana.jupiter_perpetuals.instant_update_tpsl` | 12 | 3 |
| [`get_add_liquidity_amount_and_fee2`](./instructions/get_add_liquidity_amount_and_fee2.md) | `solana.jupiter_perpetuals.get_add_liquidity_amount_and_fee2` | 6 | 1 |
| [`get_remove_liquidity_amount_and_fee2`](./instructions/get_remove_liquidity_amount_and_fee2.md) | `solana.jupiter_perpetuals.get_remove_liquidity_amount_and_fee2` | 6 | 1 |
| [`get_assets_under_management2`](./instructions/get_assets_under_management2.md) | `solana.jupiter_perpetuals.get_assets_under_management2` | 2 | 1 |
| [`borrow_from_custody`](./instructions/borrow_from_custody.md) | `solana.jupiter_perpetuals.borrow_from_custody` | 12 | 1 |
| [`repay_to_custody`](./instructions/repay_to_custody.md) | `solana.jupiter_perpetuals.repay_to_custody` | 10 | 1 |
| [`deposit_collateral_for_borrows`](./instructions/deposit_collateral_for_borrows.md) | `solana.jupiter_perpetuals.deposit_collateral_for_borrows` | 13 | 1 |
| [`withdraw_collateral_for_borrows`](./instructions/withdraw_collateral_for_borrows.md) | `solana.jupiter_perpetuals.withdraw_collateral_for_borrows` | 12 | 1 |
| [`liquidate_borrow_position`](./instructions/liquidate_borrow_position.md) | `solana.jupiter_perpetuals.liquidate_borrow_position` | 11 | 0 |
| [`partial_liquidate_borrow_position`](./instructions/partial_liquidate_borrow_position.md) | `solana.jupiter_perpetuals.partial_liquidate_borrow_position` | 11 | 0 |
| [`close_borrow_position`](./instructions/close_borrow_position.md) | `solana.jupiter_perpetuals.close_borrow_position` | 5 | 0 |

## Related programs

- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool
- [OpenBook V2](../openbook_v2/README.md) — On-chain central limit order book for Solana

## Keywords

`jupiter perpetuals api` · `jupiter perps data` · `solana perpetuals` · `solana leveraged trading data`

> ### Stream Jupiter Perpetuals in production
>
> Every Jupiter Perpetuals instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Jupiter Perpetuals on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals)

---

<sub>Reference for the Jupiter Perpetuals program (`PERPHjGBqRHArX4DySjwM6UJHiR3sWAatqfdBS2qQJu`). Live page: [https://nolimitnodes.com/products/program-streams/jupiter_perpetuals](https://nolimitnodes.com/products/program-streams/jupiter_perpetuals). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
