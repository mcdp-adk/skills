---
name: take-it
description: Prepares, verifies, and reviews a change in isolation before presenting the finished candidate for final sign-off. Use when direction is agreed and the user hands off execution until the result is ready to approve.
disable-model-invocation: true
---

# Take It

Carry an agreed direction from discussion to a single, sign-off-ready candidate without pulling the user into intermediate iterations.

## Process

### 1. Stage in isolation

Prior agreement covers only the premises actually examined; if drafting overturns a premise or raises an unaligned decision, pause and re-align from primary sources first.

Prepare the change where it has no live effect until the user approves, so inspecting or discarding the candidate leaves live targets untouched. A native review surface that keeps live targets untouched until approved counts as isolated staging. Reshape the touched structure so the change fits as if it were always meant to be there.

### 2. Verify

Run the checks and validations that apply to the touched work and resolve every failure. Verify the candidate and any visual view work as the user will inspect them. Passing checks prove only what those checks test; they do not by themselves prove that the change fulfills the user's intent.

### 3. Review as a gate

Give a reviewer without this conversation's history the staged candidate alongside its primary inputs—the user's raw intent, authoritative sources, binding rules, and contract—to check both premise and execution directly.

Treat the review as an advisory sanity gate that catches blind spots, not as an authority to loop until zero findings:

- Fix findings that establish a genuine defect against the agreed intent, binding rules, or contract, and re-run the review only when a fix materially changes structure or contract.
- When a finding does not establish a genuine defect, clarify the missing context once or set it aside rather than spinning in review loops or distorting the design to appease the reviewer.

### 4. Present for sign-off

Once verification passes and the review gate is clear, open the full candidate in the clearest visual review surface outside chat rather than pasting full diffs into the conversation. In chat, give the user a concise, concrete summary of what changed and why, what is verified, and what remains unverified or traded off, then wait for approval before applying the change.
