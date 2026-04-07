# Product Requirements Document
## Branch Mobile Application

**Version:** 1.3 (Draft)
**Status:** In Review
**Last updated:** 2026-03-31
**Owner:** Product Management

---

## 1. Overview

### 1.1 Background

Branch staff — primarily Credit Officers — are responsible for three core revenue activities: booking new loans, collecting on overdue accounts, and selling products to customers. The majority of this work happens outside the branch, in the field. Current tooling is entirely PC-bound, making it impossible to execute these activities effectively while mobile.

### 1.2 Product Vision

Two separate native mobile applications (iOS: Swift/SwiftUI; Android: Kotlin/Jetpack Compose) serving as the primary operational tool for branch staff when working away from a desk — enabling them to manage their full workload, serve customers on-site, and keep all activity logged and synced in real time. Separate native codebases are chosen to maximise platform capability over code shareability.

### 1.3 Scope of This Document

This PRD covers **v1** of the Branch Mobile application. It defines requirements for three user roles: Credit Officer (CO), Branch Manager (BM), and Area Manager (AM). Regional Manager and above are out of scope for v1.

---

## 2. Goals

### 2.1 Business Goals

- Enable loan applications to be initiated anywhere, not only at the branch
- Increase collections contact rate by equipping COs with mobile tools for calls and payment QR generation
- Improve cross-sell conversion by surfacing pre-approved offers at the point of customer interaction
- Give Area Managers real-time visibility and approval capability while traveling

### 2.2 User Goals

| Role | Goal |
|---|---|
| CO | Complete my daily workload from the field without needing to return to a PC |
| BM | See everything happening in my branch and support my team without being desk-bound |
| AM | Know which branches need attention right now and action approvals from anywhere |

### 2.3 Non-Goals

- Replacing the Loan Origination System (LOS)
- Replacing the CRM
- Processing or receiving payments directly
- Serving Regional Managers or above
- Handling physical document signing (remains a branch activity)

---

## 3. Users

### 3.1 User Roles

| Role | Approx. Count | Device Type |
|---|---|---|
| Credit Officer (CO) | ~2,000 (majority) | BYOD (Android) / Company-managed (iOS) |
| Branch Manager (BM) | One per branch | BYOD (Android) / Company-managed (iOS) |
| Area Manager (AM) | Fewer, oversees 10–16 branches each | BYOD (Android) / Company-managed (iOS) |

### 3.2 User Context

**Credit Officer / Branch Manager**
- Spends significant time in the field visiting customers or making calls
- Needs to act on their branch's full workload — calls, visits, loan applications, collections
- Works in areas with potentially unreliable connectivity
- May be using a personal device

**Area Manager**
- Moves between branches throughout the day
- Does not do operational case work; monitors and makes approval decisions
- Primary mobile need: awareness of exceptions and processing approvals without needing a laptop

### 3.3 Data Ownership Model

Ownership of all work items (applications, tasks, call logs, collection records) is at the **branch level**, not the individual. This enables seamless cover when a staff member is unavailable.

- Any branch staff member can view and pick up any branch task
- The acting user is recorded on every action for audit purposes
- System-assigned tasks are allocated to the branch, not to a named individual
- Peers can view all branch applications but cannot edit or submit on behalf of another user

**Organisational Hierarchy:**
```
Region
└── Area  ← AM scope
    └── Branch  ← BM / CO scope (lowest operational unit)
        └── User  ← actor and audit trail, not owner
```

---

## 4. Features

### 4.1 Authentication

- **Google SSO** — single sign-on via Google Workspace
- On first login, user is associated with their branch and role (provisioned externally)
- Session management: biometric lock on app open; auto-lock after 5–10 minutes of inactivity
- Token refresh handled silently in the background; session expiry prompts re-authentication without data loss

### 4.2 Performance Dashboard (All Roles)

A single dashboard component with row-level security — same UI, different data scope per role.

| Role | Data scope |
|---|---|
| CO / BM | Their branch |
| AM | Their area — all branches aggregated + branch-level breakdown |

**Metrics displayed:**
- New loans booked vs. monthly target
- Collections recovery rate vs. target
- Product sales vs. target

AM can tap any branch in the breakdown to drill into that branch's view (read-only).

---

### 4.3 Credit Officer & Branch Manager Features

BM has access to the same feature set as CO. All data is scoped to the branch.

#### 4.3.1 Work Queue (Home Screen)

The branch's unified task list. Serves as the CO's primary daily interface.

**Task sources:**

| Source | Type | Examples |
|---|---|---|
| System-assigned | Mandatory | Collections calls (prioritised by days past due), follow-up calls from CRM, scheduled visits |
| Self-created | Flexible | Ad-hoc calls, self-planned visits |

**Behaviour:**
- System-assigned tasks are visually distinguished from self-created tasks
- Any branch staff member can pick up any queued task
- Tasks are ordered by priority (days past due for collections; chronologically for others)
- Completed tasks are removed from queue and logged

#### 4.3.2 Customer Profile

Accessed from the work queue or via search.

**Displayed information:**
- Basic info: name, contact number, address (from CRM)
- Account summary: active loans, outstanding balances, repayment track record
- Interaction history: previous calls, visits, notes (from CRM)
- Eligibility: products held vs. pre-approved offers available (from LOS via CRM). Pre-approved offers are suppressed for customers with any active delinquency — ineligible customers will not be shown cross-sell offers.

#### 4.3.3 Loan Application Flow

The app initiates and captures — the LOS processes and approves. The app is a front-end capture tool, not a replacement for the LOS.

**Flow:**
```
1. Select customer
   └── Surface pre-approved offers (from LOS) or start new application

2. Select product / campaign / offer

3. Capture documents
   ├── KYC documents  →  KYC Module (synchronous, inline result)
   └── Loan documents →  OCR/ML Pipeline (asynchronous, variable time)
       └── On completion: auto-fill form fields for CO to review and confirm

4. Complete application form
   (fields pre-filled where OCR succeeded; CO fills remainder)

5. Submit to LOS
   └── LOS returns: Approved / Pending / Rejected with reason

6. Display result
   ├── If approved: flag "pending signing at branch"
   └── If rejected: display rejection reason from LOS; CO logs next action or closes
```

**Application status states:**
```
Draft → Docs Submitted → Processing → Docs Verified → Submitted to LOS → Approved / Rejected
```

**Rules:**
- Application can be saved as draft at any step
- All in-progress branch applications are visible in the work queue
- Each application has a single author — the CO who created it. No other user can edit or submit that application. This is a fraud control: shared editability on a live application creates an unauditable chain of custody.
- Peers (including BM) can view any branch application but cannot edit or submit on behalf of the author
- If a different CO needs to continue work, a Duplicate function is available to create a new application under their own authorship; the original draft is preserved
- CO receives push notification when OCR processing completes
- Signing occurs at branch — app marks the application as pending branch visit; printing is handled via existing branch systems
- Customer notification (approval or rejection) is handled by LOS — the app displays the LOS result only and does not send independent customer communications
- Full in-app loan origination completion (end-to-end without branch visit) is out of scope for v1; the app is the initiation and capture layer only

#### 4.3.4 Collections Flow

COs do not handle cash. All collections are digital or recorded as commitments.

**Trigger:** Overdue account appears in branch work queue.

**Options available to CO:**

| Option | Description |
|---|---|
| Generate QR | Per-customer account QR, reusable for any payment amount |
| Record PTP | Capture: committed amount, committed date, customer acknowledgement |
| Log outcome | Not reached / disputed / escalate |

Payment confirmation is received from the payment module and auto-logged. CO does not manually confirm a payment was made.

**Collections conduct warning:** If a contact attempt is outside permitted hours or the account has reached the contact frequency threshold under the Debt Collection Act, the app displays a warning before allowing the CO to proceed. This is a display-level guardrail — the CO is informed but not blocked.

#### 4.3.5 Call Logging

Structured capture — not free-text notes. Every call outcome is a logged CRM event.

**Capture fields:**
- Outcome: Reached / No answer / Wrong number / Callback requested
- If reached: topic discussed, next action
- Next action options: schedule follow-up call, schedule visit, no further action

Synced to CRM on completion (or queued for sync if offline).

#### 4.3.5 Restructure Application Flow

Restructure requests are initiated by branch staff through an application flow. The AM exception feed approval (Section 4.4.2) is the downstream step — this is the initiating half of that workflow.

**Flow:**
```
1. Select customer
   └── Must have an active overdue loan eligible for restructure

2. Check conditions
   ├── Customer eligibility (credit standing, account status — from LOS)
   └── Risk conditions (per restructure policy — from LOS)

3. Define new payment plan
   └── Proposed terms: installment amount, schedule, duration

4. Confirm and submit to LOS
   └── Routes for AM approval if above BM authority threshold

5. Signing
   └── v1: Physical document brought to customer; paper signing required
   └── Future consideration: biometric signing within app (not in v1 scope)
```

**Rules:**
- Restructure application follows the same draft-save and work queue visibility rules as loan applications
- Customer notification on outcome is handled by LOS, not the app
- BM may approve within their authority threshold; above threshold routes to AM

#### 4.3.6 Offline Mode

Branch staff operate in areas with unreliable connectivity. Core flows must work offline.

**Offline-capable:**
- View work queue (last synced state)
- View customer profile (last synced state)
- Log call outcomes
- Save loan application drafts
- Record PTP commitments

**Online-only:**
- Document upload and OCR processing
- KYC verification
- LOS submission and approval
- QR code generation (requires payment module)
- Real-time task sync

**Conflict resolution policy:**
Offline operations are limited to append-only actions that cannot produce conflicts:
- Call logs and PTP records are timestamped at the time of recording and accepted as-is on sync — two COs logging calls on the same account creates two separate records, not a conflict
- Draft saves are per-application records; they do not mutate shared loan state

Operations that could produce state conflicts — LOS submission, approval actions, KYC verification, QR generation — require online connectivity and are classified as online-only above. The offline scope is intentionally narrow to eliminate the conflict surface entirely.

**Data freshness:**
- Cached data has a maximum age of 1 day
- If the cached data for a customer or account is older than 1 day, the app displays a visible staleness indicator on that record — the user is informed the data is not live and should reconnect to refresh before taking consequential action
- The app does not block action on stale data but makes the staleness state obvious

**Sync behaviour:**
- Actions taken offline are queued locally in the app's encrypted sandbox
- Auto-sync when connectivity returns
- CO can view pending sync items
- No data leaves the app sandbox — no export, no share sheet, no file system access

---

### 4.4 Area Manager Features

> **Phase 2 — not in v1 scope.**
> AM-specific features (area dashboard, exception feed, approval actions) are deferred to Phase 2. CO and BM adoption must be validated first before building the management layer on top.
> The Performance Dashboard (Section 4.2) remains in v1 as a shared component — AM will have access to it with area-level RLS, but the AM-specific features below are Phase 2.

AM's mobile experience is focused on monitoring and decision-making, not operational execution.

#### 4.4.1 Area Dashboard

Same dashboard component as CO/BM, scoped to the AM's full area. Branches listed with performance status. AM can tap any branch to view a read-only branch-level view (identical to what the BM sees).

#### 4.4.2 Exception Feed

The AM's primary action surface. Two categories:

**Action-required (blocking — AM must respond):**

| Exception | Available Actions |
|---|---|
| Loan application pending AM approval | Approve / Reject with reason |
| Loan restructure pending AM approval | Approve / Reject with reason |

Approval thresholds are configurable by policy and vary by product type. They are not hardcoded.

**Informational (AM may coach or escalate):**

| Exception | Available Actions |
|---|---|
| Branch significantly behind monthly target | Add coaching note to BM / Acknowledge |
| High-value account stagnant (e.g. 60+ DPD, no movement) | Escalate to RM / Add note to BM / Acknowledge |
| No branch activity logged (2+ days) | Add note to BM / Acknowledge |
| PTP broken — repeat occurrence | Escalate to RM / Add note to BM / Acknowledge |

**AM action set:**

| Action | Description |
|---|---|
| Approve | Applies to loan applications and restructures within AM's authority |
| Reject with reason | Rejection must include a written reason, visible to branch staff |
| Add note to BM | Coaching or guidance note; visible to BM and branch staff |
| Escalate to RM | Routes the exception to Regional Manager for awareness |
| Acknowledge | Marks as seen; removes from active feed; still visible in history |

AM cannot override decisions made by other users.

---

## 5. Non-Functional Requirements

### 5.1 Security & Data Protection

Given BYOD usage and the sensitivity of financial and personal data, the following controls are mandatory:

| Requirement | Control |
|---|---|
| Screenshot prevention | Disable OS-level screenshot within app |
| Clipboard restriction | Disable copy/paste from sensitive fields (customer data, account numbers) |
| Device loss / theft | Biometric lock; short inactivity timeout; remote wipe of app data |
| Backup prevention | Exclude app data from iCloud and Google device backup |
| Compromised device | Detect rooted (Android) / jailbroken (iOS) devices and block access |
| Screen sharing | Mask or blur sensitive fields when screen sharing is detected |
| Notification content | Push notifications must never include customer names, account numbers, or financial figures in the preview |
| KYC / loan document photo deletion | Document photos captured in-app are stored only in the app's encrypted sandbox (never saved to camera roll). Photos must be deleted from local storage immediately upon confirmed successful receipt by the destination system (KYC module or document store). |
| Remote kill switch | A remote feature flag mechanism must be in place to allow disabling the app or specific features (e.g., loan initiation, approval flow) without a release. Required for response to security incidents, critical bugs, or rogue access. |

### 5.2 Data Privacy & Compliance (PDPA)

- Customer consent for data processing — including use for cross-sell offer surfacing — is obtained at onboarding. This covers the app's use of account and repayment data for pre-approved offer display.
- Cross-sell offers are subject to eligibility checks before surfacing. Ineligible customers will not be shown offers.
- All core data infrastructure is hosted on AWS Bangkok (Thailand). Google SSO and Google Workspace MDM are the only components that route through Google's infrastructure. A Data Processing Agreement (DPA) with Google is required and must be in place before launch.
- AMLO/AML sanctions screening and PEP checks are handled by an in-house AMLO check engine integrated into the LOS. The app does not perform these checks directly — they are executed as part of the LOS submission flow.
- PTP commitments recorded in the app are **internal management and performance tracking tools only**. They carry no legal enforceability. Legally enforceable collection notices are issued separately as physical documents mailed to the customer's address of record. This must be clearly understood by all users and not communicated to customers as binding agreements.

### 5.3 Audit Trail

The app is a capture layer feeding into two systems of record:

| Action Type | System of Record | Audit Trail Owner |
|---|---|---|
| Loan origination actions (submission, approval, rejection, status transitions) | LOS | LOS — existing audit trail applies; all loan interactions execute within LOS and are logged there |
| Customer interaction actions (call logs, visit outcomes, PTP records) | CRM | CRM — all app interactions sync to CRM and are logged as CRM events |

The app does not maintain a separate audit log. Its responsibility is to ensure every action routes to the correct system of record and is captured there. The actor (logged-in user) is recorded on every submitted action.

### 5.4 Device Management

| Platform | Deployment Approach |
|---|---|
| iOS (company-managed) | Google Workspace MDM policy |
| Android (BYOD) | Android Work Profile — app runs in isolated work container; personal and work data are fully separated; work profile can be wiped remotely without affecting personal data |

### 5.5 Push Notifications

Full push notifications are required. Branch staff receive all notifications scoped to their branch. AM receives notifications scoped to their area.

**Notification event map:**

| Event | Recipient |
|---|---|
| OCR processing complete | Branch staff |
| KYC result (blocking) | Branch staff |
| LOS approval / rejection returned | Branch staff |
| New system-assigned task added to branch queue | Branch staff |
| PTP due date reminder | Branch staff |
| Loan application submitted for AM approval | AM |
| Restructure submitted for AM approval | AM |
| Branch significantly behind target | AM |
| High-value account stagnant | AM |
| PTP broken (repeat) | AM |

Notification body must use generic language only. Customer identifying information must not appear.

### 5.6 Performance

- Work queue and customer profile must load within 2 seconds on a standard 4G connection
- Offline mode must be available within 3 seconds of connectivity loss detection
- OCR processing time is outside app control — the app must communicate processing state clearly and not block the user while waiting

### 5.7 Accessibility

- Minimum font size and contrast ratios must meet WCAG 2.1 AA for mobile
- All interactive elements must meet minimum touch target size (48x48dp)

---

## 6. Integrations

| System | Integration Type | Direction | Notes |
|---|---|---|---|
| CRM | API | Bidirectional | Read customer profiles, interaction history, pre-approved offers; write call logs, visit outcomes |
| Google SSO | OAuth 2.0 | Auth only | Token stored in device Keychain / Keystore (never AsyncStorage) |
| Payment Module | API | Read + trigger | Generate reusable per-customer QR codes; receive payment confirmation events |
| KYC Module | API | Bidirectional | In-house module. Submit document images; receive pass/fail verification result. In-house ownership means SLA and timeout behavior are under internal engineering control. |
| LOS | API | Bidirectional | Submit loan applications; receive approval status; read pre-approved offer data. In-house AMLO/AML check engine runs as part of LOS submission flow. **Requirement:** LOS must return real-time or near-real-time application status updates. Implementation approach (webhook vs. polling) is an engineering decision. |
| OCR/ML Pipeline | API | Bidirectional | Submit loan document images; receive structured field extraction result (async). In development — API contracts pending. Manual document upload is the MVP path; OCR auto-fill is an enhancement layered on top once the contract is frozen. |

---

## 7. Out of Scope (v1)

- Regional Manager role
- In-app document signing
- Cash handling or direct payment processing
- Loan processing (handled entirely by LOS)
- Full CRM functionality (app is a field-focused subset)
- Web or desktop version
- Staff onboarding and provisioning flows (handled externally)
- Full end-to-end loan origination completion within the app (initiation and capture only in v1)
- **AM-specific features — deferred to Phase 2:** Area Dashboard (AM scope), Exception Feed, AM approval/reject actions, coaching notes, RM escalation. Performance Dashboard is shared and remains in v1.

---

## 8. Dependencies

| Dependency | Owner | Risk |
|---|---|---|
| LOS API for application submission and pre-approved offers | LOS team | Blocking for loan flow. API contract and idempotency/webhook spec required before sprint 1. |
| Payment Module API for QR generation and confirmation events | Payment team | Blocking for collections flow |
| KYC Module API for document verification | KYC team (in-house) | Blocking for KYC flow. Internal — must define timeout threshold and fallback state before sprint 1. |
| CRM API for customer data and interaction logging | CRM team | Blocking for all customer-facing features |
| OCR auto-fill feature | Internal (in development) | API contracts pending. Not on the MVP critical path — loan flow ships with manual document upload first. OCR auto-fill added as enhancement once contract is frozen. |
| MDM enrollment process for iOS (Google Policy) | IT / Ops | Required before rollout to company-managed devices |
| Android Work Profile provisioning guide | IT / Ops | Required before BYOD rollout |
| Configurable approval threshold system in LOS | LOS team | Required for AM approval routing to work correctly |
| Google Data Processing Agreement (DPA) | Legal / IT | Required before production launch — covers Google SSO and Workspace MDM data routing |

---

## 9. Assumptions

- Customer consent obtained at onboarding covers all data processing in this app, including cross-sell offer surfacing
- CRM exposes pre-approved offer data from LOS in a consumable API format
- LOS API supports external application submission and returns real-time or near-real-time status
- LOS submission flow invokes the in-house AMLO/AML check engine — the app does not need to trigger this separately
- Payment module can generate reusable per-customer QR codes via API
- KYC module is in-house; timeout thresholds and fallback behavior are under internal engineering control and will be defined during sprint 0
- Google MDM policy is already configured for iOS company-managed devices
- User role and branch assignment are provisioned externally (not within this app)
- PTP commitments are internal records only and are not communicated to customers as legally binding

---

## 10. Success Metrics

Primary goal: prove that field staff are doing their operational work on mobile, not reverting to PC. Metrics are grouped by what they measure.

### Adoption

| Metric | Target |
|---|---|
| Daily active users | 1,800 of enrolled staff on any given working day |
| Visit log mobile origin rate | ≥90% of visit logs submitted from mobile (not desktop) |
| Task pickup from mobile | ≥90% of system-assigned tasks actioned (claimed or completed) from mobile |

### Field Execution Quality

| Metric | Target | Notes |
|---|---|---|
| Collections contact rate | Calls + visits logged per CO per day vs. pre-app baseline | Baseline to be established in first 3 months |
| Task reassignment coverage | % of tasks completed by a CO other than the first to view them | Measures that the shared queue model is actively being used, not just available |
| Application completion rate | % of drafted applications that reach LOS submission | Measures form quality and follow-through; low rate indicates friction in the capture flow |
| PTP fulfillment rate | % of PTPs recorded that result in confirmed payment within the committed window | Cross-referenced against payment module data |

### Operational Health

| Metric | Target | Notes |
|---|---|---|
| Offline sync success rate | ≥99% of queued offline actions sync successfully on reconnect | Failures indicate data integrity risk |
| AM approval response time (P90) | ≤10 minutes from notification to approval/rejection action | Phase 2 metric — tracked once AM features launch |

---

## 11. Open Questions

None from discovery. All major decisions are resolved. New questions to be logged here as development progresses.
