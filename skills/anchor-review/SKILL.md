---
name: anchor-review
description: Records key requirements and a fresh-context review gate in the main working file, or runs that review directly on current work. Use when a multi-session task has strict requirements that must survive compaction or needs an independent check.
disable-model-invocation: true
---

# Anchor Review

Keep task requirements intact across long or compacted sessions, and audit material outputs in a fresh context.

## Choose the mode

Follow an explicit user request first. When the request does not name a mode, choose by whether the main working file already holds the requirements and review gate.

- **Setup mode**: Run this when the user asks to create or update anchored constraints or the review gate, or when the main working file does not hold both yet.
- **Review mode**: Run this when the user asks to audit current work, or when the main working file already holds the requirements and review gate. Skip setup edits. Finish any requested work under the anchored rules. Run the review gate below against the anchor, when present, and current primary files before replying.

## Anchor requirements in setup mode

- **Target the real entry point**: Find the durable file that later turns and fresh sessions read first, such as an active map, design spec, or tracking document. When that file already exists, edit only that file during setup. Create a new anchor file only when none exists. When creating a new anchor, add a short pointer in the task's direct resumption file if one exists, or report that no automatic discovery path exists. Leave all other files untouched.
- **Distill active constraints**: Record non-negotiable constraints, decision boundaries, and workflow rules as short single-decision bullets. Update bullets in place when decisions change. Keep existing compliant text intact and leave chat transcripts out of the anchor.
- **Link authorities by pointer**: Keep existing compliance commitments intact. Point to governing repository files by repository-relative path and name active workflow skills instead of copying their text, embedding machine-local absolute paths, or linking back to this skill.

## Review gate

In setup mode, write `## Review gate` into the anchor as three short bullets covering trigger timing, isolated primary-source review, and verified stop. In review mode, run the isolated review and verified stop steps directly on current work.

- **Checkable trigger**: Run the review before finalizing any durable file edit, plan or map update, ticket closure, scope change, or completion claim, and after any user decision that alters an earlier premise.
- **Isolated primary-source review**: Dispatch a fresh-context subagent with zero inherited conversation history through the runtime's subagent or isolated-session tool; do not self-check in the main conversation. Pass readable paths to the anchor, active governing skills and rules, governing specs, and changed files so the reviewer reads raw files directly. Include the current request and verbatim recent user decisions or open human choices. Have the reviewer check for dropped constraints, stale open items, unpropagated premise changes, scope creep, and unmade human decisions treated as settled, then report concrete defects or zero defects. If the runtime cannot isolate context or the reviewer cannot read required primary files, report the review incomplete and name the blocker instead of claiming a pass.
- **Verified stop**: Treat reported findings as advisory leads and verify each against primary files. In a read-only audit, report verified findings and leave files untouched unless the user authorized fixes. When edits are in scope, fix every confirmed material defect and leave compliant work untouched. Confirm each fix against primary files or deterministic checks, then stop. Run at most one targeted re-review only when a fix introduces unverified risk.

In setup mode, confirm the anchor holds both safeguards and report its path briefly. In review mode, report verified findings, applied fixes, an incomplete-review blocker, or a clean pass briefly.
