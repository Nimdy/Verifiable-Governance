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

The curated fiscal extract is `records/index.html` on this site and `demo/public-snapshot/` in the fiscal repository. File mode remains Harbor City only.

## Commands that are not to be run until the owner says so

Apply the license first, using `release/pending-apache-2.0/APPLY.md` in each repository. Then, from each repository, with the candidate commit checked out:

```bash
# Verifiable Governance, which has no remote yet
gh repo create Nimdy/Verifiable-Governance --public --source=. --remote=origin --description "Verify the vote. Follow the money. Verify the evidence."
git push -u origin main
gh api -X POST repos/Nimdy/Verifiable-Governance/pages -f build_type=legacy -f source[branch]=main -f source[path]=/

# Verifiable Fiscal Ledger, which has no remote yet
gh repo create Nimdy/Verifiable-Fiscal-Ledger --public --source=. --remote=origin --description "Follow reported public money back to a source, a gap, or a check."
git push -u origin main

# Verifiable Voting Platform, which already has origin
git push origin main
```

Do not add a tag in those commands. A tag is a separate decision. GitHub Pages for the voting repository, if updated, should stay a static playground and must not point at a machine that holds `/tmp/vvp-demo`.

## Prepared repository metadata

Do not send these to GitHub until the owner authorizes publication.

| Repository | Description | Topics |
| --- | --- | --- |
| Nimdy/Verifiable-Governance | Verify the vote. Follow the money. Verify the evidence. | `research-preview`, `voting`, `public-finance`, `cryptography`, `verifiable-governance` |
| Nimdy/Verifiable-Fiscal-Ledger | Follow reported public money back to a source, a gap, or a check. | `research-preview`, `public-finance`, `transparency`, `cryptography`, `verifiable-governance` |
| Nimdy/Verifiable-Voting-Platform | Run a synthetic election and check the public record. A research preview, not a certified voting system. | `research-preview`, `voting`, `cryptography`, `elections`, `verifiable-governance` |

The public release note is [RELEASE_NOTES.md](RELEASE_NOTES.md). Contribution and private vulnerability reporting stay in each repository's `CONTRIBUTING.md` and `SECURITY.md`.

## Not in this step

No DNS name, no GitHub Pages publish, no container registry, and no change to ZeroBandwidth Studio.
