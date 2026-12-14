---
name: repo-style-guide
description: Resolves repository conventions, templates, and fallback formats for issues, branches, commits, and PRs. Use when naming a branch, writing a commit message, or opening an issue or PR.
---

# Repository Style Guide

Apply the highest-precedence layer that defines each field, falling through only on what remains open.

## Precedence

1. **Task instructions**: Follow explicit user instructions for the current task first.
2. **Repository rules and templates**: Inspect written rules, matching templates, and enforced checks or tooling config before drafting, keeping any selected template whole on every field it defines.
3. **Workflow formats**: Apply an invoked workflow's own format to fields not governed by a repository rule or template, or wherever the repository permits it.
4. **Consistent commit history**: Where commit style remains unspecified, match recent non-merge commits on the default branch only when they show a clear, consistent convention across type, scope, emoji, and casing rather than sparse or mixed history.
5. **Fallback profile**: Apply the profile below on every point left open above.

## Fallback profile

- **Type**: Use Conventional Commits 1.0.0 syntax with the closed `@commitlint/config-conventional` type set; when multiple types apply, pick the first in this priority order: `revert`, `fix`, `perf`, `feat`, `refactor`, `style`, `test`, `docs`, `build`, `ci`, `chore`.
- **Behavior scope**: Treat any shipped deliverable—not executable code alone—as having behavior when choosing a commit type.
- **Issue title**: Write one sentence-case line with no trailing period, stating the faulty behavior for defects or the requested outcome otherwise.
- **Branch**: Format as `type/topic`, using the branch's overall type and a two-to-four-word lowercase ASCII kebab-case topic.
- **Commit message**: Write one line in `type: subject` format—or `type!: subject` for breaking changes—with no scope, a lowercase imperative subject, no trailing period, and at most 72 characters total.
- **Commit scope and exceptions**: Put rationale in the PR and split multi-concern changes into separate commits rather than adding a commit body; leave Git-generated commit subjects intact.
- **PR title**: Match the single-line commit format for the PR's whole change, reusing the commit line verbatim for a single-commit PR.
