# Technical Brief: Branch Mobile Application

**Version:** 1.0
**Status:** Draft
**Based on:** PRD v1.3
**Date:** 2026-03-31
**Owner:** Engineering Lead (to be assigned)

---

## 1. Purpose

This document translates PRD v1.3 into an engineering-ready specification. It covers system architecture, integration contracts, offline behaviour, security implementation, and the data model. It is the input for sprint planning and technical estimation.

---

## 2. Platform and Stack

| | iOS | Android |
|---|---|---|
| Language | Swift | Kotlin |
| UI Framework | SwiftUI | Jetpack Compose |
| Min OS | TBD by engineering (must support screenshot prevention and biometric APIs) | TBD by engineering (FLAG_SECURE support requires API 1+; screen-share detection reliable from API 34) |
| Distribution | App Store (company-managed via MDM) | Google Play / direct APK (Work Profile) |
| Codebase | Separate | Separate |

**Rationale for separate native codebases:** Full access to platform security APIs (FLAG_SECURE, isSecureTextEntry overlay, background screen masking, biometric, jailbreak/root detection) without cross-platform shim limitations.

---

## 3. High-Level Architecture

```
┌─────────────────────────────────┐
│         Mobile App              │
│   iOS (Swift)  │  Android (Kt)  │
└────────┬────────────────────────┘
         │ HTTPS / OAuth 2.0
         ▼
┌─────────────────────────────────┐
│      Backend for Frontend       │  ← single API surface for the app
│           (BFF)                 │      handles auth, routing, caching
└─┬──────┬──────┬──────┬──────┬──┘
  │      │      │      │      │
  ▼      ▼      ▼      ▼      ▼
 CRM    LOS   KYC  Payment  OCR/ML
               Mod   Module  Pipeline
```

**Backend for Frontend (BFF):** The app talks to a single BFF, not directly to each backend system. The BFF owns:
- Auth token validation
- Request routing and response shaping per role
- Row-level security enforcement (branch/area scoping before data leaves the server)
- Push notification dispatch
- Offline sync endpoint (queue ingestion)
- Feature flag delivery

This decouples the mobile app from internal system topology and prevents direct exposure of LOS, CRM, and KYC APIs to a mobile client.

---

## 4. Authentication and Session Management

### Flow
```
App open
  └─► Check local session token (Keychain / Keystore)
        ├─► Valid + not expired → biometric prompt → app unlocks
        ├─► Expired → silent refresh via refresh token → app unlocks
        └─► No token / refresh fails → Google SSO login screen
```

### Google SSO (OAuth 2.0)
- Use platform-native OAuth libraries: `AppAuth` (iOS), `AppAuth-Android`
- Access token and refresh token stored exclusively in device Keychain (iOS) / Keystore (Android)
- Never stored in UserDefaults, SharedPreferences, AsyncStorage, or local files
- Token scopes: identity + email only (role and branch assignment are provisioned server-side, not derived from Google claims)

### Session Rules
- Biometric lock on every app open
- Auto-lock after 5–10 minutes of inactivity (configurable server-side)
- On lock: sensitive views are blurred/hidden before the lock screen renders (prevents app-switcher data exposure)
- Token revocation is instant via server-side session invalidation — existing tokens rejected immediately on next API call

### Role and Branch Resolution
- On first login: BFF resolves user's role (CO / BM / AM) and branch/area assignment from the provisioning system
- Cached locally in encrypted storage; re-validated on each session start
- Role changes take effect on next login

---

## 5. Data Model and Hierarchy

```
Organisation
└── Region
    └── Area  (AM scope)
        └── Branch  (BM / CO scope — atomic ownership unit)
            ├── Users  (actors — not owners)
            ├── Applications  (loan + restructure)
            ├── Tasks  (system-assigned + self-created)
            ├── Call Logs
            ├── Visit Logs
            └── PTP Records
```

### Key Model Rules

**Application ownership:**
- `application.authorId` = CO who created it
- `application.branchId` = branch it belongs to
- Only `authorId` user can edit or submit
- All branch users can read all branch applications
- Duplicate creates a new `application` record with the duplicating user's `authorId`; original is preserved

**Task model (schema pending — H3):**
- `task.branchId` — owned by branch, not individual
- `task.source` — SYSTEM | SELF_CREATED
- `task.claimedBy` — nullable; set when a user opens/picks up a task
- Concurrency: optimistic locking on claim — last-writer conflict surfaces to UI (engineering to define claim/lock mechanism once H3 schema is delivered)

**Audit trail:**
- Every write operation sends `actorId` + `timestamp` + `actionType` to the BFF
- Loan actions route to LOS (LOS is system of record; its audit trail governs)
- Interaction actions (calls, visits, PTP) route to CRM (CRM is system of record)
- The app does not maintain an independent audit store

---

## 6. API Integrations

All requests flow through the BFF. The BFF holds credentials and API contracts for each downstream system. The mobile app never calls downstream systems directly.

### 6.1 CRM

| Direction | Operations |
|---|---|
| Read | Customer profile, account summary, interaction history, pre-approved offer list |
| Write | Call log events, visit log events, PTP records |

- Pre-approved offers are filtered by BFF before delivery: customers with active delinquency have their offer list returned empty
- Interaction writes are fire-and-forget with local queue for offline

### 6.2 Google SSO

- OAuth 2.0 authorization code flow with PKCE
- BFF validates token with Google on each session start
- No customer data transits Google infrastructure

### 6.3 Payment Module

| Direction | Operations |
|---|---|
| Read + trigger | Generate reusable per-customer QR code |
| Receive | Payment confirmation events (webhook or poll — engineering to confirm with payment team) |

- QR generation is online-only
- Payment confirmation auto-creates a log entry against the relevant collection record

### 6.4 KYC Module (in-house)

| Direction | Operations |
|---|---|
| Write | Submit document image(s) for a customer |
| Read | Receive pass/fail verification result (synchronous inline) |

- Synchronous call — result returned before the loan flow continues
- Timeout threshold and fallback state: defined by internal engineering in sprint 0
- Document images: submitted from app's encrypted sandbox; deleted locally upon confirmed upload (HTTP 200 from KYC module upload endpoint)

### 6.5 LOS

| Direction | Operations |
|---|---|
| Write | Submit loan application; submit restructure application |
| Read | Application status updates; pre-approved offer data |

- **Requirement:** LOS must deliver real-time or near-real-time status updates
- Implementation: engineering to confirm with LOS team whether webhook push or polling is available; design accordingly
- Idempotency: the offline sync queue may submit duplicate requests on reconnect — BFF must deduplicate by application ID before forwarding to LOS
- AMLO/AML check engine runs inside the LOS submission flow — app does not call it separately

### 6.6 OCR/ML Pipeline (in development)

| Direction | Operations |
|---|---|
| Write | Submit loan document image(s) |
| Read | Receive structured field extraction result (asynchronous) |

- API contract not yet frozen — this integration is not on the v1 critical path
- MVP loan flow uses manual document upload; OCR auto-fill is layered on once the contract is available
- On OCR completion: BFF pushes a notification to branch staff; app retrieves pre-filled fields and presents for CO review

---

## 7. Offline Architecture

### What is offline-capable

| Operation | Offline behaviour |
|---|---|
| View work queue | Served from local cache (last synced state) |
| View customer profile | Served from local cache (last synced state) |
| Log call outcome | Written to local sync queue with timestamp |
| Save loan application draft | Written to local encrypted store |
| Record PTP commitment | Written to local sync queue with timestamp |

All other operations (LOS submission, KYC, QR generation, document upload) require connectivity and present a clear offline state UI.

### Local Storage

- Encrypted SQLite database (SQLCipher or platform equivalent) in the app's sandboxed container
- Encryption key tied to device biometric / Keychain / Keystore
- App data excluded from iCloud and Google device backup

### Sync Queue Design

```
SyncQueue table:
  id          UUID
  actionType  ENUM (CALL_LOG | PTP_RECORD | DRAFT_SAVE)
  payload     JSON (encrypted at rest)
  createdAt   TIMESTAMP (device time — recorded at action time, not sync time)
  syncedAt    TIMESTAMP (null until successfully synced)
  retryCount  INT
  status      ENUM (PENDING | SYNCING | SYNCED | FAILED)
```

- On reconnect: process queue in FIFO order
- Each item retried up to N times (engineering to define N) before surfacing as FAILED to the user
- Failed items are visible in a "Pending sync" view — user can retry or discard

### Data Freshness

- Cache TTL: 24 hours per record
- Records older than 24 hours display a staleness indicator
- App does not block action on stale data but makes the state visible
- On reconnect: background refresh of cached records for the user's branch

---

## 8. Security Implementation

### Screenshot and Screen Recording Prevention

| Platform | Implementation |
|---|---|
| iOS | Apply `UITextField.isSecureTextEntry` overlay or UIView cover on `applicationWillResignActive`; use `UIScreen.isCaptured` (iOS 11+) to detect screen recording and mask sensitive content |
| Android | Apply `WindowManager.LayoutParams.FLAG_SECURE` at the Activity level; screen-share detection via `MediaProjection` events (reliable from API 34) |

Minimum OS versions must be set to versions where these APIs are stable. Engineering to define and add to PRD.

### Clipboard Restriction

- Sensitive fields (customer name, account number, financial figures): disable copy on selection
- iOS: override `canPerformAction(_:withSender:)` on UITextField/UITextView
- Android: override `onTextContextMenuItem` and filter `android.R.id.copy`

### Biometric Authentication

- iOS: LocalAuthentication framework (`LAContext.evaluatePolicy`)
- Android: BiometricPrompt API (Jetpack Biometric library)
- Fallback: device passcode (no password-only fallback for staff devices)

### Jailbreak / Root Detection

- iOS: Check for Cydia, unusual file paths, sandbox escape (use a maintained library; do not roll custom detection)
- Android: Check for `su` binary, test-keys build, SafetyNet / Play Integrity API
- On detection: block app launch, log the attempt, notify BFF

### Document Photo Handling

1. Camera access scoped to app only — photos captured directly into app's encrypted sandbox
2. Never written to camera roll or photo library
3. BFF upload returns HTTP 200 with confirmed document ID
4. App deletes the local file from sandbox immediately on confirmed receipt
5. If upload fails: file retained in sandbox; retry on next attempt; surface failure to user

### Background Screen Masking

- On `applicationWillResignActive` / `onPause`: overlay a branded splash screen over the app window
- Prevents sensitive data appearing in app switcher or screenshots taken during transition

### App-Level Kill Switch

- Feature flag service (hosted on BFF or a dedicated flag provider)
- Flags checked on app open and on each session refresh
- Flags can disable: entire app login, loan initiation flow, approval flow, collections flow, or specific integrations
- App displays a maintenance screen with a generic message when a kill flag is active
- Flag state cached locally for up to 5 minutes to handle brief connectivity loss

---

## 9. Push Notifications

### Infrastructure

| Platform | Service |
|---|---|
| iOS | Apple Push Notification Service (APNs) |
| Android | Firebase Cloud Messaging (FCM) |

BFF owns dispatch. App registers device token with BFF on each login; BFF maps token to `userId` and `branchId` (or `areaId` for AM).

### Routing Model

```
Branch staff (CO / BM):
  Topic: branch-{branchId}
  Receives: all events scoped to their branch

Area Manager (Phase 2):
  Topic: area-{areaId}
  Receives: all events scoped to their area
```

### Notification Payload Rules

- `title` and `body` must use generic text only — no customer names, account numbers, amounts, or loan IDs in the visible preview
- All identifying context (e.g. application ID for deep-link) sent in the `data` payload only (not displayed in the notification preview)
- App processes `data` payload on open to navigate to the correct screen

### Notification Event Map

| Event | Topic | Notes |
|---|---|---|
| OCR processing complete | branch-{id} | Triggers when OCR pipeline returns result |
| KYC result (blocking) | branch-{id} | Only sent if result requires CO action |
| LOS approval / rejection | branch-{id} | Sent on LOS status transition |
| New system task added | branch-{id} | Task pushed from CRM/task engine |
| PTP due date reminder | branch-{id} | Day-of reminder |
| Loan application for AM approval | area-{id} | Phase 2 |
| Restructure for AM approval | area-{id} | Phase 2 |
| Branch behind target | area-{id} | Phase 2 |
| High-value account stagnant | area-{id} | Phase 2 |
| PTP broken (repeat) | area-{id} | Phase 2 |

### Notification Permission Tracking

- On app open: check OS-level notification permission state
- If disabled: surface a one-time prompt explaining the impact on loan status updates
- Track permission state server-side for operational visibility
- No in-app fallback notification channel — user responsibility

---

## 10. Loan Application State Machine

```
                  ┌─────────┐
                  │  Draft  │  ◄── can save at any step
                  └────┬────┘
                       │ KYC docs uploaded
                       ▼
              ┌────────────────┐
              │ Docs Submitted │
              └───────┬────────┘
                      │ Loan docs sent to OCR
                      ▼
              ┌────────────────┐
              │   Processing   │  (OCR pipeline running — async)
              └───────┬────────┘
                      │ OCR result received
                      ▼
              ┌────────────────┐
              │ Docs Verified  │  (fields pre-filled; CO reviews & confirms)
              └───────┬────────┘
                      │ CO submits
                      ▼
           ┌──────────────────────┐
           │  Submitted to LOS    │
           └──────┬───────────────┘
                  │
       ┌──────────┴──────────┐
       ▼                     ▼
  ┌──────────┐         ┌──────────┐
  │ Approved │         │ Rejected │
  └──────────┘         └──────────┘
  "Pending branch       Show reason
   visit for signing"   CO logs next action
```

**State transition rules:**
- Only the application author can trigger transitions (draft → submitted)
- Transitions are server-validated — the BFF enforces state machine rules; client does not trust local state for progression
- Draft is the only state where the application is locally writable; all other states are read-only on the client
- LOS is authoritative for Approved/Rejected — the app reflects what LOS returns
- Customer notification on any outcome is LOS's responsibility — the app displays the result only

### Restructure Application State Machine

Same state machine as loan application. Initiated by CO/BM; approval routing determined by BFF based on configurable threshold (BM threshold → approved inline; above BM threshold → routes for AM approval in Phase 2).

---

## 11. Collections Conduct Warning

The BFF is responsible for evaluating whether a contact attempt is compliant:

```
CO initiates call log or visit log
  └─► BFF checks:
        ├─► Is current time within permitted contact hours?
        └─► Has contact frequency limit been reached for this account?
              ├─► Compliant → proceed
              └─► Non-compliant → return warning flag to app
                    └─► App displays warning overlay before CO can proceed
                         (CO can acknowledge and proceed — not a hard block)
```

The permitted hours and frequency thresholds are configurable server-side, not hardcoded in the app.

---

## 12. Device Management Integration

| Platform | MDM | Capability |
|---|---|---|
| iOS (company-managed) | Google Workspace MDM | App installation, configuration, remote wipe |
| Android (BYOD) | Android Work Profile | Isolated container, work profile remote wipe (does not touch personal data) |

**IT dependency (H4):** Google Workspace MDM for iOS is insufficient for full financial data controls. Escalation to IT Security is in progress — outcome may require upgrade to Jamf, Intune, or Apple Business Manager + MDM. Engineering should not build device management assumptions until the MDM decision is confirmed.

**Offboarding trigger:**
- Token revoked server-side (instant)
- IT triggers MDM remote wipe of work profile (Android) or app data (iOS)
- No app-side offboarding logic required

---

## 13. Performance Targets

| Screen | Target | Condition |
|---|---|---|
| Work queue load | ≤2 seconds | Standard 4G connection, cached data available |
| Customer profile load | ≤2 seconds | Standard 4G connection |
| Offline mode available | ≤3 seconds after connectivity loss detected | Cached data < 24 hours old |
| App cold start to home screen | TBD by engineering | |

OCR processing time is outside app control. The app must communicate processing state clearly (progress indicator, estimated wait if available) and must not block the user while waiting.

---

## 14. Open Items for Engineering

| Item | Owner | Priority | Notes |
|---|---|---|---|
| H3 — Task object schema and claim/lock model | Product | Sprint 0 blocker | Schema to be provided by product team; engineering cannot build the work queue without it |
| H4 — MDM for iOS | IT Security | Sprint 0 blocker | Google Workspace MDM may be insufficient; outcome determines device management architecture |
| KYC timeout threshold and fallback state | Engineering (internal) | Sprint 0 | In-house module — define internally with KYC team |
| LOS API contract | LOS team | Sprint 1 blocker | Confirm real-time status delivery method (webhook vs. poll), idempotency guarantee |
| C7 — Integration degradation modes | Engineering | Technical brief revision | Define what the app displays and allows when each integration is unavailable (LOS down, CRM down, payment module down, KYC down) |
| Minimum OS versions | Engineering | Before security spec is finalised | Must validate screenshot prevention and screen-share APIs against target min versions |
| OCR/ML Pipeline contract | Internal | Non-blocking (Phase 2 enhancement) | API contract pending; not on v1 critical path |

---

## 15. Phase 2 Scope (AM Features)

The following are fully designed in PRD v1.3 but deferred until CO/BM adoption is validated:

- Area Dashboard (AM RLS scope)
- Exception Feed (action-required and informational)
- AM Approve / Reject with reason
- Add coaching note to BM
- Escalate to RM
- Acknowledge
- AM push notification routing (`area-{areaId}` topics)
- AM approval response time metric (P90 ≤10 minutes)

The Performance Dashboard is in v1 — AM receives area-scoped access via the shared RLS component.

---

## 16. Success Metrics Instrumentation Requirements

The app must emit the following events to support success metrics. Event tracking must be specified as explicit engineering requirements, not inferred.

| Event | Metric it supports |
|---|---|
| `session_start` with `deviceType` (mobile/desktop) | DAU |
| `visit_log_submitted` with `source` (mobile/desktop) | Visit log mobile origin rate |
| `task_actioned` with `source` (mobile/desktop) | Task pickup from mobile |
| `task_completed_by` with `originalAssignee` vs `actingUser` | Task reassignment coverage |
| `application_draft_created` | Application completion funnel |
| `application_submitted_to_los` | Application completion rate |
| `sync_queue_item_synced` / `sync_queue_item_failed` | Offline sync success rate |
| `notification_permission_state` on session start | Notification health |
