# Agent Skills

[English](README.md) | **简体中文**

一组职责正交、面向编程助手的 [Agent Skills](https://agentskills.io)。可整组安装，也可按名称单独挑选。

## 安装

使用 [Vercel Labs `skills` CLI](https://github.com/vercel-labs/skills) 安装：

```bash
npx skills add mcdp-adk/skills
```

查看全部可用技能或单独安装某一项：

```bash
npx skills add mcdp-adk/skills --list
npx skills add mcdp-adk/skills --skill doc-craft
```

## 技能一览

### 模型可自主调用

模型可在任务相关时自主调用，也可按名称手动调用。

| 技能 | 用途 | 备注 |
| --- | --- | --- |
| [`chinese-typography`](skills/chinese-typography/SKILL.md) | 统一中文及中西文混排的可见文字排版、标点与 CommonMark 强调渲染。 | 中文编写 |
| [`doc-craft`](skills/doc-craft/SKILL.md) | 塑造面向人类或代理的长期留存文档的内容、结构与表述。 | — |
| [`everything-cli`](skills/everything-cli/SKILL.md) | 在 Windows 上通过 `es.exe` 检索 Everything 的文件名与路径索引。 | 仅限 Windows，需运行 Everything 桌面端与 `es.exe` |
| [`pr-ready`](skills/pr-ready/SKILL.md) | 核验 PR 最新提交状态、按一手结果收口评审线程，并明确列出阻碍合并的剩余事项。 | — |
| [`repo-style-guide`](skills/repo-style-guide/SKILL.md) | 解析仓库约定、模板与兜底格式，统一 issue、分支、提交信息与 PR 规范。 | — |
| [`signal-over-authority`](skills/signal-over-authority/SKILL.md) | 将反馈与指定修改请求视为待核查信号，依据一手事实决定处置方式。 | — |

### 仅手动调用

声明了 `disable-model-invocation: true`，不占用常驻上下文，仅在显式调用时加载。

| 技能 | 用途 |
| --- | --- |
| [`adopt-practices`](skills/adopt-practices/SKILL.md) | 结合参考仓库的演进历史与目标仓库的真实载体，按恰当的约束边界重建适配的工作实践。 |
| [`anchor-review`](skills/anchor-review/SKILL.md) | 将关键要求与独立上下文审查规则写入主要工作文件，或直接对当前工作执行该审查。在多会话任务需要确保严格要求在上下文压缩后仍然有效，或需要独立核查产出时使用。 |
| [`take-it`](skills/take-it/SKILL.md) | 在不改动活目标的前提下自主推进已对齐任务，直至遇到需要人类决策或审批的边界。 |

## 目录结构

活跃技能存放在 `skills/`；归档技能保留在 `deprecated/`，并标记 `metadata.internal: true`。

## 许可证

[MIT](LICENSE)
