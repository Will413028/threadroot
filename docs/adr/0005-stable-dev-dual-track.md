# 0005. Use a stable and a development track for daily use and development

- Status: Accepted
- Date: 2026-09-07

## Context

Threadroot v0.1.0 is public (release commit `e8dfa074c0a9306dc93a95471283149730b0986c`). The next phase validates the daily workflow against a real second-brain vault while the public CLI and skills keep changing.

If daily sessions read the development worktree directly, half-finished changes can affect real work. If every change had to be formally released first, iteration would be too slow.

## Options considered

- **A. Stable and development-candidate tracks in parallel (chosen).** Daily use is pinned to a fixed version; development uses a separate worktree, venv, host config and cache, and candidate snapshot.
- **B. Daily sessions use the development worktree directly.** Simple to switch, but source drift and half-finished changes reach real work.
- **C. Release formally before using any change.** Easiest to trace versions, but feedback is limited by the release process.

## Decision

Adopt A. The real vault stays in place; daily use is pinned to a fixed version; a candidate version is loaded only in a new session via an explicit path. The CLI and the public skills must come from the same commit. Private skills and instructions keep their original source and are verified one by one before deciding whether the public versions take them over.

## Rationale

Compared with B, A isolates half-finished changes in the development environment and lowers the chance that sessions and vault writes interfere. Compared with C, A lets users get real feedback without publishing every small change. The cost is keeping several venvs, host caches, and candidate inventories locally, and being able to tell which version a session uses. B is rejected because rollback can only switch tool versions and cannot undo vault content already written. C is rejected because release correctness and daily iteration run on different cycles.

## Consequences

- An existing second-brain keeps working normally.
- A new session can explicitly choose stable or candidate.
- The CLI, skills, and host config and cache do not mix versions.
- At least one full cycle is completed: change, synthetic verification, real workflow, return to stable.
- The next product fix is decided by two weeks of real use, not by first adding an updater, migration, or background sync.

## Invariants

- The real vault is the single source of truth and is never copied into the public repository.
- No vault target is modified by two writers at once.
- Rolling back a tool version does not undo Markdown already written.
- An update affects only later new sessions; fixed paths used by older sessions are kept until they finish.

## Revocation triggers

- A candidate is found to overwrite, lose, or misread existing vault content: stop real-vault dogfooding immediately.
- Skills with the same name cannot be attributed to a single triggering source: pause adopting the public version of that workflow.
- A pinned version still drifts because of host cache or a live symlink: re-evaluate the dual-track design.
