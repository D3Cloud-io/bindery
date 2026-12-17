@AGENTS.md

# CLAUDE.md — Bindery (Claude Code only)

`AGENTS.md` is the canonical instruction file: setup, commands, invariants, conventions and every
design rule. This file adds only what is specific to Claude Code.

**Keep these two strings in this file:** `tests/test_readme.py` reads `CLAUDE.md` (not the
`@AGENTS.md` import) and fails unless it names `mypy` and `scripts/mypy-baseline.json`. The
type-checking posture itself is in AGENTS.md → Conventions.

## Before any work

- Read Foreman first: `foreman_brief BND` for where it stands, then its documents as resources.
  Foreman is the source of truth for every decision (ADR-009).
- Start a coding session with `/start-development bindery`.

## Deploying — the `deploy` skill and Shipyard's MCP server

Use the repo skill `.claude/skills/deploy/SKILL.md` when asked to deploy, ship, release or roll back.
The rules (Shipyard only, never by hand; the `Shipyard-Migration:` trailer) are in AGENTS.md.

- **Connect once:** remote MCP server `https://shipyard.d3cloud.io/mcp`, header
  `Authorization: Bearer <token>`. A token is scoped to the apps it names; ask the operator for one
  (`host-admin issue-token --apps <app>` on the host). Never paste it into a file in this repo.
- **Tools:** `shipyard_status` (live release, commits waiting, CI) · `shipyard_dry_run` ·
  `shipyard_deploy` (an `app`, or a `group`, and a 40-hex `sha`) · `shipyard_deploy_status` ·
  `shipyard_rollback` (to an earlier successful deploy, from the agent's own ledger).
- **Every deploy request names you:** `requester: { label: "claude: <repo> <what>", repo, branch }`.
  The label is what someone locked out will see.
- **`locked`** means someone else is deploying: wait for their deploy (`shipyard_deploy_status`),
  then ask again. Shipyard never queues.
- **Approval-required apps** (d3auth) wait for a deployer to approve in the console; say so and stop
  there rather than polling for an hour.
- **When it finishes, report** the deploy ID, the final state, the commit SHA **per image**, and the
  schema revision `/health` reports — `shipyard_deploy_status` returns all of them. On `rolled_back`
  or `failed`, report the refusal's message and fix verbatim.
