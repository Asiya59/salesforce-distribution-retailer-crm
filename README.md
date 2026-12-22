# FreshPath Foods Distribution & Retailer CRM

This repository is a Salesforce Administrator portfolio project for a fictional company, **FreshPath Foods**. FreshPath is a regional food distributor that sells to grocery and retail accounts. The org model tracks distributor accounts, sales opportunities, store visits, and product order requests.

All names, accounts, and sample records are fictional. This project does not contain real employer, customer, or confidential data.

## Live Salesforce Developer Edition Org

This project was deployed and verified in a Salesforce Developer Edition org:

`https://orgfarm-2a64b882bb-dev-ed.develop.my.salesforce.com`

Verified deployment summary:

- 34/34 metadata components deployed via Salesforce CLI (`@salesforce/cli`, API v61.0)
- `Distribution_CRM_Admin` permission set assigned
- 15/15 fictional `FreshPath Foods` retail Accounts upserted via Bulk API 2.0 (`External_Id__c`)
- 15/15 `Retail_Store_Visit__c` records upserted via Bulk API 2.0 (`External_Id__c`)
- 4 high-priority Follow-Up Tasks (`"Follow up on retail store visit"`) automatically created by the active Record-Triggered Flow `Retail_Store_Visit_Follow_Up_Task` for the 4 visits marked `Follow-Up Needed` (Pinecrest Family Foods, Copper Kettle Grocers, Cedar Hollow Market, Eastgate Corner Market)

Salesforce Developer Edition orgs require org login, so the live records are not publicly viewable. All metadata, data model docs, sample CSVs, and UAT test cases are directly browsable in this repository.

![All 15 loaded Retail Store Visits in Salesforce Lightning](docs/screenshots/01-retail-store-visits-list.png)

*All 15 loaded Retail Store Visits in Salesforce Lightning*

![Retail Store Visit RSV-00013 for Eastgate Corner Market marked Follow-Up Needed](docs/screenshots/02-store-visit-record.png)

*Retail Store Visit `RSV-00013` for Eastgate Corner Market marked `Follow-Up Needed`*

![Active Record-Triggered Flow Retail Store Visit Follow Up Task in Flow Builder](docs/screenshots/03-flow-builder-followup-task.png)

*Active Record-Triggered Flow `Retail Store Visit Follow Up Task` in Flow Builder*

## Business scenario

FreshPath field sales reps visit retail stores, check display compliance, and follow up when a store needs attention. Sales managers need a clear view of account tier, region, credit limit, and open follow-up work. Salesforce Admins support that process with Sales Cloud configuration, validation, automation, security, and data loads.

## Salesforce Admin skills demonstrated

- Sales Cloud configuration on standard Account and Opportunity
- Custom objects and relationship modeling, including master-detail and lookup
- Validation rules for data quality
- Record-triggered Flow automation
- Screen Flow automation for logging retail store visits
- Custom Lightning app navigation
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
- Opportunity validation: Target Shelf Date is required at Proposal/Price Quote or later
- `Retail_Store_Visit__c` with a master-detail relationship to Account
- `Product_Order_Request__c` with a lookup to Account
- Product Order Request validation: Requested Delivery Date is required when status is Submitted or Approved
- Record-triggered flow `Retail_Store_Visit_Follow_Up_Task`
- Screen Flow `Log_Retail_Store_Visit`
- Lightning app `FreshPath Distribution CRM`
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

6. In Setup, open Flows and confirm **Retail Store Visit Follow Up Task** and **Log Retail Store Visit** are Active. If either is inactive after deploy, activate it.
7. Open the App Launcher and switch to **FreshPath Distribution CRM**.
8. Import sample data with Data Loader:
   - Insert `data/sample_retail_accounts.csv` into Account using `data/account_dataloader_mapping.sdl`
   - Insert `data/sample_store_visits.csv` into Retail Store Visit using `data/store_visit_dataloader_mapping.sdl`
   - Insert `data/sample_order_requests.csv` into Product Order Request using `data/order_request_dataloader_mapping.sdl`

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

Live org screenshots are in [`docs/screenshots/`](docs/screenshots/) and shown in the Live Salesforce Developer Edition Org section above. Additional captures can be added as the build progresses.

## License and data note

This is a personal learning and portfolio repository. Keep every record fictional when adding screenshots, CSV files, or org notes.
