# Rattle Libs (unofficial)

Small, standalone libraries for [Rattle](https://github.com/anthropics/rattle), with honest proof status.

> **Unofficial community project.** Not affiliated with, endorsed by, or supported by Anthropic.
> Rattle is a research preview and is not security audited. Nothing here is production ready.

## What we are trying to do

- Publish small libraries that do not depend on a web framework.
- State, for every library, what is **proved**, what is only **tested**, and what is **not claimed**.
- Keep proofs reproducible: each repository pins the toolchain it was checked with.

"Compiles" and "tests pass" are not "proved". In Rattle, a passing `--proved` build of a Rust-dialect crate establishes memory safety only. We say so in every README.

## Status

No libraries are published yet. This page will list them as they are released.

| Library | What it is | Proved | Tested | Not claimed |
|---|---|---|---|---|
| _coming soon_ | | | | |

## How each repository describes itself

Every library README has a status table with three columns: what is proved, what is tested, and what is not claimed. Every proof has a negative control, a false claim that the compiler rejects, so a passing proof means something.

## Other community projects

We are not the only ones working on this. Please look at their work too:

- [rattle-tools](https://github.com/rattle-tools): toolchain images, a package manager, editor support and libraries
- [jsl/cascabel](https://github.com/jsl/cascabel): a web framework with its own package manager, Shed

## Contributing and security

Issues and pull requests are welcome once the first repositories are up. Report security problems privately, as described in each repository's `SECURITY.md`.

Licensed under Apache-2.0 unless a repository says otherwise.
