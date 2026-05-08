<sub>[home](../../README.md) · [programs](../README.md) · meteora_vault</sub>

# Meteora Vault

> Yield vaults and strategy management on Meteora

Stream every Meteora Vault interaction. Deposits, withdrawals, strategy operations, and reward distribution. 14 decoded streams for Meteora's yield optimization infrastructure.

Stream every `meteora_vault` instruction and event over gRPC. 14 decoded instructions, 0 decoded events, 14 total topics under the `solana.meteora_vault.*` namespace. [View Meteora Vault on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_vault)

## Program facts

| | |
|---|---|
| Program ID | `24Uqj9JCLxUeoC3hGfh5W3s9FM9uCHDS2SG3LYwBpyTi` |
| Topic prefix | `solana.meteora_vault.*` |
| Instructions | 14 |
| Events | 0 |
| Total streams | 14 |
| Category | DEX |
| Live page | [https://nolimitnodes.com/products/program-streams/meteora_vault](https://nolimitnodes.com/products/program-streams/meteora_vault) |

## Use cases

- Vault TVL monitoring
- Strategy performance tracking
- Deposit and withdrawal alerts
- Yield analytics

## Instructions (14)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`initialize`](./instructions/initialize.md) | `solana.meteora_vault.initialize` | 8 | 0 |
| [`enable_vault`](./instructions/enable_vault.md) | `solana.meteora_vault.enable_vault` | 2 | 1 |
| [`set_operator`](./instructions/set_operator.md) | `solana.meteora_vault.set_operator` | 3 | 0 |
| [`initialize_strategy`](./instructions/initialize_strategy.md) | `solana.meteora_vault.initialize_strategy` | 10 | 3 |
| [`remove_strategy`](./instructions/remove_strategy.md) | `solana.meteora_vault.remove_strategy` | 10 | 0 |
| [`remove_strategy2`](./instructions/remove_strategy2.md) | `solana.meteora_vault.remove_strategy2` | 12 | 1 |
| [`collect_dust`](./instructions/collect_dust.md) | `solana.meteora_vault.collect_dust` | 5 | 0 |
| [`add_strategy`](./instructions/add_strategy.md) | `solana.meteora_vault.add_strategy` | 3 | 0 |
| [`deposit_strategy`](./instructions/deposit_strategy.md) | `solana.meteora_vault.deposit_strategy` | 10 | 1 |
| [`withdraw_strategy`](./instructions/withdraw_strategy.md) | `solana.meteora_vault.withdraw_strategy` | 10 | 1 |
| [`withdraw2`](./instructions/withdraw2.md) | `solana.meteora_vault.withdraw2` | 7 | 2 |
| [`deposit`](./instructions/deposit.md) | `solana.meteora_vault.deposit` | 7 | 2 |
| [`withdraw`](./instructions/withdraw.md) | `solana.meteora_vault.withdraw` | 7 | 2 |
| [`withdraw_directly_from_strategy`](./instructions/withdraw_directly_from_strategy.md) | `solana.meteora_vault.withdraw_directly_from_strategy` | 12 | 2 |

## Related programs

- [Meteora DLMM](../meteora_dlmm/README.md) — Dynamic liquidity with dynamic fees that adapt to volatility
- [Meteora AMM](../meteora_amm/README.md) — Meteora's automated market maker with multi-pool architecture

## Keywords

`meteora vault` · `meteora yield` · `meteora vault api`

> ### Stream Meteora Vault in production
>
> Every Meteora Vault instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Meteora Vault on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/meteora_vault)

---

<sub>Reference for the Meteora Vault program (`24Uqj9JCLxUeoC3hGfh5W3s9FM9uCHDS2SG3LYwBpyTi`). Live page: [https://nolimitnodes.com/products/program-streams/meteora_vault](https://nolimitnodes.com/products/program-streams/meteora_vault). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
