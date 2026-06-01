# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **content-only Claude Code plugin** — no source code, no build, no tests, no package manager. The deliverable is a set of Markdown files (agent definitions + one skill) loaded by the Claude Code harness when the plugin is installed. Editing this repo means editing prompts.

Because there is no build step, the iteration loop is install → reload → invoke:

```
/plugin marketplace add ~/CodeProjects/software-team-plugin   # local checkout
/plugin install software-team@software-team-marketplace
/team-up                                                       # invoke the skill
```

After editing any agent or skill markdown, re-run `/plugin install` (or restart the host session) so the harness picks up the new content.

## Structure (load-bearing — the harness depends on these exact paths)

```
.claude-plugin/marketplace.json          # marketplace manifest, points to ./plugins/software-team
plugins/software-team/
  .claude-plugin/plugin.json             # plugin manifest
  agents/software-team-<role>.md         # 7 agent definitions, frontmatter + body
  skills/team-up/SKILL.md                # the only skill — entry point for /team-up
```

`marketplace.json → plugins[].source` and `plugin.json` are what the harness reads to discover this plugin. Renaming any directory under `plugins/software-team/` or changing the `name` in `plugin.json` will break installation for existing users. The marketplace name is `software-team-marketplace`; the plugin name is `software-team`; the skill name is `team-up` (invoked as `/team-up`).

Agent files in `agents/` are auto-discovered by filename — adding a new `software-team-<role>.md` registers a new agent type. The `team-up` skill hard-codes the six spawnable roles (architect, platform, frontend, backend, qa, reviewer) in step 2 of `SKILL.md`; adding a new role requires updating that list too.

## Architecture — the team model

`/team-up` does **not** spawn a CEO subagent. The orchestrator session (whoever invoked the skill) **becomes** the CEO by reading `agents/software-team-ceo.md` as a playbook. The skill then spawns six teammates in parallel via `Agent` calls with `run_in_background: true`. This split — CEO-as-orchestrator, six background subagents — is the core architectural decision and is reflected throughout the agent prompts.

Communication between the CEO and the six teammates is **exclusively `SendMessage`**. Plain text output from a teammate is invisible to other teammates. Every agent prompt repeats this rule because it is the most common failure mode.

State persists on disk across sessions:

- `~/.claude/teams/software-team/config.json` — team roster (created by `TeamCreate`, read by every agent to discover teammate names).
- `~/.claude/tasks/software-team/` — the task pipeline (created via `TaskCreate`, mutated via `TaskUpdate`, queried via `TaskList`).
- `~/.claude/projects/<encoded-cwd>/memory/MEMORY.md` — project-level memories the CEO and teammates should consult.

Teammate **processes do not persist** — only the on-disk config does. Re-running `/team-up` after a session ends always re-spawns the six agents; existing tasks survive.

## Model assignments

| Role | Model | Why |
| --- | --- | --- |
| CEO, architect, reviewer | opus | Strategic judgment, structural analysis, independent review |
| platform, backend, frontend, qa | sonnet | Implementation throughput |

Model is set in each agent file's frontmatter. Changing it changes routing — keep the opus/sonnet split intentional when editing.

## Coordination flow seeded by `/team-up`

1. Read project context (`CLAUDE.md`, `README.md`, `git status`, stack files).
2. `TeamCreate` (first run only).
3. Spawn six teammates in **one** message with six parallel `Agent` calls.
4. Pick a pipeline template (frontend feature / backend / infra / bug / refactor — defined canonically in `software-team-ceo.md`, referenced from `SKILL.md`).
5. `TaskCreate` for each step, then wire `addBlockedBy` via `TaskUpdate`.
6. `SendMessage` initiative brief to every teammate (they only know what's in their inbox).
7. Forward artifacts between teammates — **synthesizing convergence and divergence, never blind-forwarding** (this is a recurring instruction in the CEO playbook).

## Playwright MCP

`frontend`, `qa`, `reviewer` are documented as having playwright MCP access. The expected tool prefix is `mcp__playwright__*`. Standard viewports referenced across all three agents: phone 393×659, tablet 768×1024, desktop 1440×900. Screenshots go under `.screenshots/` (already in `.gitignore`). If the MCP is unavailable, the documented fallback is code-only verification with the caveat explicit in the handoff.

## Modes and autonomy (CEO behavior)

The CEO operates in one of four modes — SCOPE EXPANSION, SELECTIVE EXPANSION, HOLD SCOPE, SCOPE REDUCTION. Defaults are context-dependent (greenfield → expansion, bug fix → hold, etc.). The mode is **announced at kickoff** and committed to.

`autonomy: full` (also: `autonomous`, `fully autonomous`, `fix it yourself`, `just go`) tells the CEO to skip the kickoff dance (premise challenge → existing code → alternatives → mode selection) and drive the pipeline through to final review. Pauses still happen for: production-data-impacting decisions, genuine intent ambiguity, unrecoverable failures.

## Editing conventions

- Agent frontmatter follows the Claude Code agent schema: `name`, `description`, optional `tools`, optional `model`. The `description` is what the routing system uses to decide when to invoke the agent — keep it specific.
- Skill frontmatter (`SKILL.md`) needs `name`, `description`, and `metadata`. The description is the trigger phrase surface.
- Refer to teammates by **role name** (`architect`, `backend`, etc.) in prompts, never by UUID — UUIDs change per spawn.
- The four engineering principles (Boy Scout, Murphy, Broken Windows, Sturgeon) appear in multiple agent prompts and are the shared vocabulary the reviewer grades against. If you edit one occurrence, consider whether the others should match.
