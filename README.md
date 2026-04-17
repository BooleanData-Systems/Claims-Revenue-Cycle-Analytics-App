# Claims & Revenue Cycle Analytics Accelerator

Enterprise-grade Revenue Cycle Management (RCM) analytics powered by Snowflake, Streamlit, and Cortex AI.

## Overview

This accelerator provides real-time visibility into claims performance, denial patterns, payer behavior, revenue leakage, and collection efficiency — all from your existing claims data.

### Key Features

- **Executive Summary** — Composite RCM health score, KPIs, and AI-generated briefings
- **Claims Analytics** — Volume trends, AR aging buckets, departmental breakdown
- **Denial Intelligence** — Root cause analysis, denial trends, AI-powered remediation recommendations
- **Payer Performance** — Payer scorecards, payment speed, denial rates by payer
- **Revenue Insights** — Collection trends, leakage detection, billed vs. collected analysis
- **Data Quality** — Schema validation and quality scoring
- **AI Agent Chat** — Ask natural language questions about your RCM data (powered by Snowflake Cortex)

### Industry Benchmarks

All metrics are compared against healthcare industry standards:

| Metric | Good | Moderate | Warning |
|--------|------|----------|---------|
| Denial Rate | < 10% | 10-15% | > 15% |
| Clean Claim Rate | > 90% | 83-90% | < 83% |
| First Pass Rate | > 88% | 80-88% | < 80% |
| Collection Rate | > 80% | 60-80% | < 60% |
| Days in AR | < 40 | 40-55 | > 55 |

## Setup

### Required Table References

After installing the app, you will be prompted to bind four tables from your account.

#### 1. Claims Table (Required)

| Column | Type | Description |
|--------|------|-------------|
| CLAIM_ID | VARCHAR | Unique claim identifier |
| PATIENT_ID | VARCHAR | Patient identifier |
| PAYER_ID | VARCHAR | Payer/insurance identifier |
| PROVIDER_ID | VARCHAR | Provider identifier |
| DEPARTMENT | VARCHAR | Department name |
| CLAIM_AMOUNT | NUMBER | Billed amount |
| CLAIM_STATUS | VARCHAR | Status: paid, denied, pending |
| SUBMISSION_DATE | DATE | Date claim was submitted |

#### 2. Payments Table (Required)

| Column | Type | Description |
|--------|------|-------------|
| CLAIM_ID | VARCHAR | Links to Claims table |
| PAYMENT_AMOUNT | NUMBER | Amount paid |
| PAYMENT_DATE | DATE | Date payment received |

#### 3. Denials Table (Required)

| Column | Type | Description |
|--------|------|-------------|
| DENIAL_ID | VARCHAR | Unique denial identifier |
| CLAIM_ID | VARCHAR | Links to Claims table |
| DENIAL_REASON | VARCHAR | Reason for denial |
| DENIAL_CATEGORY | VARCHAR | Category grouping |
| DENIAL_DATE | DATE | Date of denial |

#### 4. Payers Table (Optional)

| Column | Type | Description |
|--------|------|-------------|
| PAYER_ID | VARCHAR | Links to Claims table |
| PAYER_NAME | VARCHAR | Display name for payer |

### Enable Cortex AI (Required for AI Features)

After installing the app, grant the Cortex user role via the **Permissions** tab in Snowsight. The app declares the `SNOWFLAKE.CORTEX_USER` database role in its manifest, so no manual SQL is needed.

### Binding References

When you first open the app, you will be prompted to bind the required table references (Claims, Payments, Denials) and the optional Payers table directly in the Streamlit interface via the Permissions SDK.

Alternatively, you can bind them via SQL:

```sql
CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'CLAIMS_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.claims', 'PERSISTENT', 'SELECT'));

CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'PAYMENTS_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.payments', 'PERSISTENT', 'SELECT'));

CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'DENIALS_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.denials', 'PERSISTENT', 'SELECT'));

CALL <app_name>.CONFIG.REGISTER_SINGLE_REFERENCE(
  'PAYERS_TABLE', 'ADD',
  SYSTEM$REFERENCE('TABLE', 'your_db.your_schema.payers', 'PERSISTENT', 'SELECT'));
```

## Privileges

This application does not require any account-level privileges. All views are created within the app's own schemas.

| Privilege | Required | Purpose |
|-----------|----------|---------|
| Cortex User Role | Yes (for AI) | Granted via Permissions tab in Snowsight |

## AI Features

The AI Agent and executive briefings use **Snowflake Cortex** (`COMPLETE` function). Requirements:

- A Cortex-enabled Snowflake region
- Models used (in fallback order): `llama3.1-70b`, `mistral-large2`, `llama3.1-8b`

AI responses are grounded entirely in your data. No external data is accessed.

## Filters

Use sidebar filters to narrow analysis by:

- **Date Range** — All Time, Last 30/90 Days, Last 6/12 Months, YTD
- **Department** — Filter by department
- **Payer** — Filter by insurance payer
- **Claim Status** — Filter by claim status

All charts, KPIs, and AI insights update automatically when filters change.

## Data Privacy

- This app reads your data via Snowflake references — data never leaves your account
- No data is copied, stored, or transmitted externally
- AI processing occurs entirely within Snowflake Cortex
- The app requests only SELECT privileges on your tables

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.5.0 | 2026-04 | Initial Marketplace release |
