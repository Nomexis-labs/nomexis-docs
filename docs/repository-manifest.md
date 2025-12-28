# Nomexis Perp DEX Repository Manifest

This manifest lists every cloned upstream repository and categorizes it for the Nomexis perpetual DEX project. Use it as the single source of truth when updating dependencies or coordinating work across teams.

## Core Protocol (required)
- `forks/perp-curie-contract`: Core smart contracts (ClearingHouse, Vault, MarketRegistry, etc.). All Nomexis-specific contract work happens here.
- `forks/perp-curie-periphery-contract`: Router helpers, account routers, and ancillary contracts required by services/bots.
- `forks/perp-oracle-contract`: Chainlink price feed adapters and dispatcher logic. Needed to wire Nomexis data feeds.
- `forks/perp-sdk`: TypeScript SDK for client integrations (front-end, bots, services).
- `forks/perp-curie-subgraph`: Graph schema/event handlers. Use as a reference even if building a custom indexer for Nomexis.

## Oracle & Infrastructure (required)
- `forks/chainlink-evm`: Reference implementation for integrating Chainlink feeds on EVM chains.
- `forks/chainlink-ccip`: CCIP examples for cross-chain controls (parameter updates, emergency signaling).