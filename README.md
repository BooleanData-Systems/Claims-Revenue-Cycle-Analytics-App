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

After installing the app, grant the Cortex user role to enable AI-powered insights:

```sql
GRANT DATABASE ROLE SNOWFLAKE.CORTEX_USER TO APPLICATION <app_name>;
``` 

### Binding References

After installation, bind your tables in Snowsight or via SQL:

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
