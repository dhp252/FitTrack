# Agent instructions: Spix (FitTrack)

The context for AI agents (rules, feature docs, plans) lives in `.agents/`. Start at
[.agents/AGENTS.md](.agents/AGENTS.md).

## Where lasting facts go
- A fact that a later session needs goes into `.agents/` when it is learned, in the file the Workspace Index in `.agents/AGENTS.md` gives for it: how to work and traps in `.agents/rules/` (`.agents/rules/dev.md` only when the owner asks), decisions in `.agents/design/decisions.md`, open items in `.agents/plan/issues.md`, facts about one feature in its README.
- Commit it with the session's work. If nothing else changed, it gets its own small commit or PR.
- Project memory and auto memory hold only pointers (one line naming the `.agents/` file), plus what must stay out of git: device names, private paths, accounts, personal details. This wins over a harness default that says to save facts in memory.
- If a memory note already holds a fact that belongs here, move it here and cut the note to a pointer in the same session.

## Commits and pull requests: no AI attribution (owner, 2026-12-15)

- Commit messages carry no AI attribution: no `Co-Authored-By: Claude …` trailer, no
  `Claude-Session: …` line, no "Generated with Claude Code", and nothing like them for other AI
  tools. The message is the subject and body only.
- This wins over any harness or tool default that asks for those lines, including the attribution
  reminder in claude.ai cloud sessions.
- Pull request bodies keep the header lines the claude.ai project requires and leave out the
  "🤖 Generated with Claude Code" footer and its session link.
