---
name: adopt-practices
description: Rebuilds fitting working practices from reference repositories for a target repository. Use when adopting or reshaping practices across repositories.
disable-model-invocation: true
---

# Adopt Practices

Rebuild only the working practices whose underlying need exists in the target repository, shaped around the target's actual surfaces rather than copied verbatim.

## Understand before copying

- **Read practices as evolved history**: Inspect reference repositories' practices alongside their commit history and decision records to uncover what problem each practice solved and what earlier thinking has since changed.
- **Separate immediate and future surfaces**: Distinguish repository-level practices needed from day one from practices tied to a toolchain, build, or workflow surface that does not yet exist in the target; defer absent-surface practices with the condition that brings them back into scope.
- **Align understanding first**: Restate in your own words what problems the reference practices solved, what has evolved, and what the target repository needs now, confirming shared understanding with the owner before designing.

## Design by enforcement boundary

- **Place each requirement at the earliest deciding boundary**: Settle adopted rules through repository configuration or structure first, deterministic checks second, and written principles only for open-ended judgment.
- **Keep mechanisms and prose cleanly separated**: Omit prose that merely repeats an enforced mechanical check, and replace weak proxy checks that falsely certify open-ended judgment with clear principles.
- **Start from upstream standards**: Build regulated artifacts from their canonical upstream standard or template, adapting minimally to the target rather than cloning downstream copies.

## Confirm, land, and verify honestly

- **Confirm before writing**: Present the adopted practices, their enforcement boundaries, and deferred items for owner confirmation before modifying target files or platform settings.
- **Land through active entry points**: Apply the confirmed files and settings and wire each mechanical check into the target repository's real execution path so normal work actually triggers it.
- **Verify runnable checks honestly**: Test every locally runnable check against both a real violation that is rejected and a conforming case that passes; mark adopted checks tied to remote events explicitly as pending their first live trigger rather than fabricating artificial proof.
