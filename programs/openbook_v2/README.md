<sub>[home](../../README.md) · [programs](../README.md) · openbook_v2</sub>

# OpenBook V2

> On-chain central limit order book for Solana

Stream every OpenBook V2 interaction. Order placements, cancellations, fills, market creation, and settlement. 29 decoded streams for Solana's decentralized order book.

Stream every `openbook_v2` instruction and event over gRPC. 29 decoded instructions, 0 decoded events, 29 total topics under the `solana.openbook_v2.*` namespace. [View OpenBook V2 on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/openbook_v2)

## Program facts

| | |
|---|---|
| Program ID | `opnb2LAfJYbRMAHHvqjCwQxanZn7ReEHp1k81EohpZb` |
| Topic prefix | `solana.openbook_v2.*` |
| Instructions | 29 |
| Events | 0 |
| Total streams | 29 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/openbook_v2](https://nolimitnodes.com/products/program-streams/openbook_v2) |

## Use cases

- Order book depth analytics
- Trade execution monitoring
- Market making strategies
- Order flow analysis
- New market detection
- Fill rate and spread analytics

## Instructions (29)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`create_market`](./instructions/create_market.md) | `solana.openbook_v2.create_market` | 21 | 8 |
| [`close_market`](./instructions/close_market.md) | `solana.openbook_v2.close_market` | 7 | 0 |
| [`create_open_orders_indexer`](./instructions/create_open_orders_indexer.md) | `solana.openbook_v2.create_open_orders_indexer` | 4 | 0 |
| [`close_open_orders_indexer`](./instructions/close_open_orders_indexer.md) | `solana.openbook_v2.close_open_orders_indexer` | 4 | 0 |
| [`create_open_orders_account`](./instructions/create_open_orders_account.md) | `solana.openbook_v2.create_open_orders_account` | 7 | 1 |
| [`close_open_orders_account`](./instructions/close_open_orders_account.md) | `solana.openbook_v2.close_open_orders_account` | 5 | 0 |
| [`place_order`](./instructions/place_order.md) | `solana.openbook_v2.place_order` | 12 | 1 |
| [`edit_order`](./instructions/edit_order.md) | `solana.openbook_v2.edit_order` | 12 | 3 |
| [`edit_order_pegged`](./instructions/edit_order_pegged.md) | `solana.openbook_v2.edit_order_pegged` | 12 | 3 |
| [`place_orders`](./instructions/place_orders.md) | `solana.openbook_v2.place_orders` | 14 | 4 |
| [`cancel_all_and_place_orders`](./instructions/cancel_all_and_place_orders.md) | `solana.openbook_v2.cancel_all_and_place_orders` | 14 | 4 |
| [`place_order_pegged`](./instructions/place_order_pegged.md) | `solana.openbook_v2.place_order_pegged` | 12 | 1 |
| [`place_take_order`](./instructions/place_take_order.md) | `solana.openbook_v2.place_take_order` | 16 | 6 |
| [`consume_events`](./instructions/consume_events.md) | `solana.openbook_v2.consume_events` | 3 | 1 |
| [`consume_given_events`](./instructions/consume_given_events.md) | `solana.openbook_v2.consume_given_events` | 3 | 1 |
| [`cancel_order`](./instructions/cancel_order.md) | `solana.openbook_v2.cancel_order` | 5 | 1 |
| [`cancel_order_by_client_order_id`](./instructions/cancel_order_by_client_order_id.md) | `solana.openbook_v2.cancel_order_by_client_order_id` | 5 | 1 |
| [`cancel_all_orders`](./instructions/cancel_all_orders.md) | `solana.openbook_v2.cancel_all_orders` | 5 | 2 |
| [`deposit`](./instructions/deposit.md) | `solana.openbook_v2.deposit` | 8 | 2 |
| [`refill`](./instructions/refill.md) | `solana.openbook_v2.refill` | 8 | 2 |
| [`settle_funds`](./instructions/settle_funds.md) | `solana.openbook_v2.settle_funds` | 12 | 0 |
| [`settle_funds_expired`](./instructions/settle_funds_expired.md) | `solana.openbook_v2.settle_funds_expired` | 13 | 0 |
| [`sweep_fees`](./instructions/sweep_fees.md) | `solana.openbook_v2.sweep_fees` | 6 | 0 |
| [`set_delegate`](./instructions/set_delegate.md) | `solana.openbook_v2.set_delegate` | 3 | 0 |
| [`set_market_expired`](./instructions/set_market_expired.md) | `solana.openbook_v2.set_market_expired` | 2 | 0 |
| [`prune_orders`](./instructions/prune_orders.md) | `solana.openbook_v2.prune_orders` | 5 | 1 |
| [`stub_oracle_create`](./instructions/stub_oracle_create.md) | `solana.openbook_v2.stub_oracle_create` | 5 | 1 |
| [`stub_oracle_close`](./instructions/stub_oracle_close.md) | `solana.openbook_v2.stub_oracle_close` | 4 | 0 |
| [`stub_oracle_set`](./instructions/stub_oracle_set.md) | `solana.openbook_v2.stub_oracle_set` | 2 | 1 |

## Related programs

- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool
- [Raydium AMM](../raydium/README.md) — Solana's original and largest automated market maker

## Keywords

`openbook v2 api` · `openbook solana data` · `solana order book` · `solana clob data`

> ### Stream OpenBook V2 in production
>
> Every OpenBook V2 instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View OpenBook V2 on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/openbook_v2)

---

<sub>Reference for the OpenBook V2 program (`opnb2LAfJYbRMAHHvqjCwQxanZn7ReEHp1k81EohpZb`). Live page: [https://nolimitnodes.com/products/program-streams/openbook_v2](https://nolimitnodes.com/products/program-streams/openbook_v2). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
