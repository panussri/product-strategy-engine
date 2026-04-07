# Branch Mobile — Product Discovery

**Status:** Exploration / Pre-PRD
**Last updated:** 2026-03-31
**Working title:** Branch Mobile (name TBD)

---

## Problem Statement

Branch staff — primarily Credit Officers — perform most of their work outside the branch: visiting customers, making collection calls, and initiating loan applications on-site. Current systems are PC-bound, creating friction for any work done in the field. This application closes that gap.

---

## Target Users

| Role | Count (approx) | Description |
|---|---|---|
| Credit Officer (CO) | Majority of ~2,000 | Frontline field staff: books loans, collects on accounts, sells products |
| Branch Manager (BM) | One per branch | Same operational scope as CO, responsible for one branch |
| Area Manager (AM) | Fewer | Oversees 10–16 branches, approves loans and restructures |
| Regional Manager | Excluded from v1 | Works on PC, no case-by-case work, no approvals |

**Device model:** BYOD and company-managed devices, both iOS and Android.

---

## Platform

Separate native applications — iOS (Swift/SwiftUI) and Android (Kotlin/Jetpack Compose).

**Rationale:** Maximum platform capability over code shareability. Native gives full access to screenshot prevention APIs, screen-share masking, biometric authentication, background app refresh controls, and security controls without workarounds or third-party shims. Two codebases are the accepted trade-off.

---

## Core Integrations

| System | Purpose |
|---|---|
| CRM | Customer profiles, interaction history, pre-approved offers, call/visit logging |
| Google SSO | Authentication |
| Payment Module | QR code generation for collections payments |
| KYC Module | Identity verification — cross-checks new images against existing records |
| Loan Origination System (LOS) | Loan application submission, approval status, pre-approved offer data |
| OCR/ML Pipeline | Document reading for loan origination — async, variable processing time. Auto-fill feature in development. |

---

## Data & Ownership Model

- **Atomic unit is the branch**, not the individual user.
- Applications, tasks, call logs, and collection records belong to the branch.
- The logged-in user is tracked as the actor on every action (audit trail).
- Any branch staff member can pick up any branch task — enables seamless cover when a CO is sick or unavailable.
- System-assigned tasks are allocated to the branch, not to a specific individual.
- Peer visibility: all branch staff can see all branch applications (view access; edit/submit rules TBD).

**Hierarchy:**
```
Region
└── Area (AM scope)
    └── Branch (BM/CO scope — lowest operational unit)
        └── User (actor, not owner)
```

---

## Security & Data Protection

Critical requirements given BYOD and sensitive financial/PII data:

| Risk | Control |
|---|---|
| Screenshots of customer data | Disable at OS level within app |
| Copy/paste out of app | Disable clipboard for sensitive fields |
| Lost or stolen device | Remote wipe of app data; biometric lock; short session timeout |
| Personal device backup (iCloud/Google) | Exclude app data from device backup |
| Rooted/jailbroken device | Detect and block access |
| Screen sharing exposure | Mask/blur sensitive fields |
| Session left open | Auto-lock after inactivity (5–10 min) |

**Push notification rule:** Notifications must never include customer names, account numbers, or financial figures in the preview. Use generic text only (e.g., "You have a pending approval").

---

## Feature Set

### All Roles — Performance Dashboard (with Row-Level Security)

Same dashboard structure for all roles. Data scope determined by the logged-in user's role and branch/area/region assignment.

| Role | Dashboard scope |
|---|---|
| CO / BM | Their branch metrics |
| AM | Their area — all branches aggregated + branch breakdown |

**Metrics tracked:**
- New loans booked vs. target
- Collections recovery rate vs. target
- Product sales vs. target

Branch-level breakdown visible to AM, drillable to branch view.

---

### Credit Officer (CO) & Branch Manager (BM)

BM has the same feature set as CO, scoped to their full branch.

#### Work Queue (Home Screen)

Unified queue — two task sources, visually distinguished:

```
Branch Queue
├── Assigned (system-generated, mandatory)
│   ├── Collections calls — auto-prioritized by days past due
│   ├── Follow-up calls — scheduled callbacks from CRM
│   └── Scheduled visits
└── Self-created (CO-initiated, flexible)
    ├── Ad-hoc calls
    └── Self-planned visits
```

Assigned tasks show obligation indicator. Queue is shared across all branch staff — anyone can pick up any task.

#### Customer Profile

- Basic info, contact, address (CRM)
- Account history: active loans, repayment track record
- Previous interactions log
- Products held vs. products eligible for (pre-approved offers from LOS via CRM)

#### Loan Application Flow

App is a capture and initiation tool — it feeds the LOS, does not replace it.

```
1. Select customer → surface pre-approved options or start new application
2. Select campaign / product / offer
3. Capture documents (photo upload — KYC docs, income proof, etc.)
   ├── KYC docs → routed to KYC module (fast, inline result)
   └── Loan docs → routed to OCR pipeline (async, variable speed)
4. OCR auto-fill: when processing completes, system pre-fills form fields for CO to confirm
5. Submit to LOS → LOS returns application status
6. Show approval result from LOS
7. Flag "pending signing at branch" if required
```

**Application status model:**
```
Draft → Docs Submitted → Processing → Docs Verified → Submitted to LOS → LOS Result (Approved / Rejected)
```

- Applications can be saved as draft at any step
- CO receives push notification when async OCR processing completes
- All in-progress applications visible in branch queue

**Physical signing:** Still required at branch for now. App flags the application as pending branch visit for signing. Printing is handled at branch via existing systems.

#### Collections Flow

CO does not handle cash under any circumstances.

```
Trigger: Overdue account appears in branch queue
Options:
  A. Generate payment QR → customer scans → payment module confirms → auto-logged
  B. Record Promise-to-Pay (PTP) → capture: amount, committed date, customer acknowledgement
  C. Log outcome → not reached / disputed / escalate
```

**QR code:** Two modes supported:
- **Static QR** — per customer account, reusable for any payment
- **One-time QR** — per collection event, tied to exact overdue amount

CO can choose which to generate depending on context.

#### Call Logging

Structured workflow, not a free-text note:
- Outcome: reached / no answer / wrong number / callback requested
- If reached: what was discussed, next action
- Schedule follow-up call or visit
- Synced back to CRM

#### Offline Capability

- Key flows (work queue, customer profile, draft applications, call logging) work offline
- Actions taken offline queued locally and auto-synced when connectivity returns
- CO can see what's pending sync
- Data stays within app sandbox — no export, no file system access, no share sheet

---

### Area Manager (AM)

AM does not do operational work on mobile. The app is a monitoring and exception management tool for use while traveling between branches.

#### Area Dashboard

Same dashboard component as CO/BM, scoped to area. Branches listed with performance status. Tap any branch → read-only branch view (same as BM view).

#### Exception Feed

Two categories — action-required and informational.

**Action-required (blocking):**

| Exception | AM Action |
|---|---|
| Loan approval pending (above BM threshold) | Approve / Reject with reason |
| Loan restructure approval pending | Approve / Reject with reason |

**Informational (coaching / escalation):**

| Exception | AM Action |
|---|---|
| Branch significantly behind target | Add coaching note to BM / Acknowledge |
| High-value account stagnant (e.g., 60+ DPD, no movement) | Escalate to RM / Add note to BM / Acknowledge |
| No branch activity logged (2+ days) | Add note to BM / Acknowledge |
| PTP broken (repeat) | Escalate / Add note / Acknowledge |

**Full AM action set:**

| Action | When |
|---|---|
| Approve | Loan applications, restructures — within AM authority only |
| Reject with reason | Loan applications, restructures |
| Add note to BM | Coaching, guidance, context |
| Escalate to RM | Cases beyond AM authority |
| Acknowledge | Seen, monitoring, no action needed — clears from feed |

AM cannot override decisions made by others.

---

## What the App Explicitly Does NOT Do

- Does not process loans (LOS does)
- Does not handle document signing (branch does, physically)
- Does not process payments (payment module does)
- Does not replace the CRM (syncs to it)
- Does not serve Regional Managers (they use PC; no approvals in their role)

---

## Device Management

| Platform | Approach |
|---|---|
| iOS (company-managed) | Google Policy (MDM via Google Workspace) |
| Android (BYOD) | Android Work Profile — app installed in isolated work container, personal data fully separated |

Android Work Profile provides a strong security boundary on BYOD: app data cannot be accessed by personal apps, and the work profile can be wiped remotely without touching personal data.

---

## Push Notification Strategy

Full push notifications required at all levels.

- **Branch staff (CO/BM):** Receive all notifications scoped to their branch
- **AM:** Receives notifications scoped to their area — primarily exception feed events and approval requests

Notification content must never expose customer names, account numbers, or financial figures in the preview. Generic text only (e.g., "A document is ready for review", "You have a pending approval").

**Events that trigger notifications:**

| Event | Recipient |
|---|---|
| OCR processing complete on loan doc | Branch staff |
| KYC check result (if blocking) | Branch staff |
| LOS returns approval / rejection | Branch staff |
| New system-assigned task added to branch queue | Branch staff |
| PTP due date reminder | Branch staff |
| Loan application submitted for AM approval | AM |
| Restructure submitted for AM approval | AM |
| Branch significantly behind target | AM |
| High-value account stagnant | AM |
| PTP broken (repeat) | AM |

---

## Open Decisions

| # | Question | Status |
|---|---|---|
| 1 | Peer application permissions | **Closed — view only, no edit or submit** |
| 2 | QR code type | **Closed — both static per customer and one-time per event** |
| 3 | MDM strategy | **Closed — Google Policy on iOS; Android Work Profile on BYOD** |
| 4 | Push notification scope | **Closed — full push, branch staff get all branch notifications** |
| 5 | AM loan approval threshold | **Closed — policy-driven and product-dependent, must be configurable (not a static value)** |
| 6 | Peer submit/edit permissions | **Closed — view only** |
