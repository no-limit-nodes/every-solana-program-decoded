<sub>[home](../../README.md) · [programs](../README.md) · raydium_launchpad</sub>

# Raydium Launchpad

> Raydium's token launch platform with built-in liquidity

Stream every Raydium Launchpad interaction. Pool creation, token purchases, claim operations, migrations, and vesting. 29 decoded streams covering Raydium's native token launch infrastructure.

Stream every `raydium_launchpad` instruction and event over gRPC. 25 decoded instructions, 4 decoded events, 29 total topics under the `solana.raydium_launchpad.*` namespace. [View Raydium Launchpad on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_launchpad)

## Program facts

| | |
|---|---|
| Program ID | `LanMV9sAd7wArD4vJFi2qDdfnVhFxYSUg6eADduJ3uj` |
| Topic prefix | `solana.raydium_launchpad.*` |
| Instructions | 25 |
| Events | 4 |
| Total streams | 29 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/raydium_launchpad](https://nolimitnodes.com/products/program-streams/raydium_launchpad) |

## Use cases

- New Raydium launch detection
- Token sale monitoring
- Vesting schedule tracking
- Migration event alerts
- Launchpad analytics

## Instructions (25)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`buy_exact_in`](./instructions/buy_exact_in.md) | `solana.raydium_launchpad.buy_exact_in` | 15 | 3 |
| [`buy_exact_out`](./instructions/buy_exact_out.md) | `solana.raydium_launchpad.buy_exact_out` | 15 | 3 |
| [`claim_creator_fee`](./instructions/claim_creator_fee.md) | `solana.raydium_launchpad.claim_creator_fee` | 8 | 0 |
| [`claim_platform_fee`](./instructions/claim_platform_fee.md) | `solana.raydium_launchpad.claim_platform_fee` | 10 | 0 |
| [`claim_platform_fee_from_vault`](./instructions/claim_platform_fee_from_vault.md) | `solana.raydium_launchpad.claim_platform_fee_from_vault` | 9 | 0 |
| [`claim_vested_token`](./instructions/claim_vested_token.md) | `solana.raydium_launchpad.claim_vested_token` | 10 | 0 |
| [`close_platform_global_access`](./instructions/close_platform_global_access.md) | `solana.raydium_launchpad.close_platform_global_access` | 4 | 0 |
| [`collect_fee`](./instructions/collect_fee.md) | `solana.raydium_launchpad.collect_fee` | 8 | 0 |
| [`collect_migrate_fee`](./instructions/collect_migrate_fee.md) | `solana.raydium_launchpad.collect_migrate_fee` | 8 | 0 |
| [`create_config`](./instructions/create_config.md) | `solana.raydium_launchpad.create_config` | 8 | 4 |
| [`create_platform_config`](./instructions/create_platform_config.md) | `solana.raydium_launchpad.create_platform_config` | 8 | 7 |
| [`create_platform_global_access`](./instructions/create_platform_global_access.md) | `solana.raydium_launchpad.create_platform_global_access` | 5 | 0 |
| [`create_platform_vesting_account`](./instructions/create_platform_vesting_account.md) | `solana.raydium_launchpad.create_platform_vesting_account` | 6 | 0 |
| [`create_vesting_account`](./instructions/create_vesting_account.md) | `solana.raydium_launchpad.create_vesting_account` | 5 | 1 |
| [`initialize`](./instructions/initialize.md) | `solana.raydium_launchpad.initialize` | 18 | 3 |
| [`initialize_v2`](./instructions/initialize_v2.md) | `solana.raydium_launchpad.initialize_v2` | 18 | 4 |
| [`initialize_with_token2022`](./instructions/initialize_with_token2022.md) | `solana.raydium_launchpad.initialize_with_token2022` | 15 | 5 |
| [`migrate_to_amm`](./instructions/migrate_to_amm.md) | `solana.raydium_launchpad.migrate_to_amm` | 32 | 3 |
| [`migrate_to_cpswap`](./instructions/migrate_to_cpswap.md) | `solana.raydium_launchpad.migrate_to_cpswap` | 28 | 0 |
| [`remove_platform_curve_param`](./instructions/remove_platform_curve_param.md) | `solana.raydium_launchpad.remove_platform_curve_param` | 2 | 1 |
| [`sell_exact_in`](./instructions/sell_exact_in.md) | `solana.raydium_launchpad.sell_exact_in` | 15 | 3 |
| [`sell_exact_out`](./instructions/sell_exact_out.md) | `solana.raydium_launchpad.sell_exact_out` | 15 | 3 |
| [`update_config`](./instructions/update_config.md) | `solana.raydium_launchpad.update_config` | 2 | 2 |
| [`update_platform_config`](./instructions/update_platform_config.md) | `solana.raydium_launchpad.update_platform_config` | 2 | 1 |
| [`update_platform_curve_param`](./instructions/update_platform_curve_param.md) | `solana.raydium_launchpad.update_platform_curve_param` | 4 | 2 |

## Events (4)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`claim_vested_event`](./events/claim_vested_event.md) | `solana.raydium_launchpad.claim_vested_event` | 3 |
| [`create_vesting_event`](./events/create_vesting_event.md) | `solana.raydium_launchpad.create_vesting_event` | 3 |
| [`pool_create_event`](./events/pool_create_event.md) | `solana.raydium_launchpad.pool_create_event` | 7 |
| [`trade_event`](./events/trade_event.md) | `solana.raydium_launchpad.trade_event` | 17 |

## Related programs

- [Raydium AMM](../raydium/README.md) — Solana's original and largest automated market maker
- [Raydium CLMM](../raydium_clmm/README.md) — Raydium's concentrated liquidity for capital-efficient trading
- [Raydium CPMM](../raydium_cpmm/README.md) — Raydium's constant product pools for broad token coverage

## Keywords

`raydium launchpad` · `raydium launch api` · `raydium ido` · `raydium token sale`

> ### Stream Raydium Launchpad in production
>
> Every Raydium Launchpad instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Raydium Launchpad on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_launchpad)

---

<sub>Reference for the Raydium Launchpad program (`LanMV9sAd7wArD4vJFi2qDdfnVhFxYSUg6eADduJ3uj`). Live page: [https://nolimitnodes.com/products/program-streams/raydium_launchpad](https://nolimitnodes.com/products/program-streams/raydium_launchpad). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
