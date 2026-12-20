# 0002. Create new vault files with exclusive claim, verify, native edit

- Status: Accepted
- Date: 2026-09-05

## Context

Threadroot's shared skills create a new vault file when a daily note, project page, decision, or weekly review does not exist yet. The action spans the deterministic CLI, different agent hosts, and a user-owned vault. Checking that a file is absent and then handing off to an ordinary host write cannot guarantee that only one of two cooperating sessions gets to create it, and it cannot prove that a later semantic edit targets the session's own reservation.

## Options considered

- **A. Exclusive `claim`, then identity, empty, and regular-file verification, then native edit (chosen).** The CLI creates exactly one zero-byte regular file. The host re-confirms file identity, empty content, and regular-file type before filling it with its native semantic edit.
- **B. Check absence, then an ordinary native write.** Shorter, with one fewer CLI round trip, but a race window exists between check and write, and an empty file created by another session can be mistaken for the session's own target.
- **C. The deterministic CLI receives and writes the note content.** Centralizes creation and writing, but moves private note bytes into the deterministic core and blurs the trust boundary between the CLI and host semantic editing.

## Decision

Every shared skill that can create a missing vault file (`recording`, `daily-wrap-up`, `weekly-review`, `decision-log`, `project-kickoff`) uses option A:

1. Preview a single `create_file` plan with `threadroot claim`.
2. Explicitly apply the claim inside an authorized workflow.
3. The host verifies the target is still the same file identity, zero bytes, and a regular file.
4. Only then does the host write semantic Markdown with its native edit.

A claim must pass lexical and resolved path containment, a single configured content root, exclusion of `.second-brain` and `secrets`, and an existing-safe-parent check. It must not create parents, update the default pointer, or accept note content. A failed claim, failed verification, failed content edit, or any partial state stops the workflow and leaves the reservation or file visible: no deletion, no rollback, no fallback to the existing-file workflow. A host that lacks claim or exclusive-create capability also stops and must not fall back to option B.

Existing files keep read, draft, re-read, stop on drift, native edit. This ADR governs only new-file creation.

## Rationale

Option A separates who gets the right to create the file from who owns the semantic content. The CLI provides an exclusive-create primitive that can be re-verified the same way on every host, and the host keeps the minimum necessary read and write access to private Markdown. Option B's absence check is not a reservation and cannot prove ownership. Option C widens the data exposure of the deterministic core, against the provider-neutral, user-owned-vault boundary.

## Trade-offs

- One more CLI preview and apply step plus verification, so workflows are longer and hosts must support the claim contract.
- The reservation is a visible zero-byte file. A later failure leaves partial state that the user must inspect or clean up from the report.
- This is a safety contract for cooperating sessions and ordinary filesystem failures. It is not a transaction across the CLI and host semantic edits, and it does not defend against a privileged process that maliciously swaps a filesystem entry after the checks.

## Consequences

- New-file creation never overwrites existing bytes, and a competing session does not treat another session's empty reservation as its own.
- Claude Code, Codex, and other supported hosts share one claim and verification contract; semantic content is still written by each host's native edit.
- A cross-host structural contract gate can verify expected writes, forbidden paths, file and directory identity, and structural results without comparing prose.

## Invariants

- `claim` only ever creates one empty regular file and neither accepts nor outputs note content.
- Without exclusive-claim and same-identity verification evidence for a new file, the workflow must stop.
- Unsafe-path and I/O error categories from path, pointer, config, doctor, and contract verification are never flattened into one success or fallback.

## Revocation triggers

- A supported host cannot reliably provide exclusive create or same-identity verification, and no equivalent safe primitive exists.
- Real adoption shows a single-file reservation cannot handle needed cross-file consistency, or the private-content boundary needs redesign.
