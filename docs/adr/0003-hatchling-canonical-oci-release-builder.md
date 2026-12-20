# 0003. Build release artifacts with Hatchling and a canonical OCI builder

- Status: Accepted
- Date: 2026-09-05

## Context

A v0.1.0 preflight built the same commit twice. The wheel, Claude ZIP, and Codex ZIP were byte-identical, but the Setuptools sdist differed in its gzip header and tar/PAX mtime even though member names, order, and file bytes matched. `SOURCE_DATE_EPOCH` and source-file mtime normalization cannot control all metadata a backend emits, so this release path could not honestly be called reproducible.

## Options considered

- **A. Hatchling, an explicit `pyproject.toml` allowlist, and a canonical OCI builder (chosen).** Removes the nondeterminism at the PEP 517 backend boundary and pins the single environment that produces release bytes.
- **B. Post-build canonicalizer.** Rewrites the built sdist so one path yields identical bytes.
- **C. Custom Setuptools `sdist` command.** Stays on Setuptools but takes over timestamp and archive behavior.
- **D. Weaken the byte-identity gate.** Verify only content or metadata equivalence.

## Decision

- **D1.** Python distributions are built with Hatchling. `pyproject.toml` is the only packaging selection authority; `MANIFEST.in` and `[tool.setuptools]` are removed.
- **D2.** Release bytes come only from a digest-pinned `linux/amd64` OCI builder with a fixed Python patch version, a fully hash-locked build toolchain, fixed locale, timezone, umask, and `SOURCE_DATE_EPOCH`. The artifact-build phase runs without network and with PEP 517 isolation disabled.
- **D3.** From one verified commit, make two independent `git archive` exports, build the wheel, sdist, Claude ZIP, and Codex ZIP from each, and compare them byte for byte. The selected sdist must also rebuild a byte-identical wheel offline.
- **D4.** The compatibility matrix keeps verifying Python 3.11 to 3.14 on macOS and Linux, but its outputs are never release assets.
- **D5.** Candidate bytes that pass are promoted unchanged: no post-processing, no rebuild. The tag binds to one green remote `main` commit, and `main` is briefly frozen between binding and publication.

## Rationale

- **D1.** Hatchling fixes the component that actually owns the Python archive metadata instead of patching its output. Compared with B, the cost is a backend migration, but Threadroot does not have to maintain tar, PAX, and gzip canonicalization long term.
- **D2 to D4.** The canonical builder answers "can the official bytes be reproduced"; the compatibility matrix answers "does it work in user environments". Keeping them separate costs one more image and lock to maintain, and buys an auditable perimeter without claiming every platform produces identical bytes.
- **D3, D5.** C is rejected because a custom Setuptools API and bootstrap behavior would become technical debt outside the product. D is rejected because relaxing the gate only hides nondeterminism. Two independent exports and unchanged promotion keep verification aimed at the bytes actually published.

## Consequences

The four v0.1.0 artifacts are byte-identical when rebuilt from the same commit in the canonical environment. The sdist is safe, explicit in content, and can rebuild the official wheel offline. Supported platforms are still validated by the independent compatibility CI.

## Invariants

- Runtime dependencies stay empty; Hatchling and OCI tooling belong only to the maintainer build environment.
- A release artifact is never produced from an untracked working tree, a different commit, a network-resolved toolchain, or post-build mutation.
- Any artifact mismatch between the two builds, sdist replay mismatch, privacy finding, or `main` binding drift blocks release.

## Revocation triggers

- Hatchling cannot stably reproduce the wheel and sdist under the package semantics Threadroot needs.
- The canonical OCI builder cannot run safely in supported CI or maintainer environments, or supply-chain requirements escalate to signing or provenance attestation.
- A future artifact type needs a native builder that conflicts with this decision. Write a new ADR; do not quietly relax the existing gate.

## Lessons

- If a reproducibility failure comes from builder-owned metadata, fix or replace the builder first; do not make post-build archive rewriting the default.
- Keep the compatibility matrix and the canonical release builder separate: the former proves usability, the latter proves the released bytes are reproducible.
