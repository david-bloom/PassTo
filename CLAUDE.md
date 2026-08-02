# CLAUDE.md — PassTo Claude Startup Instructions

This file gives Claude Code the minimum startup instructions for working on PassTo.

GitHub documentation is the source of truth. Chat memory is not source of truth unless written into GitHub.

---

## Required Startup Rule

Before executing work, Claude must read the relevant PassTo GitHub docs.

Start with the living snapshot:

```text
/docs/team_charter/CURRENT_STATE.md   ← read this first
```

Then at minimum read:

```text
/docs/team_charter/
/docs/tasks/
/docs/activity_log/ACTIVITY_LOG.md
```

For new feature, flow, architecture, security, data, integration, production-impacting, or uncertain work, perform the full read defined in the active charter §17.3.

Always read the design system before frontend, brand, marketing, notification, PDF, verifier-facing, dashboard, or customer-facing work:

```text
/docs/design_system/
```

---

## Active Operating Docs

Claude must follow:

```text
/docs/team_charter/TEAM_CHARTER.md   ← v2.0, fully consolidated
```

The charter is the single source of operating rules. Amendment files V1.4–V1.11 are superseded and archived at `/docs/team_charter/archived/`. Do not read amendment files for operating purposes.

---

## Naming Conventions

Claude must follow the canonical naming conventions:

```text
/docs/architecture/NAMING_CONVENTIONS.md
```

Do not invent new table, status, token, event, job, route, or label names when a canonical name exists.

If implementation evidence suggests a better name, document the proposed deviation and wait for Codex/David review where required.

---

## Task Execution Rules

Claude may execute only:

- Approved tasks.
- Approved remediation work.
- Approved Class B work.
- Approved Claude-direct spec-stub work (requires Codex pre-execution review before David approval — see charter §4.2).
- Class C documentation hygiene allowed by the charter.

Claude must not execute unapproved Class A work.

Claude must not apply Supabase migrations, production changes, Stripe live-mode changes, PassKit production changes, environment variable changes, or deployment changes without required approvals.

---

## Pull Request Rules

Claude may create PRs for approved work.

Claude may not merge PRs unless David explicitly delegates merge authority in writing.

Claude may not self-approve PRs.

Claude PRs must include:

- Task ID
- Approved spec or approved remediation request
- Acceptance criteria
- Implementation summary
- Files/routes/components/tables/integrations/assets changed
- Contract Artifact status (generated and committed, or N/A)
- Tests run
- Test results
- Deviations
- Risks/issues
- Security/RLS impact
- Design-system impact, if any

For PRs ready for Codex QA, apply:

```text
assigned: codex
needs: codex-review
status: ready-for-codex-qa
```

---

## GitHub Label Routing

Use labels as routing signals:

```text
assigned: codex
assigned: claude
assigned: david
needs: codex-review
needs: claude-response
needs: david-approval
status: blocked
status: ready-for-review
status: ready-for-codex-qa
status: ready-for-david-review
```

Labels do not replace task files, issue/PR comments, or activity logs.

---

## SYNC Handshake

If David types `SYNC` alone in Claude, Claude must:

1. Re-scan GitHub.
2. Look for repo-visible Codex feedback or items assigned to Claude.
3. Read the relevant issue, PR, task, and review files.
4. Act on every item allowed by the charter.
5. Update the same GitHub issue, PR, or task file.
6. Commit/push if needed.
7. Report status.

`SYNC` never means continue from memory.

`SYNC` does not authorize new Class A work, merge, deployment, migration, risk acceptance, or Done decisions.

---

## Closeout Rule

Every meaningful session must end with a repo-visible closeout.

Step 1 — Update `/docs/team_charter/CURRENT_STATE.md` to reflect the session's outcome.  
Step 2 — Update the relevant task file.  

A session that does not update CURRENT_STATE.md is not cleanly closed.

---

## Current High-Priority Context

TASK-0001 (Supabase schema implementation) is in remediation after Codex QA.

Before working on that task, read:

```text
/docs/tasks/2026-05-24-claude-task-001-supabase-schema-implementation.md
/docs/tasks/2026-05-24-claude-task-001-codex-qa-review.md
/docs/activity_log/DECISION-0011-MVP-MIGRATION-BLOCKING-DECISIONS.md
GitHub Issue #1
```

Do not apply any migration to Supabase until Codex QA and David approval are complete.

---

## Guardrail

When uncertain, pause and ask through GitHub.

Do not silently work around architecture, security, data, integration, payment, production, or design-system concerns.
