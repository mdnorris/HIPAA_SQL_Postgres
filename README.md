# Healthcare Reporting Database in PostgreSQL

SQL that turns a healthcare provider network's operational data into tables for reporting. It follows clients from their first inquiry, through matching with a provider, to their visits and insurance claims.

The design is based on a real client need. This repository contains only SQL and no patient data.

Some column mappings are deliberately fabricated and do not reflect the original system.

## Tables

`create_tables.sql` defines the reporting tables. Each has a matching query that pulls its data from the source system.

| Table | Contents |
| --- | --- |
| `inquiries` | Who made each inquiry, how they found the service, and the provider response |
| `inquiry_events` | Dates for each step from inquiry to first visit |
| `form_data` | Intake form preferences, such as insurance, distance and reason for seeking care |
| `patients` | Age, ZIP code, gender and active status |
| `providers` | Provider details and whether they accept new clients |
| `payors` | Insurance companies and network details |
| `claims` | Visits, negotiated rates, payments and claim status |
| `claim_events` | Dates for claim creation and submission |
| `reference_data` | Lookup values |

`inquiry_referral.sql` is a separate query that combines referral sources from the intake form and the main record.

## SQL techniques

- Window functions (`ROW_NUMBER`) to number visits and find each patient's first one
- JSONB extraction to turn intake form answers into columns
- Multi-table joins that keep inquiries with no visit

## Privacy

Patient names and birth dates are left out of the `patients` table, and birth dates are converted to ages. The tables still hold ZIP codes, service dates and patient IDs, so real data would need full HIPAA safeguards. This code does not make a system HIPAA compliant by itself.

## Using it

The queries expect the original source tables, such as `super_bills` and `client_referrals`, which are not included. Treat this as a design reference.

`create_tables.sql` drops each table before creating it, so run it only in an empty or test database. On a new database, change `DROP TABLE` to `DROP TABLE IF EXISTS`.

**Stack:** PostgreSQL
