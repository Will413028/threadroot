# 0004. Release candidates use a full integrity manifest and a successful-attempt receipt

- Status: Accepted
- Date: 2026-09-06

## Context

Threadroot can already reproduce its artifacts (see [0003](0003-hatchling-canonical-oci-release-builder.md)), but a candidate tree that had Python bytecode written into it during review still passed the existing co-located checksum gate. Separately, a ZIP directory member with a nonzero payload was skipped by a scanner yet rejected by the generic loader, showing that consumers interpreted archive validity differently.

## Options considered

### Candidate authority

- **A.** Require reviewers to use `python -B` and follow a no-write convention.
- **B.** Recursively `chmod` the candidate tree read-only.
- **C.** A full manifest plus a raw authority record kept outside the candidate.
- **D.** A full manifest, an external authority record, and a successful-attempt receipt created only after the builder exits 0.

### ZIP interpretation

- **E.** Each consumer keeps its own filtering and validity interpretation.
- **F.** Shared framing validates the structural invariants common to all members before any consumer filters.

## Decision

D1. The manifest covers every directory and file in the candidate except the manifest itself, with identity, membership, and content hash, and is checked against a fresh exact-commit Git archive.
D2. A raw authority record alone cannot prove success across shells. Only the shell success arm after a builder exit 0 may create the receipt, and the record and receipt must later be verified as a pair.
D3. All evidence and validation output produced after the build is written outside the candidate. Each authority boundary in the release procedure performs paired verification.
D4. Shared ZIP framing validates structure before any consumer skips members, and `ZipInfo.is_dir()` must imply `file_size == 0`.

## Rationale

- Reviewer hygiene and permissions are defense in depth; they cannot prove the candidate has not drifted.
- The receipt adds one artifact and one verification step, which is the minimum needed to carry "this attempt actually succeeded" across shells.
- External validation roots add local state to manage, but keep the candidate immutable as a content-addressed closure.
- Rejecting malformed archives in shared framing first prevents a scanner's zero findings from silently meaning the content was never inspected.

## Consequences

- Candidate authority is bound to the full tree, the exact commit, and a successful attempt.
- A missing, stale, or mismatched record or receipt fails closed.
- Consumer filtering never runs before the common archive structural validation.

## Revocation triggers

- A single unforgeable execution-attestation primitive can prove both the full candidate and the successful exit, replacing the record and receipt pair.
- The archive producer and all consumers move to a format with uniform structural validation; re-evaluate the ZIP framing invariant.

## Lessons

- Cross-shell release authority must bind the full candidate and a successful attempt; review hygiene is only defense in depth.
- Common structural invariants of an archive must be validated before consumer filtering.
