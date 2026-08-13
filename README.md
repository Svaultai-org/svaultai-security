# SVaultAI Security & Transparency

This repository publishes the security contracts needed to review SVaultAI's
zero-knowledge authentication, client-owned encryption, and non-custodial
wallet boundaries. It intentionally does **not** contain the commercial
application, production configuration, billing implementation, deployment
infrastructure, credentials, or user data.

## What can be reviewed here

- [Security architecture](docs/security-architecture.md)
- [Threat model](docs/threat-model.md)
- [OPAQUE authentication and key hierarchy](docs/opaque-and-key-hierarchy.md)
- [No-recovery and operator-access model](docs/no-recovery-model.md)
- [Encrypted record contract](docs/encrypted-record-contract.md)
- [Non-custodial wallet boundary](docs/non-custodial-wallet-boundary.md)
- [Independent verification guide](docs/verification-guide.md)
- [Machine-readable security contract](spec/security-contract.json)
- [Public contract tests](tests/test_security_contract.py)

## Scope and assurance level

These documents describe architectural invariants enforced by the current V2
design. They are not a claim that any software is invulnerable and are not a
substitute for an independent audit. Client compromise, malicious browser
extensions, supply-chain compromise, weak user PINs, and availability attacks
remain relevant threats.

The public tests validate the published contract and deterministic key-label
derivations. They do not reproduce or disclose the commercial backend, user
interface, AI orchestration, billing logic, or production infrastructure.

## Responsible disclosure

Please follow [SECURITY.md](SECURITY.md). Do not include PINs, recovery
phrases, private keys, access tokens, or decrypted vault content in a report.

## Licensing boundary

The material in this repository is licensed under Apache License 2.0. That
license applies only to this repository. It does not grant rights to the
separate proprietary SVaultAI commercial application.
