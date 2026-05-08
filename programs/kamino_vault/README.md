<sub>[home](../../README.md) · [programs](../README.md) · kamino_vault</sub>

# Kamino Vault

> Automated yield strategies on Kamino

Stream every Kamino Vault interaction. Deposits, withdrawals, rebalances, and strategy operations. 12 decoded streams for Kamino's automated yield vaults.

Stream every `kamino_vault` instruction and event over gRPC. 12 decoded instructions, 0 decoded events, 12 total topics under the `solana.kamino_vault.*` namespace. [View Kamino Vault on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_vault)

## Program facts

| | |
|---|---|
| Program ID | `kvauTFR8qm1dhniz6pYuBZkuene3Hfrs1VQhVRgCNrr` |
| Topic prefix | `solana.kamino_vault.*` |
| Instructions | 12 |
| Events | 0 |
| Total streams | 12 |
| Category | DeFi |
| Live page | [https://nolimitnodes.com/products/program-streams/kamino_vault](https://nolimitnodes.com/products/program-streams/kamino_vault) |

## Use cases

- Vault TVL monitoring
- Strategy rebalance detection
- Deposit/withdrawal flow tracking
- Yield performance analytics

## Instructions (12)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`init_vault`](./instructions/init_vault.md) | `solana.kamino_vault.init_vault` | 11 | 0 |
| [`update_reserve_allocation`](./instructions/update_reserve_allocation.md) | `solana.kamino_vault.update_reserve_allocation` | 9 | 2 |
| [`deposit`](./instructions/deposit.md) | `solana.kamino_vault.deposit` | 11 | 1 |
| [`withdraw`](./instructions/withdraw.md) | `solana.kamino_vault.withdraw` | 20 | 1 |
| [`invest`](./instructions/invest.md) | `solana.kamino_vault.invest` | 16 | 0 |
| [`update_vault_config`](./instructions/update_vault_config.md) | `solana.kamino_vault.update_vault_config` | 3 | 2 |
| [`withdraw_pending_fees`](./instructions/withdraw_pending_fees.md) | `solana.kamino_vault.withdraw_pending_fees` | 16 | 0 |
| [`update_admin`](./instructions/update_admin.md) | `solana.kamino_vault.update_admin` | 2 | 0 |
| [`give_up_pending_fees`](./instructions/give_up_pending_fees.md) | `solana.kamino_vault.give_up_pending_fees` | 3 | 1 |
| [`initialize_shares_metadata`](./instructions/initialize_shares_metadata.md) | `solana.kamino_vault.initialize_shares_metadata` | 8 | 3 |
| [`update_shares_metadata`](./instructions/update_shares_metadata.md) | `solana.kamino_vault.update_shares_metadata` | 5 | 3 |
| [`withdraw_from_available`](./instructions/withdraw_from_available.md) | `solana.kamino_vault.withdraw_from_available` | 11 | 1 |

## Related programs

- [Kamino Lending](../kamino_lending/README.md) — Solana's largest lending and borrowing protocol
- [Kamino Farms](../kamino_farms/README.md) — Yield farming and reward distribution on Kamino

## Keywords

`kamino vault api` · `kamino vault data` · `solana yield vault`

> ### Stream Kamino Vault in production
>
> Every Kamino Vault instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Kamino Vault on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_vault)

---

<sub>Reference for the Kamino Vault program (`kvauTFR8qm1dhniz6pYuBZkuene3Hfrs1VQhVRgCNrr`). Live page: [https://nolimitnodes.com/products/program-streams/kamino_vault](https://nolimitnodes.com/products/program-streams/kamino_vault). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
