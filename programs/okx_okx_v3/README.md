<sub>[home](../../README.md) · [programs](../README.md) · okx_okx_v3</sub>

# OKX DEX V3

> Latest version of OKX's on-chain DEX on Solana

Stream every OKX DEX V3 interaction. Swaps, routing events, protocol management, and fee handling. 25 decoded streams for the latest iteration of OKX's Solana DEX.

Stream every `okx_okx_v3` instruction and event over gRPC. 19 decoded instructions, 6 decoded events, 25 total topics under the `solana.okx_okx_v3.*` namespace. [View OKX DEX V3 on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/okx_okx_v3)

## Program facts

| | |
|---|---|
| Program ID | `proVF4pMXVaYqmy4NjniPh4pqKNfMmsihgd4wdkCX3u` |
| Topic prefix | `solana.okx_okx_v3.*` |
| Instructions | 19 |
| Events | 6 |
| Total streams | 25 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/okx_okx_v3](https://nolimitnodes.com/products/program-streams/okx_okx_v3) |

## Use cases

- V3 migration monitoring
- Updated routing analytics
- Fee structure analysis
- Volume comparison with V1

## Instructions (19)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`claim`](./instructions/claim.md) | `solana.okx_okx_v3.claim` | 9 | 0 |
| [`claim_cashback_pumpfun`](./instructions/claim_cashback_pumpfun.md) | `solana.okx_okx_v3.claim_cashback_pumpfun` | 7 | 0 |
| [`claim_cashback_pumpswap`](./instructions/claim_cashback_pumpswap.md) | `solana.okx_okx_v3.claim_cashback_pumpswap` | 11 | 0 |
| [`create_token_account`](./instructions/create_token_account.md) | `solana.okx_okx_v3.create_token_account` | 6 | 1 |
| [`create_token_account_with_seed`](./instructions/create_token_account_with_seed.md) | `solana.okx_okx_v3.create_token_account_with_seed` | 6 | 2 |
| [`init_token_ledger`](./instructions/init_token_ledger.md) | `solana.okx_okx_v3.init_token_ledger` | 3 | 1 |
| [`proxy_swap`](./instructions/proxy_swap.md) | `solana.okx_okx_v3.proxy_swap` | 14 | 1 |
| [`set_token_ledger`](./instructions/set_token_ledger.md) | `solana.okx_okx_v3.set_token_ledger` | 2 | 0 |
| [`swap`](./instructions/swap.md) | `solana.okx_okx_v3.swap` | 7 | 1 |
| [`swap_tob`](./instructions/swap_tob.md) | `solana.okx_okx_v3.swap_tob` | 16 | 4 |
| [`swap_tob_enhanced`](./instructions/swap_tob_enhanced.md) | `solana.okx_okx_v3.swap_tob_enhanced` | 16 | 5 |
| [`swap_tob_v2`](./instructions/swap_tob_v2.md) | `solana.okx_okx_v3.swap_tob_v2` | 17 | 5 |
| [`swap_tob_with_receiver`](./instructions/swap_tob_with_receiver.md) | `solana.okx_okx_v3.swap_tob_with_receiver` | 17 | 4 |
| [`swap_tob_with_receiver_token_ledger`](./instructions/swap_tob_with_receiver_token_ledger.md) | `solana.okx_okx_v3.swap_tob_with_receiver_token_ledger` | 18 | 4 |
| [`swap_tob_with_token_ledger`](./instructions/swap_tob_with_token_ledger.md) | `solana.okx_okx_v3.swap_tob_with_token_ledger` | 17 | 4 |
| [`swap_toc`](./instructions/swap_toc.md) | `solana.okx_okx_v3.swap_toc` | 16 | 3 |
| [`swap_toc_v2`](./instructions/swap_toc_v2.md) | `solana.okx_okx_v3.swap_toc_v2` | 17 | 4 |
| [`wrap_unwrap`](./instructions/wrap_unwrap.md) | `solana.okx_okx_v3.wrap_unwrap` | 12 | 1 |
| [`wrap_unwrap_with_receiver`](./instructions/wrap_unwrap_with_receiver.md) | `solana.okx_okx_v3.wrap_unwrap_with_receiver` | 13 | 1 |

## Events (6)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`swap_cpi_event2`](./events/swap_cpi_event2.md) | `solana.okx_okx_v3.swap_cpi_event2_event` | 8 |
| [`swap_event`](./events/swap_event.md) | `solana.okx_okx_v3.swap_event` | 3 |
| [`swap_tob_v2_cpi_event2`](./events/swap_tob_v2_cpi_event2.md) | `solana.okx_okx_v3.swap_tob_v2_cpi_event2_event` | 22 |
| [`swap_toc_v2_cpi_event2`](./events/swap_toc_v2_cpi_event2.md) | `solana.okx_okx_v3.swap_toc_v2_cpi_event2_event` | 19 |
| [`swap_with_fees_cpi_event2`](./events/swap_with_fees_cpi_event2.md) | `solana.okx_okx_v3.swap_with_fees_cpi_event2_event` | 18 |
| [`swap_with_fees_cpi_event_enhanced2`](./events/swap_with_fees_cpi_event_enhanced2.md) | `solana.okx_okx_v3.swap_with_fees_cpi_event_enhanced2_event` | 21 |

## Related programs

- [OKX DEX](../okx_okx/README.md) — OKX's on-chain DEX aggregator on Solana
- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool

## Keywords

`okx dex v3 solana` · `okx dex api` · `okx v3 swap data`

> ### Stream OKX DEX V3 in production
>
> Every OKX DEX V3 instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View OKX DEX V3 on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/okx_okx_v3)

---

<sub>Reference for the OKX DEX V3 program (`proVF4pMXVaYqmy4NjniPh4pqKNfMmsihgd4wdkCX3u`). Live page: [https://nolimitnodes.com/products/program-streams/okx_okx_v3](https://nolimitnodes.com/products/program-streams/okx_okx_v3). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
