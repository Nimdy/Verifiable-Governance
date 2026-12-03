# ZeroBandwidth Verifiable Governance

**Verify the vote. Follow the money. Verify the evidence.**

This directory is the flagship entry point for a research preview. It is not a remote yet, it has not been published, and it does not replace the two applications. After the prepared Apache-2.0 license is applied, describe the three repositories as an open-source public research preview. Do not describe them as a certified voting system, an independently audited financial platform, a quantum-resistant election system, or a formally verified implementation.

| Application | What a visitor does | Repository |
| --- | --- | --- |
| Verifiable Fiscal Ledger | Follow reported public money back to a source, a gap, or a check | `Verifiable-Fiscal-Ledger` |
| Verifiable Voting Platform | Run a synthetic election and check the record | `Verifiable-Voting-Platform` |

The applications stay standalone. They do not import each other's cryptography. This repository holds the shared introduction, the visual identity, the deployment proposal, and the licensing recommendation.

## Open the introduction

`index.html` is a static page. It is suitable for a future GitHub Pages site. It does not connect to a local database.

## What is intentionally not here

- Signing keys, database URLs, trustee shares, or operational dumps.
- An applied license. The prepared text is in [release/pending-apache-2.0/](release/pending-apache-2.0/APPLY.md). See [docs/LICENSING.md](docs/LICENSING.md).
- A running server. See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).
- A claim that either application is certified, formally verified as an implementation, or fit for a binding government election.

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
