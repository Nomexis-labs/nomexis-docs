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
   - Submit contracts to block explorer (if Nomexis supports)
3. **Oracle Wiring**
   - Deploy ChainlinkPriceFeedV3 proxies and register feeds with MarketRegistry
   - Implement fallback signed price adapter (optional but recommended)
4. **Market Creation**
   - Deploy virtual tokens (`vBTC`, `vETH`, `vUSD`) & Quote token (if not reused)
   - Create Uniswap V3 pools, seed with protocol liquidity
   - Register markets and set funding parameters
5. **Bridge & Collateral Flow**
   - Integrate Stargate router for USDT0 deposits from Base/Arbitrum/Ethereum/Optimism/Unichain
   - Implement deposit/withdraw UI flow in SDK or CLI (initial prototype acceptable)
6. **Market Making**
   - Launch delta-neutral MM bot referencing Hyperliquid APIs for price discovery
   - Configure risk limits (position caps, funding checks)
7. **Observability & Ops**
   - Set up log aggregation, health checks, and oracle delay alerts
   - Document incident response and emergency shutdown procedure

## Open Questions
- Final owner/proxy admin keys and multisig structure on Nomexis
- Stargate Nomexis router address and pool IDs for each source chain
- Availability of The Graph on Nomexis; contingency if absent
- Funding-rate configuration for low-liquidity environment

## Immediate To-Do
1. Populate `Nomexis-perp-dex/config/deployment.env` with real addresses (owners, router, tokens).
2. Author Hardhat deployment script skeleton (`scripts/deploy/Nomexis-core.ts`).
3. Mirror config usage inside periphery & oracle repos.
4. Define market-maker MVP (inputs, hedging venue, risk thresholds).


// Updated: 2026-01-08

// Final cleanup