# Operational Processes

## Branch Network

- 1,000 branches across 55 provinces — all full-service (all can originate loans)
- Standard branch: 2 staff — 1 in-branch, 1 field (collections + customer visits)
- Hierarchy: Region → Area (AM scope, ~10–16 branches) → Branch (BM + CO) → User

## Loan Origination Journey

### Customer Acquisition

**Channel 1 — Walk-in (primary):**
- Driven by word of mouth and local branch presence
- Customer typically arrives with urgent need
- Most customers visit once and take the loan as offered
- Profile: underbanked, community-based

**Channel 2 — Online Ads:**
- Younger, more digitally adopted customers
- Telesales team pre-screens and pre-sells before routing lead to branch
- Branch closes the deal

### Origination Flow (High Level)

1. Customer arrives at branch (or is routed from telesales)
2. CO initiates application in LOS — smart form, campaign selection
3. NCB consent captured + credit bureau pulled
4. Document collection (currently all at branch)
5. OCR processes documents, auto-fills application fields
6. Risk engine assigns risk level → routes to approver tier
7. Human approval decision
8. Disbursement
9. Physical signing at branch (still required for now)

### Approval Tiers

| Risk Level | Approver |
|---|---|
| Low | Branch (BM or CO) |
| Medium | Area Manager (AM) |
| High | Credit Analyst (HQ) |

Risk level and routing are fully system-driven by the risk engine.

### Cycle Times

| Product | Cycle Time | Bottleneck |
|---|---|---|
| Car title loan | ~4 hours | DLT title validity confirmation |
| Motorcycle, land, Nano, tractor | ~2.5 hours | Standard underwriting flow |

## Pre-Approved Offers

- Batch computed daily; intraday triggers update offers during the day
- Customers can self-pickup top-up and Nano Finance via in-app
- No branch visit required for pre-approved pickup

## Collections

- CO handles collections — field visits and calls
- CO does not handle cash — payment via QR code only
- Overdue accounts appear in branch work queue, auto-prioritized by days past due
- Outcome logging: payment QR generated, Promise-to-Pay recorded, or escalated

## Collateral Inspection

- Currently done at branch
- Expected to move partially off-site with mobile app (field inspection + application)
