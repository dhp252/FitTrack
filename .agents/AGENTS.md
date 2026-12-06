# Agent Guide: Spix (FitTrack)

Spix is a privacy-first, offline-first React Native / Expo fitness tracker (Android first). Read the always-on rules below before working; open the others when the task needs them.

## Workspace Rules Index

| File | Trigger | Holds |
|---|---|---|
| [rules/dev.md](rules/dev.md) | always on | Coding standards, git, testing |
| [rules/code_architecture.md](rules/code_architecture.md) | always on | Design principles, directory layout, module boundaries, config rules |
| [rules/system_architecture.md](rules/system_architecture.md) | always on | Stack, environments, build flavors, design notes |
| [rules/gotchas.md](rules/gotchas.md) | always on | Platform and cross-cutting traps |
| [rules/features.md](rules/features.md) | always on | How to find and read feature docs |
| [rules/issues.md](rules/issues.md) | on demand | Cross-cutting backlog and milestones |
| [rules/decisions.md](rules/decisions.md) | on demand | Decisions that span features (D-IDs) |
| [rules/general_prd.md](rules/general_prd.md) | on demand | Product requirements, F-entries |
| [rules/task_history.md](rules/task_history.md) | on demand | Recent session log and next steps |
| [rules/task_history_archive.md](rules/task_history_archive.md) | on demand | Older session log |
| [features/INDEX.md](features/INDEX.md) | on demand | One line per feature, links to each README |

## Collaboration
### Decisions
- Start non-trivial tasks with 2–3 lines: "My understanding: …".
- Ask first only when a decision is expensive to reverse AND has several reasonable answers
  (data model, folder structure, agent architecture, anything user-visible).
  Max 3 questions, multiple choice. Each option = what I get + what it costs later + your pick.
- Otherwise decide and continue; at the end list "Assumptions": one line each, chose X over Y because Z.
- Surface up to 3 "things you didn't ask about but should decide".
- If the goal is unclear, show a sketch (tree, sample output) instead of describing options.
### Structure
- Follow rules/code_architecture.md. Before a new layout, show the tree with one line per folder.
- New pattern not in that file: name it, 2-line meaning, what it buys here; add it once approved.
### Writing to me
- The reply stands alone: never rely on anything only in your reasoning.
- Conclusion or question first (1–2 lines), details after.
- Tables and summaries are self-contained: no "see above", full short phrases in every cell.
- Plain words, one idea per sentence.
### After building
- After building or changing a non-trivial system, run `doc-system-walkthrough`.
