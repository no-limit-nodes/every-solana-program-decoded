<sub>[home](../../README.md) · [programs](../README.md) · kamino_lending</sub>

# Kamino Lending

> Solana's largest lending and borrowing protocol

Stream every Kamino Lending interaction. Deposits, borrows, repayments, liquidations, reserve management, and interest rate updates. 58 decoded streams for the protocol managing billions in Solana DeFi TVL.

Stream every `kamino_lending` instruction and event over gRPC. 58 decoded instructions, 0 decoded events, 58 total topics under the `solana.kamino_lending.*` namespace. [View Kamino Lending on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_lending)

## Program facts

| | |
|---|---|
| Program ID | `KLend2g3cP87fffoy8q1mQqGKjrxjC8boSyAYavgmjD` |
| Topic prefix | `solana.kamino_lending.*` |
| Instructions | 58 |
| Events | 0 |
| Total streams | 58 |
| Category | DeFi |
| Live page | [https://nolimitnodes.com/products/program-streams/kamino_lending](https://nolimitnodes.com/products/program-streams/kamino_lending) |

## Use cases

- Liquidation monitoring and execution
- Interest rate analytics
- TVL tracking per reserve
- Borrow/lend position monitoring
- Risk parameter change detection
- Yield optimization across reserves

## Instructions (58)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`init_lending_market`](./instructions/init_lending_market.md) | `solana.kamino_lending.init_lending_market` | 5 | 1 |
| [`update_lending_market`](./instructions/update_lending_market.md) | `solana.kamino_lending.update_lending_market` | 2 | 2 |
| [`update_lending_market_owner`](./instructions/update_lending_market_owner.md) | `solana.kamino_lending.update_lending_market_owner` | 2 | 0 |
| [`init_reserve`](./instructions/init_reserve.md) | `solana.kamino_lending.init_reserve` | 14 | 0 |
| [`clone_reserve_config`](./instructions/clone_reserve_config.md) | `solana.kamino_lending.clone_reserve_config` | 4 | 5 |
| [`init_farms_for_reserve`](./instructions/init_farms_for_reserve.md) | `solana.kamino_lending.init_farms_for_reserve` | 10 | 1 |
| [`update_reserve_config`](./instructions/update_reserve_config.md) | `solana.kamino_lending.update_reserve_config` | 4 | 3 |
| [`redeem_fees`](./instructions/redeem_fees.md) | `solana.kamino_lending.redeem_fees` | 7 | 0 |
| [`withdraw_protocol_fee`](./instructions/withdraw_protocol_fee.md) | `solana.kamino_lending.withdraw_protocol_fee` | 8 | 1 |
| [`seed_deposit_on_init_reserve`](./instructions/seed_deposit_on_init_reserve.md) | `solana.kamino_lending.seed_deposit_on_init_reserve` | 7 | 0 |
| [`socialize_loss`](./instructions/socialize_loss.md) | `solana.kamino_lending.socialize_loss` | 5 | 1 |
| [`socialize_loss_v2`](./instructions/socialize_loss_v2.md) | `solana.kamino_lending.socialize_loss_v2` | 9 | 1 |
| [`mark_obligation_for_deleveraging`](./instructions/mark_obligation_for_deleveraging.md) | `solana.kamino_lending.mark_obligation_for_deleveraging` | 3 | 1 |
| [`refresh_reserve`](./instructions/refresh_reserve.md) | `solana.kamino_lending.refresh_reserve` | 6 | 0 |
| [`refresh_reserves_batch`](./instructions/refresh_reserves_batch.md) | `solana.kamino_lending.refresh_reserves_batch` | 0 | 1 |
| [`deposit_reserve_liquidity`](./instructions/deposit_reserve_liquidity.md) | `solana.kamino_lending.deposit_reserve_liquidity` | 12 | 1 |
| [`redeem_reserve_collateral`](./instructions/redeem_reserve_collateral.md) | `solana.kamino_lending.redeem_reserve_collateral` | 12 | 1 |
| [`init_obligation`](./instructions/init_obligation.md) | `solana.kamino_lending.init_obligation` | 9 | 2 |
| [`init_obligation_farms_for_reserve`](./instructions/init_obligation_farms_for_reserve.md) | `solana.kamino_lending.init_obligation_farms_for_reserve` | 11 | 1 |
| [`refresh_obligation_farms_for_reserve`](./instructions/refresh_obligation_farms_for_reserve.md) | `solana.kamino_lending.refresh_obligation_farms_for_reserve` | 10 | 1 |
| [`refresh_obligation`](./instructions/refresh_obligation.md) | `solana.kamino_lending.refresh_obligation` | 2 | 0 |
| [`deposit_obligation_collateral`](./instructions/deposit_obligation_collateral.md) | `solana.kamino_lending.deposit_obligation_collateral` | 8 | 1 |
| [`deposit_obligation_collateral_v2`](./instructions/deposit_obligation_collateral_v2.md) | `solana.kamino_lending.deposit_obligation_collateral_v2` | 12 | 1 |
| [`withdraw_obligation_collateral`](./instructions/withdraw_obligation_collateral.md) | `solana.kamino_lending.withdraw_obligation_collateral` | 9 | 1 |
| [`withdraw_obligation_collateral_v2`](./instructions/withdraw_obligation_collateral_v2.md) | `solana.kamino_lending.withdraw_obligation_collateral_v2` | 12 | 1 |
| [`borrow_obligation_liquidity`](./instructions/borrow_obligation_liquidity.md) | `solana.kamino_lending.borrow_obligation_liquidity` | 12 | 1 |
| [`borrow_obligation_liquidity_v2`](./instructions/borrow_obligation_liquidity_v2.md) | `solana.kamino_lending.borrow_obligation_liquidity_v2` | 15 | 1 |
| [`repay_obligation_liquidity`](./instructions/repay_obligation_liquidity.md) | `solana.kamino_lending.repay_obligation_liquidity` | 9 | 1 |
| [`repay_obligation_liquidity_v2`](./instructions/repay_obligation_liquidity_v2.md) | `solana.kamino_lending.repay_obligation_liquidity_v2` | 13 | 1 |
| [`repay_and_withdraw_and_redeem`](./instructions/repay_and_withdraw_and_redeem.md) | `solana.kamino_lending.repay_and_withdraw_and_redeem` | 28 | 2 |
| [`deposit_and_withdraw`](./instructions/deposit_and_withdraw.md) | `solana.kamino_lending.deposit_and_withdraw` | 33 | 2 |
| [`deposit_reserve_liquidity_and_obligation_collateral`](./instructions/deposit_reserve_liquidity_and_obligation_collateral.md) | `solana.kamino_lending.deposit_reserve_liquidity_and_obligation_collateral` | 14 | 1 |
| [`deposit_reserve_liquidity_and_obligation_collateral_v2`](./instructions/deposit_reserve_liquidity_and_obligation_collateral_v2.md) | `solana.kamino_lending.deposit_reserve_liquidity_and_obligation_collateral_v2` | 17 | 1 |
| [`withdraw_obligation_collateral_and_redeem_reserve_collateral`](./instructions/withdraw_obligation_collateral_and_redeem_reserve_collateral.md) | `solana.kamino_lending.withdraw_obligation_collateral_and_redeem_reserve_collateral` | 14 | 1 |
| [`withdraw_obligation_collateral_and_redeem_reserve_collateral_v2`](./instructions/withdraw_obligation_collateral_and_redeem_reserve_collateral_v2.md) | `solana.kamino_lending.withdraw_obligation_collateral_and_redeem_reserve_collateral_v2` | 17 | 1 |
| [`liquidate_obligation_and_redeem_reserve_collateral`](./instructions/liquidate_obligation_and_redeem_reserve_collateral.md) | `solana.kamino_lending.liquidate_obligation_and_redeem_reserve_collateral` | 20 | 3 |
| [`liquidate_obligation_and_redeem_reserve_collateral_v2`](./instructions/liquidate_obligation_and_redeem_reserve_collateral_v2.md) | `solana.kamino_lending.liquidate_obligation_and_redeem_reserve_collateral_v2` | 25 | 3 |
| [`flash_repay_reserve_liquidity`](./instructions/flash_repay_reserve_liquidity.md) | `solana.kamino_lending.flash_repay_reserve_liquidity` | 12 | 2 |
| [`flash_borrow_reserve_liquidity`](./instructions/flash_borrow_reserve_liquidity.md) | `solana.kamino_lending.flash_borrow_reserve_liquidity` | 12 | 1 |
| [`request_elevation_group`](./instructions/request_elevation_group.md) | `solana.kamino_lending.request_elevation_group` | 3 | 1 |
| [`init_referrer_token_state`](./instructions/init_referrer_token_state.md) | `solana.kamino_lending.init_referrer_token_state` | 7 | 0 |
| [`init_user_metadata`](./instructions/init_user_metadata.md) | `solana.kamino_lending.init_user_metadata` | 6 | 1 |
| [`withdraw_referrer_fees`](./instructions/withdraw_referrer_fees.md) | `solana.kamino_lending.withdraw_referrer_fees` | 9 | 0 |
| [`init_referrer_state_and_short_url`](./instructions/init_referrer_state_and_short_url.md) | `solana.kamino_lending.init_referrer_state_and_short_url` | 6 | 1 |
| [`delete_referrer_state_and_short_url`](./instructions/delete_referrer_state_and_short_url.md) | `solana.kamino_lending.delete_referrer_state_and_short_url` | 5 | 0 |
| [`set_obligation_order`](./instructions/set_obligation_order.md) | `solana.kamino_lending.set_obligation_order` | 3 | 2 |
| [`set_borrow_order`](./instructions/set_borrow_order.md) | `solana.kamino_lending.set_borrow_order` | 9 | 6 |
| [`update_obligation_config`](./instructions/update_obligation_config.md) | `solana.kamino_lending.update_obligation_config` | 5 | 2 |
| [`rollover_fixed_term_borrow`](./instructions/rollover_fixed_term_borrow.md) | `solana.kamino_lending.rollover_fixed_term_borrow` | 15 | 0 |
| [`fill_borrow_order`](./instructions/fill_borrow_order.md) | `solana.kamino_lending.fill_borrow_order` | 17 | 0 |
| [`enqueue_to_withdraw`](./instructions/enqueue_to_withdraw.md) | `solana.kamino_lending.enqueue_to_withdraw` | 15 | 2 |
| [`withdraw_queued_liquidity`](./instructions/withdraw_queued_liquidity.md) | `solana.kamino_lending.withdraw_queued_liquidity` | 19 | 0 |
| [`recover_invalid_ticket_collateral`](./instructions/recover_invalid_ticket_collateral.md) | `solana.kamino_lending.recover_invalid_ticket_collateral` | 11 | 1 |
| [`cancel_withdraw_ticket`](./instructions/cancel_withdraw_ticket.md) | `solana.kamino_lending.cancel_withdraw_ticket` | 9 | 2 |
| [`init_global_config`](./instructions/init_global_config.md) | `solana.kamino_lending.init_global_config` | 5 | 0 |
| [`update_global_config`](./instructions/update_global_config.md) | `solana.kamino_lending.update_global_config` | 2 | 2 |
| [`update_global_config_admin`](./instructions/update_global_config_admin.md) | `solana.kamino_lending.update_global_config_admin` | 2 | 0 |
| [`idl_missing_types`](./instructions/idl_missing_types.md) | `solana.kamino_lending.idl_missing_types` | 4 | 6 |

## Related programs

- [Kamino Farms](../kamino_farms/README.md) — Yield farming and reward distribution on Kamino
- [Kamino Vault](../kamino_vault/README.md) — Automated yield strategies on Kamino
- [Kamino Limit Orders](../kamino_limit_orders/README.md) — On-chain limit orders within the Kamino ecosystem

## Keywords

`kamino lending api` · `kamino solana data` · `solana lending data` · `kamino liquidation`

> ### Stream Kamino Lending in production
>
> Every Kamino Lending instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Kamino Lending on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_lending)

---

<sub>Reference for the Kamino Lending program (`KLend2g3cP87fffoy8q1mQqGKjrxjC8boSyAYavgmjD`). Live page: [https://nolimitnodes.com/products/program-streams/kamino_lending](https://nolimitnodes.com/products/program-streams/kamino_lending). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
