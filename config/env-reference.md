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
- `Nomexis_CHAINLINK_ETH_FEED`
- `Nomexis_CHAINLINK_USDT_FEED`
- `Nomexis_CHAINLINK_USDC_FEED`
- `Nomexis_CHAINLINK_XAUT_FEED`

Override these if Chainlink rotates aggregators.

## Bridging
- `Nomexis_STARGATE_ROUTER` – Stargate router contract on Nomexis (obtain from Nomexis/Stargate docs).
- `Nomexis_STARGATE_USDT_POOL_ID` – Pool ID for USDT0 (currently `0` while Stargate finalizes Nomexis pools; update once official ID is published).

## Usage Tips
1. Populate mainnet values first, then duplicate to a `.env.testnet` if you want to run deployments against testnet.
2. Regenerate the deployment plan after edits:
   ```bash
   npx hardhat run scripts/deploy/Nomexis-core.ts
   ```
   Verify all checks report `valid: true` before running actual deployments.
3. Keep secrets (private keys) outside of version control. Use environment managers or encrypted vaults in CI.

## Oracle Deployment Notes (`perp-oracle-contract`)
- Copy `.env.Nomexis.example` to `.env` in the oracle repo and fill the same RPC/chain ID/deployer key values.
- Ensure Chainlink aggregator addresses (BTC/ETH/USDT0/WXPL) match the latest Nomexis listings. Override per-market timeout (`*_TIMEOUT`) or TWAP interval (`*_TWAP_INTERVAL`) if Chainlink publishes different guidance.
- Run the deployment script once env values are ready:
  ```bash
  npx hardhat run scripts/deploy/Nomexis-chainlink.ts --network Nomexis
  ```
  This deploys `ChainlinkPriceFeedV3` wrappers and `PriceFeedDispatcher` contracts. Update `Nomexis_DISPATCHER_BTC` / `Nomexis_DISPATCHER_ETH` (in both oracle and core repos) with the printed addresses.
- After dispatchers are set, rerun `npx hardhat run scripts/deploy/Nomexis-core.ts` in the core repo so the deployment plan acknowledges the new price feeds.
