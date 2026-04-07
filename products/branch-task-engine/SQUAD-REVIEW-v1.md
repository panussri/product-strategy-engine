# Squad Review v1 — Branch Task Engine

**Document reviewed:** PRODUCT.md (pre-PRD discovery)
**Document type:** Product Discovery
**Review purpose:** Gate check before PRD authoring begins
**Current stage:** Pre-PRD
**Review date:** 2026-03-31
**Review outcome:** PRODUCT.md updated post-review (v1.1). Open decisions 10–14 closed 2026-04-01. See changes log at bottom.

---

## Agent Reviews

### Chief Strategist

```
STRATEGIST VERDICT: Strong Fit

STRATEGIC POSITIVES:
1. Foundational infrastructure at the right time. At 1,000 branches with informal direction via LINE, coordination failure scales linearly with portfolio growth. Every new product line (Pico, digital) added without solving this creates compounding operational risk. Building the spine before the body gets bigger is correct timing.
2. Data exhaust is the real prize. Atomic task design + system-signal completion creates a behavioral dataset (completion rates, escalation frequency, template failure patterns, per-CO signals) that no competitor with a looser branch network can replicate. This directly feeds Pillar 4 (Risk Intelligence).
3. System-enforced completion removes self-reporting bias. Tying completion to CRM/LOS events makes the signal trustworthy. Trustworthy data is what makes the data strategy real.

STRATEGIC CONCERNS:
1. The product only works if CRM and LOS are reliable sources of truth — and they are still being built. System-enforced completion built on unreliable source data is worse than manual close. This dependency is not called out as a risk and should be.
2. Escalation chains defined solely by HQ with no AM/RM override creates rigidity that will produce workarounds. AMs who know a situation warrants skipping a step will route back to LINE. Workarounds poison the behavioral data and erode adoption. AM cancellation scope partially addresses this but cancellation ≠ chain redirection.
3. "Does not track individual CO performance punitively in v1" will be revisited under pressure from Sales Management. Either commit with governance teeth, or design for it explicitly. Deferring does not make it go away.

PILLAR ALIGNMENT:
- Pillar 1 (Customer-Centricity): Neutral — operational, not customer-facing. Indirect benefit through faster follow-up.
- Pillar 2 (Trust & Regulatory Excellence): Strong — system-enforced completion and audit trail directly support Debt Collection Act documentation and BOT examination readiness.
- Pillar 3 (Digital Distribution Leadership): Neutral — enables digital operations for field staff, does not expand digital distribution.
- Pillar 4 (Risk Intelligence): Strong — atomic tasks + system signals + behavioral data exhaust feeds portfolio analytics and underwriting signal development.
- Pillar 5 (Ecosystem Partnerships): Neutral — no partnership dimension in scope.

TIER CLASSIFICATION: Tier 1 Core — operational infrastructure that unblocks portfolio scale, compliance readiness, and behavioral data collection simultaneously.

KEY QUESTION: How clean and complete is CRM data entry at branch level today, and what remediation plan exists before enforcement logic goes live?

SHARPENED VERSION: Launch in manual-close mode first. Turn on enforcement template-by-template as each signal is validated in production. Protects the behavioral dataset from being poisoned at inception.
```

---

### Senior Product Manager

```
PRODUCT MANAGER VERDICT: Strong Fit

PRODUCT POSITIVES:
1. Real operational gap with compounding cost. LINE/verbal ops is a structural liability that gets worse with every new product line added. Natural urgency argument.
2. Signal-based completion is the right call. Most task tools in field ops fail because staff self-report completion. Removing that loophole for high-stakes tasks (collections) is the core product insight.
3. Escalation chain design understands the actual work. Modeling the collection ladder as a first-class product concept — not a workaround — shows domain depth.
4. Data flywheel is a genuine strategic asset. 12–18 months of labeled task data enables collection strategy calibration and campaign targeting no competitor will have.

PRODUCT CONCERNS:
1. "Assigned to branch, not individual" has a real failure mode. If a task sits unclaimed because both CO and BM assume the other is handling it, the accountability gap is reproduced. Resolved in PRODUCT.md v1.1: task ownership model added (acting owner on In Progress, AM notified of aging unclaimed tasks).
2. Manual close eligibility creates an audit hole under pressure. BMs will manually close tasks that should escalate when KPIs are due. Manual close for eligible tasks must require a minimum input (call log entry, note, timestamp) — not a checkbox. To be specified in PRD.
3. HQ-only chain definition with no AM/RM exception path creates friction. AMs in flood-affected provinces operate differently than Bangkok branches. The AM cancellation scope helps; a pause/extend permission on escalations for AMs would further reduce workaround incentive.
4. CO UX is described minimally while HQ dashboards are detailed. CO is the primary executor — if the task interface is worse than LINE, adoption dies. CO UX must be the design anchor in PRD.
5. Offline behavior not addressed. COs in rural areas. If tasks cannot be actioned offline, fake completions logged from desks corrupt the data strategy. Resolved in PRODUCT.md v1.1: offline behavior section added with timestamp-of-action (not timestamp-of-sync) requirement.

USER PROBLEM ASSESSMENT:
- Is this a real, documented problem? Probably — description (LINE/verbal, no tracking) is specific and credible. Not yet validated from CO perspective, only from HQ/AM observation.
- User awareness: Split. HQ/AM feel it acutely. COs may not — LINE works for them today; structured task system will feel like more oversight.
- Problem severity: Painful enough to act — but pain is asymmetric. HQ feels it; COs may not until live.
- Evidence needed: CO interviews on daily work receipt/prioritization; measurement of tasks that fall through today; CRM team scope alignment session.

SOLUTION ASSESSMENT:
- Is our solution meaningfully better? 10x vs. current state (LINE/verbal). 2-3x vs. a basic task list, because of signal-based completion and escalation.
- Key differentiator: Completion tied to CRM/LOS signals.
- MVP definition: Automated task creation on DPD trigger → CO mobile queue → CRM signal closes or CO logs outcome with required note → failed task escalates → AM sees open/failed count. Collections task group only. No broadcast, no ad-hoc AM assignment, no HQ config UI in MVP.
- MVP timeline: 3–4 months if CRM integration is stable.

ROADMAP FIT:
- Complements: Branch Mobile App (PRD v1.3) — these must be roadmap-sequenced together.
- Cannibalizes: None directly. Potential scope collision with CRM task/activity tracking — must resolve before PRD.
- Engineering bandwidth: High — 4 integration dependencies + escalation engine + 2 front-end surfaces.
- Displaces: Likely competes with CRM feature work or Pico Finance pipeline for next engineering cycle.

KEY QUESTION: Will COs adopt a structured task system when LINE is faster and feels like less surveillance — and if not, what is the forcing function?

USER RESEARCH NEEDED:
1. CO field interviews (min 10, rural + urban): How do you receive and prioritize daily work? What gets missed?
2. BM/AM interviews: What percentage of collection failures involved no documented contact attempt?
3. CRM team alignment: Is task/activity tracking in CRM scope? Where does CRM end and this begin?
4. Offline connectivity reality: What is average field connectivity for COs?
5. Adoption precedent: Has this company successfully rolled out any mobile-first internal tool to COs before?
```

---

### Senior Business Analyst

```
BUSINESS ANALYST VERDICT: Strong Fit

BUSINESS POSITIVES:
1. Collections escalation automation addresses the highest-value gap. Even a 2 pp improvement in recovery rate on a ~450M THB at-risk balance = ~9M THB/year. Even the low end of the value range clears build cost in Year 1.
2. Replaces a zero-direct-cost but high-risk coordination layer (LINE) with a structured, auditable one. LINE-based ops carries PDPA data residency risk (unstructured customer data in LINE threads), Debt Collection Act compliance exposure, and zero completion visibility. The compliance risk alone justifies the investment.
3. Behavioral dataset created as byproduct is a genuine second-order asset. Feeds credit model refinement, CO effectiveness analysis, and campaign targeting — none currently possible.
4. Timing is favorable. LOS rebuild nearly complete, CRM in flight. Building now means behavioral data accumulates from day one of those systems going live.

BUSINESS CONCERNS:
1. Completion rate inflation risk. If manual close is overused, dashboards show high completion rates that don't reflect reality. Manual close governance rules needed before build.
2. Adoption is the primary risk and is not addressed. 2,000 staff switching from LINE requires a forcing function. Without one, this is a dashboard nobody checks.
3. Escalation chain quality depends on ops configuration — not a tech problem. First 90 days of chain tuning is the highest-risk period and needs dedicated ops resource, not just product.
4. CRM/LOS integration as launch gate, not checkbox. If CRM signals are unreliable in first 6 months, enforcement fires incorrectly and trust in the tool collapses precisely when adoption habits are forming.

VALUE CASE SKETCH:
- Value model: Collections recovery uplift + sales conversion improvement + management productivity recapture + behavioral dataset for strategy
- Primary value driver: Collections escalation timing
- Estimated build cost: 3.5M–6M THB (medium-low confidence — widens if CRM/LOS integration more complex than estimated)
- Estimated ongoing cost: 800K–1.2M THB/year (1 FTE ops for chain config + engineering maintenance)
- Value realization: Near-zero months 1–3. Management time savings begin months 4–6. Collections uplift measurable months 7–12. Sales attribution month 12+.
- Key assumption risk: CO adoption reaches and sustains >70% active usage. If not, value case collapses.

OPERATIONAL UPLIFT POTENTIAL:
- Collections: 13M–40M THB/year (2–8 pp recovery rate improvement, conservative to high range)
- Sales: ~7.5M THB/year in new origination NPV (low confidence — 5–6 steps from task to disbursement that the system doesn't control)
- Management efficiency: ~35,000 hrs/year recaptured from AM/RM LINE aggregation (assumes hours redirected to higher-value work — management discipline assumption)
- Data quality: Real but back-loaded 12–18 months. Do not put a number on this in Year 1 business case.

KEY QUESTION: What is the forcing function that puts this task engine in the critical path of something a CO must do — and who owns designing it?

RED FLAGS:
1. Manual close eligibility will be overused. Expect BMs to classify 60–70% of tasks as manually closeable within 6 months to protect completion rate metrics. Need explicit governance rules and an AM-level review gate.
2. Ops cost of chain configuration is invisible in the spec. 1 FTE minimum for first 18 months for chain design, testing, and tuning. This is ongoing skilled ops work, not one-time setup.
3. CRM/LOS integration timeline treated as given, not a risk. If CRM slips 3 months, enforcement doesn't exist and the task engine launches in manual mode — negating its primary advantage over LINE.
4. BOT audit trail requirements not designed in. Task lifecycle log must be exportable, immutable, timestamped. Cheaper to design in now.
5. Sales uplift figure will be overstated in internal pitches. Attribute only the conversion delta, not full pipeline value.
```

---

### Technical Architect

```
TECH ARCHITECT VERDICT: Conditional Fit

TECHNICAL POSITIVES:
1. Event-driven completion logic maps cleanly onto existing CRM/LOS architecture. PTP logs, payment events, and LOS stage transitions are already structured data points — signals exist, this product consumes them.
2. BFF pattern already in use means the mobile surface has a backend layer to route task operations through. No new architectural pattern needed.

TECHNICAL CONCERNS:
1. Event reliability is the core risk, not the task engine itself. What happens when a PTP is logged, then edited, then deleted? Does the task reopen? If a payment is reversed? The product assumes signals are clean and final — in a field ops context, they won't be. A compensating transaction model and reversal policy must be defined before task engine code is written.
2. Escalation engine has no floor. "No chain length cap" with HQ-only configuration and no technical guardrails can create infinite task loops. At 300K customers, 0.1% misconfiguration = 300 accounts with runaway tasks. Resolved in PRODUCT.md v1.1: chain validation, loop detection, and maximum depth as a configurable engine parameter.
3. Real-time dashboard at scale is not free. HQ portfolio view aggregates live operational data across 500K accounts. If this runs on the same database as the transactional task engine, read contention will degrade both. Needs read replica or materialized view strategy from day one.
4. Audit trail named but not scoped. Needs immutable, server-timestamped, role-attributed, BOT-retention-compliant, queryable dedicated store — not an existing logging system. Resolved in PRODUCT.md v1.1: audit trail specification added.
5. Dual-surface concurrency model undefined. CO sets task In Progress on mobile; BM resolves on PC Web simultaneously. Concurrency model (optimistic locking? last-write-wins?) affects both correctness and audit trail integrity. Must be defined in Technical Brief.

BUILD/BUY/PARTNER:
- Core task engine: Build — domain-specific, financial account-linked, Thai regulatory audit requirements
- Rules/automation engine: Build (thin) — simple DPD-threshold-to-task table is sufficient for v1; don't buy a rules engine platform
- Dashboard/analytics: Build on existing AWS infrastructure; consider AWS QuickSight if HQ needs export/cross-cycle analysis
- Mobile surface: Extend existing Branch Mobile App — not a new app

INTEGRATION MAP:
- Internal systems: CRM (read/write), LOS (read), Branch Mobile App BFF (read/write), PC Web BFF (read/write), Auth/HRIS (read)
- Data sources: Account DPD (LOS, near-real-time), PTP/payment/repo events (CRM, event-driven), loan booking/stage events (LOS, event-driven), staff role/branch mapping (HRIS), exception account flags (CRM/LOS)
- Integration complexity: High
- Biggest risk: Event delivery guarantees from CRM and LOS. Both systems are "new, being built" / "almost complete." If event interfaces are not yet defined as stable published contracts, system-enforced completion cannot be implemented. Building a consumer against a producer with no published contract is the single highest-risk dependency.

TIMELINE ESTIMATE:
- MVP (manual close only, no automation, no escalation): 10–14 weeks
- Full launch (rules automation + escalation + all dashboards + system-enforced signals): 6–9 months
- Key assumption: CRM/LOS event interfaces are stable and documented before task engine development begins
- Risk multipliers: CRM/LOS event instability (+2 months), HRIS branch hierarchy data quality issues (+3–4 weeks), HQ config scope creep on templates/chains pre-launch (+4–6 weeks), audit trail escalating to formal regulatory review (+4–6 weeks)

SECURITY & DATA:
- PII involved: Account DPD status (financial behavioral, high sensitivity), contact history, field visit and repo records (financial distress indicators, high sensitivity under PDPA)
- Security requirements: Role-scoped data access enforced at API layer (not UI layer). Immutable audit log. All task state changes require authenticated session with role validation. PII fields should reference account/customer IDs rather than store data redundantly.
- Risk: Branch-level visibility means all CO staff at a branch see collection/repo status for all branch customers. Define a data access log (separate from audit trail) to enable post-hoc access reviews when staff leave the organization.

KEY QUESTION: Are CRM and LOS event interfaces defined as published, stable API or message queue contracts — or will they be designed concurrently with the task engine? If concurrently, treat manual-close-only task tracking as the true MVP, and system-enforced completion as phase two.
```

---

### Risk & Compliance Officer

```
RISK & COMPLIANCE VERDICT: Conditional

COMPLIANCE POSITIVES:
1. Internal-only tooling architecture. System directs staff, not customers directly. PDPA consent obligations are partially covered by existing employment/data processing agreements.
2. System-signal completion with CRM/LOS reduces reliance on staff judgment, which strengthens audit defensibility. Every closure has an attributed signal.
3. Explicit scope boundaries ("does not make credit decisions," "does not grant repo authority") are correctly defined and must be preserved in Technical Brief as system-level controls, not just documentation.

COMPLIANCE CONCERNS:
1. [Debt Collection Act B.E. 2558, Sections 9–11] Automated escalation chain with no human checkpoint could cause the system to generate tasks that, if executed, violate contact frequency limits and contact method restrictions. The company is the directing party, not just a supervisor. Resolved in PRODUCT.md v1.1: human approval gate before repo task creation; contact frequency counter at account level.
2. [PDPA B.E. 2562, Section 40 — Automated Decision-Making] The escalation engine makes behavioral/operational decisions about individual debtors using account-level data. Whether this constitutes "significant automated decision-making" under PDPA is a gray zone. DPIA required to document the lawful basis and risk assessment. Resolved in PRODUCT.md v1.1: DPIA added as pre-go-live compliance requirement.
3. [Debt Collection Act — Visit for Repo pre-conditions] Repo requires notice periods, cure periods, and legal documentation that vary by collateral type. Auto-creating a repo visit task without confirming these conditions are met creates civil liability for the company as the instructing party. Resolved in PRODUCT.md v1.1: AM approval gate (system-enforced) before repo task creation.
4. [PDPA, Data Minimization, Section 22] "Behavioral data for strategy calibration" is underspecified as a purpose. Data processed for strategy beyond original collection purpose requires purpose limitation review. Added to compliance requirements.

REGULATORY PATHWAY:
- Primary regulator: BOT (primary lender regulator), PDPC (data processing review)
- License/approval required: No new license. Proactive BOT briefing recommended within 30 days of go-live.
- Regulatory risk: Medium — reduced to Low if all controls in compliance requirements section are implemented before go-live.

PDPA ASSESSMENT:
- Personal data: Account identifiers, DPD status, PTP history, payment history, contact history, repo event records — all linked to named individuals
- Sensitive data: No (financial data is not Section 26 special category data, but is personal data)
- Consent basis: Legitimate interest / contractual necessity (Section 24) covers collection contact. Confirm loan contract language covers "system-directed field visits."
- Key PDPA risk: Automated escalation to repo-intensity without human review. DPIA required.

DEBT COLLECTION ACT ASSESSMENT:
- Exposure: Yes — Conditional on controls being implemented
- Controls required (all system-enforced): (1) AM approval gate before Visit for Repo, (2) contact frequency counter with hard block, (3) exception pathway for disputed/hardship/complaint accounts
- Resolved in PRODUCT.md v1.1.

OPERATIONAL RISK:
- Top risk: CO executes a Visit for Repo task that is not yet legally permissible. System directed the action — full attribution chain leads to the institution.
- Key control: Pre-condition gating on repo-class tasks with AM sign-off.

REPUTATIONAL RISK:
- Worst-case narrative: "Lender uses automated system to send repo teams to customers' homes without human review." Plausible in Thailand's current consumer protection media environment. Damaging to a listed company's equity story.
- Customer fairness: Risk is real at escalation boundary. System must have exception pathways for disputed, hardship, restructuring, and complaint accounts. Resolved in PRODUCT.md v1.1.

FINANCIAL CRIME RISK:
- Exposure: Low — operational workflow tool, not a financial transaction system.
- Note: Behavioral analytics must not substitute for CDD/EDD obligations under AMLO.

KEY QUESTION: At what point in the escalation chain does a human with authority review and approve the next action for repo-class tasks — and is that gate enforced at the system level or only by policy?

RECOMMENDED ACTIONS (all must be completed):
1. Human approval gate before Visit for Repo — system-enforced. (Added to PRODUCT.md v1.1)
2. DPIA before Technical Brief is finalized. (Added to PRODUCT.md v1.1)
3. Contact frequency counter at account level. (Added to PRODUCT.md v1.1)
4. Exception pathways for disputed/hardship/restructuring/complaint accounts. (Added to PRODUCT.md v1.1)
5. Purpose boundary definition for behavioral data (data governance artifact before go-live).
6. BOT relationship team briefing within 30 days of go-live. (Added to PRODUCT.md v1.1)
7. Configurable maximum chain length parameter. (Added to PRODUCT.md v1.1 as open decision #10)
```

---

### Devil's Advocate

```
DEVIL'S ADVOCATE VERDICT: Needs Fixes (with one potential Fundamental Flaw)

FAILURE MODE 1 — The CRM/LOS Signal That Doesn't Exist Yet:
- What breaks: Completion logic depends on CRM/LOS events that both systems cannot yet reliably emit. COs currently log PTPs in LINE, not CRM. Go-live habits do not change overnight.
- Why it's likely: System-enforced completion built on unreliable signals fires incorrectly — false escalations flood AM inboxes, AMs stop trusting the system within weeks.
- Severity: High (potential fundamental flaw if not addressed)
- Fix: Define and validate each completion signal as a named event with owner, test case, and latency SLA. Tasks whose signals cannot be validated default to manual close with scheduled conversion date. Launch enforcement template-by-template. Resolved in PRODUCT.md v1.1: phased launch sequencing section added.

FAILURE MODE 2 — LINE Is Faster and This System Is Slower:
- What breaks: Adoption collapses. Staff use the task engine for audit compliance only — checking boxes after the fact.
- Why it's likely: Field COs doing collections across multiple locations find opening an app, navigating a queue, and logging outcomes more work than replying to LINE. No push notification strategy, no quick-action design, no forcing function described.
- Severity: High
- Fix: (1) Mobile notification must be actionable in one tap (quick action from notification, not navigate-to-app). (2) AM's own performance visibility must depend on task completion data — if AMs can bypass the system, they will. Forcing function is an open decision (added to PRODUCT.md v1.1, #9).

FAILURE MODE 3 — Escalation Chain Becomes De Facto Punishment Engine:
- What breaks: Every failed CO task is logged, attributed, and visible. AMs with area dashboard access can identify individual CO failure rates informally even without a formal scorecard. COs respond by gaming: set tasks to In Progress immediately to delay failed status, or convince BMs to cancel tasks before they fail.
- Why it's likely: In a Thai hierarchical branch culture, managers use available data to manage. The cancel-abuse loophole is explicit in the design (Cancelled ≠ Failed). This corrupts the behavioral dataset.
- Severity: High
- Fix: AM-level dashboard should show branch-level aggregates, not individual CO breakdowns (already stated in product spec — must be maintained as a hard constraint, not just documentation). Add a cancel rate anomaly flag: if a branch's cancellation rate is abnormally high vs. peers, it surfaces to HQ. Individual CO attribution restricted to HQ-level access only.

FAILURE MODE 4 — Escalation Chain Length Overbuilds and Floods Queues:
- What breaks: HQ builds chains as long as theoretically correct. In a branch with 50 open tasks, a CO cannot meaningfully work a ten-step chain on thirty delinquent accounts. Queue becomes noise. When everything is urgent, nothing is. Task failure detection becomes unreliable.
- Why it's likely: HQ freed from any cap will build their mental model of the ideal collection sequence. That mental model does not reflect field capacity.
- Severity: Medium
- Fix: Cap chains at 4–5 steps with justification required per step. Add CO queue depth alert — if branch open task count exceeds threshold, AM is notified rather than system continuing to auto-generate tasks. Addressed in PRODUCT.md v1.1 (open decision #10).

FAILURE MODE 5 — Manual Close Loophole for Compliance-Adjacent Tasks:
- What breaks: Broadcast tasks from HQ for compliance activities (AMLO documentation, Debt Collection Act visit confirmation) use manual close for convenience. CO attestation becomes the compliance record. In a regulatory audit, a gamed attestation = a documented false record.
- Why it's likely: Manual close eligibility is a binary template flag. HQ will apply it broadly without distinguishing operational from compliance-critical tasks.
- Severity: Medium
- Fix: Compliance-critical task category added to template spec (PRODUCT.md v1.1). Compliance-critical = system-signal only close, no exceptions. Legal/compliance sign-off required before compliance-critical templates are published.

HARDEST QUESTION: If CRM and LOS are not yet reliably logging the events this system depends on, what is the fallback — and is that fallback defensible to regulators and to branch staff evaluated on task completion rates they cannot control? If the team cannot answer this with a specific technical answer, this product should wait until the signal layer is validated. Building a task engine on unreliable signals does not create discipline; it creates documented chaos.
```

---

## Readiness Summary

| Agent | Verdict | Critical Issues | Notes |
|---|---|---|---|
| Chief Strategist | 🟢 Strong Fit | CRM/LOS dependency unacknowledged | Tier 1 Core. Phased launch sequencing needed. |
| Product Manager | 🟢 Strong Fit | CO UX deprioritized | Adoption forcing function closed (AM/RM completion rate). CRM scope collision closed. |
| Business Analyst | 🟢 Strong Fit | Manual close governance underspecified; chain ops cost invisible | Adoption forcing function closed. Value case is strong. |
| Tech Architect | 🟡 Conditional Fit | Real-time dashboard read contention; concurrency model undefined | Event reliability closed (same infra as master data). Loop detection + chain cap (5) closed. |
| Risk & Compliance | 🟡 Conditional | DPIA still outstanding | Repo gate (manual generation), contact frequency, exception pathways all closed. |
| Devil's Advocate | 🟡 Needs Fixes | Punishment engine risk; manual close gaming | Signal reliability closed. Adoption closed. Phased launch + AM dashboard restriction + cancel anomaly flag remain. |

---

## Document Readiness Verdict

| | |
|---|---|
| **Ready to proceed to PRD?** | Yes — one condition remains |
| **Hard blockers at this stage** | C4: DPIA commission (pre-Technical Brief, not pre-PRD) |
| **Conditions before PRD begins** | C1–C3, C5–C6 all closed. C4 (DPIA) is a pre-Technical Brief gate, not a PRD gate. |
| **Suggested next step** | Author PRD. Commission DPIA in parallel. |

---

## Conditions Before PRD

| # | Condition | Owner | Blocker? |
|---|---|---|---|
| C1 | ~~Resolve open decision #9: adoption forcing function~~ | ~~Product + Sales/Operations~~ | **Closed.** AM/RM completion rate is the primary management metric. Forcing function confirmed. |
| C2 | ~~Resolve open decision #11: CRM scope collision~~ | ~~Product + CRM team~~ | **Closed.** Scope is distinct. Task engine consumes CRM-processed events only. |
| C3 | ~~Confirm CRM/LOS event interfaces are stable contracts~~ | ~~Engineering~~ | **Closed.** Event architecture is the same infrastructure used for master data processing — confirmed reliable. |
| C4 | Commission DPIA for automated escalation engine | Legal/Compliance | Yes (pre-Technical Brief) |
| C5 | ~~Resolve open decision #12: repo task pre-condition checklist~~ | ~~Legal~~ | **Closed.** Repo task is manually generated by AM. No system checklist required. |
| C6 | ~~Resolve open decision #10: configurable maximum chain length default~~ | ~~Product Ops~~ | **Closed.** Chain capped at 5 steps. |

---

## Critical Issues Master List

| # | Severity | Issue | Resolution | Agent |
|---|---|---|---|---|
| 1 | 🟢 Resolved | Visit for Repo auto-creation without human gate — Debt Collection Act hard stop | AM approval gate added to escalation engine + compliance requirements | R&C, Tech, DA |
| 2 | 🟢 Resolved | No contact frequency cap — Debt Collection Act violation risk | Contact frequency counter (system-enforced) added | R&C |
| 3 | 🟢 Resolved | No exception pathways for disputed/hardship/complaint accounts | Exception Pathways section added | R&C, DA |
| 4 | 🟢 Resolved | Escalation loop detection absent — misconfigured chain can cause runaway tasks | Chain validation + loop detection added to Escalation Engine | Tech |
| 5 | 🟢 Resolved | Audit trail underspecified | Compliance Requirements section added with audit trail spec | Tech, BA |
| 6 | 🟢 Resolved | Offline behavior unaddressed — risk of post-hoc desk logging corrupting data | Offline Behavior section added with action-timestamp rule | PM |
| 7 | 🟢 Resolved | Task ownership gap — unclaimed tasks have no responsible party | Task ownership model added to Core Concepts | PM |
| 8 | 🟢 Resolved | Compliance-critical tasks indistinguishable from operational tasks | Task category field added to template spec | DA |
| 9 | 🟢 Resolved | DPIA not identified as requirement | Added to Compliance Requirements | R&C |
| 10 | 🟢 Resolved | Adoption forcing function undefined — voluntary adoption historically underperforms | AM/RM completion rate is the primary management performance metric. Adoption forced top-down through AM/RM accountability. | PM, BA |
| 11 | 🟢 Resolved | CRM/LOS signal reliability as phased launch gate | Event-based architecture confirmed reliable — same event infrastructure used for master data processing. Signal source is already production-proven. Phased launch sequencing section remains as implementation discipline. | Strategist, Tech, DA |
| 12 | 🟢 Resolved | Repo legal pre-condition checklist fields | Repo task is manually generated by AM only — not auto-created by escalation chain. Pre-condition confirmation is an operational AM process, not a system field set. Checklist spec not needed in PRD. | R&C |
| 13 | 🟢 Resolved | Maximum chain length — "no cap" not defensible to BOT | Chain length capped at 5 steps. Hard cap enforced at engine level. | R&C, DA |
| 14 | 🟢 Resolved | CRM scope collision risk | Scope confirmed distinct. CRM owns interaction data store and from-source event processing. Task engine consumes only CRM-processed and validated events. No scope overlap. | PM |

---

## Changes Made to PRODUCT.md (v1.0 → v1.1)

1. **Core Concepts — Task:** Added task ownership model (acting owner, AM notification on unclaimed aging tasks)
2. **Task Template:** Added Task Category (Operational / Compliance-critical) and Visibility fields; added compliance-critical close restriction
3. **Escalation Engine:** Added human approval gate for repo-class tasks, contact frequency enforcement, chain validation and loop detection, exception account chain suspension
4. **New section — Exception Pathways:** Disputed, hardship, restructuring, complaint account handling
5. **New section — Launch Sequencing:** Phase 1/2/3 rollout, CRM/LOS signal validation as gates
6. **New section — Compliance Requirements:** DPIA, contact frequency enforcement, repo gate, BOT notification, audit trail specification
7. **New section — Offline Behavior:** Queue caching, action-timestamp (not sync-timestamp) requirement
8. **What This Module Does NOT Do:** Strengthened individual CO performance restriction (HQ-only access to CO-level data; AM dashboards show branch aggregates only)
9. **Open Decisions:** Added #9 (adoption forcing function), #10 (chain length cap), #11 (CRM scope collision), #12 (repo pre-condition checklist)

---

## Changes Made to PRODUCT.md (v1.1 → v1.2) — 2026-04-01

10. **Open Decisions #9–12:** All closed. Adoption forcing function (AM/RM completion rate metric), chain cap (5 steps), CRM scope boundary (task engine consumes CRM-processed events only), repo task (manually generated by AM, not auto-escalated).
11. **Escalation Engine — chain cap:** Updated chain validation language to state hard cap of 5 steps.
12. **Escalation Engine — repo task:** Replaced AM approval gate with manual generation model. Repo task is not created by the chain; AM creates it manually post-chain-termination.
13. **Master List items 10–14:** All closed.
14. **Conditions Before PRD (C1–C3, C5–C6):** All closed. C4 (DPIA) remains — pre-Technical Brief gate.
