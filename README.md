<p align="center"><img src="./qsolpay.png" width="132" height="132" alt="qSolPay manta Q logo"></p>

# qSolPay

qSolPay is a Solana app for assigning Pump.fun creator fees to an X or GitHub account. The recipient signs in to see their assigned coins and the SOL credited to their treasury. qSolCard is designed to let eligible recipients spend those balances through a Blip-issued virtual card.

[Visit qSolPay](https://qsolpay.fun/)

## How it works

1. **Launch.** Choose the recipient by handle or profile URL. qSolPay resolves the account's stable provider ID before preparing the transaction. The launcher reviews and signs with their Solana wallet.
2. **Route fees.** The launch configures the recipient's treasury for 100% of the coin's creator-fee allocation. Pump.fun protocol fees are separate. Coins assigned to the same provider account can reuse its treasury while keeping their receipts separate.
3. **Verify and credit.** qSolPay verifies a finalized Pump fee distribution against the coin mint, locked fee-sharing configuration, and actual treasury balance increase. A receipt can only be credited once.
4. **Spend.** The planned card flow separates creator earnings from personal SOL deposits. Blip determines whether a card can be issued and confirms when a top-up has reached the card balance.

## Availability

The website and account, coin, launch-status, and card-status APIs are deployed. Live X and GitHub sign-in, a wallet-signed mainnet launch, finalized fee collection, and issuer-backed card issuance and funding are still being verified. The current public site reports whether those services are available.

[Pump.fun creator-fee sharing](https://github.com/pump-fun/pump-public-docs/blob/main/docs/instructions/CREATOR_FEE_SHARING.md) · [Blip developer documentation](https://blipcards.app/developers)

## Developer files

- [Launch, treasury, and API guide](./fee-routing.md)
- [Source bundle and local setup](./source.md)
- [Download qSolPay source ZIP](./qsolpay-source.zip)
