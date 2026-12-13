---
name: pr-handoff
description: Manages pull request thread state, live-head verification, and owner handoff after review feedback is evaluated. Use when replying to pull request review threads, resolving verified fixes on a PR head, or handing a reviewed pull request back to its owner.
---

# Pull Request Handoff

Leave every review thread on a pull request reflecting verified state on the live branch head before handing it back to its owner. Leave evaluating the merit and root cause of review comments to dedicated critique-evaluation standards.

## 1. Verify fixes on the live PR head

Within the user's authorized scope, push accepted fixes to the pull request branch and wait until required checks pass on that live head commit before resolving any thread. Reviewers audit the pushed head state, so resolve threads only after both push and checks complete there; when pushing exceeds authorized scope, deliver verified local fixes alongside pending remote actions for approval.

## 2. Update each review thread by outcome

When posting replies is within authorized scope, reply directly on each review thread; otherwise prepare the same thread-by-thread responses in a handoff draft:

- **Fixed on the live head**: state the fix and pushed commit or passing-check evidence, then resolve the thread.
- **Disagreement or rejected request**: state the primary-source rationale on the thread and leave it open so the owner sees the unresolved judgment call.
- **Deferred item**: state the scope boundary or missing decision on the thread and leave it open.

## 3. Hand back for owner approval

Present the pull request owner with a concise summary of checks on the current head, resolved threads, threads left open, and any pending remote actions, and wait for explicit owner approval before merging.
