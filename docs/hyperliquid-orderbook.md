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