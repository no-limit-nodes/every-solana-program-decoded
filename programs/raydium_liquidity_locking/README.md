<sub>[home](../../README.md) · [programs](../README.md) · raydium_liquidity_locking</sub>

# Raydium Liquidity Locking

> LP token locking for Raydium pools

Stream every Raydium liquidity locking operation. Lock creation, claims, and fee collection. 4 decoded streams for tracking locked liquidity positions on Raydium.

Stream every `raydium_liquidity_locking` instruction and event over gRPC. 4 decoded instructions, 0 decoded events, 4 total topics under the `solana.raydium_liquidity_locking.*` namespace. [View Raydium Liquidity Locking on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking)

## Program facts

| | |
|---|---|
| Program ID | `LockrWmn6K5twhz3y9w1dQERbmgSaRkfnTeTKbpofwE` |
| Topic prefix | `solana.raydium_liquidity_locking.*` |
| Instructions | 4 |
| Events | 0 |
| Total streams | 4 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking](https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking) |

## Use cases

- Locked liquidity monitoring
- Rug pull detection via lock analysis
- LP lock analytics
- Token safety scoring

## Instructions (4)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`lock_clmm_position`](./instructions/lock_clmm_position.md) | `solana.raydium_liquidity_locking.lock_clmm_position` | 18 | 1 |
| [`collect_clmm_fees_and_rewards`](./instructions/collect_clmm_fees_and_rewards.md) | `solana.raydium_liquidity_locking.collect_clmm_fees_and_rewards` | 20 | 0 |
| [`lock_cp_liquidity`](./instructions/lock_cp_liquidity.md) | `solana.raydium_liquidity_locking.lock_cp_liquidity` | 19 | 2 |
| [`collect_cp_fees`](./instructions/collect_cp_fees.md) | `solana.raydium_liquidity_locking.collect_cp_fees` | 18 | 1 |

## Related programs

- [Raydium AMM](../raydium/README.md) — Solana's original and largest automated market maker
- [Raydium CPMM](../raydium_cpmm/README.md) — Raydium's constant product pools for broad token coverage

## Keywords

`raydium liquidity lock` · `raydium lp lock` · `solana liquidity lock`

> ### Stream Raydium Liquidity Locking in production
>
> Every Raydium Liquidity Locking instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Raydium Liquidity Locking on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking)

---

<sub>Reference for the Raydium Liquidity Locking program (`LockrWmn6K5twhz3y9w1dQERbmgSaRkfnTeTKbpofwE`). Live page: [https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking](https://nolimitnodes.com/products/program-streams/raydium_liquidity_locking). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
