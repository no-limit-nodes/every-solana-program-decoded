<sub>[home](../../README.md) · [programs](../README.md) · meteora_pools</sub>

# Meteora Pools

> Standard constant product pools on Meteora

Stream every Meteora Pools interaction. Swaps, pool operations, liquidity management, and fee handling. 26 decoded streams for Meteora's standard pool infrastructure.

Stream every `meteora_pools` instruction and event over gRPC. 26 decoded instructions, 0 decoded events, 26 total topics under the `solana.meteora_pools.*` namespace. [View Meteora Pools on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_pools)

## Program facts

| | |
|---|---|
| Program ID | `Eo7WjKq67rjJQSZxS6z3YkapzY3eMj6Xy8X5EQVn5UaB` |
| Topic prefix | `solana.meteora_pools.*` |
| Instructions | 26 |
| Events | 0 |
| Total streams | 26 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/meteora_pools](https://nolimitnodes.com/products/program-streams/meteora_pools) |

## Use cases

- Swap monitoring
- Pool analytics
- LP management
- Cross-pool arbitrage

## Instructions (26)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`initialize_permissioned_pool`](./instructions/initialize_permissioned_pool.md) | `solana.meteora_pools.initialize_permissioned_pool` | 24 | 1 |
| [`initialize_permissionless_pool`](./instructions/initialize_permissionless_pool.md) | `solana.meteora_pools.initialize_permissionless_pool` | 26 | 3 |
| [`initialize_permissionless_pool_with_fee_tier`](./instructions/initialize_permissionless_pool_with_fee_tier.md) | `solana.meteora_pools.initialize_permissionless_pool_with_fee_tier` | 26 | 4 |
| [`enable_or_disable_pool`](./instructions/enable_or_disable_pool.md) | `solana.meteora_pools.enable_or_disable_pool` | 2 | 1 |
| [`swap`](./instructions/swap.md) | `solana.meteora_pools.swap` | 15 | 2 |
| [`remove_liquidity_single_side`](./instructions/remove_liquidity_single_side.md) | `solana.meteora_pools.remove_liquidity_single_side` | 15 | 2 |
| [`add_imbalance_liquidity`](./instructions/add_imbalance_liquidity.md) | `solana.meteora_pools.add_imbalance_liquidity` | 16 | 3 |
| [`remove_balance_liquidity`](./instructions/remove_balance_liquidity.md) | `solana.meteora_pools.remove_balance_liquidity` | 16 | 3 |
| [`add_balance_liquidity`](./instructions/add_balance_liquidity.md) | `solana.meteora_pools.add_balance_liquidity` | 16 | 3 |
| [`set_pool_fees`](./instructions/set_pool_fees.md) | `solana.meteora_pools.set_pool_fees` | 2 | 2 |
| [`override_curve_param`](./instructions/override_curve_param.md) | `solana.meteora_pools.override_curve_param` | 2 | 1 |
| [`get_pool_info`](./instructions/get_pool_info.md) | `solana.meteora_pools.get_pool_info` | 8 | 0 |
| [`bootstrap_liquidity`](./instructions/bootstrap_liquidity.md) | `solana.meteora_pools.bootstrap_liquidity` | 16 | 2 |
| [`create_mint_metadata`](./instructions/create_mint_metadata.md) | `solana.meteora_pools.create_mint_metadata` | 7 | 0 |
| [`create_lock_escrow`](./instructions/create_lock_escrow.md) | `solana.meteora_pools.create_lock_escrow` | 6 | 0 |
| [`lock`](./instructions/lock.md) | `solana.meteora_pools.lock` | 13 | 1 |
| [`claim_fee`](./instructions/claim_fee.md) | `solana.meteora_pools.claim_fee` | 18 | 1 |
| [`create_config`](./instructions/create_config.md) | `solana.meteora_pools.create_config` | 3 | 8 |
| [`close_config`](./instructions/close_config.md) | `solana.meteora_pools.close_config` | 3 | 0 |
| [`initialize_permissionless_constant_product_pool_with_config`](./instructions/initialize_permissionless_constant_product_pool_with_config.md) | `solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config` | 26 | 2 |
| [`initialize_permissionless_constant_product_pool_with_config2`](./instructions/initialize_permissionless_constant_product_pool_with_config2.md) | `solana.meteora_pools.initialize_permissionless_constant_product_pool_with_config2` | 26 | 3 |
| [`initialize_customizable_permissionless_constant_product_pool`](./instructions/initialize_customizable_permissionless_constant_product_pool.md) | `solana.meteora_pools.initialize_customizable_permissionless_constant_product_pool` | 25 | 7 |
| [`update_activation_point`](./instructions/update_activation_point.md) | `solana.meteora_pools.update_activation_point` | 2 | 1 |
| [`withdraw_protocol_fees`](./instructions/withdraw_protocol_fees.md) | `solana.meteora_pools.withdraw_protocol_fees` | 7 | 0 |
| [`set_whitelisted_vault`](./instructions/set_whitelisted_vault.md) | `solana.meteora_pools.set_whitelisted_vault` | 2 | 1 |
| [`partner_claim_fee`](./instructions/partner_claim_fee.md) | `solana.meteora_pools.partner_claim_fee` | 8 | 2 |

## Related programs

- [Meteora DLMM](../meteora_dlmm/README.md) — Dynamic liquidity with dynamic fees that adapt to volatility
- [Meteora AMM](../meteora_amm/README.md) — Meteora's automated market maker with multi-pool architecture

## Keywords

`meteora pools api` · `meteora standard pools` · `meteora swap data`

> ### Stream Meteora Pools in production
>
> Every Meteora Pools instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Meteora Pools on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_pools)

---

<sub>Reference for the Meteora Pools program (`Eo7WjKq67rjJQSZxS6z3YkapzY3eMj6Xy8X5EQVn5UaB`). Live page: [https://nolimitnodes.com/products/program-streams/meteora_pools](https://nolimitnodes.com/products/program-streams/meteora_pools). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
