## Development Workflows (Claude Code Skills)

This project uses a sequence of Claude Code skills (`/skill-name`) to go from feature idea to shipped code. Each skill builds on the output of the previous one.

```
/write-a-prd  →  /prd-to-issues  →  /technical-task-creation  →  /one-shot
   (1)               (2)                    (3)                     (4)
```

### 1. `/write-a-prd` — Write a PRD

Interactively draft a Product Requirements Document for a new feature, refactor, or bug fix. The skill walks through goals, scope, user flows, and technical requirements to produce a structured PRD. Output is written directly to a GitHub issue (not a local markdown file).

**When to use:** Starting a new feature or significant change that needs requirements defined upfront.

### 2. `/prd-to-issues` — Break PRD into GitHub Issues

Takes a PRD (from step 1) and decomposes it into a set of scoped GitHub sub-issues. Each issue maps to a logical unit of work with clear scope and acceptance criteria.

**When to use:** After a PRD is approved and you need to create trackable work items.

### 3. `/technical-task-creation` — Create Implementation Tasks

Analyzes a selected GitHub sub-issue (from step 2) and the existing codebase, then proposes granular implementation tasks one at a time for user approval. Each task includes type, dependencies, files to change, pattern references, acceptance criteria, and validation steps. Approved tasks are written to `TASKS.json`.

**When to use:** After selecting a GitHub issue to implement, before writing code.

**Key details:**
- Proposes tasks individually — approve, modify, skip, or stop at any time
- Tasks are typed (`db`, `api`, `fe`, `integration`, `user-testing`, etc.)
- Dependency graph is expressed via `dependsOn` (not array order)
- Creates a feature branch for development
- References existing codebase patterns to keep tasks self-contained

### 4. `/one-shot` — Autonomous Implementation

Executes all tasks from `TASKS.json` end-to-end using an agent team. Each task goes through three phases:

1. **IMPLEMENT** — A teammate agent builds the feature, runs validation, and commits
2. **REVIEW** — A read-only subagent reviews the code and writes findings to a review file
3. **TRIAGE** — A teammate agent fixes critical/important issues from the review and commits

After all tasks complete, a final comprehensive review and triage pass runs across all changes.

**When to use:** After `TASKS.json` is populated via `/technical-task-creation`.

**Key details:**
- Respects `dependsOn` — tasks only start when dependencies pass validation
- Task execution order is chosen strategically by the orchestrator, not by array position
- Uses `NOTES.md` as shared memory between agents
- Commits after IMPLEMENT and TRIAGE phases (not after REVIEW)
- Offers error recovery: skip, retry, revert, or stop on failure
