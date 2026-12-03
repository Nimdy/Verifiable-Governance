# Licensing recommendation

No license is applied. Do not copy `release/pending-apache-2.0/LICENSE` into place until the owner says so. The file there is the unmodified Apache License, Version 2.0. Product limits in SECURITY.md are not field-of-use terms.

## Recommendation

Use **Apache License 2.0** for both application repositories and for this entry point, with a `NOTICE` that states the election prohibition, the shared-host limit, the fiscal authorization gap, and that formal models do not prove the implementations.

**MIT** is the alternative if the owner wants the shorter text and will keep the same `NOTICE` beside it.

Use the same license on all three repositories. A split license forces every contributor to guess.

Do not license the code under Creative Commons.

## Before the file is added

- Inventory direct and transitive dependency licenses.
- Keep MIT and Apache notices for `@noble`, React, `pg`, TypeScript, Vite, and Tailwind.
- Confirm Rust crate metadata, which is currently `UNLICENSED`.
- Confirm that dumps, keys, and the observer bundle are gitignored and absent from the publication commit.
- Decide whether "ZeroBandwidth" is a trademark the owner wants reserved. A license can withhold trademark even when it grants copyright.

The application copies of this advice are `docs/LICENSING.md` in each repository.
