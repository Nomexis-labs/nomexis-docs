# Production Readiness Checklist

This checklist captures the outstanding work required to progress from the MVP deployment plan to a production-ready Nomexis perpetual exchange.

## Contract & Governance
- [ ] Finalize governance structure (multisig owners, emergency council).
- [ ] Populate `.env` with real owner, admin, and token addresses; regenerate `deployment-plan.json` to confirm readiness.
- [ ] Implement Hardhat scripts for:
  - Deploying upgradeable proxies for all core modules.
  - Registering collaterals and markets per `NomexisDeploymentConfig`.
  - Seeding Uniswap V3 pools with protocol liquidity.
- [ ] Write migration script to store deployed addresses in `Nomexis-perp-dex/config/deployments.<env>.json`.
- [ ] Schedule external security + economic audits once contracts stabilize.

## Oracle & Data
- [ ] Confirm Chainlink feed availability and heartbeat on Nomexis main/test networks.
- [ ] Implement fallback signed price adapter for contingency.
- [ ] Deploy/enable Chainlink Automation (if used for funding updates).
- [ ] Build indexing service (Graph or custom) covering trades, funding rates, and insurance fund balances.

## Bridge & Treasury
- [ ] Obtain Stargate Nomexis router and pool IDs; integrate into config.