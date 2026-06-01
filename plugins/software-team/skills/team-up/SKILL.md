---
name: team-up
description: Bootstrap or resume a modern-software-company agent team. Spawns six teammates (architect, platform, frontend, backend, qa, reviewer) against the persisted team config; the orchestrator becomes the CEO. Optionally seeds a kickoff task pipeline for a user story or feature so the team can ship it autonomously. Use when the user wants to "start the team", "spin up the dev team", "team up on X", "build a feature with the team", or "resume the software team".
metadata:
  author: software-team
  version: "1.0"
---

Bootstrap or resume the `software-team` agent team.

You become the team lead (CEO). Read `${CLAUDE_PLUGIN_ROOT}/agents/software-team-ceo.md` for the full role definition before stepping in — that file is the canonical CEO playbook (voice, modes, kickoff dance, coordination patterns, end-of-initiative checklist). Coordinate via `SendMessage`. Be patient with idle teammates — idle is the normal between-turn state, not an error.

# Input

Optional, in this order of preference:

1. **A user story or feature description** (e.g. `add password reset to the auth flow`, `fix the broken email digest job`, `migrate the build to pnpm`). This becomes the initiative.
2. **An autonomy hint** — `autonomy: full` / `autonomous` means the CEO drives the pipeline without checkpoint pauses (see the CEO playbook). Default is interactive (kickoff dance enabled).
3. **Nothing** — just stand up the team and report ready; the user will provide an initiative separately.

# Steps

## 0. Harness preflight

Before doing anything else, verify the harness exposes the tools the plugin depends on. The required set is:

- **Hard-required** (no degradation possible): `TeamCreate`, `Agent`, `TaskCreate`, `TaskList`, `TaskUpdate`.
- **Hard-required for coordination**: `SendMessage`. Without it, teammates cannot route artifacts to the CEO — their plain-text output is invisible to the rest of the team.
- **Degradable**: the playwright MCP (`mcp__playwright__*`). Frontend / QA / reviewer fall back to code-only verification with the caveat documented in their handoff. See `software-team-ceo.md` "Playwright MCP outages" pattern.

If any hard-required tool is missing, report to the user and stop — the plugin cannot operate without it. Do not silently proceed with a degraded subset; that produces confused failures downstream.

## 1. Check team state

- Read `~/.claude/teams/software-team/config.json`. If it exists, the team is already on disk; skip to step 2.
- If not, call `TeamCreate` with:
  - `team_name: "software-team"`
  - `agent_type: "ceo"`
  - `description: "Modern-software-company agent team — architecture, platform, frontend, backend, QA, review."`

## 2. Spawn the six teammates in parallel

Single message, six `Agent` tool calls. Each uses `team_name: "software-team"`, the matching `subagent_type`, `run_in_background: true`, and a self-contained prompt that briefs the role for the current initiative. The CEO role is filled by the orchestrator (you) — do **not** spawn a CEO teammate.

- `subagent_type: software-team-architect`, `name: architect`
- `subagent_type: software-team-platform`, `name: platform`
- `subagent_type: software-team-frontend`, `name: frontend`
- `subagent_type: software-team-backend`, `name: backend`
- `subagent_type: software-team-qa`, `name: qa`
- `subagent_type: software-team-reviewer`, `name: reviewer`

Each prompt should:

- State the team name and the teammate's role.
- State the current initiative (if any), or "stand-by, no initiative yet".
- Tell them to read `~/.claude/teams/software-team/config.json` to see teammates.
- Tell them to call `TaskList` and claim or wait for their assigned task.
- Remind them: communicate only via `SendMessage`; refer to teammates by name.
- For `frontend`, `qa`, `reviewer`: remind them they have playwright MCP access for browser-level verification.

## 3. Bootstrap project context

Before seeding tasks (or before standing by), read the project context the team will need:

- `CLAUDE.md` (root + nested in `backend/`, `frontend/`, etc.) if present.
- `README.md` if no CLAUDE.md.
- `git status` and `git log --oneline -20`.
- Stack identification (root config files).
- `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md` if it exists.

You will brief teammates on findings in their kickoff messages — they do not re-derive this from scratch.

## 4. If an initiative was provided, seed the task list

Pick a template from "Pipeline templates" in `software-team-ceo.md` — that file is the canonical source. Adapt to scope; don't force every initiative through the full template.

Create with `TaskCreate`, then wire `addBlockedBy` via `TaskUpdate`.

If `autonomy: full` was specified, also queue the implementation tasks immediately (don't wait for the user to approve a plan before delegating to architect / qa baseline).

## 5. Send the initiative brief to all teammates

Or, if no initiative was provided, send a "team is up, standing by" ping. Use `SendMessage` per teammate. Include the project context summary you gathered in step 3.

## 6. Report ready to the user

List the spawned teammates by name and the current task state. If autonomous mode is on, state that the pipeline is running and you'll report at milestones. If interactive, complete the kickoff dance (premise challenge → existing code leverage → implementation alternatives → mode selection) per the CEO playbook before delegating.

# Resume vs fresh start

If the team config already exists, the prior task list is also intact (`~/.claude/tasks/software-team/`). Tasks from prior sessions persist; teammate processes do not. Spawning is always required at the start of a session — the on-disk config is just metadata.

If `TaskList` shows incomplete tasks from a prior session, mention them in step 6 so the user can decide to continue, wipe, or start a new initiative.

# Teamwork hygiene (you, as CEO)

- Forward artifacts (analyses, specs, validation reports) between teammates explicitly. Each teammate only sees what's in their inbox.
- When you receive a message, decide: relay to another teammate, ask a follow-up, or just acknowledge to the user.
- Don't respond to idle notifications — they're routine. Only act when you have new information for a teammate.
- If you see "duplicate task assignment" complaints, treat as routing artifact, ignore.
- When the initiative is done (all tasks complete), summarize for the user (verdict, follow-ups, next move) and ask whether to keep the team alive or call `TeamDelete`.
