# FreshPath Foods Distribution & Retailer CRM

This repository is a Salesforce Administrator portfolio project for a fictional company, **FreshPath Foods**. FreshPath is a regional food distributor that sells to grocery and retail accounts. The org model tracks distributor accounts, sales opportunities, store visits, and product order requests.

All names, accounts, and sample records are fictional. This project does not contain real employer, customer, or confidential data.

## Business scenario

FreshPath field sales reps visit retail stores, check display compliance, and follow up when a store needs attention. Sales managers need a clear view of account tier, region, credit limit, and open follow-up work. Salesforce Admins support that process with Sales Cloud configuration, validation, automation, security, and data loads.

## Salesforce Admin skills demonstrated

- Sales Cloud configuration on standard Account and Opportunity
- Custom objects and relationship modeling, including master-detail and lookup
- Validation rules for data quality
- Record-triggered Flow automation
- Permission sets and least-privilege field access
- Page layouts, tabs, and list views
- Data Loader CSV import and field mapping
- UAT test cases and release-support documentation

## Project layout

```
force-app/main/default/   Salesforce metadata
data/                     Fictional CSV files and Data Loader mappings
docs/                     Architecture, UAT, daily build plan, screenshots
sfdx-project.json         Salesforce DX project file
```

## What is included in the starter deploy

- Account fields: Distributor Tier, Distribution Region, Active Retail Locations, Credit Limit, External Id
- Account validation: region is required when a distributor tier is selected
- Opportunity fields: Program Type, Estimated Weekly Volume, Target Shelf Date
- `Retail_Store_Visit__c` with a master-detail relationship to Account
- `Product_Order_Request__c` with a lookup to Account
- Record-triggered flow `Retail_Store_Visit_Follow_Up_Task`
- Permission sets `Distribution_CRM_Admin` and `Field_Sales_Rep_Access`
- Page layout for Retail Store Visit

## Deploy to a Developer Edition org

1. Sign up for a free Salesforce Developer Edition org if you do not already have one.
2. Install Salesforce CLI.
3. Authorize the org:

```bash
sf org login web --alias freshpath-dev --set-default
```

4. Deploy the metadata:

```bash
sf project deploy start --source-dir force-app --target-org freshpath-dev
```

5. Assign the admin permission set:

```bash
sf org assign permset --name Distribution_CRM_Admin --target-org freshpath-dev
```

6. In Setup, open Flows and confirm **Retail Store Visit Follow Up Task** is Active. If it is inactive after deploy, activate it.
7. Import sample data with Data Loader:
   - Insert `data/sample_retail_accounts.csv` into Account using `data/account_dataloader_mapping.sdl`
   - Insert `data/sample_store_visits.csv` into Retail Store Visit using `data/store_visit_dataloader_mapping.sdl`

After each later change in the org, retrieve the metadata and commit it:

```bash
sf project retrieve start --source-dir force-app --target-org freshpath-dev
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md) — data model, security, and automation
- [UAT test cases](docs/UAT_TEST_CASES.md) — validation, Flow, permission, and Data Loader checks
- [14-day build plan](docs/DAILY_BUILD_PLAN.md) — small daily Admin tasks for the Developer Edition org
- [Changelog](CHANGELOG.md)

## Screenshots

Add org screenshots to [`docs/screenshots/`](docs/screenshots/) as the build progresses. Suggested first captures are the Account distributor fields, the Retail Store Visit layout, the follow-up Task created by Flow, and the Data Loader success file.

## License and data note

This is a personal learning and portfolio repository. Keep every record fictional when adding screenshots, CSV files, or org notes.
