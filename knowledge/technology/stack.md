# Technology Stack

## Loan Origination System (LOS)

New LOS in build — migration from legacy system almost complete. Significantly more flexible than the old one (which required full re-key on any workflow error).

**Modules:**
1. Loan campaign setup — configurable campaigns, controlled by product + risk teams
2. Smart form — dynamic application forms per campaign/product
3. Risk engine — assigns risk level, routes application to correct approver tier
4. Workflow engine — orchestrates the origination process end-to-end
5. Document checker
6. Approver module — human decision at each tier
7. Disbursement
8. CRM — new system, being built concurrently with LOS
9. Prebuilt engine — manages pre-approved offer inventory (batch daily + intraday triggers)
10. Credit score module
11. Core banking — existing system, retained
12. KYC module
13. NCB (National Credit Bureau) integration
14. Ratebook — collateral pricing engine (centralized base + dynamic layer)
15. OCR — document reading pipeline, async, feeds smart form auto-fill

All underwriting steps are system-enforced. No manual workarounds in the production flow.

## Collateral Pricing

- **Vehicle titles:** Year/model-based pricing, sourced from Redbook, run through proprietary data cleaning
- **Land titles:** Land appraisal price based
- **Pricing logic:** Centralized base price → dynamic adjustment by application type and active campaign

## Pre-Approved Offer Engine

- Eligibility computed in daily batch
- Intraday triggers update offer details between batch runs
- Surfaced in-app for self-pickup (top-up, Nano Finance)

## Infrastructure

- AWS Bangkok region
- BFF (Backend for Frontend) is the standard architecture pattern for new builds

## Full Ecosystem

| System | Role |
|---|---|
| LOS | End-to-end loan origination |
| CRM | Customer profiles, interaction history, pre-approved offer surfacing |
| KYC | Identity verification |
| OCR/ML Pipeline | Document reading, async, auto-fill |
| Payment Module | QR-based payment collection |
| NCB | Credit bureau — pulled at branch when customer applies |
| AMLO | AML compliance screening |
| Core Banking | Account management, loan servicing, daily interest calculation |
