<sub>[home](../../README.md) · [programs](../README.md) · pump_fees</sub>

# PumpFees

> Fee distribution and revenue tracking for the PumpFun ecosystem

Stream every fee-related event in the PumpFun ecosystem. Creator fee collection, protocol fee distribution, revenue sharing configurations, and fee parameter updates. Essential for tracking the economics of PumpFun token launches.

Stream every `pump_fees` instruction and event over gRPC. 17 decoded instructions, 14 decoded events, 31 total topics under the `solana.pump_fees.*` namespace. [View PumpFees on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/pump_fees)

## Program facts

| | |
|---|---|
| Program ID | `pfeeUxB6jkeY1Hxd7CsFCAjcbHA9rWtchMGdZ6VojVZ` |
| Topic prefix | `solana.pump_fees.*` |
| Instructions | 17 |
| Events | 14 |
| Total streams | 31 |
| Category | Launchpad |
| Live page | [https://nolimitnodes.com/products/program-streams/pump_fees](https://nolimitnodes.com/products/program-streams/pump_fees) |

## Use cases

- Revenue analytics for PumpFun token creators
- Fee optimization tools for launch strategies
- Protocol economics research
- Creator earnings dashboards
- Fee distribution monitoring

## Instructions (17)

Each instruction has its own decoded reference page with accounts, arguments, code samples in 5 languages, and a CTA to stream it live.

| Instruction | Topic | Accounts | Args |
|-------------|-------|---------:|-----:|
| [`claim_social_fee_pda`](./instructions/claim_social_fee_pda.md) | `solana.pump_fees.claim_social_fee_pda` | 6 | 2 |
| [`create_fee_sharing_config`](./instructions/create_fee_sharing_config.md) | `solana.pump_fees.create_fee_sharing_config` | 13 | 0 |
| [`create_social_fee_pda`](./instructions/create_social_fee_pda.md) | `solana.pump_fees.create_social_fee_pda` | 6 | 2 |
| [`get_fees`](./instructions/get_fees.md) | `solana.pump_fees.get_fees` | 2 | 3 |
| [`initialize_fee_config`](./instructions/initialize_fee_config.md) | `solana.pump_fees.initialize_fee_config` | 6 | 0 |
| [`initialize_fee_program_global`](./instructions/initialize_fee_program_global.md) | `solana.pump_fees.initialize_fee_program_global` | 6 | 3 |
| [`reset_fee_sharing_config`](./instructions/reset_fee_sharing_config.md) | `solana.pump_fees.reset_fee_sharing_config` | 19 | 0 |
| [`revoke_fee_sharing_authority`](./instructions/revoke_fee_sharing_authority.md) | `solana.pump_fees.revoke_fee_sharing_authority` | 0 | 0 |
| [`set_authority`](./instructions/set_authority.md) | `solana.pump_fees.set_authority` | 4 | 1 |
| [`set_claim_rate_limit`](./instructions/set_claim_rate_limit.md) | `solana.pump_fees.set_claim_rate_limit` | 4 | 1 |
| [`set_disable_flags`](./instructions/set_disable_flags.md) | `solana.pump_fees.set_disable_flags` | 4 | 1 |
| [`set_social_claim_authority`](./instructions/set_social_claim_authority.md) | `solana.pump_fees.set_social_claim_authority` | 4 | 1 |
| [`transfer_fee_sharing_authority`](./instructions/transfer_fee_sharing_authority.md) | `solana.pump_fees.transfer_fee_sharing_authority` | 0 | 0 |
| [`update_admin`](./instructions/update_admin.md) | `solana.pump_fees.update_admin` | 6 | 0 |
| [`update_fee_config`](./instructions/update_fee_config.md) | `solana.pump_fees.update_fee_config` | 5 | 2 |
| [`update_fee_shares`](./instructions/update_fee_shares.md) | `solana.pump_fees.update_fee_shares` | 18 | 1 |
| [`upsert_fee_tiers`](./instructions/upsert_fee_tiers.md) | `solana.pump_fees.upsert_fee_tiers` | 5 | 2 |

## Events (14)

Each event has its own decoded reference page with payload fields, code samples in 5 languages, and a CTA to stream it live.

| Event | Topic | Fields |
|-------|-------|-------:|
| [`create_fee_sharing_config_event`](./events/create_fee_sharing_config_event.md) | `solana.pump_fees.create_fee_sharing_config_event` | 8 |
| [`initialize_fee_config_event`](./events/initialize_fee_config_event.md) | `solana.pump_fees.initialize_fee_config_event` | 3 |
| [`initialize_fee_program_global_event`](./events/initialize_fee_program_global_event.md) | `solana.pump_fees.initialize_fee_program_global_event` | 5 |
| [`reset_fee_sharing_config_event`](./events/reset_fee_sharing_config_event.md) | `solana.pump_fees.reset_fee_sharing_config_event` | 9 |
| [`set_authority_event`](./events/set_authority_event.md) | `solana.pump_fees.set_authority_event` | 3 |
| [`set_claim_rate_limit_event`](./events/set_claim_rate_limit_event.md) | `solana.pump_fees.set_claim_rate_limit_event` | 2 |
| [`set_disable_flags_event`](./events/set_disable_flags_event.md) | `solana.pump_fees.set_disable_flags_event` | 2 |
| [`set_social_claim_authority_event`](./events/set_social_claim_authority_event.md) | `solana.pump_fees.set_social_claim_authority_event` | 2 |
| [`social_fee_pda_claimed`](./events/social_fee_pda_claimed.md) | `solana.pump_fees.social_fee_pda_claimed_event` | 11 |
| [`social_fee_pda_created`](./events/social_fee_pda_created.md) | `solana.pump_fees.social_fee_pda_created_event` | 5 |
| [`update_admin_event`](./events/update_admin_event.md) | `solana.pump_fees.update_admin_event` | 3 |
| [`update_fee_config_event`](./events/update_fee_config_event.md) | `solana.pump_fees.update_fee_config_event` | 5 |
| [`update_fee_shares_event`](./events/update_fee_shares_event.md) | `solana.pump_fees.update_fee_shares_event` | 6 |
| [`upsert_fee_tiers_event`](./events/upsert_fee_tiers_event.md) | `solana.pump_fees.upsert_fee_tiers_event` | 5 |

## Related programs

- [PumpFun](../pump_fun/README.md) — The memecoin launchpad powering Solana's token economy
- [PumpSwap](../pump_swaps/README.md) — The AMM where graduated PumpFun tokens trade

## Keywords

`pumpfun fees` · `pumpfun creator fees` · `pumpfun revenue` · `solana launchpad fees`

> ### Stream PumpFees in production
>
> Every PumpFees instruction and event, decoded and delivered over gRPC in under 50ms. No anchor IDL, no borsh, no log parsing.
>
> **[→ Start a free trial of NoLimitNodes](https://app.nolimitnodes.com/register)** · [View PumpFees on NoLimitNodes →](https://nolimitnodes.com/products/program-streams/pump_fees)

---

<sub>Reference for the PumpFees program (`pfeeUxB6jkeY1Hxd7CsFCAjcbHA9rWtchMGdZ6VojVZ`). Live page: [https://nolimitnodes.com/products/program-streams/pump_fees](https://nolimitnodes.com/products/program-streams/pump_fees). Powered by [NoLimitNodes](https://nolimitnodes.com).</sub>
