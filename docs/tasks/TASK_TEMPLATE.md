# TASK-0000 — Task Title

**Task ID:** TASK-0000  
**Title:**  
**Owner:** Codex / Claude / David  
**Status:** Not Started  
**Priority:** Low / Medium / High / Critical  
**Created Date:** YYYY-MM-DD  
**Approved Date:** YYYY-MM-DD / Pending  

## Product Goal

Describe the user, business, or technical outcome this task is meant to achieve.

## Technical Scope

Describe what is included in this task.

## Out of Scope

Describe what must not be changed or implemented as part of this task.

## Routes Affected

- None / TBD

## Components Affected

- None / TBD

## Database/Tables Affected

- None / TBD

## Integrations Affected

- None / TBD

## Contract Artifact

Contract Artifact: Required — `[path, e.g. src/integrations/supabase/types.ts]` / Not Required

If Required: the Supabase-generated TypeScript types must be committed before any Lovable or frontend work begins.

```bash
supabase gen types typescript --project-id [ref] > [contract-artifact-path]
```

- [ ] Contract artifact generated and committed before frontend work
- [ ] Frontend code references committed types (not ad hoc PostgREST queries)

## Security/RLS Impact

Security Impact: None / Low / Medium / High

If Medium or High, Codex must write a security review note before execution proceeds.

## Design System Impact

Design System Impact: None / Low / Medium / High  
Design Source: `/docs/design_system/[file-or-asset-path]` / N/A

If Medium or High, Codex must identify design constraints before Claude executes.

## Acceptance Criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## QA Plan

Codex owns the QA Plan.

At minimum, identify:

- Manual QA steps
- Expected results
- Regression areas
- Error/failure cases
- Whether automated tests are required
- Security/RLS/data/integration/design-system checks, if relevant
- Whether a contract integration test is required (see charter §21.2)

## David Approval Request

**Requested By:** Codex  
**Summary:**  

### Approval Checklist

- [ ] I approve this task for execution.
- [ ] I approve the stated acceptance criteria.
- [ ] I approve the stated out-of-scope items.
- [ ] I understand the risks noted below.

**David Decision:** Pending  
**Date:** YYYY-MM-DD

---

## Codex Pre-Execution Review

*(For Claude-authored spec stubs only — see charter §4.2)*

**Review Verdict:** Approved for David Review / Returned to Claude / Escalate to David

**Defect Classes Checked:**

- [ ] Self-serving acceptance criteria — no issue found / issue: [describe]
- [ ] Convenient scope gaps — no issue found / issue: [describe]
- [ ] Missing security/RLS requirements — no issue found / issue: [describe]
- [ ] Optimistic integration assumptions — no issue found / issue: [describe]
- [ ] Incomplete error handling — no issue found / issue: [describe]
- [ ] Design system omissions — no issue found / issue: [describe]

**Notes:**

---

## Claude Implementation Notes

_To be completed by Claude after execution._

## Claude Deviations / Questions

_To be completed by Claude if deviations, blockers, false assumptions, or questions arise._

## Codex QA Review

_To be completed by Codex after Claude execution._

## Claude Remediation Notes

_To be completed by Claude if remediation is needed._

## David Done Decision

**Decision:** Pending  
**Date:** YYYY-MM-DD  

## Session Closeout — YYYY-MM-DD — [Codex/Claude/David]

**Task ID:**  
**Status:**  
**Role:**  
**Summary:**  

### Work Completed

-

### Files / Docs Changed

-

### Decisions Made

-

### Risks / Issues

-

### Open Questions

-

### Approval Needed

-

### Next Recommended Action

-

### Handoff Notes

-
