# Vendors & External Dependencies

## Redbook

- Source data for vehicle collateral pricing
- Raw data is processed through a proprietary data cleaning pipeline to produce internal pricing tables
- Output: year/model-based valuations used in the Ratebook module

## DLT (Department of Land Transport)

- External government system
- Used to confirm validity of vehicle title (registration) before car loan disbursement
- Not an API integration that can be optimized internally — external dependency
- Adds ~1.5 hours to car loan cycle time

## NCB (National Credit Bureau)

- Credit bureau for Thailand
- Pulled at branch when customer applies — requires signed consent with loan application present

## NDID / KYC Providers

- KYC module handles identity verification
- Checks new identity documents against existing records

## AWS

- Cloud infrastructure — Bangkok region
