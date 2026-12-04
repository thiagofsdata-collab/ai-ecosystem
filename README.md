# ai-ecosystem

Personal AI resources and development environment: reusable Claude Code agents, skills and global instructions.

## Contents

```
claude/
├── CLAUDE.md                              # global instructions (→ ~/.claude/CLAUDE.md)
├── agents/                                # user-level agents (→ ~/.claude/agents/)
│   ├── dbt-reviewer.md                    # Principal Data Engineer: SQL/dbt code review
│   ├── data-architect.md                  # Principal/Staff Data Architect: system-level analysis
│   └── principal-data-engineer.md         # generalist reviewer, delegated as a subagent
└── skills/                                # user-level skills (→ ~/.claude/skills/)
    ├── data-engineering-principles/       # shared principles, preloaded by all three agents (hidden)
    ├── data-review/                       # /data-review: read-only code review procedure
    └── architecture-review/               # /architecture-review: read-only architecture review procedure
```

All agents are **read-only**: Write and Edit are disallowed, and Bash is for inspection only. They hold only generic engineering principles. Keep project- or company-specific context in each project's own `CLAUDE.md` and docs, never here.

## Install

These commands copy into your Claude Code user directory. Merge `CLAUDE.md` by hand if you already have one.

**PowerShell**
```powershell
$dst = "$HOME\.claude"
New-Item -ItemType Directory -Force "$dst\agents", "$dst\skills" | Out-Null
Copy-Item claude\agents\*.md "$dst\agents\"
Copy-Item claude\skills\* "$dst\skills\" -Recurse -Force
if (-not (Test-Path "$dst\CLAUDE.md")) { Copy-Item claude\CLAUDE.md "$dst\" }
```

**bash**
```bash
mkdir -p ~/.claude/agents ~/.claude/skills
cp claude/agents/*.md ~/.claude/agents/
cp -r claude/skills/* ~/.claude/skills/
[ -f ~/.claude/CLAUDE.md ] || cp claude/CLAUDE.md ~/.claude/
```

## Usage

Run each specialist as the main agent of its own session, for example in two terminal tabs inside the same repository:

```bash
claude --agent dbt-reviewer -n dbt-reviewer
claude --agent data-architect -n data-architect
```

From any normal session:
- `/data-review [path | model | diff | branch | PR#] [--report]`
- `/architecture-review [path | domain | layer] [--report]`
- "use the principal-data-engineer agent to …" delegates to the generalist subagent.

## Notes

- When an agent runs as the main agent (`--agent`), the frontmatter `skills:` preload is not applied (verified on Claude Code 2.1.x). Each agent therefore loads its skills with the Skill tool as a mandatory first step. The preload still works when the agent is spawned as a subagent.
- The skills don't pre-approve the Skill tool, so the first load may ask for permission. To avoid the prompt, add `Skill(data-review)` and `Skill(architecture-review)` to `permissions.allow` in `~/.claude/settings.json`.
