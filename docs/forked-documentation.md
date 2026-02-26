# Forked Documentation Archive

This archive consolidates the key README or documentation entry point from each upstream repository we cloned. Each section begins with metadata about the source repository followed by its primary README content (if available).

> ⚠️  These documents remain the property of their respective authors. Keep licensing notes intact when redistributing.

\n---\n\n## PerpDex
**Source**: forks/PerpDex/README.md

# PerpDex: Decentralized Perpetual Exchange on Uniswap v4

PerpDex is a decentralized perpetual trading protocol built on Uniswap v4, enabling leveraged trading using LP liquidity. The protocol uses EigenLayer AVSs for off-chain services like liquidation tracking, MEV resistance, and price discovery.

## Architecture

The protocol consists of three main components:

1. **PerpetualHook**: A Uniswap v4 hook that manages the interaction with Uniswap pools, tracking liquidity and open interest.
2. **PerpPositionManager**: Manages leveraged trading positions, including opening, closing, and liquidation.
3. **PerpOracle**: Provides price feeds for trading pairs, with built-in staleness checks and update frequency limits.

![Architecture Diagram](assets/architecture.png)

The diagram above illustrates the interaction between key components:

- **Trader**: Initiates position requests
- **PerpPositionManager**: Validates and manages trading positions
- **PerpetualHook**: Handles pool interactions and liquidity management
- **UniswapV4**: Core DEX infrastructure
- **PerpOracle**: Price feed management
- **EigenLayerAVS**: Provides price updates and MEV protection

## System Flow

### Trading Flow

1. **Opening a Position**

   - Trader submits position request to `PerpPositionManager`
   - Position Manager:
     - Validates position parameters
     - Checks available liquidity via `PerpetualHook`
     - Verifies leverage limits (2x-10x based on utilization)
     - Opens position using Uniswap V4 pool liquidity

2. **Position Monitoring**

   - `PerpOracle` receives price updates from EigenLayer AVS
   - Position Manager tracks:
     - Position value
     - Maintenance margin requirements
     - Liquidation thresholds

3. **Liquidity Management**

   - `PerpetualHook` monitors pool state:
     - Tracks liquidity additions/removals
     - Updates open interest on trades
     - Calculates real-time utilization
     - Adjusts leverage limits dynamically

4. **Liquidation Process**
   - Continuous position monitoring
   - Automatic liquidation triggers:
     - Position value falls below maintenance margin
     - Adverse price movement beyond threshold
   - MEV-resistant execution through EigenLayer AVS

### Risk Management

1. **Dynamic Leverage Limits**

   ```
   Utilization  |  Max Leverage
   0%          |  10x
   50%         |  6x
   100%        |  2x
   ```

2. **Pool Utilization**

   ```
   Utilization = (Total Open Interest / Total Pool Liquidity) * 100%
   ```

3. **Position Safety**
   - Maintenance margin: 5% of position size
   - Real-time price monitoring
   - Automated liquidation system

## Usage

### Opening a Position

To open a leveraged position:

1. Approve the Position Manager to spend your tokens
2. Call `openPosition` with:
   - Token address
   - Position direction (long/short)
   - Margin amount
   - Leverage (up to 10x)

Example:

```solidity
// Open a 5x long position with 1 ETH margin
positionManager.openPosition(
    tokenAddress,
    true, // long
    1 ether,
    5
);
```

### Closing a Position

To close a position:

```solidity
positionManager.closePosition(positionId);
```

### Liquidation

Positions are automatically monitored for liquidation. A position becomes liquidatable when:

- Current margin < Maintenance margin (5% of position size)
- Price moves against the position beyond the liquidation threshold

## Security

The protocol implements several security measures:

1. Price feed staleness checks
2. Minimum update intervals for oracle prices
3. Dynamic leverage limits based on pool utilization
4. Maintenance margin requirements
5. MEV protection through EigenLayer AVS

## Contracts

- `PerpetualHook`: The main hook contract that manages liquidity and open interest for perpetual trading
- `PerpPositionManager`: Manages user positions and handles position opening/closing
- `SimplePriceOracle`: A basic price oracle implementation

## Deployment

1. Install dependencies:

```bash
forge install
```

2. Set up environment variables:

```bash
cp .env.example .env
```

Edit `.env` and fill in:

- `PRIVATE_KEY`: Your deployer wallet's private key
- `POOL_MANAGER_ADDRESS`: Address of the Uniswap V4 Pool Manager contract
- `TOKEN0_ADDRESS`: Address of the first token in the pool
- `TOKEN1_ADDRESS`: Address of the second token in the pool

Note: `TOKEN0_ADDRESS` must be less than `TOKEN1_ADDRESS` when compared as integers.

3. Deploy the contracts:

```bash
forge script script/Deploy.s.sol:Deploy --rpc-url <your_rpc_url> --broadcast
```

This will:

1. Deploy the PerpetualHook to a deterministic address based on its hook permissions
2. Deploy the SimplePriceOracle
3. Deploy the PerpPositionManager
4. Initialize a Uniswap V4 pool with the specified tokens

## Development

To run tests:

```bash
forge test
```

To run a specific test:

```bash
forge test --match-test testFunctionName
```
\n---\n\n## chainlink-ccip
**Source**: forks/chainlink-ccip/README.md

<div style="text-align:center" align="center">
    <a href="https://chain.link" target="_blank">
        <img src="https://raw.githubusercontent.com/smartcontractkit/chainlink/develop/docs/logo-chainlink-blue.svg" width="225" alt="Chainlink logo">
    </a>

[![License](https://img.shields.io/static/v1?label=license&message=BUSL%201.1&color=green)](https://github.com/smartcontractkit/chainlink-ccip/blob/master/LICENSE)
[![Code Documentation](https://img.shields.io/static/v1?label=code-docs&message=latest&color=blue)](docs/ccip_protocol.md)
[![API Documentation](https://img.shields.io/static/v1?label=api-docs&message=latest&color=blue)](https://docs.chain.link/ccip)
</div>

# Chainlink CCIP

**[Cross-chain](https://chain.link/cross-chain) by Chainlink.** The era of secure blockchain interoperability has arrived.

This repository contains the core CCIP offchain protocol.
See the [documentation](docs/ccip_protocol.md) for more details.
\n---\n\n## hyper-evm-sync
**Source**: forks/hyper-evm-sync/README.md

# HyperEVM sync

Proof of concept to execute all transactions from genesis for the entire HyperEVM. This should be enough to implement an archive node.

To replay, one can first sync all the historical blocks from s3, for example using

`aws s3 sync --request-payer <REQUESTER> s3://hl-mainnet-evm-blocks ~/hl-mainnet-evm-blocks`

One can also download specific blocks via the following command:

`cargo run --release download-blocks -d ~/hl-mainnet-evm-blocks -s <STARTBLOCK> -e <ENDBLOCK>`

To run from genesis, one can use the following `sync-from-state` command:

`cargo run --release sync-from-state -b ~/hl-mainnet-evm-blocks -e <ENDBLOCK>`

To run from a specific `EvmState` or `AbciState` (use `--is-abci` flag), use the following:

`cargo run --release sync-from-state -b ~/hl-mainnet-evm-blocks -e <ENDBLOCK> -f <STATEFLN>`

To take snapshots as the command goes, add the `-s <SNAPSHOTDIR>` and `-c <CHUNKSIZE>` arguments. The former specifies which directory the snapshots go into and the latter specifies how often a snapshot is taken. The default chunk size is 1000.\n---\n\n## hyperliquid-block-importer
**Source**: forks/hyperliquid-block-importer/README.md

# block-importer

Backfills [Raw HyperEVM block data](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/hyperevm/raw-hyperevm-block-data) into [hl-node](https://github.com/hyperliquid-dex/node) binary, so that Hyperliquid node can serve historical blocks.

```sh
$ cargo run --release -- --start-block 1 --end-block 30000 --ingest-dir ~/evm-blocks
# Optionally specify hyperliquid data directory
$ cargo run --release -- --start-block 1 --end-block 30000 --ingest-dir ~/evm-blocks --db-dir $HOME/hl
```
\n---\n\n## hyperliquid-node
**Source**: forks/hyperliquid-node/README.md

# Running a node

## Machine Specs

| Role          | vCPUs | RAM    | Storage    |
| ------------- | ----- | ------ | ---------- |
| Validator     | 32    | 128 GB | 1 TB SSD   |
| Non-Validator | 16    | 64 GB  | 500 GB SSD |

Currently only Ubuntu 24.04 is supported.

Ports 4001 and 4002 are used for gossip and must be open to the public. Otherwise, the node IP address will be deprioritized by peers in the p2p network.

For lowest latency, run the node in Tokyo, Japan.

---

## Setup

### Configure Chain

For testing, configure your chain as follows:

- **Testnet**:
  ```bash
  echo '{"chain": "Testnet"}' > ~/visor.json
  ```
- **Mainnet**:
  ```bash
  echo '{"chain": "Mainnet"}' > ~/visor.json
  ```

### Download the Visor Binary

The visor binary spawns and manages the child node process.

- **Testnet**:
  ```bash
  curl https://binaries.hyperliquid-testnet.xyz/Testnet/hl-visor > ~/hl-visor && chmod a+x ~/hl-visor
  ```
- **Mainnet**:
  ```bash
  curl https://binaries.hyperliquid.xyz/Mainnet/hl-visor > ~/hl-visor && chmod a+x ~/hl-visor
  ```

---

## Verify Signed Binaries

Binaries are signed for extra security. The public key is found at `pub_key.asc` in this repo.

1. **Import the Key:**

   ```bash
   gpg --import pub_key.asc
   ```

2. **Verify the Binary:**
   Signatures are located at `{binary}.asc`.
   - **Testnet**:
     ```bash
     curl https://binaries.hyperliquid-testnet.xyz/Testnet/hl-visor.asc > hl-visor.asc
     gpg --verify hl-visor.asc hl-visor
     ```
   - **Mainnet**:
     ```bash
     curl https://binaries.hyperliquid.xyz/Mainnet/hl-visor.asc > hl-visor.asc
     gpg --verify hl-visor.asc hl-visor
     ```

`hl-visor` will also verify `hl-node` automatically and will not upgrade on verification failure. **Important:** The public key must be imported as shown above. Optionally, sign the key using `gpg --sign-key` to avoid warnings when verifying its signatures.

---

## Running Non-Validator

To start a non-validator node:

```bash
~/hl-visor run-non-validator
```

It may take a while as the node navigates the network to find an appropriate peer to stream from. Logs such as `applied block X` indicate that the node is streaming live data.

> **Note:** The same command is used regardless of whether your chain is set to Testnet or Mainnet (as configured in `~/visor.json`).

---

## Reading L1 Data

The node writes data to `~/hl/data`. With default settings, the network will generate around 100 GB of logs per day, so it is recommended to archive or delete old files.

For more information about examples and all the data types that can be written, refer to [docs](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/nodes/reading-l1-data).

- **Transaction Blocks:**
  Blocks parsed as transactions are streamed to:

  ```
  ~/hl/data/replica_cmds/{start_time}/{date}/{height}
  ```

- **State Snapshots:**
  State snapshots are saved every 10,000 blocks to:

  ```
  ~/hl/data/periodic_abci_states/{date}/{height}.rmp
  ```

  To translate the state to JSON for examination:
  - **Testnet**:
    ```bash
    ./hl-node --chain Testnet translate-abci-state ~/hl/data/periodic_abci_states/{date}/{height}.rmp /tmp/out.json
    ```
  - **Mainnet**:
    ```bash
    ./hl-node --chain Mainnet translate-abci-state ~/hl/data/periodic_abci_states/{date}/{height}.rmp /tmp/out.json
    ```

  To compute L4 book snapshots (full onchain order information) from a state snapshot file:

  ```bash
  ./hl-node --chain <chain> compute-l4-snapshots <abci-state-path> <out-path>
  ```

---

## Flags

When running validators or non-validators, you can use the following flags. The data schemas for the output data are documented [here](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/nodes/l1-data-schemas).

- `--write-trades`: Streams trades to `~/hl/data/node_trades/hourly/{date}/{hour}`.
- `--write-fills`: Streams fills in the API fills format to `~/hl/data/node_fills/hourly/{date}/{hour}`. Also streams TWAP statuses to `~/hl/data/node_twap_statuses/{date}/{hour}`. This overrides `--write-trades` if both are set.
- `--write-order-statuses`: Writes every L1 order status to `~/hl/data/node_order_statuses/hourly/{date}/{hour}`. Note that orders can be a substantial amount of data.
- `--write-raw-book-diffs`: Writes every L1 order diff to `~/hl/data/node_raw_book_diffs/hourly/{date}/{hour}`. Note that raw book diffs can be a substantial amount of data.
- `--write-misc-events`: Writes miscellaneous event data to `~/hl/data/misc_events/hourly/{date}/{hour}`. See [docs](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/nodes/reading-l1-data#miscellaneous-events) for more details.
- `--batch-by-block`: Writes the above files with one block per line instead of one event per line. The batched data schema is `{local_time, block_time, block_number, events}`, where `events` is a list.
- `--stream-with-block-info`: Writes evemts as they are processed instead of once per block, but uses the same data schema as `--batch-by-block` to include block metadata.
- `--replica-cmds-style`: Configures what is written to `~/hl/data/replica_cmds/{start_time}/{date}/{height}`.
  Options:
  - `actions` (default) – only actions
  - `actions-and-responses` – both actions and responses
  - `recent-actions` – only preserves the two latest height files
- `--disable-output-file-buffering`: Flush each line immediately when writing output files. This reduces latency but leads to more disk IO operations.
- `--serve-eth-rpc`: Enables the EVM RPC (see next section).
- `--serve-info`: Enables local HTTP server to handle info requests (see next section).

For example, to run a non-validator with all flags enabled:

```bash
~/hl-visor run-non-validator --write-trades --write-order-statuses --serve-eth-rpc
```

> **Note:** These flags work independently of the chain setting. Just ensure that your `~/visor.json` is configured for Testnet or Mainnet as needed.

---

## EVM and Info servers

Enable the EVM JSON-RPC by adding the `--serve-eth-rpc` flag:

```bash
~/hl-visor run-non-validator --serve-eth-rpc
```

Once running, you can send RPC requests. For example, to retrieve the latest block:

```bash
curl -X POST --header 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["latest",false],"id":1}' http://localhost:3001/evm
```

Similarly, `--serve-info` enables a local server at `http://localhost:3001/info` to handle info requests with the API request/response format.
See [docs](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint) for more details.
Running a local info server can help with rate limits and reduces trust assumptions on external operators.
Currently the local server only supports a subset of requests that are entirely a function of local state. In particular, historical time series queries and websockets are not currently supported. The `--write-*` flags on the node can be used for historical and streaming purposes.

The currently supported info requests on the local server are

```
    meta
    spotMeta
    clearinghouseState
    spotClearinghouseState
    openOrders
    exchangeStatus
    frontendOpenOrders
    liquidatable
    activeAssetData
    maxMarketOrderNtls
    vaultSummaries
    userVaultEquities
    leadingVaults
    extraAgents
    subAccounts
    userFees
    userRateLimit
    spotDeployState
    perpDeployAuctionStatus
    delegations
    delegatorSummary
    maxBuilderFee
    userToMultiSigSigners
    userRole
    perpsAtOpenInterestCap
    validatorL1Votes
    marginTable
    perpDexs
    webData2 (does not compute assetCtxs, which do not depend on the user)
```

The info server also supports requests that writes down large local snapshot data to a file. This can be a better way to get snapshot data if an info server is running, because it uses the latest state instead of an older snapshot file.

The info request format is:

```
    {"type": "fileSnapshot", "request": <SnapshotRequest>, "outPath": <string>, "includeHeightInOutput": <bool>}
```

`<SnapshotRequest>` format is:

```
    {"type": "referrerStates"}
    {"type": "l4Snapshots", "includeUsers": <bool>, "includeTriggerOrders": <bool>}
```

Some info requests such as `l2Book` are not currently supported, as they are only indexed by a small number of assets and can be easily polled or subscribed to within the standard rate limits.

To ensure that the server information is up to date, `exchangeStatus` can be pinged periodically to compare L1 and local timestamps. The server information can be ignored when the L1 timestamp returned is sufficiently stale.

> **This applies for both Testnet and Mainnet.**

---

## Delegation

The native token on Testnet is **HYPE** with token address:

```
0x7317beb7cceed72ef0b346074cc8e7ab
```

**Delegation Process (applies to both chains):**

1. **Staking Deposit:**
   Transfer tokens from your spot balance into the staking balance:
   - **Testnet:**
     ```bash
     ./hl-node --chain Testnet --key <delegator-wallet-key> staking-deposit <wei>
     ```
   - **Mainnet:**
     ```bash
     ./hl-node --chain Mainnet --key <delegator-wallet-key> staking-deposit <wei>
     ```

2. **Delegate Tokens:**
   Delegate tokens to a validator:
   - **Testnet:**
     ```bash
     ./hl-node --chain Testnet --key <delegator-wallet-key> delegate <validator-address> <amount-in-wei>
     ```
   - **Mainnet:**
     ```bash
     ./hl-node --chain Mainnet --key <delegator-wallet-key> delegate <validator-address> <amount-in-wei>
     ```

   Optionally, add `--undelegate` to undelegate from the validator.

3. **View Delegations:**
   - **Testnet:**
     ```bash
     curl -X POST --header "Content-Type: application/json" --data '{ "type": "delegations", "user": <delegator-address>}' https://api.hyperliquid-testnet.xyz/info
     ```
   - **Mainnet:**
     Use the corresponding API endpoint for mainnet (if available).

4. **Staking Withdrawal:**
   Initiate a staking withdrawal (subject to a 5-minute unbonding period):
   - **Testnet:**
     ```bash
     ./hl-node --chain Testnet --key <delegator-wallet-key> staking-withdrawal <wei>
     ```
   - **Mainnet:**
     ```bash
     ./hl-node --chain Mainnet --key <delegator-wallet-key> staking-withdrawal <wei>
     ```

   The withdrawal will reflect in the exchange balance automatically once the unbonding period ends.

---

## Running a Validating Node

_Note: The non-validating node setup above is a prerequisite for running a validating node._

### Generate Config

Generate two wallets:

- **Validator wallet:** Holds funds and receives delegation rewards (cold wallet).
- **Signer wallet:** Used solely for signing consensus messages (hot wallet).

They can be the same wallet for simplicity.

Create a config file for the signer wallet:

```bash
echo '{"key": "<signer-key>"}' > ~/hl/hyperliquid_data/node_config.json
```

Keep both `<signer-key>` and `<validator-key>` secure.

### Ensure Validator User Exists

Both the signer and validator addresses must have a non-zero perps USDC balance to be able to send signed actions. Print the addresses:

- **Testnet:**
  ```bash
  ~/hl-node --chain Testnet --key <signer-key> print-address
  ~/hl-node --chain Testnet --key <validator-key> print-address
  ```
- **Mainnet:**
  ```bash
  ~/hl-node --chain Mainnet --key <signer-key> print-address
  ~/hl-node --chain Mainnet --key <validator-key> print-address
  ```

### Join Network

The validator set on Testnet is entirely permissionless.

- **Register and Self-Delegate:**

  On **Testnet** (self-delegate 10_000, i.e. 1000000000000 wei):

  ```bash
  ~/hl-node --chain Testnet --key <validator-key> send-signed-action '{"type": "CValidatorAction", "register": {"profile": {"node_ip": {"Ip": "1.2.3.4"}, "signer": "<signer-address>", "name": "...", "description": "..." }, "initial_wei": 1000000000000}}'
  ```

  On **Mainnet**:

  ```bash
  ~/hl-node --chain Mainnet --key <validator-key> send-signed-action '{"type": "CValidatorAction", "register": {"profile": {"node_ip": {"Ip": "1.2.3.4"}, "signer": "<signer-address>", "name": "...", "description": "..." }, "initial_wei": 1000000000000}}'
  ```

Make sure ports 4000-4010 are open to other validators. (Currently, only ports 4001-4006 are used, but additional ports in this range may be used in the future.) Either open the ports publicly or configure your firewall to allow validators (which can be found in `c_staking` in the state snapshots). Note that the validator set and IPs are dynamic.

### Run the Validator

- **Testnet:**
  ```bash
  curl https://binaries.hyperliquid-testnet.xyz/Testnet/hl-visor > hl-visor && ./hl-visor run-validator
  ```
- **Mainnet:**
  ```bash
  curl https://binaries.hyperliquid.xyz/Mainnet/hl-visor > hl-visor && ./hl-visor run-validator
  ```

> **Debugging Tip:** To see stderr immediately and disable restarts, run:
>
> - **Testnet:**
>   ```bash
>   ./hl-node --chain Testnet run-validator
>   ```
> - **Mainnet:**
>   ```bash
>   ./hl-node --chain Mainnet run-validator
>   ```

For faster bootstrapping, use a known reliable peer. `reserved_peer_ips` can be set by the peer to always allow incoming connections from specific IPs.

- **Testnet:**
  ```bash
  echo '{ "root_node_ips": [{"Ip": "1.2.3.4"}], "try_new_peers": false, "chain": "Testnet", "reserved_peer_ips": [] }' > ~/override_gossip_config.json
  ```
- **Mainnet:**
  ```bash
  echo '{ "root_node_ips": [{"Ip": "1.2.3.4"}], "try_new_peers": false, "chain": "Mainnet", "reserved_peer_ips": ["5.6.7.8"] }' > ~/override_gossip_config.json
  ```

### Begin Validating

When first registered or after changing your IP, the validator is automatically jailed (i.e. it does not participate in consensus initially). Once you see the expected outputs streaming to:

```
~/hl/data/node_logs/consensus/hourly/{date}/{hour}
```

send the following action to begin participating in consensus:

- **Testnet:**
  ```bash
  ~/hl-node --chain Testnet --key <signer-key> send-signed-action '{"type": "CSignerAction", "unjailSelf": null}'
  ```
- **Mainnet:**
  ```bash
  ~/hl-node --chain Mainnet --key <signer-key> send-signed-action '{"type": "CSignerAction", "unjailSelf": null}'
  ```

To exit consensus (i.e. “self jail”) and wait for the validator to leave the active set before shutting down:

- **Testnet:**
  ```bash
  ~/hl-node --chain Testnet --key <signer-key> send-signed-action '{"type": "CSignerAction", "jailSelf": null}'
  ```
- **Mainnet:**
  ```bash
  ~/hl-node --chain Mainnet --key <signer-key> send-signed-action '{"type": "CSignerAction", "jailSelf": null}'
  ```

### Jailing

Performance and uptime are critical for the mainnet L1. To achieve this, a key feature of HyperBFT consensus is "jailing." When a validator is jailed, it can still participate in the consensus network by forwarding messages to peers, but does not vote on or propose blocks. To avoid jailing, it is recommended to achieve 200ms two-way latency to at least one‑third of validators by stake.

Once jailed, a validator can only be unjailed through the `unjailSelf` action (which will succeed only after the L1 time exceeds the "jailed until" time). Self‑jailing does not extend the jailing duration.

If a validator repeatedly gets jailed, check stdout for signs of crashing or other unusual logs. Also, logs in `~/hl/data/node_logs/status/` may help diagnose latency or connectivity issues.

### Alerting

It is recommended that validators set up an alerting system to maintain optimal uptime.

- **Testnet Example (Slack Alerts):**
  ```bash
  echo '{"testnet_slack_channel": "C000...", "slack_key": "Bearer xoxb-..."}' > ~/hl/api_secrets.json
  ```
  Test the Slack alert configuration:
  ```bash
  ~/hl-node --chain Testnet send-slack-alert "hello hyperliquid"
  ```

For **Mainnet**, use a similar configuration (with keys/channels specific to Mainnet if needed).

### Sentry nodes

Validators should dedicate most of their machine's resources to run consensus instead of serving many non-validators or running expensive local servers.
A validator may connect up to two non-validator peers by specifying their IPs as `"sentry_ips": ["1.2.3.4", "5.6.7.8"]` in ~/hl/hyperliquid_data/node_config.json.
Sentry nodes should be run by the validator themselves, and can be used as public root peers, API servers, EVM RPCs, etc.

---

## Logs

The directory `node_logs/consensus` contains most messages sent and received by the consensus algorithm, which is often useful for debugging.

For example, to check whether Vote messages were sent to validator `0x5ac9...` around `2024-12-10T09:25`, you can run:

```bash
grep destination...0x5ac9 ~/hl/data/node_logs/consensus/hourly/20241210/9 | grep T09:25 | grep Vote
```

Validators with issues may experience timeouts on rounds when they do not propose a block. Searching for `suspect` in the consensus logs can help pinpoint the cause, which is often correlated with jailing.

Crash logs from the child process are written to:

```
~/hl/data/visor_child_stderr/{date}/{node_binary_index}
```

---

## Validator Endpoints

To view current validator information:

- **Testnet:**
  ```bash
  curl -X POST --header "Content-Type: application/json" --data '{ "type": "validatorSummaries"}' https://api.hyperliquid-testnet.xyz/info
  ```
- **Mainnet:**
  Use the corresponding Mainnet endpoint if available.

To change your validator profile (for example, updating your IP address):

- **Testnet:**
  ```bash
  ~/hl-node --chain Testnet --key <validator-key> send-signed-action '{"type": "CValidatorAction", "changeProfile": {"node_ip": {"Ip": "1.2.3.4"}, "name": "..."}}'
  ```
- **Mainnet:**
  ```bash
  ~/hl-node --chain Mainnet --key <validator-key> send-signed-action '{"type": "CValidatorAction", "changeProfile": {"node_ip": {"Ip": "1.2.3.4"}, "name": "..."}}'
  ```

Other validator profile options include:

- `disable_delegations`: Disables delegations when set to true.
- `commission_bps`: Sets the percentage of staking rewards the validator takes before the remainder is distributed proportionally to stake delegated (defaults to 10000, meaning all rewards go to the validator, and is not allowed to increase).
- `signer`: Allows the validator to set a hot address for signing consensus messages.

---

## Mainnet Non-Validator Seed Peers

To run a non-validator on Mainnet, there must be at least one IP address in `~/override_gossip_config.json`.

A list of recently available peers can be queried via the API:

```bash
curl -X POST --header "Content-Type: application/json" --data '{ "type": "gossipRootIps" }' https://api.hyperliquid.xyz/info
```

The validator community also runs several independent root peers for non-validators to connect to on Mainnet.

| Operator                      | Root IP         | Location       |
| ----------------------------- | --------------- | -------------- |
| ASXN                          | 64.31.48.111    | Japan          |
| ASXN                          | 64.31.51.137    | Japan          |
| B-Harvest                     | 180.189.55.18   | South Korea    |
| B-Harvest                     | 180.189.55.19   | South Korea    |
| Nansen x HypurrCollective     | 34.84.25.59     | Japan          |
| Nansen x HypurrCollective     | 34.146.230.150  | Japan          |
| Hypurrscan                    | 13.230.78.76    | Japan          |
| Hypurrscan                    | 54.248.41.39    | Japan          |
| Infinite Field                | 52.68.71.160    | Japan          |
| Infinite Field                | 13.114.116.44   | Japan          |
| LiquidSpirit x Rekt Gang      | 79.127.159.173  | Japan          |
| LiquidSpirit x Rekt Gang      | 79.127.159.174  | Japan          |
| Imperator.co                  | 23.81.40.69     | Japan          |
| Imperator.co                  | 157.90.207.92   | Germany        |
| Enigma                        | 184.107.185.201 | Canada         |
| Enigma                        | 109.123.230.189 | Japan          |
| TMNT                          | 31.223.196.172  | Japan          |
| TMNT                          | 31.223.196.238  | Japan          |
| HyperStake                    | 91.134.71.237   | France         |
| HyperStake                    | 57.129.140.247  | United Kingdom |
| ValiDAO                       | 67.213.123.85   | Japan          |
| ValiDAO                       | 72.46.87.141    | Singapore      |
| Hyperbeat x P2P.org x Hypio   | 199.254.199.12  | Japan          |
| Hyperbeat x P2P.org x Hypio   | 199.254.199.54  | Japan          |
| Luganodes                     | 45.250.255.111  | Japan          |
| Luganodes                     | 109.94.99.131   | Japan          |
| HypurrCorea: SKYGG x DeSpread | 23.81.41.3      | Japan          |
| HypurrCorea: SKYGG x DeSpread | 15.235.231.247  | Singapore      |
| Purrposeful x HyBridge x PiP  | 199.254.199.48  | Japan          |
| Purrposeful x HyBridge x PiP  | 199.254.199.52  | Japan          |
| Kinetiq x Hyperion            | 34.180.72.122   | Japan          |
| Kinetiq x Hyperion            | 15.235.232.101  | Singapore      |

---

## Troubleshooting

Crash logs from the child process are written to:

```
~/hl/data/visor_child_stderr/{date}/{node_binary_index}
```

---
\n---\n\n## hyperliquid-python-sdk
**Source**: forks/hyperliquid-python-sdk/README.md

# hyperliquid-python-sdk

<div align="center">

[![Dependencies Status](https://img.shields.io/badge/dependencies-up%20to%20date-brightgreen.svg)](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/pulls?utf8=%E2%9C%93&q=is%3Apr%20author%3Aapp%2Fdependabot)

[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![Security: bandit](https://img.shields.io/badge/security-bandit-green.svg)](https://github.com/PyCQA/bandit)
[![Pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/blob/master/.pre-commit-config.yaml)
[![Semantic Versions](https://img.shields.io/badge/%20%20%F0%9F%93%A6%F0%9F%9A%80-semantic--versions-e10079.svg)](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/releases)
[![License](https://img.shields.io/pypi/l/hyperliquid-python-sdk)](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/blob/master/LICENSE.md)

SDK for Hyperliquid API trading with Python.

</div>

## Installation
```bash
pip install hyperliquid-python-sdk
```
## Configuration 

- Set the public key as the `account_address` in examples/config.json.
- Set your private key as the `secret_key` in examples/config.json.
- See the example of loading the config in examples/example_utils.py

### [Optional] Generate a new API key for an API Wallet
Generate and authorize a new API private key on https://app.hyperliquid.xyz/API, and set the API wallet's private key as the `secret_key` in examples/config.json. Note that you must still set the public key of the main wallet *not* the API wallet as the `account_address` in examples/config.json

## Usage Examples
```python
from hyperliquid.info import Info
from hyperliquid.utils import constants

info = Info(constants.TESTNET_API_URL, skip_ws=True)
user_state = info.user_state("0xcd5051944f780a621ee62e39e493c489668acf4d")
print(user_state)
```
See [examples](examples) for more complete examples. You can also checkout the repo and run any of the examples after configuring your private key e.g. 
```bash
cp examples/config.json.example examples/config.json
vim examples/config.json
python examples/basic_order.py
```

## Getting started with contributing to this repo

1. Download `Poetry`: https://python-poetry.org/. 
   - Note that in the install script you might have to set `symlinks=True` in `venv.EnvBuilder`.
   - Note that Poetry v2 is not supported, so you'll need to specify a specific version e.g. curl -sSL https://install.python-poetry.org | POETRY_VERSION=1.4.1 python3 - 

2. Point poetry to correct version of python. For development we require python 3.10 exactly. Some dependencies have issues on 3.11, while older versions don't have correct typing support.
`brew install python@3.10 && poetry env use /opt/homebrew/Cellar/python@3.10/3.10.16/bin/python3.10`

3. Install dependencies:

```bash
make install
```

### Makefile usage

CLI commands for faster development. See `make help` for more details.

```bash
check-safety          Run safety checks on dependencies
cleanup               Cleanup project
install               Install dependencies from poetry.lock
install-types         Find and install additional types for mypy
lint                  Alias for the pre-commit target
lockfile-update       Update poetry.lock
lockfile-update-full  Fully regenerate poetry.lock
poetry-download       Download and install poetry
pre-commit            Run linters + formatters via pre-commit, run "make pre-commit hook=black" to run only black
test                  Run tests with pytest
update-dev-deps       Update development dependencies to latest versions
```

## Releases

You can see the list of available releases on the [GitHub Releases](https://github.com/hyperliquid-dex/hyperliquid-python-sdk/releases) page.

We follow the [Semantic Versions](https://semver.org/) specification and use [`Release Drafter`](https://github.com/marketplace/actions/release-drafter). As pull requests are merged, a draft release is kept up-to-date listing the changes, ready to publish when you’re ready. With the categories option, you can categorize pull requests in release notes using labels.

### List of labels and corresponding titles

|               **Label**               |  **Title in Releases**  |
| :-----------------------------------: | :---------------------: |
|       `enhancement`, `feature`        |        Features         |
| `bug`, `refactoring`, `bugfix`, `fix` |  Fixes & Refactoring    |
|       `build`, `ci`, `testing`        |  Build System & CI/CD   |
|              `breaking`               |    Breaking Changes     |
|            `documentation`            |     Documentation       |
|            `dependencies`             |  Dependencies updates   |

### Building and releasing

Building a new version of the application contains steps:

- Bump the version of your package with `poetry version <version>`. You can pass the new version explicitly, or a rule such as `major`, `minor`, or `patch`. For more details, refer to the [Semantic Versions](https://semver.org/) standard.
- Make a commit to `GitHub`
- Create a `GitHub release`
- `poetry publish --build`

## License

This project is licensed under the terms of the `MIT` license. See [LICENSE](LICENSE.md) for more details.

```bibtex
@misc{hyperliquid-python-sdk,
  author = {Hyperliquid},
  title = {SDK for Hyperliquid API trading with Python.},
  year = {2024},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/hyperliquid-dex/hyperliquid-python-sdk}}
}
```

## Credits

This project was generated with [`python-package-template`](https://github.com/TezRomacH/python-package-template).
\n---\n\n## hyperliquid-rust-sdk
**Source**: forks/hyperliquid-rust-sdk/README.md

# hyperliquid-rust-sdk

SDK for Hyperliquid API trading with Rust.

## Usage Examples

See `src/bin` for examples. You can run any example with `cargo run --bin [EXAMPLE]`.

## Installation

`cargo add hyperliquid_rust_sdk`

## License

This project is licensed under the terms of the `MIT` license. See [LICENSE](LICENSE.md) for more details.

```bibtex
@misc{hyperliquid-rust-sdk,
  author = {Hyperliquid},
  title = {SDK for Hyperliquid API trading with Rust.},
  year = {2024},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/hyperliquid-dex/hyperliquid-rust-sdk}}
}
```
\n---\n\n## hyperliquid-stats
**Source**: forks/hyperliquid-stats/README.md

# HyperLiquid Stats

HyperLiquid Stats is a data analysis and visualization tool for HyperLiquid. It provides various insights and metrics related to trading activities, user behavior, and financial data. This README.md file provides detailed information on how to install, set up, and use the HyperLiquid Stats project.

## Summary

HyperLiquid Stats project is built to analyze and visualize data from the HyperLiquid platform. It consists of several components, including scripts, database tables, API endpoints, and Docker configurations. The main functionalities of this project include:

- Data extraction from AWS S3
- Data loading into a PostgreSQL database
- Calculation of various metrics and insights
- API endpoints for retrieving data and metrics
- Web-based visualization of data using charts and tables

## Installation

1. Clone the project repository from GitHub:

   ```bash
   git clone https://github.com/thunderhead-labs/hyperliquid-stats.git
   ```

2. Navigate to the project directory:

   ```bash
   cd hyperliquid-stats
   ```

3. Install the required Python packages by running the following command:

   ```bash
   pip install -r requirements.txt
   ```

4. Set up the project configuration file. Copy the `config.example.json` file and rename it to `config.json`. Modify the configuration values according to your environment and requirements.

5. Install Docker and Docker Compose if they are not already installed. Docker is required to run the project in a containerized environment.

## Setup

Before using HyperLiquid Stats, you need to set up the database and configure the necessary components. Follow the steps below to complete the setup process:

1. Create a PostgreSQL database. You can either use an existing database or create a new one.

2. Update the `config.json` file with the database connection details. Set the `db_uri` field to the appropriate database connection URL.

3. Create the required database tables by executing the SQL script `tables.sql` in your PostgreSQL database. This script contains the necessary table definitions and indexes.

4. (Optional) If you want to run the project using Docker, make sure you have Docker and Docker Compose installed. The project includes a `Dockerfile` and a `docker-compose.yml` file to simplify the containerization process.

## Usage

HyperLiquid Stats provides an API that exposes various endpoints for retrieving data and metrics. To start the project, follow the steps below:

1. If you're not using Docker, you can run the project directly using Uvicorn. Execute the following command in the project directory:

   ```bash
   uvicorn app:app --host 0.0.0.0 --port 8000
   ```

   This will start the API server on `http://localhost:8000`.

2. If you prefer running the project using Docker, use the following command to start the project:

   ```bash
   docker-compose up
   ```

   Docker Compose will build the project image and start the containers. The API server will be accessible at `http://localhost:8000`.

3. Once the project is running, you can access the API endpoints using a tool like cURL or a web browser. The available endpoints and their descriptions are as follows:

   - **GET /hyperliquid/total_users**: Retrieves the total number of users. Part of `Total Users` metric.
   - **GET /hyperliquid/total_usd_volume**: Retrieves the total USD trading volume. Part of `Total USD Volume` metric.
   - **GET /hyperliquid/total_deposits**: Retrieves the total amount of deposits. Part of `Total Deposits` metric.
   - **GET /hyperliquid/total_withdrawals**: Retrieves the total amount of withdrawals. Part of `Total Withdrawals` metric.
   - **GET /hyperliquid/total_notional_liquidated**: Retrieves the total notional value liquidated. Part of `Total Notional Liquidated` metric.
   - **GET /hyperliquid/cumulative_usd_volume**: Retrieves the cumulative USD trading volume over time. The line chart of `Cumulative total non-MM USD Volume` chart.
   - **GET /hyperliquid/daily_usd_volume**: Retrieves the daily USD trading volume over time. The bar chart of `Cumulative total non-MM USD Volume` chart.
   - **GET /hyperliquid/daily_usd_volume_by_coin**: Retrieves the daily USD trading volume by coin over time. Overlay of bar chart in `Cumulative total non-MM USD Volume` chart.
   - **GET /hyperliquid/daily_usd_volume_by_crossed**: Retrieves the daily USD trading volume by crossed over time. Overlay of bar chart in `Cumulative total non-MM USD Volume` chart.
   - **GET /hyperliquid/daily_usd_volume_by_user**: Retrieves the daily USD trading volume by top 10 user and the rest are summed and marked as other. Overlay of bar chart in `Cumulative total non-MM USD Volume` chart.
   - **GET /hyperliquid/cumulative_trades**: Retrieves the cumulative number of trades over time. The line chart of `Cumulative total trades` chart.
   - **GET /hyperliquid/daily_trades**: Retrieves the daily number of trades. The bar chart of `Cumulative total trades` chart.
   - **GET /hyperliquid/daily_trades_by_coin**: Retrieves the daily number of trades by coin. Overlay of bar chart in `Cumulative total trades` chart.
   - **GET /hyperliquid/daily_trades_by_crossed**: Retrieves the daily number of trades by crossed. Overlay of bar chart in `Cumulative total trades` chart.
   - **GET /hyperliquid/daily_trades_by_user**: Retrieves the daily number of trades by top 10 user and the rest are summed and marked as other. Overlay of bar chart in `Cumulative total trades` chart.
   - **GET /hyperliquid/user_pnl**: Retrieves the profit and loss (PnL) for all users daily. The bar chart of `User PnL` chart.
   - **GET /hyperliquid/cumulative_user_pnl**: Retrieves the cumulative PnL for all users over time. The line chart of `User PnL` chart.
   - **GET /hyperliquid/hlp_liquidator_pnl**: Retrieves the PnL for liquidators daily. The bar chart of `HLP Liquidator PnL` chart.
   - **GET /hyperliquid/cumulative_hlp_liquidator_pnl**: Retrieves the cumulative PnL for liquidators over time. The line chart of `HLP Liquidator PnL` chart.
   - **GET /hyperliquid/cumulative_liquidated_notional**: Retrieves the cumulative liquidated notional value over time. The line chart of `Cumulative total notional liquidated` chart.
   - **GET /hyperliquid/daily_notional_liquidated_total**: Retrieves the daily liquidated notional value. The bar chart of `Cumulative total notional liquidated` chart.
   - **GET /hyperliquid/daily_notional_liquidated_by_leverage_type**: Retrieves the daily liquidated notional value by leverage type. Overlay of bar chart in `Cumulative total notional liquidated` chart.
   - **GET /hyperliquid/cumulative_new_users**: Retrieves the cumulative number of new users and new users daily. The line chart of `Daily unique users` chart.
   - **GET /hyperliquid/daily_unique_users**: Retrieves the daily number of unique users. The bar chart of `Daily unique users` chart.
   - **GET /hyperliquid/daily_unique_users_by_coin**: Retrieves the daily number of unique users by coin. Overlay of bar chart in `Daily unique users` chart.
   - **GET /hyperliquid/cumulative_inflow**: Retrieves the cumulative inflow of funds over time. The line chart of `Cumulative inflow` chart.
   - **GET /hyperliquid/daily_inflow**: Retrieves the daily inflow of funds. The bar chart of `Cumulative inflow` chart.
   - **GET /hyperliquid/open_interest**: Retrieves the open interest data. The line chart of `Open interest` chart.
   - **GET /hyperliquid/funding_rate**: Retrieves the funding rate data. The line chart of `Funding rate` chart.
   - **GET /hyperliquid/liquidity_by_coin**: Retrieves the liquidity data by coin. The line chart of `Liquidity by coin` chart.
   - **GET /hyperliquid/largest_users_by_usd_volume**: Retrieves the largest users by USD trading volume. The table of `Largest users by USD volume` table.
   - **GET /hyperliquid/largest_user_depositors**: Retrieves the largest user depositors. The table of `Largest user depositors` table.
   - **GET /hyperliquid/largest_liquidated_notional_by_user**: Retrieves the largest liquidated notional by user. The table of `Largest liquidated notional by user` table.
   - **GET /hyperliquid/largest_user_trade_count**: Retrieves the users with the highest trade counts. The table of `Largest user trade count` table.

   ### Note: The above endpoints support optional query parameters to filter the data based on specific criteria such as `start_date`, `end_date`, and `coins`.

4. Send HTTP requests to the desired endpoint(s) and retrieve the data or metrics in the response or navigate to `/hyperliquid/dashboard/` for the UI.

## Additional Information

### Directory Structure

The project follows the following directory structure:

```
.
├── app.py
├── config.example.json
├── config.json
├── docker-compose.yml
├── Dockerfile
├── pgdata
├── README.md
├── requirements.txt
├── scripts
│   └── main.py
└── tables.sql
```

- `app.py`: The main file that defines the FastAPI application and the API endpoints.
- `config.example.json`: An example configuration file. Copy and rename it to `config.json` and modify the values accordingly.
- `config.json`: The project configuration file. Contains database connection details and other configuration options.
- `docker-compose.yml`: The Docker Compose file for running the project containers.
- `Dockerfile`: The Dockerfile used to build the project image.
- `pgdata`: A directory used to persist the PostgreSQL database data.
- `README.md`: This README file providing detailed information about the project.
- `requirements.txt`: The file listing the Python dependencies required for the project.
- `scripts/main.py`: The script responsible for data extraction, loading, and caching.
- `tables.sql`: The SQL script containing the table definitions and indexes.

### Cron Job

To automate the data processing, you can set up a cron job to run the `main.py` script periodically. The script is located in the `scripts` directory. Use the following cron job configuration to execute the script every day at 3:00 AM:

```
0 3 * * * python /app/scripts/main.py
```

Make sure to adjust the path to the script based on your project's directory structure.

### Configuration

The project's configuration is stored in the `config.json` file. It includes the following settings:

- `db_uri`: The URI for connecting to the PostgreSQL database. Modify this based on your database configuration.
- `bucket_name`: The name of the AWS S3 bucket where the data files are stored.
- `aws_access_key_id`: The AWS access key ID for accessing the S3 bucket.
- `aws_secret_access_key`: The AWS secret access key for accessing the S3 bucket.
- `slack_token` (optional): The token for the Slack workspace where alerts will be sent, set to `""` to ignore.
- `tables`: List of tables to create data for from S3.

Update these settings according to your environment and requirements.

### Database Tables

The SQL script `tables.sql` contains the table definitions and indexes used by the project. The following tables are created:

- `liquidations`: Stores information about liquidations, including time, user, liquidated notional position, liquidated account value, and leverage type.
- `liquidations_cache`: Caches aggregated data for liquidations.
- `non_mm_ledger_updates`: Stores information about non-market-maker ledger updates, including time, user, and delta USD.
- `non_mm_trades`: Stores information about non-market-maker trades, including time, user, coin, side, price, size, and whether it was a crossed trade.
- `non_mm_trades_cache`: Caches aggregated data for non-market-maker trades.
- `non_mm_ledger_updates_cache`: Caches aggregated data for non-market-maker ledger updates.
- `account_values`: Stores account values, including time, user, is_vault flag, account value, cumulative volume, and cumulative ledger value.
- `account_values_cache`: Caches aggregated data for account values.
- `funding`: Stores funding information, including time, asset, funding rate, and premium.
- `funding_cache`: Caches aggregated data for funding.
- `asset_ctxs`: Stores asset contexts, including open interest, etc.
- `asset_ctxs_cache`: Caches aggregated data for asset contexts.
- `market_data`: Stores market data, including time, coin, median liquidity, and spread.
- `market_data_cache`: Caches aggregated data for market data.

These tables are used by the scripts and API endpoints to retrieve and process data.
\n---\n\n## hyperliquid-stats-web
**Source**: forks/hyperliquid-stats-web/README.md

# Hyperliquid Stats

This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.
\n---\n\n## hyperliquid-ts-examples
**Source**: forks/hyperliquid-ts-examples/README.md

# ts-examples

Sample scripts/snippets for computing various frontend values. Refer to [@nktas/hyperliquid](https://github.com/nktkas/hyperliquid) or [hyperliquid-ts-sdk](https://github.com/nomeida/hyperliquid) for Typescript SDKs written by a member of the community.

You can run OrderExample by installing the dependencies `npm install` and then using tsx `npm tsx examples/OrderExample.tsx`
\n---\n\n## order_book_server
**Source**: forks/order_book_server/README.md

# Local WebSocket Server

## Disclaimer

This was a standalone project, not written by the Hyperliquid Labs core team. It is made available "as is", without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, or noninfringement. Use at your own risk. It is intended for educational or illustrative purposes only and may be incomplete, insecure, or incompatible with future systems. No commitment is made to maintain, update, or fix any issues in this repository.

## Functionality

This server provides the `l2book` and `trades` endpoints from [Hyperliquid’s official API](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/websocket/subscriptions), with roughly the same API.

- The `l2book` subscription now includes an optional field:
  `n_levels`, which can be up to `100` and defaults to `20`.
- This server also introduces a new endpoint: `l4book`.

The `l4book` subscription first sends a snapshot of the entire book and then forwards order diffs by block. The subscription format is:

```json
{
  "method": "subscribe",
  "subscription": {
    "type": "l4Book",
    "coin": "<coin_symbol>"
  }
}
```

## Setup

1. Run a non-validating node (from [`hyperliquid-dex/node`](https://github.com/hyperliquid-dex/node)). Requires batching by block. Requires recording fills, order statuses, and raw book diffs.

2. Then run this local server:

```bash
cargo run --release --bin websocket_server -- --address 0.0.0.0 --port 8000
```

If this local server does not detect the node writing down any new events, it will automatically exit after some amount of time (currently set to 5 seconds).
In addition, the local server periodically fetches order book snapshots from the node, and compares to its own internal state. If a difference is detected, it will exit.

If you want logging, prepend the command with `RUST_LOG=info`.

The WebSocket server comes with compression built-in. The compression ratio can be tuned using the `--websocket-compression-level` flag.

## Caveats

- This server does **not** show untriggered trigger orders.
- It currently **does not** support spot order books.
- The current implementation batches node outputs by block, making the order book a few milliseconds slower than a streaming implementation.
\n---\n\n## perp-curie-contract
**Source**: forks/perp-curie-contract/README.md

[![banner](https://user-images.githubusercontent.com/105896/160323402-1e5854cb-e6cf-4c0a-9479-e4303c642720.png)](https://perp.com/)

# perp-curie-contract

[![@perp/curie-contract on npm](https://img.shields.io/npm/v/@perp/curie-contract?style=flat-square)](https://www.npmjs.com/package/@perp/curie-contract)
[![@perp/curie-deployments on npm](https://img.shields.io/npm/v/@perp/curie-deployments?style=flat-square)](https://www.npmjs.com/package/@perp/curie-deployments)

This repository contains the core smart contracts for [Perpetual Protocol Curie (v2)](https://perp.com/).

Contract source code and metadata are also published as npm packages:

- [@perp/curie-contract](https://www.npmjs.com/package/@perp/curie-contract) (source code)
- [@perp/curie-deployments](https://www.npmjs.com/package/@perp/curie-deployments) (artifacts and deployed addresses)

## Get Started

Please check out:

- [Perpetual Protocol v2 Smart Contract Documentation](https://docs.perp.com/)
- [Perpetual Protocol v2 User Docs](https://support.perp.com//)

## Deployments

Perpetual Protocol Curie (v2) are deployed on Optimism mainnet (an Ethereum Layer 2 network).

Contract addresses:

- https://metadata.perp.exchange/v2/optimism.json (Optimism mainnet)
- https://metadata.perp.exchange/v2/optimism-goerli.json (Optimism Goerli testnet)

You could also find the deployed contract addresses inside the npm package [@perp/curie-deployments](https://www.npmjs.com/package/@perp/curie-deployments).

## Local Development

You need Node.js 16+ to build. Use [nvm](https://github.com/nvm-sh/nvm) to install it.

Clone this repository, install Node.js dependencies, and build the source code:

```bash
git clone git@github.com:perpetual-protocol/perp-curie-contract.git
npm i
npm run build
```

If the installation failed on your machine, please try a vanilla install instead:

```bash
npm run clean
rm -rf node_modules/
rm package-lock.json
npm install
npm run build
```

Run all the test cases:

```bash
npm run test
```

## Changelog

See [CHANGELOG](https://github.com/perpetual-protocol/perp-curie-contract/blob/main/CHANGELOG.md).

## Audit Reports

See [audits](https://github.com/perpetual-protocol/perp-curie-contract/tree/main/audits).

## Bug Bounty Program

This repository is subject to the Perpetual Protocol v2 bug bounty program, [per the terms defined on ImmuneFi](https://immunefi.com/bounty/perpetual/).

## Grant Program

Projects, ideas and events that benefit Perpetual Protocol and its ecosystem are eligible for [grants](https://perp.com/grants)!

## Related Projects

- [perp-oracle-contract](https://github.com/perpetual-protocol/perp-oracle-contract)
- [perp-curie-periphery-contract](https://github.com/perpetual-protocol/perp-curie-periphery-contract)
- [perp-curie-subgraph](https://github.com/perpetual-protocol/perp-curie-subgraph)


---

> If any features/functionalities described in the Perpetual Protocol documentation, code comments, marketing, community discussion or announcements, pre-production or testing code, or other non-production-code sources, vary or differ from the code used in production, in case of any dispute, the code used in production shall prevail.

\n---\n\n## perp-curie-periphery-contract
**Source**: forks/perp-curie-periphery-contract/README.md

![image](https://user-images.githubusercontent.com/105896/160323317-7ce46737-ef27-450b-97bd-509ebedae312.png)


# perp-curie-periphery-contract

[![@perp/curie-periphery-contract on npm](https://img.shields.io/npm/v/@perp/curie-periphery-contract?style=flat-square)](https://www.npmjs.com/package/@perp/curie-periphery-contract)
[![@perp/curie-deployments on npm](https://img.shields.io/npm/v/@perp/curie-deployments?style=flat-square)](https://www.npmjs.com/package/@perp/curie-deployments)

This repository contains the periphery smart contracts for [Perpetual Protocol Curie (v2)](https://perp.com/). For core contracts, see [perp-curie-contract](https://github.com/perpetual-protocol/perp-curie-contract).

Contract source code and metadata are also published as npm package:

- [@perp/curie-periphery-contract](https://www.npmjs.com/package/@perp/curie-periphery-contract) (source code)
- [@perp/curie-deployments](https://www.npmjs.com/package/@perp/curie-deployments) (artifacts and deployed addresses)

## Deployments

Perpetual Protocol Curie (v2) are deployed on Optimism mainnet (an Ethereum Layer 2 network).

You could find the deployed periphery contract addresses inside the npm package [@perp/curie-deployments](https://www.npmjs.com/package/@perp/curie-deployments).

## Local Development

You need Node.js 16+ to build. Use [nvm](https://github.com/nvm-sh/nvm) to install it.

Clone this repository, install Node.js dependencies, and build the source code:

```bash
git clone git@github.com:perpetual-protocol/perp-curie-periphery-contract.git
npm i
npm run build
```

Run all the test cases:

```bash
npm run test
```

## Changelog

See [CHANGELOG](https://github.com/perpetual-protocol/perp-curie-periphery-contract/blob/main/CHANGELOG.md).

---

> If any features/functionalities described in the Perpetual Protocol documentation, code comments, marketing, community discussion or announcements, pre-production or testing code, or other non-production-code sources, vary or differ from the code used in production, in case of any dispute, the code used in production shall prevail.

\n---\n\n## perp-curie-subgraph
**Source**: forks/perp-curie-subgraph/README.md

![image](https://user-images.githubusercontent.com/105896/160323162-cf5b2e70-a9e1-49c8-a84e-da18df6e4f7b.png)

# perp-curie-subgraph

## Changelog

[Changelog](CHANGELOG.md)

## Subgraphs

### The Graph

- Optimism
    - Playground: https://thegraph.com/hosted-service/subgraph/perpetual-protocol/perpetual-v2-optimism
    - HTTP: `https://api.thegraph.com/subgraphs/name/perpetual-protocol/perpetual-v2-optimism`
    - WebSocket: `wss://api.thegraph.com/subgraphs/name/perpetual-protocol/perpetual-v2-optimism`
    - Healthcheck: `https://api.thegraph.com/index-node/graphql`
- Optimism Goerli
    - Playground: https://thegraph.com/hosted-service/subgraph/perpetual-protocol/perpetual-v2-optimism-goerli
    - HTTP: `https://api.thegraph.com/subgraphs/name/perpetual-protocol/perpetual-v2-optimism-goerli`
    - WebSocket: `wss://api.thegraph.com/subgraphs/name/perpetual-protocol/perpetual-v2-optimism-goerli`
    - Healthcheck: `https://api.thegraph.com/index-node/graphql`

### Satsuma

- Optimism
    - Playground: https://subgraph.satsuma-prod.com/perp/perpetual-v2-optimism/playground
    - HTTP: `https://subgraph.satsuma-prod.com/<SATSUMA_QUERY_KEY>/perp/perpetual-v2-optimism/api`
    - Healthcheck: `https://subgraph.satsuma-prod.com/<SATSUMA_QUERY_KEY>/perp/perpetual-v2-optimism/status`

## Development

### Checklist

- `scripts/updateABIs.ts`
  - when adding new contracts, remember to include the newly added contract names to `abiNames` so it would be pre-processed

## Deployment

### Configure

Update `scripts/updateConfigs.ts` if we're using [graft](https://thegraph.com/docs/en/developing/creating-a-subgraph/#grafting-onto-existing-subgraphs) to speed up indexing.

### Local Deploy

We will automatically trigger deployments in CI, but we can also deploy from a local machine.

```bash
npm i

# deploy to The Graph
npx graph auth --product hosted-service <THE_GRAPH_ACCESS_TOKEN>
# create a subgraph in the graph dashboard first (need GitHub admin permission)
npm run deploy-the-graph:optimism

# deploy to Satsuma
npm run codegen-satsuma:optimism
npx graph deploy perpetual-v2-optimism --version-label $(git rev-parse --short HEAD) --node https://app.satsuma.xyz/api/subgraphs/deploy --ipfs https://api.thegraph.com/ipfs/ --deploy-key <SATSUMA_DEPLOY_KEY>
```

### Post Deploy

Wait until all three subgraphs are synced, then click "Promote to Live" button on the newly deployed version to enable it on Satsuma dashboard. Otherwise, clients might get different results from The Graph and Satsuma.

---

> If any features/functionalities described in the Perpetual Protocol documentation, code comments, marketing, community discussion or announcements, pre-production or testing code, or other non-production-code sources, vary or differ from the code used in production, in case of any dispute, the code used in production shall prevail.
\n---\n\n## perp-oracle-contract
**Source**: forks/perp-oracle-contract/README.md

![image](https://user-images.githubusercontent.com/105896/160323275-78ec4b03-fd99-44da-83c5-241708baf9d7.png)


# perp-oracle-contract

[![@perp/perp-oracle-contract on npm](https://img.shields.io/npm/v/@perp/perp-oracle-contract?style=flat-square)](https://www.npmjs.com/package/@perp/perp-oracle-contract)

This repository contains the oracle smart contracts for [Perpetual Protocol Curie (v2)](https://perp.com/). For core contracts, see [perp-curie-contract](https://github.com/perpetual-protocol/perp-curie-contract).

Contract source code is also published as npm package:

- [@perp/perp-oracle-contract](https://www.npmjs.com/package/@perp/perp-oracle-contract)

## Local Development

You need Node.js 16+ to build. Use [nvm](https://github.com/nvm-sh/nvm) to install it.

Clone this repository, install Node.js dependencies, and build the source code:

```bash
git clone git@github.com:perpetual-protocol/perp-oracle-contract.git
npm i
npm run build
```

Run all the test cases:

```bash
npm run test
```

## Changelog

See [CHANGELOG](https://github.com/perpetual-protocol/perp-oracle-contract/blob/main/CHANGELOG.md).


---

> If any features/functionalities described in the Perpetual Protocol documentation, code comments, marketing, community discussion or announcements, pre-production or testing code, or other non-production-code sources, vary or differ from the code used in production, in case of any dispute, the code used in production shall prevail.

\n---\n\n## perp-sdk
**Source**: forks/perp-sdk/README.md

![Cover](https://user-images.githubusercontent.com/5022617/167766554-055c9785-00ec-4a5a-86ac-a4b3e1a42e76.png)

# Perpetual Protocol Curie SDK (BETA)

A Javascript SDK for Perpetual Protocol Curie.
`This repo is still in beta.`

[![Commitizen friendly](https://img.shields.io/badge/commitizen-friendly-brightgreen.svg)](http://commitizen.github.io/cz-cli/)

# Usage

## Install

Install dependencies:

```bash
yarn add @perp/sdk-curie
```

See `./test/` for common use cases.

# Development

## Environment Variables

```javascript
TRACK
METADATA_URL_CORE_OVERRIDE_OPTIMISM_GOERLI
METADATA_URL_CORE_OVERRIDE_OPTIMISM
METADATA_URL_PERIPHERY_OVERRIDE_OPTIMISM_GOERLI
METADATA_URL_PERIPHERY_OVERRIDE_OPTIMISM

enum TRACK {
  dev1 = "dev1"
  dev2 = "dev2"
  canary = "canary"
  rc = "rc"
  production = "production"
}
```

## Setup before development

```bash
yarn
yarn generate-type:[TRACK]
```

## Testing in other projects

In this repo, run:

```bash
yarn link
yarn start:[TRACK]
```

### To supply custom envs, run:

```bash
METADATA_URL_CORE_OVERRIDE_OPTIMISM_GOERLI="your_url" \
METADATA_URL_PERIPHERY_OVERRIDE_OPTIMISM_GOERLI="your_url" \
yarn start:[TRACK]
```

In the repo that you want to test with, run:

```bash
yarn link @perp/sdk-curie
```

##

## Commit

We use `commitizen` and `commitlint` to regulate commit message.

```bash
yarn commit
```

## Test

```bash
yarn test
```

# Usage

## Create a PerpetualProtocol instance

-   Now we only support **optimism**

```ts
const perp = new PerpetualProtocol({
    chainId: 10,
    providerConfigs: [{ rpcUrl: "https://mainnet.optimism.io" }],
})
await perp.init()
```

## Open a position

-   Remember to provide your signer when connecting.

For example:

Open a `Long` position using `quoteToken`. <br>
baseToken: ETH <br>
quoteToken: USD

```ts
const perp = new PerpetualProtocol({
    chainId: 10,
    providerConfigs: [{ rpcUrl: "https://mainnet.optimism.io" }],
})
await perp.init()
await perp.connect({ signer })
```

```ts
const tickerSymbol = "ETHUSD"
const slippage = new Big(0.02) // remember to transform to Big type
const amountInput = new Big(100) // remember to transform to Big type
const side = PositionSide.LONG
const isAmountInputBase = false // we are not using base token to open a long position here.

const newPositionDraft = perp.clearingHouse.createPositionDraft({
    tickerSymbol,
    side,
    amountInput,
    isAmountInputBase,
})
perp.clearingHouse.openPosition(positionDraft, slippage)
```

## Close a position

```ts
const tickerSymbol = "ETHUSD"
const position = await perp.positions.getTakerPositionByTickerSymbol(tickerSymbol)
perp.clearingHouse.closePosition(position, slippage)
```

## Add liquidity

-   Remember to provide your signer when connecting.

For example:<br />
Use `quoteToken` to add liquidity. <br />
baseToken: ETH <br />
quoteToken: USD

```ts
const perpParam = {
    chainId: 10,
    providerConfigs: [{ rpcUrl: "https://mainnet.optimism.io" }],
}
const perp = new PerpetualProtocol(perpParam)
await perp.init()
await perp.connect({ signer })
```

```ts
const tickerSymbol = "ETHUSD"
const market = perp.markets.getMarket({ tickerSymbol })
const lowerTick = perp.market.getPriceToTick(lowerTickPrice)
const upperTick = perp.market.getPriceToTick(upperTickPrice)

const slippage = new Big(0.02) // remember to transform to Big type

const rawBaseAmount = undefined
const rawQuoteAmount = new Big(100) // remember to transform to Big type

const liquidityDraft = perp.clearingHouse.createLiquidityDraft({
    tickerSymbol,
    rawBaseAmount,
    rawQuoteAmount,
    upperTick,
    lowerTick,
})

perp.clearingHouse.addLiquidity(liquidityDraft, slippage)
```

## Remove liquidity

-   `ratio` means how much ratio you would like to remove. 1 means 100%
-   Use `filterFn` to filter out liquidity you would like to remove.

```ts
const ratio = new Big(1) // remember to transform to Big type
const slippage = new Big(0.02) // remember to transform to Big type
const liquidity = perp.liquidities.getTotalLiquidities().filter(filterFn)
perp.clearingHouse.removeLiquidity(liquidity, ratio, slippage)
```

## Gas Estimation Guide

The current version of the SDK does not support for configuring `maxFeePerGas` and `maxPriorityFeePerGas`. It relies on the gas settings defined by the provider as defaults. After the Optimism Bedrock upgrade, gas fees have become volatile and can sometimes be extremely high. If this happens, we recommend using alternative library, such as [ethers.js](https://www.npmjs.com/package/ethers), to send transactions. Here's an example:

```ts
// example of open position using ethers.js
import { StaticJsonRpcProvider } from "@ethersproject/providers"
import { parseUnits } from "@ethersproject/units"
import { Contract, Wallet } from "ethers"

// create clearing house
const provider = new StaticJsonRpcProvider(endpointUrl)
const wallet = new Wallet(privateKey, provider)
const clearingHouse = new Contract(clearingHouseAddress, clearingHouseAbi, wallet)

// set appropriate gas fee
const feeData = await provider.getFeeData()
const maxFeePerGas = feeData.lastBaseFeePerGas.mul(2)
const maxPriorityFeePerGas = parseUnits("0.001", "gwei")

// send tx
const tx = await clearingHouse.openPosition(openPositionParams, { maxFeePerGas, maxPriorityFeePerGas })
await tx.wait()
```

---

> If any features/functionalities described in the Perpetual Protocol documentation, code comments, marketing, community discussion or announcements, pre-production or testing code, or other non-production-code sources, vary or differ from the code used in production, in case of any dispute, the code used in production shall prevail.
