<sub>[home](../../README.md) · [programs](../README.md) · stabble_stable_swap</sub>

# Stabble Stable Swap

> Low-slippage stablecoin swaps on Solana

Stream every Stabble Stable Swap interaction. Swaps, pool operations, and liquidity management optimized for stable pairs. 21 decoded streams for Stabble's stable swap infrastructure.

Stream every `stabble_stable_swap` instruction and event over gRPC. 19 decoded instructions, 2 decoded events, 21 total topics under the `solana.stabble_stable_swap.*` namespace. [View Stabble Stable Swap on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/stabble_stable_swap)

## Program facts

| | |
|---|---|
| Program ID | `swapNyd8XiQwJ6ianp9snpu4brUqFxadzvHebnAXjJZ` |
| Topic prefix | `solana.stabble_stable_swap.*` |
| Instructions | 19 |
| Events | 2 |
| Total streams | 21 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/stabble_stable_swap](https://nolimitnodes.com/products/program-streams/stabble_stable_swap) |

## Use cases

- Stablecoin swap monitoring
- Stable pair pricing analytics
- LP management for stable pools
- Cross-protocol stable routing

## Instructions (19)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`accept_owner`](./instructions/accept_owner.md) | `solana.stabble_stable_swap.accept_owner` | 2 | 0 |
| [`approve_strategy`](./instructions/approve_strategy.md) | `solana.stabble_stable_swap.approve_strategy` | 4 | 0 |
| [`change_amp_factor`](./instructions/change_amp_factor.md) | `solana.stabble_stable_swap.change_amp_factor` | 3 | 2 |
| [`change_max_supply`](./instructions/change_max_supply.md) | `solana.stabble_stable_swap.change_max_supply` | 2 | 1 |
| [`change_swap_fee`](./instructions/change_swap_fee.md) | `solana.stabble_stable_swap.change_swap_fee` | 2 | 1 |
| [`change_swap_fee_privileged`](./instructions/change_swap_fee_privileged.md) | `solana.stabble_stable_swap.change_swap_fee_privileged` | 3 | 1 |
| [`close_strategy`](./instructions/close_strategy.md) | `solana.stabble_stable_swap.close_strategy` | 4 | 0 |
| [`create_strategy`](./instructions/create_strategy.md) | `solana.stabble_stable_swap.create_strategy` | 3 | 6 |
| [`deposit`](./instructions/deposit.md) | `solana.stabble_stable_swap.deposit` | 9 | 2 |
| [`exec_strategy`](./instructions/exec_strategy.md) | `solana.stabble_stable_swap.exec_strategy` | 2 | 2 |
| [`initialize`](./instructions/initialize.md) | `solana.stabble_stable_swap.initialize` | 6 | 3 |
| [`pause`](./instructions/pause.md) | `solana.stabble_stable_swap.pause` | 2 | 0 |
| [`reject_owner`](./instructions/reject_owner.md) | `solana.stabble_stable_swap.reject_owner` | 2 | 0 |
| [`shutdown`](./instructions/shutdown.md) | `solana.stabble_stable_swap.shutdown` | 2 | 0 |
| [`swap`](./instructions/swap.md) | `solana.stabble_stable_swap.swap` | 12 | 2 |
| [`swap_v2`](./instructions/swap_v2.md) | `solana.stabble_stable_swap.swap_v2` | 15 | 2 |
| [`transfer_owner`](./instructions/transfer_owner.md) | `solana.stabble_stable_swap.transfer_owner` | 2 | 1 |
| [`unpause`](./instructions/unpause.md) | `solana.stabble_stable_swap.unpause` | 2 | 0 |
| [`withdraw`](./instructions/withdraw.md) | `solana.stabble_stable_swap.withdraw` | 10 | 2 |

## Events (2)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`pool_balance_updated_event`](./events/pool_balance_updated_event.md) | `solana.stabble_stable_swap.pool_balance_updated_event` | 2 |
| [`pool_updated_event`](./events/pool_updated_event.md) | `solana.stabble_stable_swap.pool_updated_event` | 2 |

## Related programs

- [Stabble Weighted Swap](../stabble_weighted_swap/README.md) — Weighted pool swaps for balanced portfolio trading
- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool

## Keywords

`stabble solana` · `stabble stable swap` · `solana stablecoin swap`

> ### Stream Stabble Stable Swap in production
>
> Every Stabble Stable Swap instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Stabble Stable Swap on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/stabble_stable_swap)

---

<sub>Reference for the Stabble Stable Swap program (`swapNyd8XiQwJ6ianp9snpu4brUqFxadzvHebnAXjJZ`). Live page: [https://nolimitnodes.com/products/program-streams/stabble_stable_swap](https://nolimitnodes.com/products/program-streams/stabble_stable_swap). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
