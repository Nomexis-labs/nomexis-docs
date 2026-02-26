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

## Liquidity & Market-Making References (recommended)
- `forks/hyper-evm-sync`: Demonstrates syncing Hyperliquid execution data to off-chain services.
- `forks/hyperliquid-node`: Hyperliquid chain node tooling; useful for understanding their market infra.
- `forks/hyperliquid-python-sdk` & `forks/hyperliquid-rust-sdk`: SDKs for ingesting Hyperliquid data and trading—adapt for hedging logic.
- `forks/hyperliquid-stats` & `forks/hyperliquid-stats-web`: Dashboards and analytics patterns.
- `forks/hyperliquid-ts-examples`: TypeScript samples for interacting with Hyperliquid APIs.
- `forks/hyperliquid-block-importer`: Example of ingesting blocks/events for analytics.
- `forks/order_book_server`: Illustrates centralized order book servicing; reuse ideas for internal MM infrastructure.

## Alternative Protocol Reference (optional)
- `forks/PerpDex`: Uniswap v4-based perpetual design. Use for design inspiration; not required for the initial Nomexis MVP but kept for future feature exploration.

Keep this manifest updated as new forks are added or if any repo becomes deprecated.
