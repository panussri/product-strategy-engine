# Branch Task Engine — Product Discovery

**Status:** Exploration / Pre-PRD
**Last updated:** 2026-04-01
**Working title:** Branch Task Engine (name TBD)

---

## Problem Statement

The branch network runs on informal direction — managers relay instructions verbally or via LINE, staff self-prioritize work without a unified system, and there is no reliable way to know whether a task was done, when, or what the outcome was. As the portfolio grows and the product mix expands (Pico, digital), the organization needs a structured way to push specific work to specific people, track completion against defined criteria, and escalate automatically when things fall through.

This module closes that gap: a workflow engine that turns management intent into atomic branch tasks, enforces completion through system signals rather than self-reporting, and feeds behavioral data back up the hierarchy for strategy calibration.

---

## Target Users

| Role | Relationship to this module |
|---|---|
| Product Ops (HQ) | Configures task catalog, escalation chains, broadcasts automated task rules |
| Sales Management (HQ) | Broadcasts sales campaigns and target-driven tasks to branches |
| Area Manager (AM) | Views area-level task dashboard, assigns ad-hoc tasks to branch staff |
| Regional Manager (RM) | Assigns ad-hoc tasks to branch staff within their region |
| Branch Manager (BM) | Receives and executes tasks, views branch task status |
| Credit Officer (CO) | Primary executor — receives, works, and closes tasks |

---

## Access Surface

This module is not mobile-only. Branch staff need it on both surfaces depending on context.

| Surface | Who | Use |
|---|---|---|
| Branch Mobile App | CO, BM, AM | View task queue, execute and close tasks in the field |
| PC Web (branch) | CO, BM | Full task view at branch desk |
| PC Web (area/HQ) | AM, RM, HQ ops | Dashboard, task assignment, catalog management |

The mobile and web views consume the same task data — no divergence in task state between surfaces.

---

## Core Concepts

### Task

The atomic unit of work. A task is always:
- Tied to a **specific account or customer**
- Assigned to a **branch** (not an individual — any eligible branch staff can pick it up)
- Created from a **task template** (defines name, group, completion rule, deadline logic)
- Has a **status**: Open → In Progress → Completed / Failed / Cancelled

Tasks are small and specific by design. The goal is high data granularity — many small tasks produce more behavioral signal than a few large ones.

**Task ownership within a branch:** Tasks are visible to all eligible branch staff. Once a CO or BM sets a task to In Progress, they become the acting owner. If no one picks up a task before its deadline, the task fails and escalation triggers as normal. AM is notified of unclaimed tasks beyond a configurable aging threshold (e.g., >50% of deadline elapsed with no pickup). This prevents the "someone else will do it" gap without removing branch-level flexibility.

### Task Template

Defined and maintained by HQ. Each template specifies:

| Field | Description |
|---|---|
| Name | Human-readable task name (e.g., "Call for PTP") |
| Group | Category (e.g., Collection, Sales, Onboarding, Document) |
| Completion rule | System-signal or manual close |
| System signal | Which CRM/LOS event closes this task (if applicable) |
| Manual close eligible | Yes / No |
| Default deadline | e.g., same day, 3 days, 7 days |
| Escalation trigger | What happens when this task fails |
| Task category | **Operational** (standard) or **Compliance-critical** |
| Visibility | Branch-level (all branch staff) or Personal (assigned individual only) |

**Task category distinction:** Compliance-critical tasks (e.g., AMLO documentation follow-up, Debt Collection Act visit confirmation) are system-signal close only — manual close is not permitted regardless of other template settings. These templates require legal/compliance sign-off before publishing to catalog. Operational tasks follow standard completion rules.

HQ can add new templates at any time. Templates cannot be edited by AM/RM — only HQ.

### Task Groups (initial catalog)

**Collection:**
- Call for PTP
- Reminder call
- Visit for payment
- Visit for repo
- *(extensible)*

**Sales:**
- Cross-sell outreach call
- Pre-approved offer follow-up
- *(extensible)*

**Loan Origination:**
- Document collection follow-up
- Collateral inspection
- *(extensible)*

**General / Ad-hoc:**
- Simple tasks — manually closeable

---

## Completion Logic

Completion is **system-enforced** wherever a definitive signal exists. CO/BM cannot manually close a task that has a system-completion rule.

| Task | Completion signal | Source |
|---|---|---|
| Call for PTP | PTP logged | CRM |
| Visit for payment | Payment received | CRM |
| Visit for repo | Repo event logged | CRM |
| Reminder call | Manual close by CO/BM | App / Web |
| Simple ad-hoc task | Manual close by CO/BM | App / Web |
| Sales / outcome-oriented | Loan booked or Master Data event | Template-defined |
| Sales / process-oriented | LOS workflow stage transition | Template-defined |

**Signal type is a template field.** When HQ creates a task template, they specify whether completion is triggered by a Master Data/LOS outcome event (e.g., loan booked — for tasks where the goal is the result) or a LOS workflow stage transition (e.g., address verification complete — for tasks where the goal is a process step). CRM is the primary source for all collection-related signals.

**Sales task nuance:** Sales tasks have a long horizon (weeks to months). Task persists even if the customer briefly crosses into delinquency during the sales cycle. Deadline logic for sales tasks is defined per template and should reflect realistic sales cycles.

### Task Lifecycle

```
Open
 ├── Picked up by CO/BM → In Progress
 │    ├── System signal received → Completed
 │    ├── Manual close (if eligible) → Completed
 │    ├── Deadline crossed without completion → Failed → [escalation triggered]
 │    └── Cancelled by supervisor → Cancelled (not a failure)
 └── Deadline crossed without pickup → Failed → [escalation triggered]
```

**Cancelled ≠ Failed.** Supervisor cancellation is a management decision, not an execution failure. It does not penalize the branch or CO in any reporting.

---

## Escalation Engine

Failure is not a dead end — it is a trigger. HQ defines escalation chains per task group. When a task fails, the system automatically creates the next task in the chain.

**Example — Collection escalation:**
```
Call for PTP → [fail] → Reminder Call → [fail] → Visit for Payment → [fail] → [AM approval gate] → Visit for Repo → [fail] → [HQ escalation flag]
```

**Rules:**
- Escalation chains are defined by HQ only
- AM/RM cannot override or skip steps in the chain
- Each step in the chain is a new task — same account, next template in sequence
- The chain terminates at the last defined step; final failure raises an escalation flag for HQ/AM review

**Repo task — manually generated only (non-negotiable):**
The system does not auto-create a Visit for Repo task at any point in the escalation chain. Repo tasks are created manually by AM only — the chain terminates before reaching repo. AM creates the repo task after confirming all legal pre-conditions (notice period, cure period, collateral eligibility, documentation) through their own operational process outside the system. Rationale: Visit for Repo has legal pre-conditions that must be confirmed by a person with authority. Auto-creation at any escalation step — even with a gate — creates Debt Collection Act and civil liability exposure for the company as the directing party.

**Contact frequency enforcement:**
The system tracks outbound contact task volume per account in a rolling 7-day window. If contact frequency approaches Debt Collection Act limits, the system blocks creation of new contact tasks for that account and notifies AM. HQ configures the threshold. This is a system-level control, not a policy note.

**Chain validation and loop detection:**
All escalation chains are validated at publish time: no circular references, no chains that reference deleted templates, maximum chain depth enforced. Chain length is capped at 5 steps — HQ cannot configure chains beyond this limit. An account cannot accumulate unlimited open tasks from a misconfigured chain — loop detection at the engine level prevents runaway task generation.

**Exception accounts — chain suspension:**
The following account flags cause the standard escalation chain to pause and route to AM review instead of continuing: disputed account, active hardship declaration, pending restructuring application, active complaint filed. Chain resumes only after AM explicitly clears the flag. See Exception Pathways section.

---

## Exception Pathways

Some accounts must not follow the standard escalation chain without human review. The system recognizes the following exception states, sourced from CRM:

| Exception flag | Source | System behavior |
|---|---|---|
| Disputed account | CRM flag | Escalation chain pauses; AM notified; tasks can still be assigned manually by AM |
| Hardship declaration | CRM flag | Escalation chain pauses; AM notified |
| Restructuring application pending | LOS status | Escalation chain pauses; AM notified |
| Active complaint filed | CRM flag | Escalation chain pauses; task creation restricted to AM-assigned only |

Exceptions do not delete existing open tasks — they pause auto-creation of new tasks. AM can cancel existing tasks, manually assign modified tasks, or clear the exception flag when resolved. Exception states are visible in CO task queue and AM dashboard.

---

## Task Assignment

Three sources of task creation:

### 1. Automated (HQ-defined rules)
HQ configures rules that auto-generate tasks based on account conditions. Examples:
- Account reaches X DPD → auto-create "Call for PTP" task for that account's branch
- Pre-approved offer activated for customer → auto-create "Cross-sell outreach call"

Rules are configured in the HQ ops interface. No manual intervention needed once rules are live.

### 2. Broadcast (HQ manual)
HQ or Sales Management manually pushes a task to a selection of branches (by region, area, or all) tied to a specific campaign or initiative. Bulk creation.

### 3. Ad-hoc (AM/RM direct assignment)
AM or RM selects a task template from the catalog, selects the account, and assigns to a branch. Designed for one-off situations. Cannot create tasks outside the HQ-defined catalog.

---

## Dashboard

Task data surfaces as a real-time dashboard for each role:

**CO / BM (branch view):**
- My task queue — outstanding tasks, sorted by priority (DPD, deadline proximity)
- Tasks due today vs. this week
- Overdue / failed tasks
- Completed tasks (today, this week)

**AM (area view):**
- All branch queues aggregated
- Tasks by status across branches
- Failed tasks and active escalations
- Branch comparison — who is executing, who is lagging

**HQ ops view:**
- Portfolio-level task completion rates by group and template
- Escalation frequency by task type (which tasks fail most — strategy signal)
- Branch/area performance on task execution
- Template effectiveness over time

---

## Data Strategy

The granularity of atomic tasks is intentional. Each task creates a data point on:
- Was the action taken?
- How long did it take?
- What was the outcome (system signal)?
- How many escalation steps were needed to resolve an account?
- Which task templates fail most often?

This feeds upward: HQ uses aggregate patterns to adjust escalation chains, tune automation rules, and calibrate campaigns. The task engine is both an operational tool and a behavioral data collection layer.

---

## Integration Dependencies

| System | Purpose |
|---|---|
| CRM | PTP logging (completion signal), interaction history, call logging |
| LOS | Payment events (completion signal), loan booking events, account DPD status |
| Branch Mobile App | CO/BM task execution on mobile |
| Auth / HRIS | Role-based access, branch/area/region mapping for assignment scoping |

---

## Launch Sequencing

This product has a hard dependency on CRM and LOS being stable, production-grade signal sources. System-enforced completion is only as reliable as the events it consumes.

**Launch gates — must be met before production rollout:**
1. Each completion signal (PTP logged, payment received, repo event, LOS stage transition, loan booked) must be demonstrated firing reliably in a representative test workflow — not just defined in a spec.
2. CRM data entry behavior at branch level must be validated — if COs are not logging PTPs in CRM in practice, system-enforced completion for Call for PTP is non-functional.
3. Exception account flags (disputed, hardship, restructuring, complaint) must be queryable from CRM/LOS before chain suspension logic can operate.

**Recommended launch sequence:**
- **Phase 1:** Manual-close-only task engine — CO receives tasks, closes manually, basic queue and dashboard. No system-enforced signals. This phase builds the habit and validates the UX before enforcement turns on.
- **Phase 2:** System-enforced completion for each task type turns on template-by-template as each signal is validated in production. Collection tasks first (PTP, payment) since those signals are highest-value and most critical to validate.
- **Phase 3:** Automated task creation rules (DPD triggers, campaign broadcasts) go live once Phase 2 signals are stable.

---

## Compliance Requirements

The following are non-negotiable requirements before go-live:

1. **DPIA (Data Protection Impact Assessment):** Required under PDPA for the automated escalation engine, which processes personal financial data to generate operational decisions about individual debtors. Must document lawful basis, purpose limitation, and automated decision-making analysis. Must be completed before Technical Brief is finalized.

2. **Debt Collection Act contact frequency enforcement:** System-level (not policy-level) contact frequency counter per account. Hard block on task creation when frequency limit is approached. Threshold configurable by HQ, auditable.

3. **Visit for Repo human gate:** System-enforced, no exceptions. AM-level approval required before repo task enters CO queue.

4. **BOT supervisory notification:** Within 30 days of go-live, brief BOT relationship team. Frame as compliance upgrade from unstructured LINE/verbal ops to structured, auditable workflow.

5. **Audit trail specification:** Immutable, server-timestamped, role-attributed, retained per BOT record-keeping requirements (minimum 5 years). Separate from application logs — dedicated append-only store. Must be exportable for regulatory examination.

---

## What This Module Does NOT Do

- Does not replace CRM — interaction logs still go to CRM; task completion merely reads CRM signals
- Does not make credit decisions — escalation in collections means more intense outreach, not repo authority
- Does not grant repo authority — Visit for Repo is a task assignment; actual repo requires legal process outside this system
- Does not manage approvals — loan and restructure approvals remain in LOS / Branch Mobile App exception feed
- Does not track individual CO performance as a punitive metric in v1 — behavioral data is for HQ aggregate strategy and pattern analysis. Individual CO attribution exists in the audit trail but is restricted to HQ-level access. AM-level dashboards show branch-level aggregates, not individual CO breakdowns.

---

## Offline Behavior

COs operate across 55 provinces including rural areas with unreliable connectivity. Task queue must be viewable and actionable offline. Offline behavior rules:

- Task list and account details: cached for offline read
- Task status changes (In Progress, manual close): queue locally, sync when connectivity returns
- System-signal completions: these require connectivity to receive — task stays open offline until signal is received on sync
- CO can see which actions are pending sync

Offline behavior must be specified in the Technical Brief in detail. Fake completions logged from a desk after-the-fact are a data quality risk — the offline model must log the timestamp of the action, not the timestamp of sync.

---

## Open Decisions

| # | Question | Decision |
|---|---|---|
| 9 | Adoption forcing function — what makes the task engine unavoidable for COs? | **Closed.** Adoption is forced top-down: task completion rate is the primary metric by which AM and RM performance is monitored. AM/RM accountability for their branch/area completion rate makes the tool unavoidable — if their branches don't complete tasks, they are the ones visible to the organization. |
| 10 | Maximum escalation chain depth configuration — what is the system default? | **Closed — capped at 5.** Chain length is capped at 5 steps. HQ cannot configure chains beyond 5. Defensible to BOT and prevents queue flooding at branch level. |
| 11 | CRM/LOS scope collision — is the CRM team building any task or activity tracking? | **Closed — scope is distinct.** CRM owns the interaction data store and all from-source event processing. The task engine only consumes events that CRM has already processed and validated. No overlap in scope. Boundary is system-to-system, not team-to-team. |
| 12 | Repo task legal pre-condition checklist — what fields must AM confirm before approving? | **Closed — repo task is manually generated.** Visit for Repo task is not auto-created by the escalation chain. AM manually generates the repo task after confirming legal pre-conditions outside the system. The AM approval gate applies to a manual action, not a system prompt. Legal pre-condition checklist is an operational process, not a system field set. |
| 1 | Sales task completion signal | **Closed — template-defined.** Each template specifies what signal to watch: Master Data event (e.g., loan booked) for outcome-oriented tasks; LOS workflow stage transition for process-oriented tasks (e.g., address verification). Signal type is a field on the template. |
| 2 | Repo task completion signal | **Closed — CRM is primary signal source.** Repo event must land in CRM; CRM signal closes the task. Same rule applies to all collection tasks. |
| 3 | Maximum escalation chain length | **Closed — no cap.** HQ defines chains of any length. |
| 4 | AM/RM cancellation scope | **Closed — any task within their scope.** AM/RM understand their branch landscape better than HQ. They can cancel any task under their area/region, not limited to tasks they personally assigned. |
| 5 | CO notification on auto-escalation | **Closed — yes.** CO is notified when their task auto-escalates to the next step in the chain. |
| 6 | Task visibility within branch | **Closed — template-level control.** Most tasks are branch-level and visible to all branch staff. Tasks flagged as personal on the template are visible only to the assigned individual. Template defines which model applies. |
| 7 | HQ broadcast targeting | **Closed — all levels.** HQ can target by region, area, branch, or account segment. Each level has its own targets. |
| 8 | Individual CO performance data | **Closed — actor attribution via audit trail.** Every completion event records the actor (the CO who logged the PTP, confirmed the payment, etc.). CO-level data is derivable from actor logs without surfacing as a punitive in-product scorecard. Data is available for HQ analysis; how it is presented is a dashboard design decision, not a data availability problem. |
