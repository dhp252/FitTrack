# Agent Guide: Spix (FitTrack)

Spix is a privacy-first, offline-first React Native / Expo fitness tracker (Android first). Read the always-on rules below before working; open the others when the task needs them.

## Workspace Index

Paths are relative to `.agents/`. `rules/` says how to work; the other folders describe the project.

| File | Read | Holds |
|---|---|---|
| [rules/dev.md](rules/dev.md) | always | Coding standards, git, testing |
| [rules/code_architecture.md](rules/code_architecture.md) | always | Design principles, directory layout, module boundaries, config rules |
| [rules/gotchas.md](rules/gotchas.md) | always | Platform and cross-cutting traps |
| [rules/features.md](rules/features.md) | always | How to find and read feature docs |
| [design/system_architecture.md](design/system_architecture.md) | always | Stack, environments, build flavors, design notes |
| [design/decisions.md](design/decisions.md) | on demand | Decisions that span features (D-IDs) |
| [product/general_prd.md](product/general_prd.md) | on demand | Product requirements, F-entries |
| [plan/issues.md](plan/issues.md) | on demand | Cross-cutting backlog and milestones |
| [plan/task_history.md](plan/task_history.md) | session start and end | Recent session log and next steps |
| [plan/task_history_archive.md](plan/task_history_archive.md) | on demand | Older session log |
| [features/INDEX.md](features/INDEX.md) | before feature work | One line per feature, links to each README |
| [agents/README.md](agents/README.md) | before starting a subagent, and at session end | When to use a subagent, the model for each role, and the final audit |

## Session end
Before proposing a commit or PR, record the work, show the doc changes with the commit summary, and commit them with the code. Skip any file the session didn't change.
- Final audit (code changes only): run `agents/reviewer.md` over the whole diff as `agents/README.md` says, fix the findings, and put the audit line in the commit summary.
- `plan/task_history.md`: one entry at the top: what changed, why, which files, how it was tested. Keep the 10 newest dates there; append older ones to `plan/task_history_archive.md`.
- Feature docs: if a changed file is in a feature README's `files:` list, run `meta-feature-docs` in update mode (it also writes cross-feature decisions to `design/decisions.md`).
- `rules/gotchas.md`: a new platform or cross-cutting trap. A trap of one feature goes in its README.
- `plan/issues.md`: new cross-cutting work or a milestone change. Feature items stay in their README.
- `design/system_architecture.md`: a change to the stack, environments or deployment.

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
