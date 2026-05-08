<sub>[home](../../README.md) · [programs](../README.md) · jupiter_swap</sub>

# Jupiter Swap

> Solana's leading DEX aggregator routing swaps across every pool

Stream every Jupiter swap and routing event. Swap executions, route optimizations, fee handling, and platform operations. 23 decoded streams for the aggregator that handles the majority of Solana's swap volume.

Stream every `jupiter_swap` instruction and event over gRPC. 17 decoded instructions, 6 decoded events, 23 total topics under the `solana.jupiter_swap.*` namespace. [View Jupiter Swap on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_swap)

## Program facts

| | |
|---|---|
| Program ID | `JUP6LkbZbjS1jKKwapdHNy74zcZ3tLUZoi5QNyVTaV4` |
| Topic prefix | `solana.jupiter_swap.*` |
| Instructions | 17 |
| Events | 6 |
| Total streams | 23 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/jupiter_swap](https://nolimitnodes.com/products/program-streams/jupiter_swap) |

## Use cases

- Aggregated swap volume analytics
- Route efficiency analysis
- Fee tracking across DEXes
- Trade execution quality monitoring
- Real-time price impact analysis
- Whale trade detection across all pools

## Instructions (17)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`claim`](./instructions/claim.md) | `solana.jupiter_swap.claim` | 3 | 1 |
| [`claim_token`](./instructions/claim_token.md) | `solana.jupiter_swap.claim_token` | 9 | 1 |
| [`close_token`](./instructions/close_token.md) | `solana.jupiter_swap.close_token` | 6 | 2 |
| [`create_token_ledger`](./instructions/create_token_ledger.md) | `solana.jupiter_swap.create_token_ledger` | 3 | 0 |
| [`create_token_account`](./instructions/create_token_account.md) | `solana.jupiter_swap.create_token_account` | 5 | 1 |
| [`close_wsol_token_account`](./instructions/close_wsol_token_account.md) | `solana.jupiter_swap.close_wsol_token_account` | 4 | 0 |
| [`exact_out_route`](./instructions/exact_out_route.md) | `solana.jupiter_swap.exact_out_route` | 11 | 5 |
| [`route`](./instructions/route.md) | `solana.jupiter_swap.route` | 9 | 5 |
| [`route_with_token_ledger`](./instructions/route_with_token_ledger.md) | `solana.jupiter_swap.route_with_token_ledger` | 10 | 4 |
| [`set_token_ledger`](./instructions/set_token_ledger.md) | `solana.jupiter_swap.set_token_ledger` | 2 | 0 |
| [`shared_accounts_exact_out_route`](./instructions/shared_accounts_exact_out_route.md) | `solana.jupiter_swap.shared_accounts_exact_out_route` | 13 | 6 |
| [`shared_accounts_route`](./instructions/shared_accounts_route.md) | `solana.jupiter_swap.shared_accounts_route` | 13 | 6 |
| [`shared_accounts_route_with_token_ledger`](./instructions/shared_accounts_route_with_token_ledger.md) | `solana.jupiter_swap.shared_accounts_route_with_token_ledger` | 14 | 5 |
| [`exact_out_route_v2`](./instructions/exact_out_route_v2.md) | `solana.jupiter_swap.exact_out_route_v2` | 10 | 6 |
| [`route_v2`](./instructions/route_v2.md) | `solana.jupiter_swap.route_v2` | 10 | 6 |
| [`shared_accounts_exact_out_route_v2`](./instructions/shared_accounts_exact_out_route_v2.md) | `solana.jupiter_swap.shared_accounts_exact_out_route_v2` | 12 | 7 |
| [`shared_accounts_route_v2`](./instructions/shared_accounts_route_v2.md) | `solana.jupiter_swap.shared_accounts_route_v2` | 12 | 7 |

## Events (6)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`fee_event`](./events/fee_event.md) | `solana.jupiter_swap.fee_event` | 3 |
| [`swap_event`](./events/swap_event.md) | `solana.jupiter_swap.swap_event` | 5 |
| [`swaps_event`](./events/swaps_event.md) | `solana.jupiter_swap.swaps_event` | 1 |
| [`candidate_swap_results`](./events/candidate_swap_results.md) | `solana.jupiter_swap.candidate_swap_results_event` | 1 |
| [`candidate_swap_quote_error`](./events/candidate_swap_quote_error.md) | `solana.jupiter_swap.candidate_swap_quote_error_event` | 3 |
| [`best_swap_out_amount_violation`](./events/best_swap_out_amount_violation.md) | `solana.jupiter_swap.best_swap_out_amount_violation_event` | 2 |

## Related programs

- [Jupiter DCA](../jupiter_dca/README.md) — Dollar cost averaging with automatic execution on Jupiter
- [Jupiter Limit Orders](../jupiter_limit_order/README.md) — On-chain limit orders with Jupiter's liquidity
- [Jupiter Perpetuals](../jupiter_perpetuals/README.md) — Leveraged perpetual trading powered by Jupiter's liquidity

## Keywords

`jupiter swap api` · `jupiter aggregator data` · `jupiter dex solana` · `jupiter swap data stream`

> ### Stream Jupiter Swap in production
>
> Every Jupiter Swap instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Jupiter Swap on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_swap)

---

<sub>Reference for the Jupiter Swap program (`JUP6LkbZbjS1jKKwapdHNy74zcZ3tLUZoi5QNyVTaV4`). Live page: [https://nolimitnodes.com/products/program-streams/jupiter_swap](https://nolimitnodes.com/products/program-streams/jupiter_swap). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
