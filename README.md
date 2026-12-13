# Agent Skills

**English** | [简体中文](README.zh-CN.md)

A small collection of [Agent Skills](https://agentskills.io) for coding agents. Choose the skills that fit your work and install them individually or together.

## Install

Requires Node.js 22.20 or newer. Install with the [Vercel Labs `skills` CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add mcdp-adk/skills
```

Follow the prompts to choose your skills, or specify one with `--skill`:

```bash
npx skills add mcdp-adk/skills --skill repo-style-guide
```

Active skills live in `skills/`; archived skills are retained in `deprecated/` with `metadata.internal: true`.

## Available skills

| Skill | What it does |
| --- | --- |
| [`chinese-typography`](skills/chinese-typography/SKILL.md) | Standardizes spacing and punctuation when writing or editing Chinese and mixed Chinese-English text. |
| [`design-md`](skills/design-md/SKILL.md) | Applies a project's DESIGN.md to UI work, and creates, updates, and validates it in Google's open DESIGN.md format. |
| [`doc-craft`](skills/doc-craft/SKILL.md) | Shapes the content, structure, and phrasing of durable human- and agent-facing documents. |
| [`everything-cli`](skills/everything-cli/SKILL.md) | Finds files, directories, and projects on Windows when their location is unknown. |
| [`migrate-practices`](skills/migrate-practices/SKILL.md) | Rebuilds the working practices of reference repositories in a target repository. |
| [`pr-handoff`](skills/pr-handoff/SKILL.md) | Manages pull request thread state, live-head verification, and owner handoff after review feedback is evaluated. |
| [`repo-style-guide`](skills/repo-style-guide/SKILL.md) | Applies project templates, conventions, and fallback formats for branches, commits, pull requests, and issues. |
| [`signal-over-authority`](skills/signal-over-authority/SKILL.md) | Evaluates feedback, critique, and prescriptive requests as unverified signals to determine the right response from primary sources. |
| [`take-it`](skills/take-it/SKILL.md) | Prepares, verifies, and reviews a change in isolation before presenting the finished candidate for final sign-off. |

Additional requirements:

- **design-md**: Validation runs `@google/design.md` through npx.
- **everything-cli**: Install Everything and ES (`es.exe`), and keep Everything running.

## License

[MIT](LICENSE)
