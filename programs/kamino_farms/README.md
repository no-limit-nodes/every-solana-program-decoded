<sub>[home](../../README.md) · [programs](../README.md) · kamino_farms</sub>

# Kamino Farms

> Yield farming and reward distribution on Kamino

Stream every Kamino Farms interaction. Staking, unstaking, reward claims, farm creation, and configuration updates. 26 decoded streams for Kamino's yield farming infrastructure.

Stream every `kamino_farms` instruction and event over gRPC. 26 decoded instructions, 0 decoded events, 26 total topics under the `solana.kamino_farms.*` namespace. [View Kamino Farms on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_farms)

## Program facts

| | |
|---|---|
| Program ID | `FarmsPZpWu9i7Kky8tPN37rs2TpmMrAZrC7S7vJa91Hr` |
| Topic prefix | `solana.kamino_farms.*` |
| Instructions | 26 |
| Events | 0 |
| Total streams | 26 |
| Category | DeFi |
| Live page | [https://nolimitnodes.com/products/program-streams/kamino_farms](https://nolimitnodes.com/products/program-streams/kamino_farms) |

## Use cases

- Farm APY monitoring
- Reward distribution tracking
- Stake/unstake flow analysis
- New farm detection
- Yield comparison analytics

## Instructions (26)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`initialize_global_config`](./instructions/initialize_global_config.md) | `solana.kamino_farms.initialize_global_config` | 4 | 0 |
| [`update_global_config`](./instructions/update_global_config.md) | `solana.kamino_farms.update_global_config` | 2 | 2 |
| [`initialize_farm`](./instructions/initialize_farm.md) | `solana.kamino_farms.initialize_farm` | 9 | 0 |
| [`initialize_farm_delegated`](./instructions/initialize_farm_delegated.md) | `solana.kamino_farms.initialize_farm_delegated` | 7 | 0 |
| [`initialize_reward`](./instructions/initialize_reward.md) | `solana.kamino_farms.initialize_reward` | 11 | 0 |
| [`add_rewards`](./instructions/add_rewards.md) | `solana.kamino_farms.add_rewards` | 8 | 2 |
| [`update_farm_config`](./instructions/update_farm_config.md) | `solana.kamino_farms.update_farm_config` | 3 | 2 |
| [`initialize_user`](./instructions/initialize_user.md) | `solana.kamino_farms.initialize_user` | 8 | 0 |
| [`transfer_ownership`](./instructions/transfer_ownership.md) | `solana.kamino_farms.transfer_ownership` | 9 | 0 |
| [`reward_user_once`](./instructions/reward_user_once.md) | `solana.kamino_farms.reward_user_once` | 3 | 3 |
| [`refresh_farm`](./instructions/refresh_farm.md) | `solana.kamino_farms.refresh_farm` | 2 | 0 |
| [`stake`](./instructions/stake.md) | `solana.kamino_farms.stake` | 8 | 1 |
| [`set_stake_delegated`](./instructions/set_stake_delegated.md) | `solana.kamino_farms.set_stake_delegated` | 3 | 1 |
| [`harvest_reward`](./instructions/harvest_reward.md) | `solana.kamino_farms.harvest_reward` | 11 | 1 |
| [`unstake`](./instructions/unstake.md) | `solana.kamino_farms.unstake` | 4 | 1 |
| [`refresh_user_state`](./instructions/refresh_user_state.md) | `solana.kamino_farms.refresh_user_state` | 3 | 0 |
| [`withdraw_unstaked_deposits`](./instructions/withdraw_unstaked_deposits.md) | `solana.kamino_farms.withdraw_unstaked_deposits` | 7 | 0 |
| [`withdraw_treasury`](./instructions/withdraw_treasury.md) | `solana.kamino_farms.withdraw_treasury` | 7 | 1 |
| [`deposit_to_farm_vault`](./instructions/deposit_to_farm_vault.md) | `solana.kamino_farms.deposit_to_farm_vault` | 5 | 1 |
| [`withdraw_from_farm_vault`](./instructions/withdraw_from_farm_vault.md) | `solana.kamino_farms.withdraw_from_farm_vault` | 6 | 1 |
| [`withdraw_slashed_amount`](./instructions/withdraw_slashed_amount.md) | `solana.kamino_farms.withdraw_slashed_amount` | 6 | 0 |
| [`update_farm_admin`](./instructions/update_farm_admin.md) | `solana.kamino_farms.update_farm_admin` | 2 | 0 |
| [`update_global_config_admin`](./instructions/update_global_config_admin.md) | `solana.kamino_farms.update_global_config_admin` | 2 | 0 |
| [`withdraw_reward`](./instructions/withdraw_reward.md) | `solana.kamino_farms.withdraw_reward` | 8 | 2 |
| [`update_second_delegated_authority`](./instructions/update_second_delegated_authority.md) | `solana.kamino_farms.update_second_delegated_authority` | 4 | 0 |
| [`idl_missing_types`](./instructions/idl_missing_types.md) | `solana.kamino_farms.idl_missing_types` | 2 | 5 |

## Related programs

- [Kamino Lending](../kamino_lending/README.md) — Solana's largest lending and borrowing protocol
- [Kamino Vault](../kamino_vault/README.md) — Automated yield strategies on Kamino

## Keywords

`kamino farms api` · `kamino farming data` · `solana yield farming`

> ### Stream Kamino Farms in production
>
> Every Kamino Farms instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View Kamino Farms on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/kamino_farms)

---

<sub>Reference for the Kamino Farms program (`FarmsPZpWu9i7Kky8tPN37rs2TpmMrAZrC7S7vJa91Hr`). Live page: [https://nolimitnodes.com/products/program-streams/kamino_farms](https://nolimitnodes.com/products/program-streams/kamino_farms). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
