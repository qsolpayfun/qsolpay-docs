# Launch and fee routing

A token launcher selects an X or GitHub recipient. qSolPay resolves the handle to a stable account ID before preparing the launch. X and GitHub identities have separate namespaces. Renaming a social account does not transfer an existing allocation to someone who takes the old handle.

## Launch and verify

The launcher reviews and signs a Solana transaction. It creates the token through Pump.fun and configures a locked recipient share of 100% of the token's creator-fee allocation. Pump.fun protocol fees are separate. qSolPay indexes the coin after verifying the finalized transaction, fee-sharing configuration, and recipient treasury.

Multiple coins assigned to the same provider account can use the same treasury. Each coin keeps its own assignment and fee receipts.

## Collect and credit

Creator fees accumulate under Pump.fun's fee-sharing configuration. Collection distributes those fees to the assigned treasury. qSolPay checks the finalized Pump distribution event, mint, locked recipient, and treasury balance increase before crediting creator fees. Replaying a verified receipt does not create another credit.

## Card spending

The planned qSolCard flow accounts for creator earnings and personal SOL deposits separately. Blip confirms issuance and top-up settlement. See the [README](./README.md#availability) for current availability.

## Public API

| Path | Response |
| --- | --- |
| `/api/account` | Available sign-in providers and, for an authenticated session, the account overview |
| `/api/coins` | Indexed qSolPay launches |
| `/api/launch/status` | Launch availability and session status |
| `/api/card/status` | Card availability and masked card status when linked |

These endpoints use GET. SOL ledger amounts are reported in integer lamports. One SOL equals 1,000,000,000 lamports.

[Pump.fun fee-sharing instructions](https://github.com/pump-fun/pump-public-docs/blob/main/docs/instructions/CREATOR_FEE_SHARING.md) · [Blip developer documentation](https://blipcards.app/developers)
