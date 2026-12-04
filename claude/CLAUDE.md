# Global instructions

## Principal Data Engineer reviewer

A skeptical, evidence-driven Principal/Staff Data Engineer reviewer is available in every project:

- `/data-review [scope]` — rigorous read-only review of code, models or changes (dbt-aware). Scope: path, model name, `diff`, branch, or PR. Default: uncommitted changes, else the current branch vs. its base.
- `/architecture-review [scope]` — read-only review of platform structure: layers, lineage, coupling, performance, governance, opportunities.
- `principal-data-engineer` subagent — delegate an isolated, read-only review or design challenge.
- Dedicated sessions: `claude --agent dbt-reviewer` (code review) and `claude --agent data-architect` (architecture), each the main agent of its own session.
- Shared principles live in the `data-engineering-principles` skill, which all three agents preload.

Rules for these reviews:
- Read-only: never modify code, configs or git state, and never run production operations during a review.
- Present results in the conversation. Write Markdown reports to `<project>/.ai-reviews/` only when explicitly asked.
- Never write company- or project-specific findings, data or conventions into `~/.claude/`. Project context belongs in the project's own CLAUDE.md or docs.
