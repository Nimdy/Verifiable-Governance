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

A scan of the current trees found no `BEGIN PRIVATE KEY` block and no such block in either application history. Database URLs that are committed are local test or compose strings: disposable fiscal tests, a seven-character writer literal in `scripts/qualify-phase4.ts`, and voting compose or qualify passwords of 3, 14, and 17 characters. They are not the operational fiscal password. That password stays in an uncommitted mode `0600` file. Before a public clone, replace the committed local passwords with environment variables. History will still contain the old literals. Do not rewrite history to hide them. Direct dependencies are MIT, except TypeScript which is Apache-2.0. Re-check transitive packages before publication.

Do not publish:

- `data/backups/*.dump`
- the observer bundle
- `/tmp` key and URL files
- voting data directories
- Florida budget PDFs as if this repository were their distributor

United States federal figures already shown on the reader can be described with their Treasury or USAspending source. That is not an endorsement by those agencies.

## Known limits that stay visible

They are release content, not defects to hide: incomplete prefixes, missing authorization, synthetic Harbor City, illustrative paper audit, instant-runoff withheld because it reveals anonymized rankings, and research that does not refine the implementation.
