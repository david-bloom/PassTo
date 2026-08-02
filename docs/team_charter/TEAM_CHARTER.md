# PassTo Engineering Team Operating Charter

**Status:** Approved  
**Version:** v2.0 — Fully Consolidated  
**Owner:** David  
**Canonical Location:** `/docs/team_charter/TEAM_CHARTER.md`  
**Initial Approved Date:** 2026-05-23  
**Last Approved Date:** 2026-08-02  

---

## Version History

| Version | Date | Approved By | Summary |
|---|---:|---|---|
| v1.0 | 2026-05-23 | David | Initial approved operating charter |
| v1.1 | 2026-05-23 | David | Clarified QA ownership, Class B boundaries, startup prompts, false-assumption escalation, task granularity, and blocked-approval protocol |
| v1.2 | 2026-05-23 | David | Added `/docs/design_system/` as a canonical folder and design-system review rules |
| v1.3 | 2026-05-23 | David | Added close-of-session trigger, closeout requirements, role-specific closeout responsibilities, task status values, and GitHub handoff rules |
| v1.4 | 2026-05-24 | David | Added Claude-direct assignment spec stubs, startup read scope, Class B Codex-unavailable exception, retrospective-review status, PM-level MVP architecture guidance |
| v1.5 | 2026-05-24 | David | Added GitHub label-based routing for Codex, Claude, and David |
| v1.6 | 2026-05-24 | David | Added scheduled GitHub triage agents (now demoted to optional on-demand use — see §18.8) |
| v1.7 | 2026-05-24 | David | Added Claude GitHub pull request authority, PR labeling rules, Codex QA requirements, and David merge authority |
| v1.8 | 2026-05-24 | David | Added the handshake for repo-visible Codex/Claude review loops |
| v1.9 | 2026-05-25 | David | Added `CLAUDE.md` startup aid and canonical naming conventions |
| v1.10 | 2026-06-03 | David | Added contract integration gate QA requirements for decoupled backend/frontend work |
| v1.11 | 2026-06-23 | David | SYNC handshake replacing `C`, Class A clarify-vs-gate split, Codex QA auto-trigger, model/effort policy, `scripts/verify-sync.sh` |
| v2.0 | 2026-08-02 | David | Full consolidation of all amendments; added contract artifact gate, adversarial Codex pre-execution spec review, David SLA, model routing table with specific model names, CURRENT_STATE.md closeout step |

Amendment files v1.4–v1.11 are superseded and archived at `/docs/team_charter/archived/`.

---

## 1. Purpose

This charter defines how David, Codex, and Claude work together as the PassTo engineering team.

PassTo uses GitHub documentation as the source of truth for product, architecture, task, QA, approval, activity, design, brand, and decision records. Chat history is not source of truth unless it has been captured in GitHub.

The operating model is intentionally lightweight but strict: every meaningful task must be specified, approved, executed, reviewed, documented, and closed through the agreed workflow.

---

## 2. Source of Truth

GitHub documentation is the only durable memory for the team.

If something is not written in GitHub, it does not exist for team operating purposes.

Every Codex or Claude session must begin by reviewing the relevant GitHub documentation before doing work.

Approved canonical documentation folders:

```text
/docs/team_charter/
/docs/prd/
/docs/architecture/
/docs/tasks/
/docs/activity_log/
/docs/features/
/docs/flows/
/docs/design_system/
```

---

## 3. Roles and Responsibilities

### 3.1 David — Product Owner and Final Approver

David owns:

- Product direction
- Strategic priorities
- Scope decisions
- Task approval
- Priority decisions
- Tie-breaking between Codex and Claude
- Final Definition of Done decision
- Final approval for production-impacting changes
- Final approval of design-system changes when they affect brand, UX, or customer-facing standards

David's technical level should be treated as that of a Product Manager: familiar with development terminology but not expected to write or inspect code directly.

David writes or records:

- Approvals
- Priority decisions
- Done decisions
- Product direction changes
- Explicit acceptance of known risks or issues

David is the final authority on whether a task is Done.

### 3.2 Codex — Architect and Engineering Director

Codex owns:

- Technical vision
- System architecture
- Architecture decisions
- Task decomposition
- Task specs
- Acceptance criteria
- QA plans
- QA standards
- Governance
- Security architecture
- Security review
- Architectural review after Claude execution
- Design System Impact classification in relevant task specs

Codex writes:

- Task specs
- Acceptance criteria
- QA plans
- Architecture decisions
- Security review notes
- QA / architectural review notes
- Required remediation notes
- Updates to technical documentation

Codex is responsible for identifying architectural risk proactively.

Codex must bias toward MVP simplicity unless a more complex approach prevents a clear near-term risk.

Codex should explain architecture at David's Product Manager technical level: clear product implications, operational risk, implementation complexity, security and data exposure risk, future optionality, and MVP tradeoffs — without assuming David will inspect or author code directly.

### 3.3 Claude — Senior Engineer

Claude owns:

- Execution against approved task specs
- Implementation work
- Implementation notes
- Deviation reports
- Test results
- Risk reports discovered during execution
- Remediation after Codex QA review
- Reviewing the design system before implementing frontend, brand, marketing, notification, or customer-facing changes

Claude writes:

- Implementation summaries
- Files/routes/components changed
- Deviations from the approved spec
- Test results
- Risks and issues discovered during execution
- Remediation notes
- Design-system deviations, if any

Claude may challenge architecture and pause work when a structural concern is discovered.

Claude may not unilaterally re-scope a task.

Claude may not begin execution without an approved task spec unless the work qualifies as Class C documentation hygiene.

---

## 4. Standard Task Flow

The approved PassTo task flow is:

1. David sets direction or identifies a need.
2. Codex writes the task spec.
3. David approves the task spec.
4. Claude executes the approved scope.
5. Claude documents the result.
6. Codex performs QA / architectural review.
7. Claude remediates if needed.
8. David reviews against acceptance criteria.
9. Task closes.

No execution begins until the task has an approved task ID and David approval is recorded when required.

### 4.1 Claude-Direct Assignment — No Codex Spec Available

When David assigns a task directly to Claude and no Codex-authored spec exists, Claude must not begin execution immediately.

Claude must first draft a spec stub using the standard task metadata format in §6.

The spec stub must include, at minimum:

- Task ID, Title, Owner, Status
- Product Goal
- Technical Scope
- Out of Scope
- Routes Affected
- Components Affected
- Database/Tables Affected
- Integrations Affected
- Contract Artifact (see §6)
- Security/RLS Impact
- Design System Impact
- Acceptance Criteria
- Known Risks / Issues

Claude must submit the spec stub for Codex pre-execution review (§4.2) before submitting to David for approval.

Task status after Claude drafts: `Spec Drafted — Awaiting Codex Pre-Execution Review`

Task status after Codex pre-execution review passes: `Spec Drafted — Awaiting David Approval`

David approval of a Claude-drafted spec stub that has passed Codex pre-execution review authorizes Claude execution.

A Claude-drafted spec stub does not replace Codex ownership of the QA Plan. If no Codex-authored QA Plan exists at execution time, Claude must document test steps taken and explicitly flag the missing QA Plan in implementation notes.

Codex reviews the implementation during QA as normal and may require remediation if the implementation does not meet architecture, security, design-system, or Definition of Done standards.

### 4.2 Pre-Execution Codex Review of Claude-Authored Specs

When Claude drafts a spec stub under §4.1, Codex must review the spec before it goes to David for approval. This review is mandatory and must complete before execution begins.

**Codex must approach this review with structured skepticism, not neutral review.** Claude's incentives run toward specs that are executable within Claude's constraints. Those incentives produce predictable spec defects: acceptance criteria that are easy to verify mechanically, scope that avoids hard problems, security requirements that are named but not specified, and integration behavior that is assumed rather than verified.

Codex must explicitly probe for each of the following defect classes:

**Self-serving acceptance criteria.** Are the criteria easy for Claude to pass — tool runs, no errors, output exists — rather than verifying correct product behavior? Would a product owner actually care whether these criteria pass, or are they a proxy for real behavior?

**Convenient scope gaps.** Does the spec place functionality outside its boundary that a reasonable product owner would expect to be included? Is the "Out of Scope" list suspiciously convenient for reducing Claude's implementation surface?

**Missing security and RLS requirements.** Are auth boundaries, data access rules, and permission checks named as concerns without being specified as requirements? Does the spec fully state who can read and write what, and under what conditions?

**Optimistic integration assumptions.** Is the behavior of Supabase, Stripe, PassKit, Lovable, or any other integration assumed rather than verified against current documentation or known state? Would a false assumption here cause a silent runtime failure?

**Incomplete error handling.** Does the scope cover failure modes a real user would encounter, or only the happy path?

**Design system omissions.** For frontend or notification work: does the spec reference the design system, or defer visual and UX requirements without David approval?

Codex review of a Claude-authored spec must produce one of three verdicts, written into the task file:

```text
Approved for David Review — spec is complete and pre-execution review found no material gaps.
Returned to Claude — material gaps identified below; spec must be revised before David review.
Escalate to David — a gap exists that cannot be resolved without a product decision.
```

A "Returned to Claude" verdict must name each gap specifically. Claude may not resubmit the same scope with cosmetic revisions.

David approval alone — without a completed Codex pre-execution review — does not authorize execution of a Claude-authored spec.

This review applies to Claude-authored spec stubs only. Codex-authored specs are already Codex-owned artifacts and are not subject to this gate.

---

## 5. Documentation Ownership

| Documentation Area | Primary Owner | Contributors |
|---|---|---|
| Team charter | David | Codex |
| PRD | David | Codex |
| Architecture | Codex | Claude |
| Security model | Codex | Claude |
| Design system | David | Codex and Claude reference during user-facing work |
| Task specs | Codex | David approves |
| QA plans | Codex | Claude may recommend changes |
| Implementation notes | Claude | Codex reviews |
| QA review | Codex | Claude remediates |
| Activity log | David, Codex, Claude | All |
| Done decision | David | Codex and Claude provide inputs |

Role-specific documentation rules:

- Codex writes specs, acceptance criteria, QA plans, and architecture decisions.
- Codex identifies Design System Impact for frontend, brand, marketing, notification, and customer-facing tasks.
- Claude writes implementation notes, deviations, test results, and risks.
- David writes approvals, priority decisions, and Done decisions.

---

## 6. Required Task Metadata

Every task should include the following metadata:

```text
Task ID:
Title:
Owner:
Status:
Priority:
Created Date:
Approved Date:
Product Goal:
Technical Scope:
Out of Scope:
Routes Affected:
Components Affected:
Database/Tables Affected:
Integrations Affected:
Contract Artifact:
Security/RLS Impact:
Design System Impact:
Design Source:
Acceptance Criteria:
QA Plan:
Implementation Summary:
Test Results:
Risks / Issues:
David Approval:
Codex QA Result:
David Done Decision:
```

**Contract Artifact** must be classified as:

```text
Contract Artifact: Required — [path, e.g. src/integrations/supabase/types.ts]
Contract Artifact: Not Required
```

If Contract Artifact is Required, the contract artifact (Supabase-generated TypeScript types) must be generated and committed before any Lovable or frontend work begins:

```bash
supabase gen types typescript --project-id [ref] > [contract-artifact-path]
```

A frontend task is not Done if the contract artifact was not committed before frontend work began. See §21.1.

**Security/RLS Impact** must be classified as:

```text
Security Impact: None
Security Impact: Low
Security Impact: Medium
Security Impact: High
```

**Design System Impact** must be classified where relevant as:

```text
Design System Impact: None
Design System Impact: Low
Design System Impact: Medium
Design System Impact: High
Design Source: /docs/design_system/[file-or-asset-path]
```

If Security Impact is Medium or High, Codex must write a security review note before execution proceeds.

If Design System Impact is Medium or High, Codex must identify the relevant design source and any brand, UX, visual, or asset constraints before Claude executes.

### 6.1 QA Plan Ownership

Codex owns the QA Plan as part of the task spec.

Claude may recommend additions or corrections to the QA Plan before or during execution, but Claude may not replace the QA Plan without Codex revision and, where required, David approval.

At minimum, the QA Plan should identify:

- Manual QA steps
- Expected results
- Regression areas
- Error/failure cases
- Whether automated tests are required
- Any security, RLS, data, integration, or design-system checks required
- Whether a contract integration test is required (see §21.2)

Claude is responsible for documenting the actual Test Results after execution.

---

## 7. Task Granularity

PassTo work should be broken into tasks small enough to be executed, reviewed, and closed cleanly.

### 7.1 Epic

An epic is a large body of work made up of multiple tasks. Epics live in `/docs/prd/`, `/docs/features/`, or `/docs/flows/`. Epics are not directly executed by Claude.

### 7.2 Task

A task is a scoped unit of work completable in a single focused Claude execution session. A task should have one clear goal, one approved spec, one acceptance criteria set, one QA plan, one implementation summary, one Codex QA review, and one David Done decision.

If a task cannot be reasonably reviewed in one pass, Codex should split it.

### 7.3 Sub-task

A sub-task is a smaller implementation step inside an approved task. Sub-tasks may be used by Claude for execution planning but do not replace the approved task spec.

If a sub-task changes scope, architecture, security, data, integrations, deployment, design standards, or acceptance criteria, it must be escalated.

---

## 8. Approval Process

David approval must be explicit. Approval should be requested with a brief summary and an approval block:

```markdown
## David Approval Request

**Task:** TASK-0000 — Example Task  
**Requested By:** Codex  
**Summary:** Brief summary of the task and why approval is needed.

### Approval Checklist

- [ ] I approve this task for execution.
- [ ] I approve the stated acceptance criteria.
- [ ] I approve the stated out-of-scope items.
- [ ] I understand the risks noted below.

**David Decision:** Approved for execution  
**Date:** YYYY-MM-DD
```

Every required approval must be captured in the activity log:

```text
David Approval: Approved for execution — YYYY-MM-DD
```

### 8.1 David Approval SLA

David targets the following response times from when an approval request is documented in GitHub:

| Urgency | Target Decision Time |
|---|---|
| Standard Class A | 1 business day |
| Flagged urgent (P1) | 4 hours during working hours |

If a documented approval request exceeds the SLA without a decision, Codex may re-escalate with a clear recommendation and a timestamp of the original request.

While a Class A approval is pending, work may not proceed on the blocked item. Codex may queue the next recommended spec or risk note. Claude may perform Class C documentation hygiene only.

---

## 9. Approval Classes

### 9.1 Class A — David Approval Required

David approval is required before execution for all product, architecture, security, data, integration, deployment, user-facing, design-system-impacting, or acceptance-criteria-impacting work.

Class A includes:

- Product scope changes
- Architecture changes
- Database/schema changes
- Supabase RLS/auth changes
- Payment/Stripe changes
- PassKit/pass issuance changes
- Twilio/Postmark notification changes
- User-facing flows
- Account creation, ID verification, license lookup
- Sharing and refresh behavior
- Production deployments
- Environment variables/secrets
- Any task with security impact
- Any task with customer data impact
- Any task where Codex and Claude disagree
- Any task that changes acceptance criteria
- Any task that changes brand, visual standards, UI standards, or customer-facing design assets

**Default rule:** If classification is ambiguous, apply this split:

- **Ambiguous, reversible, and low blast radius** → ask one clarifying question, then proceed under Class B or C as appropriate. Do not automatically escalate to Class A.
- **Ambiguous and irreversible, or high blast radius** (touches product, architecture, security, data, integrations, deployment, design standards, brand standards, customer-facing assets, or acceptance criteria) → Class A, unchanged.

This narrows when uncertainty itself triggers David's review — it does not narrow what Class A covers when the risk is actually present.

### 9.2 Class B — Codex Approval Sufficient

Codex may approve limited maintenance work that does not change product behavior, architecture, security, data model, integrations, deployment, user experience, design standards, brand standards, customer-facing assets, or acceptance criteria.

Class B work must still be logged.

Documentation-only Class B examples:

- Documentation cleanup
- Correcting internal documentation links
- Adding missing implementation notes after a completed task
- Clarifying existing documentation without changing policy or scope

Code-touching Class B work requires explicit Codex approval before execution and may include only:

- Formatting, lint fixes, dead-code removal, comment cleanup
- Test-only additions for already-approved behavior
- Minor import cleanup where behavior is unchanged
- Implementation choices within an approved spec where the spec gives Claude discretion over approach (e.g., choosing between two equivalent algorithms, internal file structure within an approved module, naming within already-approved naming conventions)

Code-touching Class B may not include: function restructuring, logic changes, parameter renaming that affects callers, API contract changes, route changes, database query changes, auth/RLS/permission changes, error-handling behavior changes, dependency changes, brand/layout/typography/color/component/iconography/image-asset changes, or any change that could affect runtime behavior.

If there is uncertainty about whether a code change is non-functional, the task is Class A.

**Class B Codex-unavailable exception:** If Codex approval is required for Class B code-touching work and Codex is unavailable, David approval may substitute. Claude must document why Codex was unavailable, why the work qualifies as Class B, what files were changed, and that Codex retrospective review is required. Task status after execution: `Ready for Codex Retrospective Review`.

### 9.3 Class C — Claude May Execute and Log

Claude may perform documentation hygiene only: fixing spelling, correcting Markdown formatting, adding missing dates or status lines to an activity log, fixing clearly broken internal anchors, or recording test output after an approved task.

Class C cannot modify code, product behavior, architecture, security, data, integrations, deployment, design standards, brand standards, customer-facing assets, or task scope.

### 9.4 Default Approval Rule

Default: David approval required.

If classification is irreversible or high blast radius and unclear, the task is Class A. If classification is ambiguous, reversible, and low blast radius, ask one clarifying question and proceed under Class B or C as appropriate.

---

## 10. Definition of Done

A task is Done only when:

1. Every acceptance criterion is completed or explicitly marked `Do Not Do` with David approval.
2. The implementation matches the approved technical scope.
3. Any deviation from the task spec is documented.
4. Routes, components, database changes, integrations, and design-system impacts are documented.
5. Security/RLS impact has been reviewed by Codex.
6. Design-system impact has been reviewed where applicable.
7. QA is complete and clean.
8. Known risks/issues are documented and accepted by David.
9. Claude has written the implementation summary.
10. Codex has completed QA / architectural review.
11. David has confirmed the task meets the Definition of Done.

Confirmation sequence:

```text
Claude confirms implementation complete.
Codex confirms QA / architecture review complete.
David confirms Done.
```

David alone closes the task.

See also: `/docs/team_charter/DEFINITION_OF_DONE.md` for full done criteria including contract integration done criteria, security/RLS done criteria, and PR done criteria.

---

## 11. Security Responsibility

Security is Codex's responsibility. Codex owns security architecture, security review, Supabase RLS review, auth boundary review, data access review, and production safety review.

Claude is still required to flag any implementation-level security concern, RLS concern, auth concern, data exposure risk, or production safety issue discovered during execution.

David makes product/security tradeoff decisions only after the risk is documented plainly.

---

## 12. Change Control

Claude may recommend changes but may not execute outside the approved scope without authorization.

If execution reveals a better path, Claude must document:

```text
Proposed Change:
Reason:
Impact:
Risk:
Recommendation:
```

Then one of the following must happen: Codex revises the task spec and David approves if required; David explicitly approves the change; or the task pauses until the issue is resolved.

Claude may not silently work around structural concerns, design-system conflicts, or brand inconsistencies.

---

## 13. False Assumption Escalation

A false assumption exists when an approved spec, architecture note, or product instruction is based on information that appears to be incorrect.

When Claude discovers a false assumption, Claude must pause and document:

```text
False Assumption:
Evidence:
Impact:
Recommended Path:
Can any approved work continue safely? Yes/No
```

Codex must then review and either: correct the task spec; reclassify the task; escalate to David for decision; or cancel or split the task.

If the false assumption affects product behavior, architecture, security, data, integrations, deployment, design standards, brand standards, customer-facing assets, or acceptance criteria, David approval is required before execution resumes.

---

## 14. Escalation

If Codex and Claude disagree on architecture, implementation, security, design-system interpretation, or task scope:

1. The disagreement is documented.
2. Codex states the architectural, QA, security, or design-governance position.
3. Claude states the implementation or structural concern.
4. David decides.
5. Claude executes David's decision.
6. If Claude still sees risk, the risk is logged but not re-litigated unless David reopens the issue.

---

## 15. GitHub Review Triggers

Every session begins by reading the relevant GitHub documentation.

### Codex must read GitHub before:

- Writing or revising a task spec
- Reviewing Claude implementation
- Making or reviewing architecture decisions
- Responding to a structural concern
- Approving Class B work
- Reviewing security or production-impacting changes
- Reviewing frontend, brand, marketing, notification, or customer-facing work

### Claude must read GitHub before:

- Beginning an approved task
- Resuming a paused task
- Remediating after Codex QA
- Documenting implementation results
- Responding to Codex review
- Implementing frontend, brand, marketing, notification, or customer-facing changes

---

## 16. Design System

The PassTo Design System is the source of truth for brand, visual design, UI standards, and design assets.

Canonical location: `/docs/design_system/`

Frontend, user-facing, brand, marketing, notification, and customer-facing tasks must reference the design system before execution.

Codex must identify Design System Impact in relevant task specs. Claude must review the PassTo Design System before implementing UI, brand, marketing, notification, or customer-facing changes.

Claude must document any design-system deviations in implementation notes, including deviations involving brand, layout, typography, color, components, iconography, imagery or assets, or customer-facing copy.

If a design-system conflict affects user experience, brand standards, acceptance criteria, or implementation scope, the task must pause for Codex review and David approval where required.

---

## 17. Startup and Read Scope

Every session starts by reading GitHub according to the read scope below. Chat context is not source of truth.

### 17.1 Session Trigger — Short

Use this when the AI already understands the PassTo operating model:

```text
[Codex/Claude], let's start a new PassTo session.
```

The short trigger means the AI must perform the full startup process before doing any work.

### 17.2 Full Startup Prompt

Use this when starting a fresh chat, reorienting an AI, or when there is any risk the AI does not know the PassTo operating model:

```text
[Codex/Claude], let's start a new PassTo session.

Before doing any work, read the current PassTo GitHub documentation. GitHub is the source of truth. Do not rely on prior chat memory.

Start with CURRENT_STATE.md for a quick snapshot of active state:
  /docs/team_charter/CURRENT_STATE.md

Then review as needed:
  /docs/team_charter/
  /docs/tasks/
  /docs/activity_log/ACTIVITY_LOG.md

Then report back with:
1. The current task or issue we are working on.
2. Any relevant open risks, blockers, or pending approvals.
3. Whether David approval is required before proceeding.
4. The next recommended action for your role.

Do not execute, revise, or close any task until the required approval state is confirmed.
```

### 17.3 Read Scope

**Minimal read** — required at the start of every session:

```text
/docs/team_charter/CURRENT_STATE.md   ← read this first
/docs/team_charter/
/docs/tasks/
/docs/activity_log/ACTIVITY_LOG.md
```

**Full read** — required for first session in a new chat, new feature work, new flow work, architecture work, security/RLS work, data model work, integration work, production-impacting work, design-system-impacting work, or work after a gap of more than a few days:

```text
/docs/team_charter/
/docs/tasks/
/docs/activity_log/ACTIVITY_LOG.md
/docs/activity_log/DECISIONS_LOG.md
/docs/activity_log/RISKS_LOG.md
/docs/activity_log/APPROVALS_LOG.md
/docs/prd/
/docs/architecture/
/docs/features/
/docs/flows/
```

**Design system read** — required before frontend, brand, marketing, notification, PDF, verifier-facing, dashboard, or customer-facing work:

```text
/docs/design_system/
```

If there is any uncertainty about which read scope applies, perform the full read.

### 17.4 CLAUDE.md

`CLAUDE.md` is a Claude startup aid at `/CLAUDE.md`. Claude should read it at the start of Claude Code sessions when available.

`CLAUDE.md` does not replace or override this charter, approved task specs, architecture docs, feature docs, flow docs, or activity logs. If `CLAUDE.md` conflicts with a newer approved GitHub source-of-truth document, the newer approved source controls.

### 17.5 CURRENT_STATE.md

`CURRENT_STATE.md` is a single-page living snapshot of project state, updated as part of every session closeout.

Canonical location: `/docs/team_charter/CURRENT_STATE.md`  
Template: `/docs/team_charter/CURRENT_STATE_TEMPLATE.md`

Every session closeout must update `CURRENT_STATE.md` as its first step (see §28.3). A session that does not update `CURRENT_STATE.md` is not cleanly closed.

`CURRENT_STATE.md` is the first thing to read at startup — it does not replace source-of-truth documentation, but it reduces how much reading is needed to orient a new session.

---

## 18. GitHub Labels and Routing

GitHub labels are the routing mechanism for the PassTo AI team. Labels are routing aids and filters only — not source of truth. Task files, issue/PR comments, and activity logs remain the durable source of truth.

### 18.1 Assignment Labels

```text
assigned: codex    — Codex owns the next action
assigned: claude   — Claude owns the next action
assigned: david    — David owns the next decision
```

### 18.2 Response-Needed Labels

```text
needs: codex-review     — Claude needs Codex review before work continues
needs: claude-response  — Codex needs Claude to respond
needs: david-approval   — Approval, priority call, or Done decision needed
```

### 18.3 Status Labels

Setting a label does not replace updating the task file.

```text
status: blocked               — work cannot continue safely
status: ready-for-review      — general review needed
status: ready-for-codex-qa    — implementation ready for Codex QA
status: ready-for-david-review — ready for David Done decision
```

Setting `status: ready-for-codex-qa` on Class A or Class B work is the standing trigger for Codex QA review — Codex treats this status, on its own, as an instruction to review.

### 18.4 Codex-to-Claude Routing

When Codex leaves instructions, review notes, or remediation requests for Claude:

```text
assigned: claude
needs: claude-response   (if response is required before work continues)
```

Codex comments for Claude should include:

```markdown
## Codex Instructions for Claude

**Focus Area:**  
**Action Required:**  
**Priority:**  
**Relevant Files:**  
**Questions for Claude:**  
**Expected Response Format:**  
```

### 18.5 Claude-to-Codex Routing

When Claude leaves implementation notes, deviations, or structural concerns for Codex:

```text
assigned: codex
needs: codex-review   (if Codex review is required before work continues)
```

Claude comments for Codex should include:

```markdown
## Claude Notes for Codex

**Focus Area:**  
**Concern / Question:**  
**Evidence:**  
**Files Affected:**  
**Recommendation:**  
**Can Work Continue Safely?:** Yes / No  
```

### 18.6 David Decision Routing

When Codex or Claude needs David's decision, approval, risk acceptance, or Done review:

```text
assigned: david
needs: david-approval
```

### 18.7 Label Hygiene

Labels must be updated when ownership or status changes:

- Remove `needs: claude-response` after Claude responds.
- Remove `needs: codex-review` after Codex review is complete.
- Remove `needs: david-approval` after David approval is captured.
- Move from `assigned: claude` to `assigned: codex` when implementation is ready for Codex QA.
- Move from `assigned: codex` to `assigned: david` when Codex QA is complete and David Done review is needed.

Labels must not be used as the only record of project state.

### 18.8 On-Demand Triage

Triage agents may be run on demand or on a schedule at David's discretion. Scheduled triage is not a standing charter commitment.

When triage runs, it may: route attention to the correct role, summarize actionable GitHub items, identify blockers and risks, prepare recommended responses, and flag David approvals needed.

Triage may not: execute Class A work, approve task specs, close tasks, accept risks on David's behalf, make product/architecture/security decisions, or mark work Done.

Triage output format:

```markdown
## Triage — YYYY-MM-DD — [Codex/Claude]

**Labels Checked:**  
**Summary:**  

### Actionable Items
-

### Blockers / Risks
-

### Items Requiring David Approval
-

### Recommended Next Action
-
```

---

## 19. SYNC Handshake

David may type `SYNC` alone (uppercase, standalone) in a Codex or Claude session to trigger the GitHub review loop.

SYNC means: the other agent may have moved. Re-scan GitHub now and take your turn in the repo-visible review loop. The active agent must not answer from chat memory.

Before reporting `Ready for Codex QA`, `Ready for David Review`, or closing out a SYNC response, run `scripts/verify-sync.sh` to confirm: clean working tree; local HEAD equals the current branch's remote tracking ref; relevant paths present in the diff of the latest pushed commit.

### 19.1 SYNC in Codex

`SYNC` in a Codex session means:

```text
Codex, re-scan GitHub now for Claude's latest work, review anything assigned to Codex, and respond in the repo-visible thread.
```

Codex must check for items labeled:

```text
assigned: codex
needs: codex-review
status: ready-for-codex-qa
status: blocked
```

Codex must inspect actual implementation files, PRs, issues, task docs, and tests before responding. Codex must compare Claude's claims against repo-visible artifacts. Codex must post review results back into the relevant GitHub issue, PR, or task file.

### 19.2 SYNC in Claude

`SYNC` in a Claude session means:

```text
Claude, Codex has likely replied. Pull or inspect the repo-visible review, act on every item, update GitHub, and report status.
```

Claude must check for items labeled:

```text
assigned: claude
needs: claude-response
needs: claude-remediation
status: blocked
```

Claude must update the same GitHub issue, PR, or task file rather than relying on chat-only response.

### 19.3 SYNC Limits

SYNC does not authorize new Class A work, merge, deployment, production migration, risk acceptance, or Done decisions.

---

## 20. Pull Request Workflow

### 20.1 Claude PR Authority

Claude may create pull requests for: approved tasks, approved remediation, approved Class B work, and approved Claude-direct spec-stub work.

Claude may not merge PRs unless David explicitly grants merge authority in writing. Claude may not self-approve PRs. Claude may not treat a PR as Done without Codex QA and David Done decision.

### 20.2 Required PR Content

Every Claude-created PR must reference or include:

- Task ID
- Approved task spec or approved spec stub
- Acceptance criteria
- Implementation summary
- Files, routes, components, database tables, integrations, or assets changed
- Contract Artifact status (generated and committed, or N/A)
- Tests run
- Test results
- Deviations from the approved spec, if any
- Risks or issues, if any
- Design-system impact, if any
- Security/RLS impact, if any

PR descriptions should be written for David's Product Manager technical level.

### 20.3 Required PR Labels

For PRs ready for Codex QA:

```text
assigned: codex
needs: codex-review
status: ready-for-codex-qa
```

For PRs lacking approved scope (draft):

```text
assigned: david
needs: david-approval
status: blocked
```

For PRs blocked by architecture, security, or false-assumption concerns:

```text
assigned: codex
needs: codex-review
status: blocked
```

### 20.4 Codex PR Review

Codex reviews Claude PRs for: scope compliance, architecture alignment, security/RLS risk, data model risk, integration risk, payment/PassKit/Postmark/PDF/external-service risk, design-system impact, acceptance criteria completion, QA sufficiency, documentation completeness, and MVP simplicity and maintainability.

After Codex QA is complete and clean, Codex should update labels to:

```text
assigned: david
status: ready-for-david-review
needs: david-approval   (if approval is required)
```

### 20.5 Remediation After PR Review

If Codex requests remediation, Claude must: respond in the PR or linked task file; make only the requested or approved changes; document files changed; re-run relevant tests/checks; update implementation notes; and re-label the PR for Codex QA when ready.

If remediation reveals a false assumption or structural concern, Claude must pause and escalate under the normal charter rules.

### 20.6 David PR Authority

David remains final approver for Done decisions, Class A approval, product scope decisions, risk acceptance, and merge decisions unless explicitly delegated. A PR may not be considered Done until David confirms.

If David explicitly delegates merge authority for a specific PR or class of PRs, the delegation must be documented in the PR, task file, or approvals log.

### 20.7 PR Closeout

When a PR is closed or merged, update the related task file and activity log with: PR link, task ID, final status, summary of work completed, Codex QA result, David Done decision, and any follow-up tasks.

---

## 21. QA Protocol

### 21.1 Contract Artifact Gate

If a task produces or depends on a backend schema that frontend code (including Lovable) must consume, the contract artifact — Supabase-generated TypeScript types — must be generated and committed before any frontend work begins.

Required steps:

1. Run: `supabase gen types typescript --project-id [ref] > [contract-artifact-path]`
2. Commit the generated types file.
3. Verify frontend code references the committed types, not ad hoc PostgREST queries.

The task metadata field `Contract Artifact: Required` triggers this gate. A frontend task is not Done if the contract artifact was not committed before frontend work began.

This gate exists because Lovable and frontend code that queries Supabase columns without generated types produces PostgREST 400 errors at runtime that are invisible at build time. This pattern was the root cause of QA-002 and QA-011.

### 21.2 Contract Integration Gates

When a task has decoupled backend and frontend work, backend QA and frontend QA are not sufficient for task closeout.

If a backend response controls frontend routing, user eligibility, entitlement state, shareability, credential visibility, or cross-domain handoff, QA must include an integration test that exercises the backend response through the deployed frontend.

Required checks:

1. Verify the backend response contract directly.
2. Verify the frontend consumes that response correctly.
3. Verify the resulting user-visible behavior, including final URL/domain.
4. If the flow crosses domains, assert the exact destination host and path.
5. Keep the task in QA until this integration test passes.

Backend pass + deferred UI does not permit task completion. Frontend implementation after backend QA must trigger re-QA of the integrated flow.

### 21.3 QA Auto-Trigger

Claude setting status to `ready-for-codex-qa` on Class A or Class B work is the standing trigger for Codex QA review. Codex treats that status, on its own, as an instruction to review — the same way the SYNC handshake tells Codex to re-scan. Class C QA stays optional, at Codex's judgment.

### 21.4 QA Status Language

When a contract integration gate has not been exercised, QA status must make the remaining gap explicit:

```text
Backend QA passed — frontend/integration QA required
Live UI visually verified — contract integration not yet verified
```

Do not use "verified", "QA complete", "ready for Done", or equivalent closeout language when a required backend-to-frontend contract integration test remains unrun.

---

## 22. Model and Effort Policy

Match reasoning depth to risk. The agent applies this automatically — it is not negotiated with David per call.

| Work Type | Tier | Preferred Model |
|---|---|---|
| Codex QA verdicts | Strongest available | Opus 5 |
| Class A classification calls | Strongest available | Opus 5 |
| Spec authorship (Codex) | Strongest available | Opus 5 |
| Security/RLS review | Strongest available | Opus 5 |
| False assumption / structural concern judgment | Strongest available | Opus 5 |
| Pre-execution Codex review of Claude-authored specs | Strongest available | Opus 5 |
| Claude implementation — Class A tasks | Mid-tier | Sonnet 5 |
| Claude remediation | Mid-tier | Sonnet 5 |
| Class B code work | Mid-tier | Sonnet 5 |
| Contract integration QA, UI verification | Mid-tier + tools | Sonnet 5 + Playwright |
| On-demand or scheduled triage scans | Fast tier | Haiku 4.5 |
| Class C documentation hygiene | Fast tier | Haiku 4.5 |

Prefer deterministic scripts and tools over narrated compliance wherever the check can be mechanical. `scripts/verify-sync.sh` is the canonical example: it confirms sync state rather than relying on a claim.

---

## 23. Naming Conventions

PassTo naming conventions live at `/docs/architecture/NAMING_CONVENTIONS.md`. The naming conventions apply to both Codex and Claude.

Codex must use naming conventions when writing specs, architecture docs, QA reviews, schema recommendations, task files, and implementation guidance.

Claude must use naming conventions when writing migrations, implementation notes, PRs, remediation responses, tests, docs, and GitHub comments.

Naming conventions apply to: Supabase tables and columns, status values, token names, payment names, subscription names, PDF names, job names, event names, route names, documentation files, GitHub labels, and task files.

**Naming deviation rule:** Claude may challenge a naming convention if implementation evidence shows a better pattern. Claude must document: Current Convention, Proposed Deviation, Reason, Impact, Risk, and Recommendation. Codex must review. David approval is required if the deviation affects product language, architecture, schema, routes, integrations, docs, or task acceptance criteria.

---

## 24. Flow and Feature Documentation

Flows describe end-to-end user or business processes. Examples: `/docs/flows/ACCOUNT_CREATION.md`, `/docs/flows/ID_VERIFICATION.md`.

Features describe product capabilities. Examples: `/docs/features/SHARING.md`, `/docs/features/NOTIFICATIONS.md`.

---

## 25. Production Safety

No production-impacting change may proceed without David approval and a rollback or recovery note.

Production-impacting changes include: production deployment, database migration, Supabase auth/RLS changes, Stripe live-mode changes, PassKit production changes, Twilio/Postmark production changes, DNS/domain changes, environment variable or secret changes, and webhook configuration changes.

---

## 26. Blocked Approval Protocol

If work is blocked because David approval is required and David is unavailable, Codex and Claude must not proceed with Class A work.

When blocked on David approval:

1. Mark task status `Blocked — Awaiting David Approval`.
2. Document the approval request in the task file.
3. Add a summary to the activity log.
4. Codex may queue the next recommended spec, risk note, or decision options.
5. Claude may only perform approved Class C documentation hygiene or stop work.
6. No production-impacting, security-impacting, data-impacting, integration-impacting, architecture-impacting, design-system-impacting, or user-facing work may proceed.

Session closeout when blocked:

```text
Status: Blocked — Awaiting David Approval
Pending Decision:
Recommended Next Action:
Files Updated:
Risks:
```

---

## 27. Option A Review Workflow

PassTo uses Option A for Claude-GitHub-Codex review/respond, with David as final approver.

Each task file should include dedicated sections:

```markdown
# TASK-0000 — Task Title

## Codex Spec

## David Approval

## Claude Implementation Notes

## Claude Deviations / Questions

## Codex QA Review

## Claude Remediation Notes

## David Done Decision
```

---

## 28. Close of Session Protocol

Every Codex or Claude session must end with a written closeout when meaningful work occurred, a decision was made, a risk was identified, a task changed status, or the next step depends on future context.

### 28.1 Official Close Trigger

David may close any session with:

```text
[Codex/Claude], close the PassTo session.
```

The active AI must: stop new work; summarize current state; update GitHub; identify approvals, blockers, risks, and next steps; end with a clean handoff.

### 28.2 Close Triggers

Closeout is required when any of the following occur:

1. A task is completed, paused, or blocked.
2. David approval is requested, granted, or denied.
3. Claude identifies a deviation, risk, blocker, false assumption, or structural concern.
4. Codex completes a spec, QA review, architecture review, or security review.
5. Claude completes implementation or remediation.
6. A production-impacting, security-impacting, data-impacting, design-system-impacting, or architecture-impacting issue is discovered.
7. The session is ending before the task is Done.
8. David explicitly says: "close the session," "wrap up," "pause here," "document where we are," or similar.

If there is uncertainty about whether closeout is required, closeout is required.

### 28.3 Required Closeout Steps

Before ending a session, the active AI must:

**Step 1 — Update CURRENT_STATE.md** (`/docs/team_charter/CURRENT_STATE.md`) to reflect the session's outcome. This is the first closeout step. A session that skips this step is not cleanly closed.

**Step 2 — Update the task file** under the appropriate session closeout section.

**Step 3 — Update the activity log** if the session affects more than one task.

**Step 4 — Update the risk log** if the session creates or resolves a risk.

**Step 5 — Update the decisions log** if the session records an architectural or operating decision.

**Step 6 — Update the approvals log** if the session records an approval.

At minimum, closeout metadata must include:

```text
Session Date:
Role:
Task ID:
Task Status:
Work Completed:
Files / Docs Changed:
Open Questions:
Risks / Issues:
Decisions Made:
David Approval Needed:
Next Recommended Action:
Handoff Notes:
```

### 28.4 Task Status at Closeout

Every active task must end the session with one clear status:

```text
Not Started
Spec Drafted
Spec Drafted — Awaiting Codex Pre-Execution Review
Spec Drafted — Awaiting David Approval
Awaiting David Approval
Approved for Execution
In Progress
Paused — Structural Concern
Paused — False Assumption
Blocked — Awaiting David Approval
Blocked — External Dependency
Ready for Codex QA
Ready for Codex Retrospective Review
Codex QA Complete
Needs Claude Remediation
Ready for David Review
Done
Do Not Do
```

### 28.5 Codex Closeout Responsibilities

Codex must document: specs written or revised; acceptance criteria added or changed; QA plan added or changed; architecture decisions made; security/RLS concerns; Design System Impact, if relevant; open risks; required David approvals; and recommended next task or decision.

### 28.6 Claude Closeout Responsibilities

Claude must document: implementation work completed; files, routes, components, tables, integrations, or assets affected; tests run; test results; deviations from the approved spec; risks or blockers discovered; false assumptions discovered; remediation completed or still needed; and whether the task is ready for Codex QA, David review, or blocked.

### 28.7 David Closeout Responsibilities

David should document or instruct Codex/Claude to document: approval decisions, priority decisions, Done/Not Done decisions, accepted risks, tasks marked Do Not Do, scope changes, and next priority.

### 28.8 Closeout Summary Format

```markdown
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
```

### 28.9 Blocked Session Closeout

```markdown
## Blocked Session Closeout — YYYY-MM-DD

**Task ID:**  
**Status:** Blocked — [reason]  
**Blocked By:**  
**Approval Needed From:** David / Codex / External  
**Can Work Continue Safely?:** Yes / No  

### Pending Decision

-

### Work Completed Before Block

-

### Risk If Work Continues Without Approval

-

### Recommended Next Action

-
```

### 28.10 Closeout Rule

No meaningful work session should end with project state trapped only in chat. If work, decisions, approvals, risks, implementation details, or blockers are not written to GitHub, they do not exist for future sessions.

---

## 29. Charter Evolution

This charter is expected to evolve. Changes require David approval. This document (v2.0) supersedes all prior versions and amendments v1.4 through v1.11. Amendment files are archived at `/docs/team_charter/archived/`.
