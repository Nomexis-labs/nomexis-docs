# Hyperliquid Order Book Relay

This note explains how to reuse `integrations/hyperliquid/orderbook_relay.py`
to stream Hyperliquid’s perp books directly into the Nomexis Perp DEX stack
without running a dedicated database.

## Installing the SDK

The helper relies on Hyperliquid’s official Python SDK. From the repository
root run:

```bash
pip install -e external/hyperliquid/hyperliquid-python-sdk
```

> The SDK pulls in `requests` and `websocket-client`.  Use a virtualenv if you
> do not want to install the dependencies globally.

## Basic Usage

```bash
python -m integrations.hyperliquid.orderbook_relay BTC ETH
```

This starts a lightweight relay process that:

1. Connects to Hyperliquid’s public WebSocket.
2. Subscribes to the `l2Book` stream for BTC and ETH.
3. Logs the best bid/ask every five seconds.

Press `Ctrl+C` to stop the process.

## Using the Relay in Code

```python
from integrations.hyperliquid.orderbook_relay import HyperliquidOrderBookRelay

relay = HyperliquidOrderBookRelay(["BTC", "ETH"], depth=20)
relay.start()

bids_asks = relay.get_snapshot("BTC")  # OrderBookSnapshot dataclass

# Use bids_asks.bids / bids_asks.asks to update pricing, funding, etc.

relay.stop()
```

### Custom callbacks

Pass an `on_update` callback if you want to react to every update:

```python
def handle_snapshot(snapshot):
    publish_to_bus(snapshot)

relay = HyperliquidOrderBookRelay(["BTC"], on_update=handle_snapshot)
relay.start()
```

## Integrating with Nomexis Perp DEX

- Feed the snapshots into the pricing engine to set mark prices or to cap
  slippage when users open/close positions.
- Broadcast the data over your own WebSocket/REST endpoint so the front end can
  display Hyperliquid depth alongside Nomexis depth.
- Combine with the Chainlink feeds already configured in `Nomexis-perp-dex` to
  cross-check for oracle deviations.

If you later decide to hedge positions on Hyperliquid, reuse the same SDK’s
`hyperliquid.exchange.Exchange` class for order placement – no additional
infrastructure is needed beyond API keys.
