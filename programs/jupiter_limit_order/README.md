<sub>[home](../../README.md) · [programs](../README.md) · jupiter_limit_order</sub>

# Jupiter Limit Orders

> On-chain limit orders with Jupiter's liquidity

Stream every Jupiter Limit Order interaction. Order creation, fills, cancellations, and expiry events. 9 decoded streams for Jupiter's limit order system.

Stream every `jupiter_limit_order` instruction and event over gRPC. 9 decoded instructions, 0 decoded events, 9 total topics under the `solana.jupiter_limit_order.*` namespace. [View Jupiter Limit Orders on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_limit_order)

## Program facts

| | |
|---|---|
| Program ID | `jupoNjAxXgZ4rjzxzPMP4oxduvQsQtZzyknqvzYNrNu` |
| Topic prefix | `solana.jupiter_limit_order.*` |
| Instructions | 9 |
| Events | 0 |
| Total streams | 9 |
| Category | DeFi |
| Live page | [https://nolimitnodes.com/products/program-streams/jupiter_limit_order](https://nolimitnodes.com/products/program-streams/jupiter_limit_order) |

## Use cases

- Order book depth analysis
- Fill rate monitoring
- Smart money order tracking
- Limit order analytics

## Instructions (9)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`initialize_order`](./instructions/initialize_order.md) | `solana.jupiter_limit_order.initialize_order` | 12 | 3 |
| [`fill_order`](./instructions/fill_order.md) | `solana.jupiter_limit_order.fill_order` | 12 | 2 |
| [`pre_flash_fill_order`](./instructions/pre_flash_fill_order.md) | `solana.jupiter_limit_order.pre_flash_fill_order` | 8 | 1 |
| [`flash_fill_order`](./instructions/flash_fill_order.md) | `solana.jupiter_limit_order.flash_fill_order` | 14 | 1 |
| [`cancel_order`](./instructions/cancel_order.md) | `solana.jupiter_limit_order.cancel_order` | 7 | 0 |
| [`cancel_expired_order`](./instructions/cancel_expired_order.md) | `solana.jupiter_limit_order.cancel_expired_order` | 7 | 0 |
| [`withdraw_fee`](./instructions/withdraw_fee.md) | `solana.jupiter_limit_order.withdraw_fee` | 6 | 1 |
| [`init_fee`](./instructions/init_fee.md) | `solana.jupiter_limit_order.init_fee` | 3 | 4 |
| [`update_fee`](./instructions/update_fee.md) | `solana.jupiter_limit_order.update_fee` | 2 | 4 |

## Related programs

- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool
- [Jupiter DCA](../jupiter_dca/README.md) — Dollar cost averaging with automatic execution on Jupiter

## Keywords

`jupiter limit order api` · `jupiter limit order data` · `solana limit orders`

> ### Stream Jupiter Limit Orders in production
>
> Every Jupiter Limit Orders instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Jupiter Limit Orders on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_limit_order)

---

<sub>Reference for the Jupiter Limit Orders program (`jupoNjAxXgZ4rjzxzPMP4oxduvQsQtZzyknqvzYNrNu`). Live page: [https://nolimitnodes.com/products/program-streams/jupiter_limit_order](https://nolimitnodes.com/products/program-streams/jupiter_limit_order). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
