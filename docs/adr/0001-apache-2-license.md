# 0001. Adopt Apache License 2.0 for the public repository

- Status: Accepted
- Date: 2026-09-02

## Context

Threadroot publishes a Python core, provider-neutral skills, templates, tests, documentation, and Claude Code and Codex manifests. A license had to be chosen before the public repository was bootstrapped. The goal was to allow personal and commercial adoption while making copyright and patent rights for future external contributions explicit.

This decision covers only content owned by the project in this repository. A user's vault, private or company skills, secrets, Git history, and other user-owned data are outside the license.

## Options considered

- **A. Apache License 2.0 (chosen).** Permissive; explicit copyright grant, contributor patent grant, patent litigation termination, and redistribution and notice obligations.
- **B. MIT License.** Shortest text and lowest adoption and compliance cost, but no explicit contributor patent grant.
- **C. Mozilla Public License 2.0.** File-level copyleft; combines with other licenses, but distributed modifications to covered files must be published as source.

## Decision

Code, skills, templates, tests, documentation, and manifests owned by the project use **Apache License 2.0** (SPDX identifier `Apache-2.0`). Third-party material keeps its original license and attribution. Apache-2.0 grants no right to use the Threadroot name, logo, or other trademarks.

## Rationale

Apache-2.0 carries more compliance obligations than MIT (modified-file and notice requirements) and a longer text, so bootstrap and downstream redistribution need more careful attribution handling. Threadroot accepts that cost in exchange for an explicit contributor patent grant and patent litigation termination, which suit a long-lived developer tool that expects outside contributions.

MIT is not rejected because it forbids commercial use, but because it lacks an equivalent explicit patent clause. MPL-2.0 is not chosen because v0 prioritizes low licensing friction for developers integrating Threadroot into private or commercial workflows, rather than requiring distributors to publish modifications to covered files.

## Consequences

- The repository and release artifacts clearly state `Apache-2.0`, so users and contributors read their rights and obligations from one official text.
- Threadroot can be forked, modified, redistributed, and embedded in commercial tools while keeping Apache-2.0 notices and patent protections.
- The repository license does not change the ownership or license of any user-owned vault content.

## Invariants

- The Apache-2.0 text is not modified and no custom license variant is created; exceptions are expressed as clear per-file notices and third-party attribution.
- The Threadroot license is never described as covering a user's vault, private data, or trademarks.

## Revocation triggers

- A core dependency, distribution channel, or partnership requirement becomes materially incompatible with Apache-2.0.
- Product strategy needs dual licensing, a source-available offering, or another rights arrangement. Re-evaluate and supersede this ADR with a new one.

## References

- [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- [MIT License (OSI)](https://opensource.org/license/mit)
- [MPL 2.0 FAQ (Mozilla)](https://www.mozilla.org/en-US/MPL/2.0/FAQ/)
