<sub>[home](../../README.md) · [programs](../README.md) · boop_boop</sub>

# Boop

> Social token launchpad with Meteora-integrated liquidity

Stream every Boop interaction. Token launches, bonding curve trades, Meteora pool migrations, liquidity management, and operator controls. 54 decoded streams covering the full lifecycle of social tokens on Boop.

Stream every `boop_boop` instruction and event over gRPC. 29 decoded instructions, 25 decoded events, 54 total topics under the `solana.boop_boop.*` namespace. [View Boop on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/boop_boop)

## Program facts

| | |
|---|---|
| Program ID | `boop8hVGQGqehUK2iVEMEnMrL5RbjywRzHKBmBE7ry4` |
| Topic prefix | `solana.boop_boop.*` |
| Instructions | 29 |
| Events | 25 |
| Total streams | 54 |
| Category | Launchpad |
| Live page | [https://nolimitnodes.com/products/program-streams/boop_boop](https://nolimitnodes.com/products/program-streams/boop_boop) |

## Use cases

- New social token launch detection
- Bonding curve trade monitoring
- Meteora migration tracking
- Social token analytics
- Automated trading on Boop launches

## Instructions (29)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`add_operators`](./instructions/add_operators.md) | `solana.boop_boop.add_operators` | 3 | 1 |
| [`buy_token`](./instructions/buy_token.md) | `solana.boop_boop.buy_token` | 13 | 2 |
| [`cancel_authority_transfer`](./instructions/cancel_authority_transfer.md) | `solana.boop_boop.cancel_authority_transfer` | 3 | 0 |
| [`close_bonding_curve_vault`](./instructions/close_bonding_curve_vault.md) | `solana.boop_boop.close_bonding_curve_vault` | 12 | 0 |
| [`collect_meteora_trading_fees`](./instructions/collect_meteora_trading_fees.md) | `solana.boop_boop.collect_meteora_trading_fees` | 18 | 0 |
| [`collect_meteora_trading_fees_v2`](./instructions/collect_meteora_trading_fees_v2.md) | `solana.boop_boop.collect_meteora_trading_fees_v2` | 19 | 0 |
| [`collect_trading_fees`](./instructions/collect_trading_fees.md) | `solana.boop_boop.collect_trading_fees` | 24 | 0 |
| [`collect_trading_fees_v2`](./instructions/collect_trading_fees_v2.md) | `solana.boop_boop.collect_trading_fees_v2` | 24 | 0 |
| [`complete_authority_transfer`](./instructions/complete_authority_transfer.md) | `solana.boop_boop.complete_authority_transfer` | 3 | 0 |
| [`create_meteora_pool`](./instructions/create_meteora_pool.md) | `solana.boop_boop.create_meteora_pool` | 21 | 0 |
| [`create_raydium_pool`](./instructions/create_raydium_pool.md) | `solana.boop_boop.create_raydium_pool` | 22 | 0 |
| [`create_raydium_random_pool`](./instructions/create_raydium_random_pool.md) | `solana.boop_boop.create_raydium_random_pool` | 22 | 0 |
| [`create_token`](./instructions/create_token.md) | `solana.boop_boop.create_token` | 8 | 4 |
| [`create_token_fallback`](./instructions/create_token_fallback.md) | `solana.boop_boop.create_token_fallback` | 8 | 4 |
| [`deploy_bonding_curve`](./instructions/deploy_bonding_curve.md) | `solana.boop_boop.deploy_bonding_curve` | 10 | 2 |
| [`deploy_bonding_curve_fallback`](./instructions/deploy_bonding_curve_fallback.md) | `solana.boop_boop.deploy_bonding_curve_fallback` | 10 | 2 |
| [`deposit_into_raydium`](./instructions/deposit_into_raydium.md) | `solana.boop_boop.deposit_into_raydium` | 21 | 3 |
| [`graduate`](./instructions/graduate.md) | `solana.boop_boop.graduate` | 15 | 0 |
| [`initialize`](./instructions/initialize.md) | `solana.boop_boop.initialize` | 3 | 2 |
| [`initiate_authority_transfer`](./instructions/initiate_authority_transfer.md) | `solana.boop_boop.initiate_authority_transfer` | 3 | 1 |
| [`lock_raydium_liquidity`](./instructions/lock_raydium_liquidity.md) | `solana.boop_boop.lock_raydium_liquidity` | 22 | 0 |
| [`remove_operators`](./instructions/remove_operators.md) | `solana.boop_boop.remove_operators` | 3 | 1 |
| [`sell_token`](./instructions/sell_token.md) | `solana.boop_boop.sell_token` | 12 | 2 |
| [`split_post_graduation_trading_fees`](./instructions/split_post_graduation_trading_fees.md) | `solana.boop_boop.split_post_graduation_trading_fees` | 24 | 0 |
| [`split_trading_fees`](./instructions/split_trading_fees.md) | `solana.boop_boop.split_trading_fees` | 24 | 0 |
| [`swap_sol_for_tokens_on_raydium`](./instructions/swap_sol_for_tokens_on_raydium.md) | `solana.boop_boop.swap_sol_for_tokens_on_raydium` | 16 | 2 |
| [`swap_tokens_for_sol_on_raydium`](./instructions/swap_tokens_for_sol_on_raydium.md) | `solana.boop_boop.swap_tokens_for_sol_on_raydium` | 16 | 2 |
| [`toggle_paused`](./instructions/toggle_paused.md) | `solana.boop_boop.toggle_paused` | 2 | 0 |
| [`update_config`](./instructions/update_config.md) | `solana.boop_boop.update_config` | 3 | 11 |

## Events (25)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`authority_transfer_cancelled_event`](./events/authority_transfer_cancelled_event.md) | `solana.boop_boop.authority_transfer_cancelled_event` | 0 |
| [`authority_transfer_completed_event`](./events/authority_transfer_completed_event.md) | `solana.boop_boop.authority_transfer_completed_event` | 2 |
| [`authority_transfer_initiated_event`](./events/authority_transfer_initiated_event.md) | `solana.boop_boop.authority_transfer_initiated_event` | 2 |
| [`bonding_curve_deployed_event`](./events/bonding_curve_deployed_event.md) | `solana.boop_boop.bonding_curve_deployed_event` | 2 |
| [`bonding_curve_deployed_fallback_event`](./events/bonding_curve_deployed_fallback_event.md) | `solana.boop_boop.bonding_curve_deployed_fallback_event` | 2 |
| [`bonding_curve_vault_closed_event`](./events/bonding_curve_vault_closed_event.md) | `solana.boop_boop.bonding_curve_vault_closed_event` | 3 |
| [`config_updated_event`](./events/config_updated_event.md) | `solana.boop_boop.config_updated_event` | 11 |
| [`liquidity_deposited_into_raydium_event`](./events/liquidity_deposited_into_raydium_event.md) | `solana.boop_boop.liquidity_deposited_into_raydium_event` | 5 |
| [`operators_added_event`](./events/operators_added_event.md) | `solana.boop_boop.operators_added_event` | 1 |
| [`operators_removed_event`](./events/operators_removed_event.md) | `solana.boop_boop.operators_removed_event` | 1 |
| [`paused_toggled_event`](./events/paused_toggled_event.md) | `solana.boop_boop.paused_toggled_event` | 1 |
| [`post_graduation_trading_fees_split_event`](./events/post_graduation_trading_fees_split_event.md) | `solana.boop_boop.post_graduation_trading_fees_split_event` | 2 |
| [`raydium_liquidity_locked_event`](./events/raydium_liquidity_locked_event.md) | `solana.boop_boop.raydium_liquidity_locked_event` | 3 |
| [`raydium_pool_created_event`](./events/raydium_pool_created_event.md) | `solana.boop_boop.raydium_pool_created_event` | 2 |
| [`raydium_random_pool_created_event`](./events/raydium_random_pool_created_event.md) | `solana.boop_boop.raydium_random_pool_created_event` | 2 |
| [`swap_sol_for_tokens_on_raydium_event`](./events/swap_sol_for_tokens_on_raydium_event.md) | `solana.boop_boop.swap_sol_for_tokens_on_raydium_event` | 3 |
| [`swap_tokens_for_sol_on_raydium_event`](./events/swap_tokens_for_sol_on_raydium_event.md) | `solana.boop_boop.swap_tokens_for_sol_on_raydium_event` | 3 |
| [`token_bought_event`](./events/token_bought_event.md) | `solana.boop_boop.token_bought_event` | 6 |
| [`token_created_event`](./events/token_created_event.md) | `solana.boop_boop.token_created_event` | 3 |
| [`token_created_fallback_event`](./events/token_created_fallback_event.md) | `solana.boop_boop.token_created_fallback_event` | 3 |
| [`token_graduated_event`](./events/token_graduated_event.md) | `solana.boop_boop.token_graduated_event` | 4 |
| [`token_sold_event`](./events/token_sold_event.md) | `solana.boop_boop.token_sold_event` | 6 |
| [`trading_fees_collected_event`](./events/trading_fees_collected_event.md) | `solana.boop_boop.trading_fees_collected_event` | 2 |
| [`trading_fees_collected_v2_event`](./events/trading_fees_collected_v2_event.md) | `solana.boop_boop.trading_fees_collected_v2_event` | 2 |
| [`trading_fees_split_event`](./events/trading_fees_split_event.md) | `solana.boop_boop.trading_fees_split_event` | 2 |

## Related programs

- [PumpFun](../pump_fun/README.md) — The memecoin launchpad powering Solana's token economy
- [Meteora DLMM](../meteora_dlmm/README.md) — Dynamic liquidity with dynamic fees that adapt to volatility
- [Meteora Dynamic Bonding Curve](../meteora_dynamic_bonding_curve/README.md) — Token launches with dynamic bonding curves on Meteora

## Keywords

`boop solana` · `boop token launch` · `boop api` · `social token solana`

> ### Stream Boop in production
>
> Every Boop instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Boop on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/boop_boop)

---

<sub>Reference for the Boop program (`boop8hVGQGqehUK2iVEMEnMrL5RbjywRzHKBmBE7ry4`). Live page: [https://nolimitnodes.com/products/program-streams/boop_boop](https://nolimitnodes.com/products/program-streams/boop_boop). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
