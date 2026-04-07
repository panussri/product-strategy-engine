# Product Requirements Document
## Branch Task Engine

**Version:** 1.1
**Status:** In Review
**Date:** 2026-04-01
**Owner:** Product Management

---

## 1. Overview

### 1.1 Background

The branch network currently runs on informal direction. Managers relay work instructions verbally or through LINE. Branch staff self-prioritize without a unified system, and there is no reliable mechanism to confirm whether a task was completed, when it was completed, or what the outcome was. As the portfolio grows and the product mix expands to include Pico Finance and digital origination, coordination failures compound: missed collection contacts go undetected until accounts worsen, campaign execution is unverifiable, and management visibility is limited to whatever COs choose to report.

The Branch Task Engine closes this gap. It is a workflow engine that turns management intent — from HQ, Area Managers, and Regional Managers — into atomic tasks assigned to specific accounts at specific branches. Completion is enforced through system signals where definitive evidence exists, rather than through staff self-reporting. All task lifecycle events are captured in an immutable audit trail. The behavioral data generated as a byproduct feeds upward for management strategy and portfolio analytics.

This product has a confirmed dependency relationship with the Branch Mobile App (PRD v1.3). Both products must be roadmap-sequenced together — the task engine's primary CO execution surface is the Branch Mobile App.

### 1.2 Product Vision

A structured, auditable work engine that puts the right task in front of the right branch staff at the right time, closes it with a verifiable signal where possible, escalates automatically when it fails, and gives every level of the hierarchy the visibility they need to manage execution without relying on LINE or verbal direction.

### 1.3 Scope of This Document

This PRD covers v1 of the Branch Task Engine. It defines requirements for all six user roles: CO, BM, AM, RM, HQ Ops, and Sales Management. It covers functionality across three delivery phases:

- **Phase 1:** Manual-close-only task engine — build habit, validate UX
- **Phase 2:** System-signal enforcement per template, template-by-template rollout
- **Phase 3:** Automated task creation rules and broadcast campaigns

---

## 2. Goals

### 2.1 Business Goals

- Replace informal LINE/verbal task direction with a structured, auditable workflow that scales with portfolio growth
- Enforce collection escalation timing through system logic, reducing time-to-escalation on delinquent accounts
- Create a behavioral dataset on branch task execution that no competitor with a looser field network can replicate
- Demonstrate compliance-grade operational controls to BOT and PDPC: auditable, time-stamped, role-attributed task records

### 2.2 Success at 6 Months (Phase 1 + Phase 2 Live)

| Metric | Target |
|---|---|
| Task completion rate (all branches) | ≥70% of open tasks closed within deadline |
| AM dashboard adoption | ≥85% of AMs reviewing area task dashboard daily |
| System-signal enforcement active | ≥3 task templates live with system-close (PTP, payment received, LOS stage transition) |
| False escalation rate | ≤5% of escalations triggered erroneously (signal misfires) |
| Unclaimed task rate | ≤10% of tasks reach AM aging notification without any CO picking them up |

### 2.3 Success at 12 Months (Phase 3 Live)

| Metric | Target |
|---|---|
| Task completion rate (all branches) | ≥80% of open tasks closed within deadline |
| Automated task creation coverage | ≥80% of collection tasks auto-generated from DPD triggers (no manual AM creation required) |
| Escalation chain utilization | ≥60% of failed tasks triggering next-step escalation automatically |
| Repo task compliance rate | % of AM-generated repo tasks that Legal/Compliance subsequently confirms met legal pre-conditions — target: 100%. Tracked operationally by Legal/Compliance, not by the system. Response time is not a success metric for this gate. |
| Data quality — action timestamps | ≥99% of task state changes bear action-time timestamps, not sync-time timestamps |

### 2.4 Non-Goals

- Does not replace CRM — interaction logs continue to be stored in CRM; the task engine only reads CRM signals
- Does not make credit decisions — escalation in collections means more structured outreach, not credit authority
- Does not grant repo authority — Visit for Repo is a task assignment; legal repo process is entirely outside this system
- Does not manage loan or restructure approvals — those remain in LOS and Branch Mobile App exception feed
- Does not expose individual CO performance as a punitive metric in v1 — CO attribution exists in the audit trail restricted to HQ-level access; AM dashboards show branch-level aggregates only
- Does not replace CRM task or activity tracking — scope boundary is explicit: task engine consumes CRM-processed events; CRM owns the interaction data store

---

## 3. Users

### 3.1 User Roles

| Role | Approx. Count | Primary Access Surface | Relationship to Task Engine |
|---|---|---|---|
| Credit Officer (CO) | ~2,000 | Branch Mobile App + PC Web (branch) | Primary executor — receives, works, and closes tasks |
| Branch Manager (BM) | One per branch (~1,000) | Branch Mobile App + PC Web (branch) | Receives and executes tasks; views branch task status; may cancel tasks within branch |
| Area Manager (AM) | Oversees 10–16 branches | PC Web (area) + Branch Mobile App | Views area dashboard; assigns ad-hoc tasks; manually generates repo tasks; cancels tasks within area; manages escalations |
| Regional Manager (RM) | Oversees multiple areas | PC Web (area) | Assigns ad-hoc tasks within region; views regional dashboard |
| HQ Ops | Small team | PC Web (HQ) | Configures task catalog, escalation chains, automated rules; views portfolio dashboard |
| Sales Management (HQ) | Small team | PC Web (HQ) | Broadcasts sales campaign tasks; views sales task performance |

### 3.2 Organisational Hierarchy

```
Region
└── Area  ← AM/RM scope
    └── Branch  ← BM/CO scope (atomic operational unit)
        └── User  ← actor (audit trail) — not task owner
```

### 3.3 Data Ownership Model

Tasks are owned at the **branch level**, not the individual. This prevents the "someone else will do it" problem while preserving branch-level flexibility.

- All eligible branch staff can view and pick up any task assigned to their branch
- Once a CO or BM sets a task to In Progress, they become the acting owner for that task
- The actor is recorded on every state change for audit purposes
- Tasks flagged as Personal on the template are visible only to the assigned individual (exceptions to branch-level visibility)

---

## 4. Access Surfaces

| Surface | Who | Use |
|---|---|---|
| Branch Mobile App | CO, BM, AM | View task queue, execute and close tasks in the field; offline-capable |
| PC Web (branch view) | CO, BM | Full task view at branch desk |
| PC Web (area/HQ view) | AM, RM, HQ Ops, Sales Management | Dashboard, task assignment, catalog management, broadcast |

Task state is consistent across all surfaces. There is no divergence in task data between mobile and web.

---

## 5. User Stories

### Credit Officer (CO)

| # | User Story | Phase |
|---|---|---|
| CO-1 | As a CO, I need to see all tasks assigned to my branch in a single queue sorted by priority so that I know what to work on first without needing to ask my BM. | 1 |
| CO-2 | As a CO, I need to pick up a task and set it to In Progress so that my branch team knows it is being handled and I am accountable for closing it. | 1 |
| CO-3 | As a CO, I need to close a manually closeable task with a required outcome note so that there is a record of what happened, not just that a box was ticked. | 1 |
| CO-4 | As a CO, I need to view and work my task queue offline so that a poor signal in the field does not stop me from executing. | 1 |
| CO-5 | As a CO, I need to see which of my actions are pending sync when I am offline so that I know my work has been captured and will not be lost. | 1 |
| CO-6 | As a CO, I need to be notified when a task I was working has auto-escalated to the next step so that I understand the account status without having to check manually. | 2 |
| CO-7 | As a CO, I need the system to close a task automatically when I log a PTP in CRM so that I do not have to duplicate effort across two systems for the same action. | 2 |
| CO-8 | As a CO, I need to see exception flags on accounts in my queue (disputed, hardship, restructuring, complaint) so that I know before I contact a customer that standard escalation is paused. | 2 |

### Branch Manager (BM)

| # | User Story | Phase |
|---|---|---|
| BM-1 | As a BM, I need to see my branch's full task queue — all COs' tasks — so that I can identify gaps and coach staff without waiting for a report. | 1 |
| BM-2 | As a BM, I need to cancel a task when a management decision makes it no longer relevant so that my branch's metrics are not penalized for a situation outside CO control. | 1 |
| BM-3 | As a BM, I need to see which tasks are overdue and unclaimed so that I can intervene before an escalation fires. | 1 |
| BM-4 | As a BM, I need to see completion trend for my branch over the current week so that I can identify if we are falling behind before the AM notices. | 1 |

### Area Manager (AM)

| # | User Story | Phase |
|---|---|---|
| AM-1 | As an AM, I need to see task completion rates for every branch in my area in a single view so that I can identify which branches need attention without visiting each one. | 1 |
| AM-2 | As an AM, I need to assign an ad-hoc task to a specific branch by selecting from the HQ-approved template catalog so that I can direct one-off work without going outside the system. | 1 |
| AM-3 | As an AM, I need to cancel any task within my area — regardless of whether I created it — so that I can act on local knowledge about an account without being blocked by a chain I did not configure. | 1 |
| AM-4 | As an AM, I need to be notified when a task in my area has been unclaimed beyond the aging threshold so that I can intervene before it fails with no record of attempted pickup. | 1 |
| AM-5 | As an AM, I need to be notified when an escalation chain in my area has been suspended due to an exception account flag so that I can decide whether to manually assign modified tasks or clear the flag. | 2 |
| AM-6 | As an AM, I need to manually generate a Visit for Repo task for a specific account after I have confirmed legal pre-conditions are met outside the system so that the task only enters the CO queue when it is legally permissible. | 2 |
| AM-7 | As an AM, I need to see branches with abnormally high task cancellation rates flagged so that I can investigate whether cancellations are legitimate management decisions or metric protection behavior. | 2 |
| AM-8 | As an AM, I need to see failed tasks and active escalations across my area so that I can track which accounts are deteriorating and where to focus oversight. | 2 |

### Regional Manager (RM)

| # | User Story | Phase |
|---|---|---|
| RM-1 | As an RM, I need to see task completion rates aggregated at the area level across my region so that I can hold AMs accountable for their branch execution without reviewing each branch individually. | 1 |
| RM-2 | As an RM, I need to assign an ad-hoc task to a branch within my region by selecting from the HQ-approved catalog so that I can direct specific work without creating a separate communication chain. | 1 |
| RM-3 | As an RM, I need to cancel tasks within my region so that I can exercise appropriate operational authority over my territory. | 1 |
| RM-4 | As an RM, I need to see escalation frequency by task type across my region so that I can identify systemic execution gaps that need operational intervention, not just branch-level coaching. | 2 |

### HQ Ops

| # | User Story | Phase |
|---|---|---|
| HQ-1 | As HQ Ops, I need to create and publish task templates with completion rules, deadline logic, escalation triggers, and task category (operational vs. compliance-critical) so that all task creation in the field follows a controlled catalog. | 1 |
| HQ-2 | As HQ Ops, I need to define escalation chains that automatically create the next task when the current one fails so that collection and sales workflows progress without manual AM intervention at each step. | 1 |
| HQ-3 | As HQ Ops, I need to configure the contact frequency threshold per account so that the system enforces Debt Collection Act limits without relying on CO judgment. | 2 |
| HQ-4 | As HQ Ops, I need to see portfolio-level task completion rates by template and task group so that I can identify which task types fail most often and adjust chains accordingly. | 2 |
| HQ-5 | As HQ Ops, I need to configure automated task creation rules based on account conditions (e.g., DPD threshold) so that collection tasks are generated without manual AM input for every account. | 3 |
| HQ-6 | As HQ Ops, I need to export the audit trail in a structured format so that we can respond to BOT regulatory examination requests without custom data extraction work. | 2 |

### Sales Management (HQ)

| # | User Story | Phase |
|---|---|---|
| SM-1 | As Sales Management, I need to broadcast a sales campaign task to a selection of branches (by region, area, or all) so that a campaign is deployed uniformly without relying on AM relay through LINE. | 3 |
| SM-2 | As Sales Management, I need to see campaign task completion rates by branch and area so that I can measure campaign execution, not just campaign launch. | 3 |
| SM-3 | As Sales Management, I need campaign broadcast tasks to target customer accounts that match defined criteria so that field staff are directed at the right customers, not all accounts indiscriminately. | 3 |

---

## 6. Functional Requirements

### 6.1 Task Queue (CO and BM)

| # | Requirement | Priority | Phase |
|---|---|---|---|
| TQ-01 | The task queue displays all open and in-progress tasks assigned to the user's branch, sorted by priority: compliance-critical tasks first, then by DPD descending, then by deadline proximity. | Must | 1 |
| TQ-02 | Personal-visibility tasks (as defined by the template) are displayed only to the specifically assigned individual. Branch-visibility tasks are displayed to all eligible branch staff. | Must | 1 |
| TQ-03 | Tasks are visually distinguished by status (Open, In Progress, Overdue) and by task category (compliance-critical vs. operational). | Must | 1 |
| TQ-04 | A CO or BM can set an Open task to In Progress, making them the acting owner. The system records the actor, timestamp, and surface (mobile or web) of this action. | Must | 1 |
| TQ-05 | Completed and cancelled tasks are removed from the active queue. They are accessible in a completed/history view with full status history. | Must | 1 |
| TQ-06 | The queue displays the exception flag state of the associated account (disputed, hardship, restructuring, complaint) inline with the task, without requiring navigation to the account record. | Must | 2 |
| TQ-07 | Tasks for accounts that have reached the contact frequency threshold display a block indicator. CO cannot initiate contact-type task actions on blocked accounts. | Must | 2 |
| TQ-08 | Failed and overdue tasks move to a visible "Failed/Overdue" state in the branch task queue. They do not disappear from the queue. CO and BM can see which tasks have failed and when they failed. | Must | 1 |
| TQ-09 | CO and BM receive a push notification when a task they were acting owner of (or a task in their branch queue) transitions to the Failed state. In Phase 1, no escalation fires on failure — but failure is visible in the queue and notified. This builds the correct mental model before Phase 2 enforcement activates. | Must | 1 |

### 6.2 Task Assignment (AM, RM, HQ)

| # | Requirement | Priority | Phase |
|---|---|---|---|
| TA-01 | AM and RM can create an ad-hoc task by selecting a template from the HQ-approved catalog, selecting an account, and assigning to a branch within their scope. They cannot create tasks outside the approved catalog. | Must | 1 |
| TA-02 | HQ Ops can broadcast a task to any selection of branches — by region, area, individual branch, or all — tied to a specific campaign or initiative. Bulk creation is atomic: all branch tasks are created or none are. | Must | 3 |
| TA-03 | HQ can configure automated task creation rules that generate tasks based on account conditions (e.g., account reaches X DPD). Rules specify the trigger condition, the template to apply, and the branch assignment logic. | Must | 3 |
| TA-04 | Automated task creation rules do not generate duplicate open tasks for the same account and template combination if an identical task is already open. | Must | 3 |
| TA-05 | AM can manually generate a Visit for Repo task by selecting the account and confirming intent. The system creates the task in the CO queue. No automated pre-condition check is performed by the system — AM confirms all legal pre-conditions through their own operational process before generating the task. | Must | 2 |
| TA-06 | Task scope enforcement: AM task creation and cancellation is restricted to their defined area. RM task creation and cancellation is restricted to their defined region. Scope is enforced at the API layer, not only in the UI. | Must | 1 |

### 6.3 Task Completion Logic

#### 6.3.1 Lifecycle

All tasks follow this lifecycle:

```
Open
 ├── Picked up by CO/BM → In Progress
 │    ├── System signal received → Completed
 │    ├── Manual close (if template permits) → Completed
 │    ├── Deadline crossed without completion → Failed → [escalation triggered]
 │    └── Cancelled by supervisor → Cancelled (not a failure)
 └── Deadline crossed without pickup → Failed → [escalation triggered]
```

Cancelled is not Failed. Supervisor cancellation does not count as a branch or CO execution failure in any reporting or metric.

#### 6.3.2 System-Signal Completion

| # | Requirement | Priority | Phase |
|---|---|---|---|
| TC-01 | Tasks with a system-signal completion rule are closed automatically when the designated event is received from CRM or LOS. The CO does not perform a manual close action. | Must | 2 |
| TC-02 | The system-signal source for each task template is defined at template creation time by HQ Ops. Signal type is either a CRM interaction event (e.g., PTP logged, payment received, repo event) or a LOS workflow event (e.g., stage transition, loan booked). | Must | 2 |
| TC-03 | Compliance-critical task templates (AMLO documentation follow-up, Debt Collection Act visit confirmation, and any template so designated by HQ with legal/compliance sign-off) are system-signal close only. Manual close is blocked regardless of other template settings. | Must | 2 |
| TC-04 | When a system signal closes a task, the completion record includes: signal event type, signal timestamp from the source system, actor who generated the signal (as attributed by CRM/LOS), and the task engine's receipt timestamp. | Must | 2 |
| TC-05 | If a system signal that closed a task is subsequently reversed in the source system (e.g., a PTP is deleted from CRM), the task engine records a reversal event in the audit trail. Task reactivation policy on reversal is defined per template by HQ. Default: task is logged as reversed; AM is notified; task does not automatically reopen unless template specifies otherwise. | Must | 2 |

#### 6.3.3 Manual Close

| # | Requirement | Priority | Phase |
|---|---|---|---|
| TC-06 | Manual close is available only for tasks where the template explicitly permits it (Manual Close Eligible = Yes). This setting is not available for compliance-critical templates. | Must | 1 |
| TC-07 | A manual close action requires: (a) mandatory outcome selection from the template-specific defined outcome list — this is the primary data capture and is not optional; and (b) a supplementary free-text note meeting the minimum character count. A checkbox confirmation alone is not sufficient. Outcome selection without a note is not sufficient. Both must be present for manual close to be accepted by the system. The outcome selection is the structured behavioral signal. The note is context. | Must | 1 |
| TC-08 | The minimum free-text note character count for manual close is configurable per template by HQ Ops. Default minimum: 50 characters. Outcome selection is always mandatory regardless of note length. | Must | 1 |
| TC-09 | Manual close records the actor, timestamp of action (not timestamp of sync), outcome selection, and note text. | Must | 1 |

### 6.4 Escalation Engine

| # | Requirement | Priority | Phase |
|---|---|---|---|
| ES-01 | When a task reaches Failed status, the system automatically creates the next task in the escalation chain defined for that template, assigned to the same branch and account. | Must | 2 |
| ES-02 | Escalation chains are defined by HQ Ops only. AM and RM cannot modify, skip, or override steps in the chain. AM can cancel individual tasks within their scope; cancellation terminates the chain for that account. | Must | 2 |
| ES-03 | Escalation chains have a hard cap of 5 steps. The system enforces this at chain-publish time and at runtime. HQ cannot publish a chain with more than 5 steps. | Must | 2 |
| ES-04 | All chains are validated at publish time: no circular references, no references to deleted or unpublished templates, maximum depth enforced. A chain that fails validation cannot be published. | Must | 2 |
| ES-05 | Loop detection runs at chain execution time. If a misconfigured chain would cause the same template to be created for the same account within the same chain cycle, the chain is halted and an alert is sent to HQ Ops. | Must | 2 |
| ES-06 | When the final step in a chain fails, the system raises an escalation flag for the account, notifies the AM, and does not auto-create any further tasks. The chain terminates. | Must | 2 |
| ES-07 | The Visit for Repo task is not part of any automated escalation chain. The escalation chain for collection tasks terminates before reaching repo. AM creates the repo task manually after confirming legal pre-conditions through their own operational process. | Must | 2 |
| ES-08 | CO is notified via push notification when a task they were working auto-escalates to the next step. Notification content does not include customer name or account identifiers — it references the task ID and branch queue. | Must | 2 |

### 6.5 Contact Frequency Enforcement

| # | Requirement | Priority | Phase |
|---|---|---|---|
| CF-01 | The system maintains a contact task counter per account in a rolling 7-day window. Counter increments when a contact-type task (call or visit) is created for the account, regardless of source (automated, broadcast, or ad-hoc). | Must | 2 |
| CF-02 | When the counter for an account approaches the configured threshold, the system notifies the AM at 80% of threshold (warning). At 100% of threshold, the system hard-blocks creation of new contact-type tasks for that account and notifies the AM. The threshold is configurable by HQ Ops. The configurable threshold cannot be set above the maximum contact limits defined in Debt Collection Act B.E. 2558, Sections 9–11. HQ Ops may configure the threshold at or below the legal maximum only. The system enforces this boundary at configuration time — a threshold input that exceeds the legal maximum is rejected with an error message. "Approaches" is defined as: warning notification to AM at 80% of threshold; hard block at 100%. | Must | 2 |
| CF-03 | Contact frequency block applies to all task creation sources: automated rules, broadcast, and AM/RM ad-hoc assignment. There is no override path for branch staff or AM — only HQ Ops can adjust the threshold. | Must | 2 |
| CF-04 | The contact frequency counter and block state are visible to CO in the task queue (per TQ-07) and to AM in the area dashboard. | Must | 2 |

### 6.6 Exception Pathways

| # | Requirement | Priority | Phase |
|---|---|---|---|
| EX-01 | The system recognizes four exception account states sourced from CRM and LOS: Disputed Account, Hardship Declaration, Restructuring Application Pending, and Active Complaint Filed. | Must | 2 |
| EX-02 | When an exception flag is active on an account, the automated escalation chain for that account is paused. No new auto-generated tasks are created. AM is notified of the pause. | Must | 2 |
| EX-03 | Exception flags do not delete or cancel existing open tasks. However, contact-type tasks (call and visit templates) on accounts with Active Complaint Filed or Disputed Account flags require AM authorization before CO can continue or close them, even if already in progress. Non-contact tasks (document follow-up, internal admin) may continue at CO discretion. AM authorization for contact tasks is recorded in the audit trail. | Must | 2 |
| EX-04 | While an exception flag is active, new tasks can only be created for the account by AM direct assignment. Automated rules and broadcast cannot create tasks for flagged accounts. | Must | 2 |
| EX-05 | AM can clear an exception flag when it has been resolved. Chain resumes from the point of pause when the flag is cleared. | Must | 2 |
| EX-06 | Exception flag state and history (flag set, flag cleared, who performed each action, timestamp) are captured in the audit trail. | Must | 2 |

### 6.7 Task Templates and Catalog

| # | Requirement | Priority | Phase |
|---|---|---|---|
| TMP-01 | HQ Ops creates and publishes task templates. Templates define: Name, Group, Completion Rule (system-signal or manual), System Signal event (if applicable), Manual Close Eligible (Yes/No), Default Deadline, Escalation Trigger, Task Category (Operational or Compliance-critical), and Visibility (Branch or Personal). | Must | 1 |
| TMP-02 | Compliance-critical templates require sign-off from Legal/Compliance before they can be published to the catalog. The sign-off is recorded in the template audit history. | Must | 1 |
| TMP-03 | Templates can be deactivated (hidden from new task creation) but not deleted. Deactivation does not affect tasks already created from that template. | Must | 1 |
| TMP-04 | AM and RM cannot edit templates. They can only select from the active published catalog when creating ad-hoc tasks. | Must | 1 |
| TMP-05 | Template changes (field updates, deactivation, reactivation) are versioned and audited. The version of the template used at task creation time is recorded on the task record. | Must | 2 |

### 6.8 Dashboard — Branch View (CO and BM)

| # | Requirement | Priority | Phase |
|---|---|---|---|
| DB-01 | Branch dashboard shows: open tasks count, tasks due today, tasks due this week, overdue/failed tasks, completed today, completed this week. | Must | 1 |
| DB-02 | BM can drill into task detail for any task in the branch queue. CO can view detail only for tasks they are acting owner of or branch-visible tasks. | Must | 1 |
| DB-03 | Branch dashboard is available on both mobile and web surfaces with the same data scope. | Must | 1 |

### 6.9 Dashboard — Area View (AM)

| # | Requirement | Priority | Phase |
|---|---|---|---|
| DB-04 | Area dashboard aggregates task status across all branches in the AM's area: open, in progress, overdue, failed, completed, cancelled — by branch and in total. | Must | 1 |
| DB-05 | AM can drill into any branch to see that branch's task queue in a read-only view identical to the BM's branch view. | Must | 1 |
| DB-06 | Area dashboard surfaces: branches with completion rate below a configurable threshold, branches with abnormally high cancellation rates (vs. area average), unclaimed tasks aging beyond threshold, and accounts with active exception flags. | Must | 2 |
| DB-07 | AM dashboard shows branch-level aggregates only. Individual CO breakdown is not surfaced in the AM dashboard view. CO-level attribution is available only to HQ Ops through the audit trail export. | Must | 1 |
| DB-08 | A cancel rate anomaly flag appears in the AM dashboard when a branch's rolling 7-day cancellation rate exceeds a configurable threshold relative to area peers. The flag does not penalize the branch — it surfaces for AM review. When the cancel rate anomaly flag fires for a branch, the AM is prompted with a mandatory reason entry before the flag can be dismissed. The reason is recorded in the audit trail. This creates a paper trail for legitimate management cancellations and surfaces gaming patterns. | Must | 2 |

### 6.9.1 AM Mobile View

| # | Requirement | Priority | Phase |
|---|---|---|---|
| DB-08a | The AM area dashboard is available in a mobile-optimized view on the Branch Mobile App. The mobile view displays: unclaimed task alerts, branch summary counts (open/overdue/failed), active exception flags by branch, and the ability to create ad-hoc tasks and cancel tasks within scope. Drill-down to the full branch task queue is available on mobile. Push notification taps navigate directly to the relevant task or alert in the mobile area view. | Must | 1 |

### 6.10 Dashboard — HQ View

| # | Requirement | Priority | Phase |
|---|---|---|---|
| DB-09 | HQ dashboard shows portfolio-level task completion rates by task group and template. | Must | 2 |
| DB-10 | HQ dashboard shows escalation frequency by task type — which templates fail most often — as a strategy signal for chain and template adjustment. | Must | 2 |
| DB-11 | HQ dashboard shows branch and area performance on task execution, with the ability to filter by region, area, branch, and task group. | Must | 2 |
| DB-12 | HQ dashboard shows template effectiveness trends over time — completion rate by template across rolling periods. | Should | 3 |

### 6.11 Notifications

| # | Requirement | Priority | Phase |
|---|---|---|---|
| NF-01 | CO receives push notification when a new task is assigned to their branch. | Must | 1 |
| NF-02 | CO receives push notification when a task they are acting owner of auto-escalates. | Must | 2 |
| NF-02a | CO and BM receive a push notification when a task they owned (or that was in their branch queue) transitions to Failed status. In Phase 1, this notification is informational only — no escalation fires. Notification content follows NF-08 generic language rules. | Must | 1 |
| NF-03 | AM receives push notification when a task in their area is unclaimed beyond the aging threshold (configurable; default: >50% of deadline elapsed with no pickup). | Must | 1 |
| NF-04 | AM receives push notification when an account in their area has an exception flag set that pauses an escalation chain. | Must | 2 |
| NF-05 | AM receives push notification when the contact frequency threshold for an account is reached. | Must | 2 |
| NF-06 | AM receives push notification when an escalation chain reaches final failure (chain end, account flagged for HQ review). | Must | 2 |
| NF-07 | HQ Ops receives an alert when a chain loop is detected at execution time. | Must | 2 |
| NF-08 | All push notification bodies use generic language only. Customer names, account numbers, and financial figures must not appear in notification preview text. | Must | 1 |
| NF-09 | Notifications on mobile are actionable in one tap — the tap navigates directly to the relevant task or flag, not to the app home screen. | Must | 1 |

### 6.12 Offline Behavior

| # | Requirement | Priority | Phase |
|---|---|---|---|
| OF-01 | The task list and account-level task details are cached for offline read. Cache is refreshed on connectivity and has a maximum staleness of 24 hours before a staleness indicator is displayed. | Must | 1 |
| OF-02 | CO can set tasks to In Progress and perform manual close actions while offline. These actions are queued locally and synced when connectivity returns. | Must | 1 |
| OF-03 | Offline actions are timestamped at the time of the action, not the time of sync. The action timestamp and the sync timestamp are both recorded. System uses the action timestamp in all reporting and audit records. | Must | 1 |
| OF-04 | System-signal completions require connectivity to receive. A task that would be closed by a system signal remains open while offline and closes on sync when the signal is processed. | Must | 2 |
| OF-05 | CO can view which of their actions are pending sync at any time (pending sync indicator in the UI). | Must | 1 |
| OF-06 | Actions queued offline are stored in the device's encrypted sandbox. No data leaves the app sandbox — no export, no share sheet, no file system access. | Must | 1 |

---

## 7. Non-Functional Requirements

### 7.1 Performance

| Requirement | SLA |
|---|---|
| Task queue load time (mobile, 4G) | ≤2 seconds |
| Task queue load time (web) | ≤2 seconds |
| Task status change (In Progress, close) response time | ≤1 second |
| AM area dashboard load time | ≤3 seconds |
| HQ portfolio dashboard load time | ≤5 seconds (materialized view; acceptable for management-layer access) |
| Escalation chain trigger latency (from task failure to next task creation) | ≤60 seconds |
| System-signal completion latency (from event receipt to task close) | ≤30 seconds |
| Push notification delivery latency (P90) | ≤30 seconds from triggering event |

### 7.2 Reliability

| Requirement | Target |
|---|---|
| Task engine service availability | ≥99.5% monthly uptime |
| Offline sync success rate | ≥99% of queued offline actions sync successfully on reconnect |
| Event processing reliability | Same SLA as master data processing infrastructure (production-proven architecture) |
| Automated rule execution | 100% of triggered conditions result in task creation within 5 minutes or an alert is raised to HQ Ops |

### 7.3 Audit Trail

The audit trail is a dedicated, append-only store — separate from application logs. It is not a logging system. Every task lifecycle event is written to this store.

| Requirement | Specification |
|---|---|
| Immutability | Records are append-only. No record can be edited or deleted after creation. |
| Timestamps | All records use server-generated timestamps. Client-submitted timestamps are stored as supplementary fields (offline action time) but are not used as the authoritative record timestamp. |
| Actor attribution | Every record identifies the authenticated user who performed the action, the surface (mobile/web), and the role at time of action. |
| Event coverage | All task state transitions (Open, In Progress, Completed, Failed, Cancelled), all manual close submissions (including outcome and note text), all escalation chain events, all exception flag changes, all template publish/deactivate events, all AM repo task creation events. |
| Retention | Minimum 5 years, per BOT record-keeping requirements. |
| Export | Exportable in structured format (CSV or JSON) by HQ Ops. Export is role-restricted. Export events are themselves logged in the audit trail. |
| Queryability | Filterable by account, task ID, actor, event type, date range, and branch. |
| CO-level data access | Individual CO attribution data within the audit trail is accessible only to HQ Ops. AM-level audit trail access is restricted to branch-level aggregate views. |

### 7.4 Data Retention

| Data Type | Retention Period |
|---|---|
| Active task records | Lifetime of the account + 5 years |
| Completed / failed / cancelled task records | 5 years from task close date |
| Audit trail records | 5 years minimum from event date |
| Escalation chain configuration history | 5 years from deactivation |
| Template version history | Indefinite |

### 7.5 Concurrency

| Requirement | Specification |
|---|---|
| Concurrent task updates (same task, multiple surfaces) | Optimistic concurrency control: last-write-wins with conflict detection. On conflict, both users are informed and the task state is shown at its current version. |
| Concurrent task pickup | Only one actor can set a task to In Progress. Race condition is resolved server-side — first confirmed write wins; second user receives an informational message that the task has been picked up. |
| Concurrent branch queue access | Multiple COs viewing the same branch queue simultaneously is supported. No locking on read operations. |

### 7.6 Security and Data Access

| Requirement | Control |
|---|---|
| Role-scoped data access | Enforced at the API layer. CO/BM see branch-scope data only. AM sees area-scope data only. RM sees region-scope data only. UI-only access controls are insufficient — API layer must enforce scope independently. |
| Authentication | All task state changes require an authenticated session with valid role assignment. Unauthenticated requests to task mutation endpoints are rejected. |
| PII handling | Task records reference account and customer IDs. PII fields (name, contact number, address) are not stored redundantly in the task engine — they are fetched at display time from CRM. |
| Staff offboarding | Role revocation takes effect immediately via existing server-side session invalidation. Revoked sessions cannot access task data on next request. |
| Branch staff data access log | A data access log (separate from the audit trail) captures which staff members accessed which account-linked task records. This supports post-hoc access review when staff leave the organization. Retention: 5 years, pending Legal confirmation. Legal must confirm minimum retention period before Phase 1 go-live. If BOT record-keeping requirements mandate a longer period, this is updated accordingly. |

---

## 8. Integration Requirements

### 8.1 CRM

| Integration Point | Direction | Details |
|---|---|---|
| PTP logged event | Inbound (task engine consumes) | Triggers completion of "Call for PTP" tasks. Task engine consumes the event after CRM has processed and validated it. |
| Repo event logged | Inbound (task engine consumes) | Triggers completion of "Visit for Repo" tasks. CRM is the primary signal source for all collection-type completion events. |
| Exception account flags (disputed, hardship, complaint) | Inbound (task engine reads) | Sourced from CRM. Consumed on a polling or event-driven basis — implementation approach is an engineering decision. Must be queryable before exception pathway logic can operate. |
| Contact history / interaction record | Inbound (read) | Used to populate account context in task detail view. Not used for completion logic. |

**CRM scope boundary (closed decision):** CRM owns the interaction data store and all from-source event processing. The task engine only consumes events that CRM has already processed and validated. No task engine logic processes raw CRM data. This is a system-to-system contract, not a team boundary to be renegotiated.

### 8.2 LOS

| Integration Point | Direction | Details |
|---|---|---|
| Payment received event | Inbound (task engine consumes) | Triggers completion of "Visit for Payment" tasks. |
| Loan booked event | Inbound (task engine consumes) | Triggers completion of outcome-oriented sales tasks (where template signal type = Master Data event). |
| LOS workflow stage transition events | Inbound (task engine consumes) | Triggers completion of process-oriented sales tasks (where template signal type = LOS stage transition). |
| Restructuring application status | Inbound (task engine reads) | Sourced from LOS for exception pathway detection (Restructuring Application Pending flag). |
| Account DPD status | Inbound (task engine reads) | Used as trigger condition for automated task creation rules in Phase 3. |

### 8.3 HRIS and Authentication

| Integration Point | Direction | Details |
|---|---|---|
| Role assignment | Inbound (read) | Determines CO, BM, AM, RM, HQ Ops, or Sales Management role for each authenticated user. |
| Branch/area/region mapping | Inbound (read) | Determines data scope for each user. Task engine enforces API-level scope based on this mapping. Must be authoritative — stale HRIS data creates access control gaps. |
| Staff offboarding | Inbound | Session invalidation relies on existing server-side mechanism. No additional task engine–specific offboarding step required, provided the existing infrastructure is triggered on role revocation. |

### 8.4 Branch Mobile App BFF

| Integration Point | Direction | Details |
|---|---|---|
| Task queue read | Outbound to BFF | CO/BM task queue, filtered by branch scope and role |
| Task state mutation (In Progress, manual close) | Inbound from BFF | CO/BM actions on mobile routed through BFF |
| Offline queue sync | Inbound from BFF | Queued offline actions submitted on connectivity restoration |
| Push notification triggers | Outbound | Task engine triggers push events; BFF routes to device |

BFF pattern is the architectural standard for mobile surfaces. No direct mobile-to-task-engine calls.

### 8.5 PC Web BFF

| Integration Point | Direction | Details |
|---|---|---|
| Task queue read (branch/area/HQ) | Outbound to BFF | Role-scoped task data for web surfaces |
| Task mutation (CO/BM close, AM assignment, AM cancel, HQ template management) | Inbound from BFF | Web actions on task data routed through BFF |
| Dashboard data | Outbound to BFF | Aggregated task metrics for branch/area/HQ dashboards; HQ view requires read replica or materialized view to avoid contention with transactional task engine |

---

## 9. Phased Rollout

### Phase 1 — Manual Close Task Engine (Months 1–3)

**Scope:** CO task queue on mobile and web, manual close with required outcome note, branch and area dashboards, AM ad-hoc task assignment, AM and RM task cancellation within scope, push notifications for new tasks and unclaimed aging tasks.

**Objective:** Build the operational habit, validate the CO and BM UX, and confirm that branch staff engage with the task queue as their primary work surface before enforcement turns on.

**What is NOT included:** System-signal completion, escalation chains, exception pathways, contact frequency enforcement, automated task creation rules, broadcast, system-close for any template.

### Phase 2 — System-Signal Enforcement (Months 4–7)

**Scope:** System-signal completion per template (turned on template-by-template as each signal is validated in production), escalation chains, contact frequency enforcement, exception pathways (disputed, hardship, restructuring, complaint), Visit for Repo manual generation by AM, CO notification on auto-escalation, AM exception pathway notifications, HQ portfolio dashboard, cancel rate anomaly flag, audit trail export.

**Rollout sequence within Phase 2:** Collection task signals first (PTP logged, payment received) — highest value and most critical to validate. Sales and LOS stage-transition signals follow once collection signals are stable in production for ≥4 weeks.

**Objective:** Turn on enforcement where the underlying signal is validated. Protect the behavioral dataset from being poisoned by premature enforcement on unreliable signals.

### Phase 3 — Automated Task Creation and Broadcast (Months 8–12)

**Scope:** HQ-configured automated task creation rules (DPD threshold triggers, pre-approved offer activations), HQ/Sales Management broadcast to region/area/branch/segment, campaign task completion tracking, HQ template effectiveness trending.

**Prerequisite:** Phase 2 signals must be stable and the false escalation rate must be ≤5% for ≥8 consecutive weeks before Phase 3 automation rules go live.

**Objective:** Remove manual AM intervention from high-volume routine task generation. Scale the task engine to match portfolio growth without requiring proportional AM operational effort.

---

## 10. Launch Gates

### Phase 1 Pre-Condition (P1-G0)

**HQ Ops must define and approve outcome lists for each manually-closeable Phase 1 template before frontend build begins.** These lists are a Phase 1 build dependency, not an open question. The manual close UX (TC-07) cannot be built until the outcome lists are specified — they determine the dropdown options presented to CO on every manual close action. Owner: HQ Ops + Product. This must be delivered before engineering begins frontend build of the manual close flow.

### Phase 1 Launch Gates

All of the following must be confirmed before Phase 1 production rollout:

| # | Gate | Confirmation Method |
|---|---|---|
| P1-G1 | Branch Mobile App task queue module is live and integrated with the task engine BFF. | Confirmed by engineering QA sign-off on Branch Mobile App v1.3 task integration. |
| P1-G2 | HRIS branch/area/region mapping is queryable and accurate for all ~1,000 branches and ~2,000 CO records. | Data reconciliation report showing <0.5% discrepancy against HR system of record. |
| P1-G3 | Manual close with required outcome note is functional on both mobile and web. Character minimum enforced server-side, not only in UI. | Penetration test: submit manual close with empty note and short note directly to API — both must be rejected. |
| P1-G4 | Action timestamps on offline submissions record the time of action, not the time of sync. | QA test: take action offline, sync 30+ minutes later, confirm audit trail shows action time not sync time. |
| P1-G5 | Push notifications deliver to CO device in ≤30 seconds (P90) under load test conditions. | Load test: 500 concurrent task assignments to different branches, notification delivery measured. |
| P1-G6 | Role-scoped API enforcement is confirmed: CO cannot access tasks outside their branch via direct API call. AM cannot access tasks outside their area. | Security test: attempt cross-scope API calls with valid authenticated tokens at each role level. |
| P1-G7 | Audit trail append-only store is operational and writes on every task lifecycle event. | QA test: run 100 task lifecycle scenarios, confirm 100% of state transitions are captured in audit trail with correct actor, timestamp, and event type. |
| P1-G8 | AM/RM completion rate dashboard is live and visible to the management layer. Adoption forcing function is operational. | Confirmed by Sales/Operations leadership sign-off that AM/RM performance review process uses task completion rate data from this system. |
| P1-G9 | A written CO performance data governance policy — defining which data is accessible at which role level, confirming that individual CO attribution in the audit trail is accessible only to HQ Ops, and documenting the lawful basis for staff performance monitoring under PDPA — must be drafted, reviewed by HR and Legal, and signed off before Phase 1 production go-live. This policy is a compliance artifact, not a product document. | Policy document on file with HR and Legal sign-off confirmed. |

### Phase 2 Pre-Condition (P2-G0)

**HQ Ops FTE for chain configuration, testing, and ongoing maintenance must be confirmed, budgeted, and onboarded before Phase 2 escalation chain configuration begins.** This is an operational prerequisite, not a Phase 2 gate — if the FTE is not in place, Phase 2 chain launch will stall due to configuration backlog. The minimum confirmed resource is 1 FTE for the Phase 2 and Phase 3 configuration period (estimated 18 months). Owner: HQ Ops + Finance. This must be resolved before Phase 2 build begins.

### Phase 2 Launch Gates

| # | Gate | Confirmation Method |
|---|---|---|
| P2-G1 | Each system-signal event (PTP logged, payment received, repo event, LOS stage transition, loan booked) is demonstrated firing reliably in a representative test workflow — not just defined in spec. | Signal validation report: each event type fires in ≥50 test scenarios with ≤1% failure rate before the corresponding template switches to system-signal close. |
| P2-G2 | CRM data entry behavior at branch level is validated — COs are logging PTPs in CRM in practice at ≥70% of contact interactions. | CRM data quality audit: sample 200 collection contact records across 10 branches; confirm PTP logging rate. If <70%, delay PTP signal enforcement until training remediation is complete. |
| P2-G3 | Exception account flags (disputed, hardship, restructuring, complaint) are queryable from CRM/LOS in a confirmed, stable API or event contract. | Engineering sign-off: exception flag queries return correct state in ≥500 test account scenarios across all four flag types. |
| P2-G4 | Escalation chain loop detection fires correctly and halts runaway chains before they generate more than 3 tasks on a single account. | QA test: publish a deliberately circular chain configuration; confirm loop detection fires at execution step 2, chain halts, HQ Ops alert is raised. |
| P2-G5 | Contact frequency counter increments correctly for all task creation sources (automated, broadcast, ad-hoc) and hard block fires before the threshold is reached. | QA test: create tasks for a single account across all three sources up to threshold; confirm block fires and AM notification is sent. |
| P2-G6 | DPIA for the automated escalation engine is completed and approved by Legal/Compliance. | DPIA approval document on file with Legal/Compliance sign-off. |

### Phase 3 Launch Gates

| # | Gate | Confirmation Method |
|---|---|---|
| P3-G1 | Phase 2 system signals have been live in production for ≥8 consecutive weeks with false escalation rate ≤5%. | 8-week metric report from HQ dashboard. |
| P3-G2 | Automated task creation rules are validated in staging with a representative DPD-trigger scenario. Rule fires once per account per trigger condition — no duplicates generated. | Staging test: inject DPD trigger for 100 accounts, confirm 100 tasks created (not 200+), confirm accounts with existing open tasks for same template are not duplicated. |
| P3-G3 | Broadcast bulk creation is atomic — all tasks are created or none are, with confirmation to HQ operator before execution and a rollback mechanism in case of partial failure. | QA test: trigger a broadcast to 50 branches, simulate partial failure at task 30, confirm all prior tasks are rolled back and operator is notified. |

---

## 11. Compliance Requirements

### 11.1 DPIA (Data Protection Impact Assessment)

A DPIA is required under PDPA B.E. 2562 for the automated escalation engine, which processes personal financial data to generate operational decisions about individual debtors. The DPIA must document:

- Lawful basis for processing (legitimate interest / contractual necessity under Section 24)
- Purpose limitation — specific purposes for which behavioral data may be used beyond immediate task completion (strategy calibration, portfolio analytics)
- Automated decision-making analysis under Section 40 — assessment of whether escalation chain logic constitutes "significant automated decision-making" and corresponding safeguards
- Risk assessment and mitigation measures
- Staff behavioral data processing — the DPIA must also cover the use of CO task completion patterns, action timestamps, and escalation attribution for management performance monitoring purposes. The lawful basis for processing employee data for this purpose (legitimate interest / contractual necessity under employment agreement) must be confirmed by Legal before Phase 1 go-live, and documented in the DPIA or as a separate Legal opinion.

The DPIA must be completed and approved by Legal/Compliance before the Technical Brief is finalized and before Phase 2 goes live. It is a hard gate for Phase 2, not a documentation exercise.

### 11.2 Debt Collection Act Controls (B.E. 2558, Sections 9–11)

All three controls below are system-enforced — they are not policy notes or training obligations:

| Control | Implementation |
|---|---|
| Contact frequency hard block | Rolling 7-day contact task counter per account. System blocks new contact-type task creation when threshold is approached. Threshold configurable by HQ Ops. No override path for CO, BM, or AM. |
| Visit for Repo human gate | Repo task is never auto-created. AM manually generates the task after confirming legal pre-conditions through their own operational process. System records AM identity and timestamp on every repo task creation. |
| Exception account routing | Accounts with disputed, hardship, restructuring pending, or active complaint flags have escalation chains suspended. Standard contact task creation is blocked for these accounts. |

### 11.3 PDPA Compliance

| Requirement | Implementation |
|---|---|
| Data minimization | Task records store account and customer IDs, not PII fields. PII is fetched at display time from CRM and is not stored redundantly in the task engine. |
| Purpose limitation | Behavioral data (completion rates, escalation patterns, CO attribution in audit trail) is used for: (1) operational task management, (2) management performance monitoring, (3) portfolio analytics and strategy calibration. Use for any other purpose requires a separate lawful basis documented in the DPIA. |
| Data subject rights | Requests relating to personal data in task records are routed through the existing PDPA compliance process. The task engine must support extraction of all records associated with a specific account or customer ID within 72 hours of a verified data subject request. |
| Automated decision-making | Escalation chain logic that generates escalating contact tasks for individual debtors is subject to the DPIA safeguards. |

### 11.4 BOT Supervisory Notification

Within 30 days of Phase 1 go-live, the BOT relationship team must be briefed on the Branch Task Engine. The framing is: this is a compliance upgrade from unstructured LINE/verbal operations to a structured, auditable workflow with immutable records. The briefing is not a license application — it is proactive supervisory relationship management.

### 11.5 Audit Trail Specification

The audit trail is a compliance artifact, not an operational log. Specifications:

- Append-only, dedicated store — not the application database, not application logs
- Server-generated timestamps — client clocks are untrusted
- Role-attributed — every record names the authenticated actor and their role at time of action
- Retention: minimum 5 years from event date, per BOT record-keeping requirements
- Exportable: structured export (CSV or JSON) for regulatory examination, restricted to HQ Ops
- Queryable: by account ID, task ID, actor, event type, date range, branch, and region
- CO-level attribution restricted: individual CO performance data derived from audit trail is accessible only to HQ Ops; AM-level export is restricted to branch-level aggregates

---

## 12. Out of Scope

- Replacing CRM — interaction logs continue to be stored in CRM
- Making credit decisions — escalation is outreach intensity, not credit authority
- Granting repo authority — repo task is an assignment; legal repo process is external to this system
- Loan and restructure approvals — remain in LOS and Branch Mobile App exception feed
- Individual CO performance scorecards in v1 — CO attribution is in the audit trail at HQ level only
- CRM task or activity tracking — scope boundary is maintained; task engine consumes CRM-processed events only
- Customer-facing communication — this system directs staff; it does not communicate with customers
- Physical document management — document capture and signing remain in Branch Mobile App and branch operations
- Manual contact activity logging — call logs and visit notes go to CRM; this engine reads CRM events, it does not replace CRM logging
- Integration with external task management tools (Jira, Asana, etc.)

---

## 13. Open Questions

The following are genuine unknowns not resolved during PRODUCT.md discovery or the Squad Review:

| # | Question | Why It Matters | Owner |
|---|---|---|---|
| OQ-1 | What is the configurable aging threshold for unclaimed task AM notification? PRODUCT.md states a default of >50% of deadline elapsed. Does Product Ops want a different default, or per-template configuration? | Affects how quickly AM is alerted on slow-pickup tasks. Too aggressive = AM noise; too conservative = accounts expire unclaimed. | Product + HQ Ops |
| OQ-2 | For the data access log (staff who accessed account-linked task records), does Legal require a specific format or retention period beyond the 5-year default proposed here? | Compliance posture on access logging; relevant for staff offboarding investigations. Legal confirmation of minimum retention period is required before Phase 1 go-live. | Legal/Compliance |
| OQ-4 | For signal reversal (e.g., PTP deleted from CRM after task was closed), does the business want automatic task reactivation or AM-notified manual reactivation? PRODUCT.md default is AM notification without automatic reopen. | Affects data integrity and CO experience on reversed completions. | Product + Collections Ops |

*Note: OQ-3 (outcome lists for manually-closeable templates) has been moved to Phase 1 Pre-Condition (P1-G0) — it is a build dependency, not an open question. OQ-5 (HQ Ops staffing) has been moved to Phase 2 Pre-Condition (P2-G0) — it is an operational prerequisite, not a Phase 2 gate.*

---

## 14. Success Metrics

### Phase 1 Baseline Period

The first 4 weeks of Phase 1 production operation are a baseline measurement period. No performance targets are evaluated during this period. Baseline values for task completion rate, manual close rate, unclaimed task rate, and CO active usage rate are established from this period and used to calibrate subsequent targets.

### Completion and Execution

| Metric | Definition | Target (6M) | Target (12M) |
|---|---|---|---|
| Task completion rate | % of open tasks closed (system-signal or manual) within deadline, across all branches | ≥70% | ≥80% |
| Unclaimed task rate | % of tasks that reach AM aging notification without any CO claiming In Progress | ≤10% | ≤5% |
| Manual close rate (by task group) | % of completed tasks closed via manual close vs. system-signal, calculated separately per task group (Collection, Sales, Loan Origination, General/Ad-hoc). Overall manual close rate is a monitoring metric only — not a target — since the correct rate depends on template catalog composition. | Establish baseline in Phase 1 | Target per task group to be set after Phase 1 baseline is established |
| On-time completion rate | % of completed tasks closed before their deadline (vs. after) | Establish baseline | ≥75% |

### Escalation Quality

| Metric | Definition | Target (Phase 2 go-live) | Target (12M) |
|---|---|---|---|
| Escalation trigger rate | % of tasks that fail and trigger escalation (measures execution gap, not a target to minimize per se) | Establish baseline | Monitor vs. baseline |
| False escalation rate | % of escalations triggered by a signal error (e.g., CRM event misfired) | ≤5% | ≤2% |
| Chain completion rate | % of escalation chains that reach a completed state (vs. final-failure or AM-cancelled) | Establish baseline | Monitor vs. baseline |
| Repo task compliance rate | % of AM-generated repo tasks that Legal/Compliance subsequently confirms met legal pre-conditions | 100% | 100% (response time is not a success metric for this gate) |

### Adoption and Engagement

| Metric | Definition | Target (6M) | Target (12M) |
|---|---|---|---|
| AM daily dashboard engagement | % of AMs who open their area dashboard at least once per working day | ≥85% | ≥90% |
| Task engine as primary work surface | % of tasks actioned (claimed or closed) via Branch Mobile App vs. PC Web | Establish baseline | Inform UX prioritization |
| CO active usage rate | % of enrolled COs who take at least one task action per working day | Establish baseline in Phase 1 | ≥80% |

### Data Quality

| Metric | Definition | Target |
|---|---|---|
| Action timestamp accuracy | % of task state changes where action timestamp ≠ sync timestamp (offline scenario) | ≥99% of offline actions bear action time |
| Manual close note compliance | % of manual closes that include a minimum-length outcome note | 100% (enforced server-side — any non-compliance is a system defect) |
| Signal-to-task latency | Time from CRM/LOS event receipt to task status update | ≤30 seconds P95 |
| Audit trail completeness | % of task lifecycle events captured in audit trail | 100% — any gap is a system defect |

---

---

## 15. v1.0 → v1.1 Changes

This version addresses all blocking and medium-priority issues raised in the Squad Review of v1.0.

| # | Issue | Change Made |
|---|---|---|
| 1 | OQ-3 → Phase 1 pre-condition | Added Phase 1 Pre-Condition (P1-G0): HQ Ops must define and approve outcome lists for all manually-closeable Phase 1 templates before frontend build begins. Removed OQ-3 from Open Questions. |
| 2 | TC-07/TC-08 outcome governance restructure | TC-07 restructured: outcome selection from template-specific defined list is now the primary mandatory data capture; free-text note is supplementary and also mandatory. TC-08: default minimum note raised from 20 to 50 characters. |
| 3 | Phase 1 task failure visibility | Added TQ-08 (failed/overdue tasks visible in queue — no silent disappearance), TQ-09 (CO/BM push notification on task failure in Phase 1), and NF-02a (push notification for task failure, Phase 1). |
| 4 | EX-03 contact task loophole | EX-03 revised: contact-type tasks on accounts with Active Complaint Filed or Disputed Account flags require AM authorization before CO can continue or close them. Non-contact tasks may continue at CO discretion. AM authorization recorded in audit trail. |
| 5 | CF-02 legal maximum cap | CF-02 revised: configurable threshold cannot exceed Debt Collection Act B.E. 2558 Sections 9–11 legal maximum; threshold input exceeding the legal maximum is rejected at configuration time. Warning to AM at 80% of threshold; hard block at 100%. |
| 6 | Repo gate metric | Removed "AM response time on repo gate: P90 ≤4 hours" from Section 2.3 and Section 14. Replaced with "Repo task compliance rate: % of AM-generated repo tasks confirmed by Legal/Compliance as meeting legal pre-conditions — target 100%." Response time is explicitly not a success metric for this gate. |
| 7 | DPIA scope expansion | Section 11.1 expanded to include staff behavioral data processing: CO task completion patterns, action timestamps, and escalation attribution for management performance monitoring. Lawful basis for employee data processing must be confirmed by Legal before Phase 1 go-live. |
| 8 | DB-08 cancel anomaly flag with AM explanation | DB-08 updated: AM must enter a mandatory reason before dismissing a cancel rate anomaly flag. Reason is recorded in the audit trail. |
| 9 | Data access log retention | Section 7.6: data access log retention updated from 2 years to 5 years, pending Legal confirmation. Legal must confirm before Phase 1 go-live; updated if BOT requirements mandate longer. OQ-2 updated to reflect the revised default. |
| 10 | Baseline measurement plan | Section 14: added "Phase 1 Baseline Period" — first 4 weeks of Phase 1 production are a baseline period; no performance targets evaluated; baseline values established for subsequent calibration. |
| 11 | Manual close rate metric — per task group | Section 14: manual close rate metric revised to calculate separately per task group (Collection, Sales, Loan Origination, General/Ad-hoc). Overall rate is a monitoring metric only, not a target. Target per task group set after Phase 1 baseline is established. |
| 12 | AM mobile view | Added Section 6.9.1 AM Mobile View (DB-08a): AM area dashboard available in mobile-optimized view on Branch Mobile App with unclaimed task alerts, branch summary counts, exception flags, ad-hoc task creation, task cancellation, full queue drill-down, and direct push notification navigation. |
| 13 | OQ-5 → Phase 2 pre-condition | Added Phase 2 Pre-Condition (P2-G0): HQ Ops FTE for chain configuration and maintenance must be confirmed, budgeted, and onboarded before Phase 2 chain configuration begins. Removed OQ-5 from Open Questions. |
| 14 | CO performance data governance artifact | Added P1-G9: Written CO performance data governance policy — defining role-level data access, confirming CO-level audit trail is HQ Ops only, and documenting PDPA lawful basis for staff performance monitoring — must be drafted, reviewed by HR and Legal, and signed off before Phase 1 production go-live. |

---

*Document owner: Product Management*
*Next step: Commission DPIA in parallel with Technical Brief authoring. Technical Brief to follow after Phase 2 launch gates are confirmed testable.*
