---
name: everything-cli
description: Locate Windows files and directories through Everything's filename and path index via es.exe. Use when a target path on Windows is unknown or lies outside the current working directory.
compatibility: Windows only. Requires the running official Everything desktop app and es.exe.
---

# Everything CLI

## Query workflow

- **Bounded lookup**: Start with `es.exe -n 20 -full-path-and-name <fragments...>` to cap output and print full paths; raise the limit or page with `-viewport-offset`, `-viewport-count`, and `-get-result-count` only when the task requires an exhaustive list.
- **Query syntax**: Pass separate fragments to match all of them together, and quote or escape fragments with spaces or special characters for the active shell.
- **Composable filters**: Combine `-p` for full-path clues, `/ad` for directories or `/a-d` for files, and `-path "<root>"` when a root is known; consult `es.exe -h` for other flags.
- **Targeted handoff**: Use returned paths and task context to select the target, then switch to standard local tools scoped strictly to that directory for inspection or content search.

## Safety and failure boundaries

- **Index-only queries**: Query indexed filenames and paths only; avoid `content:` and unindexed property lookups because reading file data can stall or hydrate cloud-only files.
- **Bounded fallback**: When `es.exe` is unavailable or Everything is not running, report that prerequisite and restrict local tools strictly to already known directories.
- **Miss handling**: Simplify or reformulate fragments first when a lookup misses; if the target remains unresolved or ambiguous, report the bounded queries tried and what exclusion, lag, or disambiguation gap blocks resolution.
- **Access scope**: Honor the active task's access boundaries even when the global index exposes wider host paths.
