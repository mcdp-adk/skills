---
name: pr-ready
description: Brings a pull request to a verified merge-ready state. Use when settling PR review threads or preparing a pull request for owner merge.
---

# PR Ready

Bring a pull request to a state where the owner can merge it in one step—or see every remaining blocker clearly—after evaluating each review comment from primary sources.

## Verify the live PR head

- **Push within scope**: Push accepted fixes to the pull request branch when authorized; when pushing exceeds authorized scope, keep verified local fixes ready and list the pending remote actions for approval.
- **Check mergeability and CI**: Confirm the live head commit has no merge conflicts and all required checks pass before resolving any fix thread.

## Settle every review thread

Execute each reply and resolution directly when authorized; otherwise stage the same per-thread replies and actions for approval:

- **Verified fix**: Reply with the pushed commit and passing-check evidence on the live head, then resolve the thread.
- **Falsified claim**: When primary sources objectively refute a human or bot comment, reply with that primary evidence and resolve the thread.
- **Judgment call or deferred scope**: When a comment involves a genuine trade-off, preference, or out-of-scope follow-up, reply with primary rationale and options, and leave the thread open for the owner.

## Report merge readiness

- **Surface status and blockers**: Summarize live-head checks, mergeability, resolved fixes, resolved false positives, open threads, and any remaining merge gates including required approvals or pending remote actions.
- **Wait to merge**: Hold merging until the pull request owner gives explicit approval.
