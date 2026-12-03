# Public demonstration plan

Nothing in this plan has been deployed. Do not treat a local port as a public URL.

## Three surfaces

1. **This static site.** `index.html` can be published later with GitHub Pages from a public `Verifiable-Governance` repository. It has no database and no secrets. Creating that remote requires a separate decision from the owner.

2. **Voting demonstration.** A fresh data directory, the host, and the platform UI. Secret ballots are encrypted in the visitor's browser. The host still holds the board and runs the tally, so a pure static host is only the playground, not the full platform. Say that the machine is a shared-host trust boundary and that the demo is not for a government election.

3. **Fiscal demonstration.** Prefer file mode for an anonymous first look. Harbor City is synthetic. A second, reviewed deployment can serve a read-only snapshot of publisher facts through the public reader role, with no signing key and no writer URL. GitHub Pages cannot run that Node server. Do not publish the operational database, its dumps, or the observer bundle as the demo.

## Isolation rules

- Public visitors do not receive the operator port, signing keys, witness keys, trustee shares, or database passwords.
- The fiscal public process refuses `VFL_SIGNING_KEY` and `VFL_WRITER_URL`.
- The voting public process does not open the registrar token, the casting token, or the coordinator key. The other local processes do. An administrator of the host can still read files.
- Research pages stay available and labeled as research.

## Not in this step

No DNS name, no GitHub Pages publish, no container registry, and no change to ZeroBandwidth Studio.
