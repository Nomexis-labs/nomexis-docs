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
- [ ] Establish treasury wallets on source chains with sufficient bridge liquidity.
- [ ] Automate bridge monitoring (balances, stuck transfers) with alerting.

## Market Operations
- [ ] Develop market-making bot (Rust/TS/Python) referencing Hyperliquid APIs for price discovery and hedging.
- [ ] Define risk policies (position caps, auto-deleveraging thresholds, circuit breakers).
- [ ] Configure insurance fund funding schedule and emergency recapitalization procedures.

## Frontend & SDK
- [ ] Update `perp-sdk` to include Nomexis network metadata and Stargate deposit flows.
- [ ] Prototype CLI or web UI for deposits, positions, and withdrawals.
- [ ] Integrate wallet connectors supporting Nomexis (custom RPC or wallets).

## Monitoring & Ops
- [ ] Set up observability stack (log aggregation, Grafana dashboards, alerting on oracle delays and funding anomalies).
- [ ] Document incident response runbooks (oracle failure, bridge halt, market halt).
- [ ] Plan staged rollout: devnet → testnet → guarded mainnet launch with caps.

## Compliance & User Support
- [ ] Prepare KYC/AML stance and jurisdictional restrictions if required.
- [ ] Create user support knowledge base referencing Nomexis-specific flows.

Maintaining this checklist alongside the deployment plan ensures the team tracks both code and operational work necessary for safe MVP launch.
