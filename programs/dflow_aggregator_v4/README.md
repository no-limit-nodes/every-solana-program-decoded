<sub>[home](../../README.md) · [programs](../README.md) · dflow_aggregator_v4</sub>

# DFlow Aggregator V4

> Order flow aggregation for better execution

Stream every DFlow Aggregator V4 interaction. Swaps, order routing, and execution events. 19 decoded streams for DFlow's order flow infrastructure on Solana.

Stream every `dflow_aggregator_v4` instruction and event over gRPC. 17 decoded instructions, 2 decoded events, 19 total topics under the `solana.dflow_aggregator_v4.*` namespace. [View DFlow Aggregator V4 on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/dflow_aggregator_v4)

## Program facts

| | |
|---|---|
| Program ID | `DF1ow4tspfHX9JwWJsAb9epbkA8hmpSEAtxXy1V27QBH` |
| Topic prefix | `solana.dflow_aggregator_v4.*` |
| Instructions | 17 |
| Events | 2 |
| Total streams | 19 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/dflow_aggregator_v4](https://nolimitnodes.com/products/program-streams/dflow_aggregator_v4) |

## Use cases

- Order flow analytics
- Execution quality monitoring
- Routing analysis
- MEV research

## Instructions (17)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`close_empty_token_account`](./instructions/close_empty_token_account.md) | `solana.dflow_aggregator_v4.close_empty_token_account` | 4 | 0 |
| [`close_order`](./instructions/close_order.md) | `solana.dflow_aggregator_v4.close_order` | 7 | 0 |
| [`create_referral_token_account_idempotent`](./instructions/create_referral_token_account_idempotent.md) | `solana.dflow_aggregator_v4.create_referral_token_account_idempotent` | 8 | 0 |
| [`fill_order`](./instructions/fill_order.md) | `solana.dflow_aggregator_v4.fill_order` | 15 | 2 |
| [`init_market_ledger_idempotent`](./instructions/init_market_ledger_idempotent.md) | `solana.dflow_aggregator_v4.init_market_ledger_idempotent` | 14 | 1 |
| [`open_order`](./instructions/open_order.md) | `solana.dflow_aggregator_v4.open_order` | 13 | 8 |
| [`swap`](./instructions/swap.md) | `solana.dflow_aggregator_v4.swap` | 6 | 1 |
| [`swap2`](./instructions/swap2.md) | `solana.dflow_aggregator_v4.swap2` | 6 | 1 |
| [`swap2_with_destination`](./instructions/swap2_with_destination.md) | `solana.dflow_aggregator_v4.swap2_with_destination` | 9 | 1 |
| [`swap2_with_destination_native`](./instructions/swap2_with_destination_native.md) | `solana.dflow_aggregator_v4.swap2_with_destination_native` | 7 | 1 |
| [`swap_with_destination`](./instructions/swap_with_destination.md) | `solana.dflow_aggregator_v4.swap_with_destination` | 9 | 1 |
| [`swap_with_destination_native`](./instructions/swap_with_destination_native.md) | `solana.dflow_aggregator_v4.swap_with_destination_native` | 7 | 1 |
| [`transfer_fee`](./instructions/transfer_fee.md) | `solana.dflow_aggregator_v4.transfer_fee` | 6 | 1 |
| [`transfer_sol`](./instructions/transfer_sol.md) | `solana.dflow_aggregator_v4.transfer_sol` | 3 | 1 |
| [`transfer_to_sponsor`](./instructions/transfer_to_sponsor.md) | `solana.dflow_aggregator_v4.transfer_to_sponsor` | 8 | 1 |
| [`unwrap_sol`](./instructions/unwrap_sol.md) | `solana.dflow_aggregator_v4.unwrap_sol` | 3 | 0 |
| [`wrap_sol`](./instructions/wrap_sol.md) | `solana.dflow_aggregator_v4.wrap_sol` | 6 | 1 |

## Events (2)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`fee_event`](./events/fee_event.md) | `solana.dflow_aggregator_v4.fee_event` | 3 |
| [`swap_event`](./events/swap_event.md) | `solana.dflow_aggregator_v4.swap_event` | 5 |

## Related programs

- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool
- [Raydium AMM](../raydium/README.md) — Solana's original and largest automated market maker

## Keywords

`dflow solana` · `dflow aggregator api` · `solana order flow`

> ### Stream DFlow Aggregator V4 in production
>
> Every DFlow Aggregator V4 instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View DFlow Aggregator V4 on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/dflow_aggregator_v4)

---

<sub>Reference for the DFlow Aggregator V4 program (`DF1ow4tspfHX9JwWJsAb9epbkA8hmpSEAtxXy1V27QBH`). Live page: [https://nolimitnodes.com/products/program-streams/dflow_aggregator_v4](https://nolimitnodes.com/products/program-streams/dflow_aggregator_v4). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
