# Nomexis ENV Reference

Copy `forks/perp-curie-contract/.env.Nomexis.example` to `forks/perp-curie-contract/.env` and populate the variables below.

## Network Endpoints
- `Nomexis_RPC_URL` – Nomexis mainnet RPC endpoint (e.g., `https://rpc.nomexis.xyz`).
- `Nomexis_CHAIN_ID` – Nomexis mainnet chain ID (`9745`).
- `Nomexis_TESTNET_RPC_URL` – Nomexis testnet RPC endpoint (`https://testnet-rpc.nomexis.xyz`).
- `Nomexis_TESTNET_CHAIN_ID` – Nomexis testnet chain ID (`9746`).

## Accounts & Ownership
- `Nomexis_DEPLOYER_KEY` – Private key of the deployer account (no `0x` prefix). Use a dedicated hot wallet with limited funds.
- `Nomexis_CLEARING_HOUSE_OWNER` – Governance address controlling ClearingHouse/Config (recommended multisig).
- `Nomexis_INSURANCE_FUND_OWNER` – Governance address for InsuranceFund withdrawals and management.

## Tokens & Collateral
- `Nomexis_SETTLEMENT_TOKEN` – USDT0 token on Nomexis (`0xB8CE59FC3717ada4C02eaDF9682A9e934F625ebb`).
- `Nomexis_WXPL_WRAPPER` – WXPL wrapper contract (`0x6100E367285b01F48D07953803A2d8dCA5D19873`).
- `Nomexis_BTC_BASE_TOKEN` – Address of the deployed `vBTC` base token.
- `Nomexis_ETH_BASE_TOKEN` – Address of the deployed `vETH` base token.
- `Nomexis_QUOTE_TOKEN` – Address of the deployed `vUSD` quote token (after deployment).
- `Nomexis_DISPATCHER_BTC` – Address of the Chainlink `PriceFeedDispatcher` contract serving BTC/USD prices.
- `Nomexis_DISPATCHER_ETH` – Dispatcher address for ETH/USD.

## Chainlink Feeds
Defaults are pre-filled for:
- `Nomexis_CHAINLINK_USDT0_FEED`
- `Nomexis_CHAINLINK_XPL_FEED`
- `Nomexis_CHAINLINK_BTC_FEED`