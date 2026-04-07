# Technology Constraints

## Regulatory

| Regulator / Law | Scope |
|---|---|
| BOT | Primary lending regulator — governs loan products, rates, disclosures |
| AMLO | AML/CFT — screening, transaction monitoring |
| PDPA | Data privacy — consent required, system-enforced at underwriting phase |
| Debt Collection Act | Collections behavior, contact rules |
| SEC | Listed company obligations |
| Insurance regulations | Separate layer for insurance products bundled with loans |
| Nano Finance license | Existing — governs Nano product terms and caps |
| Pico Finance license | Application in progress — expands addressable customer base |

## NCB Constraints

- Credit bureau pull requires a loan application to be present
- Consent captured at branch at time of application — cannot be pre-collected

## DLT Validation (Car Loans)

- Vehicle title validity must be confirmed with the Department of Land Transport (DLT)
- Adds ~1.5 hours to car loan cycle time vs. other products (4 hrs car vs. 2.5 hrs others)
- This is an external dependency — not controllable internally

## Core Banking

- Existing system — retained as-is
- Daily interest calculation is the standard across all loan products
- Not being replaced in the current rebuild

## Capital

- Capital is the primary growth constraint once system rebuild is complete
- All origination growth decisions must be made with capital efficiency in mind
