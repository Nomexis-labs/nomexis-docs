# Nomexis Perp DEX MVP Plan

## Objective
Deliver a minimally viable perpetual DEX on the Nomexis network using the forked Perpetual Protocol Curie stack, Chainlink price feeds, and Stargate bridging. The MVP must let users deposit USDT0, open/close BTC-USD and ETH-USD perpetual positions, and support protocol-operated market making for initial liquidity.

## Core Components
- **Core Contracts** (`perp-curie-contract`)
  - ClearingHouse + proxy infrastructure
  - CollateralManager with USDT0 (settlement) and WXPL (secondary collateral)
  - MarketRegistry with BTC/ETH virtual tokens and Uniswap V3 pools
  - InsuranceFund backed by protocol treasury
- **Oracle** (`perp-oracle-contract`)
  - ChainlinkPriceFeedV3 instances for BTC/USD, ETH/USD, USDT0/USD, WXPL/USD
  - PriceFeedDispatcher integration for ClearingHouse
- **Periphery** (`perp-curie-periphery-contract`)
  - Router/quote helpers for off-chain services
  - Multicall/AccountRouter adaptations for Nomexis chain ID
- **SDK / Services**
  - `perp-sdk` configuration for Nomexis RPC + Stargate bridge calls
  - Market-maker bot leveraging Hyperliquid order book references for hedging
- **Indexing / Analytics**
  - Event indexer (Graph or custom) to power front-end positions and funding data
- **Operations**
  - Hardhat deployment scripts driven by `deployments/Nomexis/config.ts`
  - Environment secrets mgmt and monitoring (alerts for oracle latency, bridge balances)

## MVP Scope & Milestones
1. **Configuration & Deployment Scripts**
   - Finalize Nomexis addresses (owner, proxy admin, tokens, Chainlink feeds)
   - Implement Hardhat deploy script using `NomexisDeploymentConfig`
   - Deploy to Nomexis testnet, capture addresses in `Nomexis-perp-dex/config/deployments.testnet.json`
2. **Contract Verification**
   - Run `npm test` (Core/Periphery/Oracle) with `MOCHA_TIMEOUT=300000`
   - Execute forked Foundry tests if available