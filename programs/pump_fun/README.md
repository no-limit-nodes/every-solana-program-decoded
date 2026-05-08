<sub>[home](../../README.md) · [programs](../README.md) · pump_fun</sub>

# PumpFun

> The memecoin launchpad powering Solana's token economy

Stream every PumpFun interaction in real-time. New token launches, bonding curve trades, graduations, fee distributions, and creator rewards. 52 decoded streams covering every instruction and event emitted by the PumpFun program.

Stream every `pump_fun` instruction and event over gRPC. 29 decoded instructions, 23 decoded events, 52 total topics under the `solana.pump_fun.*` namespace. [View PumpFun on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/pump_fun)

## Program facts

| | |
|---|---|
| Program ID | `6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P` |
| Topic prefix | `solana.pump_fun.*` |
| Instructions | 29 |
| Events | 23 |
| Total streams | 52 |
| Category | Launchpad |
| Live page | [https://nolimitnodes.com/products/program-streams/pump_fun](https://nolimitnodes.com/products/program-streams/pump_fun) |

## Use cases

- Snipe bots that detect new launches in under 50ms
- Copy trading systems that mirror whale bonding curve activity
- Graduation alert services for tokens migrating to DEX pools
- MEV analysis tools tracking priority fees and Jito tips
- Analytics dashboards showing launch volume and success rates
- Portfolio trackers monitoring bonding curve positions

## Instructions (29)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`admin_set_creator`](./instructions/admin_set_creator.md) | `solana.pump_fun.admin_set_creator` | 6 | 1 |
| [`admin_set_idl_authority`](./instructions/admin_set_idl_authority.md) | `solana.pump_fun.admin_set_idl_authority` | 7 | 1 |
| [`admin_update_token_incentives`](./instructions/admin_update_token_incentives.md) | `solana.pump_fun.admin_update_token_incentives` | 10 | 5 |
| [`buy`](./instructions/buy.md) | `solana.pump_fun.buy` | 16 | 3 |
| [`buy_exact_sol_in`](./instructions/buy_exact_sol_in.md) | `solana.pump_fun.buy_exact_sol_in` | 16 | 3 |
| [`claim_cashback`](./instructions/claim_cashback.md) | `solana.pump_fun.claim_cashback` | 5 | 0 |
| [`claim_token_incentives`](./instructions/claim_token_incentives.md) | `solana.pump_fun.claim_token_incentives` | 12 | 0 |
| [`close_user_volume_accumulator`](./instructions/close_user_volume_accumulator.md) | `solana.pump_fun.close_user_volume_accumulator` | 4 | 0 |
| [`collect_creator_fee`](./instructions/collect_creator_fee.md) | `solana.pump_fun.collect_creator_fee` | 5 | 0 |
| [`create`](./instructions/create.md) | `solana.pump_fun.create` | 14 | 4 |
| [`create_v2`](./instructions/create_v2.md) | `solana.pump_fun.create_v2` | 16 | 6 |
| [`distribute_creator_fees`](./instructions/distribute_creator_fees.md) | `solana.pump_fun.distribute_creator_fees` | 7 | 0 |
| [`extend_account`](./instructions/extend_account.md) | `solana.pump_fun.extend_account` | 5 | 0 |
| [`get_minimum_distributable_fee`](./instructions/get_minimum_distributable_fee.md) | `solana.pump_fun.get_minimum_distributable_fee` | 4 | 0 |
| [`init_user_volume_accumulator`](./instructions/init_user_volume_accumulator.md) | `solana.pump_fun.init_user_volume_accumulator` | 6 | 0 |
| [`initialize`](./instructions/initialize.md) | `solana.pump_fun.initialize` | 3 | 0 |
| [`migrate`](./instructions/migrate.md) | `solana.pump_fun.migrate` | 24 | 0 |
| [`migrate_bonding_curve_creator`](./instructions/migrate_bonding_curve_creator.md) | `solana.pump_fun.migrate_bonding_curve_creator` | 5 | 0 |
| [`sell`](./instructions/sell.md) | `solana.pump_fun.sell` | 14 | 2 |
| [`set_creator`](./instructions/set_creator.md) | `solana.pump_fun.set_creator` | 7 | 1 |
| [`set_mayhem_virtual_params`](./instructions/set_mayhem_virtual_params.md) | `solana.pump_fun.set_mayhem_virtual_params` | 8 | 0 |
| [`set_metaplex_creator`](./instructions/set_metaplex_creator.md) | `solana.pump_fun.set_metaplex_creator` | 5 | 0 |
| [`set_params`](./instructions/set_params.md) | `solana.pump_fun.set_params` | 4 | 11 |
| [`set_reserved_fee_recipients`](./instructions/set_reserved_fee_recipients.md) | `solana.pump_fun.set_reserved_fee_recipients` | 4 | 1 |
| [`sync_user_volume_accumulator`](./instructions/sync_user_volume_accumulator.md) | `solana.pump_fun.sync_user_volume_accumulator` | 5 | 0 |
| [`toggle_cashback_enabled`](./instructions/toggle_cashback_enabled.md) | `solana.pump_fun.toggle_cashback_enabled` | 4 | 1 |
| [`toggle_create_v2`](./instructions/toggle_create_v2.md) | `solana.pump_fun.toggle_create_v2` | 4 | 1 |
| [`toggle_mayhem_mode`](./instructions/toggle_mayhem_mode.md) | `solana.pump_fun.toggle_mayhem_mode` | 4 | 1 |
| [`update_global_authority`](./instructions/update_global_authority.md) | `solana.pump_fun.update_global_authority` | 5 | 0 |

## Events (23)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`admin_set_creator_event`](./events/admin_set_creator_event.md) | `solana.pump_fun.admin_set_creator_event` | 6 |
| [`admin_set_idl_authority_event`](./events/admin_set_idl_authority_event.md) | `solana.pump_fun.admin_set_idl_authority_event` | 1 |
| [`admin_update_token_incentives_event`](./events/admin_update_token_incentives_event.md) | `solana.pump_fun.admin_update_token_incentives_event` | 7 |
| [`claim_cashback_event`](./events/claim_cashback_event.md) | `solana.pump_fun.claim_cashback_event` | 5 |
| [`claim_token_incentives_event`](./events/claim_token_incentives_event.md) | `solana.pump_fun.claim_token_incentives_event` | 6 |
| [`close_user_volume_accumulator_event`](./events/close_user_volume_accumulator_event.md) | `solana.pump_fun.close_user_volume_accumulator_event` | 6 |
| [`collect_creator_fee_event`](./events/collect_creator_fee_event.md) | `solana.pump_fun.collect_creator_fee_event` | 3 |
| [`complete_event`](./events/complete_event.md) | `solana.pump_fun.complete_event` | 4 |
| [`complete_pump_amm_migration_event`](./events/complete_pump_amm_migration_event.md) | `solana.pump_fun.complete_pump_amm_migration_event` | 8 |
| [`create_event`](./events/create_event.md) | `solana.pump_fun.create_event` | 15 |
| [`distribute_creator_fees_event`](./events/distribute_creator_fees_event.md) | `solana.pump_fun.distribute_creator_fees_event` | 7 |
| [`extend_account_event`](./events/extend_account_event.md) | `solana.pump_fun.extend_account_event` | 5 |
| [`init_user_volume_accumulator_event`](./events/init_user_volume_accumulator_event.md) | `solana.pump_fun.init_user_volume_accumulator_event` | 3 |
| [`migrate_bonding_curve_creator_event`](./events/migrate_bonding_curve_creator_event.md) | `solana.pump_fun.migrate_bonding_curve_creator_event` | 6 |
| [`minimum_distributable_fee_event`](./events/minimum_distributable_fee_event.md) | `solana.pump_fun.minimum_distributable_fee_event` | 3 |
| [`reserved_fee_recipients_event`](./events/reserved_fee_recipients_event.md) | `solana.pump_fun.reserved_fee_recipients_event` | 3 |
| [`set_creator_event`](./events/set_creator_event.md) | `solana.pump_fun.set_creator_event` | 4 |
| [`set_metaplex_creator_event`](./events/set_metaplex_creator_event.md) | `solana.pump_fun.set_metaplex_creator_event` | 5 |
| [`set_params_event`](./events/set_params_event.md) | `solana.pump_fun.set_params_event` | 14 |
| [`sync_user_volume_accumulator_event`](./events/sync_user_volume_accumulator_event.md) | `solana.pump_fun.sync_user_volume_accumulator_event` | 4 |
| [`trade_event`](./events/trade_event.md) | `solana.pump_fun.trade_event` | 25 |
| [`update_global_authority_event`](./events/update_global_authority_event.md) | `solana.pump_fun.update_global_authority_event` | 4 |
| [`update_mayhem_virtual_params_event`](./events/update_mayhem_virtual_params_event.md) | `solana.pump_fun.update_mayhem_virtual_params_event` | 8 |

## Related programs

- [PumpSwap](../pump_swaps/README.md) — The AMM where graduated PumpFun tokens trade
- [PumpFees](../pump_fees/README.md) — Fee distribution and revenue tracking for the PumpFun ecosystem
- [Boop](../boop_boop/README.md) — Social token launchpad with Meteora-integrated liquidity

## Keywords

`pumpfun api` · `pumpfun data stream` · `pumpfun snipe bot` · `pumpfun token launch` · `pumpfun graduation` · `solana memecoin api`

> ### Stream PumpFun in production
>
> Every PumpFun instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View PumpFun on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/pump_fun)

---

<sub>Reference for the PumpFun program (`6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P`). Live page: [https://nolimitnodes.com/products/program-streams/pump_fun](https://nolimitnodes.com/products/program-streams/pump_fun). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
