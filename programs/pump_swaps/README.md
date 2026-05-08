<sub>[home](../../README.md) · [programs](../README.md) · pump_swaps</sub>

# PumpSwap

> The AMM where graduated PumpFun tokens trade

Stream every PumpSwap AMM interaction. Swaps, pool creation, liquidity additions and removals, fee collection, and protocol configuration. 47 decoded streams for the DEX that powers post-graduation PumpFun token trading.

Stream every `pump_swaps` instruction and event over gRPC. 25 decoded instructions, 22 decoded events, 47 total topics under the `solana.pump_swaps.*` namespace. [View PumpSwap on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/pump_swaps)

## Program facts

| | |
|---|---|
| Program ID | `pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA` |
| Topic prefix | `solana.pump_swaps.*` |
| Instructions | 25 |
| Events | 22 |
| Total streams | 47 |
| Category | Launchpad |
| Live page | [https://nolimitnodes.com/products/program-streams/pump_swaps](https://nolimitnodes.com/products/program-streams/pump_swaps) |

## Use cases

- Arbitrage bots comparing PumpSwap vs Raydium/Orca pricing
- Post-graduation trading monitors
- Liquidity depth analytics for graduated tokens
- Volume tracking across PumpSwap pools
- Fee analysis and LP performance tools
- Automated market making on graduated tokens

## Instructions (25)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`admin_set_coin_creator`](./instructions/admin_set_coin_creator.md) | `solana.pump_swaps.admin_set_coin_creator` | 5 | 1 |
| [`admin_update_token_incentives`](./instructions/admin_update_token_incentives.md) | `solana.pump_swaps.admin_update_token_incentives` | 10 | 5 |
| [`buy`](./instructions/buy.md) | `solana.pump_swaps.buy` | 23 | 3 |
| [`buy_exact_quote_in`](./instructions/buy_exact_quote_in.md) | `solana.pump_swaps.buy_exact_quote_in` | 23 | 3 |
| [`claim_cashback`](./instructions/claim_cashback.md) | `solana.pump_swaps.claim_cashback` | 9 | 0 |
| [`claim_token_incentives`](./instructions/claim_token_incentives.md) | `solana.pump_swaps.claim_token_incentives` | 12 | 0 |
| [`close_user_volume_accumulator`](./instructions/close_user_volume_accumulator.md) | `solana.pump_swaps.close_user_volume_accumulator` | 4 | 0 |
| [`collect_coin_creator_fee`](./instructions/collect_coin_creator_fee.md) | `solana.pump_swaps.collect_coin_creator_fee` | 8 | 0 |
| [`create_config`](./instructions/create_config.md) | `solana.pump_swaps.create_config` | 5 | 5 |
| [`create_pool`](./instructions/create_pool.md) | `solana.pump_swaps.create_pool` | 18 | 6 |
| [`deposit`](./instructions/deposit.md) | `solana.pump_swaps.deposit` | 15 | 3 |
| [`disable`](./instructions/disable.md) | `solana.pump_swaps.disable` | 4 | 5 |
| [`extend_account`](./instructions/extend_account.md) | `solana.pump_swaps.extend_account` | 5 | 0 |
| [`init_user_volume_accumulator`](./instructions/init_user_volume_accumulator.md) | `solana.pump_swaps.init_user_volume_accumulator` | 6 | 0 |
| [`migrate_pool_coin_creator`](./instructions/migrate_pool_coin_creator.md) | `solana.pump_swaps.migrate_pool_coin_creator` | 4 | 0 |
| [`sell`](./instructions/sell.md) | `solana.pump_swaps.sell` | 21 | 2 |
| [`set_coin_creator`](./instructions/set_coin_creator.md) | `solana.pump_swaps.set_coin_creator` | 5 | 0 |
| [`set_reserved_fee_recipients`](./instructions/set_reserved_fee_recipients.md) | `solana.pump_swaps.set_reserved_fee_recipients` | 4 | 1 |
| [`sync_user_volume_accumulator`](./instructions/sync_user_volume_accumulator.md) | `solana.pump_swaps.sync_user_volume_accumulator` | 5 | 0 |
| [`toggle_cashback_enabled`](./instructions/toggle_cashback_enabled.md) | `solana.pump_swaps.toggle_cashback_enabled` | 4 | 1 |
| [`toggle_mayhem_mode`](./instructions/toggle_mayhem_mode.md) | `solana.pump_swaps.toggle_mayhem_mode` | 4 | 1 |
| [`transfer_creator_fees_to_pump`](./instructions/transfer_creator_fees_to_pump.md) | `solana.pump_swaps.transfer_creator_fees_to_pump` | 10 | 0 |
| [`update_admin`](./instructions/update_admin.md) | `solana.pump_swaps.update_admin` | 5 | 0 |
| [`update_fee_config`](./instructions/update_fee_config.md) | `solana.pump_swaps.update_fee_config` | 4 | 5 |
| [`withdraw`](./instructions/withdraw.md) | `solana.pump_swaps.withdraw` | 15 | 3 |

## Events (22)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`admin_set_coin_creator_event`](./events/admin_set_coin_creator_event.md) | `solana.pump_swaps.admin_set_coin_creator_event` | 6 |
| [`admin_update_token_incentives_event`](./events/admin_update_token_incentives_event.md) | `solana.pump_swaps.admin_update_token_incentives_event` | 7 |
| [`buy_event`](./events/buy_event.md) | `solana.pump_swaps.buy_event` | 32 |
| [`claim_cashback_event`](./events/claim_cashback_event.md) | `solana.pump_swaps.claim_cashback_event` | 5 |
| [`claim_token_incentives_event`](./events/claim_token_incentives_event.md) | `solana.pump_swaps.claim_token_incentives_event` | 6 |
| [`close_user_volume_accumulator_event`](./events/close_user_volume_accumulator_event.md) | `solana.pump_swaps.close_user_volume_accumulator_event` | 6 |
| [`collect_coin_creator_fee_event`](./events/collect_coin_creator_fee_event.md) | `solana.pump_swaps.collect_coin_creator_fee_event` | 5 |
| [`create_config_event`](./events/create_config_event.md) | `solana.pump_swaps.create_config_event` | 7 |
| [`create_pool_event`](./events/create_pool_event.md) | `solana.pump_swaps.create_pool_event` | 21 |
| [`deposit_event`](./events/deposit_event.md) | `solana.pump_swaps.deposit_event` | 16 |
| [`disable_event`](./events/disable_event.md) | `solana.pump_swaps.disable_event` | 7 |
| [`extend_account_event`](./events/extend_account_event.md) | `solana.pump_swaps.extend_account_event` | 5 |
| [`init_user_volume_accumulator_event`](./events/init_user_volume_accumulator_event.md) | `solana.pump_swaps.init_user_volume_accumulator_event` | 3 |
| [`migrate_pool_coin_creator_event`](./events/migrate_pool_coin_creator_event.md) | `solana.pump_swaps.migrate_pool_coin_creator_event` | 6 |
| [`reserved_fee_recipients_event`](./events/reserved_fee_recipients_event.md) | `solana.pump_swaps.reserved_fee_recipients_event` | 3 |
| [`sell_event`](./events/sell_event.md) | `solana.pump_swaps.sell_event` | 25 |
| [`set_bonding_curve_coin_creator_event`](./events/set_bonding_curve_coin_creator_event.md) | `solana.pump_swaps.set_bonding_curve_coin_creator_event` | 5 |
| [`set_metaplex_coin_creator_event`](./events/set_metaplex_coin_creator_event.md) | `solana.pump_swaps.set_metaplex_coin_creator_event` | 5 |
| [`sync_user_volume_accumulator_event`](./events/sync_user_volume_accumulator_event.md) | `solana.pump_swaps.sync_user_volume_accumulator_event` | 4 |
| [`update_admin_event`](./events/update_admin_event.md) | `solana.pump_swaps.update_admin_event` | 3 |
| [`update_fee_config_event`](./events/update_fee_config_event.md) | `solana.pump_swaps.update_fee_config_event` | 7 |
| [`withdraw_event`](./events/withdraw_event.md) | `solana.pump_swaps.withdraw_event` | 16 |

## Related programs

- [PumpFun](../pump_fun/README.md) — The memecoin launchpad powering Solana's token economy
- [PumpFees](../pump_fees/README.md) — Fee distribution and revenue tracking for the PumpFun ecosystem
- [Raydium AMM](../raydium/README.md) — Solana's original and largest automated market maker

## Keywords

`pumpswap api` · `pumpswap data` · `pumpswap swap data` · `pumpfun graduated token` · `pumpswap amm`

> ### Stream PumpSwap in production
>
> Every PumpSwap instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View PumpSwap on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/pump_swaps)

---

<sub>Reference for the PumpSwap program (`pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA`). Live page: [https://nolimitnodes.com/products/program-streams/pump_swaps](https://nolimitnodes.com/products/program-streams/pump_swaps). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
