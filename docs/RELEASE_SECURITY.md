# Release security assessment

This is the assessment for a public release candidate. It is not a certification and not an external audit. Publication has not been done.

## Blocking until the owner decides

| Item | State |
| --- | --- |
| License | Not selected. Both codebases are `UNLICENSED` or have no `LICENSE` file. See [LICENSING.md](LICENSING.md). |
| Remote publication | Not authorized. Local commits only. |
| Fiscal signer authorization | Not established. `policy_keys` has no `sign-checkpoint` or `witness-checkpoint` grant for `observer-us`. Do not invent rows. The public page says so. |
| External cryptographic review of the voting system | Not done. |
| Separate-machine witness and new-root chain anchors | Not done. The retained fiscal prefix is unwitnessed. Later witnesses were local. |
| Budget-to-actual comparison | Not established. |
| Government-election use | Prohibited. `softwareIndependent` is false on the voting host. |

## Checked for this candidate

- Fiscal TypeScript `tsc --noEmit` is part of the release check. The known errors were a null account column and the obligation basis missing from the comparison union.
- The public fiscal process is specified to refuse a signing key and a writer credential. Health on the local reader reports `signerKeyLoaded` false and role `reader`.
- Voting status reports shared-host, government elections not supported, and software independence false. The redesigned pages keep those sentences.
- Demonstration plans use a fresh voting directory and fiscal file mode, not the operational database.
- Historical financial rows and negative research findings were not rewritten.

## Secret and redistribution review

A scan of every blob in the three candidate histories found no private-key block. The words "BEGIN PRIVATE KEY" appear once, in this document, as a description of that scan.

The operational fiscal passwords are 36 and 48 characters and are not present in any candidate blob. Historical lab literals from compose files and negative tests were offered to the fiscal roles on `127.0.0.1:5436`. Every attempt was rejected. Those literals are not usable against the current fiscal environment.

The disposable voting database on `127.0.0.1:5433` accepts every password, including values that were never configured, because its authentication method is trust. Changing the role password would not revoke local access. That container was not altered. Active voting compose files now require passwords from the environment. The qualify scripts generate them into mode `0600` files. History still contains the old lab literals. Do not rewrite history to hide them.

Direct fiscal dependencies are MIT, with ISC for `pg-int8` and `split2`, and Apache-2.0 for TypeScript. Voting also uses BSD-3-Clause `curve25519-dalek` and dual-licensed Rust crates. See each `docs/THIRD_PARTY.md`. The 118 MB observer bundle is gitignored and is not a tracked blob. Florida PDFs are not tracked. The tracked EDR workbooks under `test/fixtures/florida/` are the frozen public-record fixtures the tests already use.

Do not publish:

- `data/backups/*.dump`
- the observer bundle
- `/tmp` key and URL files
- voting data directories
- Florida budget PDFs as if this repository were their distributor

United States federal figures already shown on the reader can be described with their Treasury or USAspending source. That is not an endorsement by those agencies.

## Known limits that stay visible

They are release content, not defects to hide: incomplete prefixes, missing authorization, synthetic Harbor City, illustrative paper audit, instant-runoff withheld because it reveals anonymized rankings, and research that does not refine the implementation.
