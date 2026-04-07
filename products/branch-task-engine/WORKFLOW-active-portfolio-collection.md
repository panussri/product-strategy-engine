# Task Workflow Design: Active Portfolio Collection
## Branch Task Engine — Workflow Specification

**Version:** 1.1
**Status:** Draft
**Date:** 2026-04-02
**Source input:** Active portfolio workflow.drawio (provided by PM)

---

## 1. Workflow Overview

| Field | Value |
|---|---|
| Workflow name | Active Portfolio — Collection |
| Portfolio gate | `contract_status = Active` |
| Primary executor | CO (Credit Officer) |
| Escalation authority | BM → AM |
| Phase | Phase 2 (system-signal enforcement required) |

This workflow covers the full collection lifecycle for active (non-written-off) loan accounts. It is triggered by system events and produces a sequential task chain: pre-due reminder → payment collection → field visit → debt follow-up. Routing between tasks is determined by task outcome (success/fail) and contact count at close time.

---

## 2. Entry Gate

**Condition to enter this workflow:**

```
contract_status = Active
AND DPD trigger fires (configurable per template, e.g. DPD = 0, 7, 30)
```

Accounts that do not pass this gate are excluded from task generation. The gate is evaluated by the automated rule engine (Phase 3 for full automation; Phase 2 requires AM manual trigger or scheduled rule).

---

## 3. System Events That Route Tasks Mid-Chain

The following system events — sourced from CRM, LOS, and payment system — override or terminate the task chain regardless of which task is currently active:

| Event | Source | Action |
|---|---|---|
| Full payment recorded | Payment system | SYSTEM_CANCEL current task → chain ends |
| PTP date set via non-CO channel AND PTP_date > today + 1 | CRM | SYSTEM_CANCEL current task → spawn Task 2 (collect on PTP date) |
| PTP_date < today AND no payment recorded | CRM | SYSTEM_CANCEL current task → spawn Task 4 (debt follow-up) |
| contract_status changes Active → Write-off | LOS/CRM | SYSTEM_CANCEL current task → chain terminates, write-off workflow begins |
| Restructure or Repossession initiated | LOS | SYSTEM_CANCEL current task → chain terminates, respective workflow begins |
| AM executes manual assignment (มอบหมายงาน) | Task Engine | Overrides chain; new task assigned directly |
| AM sends to AM (ส่งเรื่องให้ผู้จัดการพื้นที่) | Task Engine | Escalation task spawned at AM level |

---

## 4. Task Templates

### Task 1 — Pre-Due Reminder (แจ้งเตือนยืนยันนัดชำระ)

| Field | Value |
|---|---|
| Task ID | COLL-T1 |
| Task name (TH) | แจ้งเตือนยืนยันนัดชำระ |
| Task name (EN) | Pre-Due Payment Reminder |
| Trigger | DPD = 0 (or configurable pre-due day) |
| Assigned to | CO (branch-level pool) |
| Close method | Manual (Phase 1); System-signal on PTP logged in CRM (Phase 2) |
| Required outcome | CO must select: Success / Fail — No Contact / Fail — Refused |
| SLA | Configurable (suggested: 2 days before due date) |

**Routing logic at close:**

| Outcome | Condition | Next action |
|---|---|---|
| Success — PTP confirmed (PTP-1) | — | Spawn Task 2 (collect on PTP date); set PTP_date in task |
| Fail — no contact | contact_count ≤ 3 | Reassign Task 1 (retry); increment contact_count |
| Fail — no contact | contact_count > 3 | Escalate: ส่งเรื่องให้ผู้จัดการพื้นที่ (send to AM) |
| Fail — contact made, no PTP | contact_count ≤ 3 | Reassign Task 1 (retry); increment contact_count |
| Fail — contact made, no PTP | contact_count > 3 | Spawn Task 3 (field visit) |
| SYSTEM_CANCEL | Full payment recorded | Chain ends |
| SYSTEM_CANCEL | PTP set via non-CO channel | Spawn Task 2 (collect on PTP date) |

---

### Task 2 — Collect Payment on Appointment Date (เก็บยอดตามนัดชำระ)

| Field | Value |
|---|---|
| Task ID | COLL-T2 |
| Task name (TH) | เก็บยอดตามนัดชำระ |
| Task name (EN) | Collect Payment on PTP Date |
| Trigger | PTP_date arrived (date-based trigger from Task 1 or system event) |
| Assigned to | CO (branch-level pool) |
| Close method | System-signal on payment recorded (Phase 2); Manual fallback |
| Required outcome | CO must select: Payment received / No payment — customer reachable / No payment — no contact |
| SLA | Same day as PTP_date |

**Routing logic at close:**

| Outcome | Condition | Next action |
|---|---|---|
| Success — payment received | — | SYSTEM_CANCEL; chain ends (full payment) |
| Success — new PTP set (PTP-1) | — | Spawn new Task 2 with updated PTP_date; decrement PTP retry counter |
| SYSTEM_CANCEL | Full payment recorded by system | Chain ends |
| Fail — no payment, reachable | contact_count ≤ 1 | Reassign Task 2 (retry) |
| Fail — no payment, reachable | contact_count > 1 | Spawn Task 3 (field visit) |
| Fail — no contact | contact_count ≤ 1 | Reassign Task 2 (retry) |
| Fail — no contact | contact_count > 1 | Spawn Task 3 (field visit) |

---

### Task 3 — Field Visit (ลงพื้นที่)

| Field | Value |
|---|---|
| Task ID | COLL-T3 |
| Task name (TH) | ลงพื้นที่ |
| Task name (EN) | Field Visit |
| Trigger | Spawned from Task 1 or Task 2 escalation path |
| Assigned to | CO (branch-level pool) |
| Close method | Manual (CO records field visit outcome) |
| Required outcome | CO must select: PTP obtained / Payment received / No contact / Refused / Other |
| SLA | Configurable (suggested: 3 business days) |

**Routing logic at close:**

| Outcome | Condition | Next action |
|---|---|---|
| Success — PTP obtained (get PTP -1) | — | Spawn Task 2 with new PTP_date |
| Success — SYSTEM_CANCEL (payment recorded) | — | Chain ends |
| Fail — no contact | contact_count ≤ 1 | Reassign Task 3 (retry) |
| Fail — no contact | contact_count > 1 | Spawn Task 4 (debt follow-up) |
| Fail — no specific rule match | — | Spawn Task 4 (debt follow-up) |
| SYSTEM_CANCEL | Full payment recorded by system | Chain ends |
| SYSTEM_CANCEL | contract_status → Write-off | Chain terminates; write-off workflow |

---

### Task 4 — Debt Follow-Up (ติดตามหนี้)

| Field | Value |
|---|---|
| Task ID | COLL-T4 |
| Task name (TH) | ติดตามหนี้ |
| Task name (EN) | Debt Follow-Up / Intensified Collection |
| Trigger | Spawned from Task 3 escalation path; or PTP_date < today AND no payment (system event) |
| Assigned to | CO + BM notified; AM escalation available |
| Close method | Manual (CO); system-signal if payment received |
| Required outcome | CO must select: PTP renegotiated / Payment received / Escalated to AM / No resolution |
| SLA | Configurable (suggested: 5 business days) |

**Routing logic at close:**

| Outcome | Condition | Next action |
|---|---|---|
| Success — payment received | — | Chain ends |
| Success — new PTP | — | Spawn Task 2 with new PTP_date |
| Fail — no contact | contact_count ≤ 1 | Reassign Task 4 (retry) |
| Fail — no contact | contact_count > 1 | Escalate to AM (ส่งเรื่องให้ผู้จัดการพื้นที่) |
| Fail — no specific rule match | — | Escalate to AM |
| SYSTEM_CANCEL | Full payment recorded | Chain ends |
| SYSTEM_CANCEL | contract_status → Write-off | Chain terminates |
| SYSTEM_CANCEL | Restructure or Repo initiated | Chain terminates; respective workflow |

---

## 5. Escalation to AM

When contact_count thresholds are exceeded or no routing rule matches, an escalation task is sent to the Area Manager level.

| Escalation trigger | AM action options |
|---|---|
| contact_count > 3 at Task 1 | Assign to different CO, assign field visit, or flag for restructure review |
| contact_count > 1 at Task 4 | Assign repo visit task, flag for restructure, or write-off preparation |
| AM executes มอบหมายงาน | Creates new task directly assigned to CO or branch |
| AM executes ส่งเรื่องให้ผู้จัดการพื้นที่ | Escalates to RM or HQ Ops for portfolio-level decision |

---

## 6. Full Task Chain (Linear Flow)

```
[ENTRY GATE: contract_status = Active]
            │
            ▼
┌─────────────────────────┐
│  TASK 1                 │
│  Pre-Due Reminder       │
│  แจ้งเตือนยืนยันนัดชำระ  │
└────────────┬────────────┘
             │
     ┌───────┴────────────────────────────────────┐
     │                                            │
  SUCCESS                                      FAIL
  PTP confirmed                      ┌──────────┴────────────┐
     │                         contact ≤ 3            contact > 3
     │                          (retry T1)           (→ escalate AM
     │                                                or → Task 3)
     ▼
┌─────────────────────────┐
│  TASK 2                 │
│  Collect on PTP Date    │
│  เก็บยอดตามนัดชำระ        │
└────────────┬────────────┘
             │
     ┌───────┴────────────────────────────────────┐
     │                                            │
  SUCCESS                                      FAIL
  Payment received                   ┌──────────┴────────────┐
  → Chain ends                 contact ≤ 1            contact > 1
                                (retry T2)           (→ Task 3)
                                                          │
                                                          ▼
                                               ┌─────────────────────────┐
                                               │  TASK 3                 │
                                               │  Field Visit            │
                                               │  ลงพื้นที่               │
                                               └────────────┬────────────┘
                                                            │
                                                    ┌───────┴───────────────────┐
                                                    │                           │
                                                 SUCCESS                     FAIL
                                           PTP obtained → T2        ┌────────┴────────┐
                                           Payment → ends     contact ≤ 1       contact > 1
                                                               (retry T3)      (→ Task 4)
                                                                                    │
                                                                                    ▼
                                                                     ┌─────────────────────────┐
                                                                     │  TASK 4                 │
                                                                     │  Debt Follow-Up         │
                                                                     │  ติดตามหนี้              │
                                                                     └────────────┬────────────┘
                                                                                  │
                                                                          ┌───────┴──────────────┐
                                                                          │                      │
                                                                       SUCCESS                FAIL
                                                                  Payment/PTP          Escalate to AM
                                                                  → ends/→ T2         (ส่งเรื่องฯ)
```

---

## 7. System-Signal Interrupt Map

Any task in the chain (T1–T4) can be interrupted at any time by the following system signals:

```
Active task (any)
      │
      ├─ full payment recorded ──────────────────► SYSTEM_CANCEL → chain ends
      │
      ├─ contract_status → Write-off ───────────► SYSTEM_CANCEL → write-off workflow
      │
      ├─ Restructure initiated ─────────────────► SYSTEM_CANCEL → restructure workflow
      │
      ├─ Repossession initiated ────────────────► SYSTEM_CANCEL → repo workflow
      │
      └─ PTP set via non-CO channel (>today+1) ► SYSTEM_CANCEL current → spawn T2
```

---

## 8. Account Collection State Machine

Tasks track what a CO is doing right now. Account collection state tracks where the account stands in the collection lifecycle — independently of any single task. Account state persists between tasks, survives task cancellation, and is the primary field for dashboards, escalation rules, and reporting.

### 8.1 State Definitions

| State | Code | Meaning |
|---|---|---|
| Pending | `PENDING` | Account eligible for collection; no task generated yet |
| Reminder Sent | `REMINDER_SENT` | T1 active or completed; CO has made at least one contact attempt |
| PTP Set | `PTP_SET` | PTP date confirmed by CO or non-CO channel; T2 active |
| Broken PTP | `BROKEN_PTP` | PTP date passed with no payment recorded |
| Field Visit | `FIELD_VISIT` | T3 active; CO has been directed to visit in person |
| Intensified Collection | `INTENSIFIED` | T4 active; escalated follow-up underway |
| Escalated to AM | `ESCALATED_AM` | AM-level intervention active; standard CO chain suspended |
| Paid | `PAID` | Full payment received; terminal state |
| Restructured | `RESTRUCTURED` | Restructure initiated; exits collection chain; terminal |
| Repo Initiated | `REPO_INITIATED` | AM-generated repo visit task active; exits collection chain |
| Written Off | `WRITTEN_OFF` | contract_status → Write-off; terminal |

### 8.2 State Transition Table

Each row shows what event or action triggers the transition and which role/system initiates it.

| From state | Trigger | Initiated by | To state |
|---|---|---|---|
| `PENDING` | DPD trigger fires / AM manual assign | System / AM | `REMINDER_SENT` |
| `REMINDER_SENT` | CO logs PTP in CRM | CRM signal | `PTP_SET` |
| `REMINDER_SENT` | Non-CO channel sets PTP_date > today+1 | CRM signal | `PTP_SET` |
| `REMINDER_SENT` | contact_count > 3, no PTP obtained | Task engine | `FIELD_VISIT` |
| `PTP_SET` | Full payment recorded | Payment system | `PAID` |
| `PTP_SET` | PTP_date arrives, no payment | CRM signal | `BROKEN_PTP` |
| `PTP_SET` | CO obtains new PTP (replaces existing) | CRM signal | `PTP_SET` (updated date; no duplicate T2) |
| `BROKEN_PTP` | T4 spawned | Task engine | `INTENSIFIED` |
| `FIELD_VISIT` | CO obtains PTP during visit | CRM signal | `PTP_SET` |
| `FIELD_VISIT` | Full payment received at field | Payment system | `PAID` |
| `FIELD_VISIT` | contact_count > 1, no resolution | Task engine | `INTENSIFIED` |
| `INTENSIFIED` | Full payment received | Payment system | `PAID` |
| `INTENSIFIED` | CO obtains new PTP | CRM signal | `PTP_SET` |
| `INTENSIFIED` | contact_count > 1, no resolution | Task engine | `ESCALATED_AM` |
| `ESCALATED_AM` | AM resolves; assigns new task | AM | Returns to appropriate state per AM action |
| `ESCALATED_AM` | AM initiates repo | AM | `REPO_INITIATED` |
| `ESCALATED_AM` | Restructure confirmed | LOS signal | `RESTRUCTURED` |
| Any active state | contract_status → Write-off | LOS/CRM signal | `WRITTEN_OFF` |
| Any active state | Restructure initiated | LOS signal | `RESTRUCTURED` |
| Any active state | AM generates repo task | AM | `REPO_INITIATED` |

**Constraint:** Only one active PTP exists per account at a time. When a new PTP is set, it replaces the prior PTP_date. No parallel T2 tasks are permitted.

### 8.3 State Machine Diagram

```mermaid
stateDiagram-v2
    [*] --> PENDING

    PENDING --> REMINDER_SENT : DPD trigger / AM manual assign

    REMINDER_SENT --> PTP_SET : PTP confirmed (CO or non-CO channel)
    REMINDER_SENT --> FIELD_VISIT : contact_count > 3, no PTP

    PTP_SET --> PTP_SET : New PTP replaces existing\n(no duplicate T2)
    PTP_SET --> BROKEN_PTP : PTP_date passed, no payment
    PTP_SET --> PAID : Full payment received

    BROKEN_PTP --> INTENSIFIED : T4 spawned

    FIELD_VISIT --> PTP_SET : CO obtains PTP during visit
    FIELD_VISIT --> PAID : Full payment received at field
    FIELD_VISIT --> INTENSIFIED : contact_count > 1, no resolution

    INTENSIFIED --> PTP_SET : CO obtains new PTP
    INTENSIFIED --> PAID : Full payment received
    INTENSIFIED --> ESCALATED_AM : contact_count > 1, no resolution

    ESCALATED_AM --> REMINDER_SENT : AM assigns new task to CO
    ESCALATED_AM --> PTP_SET : AM confirms PTP
    ESCALATED_AM --> REPO_INITIATED : AM initiates repo
    ESCALATED_AM --> RESTRUCTURED : Restructure confirmed (LOS)

    PENDING --> WRITTEN_OFF : contract_status → Write-off
    REMINDER_SENT --> WRITTEN_OFF : contract_status → Write-off
    PTP_SET --> WRITTEN_OFF : contract_status → Write-off
    BROKEN_PTP --> WRITTEN_OFF : contract_status → Write-off
    FIELD_VISIT --> WRITTEN_OFF : contract_status → Write-off
    INTENSIFIED --> WRITTEN_OFF : contract_status → Write-off
    ESCALATED_AM --> WRITTEN_OFF : contract_status → Write-off

    PENDING --> RESTRUCTURED : Restructure initiated
    REMINDER_SENT --> RESTRUCTURED : Restructure initiated
    PTP_SET --> RESTRUCTURED : Restructure initiated
    BROKEN_PTP --> RESTRUCTURED : Restructure initiated
    FIELD_VISIT --> RESTRUCTURED : Restructure initiated
    INTENSIFIED --> RESTRUCTURED : Restructure initiated

    PENDING --> REPO_INITIATED : AM generates repo task
    REMINDER_SENT --> REPO_INITIATED : AM generates repo task
    PTP_SET --> REPO_INITIATED : AM generates repo task
    INTENSIFIED --> REPO_INITIATED : AM generates repo task

    PAID --> [*]
    WRITTEN_OFF --> [*]
    RESTRUCTURED --> [*]
    REPO_INITIATED --> [*]
```

### 8.4 Account State on Dashboards

Account state is the primary grouping field for all management dashboards:

| Role | Dashboard use of account state |
|---|---|
| CO | Task queue shows current account state inline with each task |
| BM | Branch dashboard shows count of accounts per state; flags ESCALATED_AM and BROKEN_PTP |
| AM | Area dashboard aggregates accounts by state across all branches; ESCALATED_AM rows require action |
| RM | Regional view shows state distribution by branch and area |
| HQ Ops | Portfolio-level state heatmap; tracks flow-through rates between states |

---

## 10. Configuration Parameters (HQ Ops)

| Parameter | Default | Configurable |
|---|---|---|
| contact_count threshold for T1 escalation | 3 | Yes |
| contact_count threshold for T2/T3/T4 escalation | 1 | Yes |
| SLA — Task 1 (days before due date) | 2 | Yes |
| SLA — Task 2 (same day as PTP date) | 0 | Yes |
| SLA — Task 3 (field visit window) | 3 business days | Yes |
| SLA — Task 4 (follow-up window) | 5 business days | Yes |
| Max PTP retry count | Configurable | Yes |
| Auto-trigger DPD threshold | DPD = 0 | Yes (Phase 3) |

---

## 9. Data Captured Per Task Close and State Change

**Task closure** writes the following to the task audit trail:

| Field | Source |
|---|---|
| task_id | System |
| template_id | System |
| account_id | System |
| branch_id | System |
| actor_user_id | Authenticated user |
| action_time | Device time (not sync time) |
| outcome | CO selection |
| contact_count_at_close | System counter |
| system_signal_triggered | Boolean + signal type |
| notes | CO free text (required on fail) |

**Account state change** writes the following to the account collection state log (separate from task audit trail):

| Field | Source |
|---|---|
| account_id | System |
| from_state | System |
| to_state | System |
| triggered_by | Enum: task_outcome / system_signal / am_action |
| triggering_task_id | System (if applicable) |
| triggering_signal | Signal type (if applicable) |
| actor_user_id | System or authenticated user |
| timestamp | System time (server-side) |

The account state log is the canonical record for "where is this account in collections." It is queryable independently of task history and survives task deletion or archival.

---

## 11. Resolved Design Decisions

| # | Question | Decision |
|---|---|---|
| Q1 | How is contact_count incremented? | Per contact attempted by any branch staff member — not per task. One task retry by the same CO still counts as a separate contact attempt if a new outreach action occurred. |
| Q2 | Source of PTP_date | CRM is the system of record. Task engine reads PTP_date from CRM; CO does not log PTP into the task engine directly. |
| Q3 | SYSTEM_CANCEL latency on full payment | Near real-time acceptable. Engineering to target <60s from payment event to task cancellation. |
| Q4 | Simultaneous T2 tasks for same account | Not permitted. Only one active PTP per account at a time. New PTP replaces old PTP_date; the existing T2 task is updated (not duplicated). |
| Q5 | Who can override contact_count threshold at account level | AM only. BM does not have this authority. |

## 12. Open Questions for Technical Brief

| # | Question | Owner |
|---|---|---|
| Q6 | contact_count: does a failed call attempt (no answer) count the same as a successful contact? If so, who defines "attempted"? | Product + CRM team |
| Q7 | When a CO updates PTP_date via CRM and T2 is already active, does the existing T2 task's deadline auto-adjust to the new PTP_date or does the task engine require a cancel + respawn? | Engineering |
| Q8 | What field in CRM maps to the account collection state — is this a new field the task engine owns, or is it an existing CRM field we extend? | Engineering / CRM team |
