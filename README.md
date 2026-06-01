# software-team-plugin

A Claude Code plugin that spins up a modern-software-company multi-agent team to ship user stories and features autonomously across any project.

## What it is

One slash command, `/team-up`, that bootstraps six specialized teammates and turns the invoking session into the team's CEO. The team drives an initiative from premise-challenge through architecture, implementation, QA, and final review — with playwright MCP for browser-level verification on UI work.

**Roles:**

| Role | Model | Purpose |
| --- | --- | --- |
| CEO (you, the orchestrator) | opus | Strategic calls, scope, mode selection, artifact relay |
| `architect` | opus | Structural analysis (embodies Gregor Hohpe — *Enterprise Integration Patterns*, *The Software Architect Elevator*) |
| `platform` | sonnet | Infra, CI/CD, Docker, observability, secrets, dev-experience |
| `backend` | sonnet | Application code, APIs, services, migrations |
| `frontend` | sonnet | UI implementation — **playwright MCP** for browser verification |
| `qa` | sonnet | Validation — **playwright MCP** + API/integration testing |
| `reviewer` | opus | Final independent review — **playwright MCP** for visual spot-checks |

The CEO and agents are all project-agnostic: they discover stack via `CLAUDE.md`, `README.md`, and root config files in whatever directory the session is running from.

## Install

This repo is itself a single-plugin marketplace. Two install paths:

### From GitHub

```
/plugin marketplace add maartenvanwersch/software-team-plugin
/plugin install software-team@software-team-marketplace
```

### From local checkout

```
/plugin marketplace add ~/CodeProjects/software-team-plugin
/plugin install software-team@software-team-marketplace
```

## Usage

```
/team-up                                  # stand up the team, no initiative
/team-up add password reset to auth      # interactive — runs kickoff dance
/team-up fix the digest job autonomy: full   # autonomous — drives the full pipeline
```

If another plugin also exposes a `/team-up` skill, use the namespaced form: `/software-team:team-up`.

The CEO will:

1. Bootstrap project context (`CLAUDE.md`, `README.md`, `git status`, `git log`).
2. Spawn the six teammates in parallel.
3. Run the kickoff dance (premise challenge → existing code leverage → implementation alternatives → mode selection) — **unless** `autonomy: full` is set, in which case it picks the context-appropriate default and drives the pipeline through to final review.
4. Seed a task pipeline matched to the initiative type (frontend feature, backend/API, infra/CI, bug fix, refactor).
5. Forward artifacts between teammates via `SendMessage` — synthesizing convergence and divergence rather than blind-forwarding.
6. Report at strategic milestones; pause only when production data is at risk or intent is genuinely ambiguous.

## Autonomy

`autonomy: full` (also: `autonomous`, `fully autonomous`, `fix it yourself`, `just go`) means the CEO operates without checkpoint pauses. It still stops to ask the user when:

- A production-data-impacting decision arises (destructive migrations, irreversible deletes).
- The user story is genuinely ambiguous on intent (not just on implementation detail).
- A teammate reports an unrecoverable failure.

## Layout

```
software-team-plugin/                       # marketplace repo
├── .claude-plugin/
│   └── marketplace.json                    # one-plugin marketplace manifest
├── plugins/
│   └── software-team/                      # the plugin
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── agents/                         # 7 agent definitions
│       │   ├── software-team-ceo.md
│       │   ├── software-team-architect.md
│       │   ├── software-team-platform.md
│       │   ├── software-team-backend.md
│       │   ├── software-team-frontend.md
│       │   ├── software-team-qa.md
│       │   └── software-team-reviewer.md
│       └── skills/
│           └── team-up/
│               └── SKILL.md                # entry point — exposes /team-up
└── README.md
```

## Playwright MCP

**Requires**: a host harness with the Playwright MCP server installed. Without it, frontend/qa/reviewer fall back to code-only verification with the caveat in their handoff messages.

`frontend`, `qa`, and `reviewer` are expected to use the Playwright MCP server (typically prefixed `mcp__playwright__*`) for browser-level verification. Standard recipe in each agent's playbook:

1. Set viewport — phone (393×659), tablet (768×1024), desktop (1440×900).
2. Navigate, authenticate via the project's dev-signin helper if present.
3. Capture screenshots under `.screenshots/` (gitignored), console errors and warnings, failed network requests, horizontal-overflow probes.
4. Test edge cases: empty data, long content, error responses, slow network.

If the MCP server is unavailable, agents fall back to code-only verification with the caveat documented in their handoff message.

## License

MIT.
