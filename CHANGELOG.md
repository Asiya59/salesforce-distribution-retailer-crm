# Changelog

All notable changes to this Salesforce Admin portfolio are recorded here.

## [0.2.0] - 2026-12-22

### Added

- Lightning app `FreshPath Distribution CRM` with Home, Accounts, Opportunities, Retail Store Visits, Product Order Requests, Tasks, Reports, and Dashboards
- Application visibility for `FreshPath Distribution CRM` on `Distribution_CRM_Admin` and `Field_Sales_Rep_Access`
- Opportunity validation rule `Require_Target_Shelf_Date_At_Proposal` that requires Target Shelf Date at Proposal/Price Quote, Negotiation/Review, and Closed Won
- Screen Flow `Log_Retail_Store_Visit` that lets a user pick a fictional FreshPath account, enter visit details, create a `Retail_Store_Visit__c` record, and show a confirmation screen
- Product Order Request validation rule `Require_Delivery_Date_When_Submitted` that requires Requested Delivery Date when Request Status is Submitted or Approved
- Fictional `data/sample_order_requests.csv` with 6 FreshPath Foods order requests and `data/order_request_dataloader_mapping.sdl`
- UAT cases for the Opportunity validation rule, Screen Flow, Lightning app, and Product Order Request validation rule

## [0.1.1] - 2026-12-22

### Added

- Live Salesforce Developer Edition deployment of 34/34 metadata components via Salesforce CLI (`@salesforce/cli`, API v61.0)
- Bulk API 2.0 upsert of 15 fictional FreshPath Foods retail Accounts and 15 `Retail_Store_Visit__c` records using `External_Id__c`
- Verified Flow execution: 4 high-priority Follow-Up Tasks (`"Follow up on retail store visit"`) created automatically by `Retail_Store_Visit_Follow_Up_Task` for visits marked Follow-Up Needed at Pinecrest Family Foods, Copper Kettle Grocers, Cedar Hollow Market, and Eastgate Corner Market
- Live org screenshots of the Retail Store Visit list, the Eastgate Corner Market follow-up visit, and the active Follow-Up Task flow in Flow Builder

### Fixed

- Set `<enableSharing>true</enableSharing>` on `Retail_Store_Visit__c` so Metadata API deploy succeeds when sharing is Controlled by Parent
- Updated `sample_retail_accounts.csv` to use full US state names and `BillingCountry=United States` for orgs with State and Country/Territory Picklists enabled, with LF line endings for `sf data upsert bulk`

## [0.1.0] - 2026-12-22

### Added

- Salesforce DX project structure with `sfdx-project.json`, `.forceignore`, and `.gitignore`
- Account custom fields for distributor tier, region, active retail locations, credit limit, and external Id
- Account validation rule that requires a region when a distributor tier is selected
- Opportunity custom fields for program type, estimated weekly volume, and target shelf date
- Custom objects `Retail_Store_Visit__c` and `Product_Order_Request__c`
- Retail Store Visit validation rules, page layout, list views, and tab
- Record-triggered flow that creates a follow-up Task when a visit is marked Follow-Up Needed
- Permission sets for Distribution CRM Admin and Field Sales Rep Access
- Fictional Data Loader CSV files and mapping files
- Architecture notes, UAT test cases, and a 14-day daily build plan
