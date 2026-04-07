# Squad Review v2 — Branch Task Engine PRD v1.0

**Document reviewed:** PRD v1.0
**Document type:** Product Requirements Document
**Review purpose:** Gate check before Technical Brief authoring
**Current stage:** PRD
**Review date:** 2026-04-01
**Review outcome:** PRD iterated to v1.1 post-review. All 14 issues addressed. See changes log in PRD Section 15.

---

## Readiness Summary

| Agent | Verdict | Critical Issues | Notes |
|---|---|---|---|
| Chief Strategist | 🟢 Strong Fit | CO performance data governance needs formal artifact — not just dashboard restriction | Tier 1 Core confirmed. Leadership prioritization decision must be documented. |
| Product Manager | 🟡 Conditional Fit | OQ-3 Phase 1 blocker; 20-char minimum failure; Phase 1 task failure UI missing; AM mobile view missing | All four resolved in v1.1 |
| Business Analyst | 🟢 Strong Fit | No baseline plan; manual close rate metric too blunt; OQ-5 staffing must be Phase 2 pre-condition | All three resolved in v1.1 |
| Technical Architect | 🟡 Conditional Fit | Event SLA unquoted; signal validation gate too low; HRIS sync frequency; CRM event non-delivery; OF-06 encryption standard | All five are Technical Brief items — none block PRD |
| Risk & Compliance | 🟡 Conditional | EX-03 contact loophole; CF-02 needs legal cap; DPIA scope; access log retention; staff PDPA basis | Two system requirements resolved in v1.1; three compliance gates added |
| Devil's Advocate | 🔴 Needs Fixes | 20-char note placebo; Phase 1 failure invisible; repo gate metric wrong incentive; cancel flag gaming | All four resolved in v1.1 |

---

## Document Readiness Verdict (post-v1.1 iteration)

| | |
|---|---|
| **Ready to proceed to Technical Brief?** | Yes — with open items for Technical Brief |
| **Blockers** | None remaining in PRD |
| **Open items for Technical Brief** | Event SLA spec; signal validation gate thresholds; HRIS sync frequency and failure behavior; CRM/LOS event non-delivery failure mode; offline encryption standard (AES-256, device secure enclave) |
| **Compliance gates before Phase 1** | P1-G9 (CO data governance policy, HR + Legal sign-off); Legal confirmation on data access log retention; Legal confirmation of staff PDPA lawful basis |
| **Compliance gates before Phase 2** | P2-G6 (DPIA, expanded scope to include staff behavioral data) |
| **Suggested next step** | Commission DPIA (expanded scope). Author Technical Brief. |

---

## Critical Issues Master List — v1.0 → v1.1

| # | Severity | Issue | Resolution in v1.1 | Agent |
|---|---|---|---|---|
| 1 | 🟢 Resolved | OQ-3 (outcome lists) was open question — should be Phase 1 blocker | Moved to Phase 1 pre-condition (P1-G0). Removed from Open Questions. | PM, DA |
| 2 | 🟢 Resolved | TC-08 20-char minimum is governance placebo | Restructured to mandatory outcome selection + 50-char minimum note | PM, DA |
| 3 | 🟢 Resolved | Phase 1 task failure is invisible — teaches wrong habit | Added TQ-08, TQ-09, NF-02a: failed state visible, CO/BM notified, no silent disappearance | PM, DA |
| 4 | 🟢 Resolved | EX-03 contact task loophole on complained/disputed accounts | EX-03 revised: contact-type tasks require AM authorization; non-contact may continue | R&C, DA |
| 5 | 🟢 Resolved | CF-02 "approaches" undefined; no legal cap on threshold | Warning at 80%, hard block at 100%; legal cap constraint added at configuration time | R&C |
| 6 | 🟢 Resolved | Repo gate metric measures speed, incentivizes bypassing legal check | Replaced with repo task compliance rate (100%, tracked by Legal/Compliance) | BA, DA |
| 7 | 🟢 Resolved | DPIA scope covered only debtor side — staff behavioral data missing | DPIA scope expanded to include staff behavioral data and employment PDPA lawful basis | R&C |
| 8 | 🟢 Resolved | DB-08 cancel anomaly flag creates gaming — no explanation mechanism | AM must enter mandatory reason before dismissing flag; recorded in audit trail | DA |
| 9 | 🟢 Resolved | Data access log retention 2 years — likely insufficient | Updated to 5 years, pending Legal confirmation; Legal confirmation added as Phase 1 gate | R&C |
| 10 | 🟢 Resolved | No baseline measurement plan for success metrics | Phase 1 baseline period (4 weeks, no targets) added at top of Section 14 | BA |
| 11 | 🟢 Resolved | Manual close rate metric too blunt — applies across all task groups | Metric revised to per-task-group calculation; overall rate is monitoring only | BA |
| 12 | 🟢 Resolved | AM mobile view unspecified | Section 6.9.1 and DB-08a added defining AM mobile view scope | PM |
| 13 | 🟢 Resolved | OQ-5 (HQ Ops staffing) left as open question | Moved to Phase 2 pre-condition (P2-G0). Removed from Open Questions. | BA |
| 14 | 🟢 Resolved | CO performance data governance needs formal artifact | Added P1-G9: written policy, HR + Legal sign-off, required before Phase 1 go-live | Strategist |

---

## Open Items for Technical Brief

These were raised by the Technical Architect and are not PRD-level requirements — they must be resolved during Technical Brief authoring:

| # | Item | Why It Matters |
|---|---|---|
| TB-1 | Specify the actual event SLA from master data processing infrastructure (delivery guarantee, retry window, max latency) | Task completion latency and false escalation risk depend on this |
| TB-2 | Raise signal validation gate from 50 to ≥500 scenarios per signal type; include edge cases (duplicate events, out-of-order, late-arriving, wrong-template accounts) | 50 scenarios is smoke test, not production confidence |
| TB-3 | Define HRIS sync frequency and behavior on role/branch change (immediate re-sync required) | Stale HRIS = access control gap on branch transfer |
| TB-4 | Define CRM/LOS event non-delivery failure mode (dead-letter queue, reconciliation job, or equivalent) | Event non-delivery = false escalation; must be handled explicitly |
| TB-5 | Specify offline encryption standard: AES-256, hardware-backed key via device secure enclave (iOS Keychain, Android Keystore) | "Encrypted sandbox" in OF-06 is a placeholder, not a spec |
