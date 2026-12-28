# Agent Skills

**English** | [简体中文](README.zh-CN.md)

A focused collection of orthogonal [Agent Skills](https://agentskills.io) for coding agents. Install the whole set or pick individual skills by name.

## Install

Install with the [Vercel Labs `skills` CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add mcdp-adk/skills
```

List available skills or install a single skill:

```bash
npx skills add mcdp-adk/skills --list
npx skills add mcdp-adk/skills --skill doc-craft
```

## Skills

### Model-invoked

The model can invoke these skills when relevant; you can also invoke any of them by name.

| Skill | Purpose | Notes |
| --- | --- | --- |
| [`chinese-typography`](skills/chinese-typography/SKILL.md) | Unifies visible Chinese and mixed-script typography, punctuation, and CommonMark emphasis rendering. | Written in Chinese |
| [`doc-craft`](skills/doc-craft/SKILL.md) | Shapes the content, structure, and phrasing of durable human- or agent-facing documents. | — |
| [`everything-cli`](skills/everything-cli/SKILL.md) | Locates Windows files and directories through Everything's filename and path index via `es.exe`. | Windows only; requires running Everything app and `es.exe` |
| [`pr-ready`](skills/pr-ready/SKILL.md) | Verifies live-head checks, settles pull request review threads by verified outcome, and surfaces any remaining merge blockers. | — |
| [`repo-style-guide`](skills/repo-style-guide/SKILL.md) | Resolves repository conventions, templates, and fallback formats for issues, branches, commits, and PRs. | — |
| [`signal-over-authority`](skills/signal-over-authority/SKILL.md) | Evaluates feedback and prescriptive change requests against primary sources to act on verified facts. | — |

### User-invoked

Declared with `disable-model-invocation: true` so they add zero always-on context load and run only when invoked explicitly.

| Skill | Purpose |
| --- | --- |
| [`adopt-practices`](skills/adopt-practices/SKILL.md) | Rebuilds fitting working practices from reference repositories around a target repository's actual surfaces and enforcement boundaries. |
| [`anchor-review`](skills/anchor-review/SKILL.md) | Records key requirements and a fresh-context review gate in the main working file, or runs that review directly on current work. Use when a multi-session task has strict requirements that must survive compaction or needs an independent check. |
| [`take-it`](skills/take-it/SKILL.md) | Advances an agreed task autonomously in isolation up to the next point requiring a human decision or approval. |

## Repository layout

Active skills live in `skills/`; archived skills remain in `deprecated/` with `metadata.internal: true`.

## License

[MIT](LICENSE)
