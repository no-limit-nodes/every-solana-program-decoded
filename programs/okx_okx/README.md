<sub>[home](../../README.md) · [programs](../README.md) · okx_okx</sub>

# OKX DEX

> OKX's on-chain DEX aggregator on Solana

Stream every OKX DEX interaction on Solana. Swaps, routing, and protocol operations. 16 decoded streams for OKX's Solana DEX deployment.

Stream every `okx_okx` instruction and event over gRPC. 14 decoded instructions, 2 decoded events, 16 total topics under the `solana.okx_okx.*` namespace. [View OKX DEX on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/okx_okx)

## Program facts

| | |
|---|---|
| Program ID | `6m2CDdhRgxpH4WjvdzxAYbGxwdGUz5MziiL5jek2kBma` |
| Topic prefix | `solana.okx_okx.*` |
| Instructions | 14 |
| Events | 2 |
| Total streams | 16 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/okx_okx](https://nolimitnodes.com/products/program-streams/okx_okx) |

## Use cases

- OKX on-chain volume tracking
- Cross-exchange flow analysis
- CEX-to-DEX flow monitoring

## Instructions (14)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`claim`](./instructions/claim.md) | `solana.okx_okx.claim` | 9 | 0 |
| [`claim_cashback_pumpfun`](./instructions/claim_cashback_pumpfun.md) | `solana.okx_okx.claim_cashback_pumpfun` | 7 | 0 |
| [`claim_cashback_pumpswap`](./instructions/claim_cashback_pumpswap.md) | `solana.okx_okx.claim_cashback_pumpswap` | 11 | 0 |
| [`create_token_account`](./instructions/create_token_account.md) | `solana.okx_okx.create_token_account` | 6 | 1 |
| [`create_token_account_with_seed`](./instructions/create_token_account_with_seed.md) | `solana.okx_okx.create_token_account_with_seed` | 6 | 2 |
| [`proxy_swap`](./instructions/proxy_swap.md) | `solana.okx_okx.proxy_swap` | 12 | 2 |
| [`swap`](./instructions/swap.md) | `solana.okx_okx.swap` | 5 | 2 |
| [`swap_tob_v3`](./instructions/swap_tob_v3.md) | `solana.okx_okx.swap_tob_v3` | 14 | 5 |
| [`swap_tob_v3_enhanced`](./instructions/swap_tob_v3_enhanced.md) | `solana.okx_okx.swap_tob_v3_enhanced` | 14 | 6 |
| [`swap_tob_v3_with_receiver`](./instructions/swap_tob_v3_with_receiver.md) | `solana.okx_okx.swap_tob_v3_with_receiver` | 15 | 5 |
| [`swap_v3`](./instructions/swap_v3.md) | `solana.okx_okx.swap_v3` | 14 | 4 |
| [`swap_v3_with_cpi_event`](./instructions/swap_v3_with_cpi_event.md) | `solana.okx_okx.swap_v3_with_cpi_event` | 16 | 4 |
| [`wrap_unwrap_v3`](./instructions/wrap_unwrap_v3.md) | `solana.okx_okx.wrap_unwrap_v3` | 10 | 1 |
| [`wrap_unwrap_v3_with_receiver`](./instructions/wrap_unwrap_v3_with_receiver.md) | `solana.okx_okx.wrap_unwrap_v3_with_receiver` | 11 | 1 |

## Events (2)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`swap_event`](./events/swap_event.md) | `solana.okx_okx.swap_event` | 3 |
| [`swap_with_fees_cpi_event`](./events/swap_with_fees_cpi_event.md) | `solana.okx_okx.swap_with_fees_cpi_event` | 18 |

## Related programs

- [OKX DEX V3](../okx_okx_v3/README.md) — Latest version of OKX's on-chain DEX on Solana
- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool

## Keywords

`okx dex solana` · `okx on-chain data` · `okx solana swap`

> ### Stream OKX DEX in production
>
> Every OKX DEX instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View OKX DEX on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/okx_okx)

---

<sub>Reference for the OKX DEX program (`6m2CDdhRgxpH4WjvdzxAYbGxwdGUz5MziiL5jek2kBma`). Live page: [https://nolimitnodes.com/products/program-streams/okx_okx](https://nolimitnodes.com/products/program-streams/okx_okx). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
