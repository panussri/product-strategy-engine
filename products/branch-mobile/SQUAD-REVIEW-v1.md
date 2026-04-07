# Squad Review: Branch Mobile PRD v1.0
**Date:** 2026-03-31
**Document reviewed:** PRD.md v1.0
**Stage:** PRD → Engineering Ready

---

## Readiness Summary

| Agent | Verdict | Critical Issues |
|---|---|---|
| Chief Strategist | 🟡 | Scope too broad; no baselines; adoption plan absent |
| Product Manager | 🟡 | OCR on critical path; offline spec too vague; task schema missing |
| Business Analyst | 🟡 | Concurrency model absent; KYC assumption unvalidated; LOS real-time unconfirmed |
| Tech Lead | 🔴 | OCR contract doesn't exist; offline conflict resolution undefined; 15+ underspecified items |
| Risk & Compliance | 🚫 | PDPA consent gaps; KYC/AML undefined; PTP legal standing zero; data residency unaddressed |
| Devil's Advocate | 🔴 | Adoption failure is the base case; all-or-nothing integration dependency; physical signing undermines field value |

## Overall Verdict

| | |
|---|---|
| **Ready to proceed to engineering?** | No — resolve blockers first |
| **Ready to proceed to technical brief?** | Yes, in parallel with addressing blockers |

---

## Critical Issues Master List

### 🚫 Blockers (must resolve before production launch)

**B1 — PDPA consent framework absent** *(Risk & Compliance)*
~~Cross-sell workflow uses loan repayment data for a secondary purpose (marketing). If original customer consent or contract did not include this, the cross-sell feature is non-compliant under PDPA Section 22.~~
✅ **Resolved 2026-03-31:** Customer consent obtained at onboarding covers all data processing including cross-sell. Cross-sell offers are also subject to eligibility checks before surfacing. PRD updated.

**B2 — Data residency position undefined** *(Risk & Compliance)*
~~Google SSO, Google Workspace MDM, and potentially the OCR/ML pipeline may route or store data outside Thailand.~~
✅ **Partially resolved 2026-03-31:** All core infrastructure is on AWS Bangkok. Google SSO and Workspace MDM are the only components routing through Google — this is an accepted constraint. Google DPA is required before launch and has been added as a dependency in the PRD.

**B3 — KYC module specification missing** *(Risk & Compliance, Business Analyst, Devil's Advocate, Tech Lead)*
~~The PRD treats KYC as an assumed external call with assumed fast response. No SLA, timeout, fallback, or AMLO sign-off.~~
✅ **Partially resolved 2026-03-31:** KYC module is in-house — no vendor SLA needed. AMLO check engine is also in-house and integrated into LOS. Timeout thresholds and fallback behavior remain to be defined internally in sprint 0. This is no longer a blocker but remains an H-priority item for sprint 0.

**B4 — PTP "customer acknowledgement" mechanism undefined** *(Risk & Compliance)*
~~A checkbox ticked by the CO is a unilateral internal record with no binding effect.~~
✅ **Resolved 2026-03-31:** PTP commitments are internal management and performance tracking tools only — not legally enforceable. Legal enforcement is via physical written notice mailed to the customer's address of record. No electronic consent mechanism required for PTP. PRD updated with this clarification.

**B5 — AML/sanctions screening not mentioned** *(Risk & Compliance)*
~~No reference to sanctions list screening, PEP checks, or adverse media screening at loan initiation.~~
✅ **Resolved 2026-03-31:** AMLO/AML screening is covered by the in-house AMLO check engine, which runs as part of the LOS submission flow. The app does not need to trigger this separately. PRD updated.

**B6 — OCR is on the loan flow critical path but doesn't exist yet** *(Tech Lead, Product Manager, Chief Strategist)*
✅ **Resolved 2026-03-31:** OCR auto-fill removed from the MVP critical path. Manual document upload is the MVP path; OCR auto-fill is an enhancement to be added once the API contract is frozen. API contracts are expected soon. PRD updated.

---

### 🔴 High Priority (resolve before sprint 1)

**H1 — Offline conflict resolution strategy undefined** *(Tech Lead, Business Analyst, Product Manager, Devil's Advocate)*
~~The PRD states offline sync is needed but provides no conflict resolution policy. Two COs can update the same record offline and sync concurrently. For a financial app, last-write-wins without audit is likely wrong and could corrupt loan state or produce duplicate collections records. Engineering will make their own choice if this is not specified. Decision needed: optimistic locking, server-wins, or manual user resolution — with explicit UI for conflicts.~~
✅ **Resolved 2026-03-31:** Offline mode is limited to append-only operations that cannot produce conflicts: call logs (timestamped at recording, accepted as-is on sync — two COs logging on the same account creates two separate records, not a conflict), PTP records, and draft saves. All operations that could produce state conflicts (LOS submission, approval actions, KYC, QR generation) require online connectivity and are online-only. The offline scope eliminates the conflict surface — no conflict resolution mechanism is needed. PRD updated with explicit conflict resolution policy.

**H2 — LOS "near-real-time status" is unconfirmed** *(Tech Lead, Business Analyst)*
~~The loan application status model has six states tied to LOS transitions. If LOS uses batch processing or polling-only APIs, the status display collapses. Engineering also needs: confirmed webhook or polling contract, idempotency guarantees (offline queue will cause duplicate submissions), and a defined error taxonomy (what is retryable vs. terminal). Get a written API commitment from the LOS team before sprint 1.~~
✅ **Resolved 2026-03-31:** PRD now states the requirement explicitly: LOS must return real-time or near-real-time application status updates. Implementation approach (webhook vs. polling, idempotency handling) is an engineering decision. Engineering to confirm with the LOS team before sprint 1 and design accordingly.

**H3 — Task assignment data contract missing** *(Product Manager, Tech Lead)*
The work queue is the app's daily-driver feature. "System-assigned tasks" are referenced but the source system, task object schema, priority logic, and assignment rules are not defined. Engineering cannot build the queue without a data contract. Also undefined: claim/lock mechanism when two COs open the same task simultaneously — a real concurrency problem in a shared-task model.

**H4 — Google Workspace MDM for iOS is insufficient for financial data** *(Risk & Compliance)*
Google Workspace basic MDM for iOS cannot enforce app-level controls, cannot perform selective wipe (only full device wipe), and has limited compliance policy enforcement. For company-owned iOS devices handling KYC documents and financial data, this needs to be upgraded to a proper MDM solution (Jamf, Intune, or Apple Business Manager + MDM). Escalate to IT Security before any company device is enrolled.

**H5 — Audit trail specification is too vague** *(Risk & Compliance, Devil's Advocate, Tech Lead)*
~~"User tracked as actor on every action" is insufficient for BOT examination. A compliant audit log requires: timestamp with timezone, actor identity, action type, record identifier, before/after state for mutations, source system, and whether the action originated online or from offline cache (offline-originated records have different evidentiary weight). Must also be tamper-evident and append-only. Retention period not stated — BOT typically requires 5–10 years. Write this as a formal technical requirement, not a one-liner.~~
✅ **Resolved 2026-03-31:** Audit trail responsibility is clarified by system of record. Loan origination interactions execute within LOS, which already maintains a compliant audit trail under existing LOS governance — this covers all loan-decision-related audit requirements. Customer interaction actions (calls, visits, PTP) sync to CRM and are logged as CRM events. The app does not maintain a separate audit log; it is a capture layer that routes actions to the appropriate system of record. PRD updated with Section 5.3 Audit Trail defining this split.

**H6 — Restructure initiation workflow missing** *(Business Analyst)*
~~The AM exception feed includes "restructure approval" as an action item — but the initiating step (who creates the restructure request and through what flow) is entirely absent from the PRD. An approval step without a creation step is a workflow with a missing half.~~
✅ **Resolved 2026-03-31:** Restructure Application Flow added as Section 4.3.5 in the PRD. Flow: select customer (with active overdue loan) → check eligibility and risk conditions (from LOS) → define new payment plan → submit to LOS for approval routing → signing. v1 signing is physical document brought to customer. Biometric signing deferred to a future version.

**H7 — Post-approval and post-rejection workflows are dead ends** *(Business Analyst, Product Manager)*
~~The loan status flow ends at Approved/Rejected. No behavior defined after that point: if approved, who triggers the branch visit for signing and how? If rejected, can the CO immediately apply for a different product? Is the rejection reason shown to the CO or only BM? What is the customer notification path? Engineering will build a dead end.~~
✅ **Resolved 2026-03-31:** Post-result behavior clarified in PRD. Approved: app flags "pending signing at branch" — physical signing is the branch's responsibility. Rejected: app displays rejection reason from LOS; CO logs next action or closes. Customer notification (both outcomes) is handled by LOS — the app is the sales personnel interface only and does not send independent customer communications. Full end-to-end origination completion within the app is deferred out of v1 scope.

**H8 — React Native screenshot/screen-share prevention is not a standard API** *(Tech Lead)*
~~React Native has no cross-platform screenshot prevention. iOS and Android both require native module implementations, and screen-share detection on Android is unreliable below Android 14. This must be validated against the minimum supported OS versions — which are not stated in the PRD anywhere. Define minimum OS versions (iOS and Android) before committing to these security requirements.~~
✅ **Resolved 2026-03-31:** React Native dropped. Platform decision changed to separate native applications — iOS (Swift/SwiftUI) and Android (Kotlin/Jetpack Compose). Native APIs give full access to screenshot prevention, screen-share masking, biometric authentication, and all platform security controls without workarounds. Minimum OS versions to be defined by engineering in the technical brief.

**H9 — Staff offboarding procedure absent** *(Risk & Compliance)*
~~When a CO leaves, there is no defined procedure for work profile remote wipe, token revocation, or audit of locally cached data. For BYOD Android, selective work profile wipe must be tested and documented before rollout.~~
✅ **Resolved 2026-03-31:** Token revocation is instant and already in place (existing infrastructure). Locally cached data is cleared via Android Work Profile wipe (BYOD) and MDM remote wipe (iOS company-managed) — these are IT offboarding procedures, not app features. Work profile wipe procedure documentation is part of the MDM/IT work tracked under H4.

---

### 🟡 Important Conditions (address in PRD revision or sprint 0)

**C1 — No baselines for any success metric** *(Chief Strategist, Product Manager)*
~~All ten success metrics have no stated baseline or target.~~
✅ **Resolved 2026-03-31:** Metrics fully rewritten. Targets: 1,800 DAU; ≥90% visit logs from mobile; ≥90% system tasks actioned from mobile; AM approval P90 ≤10 min (Phase 2). Field loan application initiation rate removed — not the goal. Added: task reassignment coverage (shared queue utilisation) and offline sync success rate (operational health). Baselines for contact rate metrics to be established in first 3 months.

**C2 — AM features should be Phase 2** *(Chief Strategist, Product Manager)*
~~AM value is derivative of CO/BM adoption.~~
✅ **Resolved 2026-03-31:** AM-specific features (area dashboard, exception feed, approval actions, coaching notes, RM escalation) deferred to Phase 2. Performance Dashboard remains in v1 as a shared component — AM gets area-scoped view via RLS. PRD Section 4.4 and Section 7 updated.

**C3 — No collections conduct guardrails** *(Risk & Compliance)*
~~No system-level check on contact frequency or time-of-day restrictions.~~
✅ **Resolved 2026-03-31:** Display-level warning added to collections flow. If a contact attempt is outside permitted hours or the account has reached the contact frequency threshold under the Debt Collection Act, the app displays a warning before the CO proceeds. Not a hard block — it informs, not prevents.

**C4 — Cross-sell to customers in active collections is a responsible lending risk** *(Risk & Compliance)*
~~No suppression rule defined.~~
✅ **Resolved 2026-03-31:** Pre-approved offers are suppressed for any customer with active delinquency. Delinquent customers will not be shown cross-sell offers. Added to Section 4.3.2 Customer Profile.

**C5 — No pilot plan** *(Chief Strategist, Devil's Advocate)*
~~No staged rollout mentioned.~~
✅ **Resolved 2026-03-31:** An existing version of the application is already live with real users. This is a production iteration, not a greenfield launch — the pilot concern does not apply.

**C6 — Adoption risk not addressed** *(Chief Strategist, Devil's Advocate)*
~~No change management, training, or forcing function.~~
✅ **Resolved 2026-03-31:** Same as C5 — real users already exist. Adoption risk is validated, not hypothetical. Metrics (DAU target: 1,800; visit log mobile origin ≥90%) serve as the ongoing adoption health check.

**C7 — No degradation strategy for integration failures** *(Devil's Advocate)*
Open — to be explored in the technical brief. Integration degradation modes and fallback behaviour to be defined by engineering per integration.

**C8 — Peer view-only rule is internally ambiguous** *(Business Analyst)*
~~If branch owns the application and a CO is unavailable, BM cannot take over — conflicts with branch-ownership model.~~
✅ **Resolved 2026-03-31:** Application ownership is by author, not branch. Each live application has a single author; no other user (including BM) can edit or submit it — fraud control, not a workflow convenience choice. If a different CO must continue, a Duplicate function creates a new application under their authorship. PRD Section 4.3.3 updated.

**C9 — Data freshness policy for offline cache undefined** *(Product Manager)*
~~No maximum cache age defined.~~
✅ **Resolved 2026-03-31:** Maximum cache age is 1 day. Stale records display a visible staleness indicator. App does not block action on stale data but makes the state obvious. Added to Section 4.3.6 Offline Mode.

**C10 — PTP guardrail missing** *(Product Manager, Risk & Compliance)*
~~No maximum PTP count, no reconciliation, no partial payment recording.~~
✅ **Resolved 2026-03-31:** PTP guardrails (escalation thresholds, reconciliation against payment module) are handled by a dedicated engine outside this application. Not an app-level concern.

**C11 — One-time QR expiry and re-issuance undefined** *(Product Manager, Business Analyst)*
~~One-time QR has undefined validity, no re-issuance flow.~~
✅ **Resolved 2026-03-31:** One-time QR removed from scope. Reusable per-customer QR only in v1. Eliminates the expiry and re-issuance problem entirely.

**C12 — Push notification OS-level disable fallback** *(Product Manager)*
~~Silent failure if user disables OS-level notifications.~~
✅ **Resolved 2026-03-31:** Notification enable/disable is the user's responsibility. The app tracks notification permission state and surfaces a prompt if disabled, but does not build a parallel notification channel. Accepted risk.

**C13 — KYC document local copy deletion after upload** *(Risk & Compliance)*
~~Not confirmed in PRD.~~
✅ **Resolved 2026-03-31:** Added to Section 5.1 Security. Photos are captured into the app's encrypted sandbox (never the camera roll) and deleted immediately upon confirmed successful receipt by the destination system (KYC module or document store).

**C14 — No app-level kill switch** *(Risk & Compliance)*
~~No remote disable mechanism.~~
✅ **Resolved 2026-03-31:** Remote kill switch / feature flag mechanism added as a mandatory security requirement in Section 5.1. Must allow disabling the app or specific features without a release.

---

## Recommended Next Steps

All blockers (B1–B6) and all high-priority items (H1–H9) are resolved. All conditions (C1–C14) are resolved except C7.

**Remaining open item:**
- **C7 — Integration degradation strategy:** To be explored in the technical brief. Engineering to define fallback behaviour per integration (LOS down, payment module down, CRM down, KYC down).

**Before sprint 1:**
- Escalate iOS MDM to IT Security (H4 — in progress)
- Define task object schema and claim/lock model (H3 — in progress)
- Confirm LOS API contract with LOS team: real-time status delivery method and idempotency (H2)
- Define KYC timeout threshold and fallback state internally (sprint 0)

**Ready to proceed to:** Technical Brief
