<sub>[home](../../README.md) · [programs](../README.md) · kamino_limit_orders</sub>

# Kamino Limit Orders

> On-chain limit orders within the Kamino ecosystem

Stream every Kamino Limit Order interaction. Order placements, fills, cancellations, and modifications. 15 decoded streams for Kamino's limit order system.

Stream every `kamino_limit_orders` instruction and event over gRPC. 15 decoded instructions, 0 decoded events, 15 total topics under the `solana.kamino_limit_orders.*` namespace. [View Kamino Limit Orders on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_limit_orders)

## Program facts

| | |
|---|---|
| Program ID | `LiMoM9rMhrdYrfzUCxQppvxCSG1FcrUK9G8uLq4A1GF` |
| Topic prefix | `solana.kamino_limit_orders.*` |
| Instructions | 15 |
| Events | 0 |
| Total streams | 15 |
| Category | DeFi |
| Live page | [https://nolimitnodes.com/products/program-streams/kamino_limit_orders](https://nolimitnodes.com/products/program-streams/kamino_limit_orders) |

## Use cases

- Order monitoring
- Fill analytics
- Trading pattern analysis
- Smart money tracking

## Instructions (15)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`initialize_global_config`](./instructions/initialize_global_config.md) | `solana.kamino_limit_orders.initialize_global_config` | 3 | 0 |
| [`initialize_vault`](./instructions/initialize_vault.md) | `solana.kamino_limit_orders.initialize_vault` | 7 | 0 |
| [`create_order`](./instructions/create_order.md) | `solana.kamino_limit_orders.create_order` | 13 | 3 |
| [`update_order`](./instructions/update_order.md) | `solana.kamino_limit_orders.update_order` | 3 | 2 |
| [`close_order_and_claim_tip`](./instructions/close_order_and_claim_tip.md) | `solana.kamino_limit_orders.close_order_and_claim_tip` | 12 | 0 |
| [`take_order`](./instructions/take_order.md) | `solana.kamino_limit_orders.take_order` | 23 | 3 |
| [`flash_take_order_start`](./instructions/flash_take_order_start.md) | `solana.kamino_limit_orders.flash_take_order_start` | 23 | 3 |
| [`flash_take_order_end`](./instructions/flash_take_order_end.md) | `solana.kamino_limit_orders.flash_take_order_end` | 23 | 3 |
| [`update_global_config`](./instructions/update_global_config.md) | `solana.kamino_limit_orders.update_global_config` | 2 | 2 |
| [`update_global_config_admin`](./instructions/update_global_config_admin.md) | `solana.kamino_limit_orders.update_global_config_admin` | 2 | 0 |
| [`withdraw_host_tip`](./instructions/withdraw_host_tip.md) | `solana.kamino_limit_orders.withdraw_host_tip` | 4 | 0 |
| [`log_user_swap_balances_start`](./instructions/log_user_swap_balances_start.md) | `solana.kamino_limit_orders.log_user_swap_balances_start` | 13 | 0 |
| [`log_user_swap_balances_end`](./instructions/log_user_swap_balances_end.md) | `solana.kamino_limit_orders.log_user_swap_balances_end` | 13 | 8 |
| [`assert_user_swap_balances_start`](./instructions/assert_user_swap_balances_start.md) | `solana.kamino_limit_orders.assert_user_swap_balances_start` | 7 | 0 |
| [`assert_user_swap_balances_end`](./instructions/assert_user_swap_balances_end.md) | `solana.kamino_limit_orders.assert_user_swap_balances_end` | 7 | 2 |

## Related programs

- [Kamino Lending](../kamino_lending/README.md) — Solana's largest lending and borrowing protocol
- [Jupiter Limit Orders](../jupiter_limit_order/README.md) — On-chain limit orders with Jupiter's liquidity

## Keywords

`kamino limit orders` · `kamino trading api` · `solana limit orders kamino`

> ### Stream Kamino Limit Orders in production
>
> Every Kamino Limit Orders instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Kamino Limit Orders on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_limit_orders)

---

<sub>Reference for the Kamino Limit Orders program (`LiMoM9rMhrdYrfzUCxQppvxCSG1FcrUK9G8uLq4A1GF`). Live page: [https://nolimitnodes.com/products/program-streams/kamino_limit_orders](https://nolimitnodes.com/products/program-streams/kamino_limit_orders). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
