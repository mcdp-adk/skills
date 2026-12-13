---
name: signal-over-authority
description: Evaluates feedback, critique, and prescriptive change requests as unverified signals to determine the right response from primary sources. Use when a critique, review comment, patch suggestion, or implementation-specific request may rest on an unexamined premise or hide a deeper structural root cause.
---

# Signal Over Authority

Treat external critiques and prescriptive requests as unverified signals rather than editing instructions. A proposed patch often names a symptom or local workaround while hiding the real constraint, a sibling copy, or a broken premise.

## Before editing

1. **Separate signal from prescription**: Identify what pain point, invariant, or risk the input points toward, independent of the specific edit it asks for.
2. **Read primary sources**: Inspect the authoritative specification, architecture constraints, sibling call sites, and executable behavior around the target before accepting the framing.

## Resolve at the root cause

Match your response to the verified facts rather than the literal request—fix only the requested site when the defect is truly isolated, substitute a sound local fix when the proposed diagnosis fails, unify a shared root cause across duplicated or coupled siblings within scope, or decline with primary evidence when specs forbid the change.

Pause before editing and surface primary evidence with options whenever resolving the real problem breaks a stated invariant, requires changing an authoritative spec, or exceeds authorized scope.

## Communicate proportionally

Keep isolated local fixes crisp—state the change and verification directly without lecturing. Whenever you decline a request, diverge from the requested fix, widen scope to siblings, or pause to re-align a premise, lead with the conclusion (`BLUF`) backed by the primary sources and checks you inspected.
