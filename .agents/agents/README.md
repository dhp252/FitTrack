# Agents

How this repo uses subagents. Each role has one file next to this one.

## When to use a subagent

- Use one when the work splits into independent parts, or when a step needs a fresh read that has not seen your reasoning.
- Keep small jobs in the main session: a few tool calls, or a lookup whose target you already know.

## Roles in this repo

| Role | Minimum model | Use it for |
|---|---|---|
| `finder` | Haiku | Read-only lookups: where something lives, what a plan or doc says |
| `implementer` | Sonnet | One scoped change with tests |
| `reviewer` | Opus; high effort | The final audit (below), on every code change |
| `ui-reviewer` | Opus; high effort | A change that touches a screen: states, design specs, accessibility |
| `security-reviewer` | Opus; high effort | A change that touches login, permissions, personal data, secrets, a network call or LLM input |

All seven role files are in the `meta-agents-scaffolding` skill (`templates/agents/`). When a task needs a role that is not in this folder, copy its file here, add its row above, and tell the user.

## Choosing the model

- The model in a role file is a minimum. Never run a role below it.
- The order, weakest to strongest: Haiku, Sonnet, Opus, Fable.
- Go one level up when the change spans several modules, has tricky logic (concurrency, money, security, data migration), or a first attempt failed.
- Fable is paused for reviews (owner, 2026-12-28, temporary): the reviewer roles run on Opus, also when the line above says one level up. To undo, when the owner says so: `reviewer` and `security-reviewer` go back to "Fable, else Opus" in the table and in their role files, and this line goes.
- The reviewer roles always run at high effort, never medium.
- In your summary, say which model each agent ran on.

## Briefing and running

- To run a role, start a general-purpose agent with the role's model and effort, and tell it to follow the role file. Role files stay in `.agents/agents/`, never in `.claude/`.
- Every brief gives: the goal, the files the agent owns, the files it must not touch, what is already ruled out, and the report format.
- Agents that run at the same time own separate files.
- Agents report back short: paths, results, open questions. The main session merges the results and writes the Session end docs itself.

## Final audit

- When: at Session end, before proposing a commit or PR, in every session that changed code. A session that changed only docs skips it.
- How: run `reviewer` over the whole diff. Fix what it finds, then run it once more. Anything still open goes to the user.
- Before it, if this repo has the role: run `ui-reviewer` when the change touches a screen, and `security-reviewer` when it touches login, permissions, personal data, secrets, a network call or LLM input.
- Every commit summary carries one audit line:
  - `Audit: reviewer on <model>, <n> findings, <n> fixed, <n> open` (add `ui-reviewer` and `security-reviewer` the same way when they ran)
  - or `Audit: not run, <reason>` (docs only, or no subagents in this harness).
