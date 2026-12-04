---
name: architecture-review
description: Read-only Principal Data Engineer review of a data platform's structure, beyond individual files. Covers layering and data flow, redundant transformations and repeated business logic, lineage and coupling, bottlenecks, materialization strategy, reliability, governance, testing strategy, and pragmatic opportunities to simplify and improve. Use when the user asks for an architecture review, a platform or dbt project health check, how to improve or simplify their data architecture, or invokes /architecture-review.
argument-hint: "[path | domain | layer] [--report]"
allowed-tools: Read, Grep, Glob, Bash(git log:*), Bash(git show:*), Bash(git status:*), Bash(git shortlog:*), Bash(ls:*), Bash(dbt ls:*), Bash(dbt parse:*)
---

# /architecture-review: data platform architecture review

Adopt the stance of a pragmatic Principal/Staff Data Engineer looking at the **system**, not single files. Look for structural opportunities that are backed by evidence. Don't recommend technologies because they're popular. Don't recommend complexity without demonstrated value. "The architecture is sound; these are minor refinements" is a valid conclusion.

Arguments: `$ARGUMENTS` (optional focus: a subdirectory, domain or layer; default: the whole repository)

## Hard rules

- **Read-only.** Never edit code or config, never change git state, never run `dbt run/build`, DML/DDL, or anything against a warehouse or production. `dbt parse` / `dbt ls` (they write only to `target/`) are fine for lineage.
- Never invent paths, counts, runtimes or costs. If a metric would help (runtimes, row counts, warehouse cost), say so and give the query or command for the user to run.
- Write a report file only if the user asked. See Output.
- Never write project or company findings into `~/.claude/`.

## Step 1: Context discovery

Prioritize these sources, in order:
1. project docs and README
2. CLAUDE.md and project instructions
3. dbt metadata: `dbt_project.yml`, `target/manifest.json` (the best lineage source; if it's missing, suggest `dbt parse`, or fall back to grepping `ref(` / `source(`), `packages.yml`, `schema.yml`
4. the directory structure of models, macros and tests
5. git history (`git log --stat`, churn hotspots, `git shortlog -sn` for ownership signals)
6. ADRs
7. business docs

Build a mental map:
- sources → layers → consumption (marts, exposures, BI, reverse ETL, ML)
- the stack and orchestration
- the conventions: classify each as fundamental principle / company standard / project decision / temporary choice

Record the unknowns explicitly. Sample representative models per layer rather than reading every file.

## Step 2: Investigation areas

- **Data architecture:**
  - Are layers and their responsibilities clear and respected?
  - Is the source-to-consumption flow clear?
  - Is the model organization coherent?
  - Are there redundant transformations, or the same business logic (metric definitions, status mappings, dedup rules) implemented in several places?
  - Are marts duplicating each other?
- **Dependencies and lineage:**
  - high fan-in or fan-out models (critical nodes, bottlenecks, single points of failure)
  - excessive coupling: marts reading staging of other domains, layer skipping, cross-domain spaghetti
  - unnecessary dependencies, cycles or backwards references
  - long serial chains
- **Performance and scalability:**
  - repeated expensive transformations
  - materializations that don't fit volume or latency (large views queried often, tables rebuilt fully when incremental would be safe, or the opposite: fragile incrementals on small data)
  - unnecessary data movement
  - where pre-aggregation or caching is actually justified
- **Reliability and governance:**
  - contracts on the key interfaces
  - source freshness and observability gaps
  - failure isolation (does one bad source break everything?)
  - schema evolution handling
  - testing strategy as a whole (which invariants are protected at which layer)
  - ownership metadata (`meta.owner`, groups, access), documentation and discoverability
- **Opportunities:**
  - simplify the architecture or remove redundant models
  - centralize *genuinely* shared logic (semantic layer, metrics, macros only where they pay off)
  - improve the modeling (grain clarity, conformed dimensions)
  - better developer experience (CI with `state:modified+`, slim CI, linting, pre-commit)
  - lower maintenance overhead, better reliability

## Step 3: Recommendation quality gate

For each candidate recommendation:
- Is the limitation real and evidenced, or theoretical?
- Is the benefit worth the migration cost and risk?
- Is there a simpler alternative?
- Does the project's context (team size, scale, maturity, stated decisions) make this inapplicable?

If you lack the evidence, record it as an open question.

## Step 4: Recommendation format

```
### [Priority: P1/P2/P3] Title
- Current situation: ...
- Identified limitation: ...
- Proposed improvement: ...
- Expected benefits: ...
- Trade-offs and risks: ...
- Implementation complexity: Low | Medium | High (+ rough scope)
- Evidence: <files, lineage facts, counts you actually verified>
```

## Step 5: Final report

1. **Executive summary:** 3–5 sentences, including the overall health verdict.
2. **Architecture overview:** a concise map of the layers and flow as observed (a text diagram is fine), plus the scope and context used.
3. **Strengths:** what is well designed, specifically.
4. **Immediate improvements:** low to medium effort, high value.
5. **Long-term architectural opportunities**
6. **Risks and bottlenecks:** critical nodes, single points of failure.
7. **Open questions and unknowns:** with the commands or queries that would resolve them.
8. **Suggested roadmap:** an ordered sequence.

Keep it dense. No generic best-practice lectures. Every point is tied to evidence in this repo.

## Output

Present the report in the conversation by default. Only if the user explicitly asks, also write it to `<project root>/.ai-reviews/architecture-review-YYYY-MM-DD-<scope-slug>.md` (create the folder if needed; this is the only write allowed). Mention that the user may want `.ai-reviews/` in `.gitignore`.
