# PassTo — Current State

**Last Updated:** 2026-08-02  
**Updated By:** Claude  
**Session Reference:** AI kit improvements — PR #18 merged to main  

---

## Active Tasks

| Task ID | Title | Status | Owner | Next Action |
|---|---|---|---|---|
| TASK-0001 | Supabase schema implementation | Needs Claude Remediation | Claude | Awaiting Codex QA + David approval on DECISION-0011 before any migration |
| AI-KIT-001 | AI operating kit improvements | Done | Claude | PR #18 merged to main; Codex QA waived by David |

---

## Open David Approvals

- DECISION-0011: MVP migration blocking decisions — required before any Supabase migration is applied (see `/docs/activity_log/DECISION-0011-MVP-MIGRATION-BLOCKING-DECISIONS.md` and GitHub Issue #1)

---

## Key Risks / Blockers

- Do not apply any Supabase migration until DECISION-0011 is resolved and David + Codex QA approval is confirmed.
- Two separate DECISIONS_LOG.md files exist (flagged in V1.11): `/docs/decisions/DECISIONS_LOG.md` and `/docs/activity_log/DECISIONS_LOG.md` — which is canonical has not been decided.

---

## Most Recent Decisions

- 2026-08-02: Consolidated TEAM_CHARTER.md v2.0 — all amendments V1.4–V1.11 merged into single document; scheduled triage demoted to optional; model routing table added; adversarial Codex spec review gate added; CURRENT_STATE.md closeout step added.
- 2026-06-23: V1.11 approved — SYNC handshake replacing C/c; Class A clarify-vs-gate split; Codex QA auto-trigger on ready-for-codex-qa status.
- 2026-06-03: V1.10 approved — contract integration gate QA requirements added after TASK-0055 exposed gap between backend pass and frontend routing verification.

---

## Next Recommended Actions by Role

**David:**  
- Resolve DECISION-0011 to unblock TASK-0001 Supabase migration
- Decide which DECISIONS_LOG.md file is canonical (flagged open issue)

**Codex:**  
- Retrospective QA of AI-KIT-001 changes (TEAM_CHARTER.md v2.0, CURRENT_STATE_TEMPLATE.md, TASK_TEMPLATE.md, TASK_WORKFLOW.md, CLAUDE.md) — Codex QA was waived by David on merge; retrospective review optional at Codex discretion
- Continue TASK-0001 remediation review once DECISION-0011 is resolved

**Claude:**  
- No approved execution work currently unblocked

---

## Context Notes

- TASK-0001 is in remediation after Codex QA. No migration may be applied without Codex QA + David approval. Read issue #1 and DECISION-0011 before any work on TASK-0001.
- AI-KIT-001 is Done. PR #18 merged to main (squash SHA `680a02f85c4a4376866a69d5dc2192a27482dfbc`). Codex QA was waived by David; waiver documented in PR #18 comment before merge. Retrospective Codex review is optional.
- All changes are in `/docs/team_charter/`, `/docs/tasks/TASK_TEMPLATE.md`, and `/CLAUDE.md`. No code, migrations, or production changes were made.
- Amendment files V1.4–V1.11 have been superseded and archived to `/docs/team_charter/archived/`.
