# FreshPath Foods Distribution & Retailer CRM

This repository is a Salesforce Administrator portfolio project for a fictional company, **FreshPath Foods**. FreshPath is a regional food distributor that sells to grocery and retail accounts. The org model tracks distributor accounts, sales opportunities, store visits, product order requests, product lines, and store assortments.

All names, accounts, and sample records are fictional. This project does not contain real employer, customer, or confidential data.

## Executive summary

v0.3.0 is a comprehensive Salesforce Admin release. It adds many-to-many assortment modeling, roll-up summaries, expanded validation, four new Flows, role hierarchy, permission set groups, approval, duplicate management, reports, a logged-in user dashboard, and a custom Account Lightning record page.

A hiring manager can review the metadata, sample data, security model, UAT plan, and skills matrix in this repository without org access.

## Live Salesforce Developer Edition Org

This project was first deployed and verified in a Salesforce Developer Edition org:

`https://orgfarm-2a64b882bb-dev-ed.develop.my.salesforce.com`

Verified deployment summary from the earlier live load:

- 34/34 starter metadata components deployed via Salesforce CLI (`@salesforce/cli`, API v61.0)
- `Distribution_CRM_Admin` permission set assigned
- 15/15 fictional `FreshPath Foods` retail Accounts upserted via Bulk API 2.0 (`External_Id__c`)
- 15/15 `Retail_Store_Visit__c` records upserted via Bulk API 2.0 (`External_Id__c`)
- 4 high-priority Follow-Up Tasks (`"Follow up on retail store visit"`) automatically created by the active Record-Triggered Flow `Retail_Store_Visit_Follow_Up_Task` for the 4 visits marked `Follow-Up Needed` (Pinecrest Family Foods, Copper Kettle Grocers, Cedar Hollow Market, Eastgate Corner Market)

Salesforce Developer Edition orgs require org login, so the live records are not publicly viewable. v0.3.0 metadata is ready to deploy to that org or to a fresh Developer Edition org. This build environment did not have org credentials, so the new v0.3.0 components still need a live deploy and screenshot pass after merge.

![All 15 loaded Retail Store Visits in Salesforce Lightning](docs/screenshots/01-retail-store-visits-list.png)

*All 15 loaded Retail Store Visits in Salesforce Lightning*

![Retail Store Visit RSV-00013 for Eastgate Corner Market marked Follow-Up Needed](docs/screenshots/02-store-visit-record.png)

*Retail Store Visit `RSV-00013` for Eastgate Corner Market marked `Follow-Up Needed`*

![Active Record-Triggered Flow Retail Store Visit Follow Up Task in Flow Builder](docs/screenshots/03-flow-builder-followup-task.png)

*Active Record-Triggered Flow `Retail Store Visit Follow Up Task` in Flow Builder*

## Data model

```mermaid
erDiagram
    ACCOUNT ||--o{ OPPORTUNITY : "has"
    ACCOUNT ||--o{ RETAIL_STORE_VISIT : "master-detail"
    ACCOUNT ||--o{ PRODUCT_ORDER_REQUEST : "lookup"
    ACCOUNT ||--o{ STORE_PRODUCT_ASSORTMENT : "master-detail"
    PRODUCT_LINE ||--o{ STORE_PRODUCT_ASSORTMENT : "master-detail"
    ACCOUNT ||--o{ TASK : "follow-up"
    OPPORTUNITY ||--o{ TASK : "onboarding"

    ACCOUNT {
        string Name
        picklist Distributor_Tier__c
        picklist Distribution_Region__c
        number Active_Retail_Locations__c
        currency Credit_Limit__c
        string External_Id__c
        number Total_Store_Visits__c
        date Last_Store_Visit_Date__c
        number Active_Assorted_Products__c
        string Visit_Engagement_Status__c
    }

    PRODUCT_LINE {
        string Name
        string External_Id__c
        picklist Category__c
        currency Wholesale_Base_Price__c
        boolean Active__c
        boolean Cold_Chain_Required__c
    }

    STORE_PRODUCT_ASSORTMENT {
        autonumber Name
        string External_Id__c
        boolean Active__c
        number Shelf_Facings__c
        number Weekly_Units_Estimate__c
        currency Wholesale_Unit_Price__c
        picklist Shelf_Placement__c
        currency Monthly_Est_Revenue__c
    }

    RETAIL_STORE_VISIT {
        autonumber Name
        date Visit_Date__c
        picklist Visit_Status__c
        number Display_Compliance_Score__c
        textarea Notes__c
    }

    PRODUCT_ORDER_REQUEST {
        autonumber Name
        picklist Product_Category__c
        number Requested_Quantity__c
        date Requested_Delivery_Date__c
        picklist Request_Status__c
        number Days_Until_Delivery__c
    }
```

`Store_Product_Assortment__c` is the many-to-many junction between Account and Product Line.

## Salesforce Admin skills matrix

| Skill | Evidence in this repo |
| --- | --- |
| Custom objects and relationships | Lookup, master-detail, and many-to-many junction |
| Formula and roll-up summary fields | Account visit metrics, assortment revenue, days until delivery |
| Validation rules | Visit notes, order quantity, delivery date, active assortment price and facings |
| Flow automation | 6 active Flows: record-triggered, screen, and scheduled |
| Security and governance | Roles, permission sets, permission set group, sharing rules, FLS |
| Approval and duplicates | Large order approval and Account matching/duplicate rules |
| Reports and dashboards | Public report folder, 4 reports, logged-in user dashboard |
| Lightning UX | Custom app, tabs, layouts, compact layouts, list views, Account record page |
| Data management | Fictional CSVs with External Id upserts |
| UAT and documentation | Test plans, architecture, security model, changelog |

The full mapping from Admin job requirements to file paths is in [`docs/ADMIN_SKILLS_MATRIX.md`](docs/ADMIN_SKILLS_MATRIX.md).

## Flows and automation catalog

| Flow | Type | Purpose |
| --- | --- | --- |
| `Retail_Store_Visit_Follow_Up_Task` | Record-triggered after save | Creates a follow-up Task when Visit Status becomes Follow-Up Needed |
| `Log_Retail_Store_Visit` | Screen Flow | Lets a field rep log a store visit and shows a confirmation screen |
| `Product_Order_Request_Status_Automation` | Record-triggered after save | Creates a Fulfillment Review Task when an order request is Submitted or Approved |
| `Opportunity_Closed_Won_Onboarding_Task` | Record-triggered after save | Creates a Retailer Onboarding Task due 7 days after Closed Won |
| `Weekly_Overdue_Store_Visit_Reminder` | Scheduled, Mondays 8:00 | Creates a Weekly Store Visit Check-In Task for FreshPath Accounts with no visits |
| `Create_Product_Order_Request` | Screen Flow | Lets a field rep create a Product Order Request and shows a confirmation screen |

## Security and governance

- Role hierarchy: VP Field Sales → Regional Sales Manager → Field Sales Rep
- Permission sets: `Distribution_CRM_Admin`, `Field_Sales_Rep_Access`, `FreshPath_Operations_Admin`, `FreshPath_Field_Rep`, `FreshPath_Executive_Read_Only`
- Permission set group: `FreshPath_Field_Operations_PSG`
- Approval process: `Large_Order_Request_Approval` for Submitted requests with quantity 50 or more, using an ad-hoc approver
- Duplicate management: Account matching on Name + Billing City, Allow with Alert and Report
- Sharing: Controlled by Parent on visits and assortments, plus Account sharing rules

Details are in [`docs/SECURITY_MODEL.md`](docs/SECURITY_MODEL.md). No metadata file stores a username.

## Reports and dashboard

Public folder `FreshPath_Field_Reports`:

- `Store_Visits_by_Account` — `AccountCustomEntity$Retail_Store_Visit__c`
- `Product_Order_Requests_by_Status` — `CustomEntity$Product_Order_Request__c`
- `Open_Opportunities_by_Stage` — `Opportunity`
- `Retailer_Product_Assortment` — custom report type `Retailer_Product_Assortments__c`

Dashboard `FreshPath_Field_Snapshot` lives in `FreshPath_Dashboards` and uses `dashboardType` `LoggedInUser`.

## UAT verification summary

Run [`docs/UAT_TEST_CASES.md`](docs/UAT_TEST_CASES.md) for the starter release and [`docs/UAT_TEST_PLAN.md`](docs/UAT_TEST_PLAN.md) for v0.3.0. The v0.3.0 plan covers validation, Flows, approval, roll-ups, duplicate management, security, reports, and the Account record page.

Existing sample CSV rows still pass the expanded validation rules: follow-up and low-score visits already have notes, and every sample order request has a positive quantity.

## Project layout

```
force-app/main/default/   Salesforce metadata
data/                     Fictional CSV files and Data Loader mappings
docs/                     Architecture, security, UAT, skills matrix, screenshots
sfdx-project.json         Salesforce DX project file
```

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

5. Assign admin access:

```bash
sf org assign permset --name Distribution_CRM_Admin --target-org freshpath-dev
```

6. In Setup, confirm all six Flows are Active. If a Flow is inactive after deploy, activate it.
7. Open the App Launcher and switch to **FreshPath Distribution CRM**.
8. Import sample data with Data Loader in this order:
   - `data/sample_retail_accounts.csv` → Account
   - `data/sample_store_visits.csv` → Retail Store Visit
   - `data/sample_order_requests.csv` → Product Order Request
   - `data/product_lines.csv` → Product Line
   - `data/store_product_assortments.csv` → Store Product Assortment

After each later change in the org, retrieve the metadata and commit it:

```bash
sf project retrieve start --source-dir force-app --target-org freshpath-dev
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md) — data model, security, and automation
- [Security model](docs/SECURITY_MODEL.md) — profiles, permission sets, roles, OWD, and FLS
- [Admin skills matrix](docs/ADMIN_SKILLS_MATRIX.md) — job requirements mapped to metadata files
- [UAT test cases](docs/UAT_TEST_CASES.md) — starter validation, Flow, permission, and Data Loader checks
- [UAT test plan](docs/UAT_TEST_PLAN.md) — v0.3.0 end-to-end checks
- [Build plan](docs/DAILY_BUILD_PLAN.md) — completed milestones and remaining Path work
- [Changelog](CHANGELOG.md)

## Screenshots

Live org screenshots are in [`docs/screenshots/`](docs/screenshots/) and shown in the Live Salesforce Developer Edition Org section above. Existing captures `01`–`03` remain the verified live-org gallery. After the v0.3.0 deploy, add captures of Product Lines, Store Product Assortments, the Field Snapshot dashboard, the Account record page, and the new Flows.

## License and data note

This is a personal learning and portfolio repository. Keep every record fictional when adding screenshots, CSV files, or org notes.
