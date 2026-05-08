<sub>[home](../../README.md) · [programs](../README.md) · stabble_weighted_swap</sub>

# Stabble Weighted Swap

> Weighted pool swaps for balanced portfolio trading

Stream every Stabble Weighted Swap interaction. Swaps, pool operations, and liquidity management for weighted pools. 15 decoded streams for Stabble's Balancer-style weighted pool system.

Stream every `stabble_weighted_swap` instruction and event over gRPC. 13 decoded instructions, 2 decoded events, 15 total topics under the `solana.stabble_weighted_swap.*` namespace. [View Stabble Weighted Swap on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/stabble_weighted_swap)

## Program facts

| | |
|---|---|
| Program ID | `swapFpHZwjELNnjvThjajtiVmkz3yPQEHjLtka2fwHW` |
| Topic prefix | `solana.stabble_weighted_swap.*` |
| Instructions | 13 |
| Events | 2 |
| Total streams | 15 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/stabble_weighted_swap](https://nolimitnodes.com/products/program-streams/stabble_weighted_swap) |

## Use cases

- Weighted pool analytics
- Portfolio rebalancing monitoring
- Cross-pool arbitrage
- LP performance tracking

## Instructions (13)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`accept_owner`](./instructions/accept_owner.md) | `solana.stabble_weighted_swap.accept_owner` | 2 | 0 |
| [`change_max_supply`](./instructions/change_max_supply.md) | `solana.stabble_weighted_swap.change_max_supply` | 2 | 1 |
| [`change_swap_fee`](./instructions/change_swap_fee.md) | `solana.stabble_weighted_swap.change_swap_fee` | 2 | 1 |
| [`deposit`](./instructions/deposit.md) | `solana.stabble_weighted_swap.deposit` | 9 | 2 |
| [`initialize`](./instructions/initialize.md) | `solana.stabble_weighted_swap.initialize` | 6 | 3 |
| [`pause`](./instructions/pause.md) | `solana.stabble_weighted_swap.pause` | 2 | 0 |
| [`reject_owner`](./instructions/reject_owner.md) | `solana.stabble_weighted_swap.reject_owner` | 2 | 0 |
| [`shutdown`](./instructions/shutdown.md) | `solana.stabble_weighted_swap.shutdown` | 2 | 0 |
| [`swap`](./instructions/swap.md) | `solana.stabble_weighted_swap.swap` | 12 | 2 |
| [`swap_v2`](./instructions/swap_v2.md) | `solana.stabble_weighted_swap.swap_v2` | 15 | 2 |
| [`transfer_owner`](./instructions/transfer_owner.md) | `solana.stabble_weighted_swap.transfer_owner` | 2 | 1 |
| [`unpause`](./instructions/unpause.md) | `solana.stabble_weighted_swap.unpause` | 2 | 0 |
| [`withdraw`](./instructions/withdraw.md) | `solana.stabble_weighted_swap.withdraw` | 10 | 2 |

## Events (2)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`pool_balance_updated_event`](./events/pool_balance_updated_event.md) | `solana.stabble_weighted_swap.pool_balance_updated_event` | 2 |
| [`pool_updated_event`](./events/pool_updated_event.md) | `solana.stabble_weighted_swap.pool_updated_event` | 2 |

## Related programs

- [Stabble Stable Swap](../stabble_stable_swap/README.md) — Low-slippage stablecoin swaps on Solana
- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool

## Keywords

`stabble weighted swap` · `solana weighted pools` · `balancer style solana`

> ### Stream Stabble Weighted Swap in production
>
> Every Stabble Weighted Swap instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Stabble Weighted Swap on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/stabble_weighted_swap)

---

<sub>Reference for the Stabble Weighted Swap program (`swapFpHZwjELNnjvThjajtiVmkz3yPQEHjLtka2fwHW`). Live page: [https://nolimitnodes.com/products/program-streams/stabble_weighted_swap](https://nolimitnodes.com/products/program-streams/stabble_weighted_swap). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
