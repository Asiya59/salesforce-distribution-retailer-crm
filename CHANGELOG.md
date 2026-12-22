# Changelog

All notable changes to this Salesforce Admin portfolio are recorded here.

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
