# ZeroBandwidth Verifiable Governance

**Verify the vote. Follow the money. Verify the evidence.**

This directory is the flagship entry point for a public research preview under the Apache License, Version 2.0. Copyright 2026 SoloNerds LLC. It does not replace the two applications. Do not describe the three repositories as a certified voting system, an independently audited financial platform, a quantum-resistant election system, or a formally verified implementation.

| Application | What a visitor does | Repository |
| --- | --- | --- |
| Verifiable Fiscal Ledger | Follow reported public money back to a source, a gap, or a check | [Nimdy/Verifiable-Fiscal-Ledger](https://github.com/Nimdy/Verifiable-Fiscal-Ledger) |
| Verifiable Voting Platform | Run a synthetic election and check the record | [Nimdy/Verifiable-Voting-Platform](https://github.com/Nimdy/Verifiable-Voting-Platform) |

The applications stay standalone. They do not import each other's cryptography. This repository holds the shared introduction, the visual identity, the deployment proposal, and the licensing recommendation.

## Open the introduction

`index.html` is a static page for GitHub Pages. It does not connect to a local database. The financial extract is [records/](records/index.html).

## What is intentionally not here

- Signing keys, database URLs, trustee shares, or operational dumps.
- A running election host or fiscal database. See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).
- A claim that either application is certified, formally verified as an implementation, or fit for a binding government election.

The license is [Apache-2.0](LICENSE). Copyright 2026 SoloNerds LLC. See [docs/LICENSING.md](docs/LICENSING.md) and [NOTICE](NOTICE).

## Documentation in this repository

- [docs/README.md](docs/README.md)
- [design/IDENTITY.md](design/IDENTITY.md)
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)
- [docs/RELEASE_SECURITY.md](docs/RELEASE_SECURITY.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [SECURITY.md](SECURITY.md)
- [CHANGELOG.md](CHANGELOG.md)
- [docs/RELEASE_NOTES.md](docs/RELEASE_NOTES.md)

Each application keeps its own operator guide, threat model, and qualification evidence.
