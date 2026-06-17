# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A **software factory** that turns Linear tickets into deployed web apps. It is a Python service (FastAPI + LangGraph) that orchestrates a pipeline of Claude Code agent sessions, one per stage of the SDLC. The generated apps are Next.js + TypeScript + Tailwind CSS, deployed to Vercel (frontend) and Supabase (database).

## Running the Factory

```bash
# Build and start
docker compose build
docker compose up

# Health check
curl http://localhost:8000/health
```

Required environment variables are documented in `.env.example`. Copy it to `.env` before starting.

The service listens for Linear webhooks on port 8000. There is no `npm` or `python` development server — the factory always runs in Docker.

## Pipeline Architecture

The pipeline is a LangGraph DAG (`orchestrator/graph.py`) with 12 nodes. Execution flows through:

1. **Spec** → PM agent reads the Linear ticket and writes a structured spec
2. **[Gate 1]** Human approval via Linear state change
3. **Architecture** → Architect agent produces a technical decision with a `### Subtasks` section
4. **[Gate 2]** Human approval
5. **Decompose** → subtask parser extracts `### Subtasks` and creates Linear sub-issues
6. **Dev (parallel)** → N dev agents run concurrently on the same branch, one per subtask
7. **Open PR** → orchestrator opens one PR with all changes
8. **Review + Test (parallel)** → two agents run concurrently
9. **[Gate 3]** Human QA approval
10. **Deploy** → Deploy agent runs the checklist (Vercel + Supabase)

Human gates use LangGraph `interrupt()` — the graph suspends and resumes when Linear state changes. Gate logic is in `orchestrator/nodes/gates.py`.

## Key Modules

| File | Purpose |
|------|---------|
| `orchestrator/api.py` | FastAPI webhook listener for Linear events |
| `orchestrator/pipeline.py` | Start/resume pipeline runs; create GitHub repo + Vercel project |
| `orchestrator/graph.py` | LangGraph DAG construction and conditional routing |
| `orchestrator/state.py` | `FactoryState` TypedDict + Linear state name mapping |
| `orchestrator/agent_runner.py` | Spawns Claude Code sessions via `claude-agent-sdk`; appends output to memory |
| `orchestrator/nodes/dev.py` | Subtask decomposition + `asyncio.gather()` parallel dev execution |
| `orchestrator/nodes/agents.py` | Single-agent nodes: PM, Architect, Review, Test, Deploy |
| `orchestrator/nodes/gates.py` | Human approval gates |
| `orchestrator/linear.py` | Linear GraphQL API helpers (state updates, sub-issues, comments) |
| `orchestrator/memory.py` | Append-only memory file management |
| `orchestrator/audit.py` | Daily append-only audit logs |
| `orchestrator/config.py` | Env vars, paths, timeouts |

## Shared State Between Agents

Agents do not communicate directly. The only shared context is:

- **`memory/{ticket_id}.md`** — append-only markdown file; each agent appends under its section header (e.g., `## Spec`, `## Implementation`). Never overwrite existing sections.
- **`factory.db`** — SQLite used by LangGraph for graph checkpointing and pipeline resume.
- **Linear** — every agent start/finish/error is posted as a comment on the parent issue; Linear state drives gate transitions.

## Agent Sessions

Each agent session receives: the full memory file + the skill file for its stage + the workspace path. Sessions run with `bypassPermissions` and have access to all five MCP tools (Linear, GitHub, Vercel, Supabase, Slack). Sessions time out after 30 minutes (`AGENT_TIMEOUT`).

Skill files live in `.claude/skills/` — one per pipeline stage. The agent context file for sessions (not for working on this factory itself) is `.claude/CLAUDE.md`.

## Adding a New Pipeline Stage

1. Write a skill file in `.claude/skills/<stage>/SKILL.md`
2. Add a node function in `orchestrator/nodes/agents.py` (or `dev.py` for parallel)
3. Wire it into the DAG in `orchestrator/graph.py`
4. Add the Linear state name to the mapping in `orchestrator/state.py`
5. Add a corresponding section header to `memory/_template.md`
