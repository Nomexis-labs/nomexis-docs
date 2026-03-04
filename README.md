# Nomexis Documentation

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

**Architecture, deployment guides, and operating documentation for Nomexis.**

## Overview

This repository contains comprehensive documentation for the Nomexis perpetual derivatives platform, designed for institutional participants on Canton Network.

## Contents

### Architecture

- [System Overview](./docs/architecture/overview.md)
- [Contract Architecture](./docs/architecture/contracts.md)
- [Data Flow](./docs/architecture/data-flow.md)

### Deployment

- [Prerequisites](./docs/deployment/prerequisites.md)
- [Contract Deployment](./docs/deployment/contracts.md)
- [Frontend Deployment](./docs/deployment/frontend.md)
- [Oracle Setup](./docs/deployment/oracle.md)

### Operations

- [Market Configuration](./docs/operations/market-config.md)
- [Risk Parameters](./docs/operations/risk-params.md)
- [Monitoring](./docs/operations/monitoring.md)
- [Incident Response](./docs/operations/incidents.md)

### Integration

- [API Reference](./docs/api/README.md)
- [WebSocket Streams](./docs/api/websocket.md)
- [SDK Documentation](./docs/sdk/README.md)

### Governance

- [Protocol Upgrades](./docs/governance/upgrades.md)
- [Parameter Changes](./docs/governance/parameters.md)
- [Emergency Procedures](./docs/governance/emergency.md)

## Quick Links

| Topic | Document |
|-------|----------|
| Getting Started | [docs/getting-started.md](./docs/getting-started.md) |
| API Reference | [docs/api/README.md](./docs/api/README.md) |
| Deployment Guide | [docs/deployment/README.md](./docs/deployment/README.md) |
| Contributing | [CONTRIBUTING.md](./CONTRIBUTING.md) |

## Documentation Structure

```
nomexis-docs/
├── docs/
│   ├── architecture/     # System design
│   ├── deployment/       # Deployment guides
│   ├── operations/       # Operating procedures
│   ├── api/              # API documentation
│   ├── sdk/              # SDK guides
│   └── governance/       # Governance docs
├── whitepaper/           # Protocol whitepaper
└── README.md
```

## Contributing

To contribute to documentation:

1. Fork this repository
2. Make your changes
3. Submit a pull request

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## License

MIT License — see [LICENSE](./LICENSE).

## Related Repositories

- [nomexis-web](https://github.com/Nomexis-labs/nomexis-web) — Trading frontend
- [nomexis-contracts](https://github.com/Nomexis-labs/nomexis-contracts) — Smart contracts
- [nomexis-sdk](https://github.com/Nomexis-labs/nomexis-sdk) — TypeScript SDK

---

Built for the [Canton Network](https://canton.network) ecosystem.