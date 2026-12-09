# qSolPay source

[Download the source bundle](./qsolpay-source.zip). It contains the qSolPay Solana backend, browser client, artwork, automated tests, and technical documentation.

## Run locally

Use Node.js 24.8 or later. Open `creator-card-solana`, run `npm install`, and run `npm test`. Start the local service with `npm start` and open `http://127.0.0.1:8080`.

Local tests use fixtures. A fresh installation starts with live launches, card orders, and provider sign-in disabled until configured. The site [availability notes](./README.md#availability) describe the public deployment. See the [fee routing and public API guide](./fee-routing.md).
