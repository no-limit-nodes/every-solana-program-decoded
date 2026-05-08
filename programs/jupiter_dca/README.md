<sub>[home](../../README.md) · [programs](../README.md) · jupiter_dca</sub>

# Jupiter DCA

> Dollar cost averaging with automatic execution on Jupiter

Stream every Jupiter DCA interaction. Order creation, execution cycles, closures, and fund transfers. 12 decoded streams for Jupiter's automated DCA system.

Stream every `jupiter_dca` instruction and event over gRPC. 12 decoded instructions, 0 decoded events, 12 total topics under the `solana.jupiter_dca.*` namespace. [View Jupiter DCA on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_dca)

## Program facts

| | |
|---|---|
| Program ID | `DCA265Vj8a9CEuX1eb1LWRnDT7uK6q1xMipnNyatn23M` |
| Topic prefix | `solana.jupiter_dca.*` |
| Instructions | 12 |
| Events | 0 |
| Total streams | 12 |
| Category | DeFi |
| Live page | [https://nolimitnodes.com/products/program-streams/jupiter_dca](https://nolimitnodes.com/products/program-streams/jupiter_dca) |

## Use cases

- DCA order monitoring
- Execution analytics
- Accumulation pattern detection
- Smart money DCA tracking

## Instructions (12)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`open_dca`](./instructions/open_dca.md) | `solana.jupiter_dca.open_dca` | 12 | 8 |
| [`open_dca_v2`](./instructions/open_dca_v2.md) | `solana.jupiter_dca.open_dca_v2` | 13 | 7 |
| [`close_dca`](./instructions/close_dca.md) | `solana.jupiter_dca.close_dca` | 13 | 0 |
| [`withdraw`](./instructions/withdraw.md) | `solana.jupiter_dca.withdraw` | 12 | 2 |
| [`deposit`](./instructions/deposit.md) | `solana.jupiter_dca.deposit` | 7 | 1 |
| [`withdraw_fees`](./instructions/withdraw_fees.md) | `solana.jupiter_dca.withdraw_fees` | 8 | 1 |
| [`initiate_flash_fill`](./instructions/initiate_flash_fill.md) | `solana.jupiter_dca.initiate_flash_fill` | 10 | 0 |
| [`fulfill_flash_fill`](./instructions/fulfill_flash_fill.md) | `solana.jupiter_dca.fulfill_flash_fill` | 15 | 1 |
| [`initiate_dlmm_fill`](./instructions/initiate_dlmm_fill.md) | `solana.jupiter_dca.initiate_dlmm_fill` | 10 | 0 |
| [`fulfill_dlmm_fill`](./instructions/fulfill_dlmm_fill.md) | `solana.jupiter_dca.fulfill_dlmm_fill` | 15 | 1 |
| [`transfer`](./instructions/transfer.md) | `solana.jupiter_dca.transfer` | 12 | 0 |
| [`end_and_close`](./instructions/end_and_close.md) | `solana.jupiter_dca.end_and_close` | 15 | 0 |

## Related programs

- [Jupiter Swap](../jupiter_swap/README.md) — Solana's leading DEX aggregator routing swaps across every pool
- [Jupiter Limit Orders](../jupiter_limit_order/README.md) — On-chain limit orders with Jupiter's liquidity

## Keywords

`jupiter dca api` · `jupiter dca data` · `solana dca` · `dollar cost average solana`

> ### Stream Jupiter DCA in production
>
> Every Jupiter DCA instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Jupiter DCA on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/jupiter_dca)

---

<sub>Reference for the Jupiter DCA program (`DCA265Vj8a9CEuX1eb1LWRnDT7uK6q1xMipnNyatn23M`). Live page: [https://nolimitnodes.com/products/program-streams/jupiter_dca](https://nolimitnodes.com/products/program-streams/jupiter_dca). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
