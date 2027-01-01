# Changelog

All notable changes to this Salesforce Admin portfolio are recorded here.

## [0.13.0] - 2027-01-01

### Added

- Contact custom fields `Retailer_Contact_Role__c` (restricted picklist: Store Manager, Category Buyer, Receiving Lead, Accounts Payable, Owner/Executive), `Preferred_Contact_Method__c` (restricted picklist: Email, Phone, Mobile), `Primary_Store_Contact__c` (checkbox, default false), `Cold_Chain_Receiving_Certified__c` (checkbox), and `Certification_Expiration_Date__c` (date)
- Field history tracking on Contact for `Retailer_Contact_Role__c`, `Primary_Store_Contact__c`, `Cold_Chain_Receiving_Certified__c`, and `Certification_Expiration_Date__c`
- Contact validation rules `Require_Email_When_Preferred_Email`, `Require_Cert_Expiration_When_Certified`, and `Receiving_Lead_Requires_Phone`
- Active record-triggered Flow `Contact_Cold_Chain_Cert_Expiry_Task` (API 61.0, after-save, create and update) that creates Task `Renew cold-chain receiving certification` for the Contact owner when Cold Chain Receiving Certified is true and Certification Expiration Date is within the next 30 days and the Contact newly meets those conditions. The Task uses WhoId for the Contact and WhatId for the Account, and is due 7 days before expiration or today if that date is sooner
- Fault path on the Flow Task create that captures `$Flow.FaultMessage`
- Contact page layout `FreshPath Retailer Contact Layout` with a Retailer Contact Details section and Contact History related lists
- Compact layout `FreshPath_Contact_Compact` (Name, Account, Role, Phone, Email, Primary Store Contact), assigned as the Contact default
- Contact list views `FreshPath_Primary_Store_Contacts` and `FreshPath_Cold_Chain_Certified_Contacts`
- Contacts tab on `FreshPath_Distribution_CRM`
- Fictional `data/sample_contacts.csv` with 12 FreshPath Foods retailer Contacts linked by `Account.External_Id__c` and `data/contact_dataloader_mapping.sdl`
- Day 20 UAT cases UAT-143 through UAT-155 for Contact validation, Flow Task creation, list views, compact layout, FLS, sample data load, and field history

### Changed

- Granted Contact object permissions and the five Contact custom field permissions on `Distribution_CRM_Admin`, `Field_Sales_Rep_Access`, `FreshPath_Field_Rep`, `FreshPath_Operations_Admin`, and `FreshPath_Executive_Read_Only` (read/edit for admin, operations, and field-rep sets; read-only for Executive)
- Documented Contact page layout assignment as a manual Setup follow-up because profiles are excluded from this repository. After deploy, assign `FreshPath Retailer Contact Layout` to the System Administrator profile in Setup. The live org had System Administrator on the standard Contact Layout until that assignment
- Changed Contact list view checkbox filters on `FreshPath_Primary_Store_Contacts` and `FreshPath_Cold_Chain_Certified_Contacts` from `True` to `1` after live deploy `0Afg800000Sbk3lCAB` failed with `Use "0" or "1"`
- Documented the verified v0.13.0 live deploy to `freshpath-dev` (**198/198 components**, 0 errors, Deploy ID `0Afg800000Sbk8bCAB`, Jan 1, 2027)
- Recorded Day 20 live UAT: 12/12 fictional Contacts loaded. All 3 Contact validation rules blocked bad saves and allowed good ones. Flow `Contact_Cold_Chain_Cert_Expiry_Task` created 4 High-priority `Renew cold-chain receiving certification` Tasks with the correct due dates. Lila Brennan’s Task is due Jan 11 for certification expiration `2027-01-18`
- Added live Developer Edition screenshots `30` and `31` for the FreshPath Cold Chain Certified Contacts list view and Lila Brennan’s Contact record with the renewal Task
- Updated README, skills matrix, architecture notes, security model, sample data notes, UAT plan, and the build plan for the v0.13.0 Retailer Contact Management release

## [0.12.0] - 2026-12-31

### Added

- Field history tracking on Account, Case, and `Product_Order_Request__c` (`enableHistory=true`)
- Account history on `Distributor_Tier__c`, `Distribution_Region__c`, `Credit_Limit__c`, and `Active_Retail_Locations__c`
- Case history on Status, Priority, `Issue_Category__c`, `Cold_Chain_Temp_F__c`, `Affected_Order_Request__c`, and `Resolution_Summary__c`
- Product Order Request history on `Request_Status__c` (already tracked), plus `Requested_Quantity__c`, `Product_Category__c`, and `Requested_Delivery_Date__c`
- Account page layout `FreshPath Retailer Account Layout` with Account History related lists
- Case History related lists already present on `FreshPath Retailer Support Layout`; Product Order Request History related list already present on `Product Order Request Layout`
- Day 19 UAT cases UAT-136 through UAT-142 for Resolution Summary visibility, Case History, Product Order Request History, Account History, history related lists, FLS, and the manual Case History report
- Lightning record page `FreshPath_Product_Order_Request_Record_Page` with highlights, details, related lists, Product Order Request History, and the activity timeline
- Product Order Request Large View override to `FreshPath_Product_Order_Request_Record_Page`

### Changed

- Moved `Resolution_Summary__c` into a Resolution Information section on `FreshPath Retailer Support Layout`. Closing Outcome remains a Screen Flow input and is not a Case field
- Upgraded `FreshPath_Case_Record_Page` to Dynamic Forms so Resolution Summary, Issue Category, Affected Order Request, and Cold Chain Temp F are visible even when the org still uses the standard Case page layout
- Confirmed `Case.Resolution_Summary__c` field-level security on the five FreshPath permission sets: read/edit for admin, operations, and field-rep sets; read-only for `FreshPath_Executive_Read_Only`
- Left Case History report metadata out of this release. Standard report type `CaseAuditHistory` is documented as a manual report in `FreshPath_Service_Reports` after history tracking is enabled
- Documented page layout assignment as a manual Setup follow-up because profiles are excluded from this repository
- Added required `ParentId` to `FreshPath Retailer Account Layout` after live deploy `0Afg800000SYkQ5CAL` failed with `Layout must contain an item for required layout field: ParentId`
- Documented the verified v0.12.0 live deploy to `freshpath-dev` (**184/184 components**, 0 errors, Deploy ID `0Afg800000SYprBCAT`, Dec 31, 2026)
- Recorded Day 19 live UAT: FieldDefinition shows the tracked fields. Case `00001027` Priority Medium to Low created a CaseHistory row. POR-00000 Requested Quantity 48 to 53 is visible in Product Order Request History. Screenshots `28` and `29` show Case History and Product Order Request History
- Added `FreshPath_Product_Order_Request_Record_Page` after the live Product Order Request Related tab showed no related lists
- Removed invalid `force:relatedListSingleContainer` from that page after deploy `0Afg800000SYnKjCAL` failed on `maxRecordsToDisplay`, and kept only `force:relatedListContainer`
- Added `RelatedEntityHistoryList` to `Product Order Request Layout`. Custom object field history uses that related list; `RelatedHistoryList` is Activity History
- Updated README, skills matrix, architecture notes, security model, UAT plan, and the build plan for the v0.12.0 Field History Tracking, Audit Trail, and Case Resolution Summary visibility release

## [0.11.0] - 2026-12-30

### Added

- Active Screen Flow `Resolve_Retailer_Case` (API 61.0) with input variable `recordId`. The Flow loads the Case, collects a required Closing Outcome and Resolution Summary, then updates Status to Closed and writes `Resolution_Summary__c` so `Require_Resolution_Summary_On_Close` is satisfied
- Fault path on Get Case and Update Case, plus a Case Not Found decision, that shows a friendly Case Resolution Error screen
- Case Flow Quick Action `Case.Resolve_Retailer_Case` labeled Resolve Retailer Case
- Dynamic Actions on `FreshPath_Case_Record_Page` highlights: Resolve Retailer Case, Edit, Change Owner, Delete, and Clone
- Resolve Retailer Case on `FreshPath Retailer Support Layout` Salesforce Mobile and Lightning Experience actions, with Edit, Change Owner, Delete, and Clone
- Flow access for `Resolve_Retailer_Case` on `Distribution_CRM_Admin`, `FreshPath_Operations_Admin`, `FreshPath_Field_Rep`, and `Field_Sales_Rep_Access`
- Day 18 UAT cases UAT-131 through UAT-135 for the quick-action happy path, Resolution Summary close validation, the manual auto-response Setup follow-up, Case page action visibility, and the fault path

### Changed

- Removed Case auto-response rule metadata from the deploy. Live deploy failed because `senderEmail` is required, a fictional From address is rejected, and this Developer Edition org has no verified Organization-Wide Email Address. No personal email is stored in the repository
- Documented Case auto-response rule `FreshPath Retailer Case Acknowledgment` as a manual Setup step after a verified Organization-Wide Email Address exists. The entry should match Retailer Support Case and use Classic template `FreshPath_Support_Templates/FreshPath_Case_Received_Acknowledgment`
- Left `FreshPath_Executive_Read_Only` without Flow access because that permission set cannot edit or close Cases
- Updated README, skills matrix, architecture notes, security model, UAT plan, and the build plan for the v0.11.0 Retailer Case Resolution Screen Flow and Quick Action release
- Documented the verified v0.11.0 live deploy to `freshpath-dev` (**180/180 components**, 0 errors, Deploy ID `0Afg800000SQakTCAT`, Dec 30, 2026)
- Recorded Day 18 live UAT: UAT-131, UAT-132, and UAT-134 PASS. Flow `Resolve_Retailer_Case` is Active (version 2). Quick Action `Resolve Retailer Case` is on FreshPath Case Record Page and FreshPath Retailer Support Layout. Closing a Case without Resolution Summary is blocked with `Resolution Summary is required when Case Status is Closed.` Case `00001031` Maple Row Market Damaged Yogurt Case Pack closed through the Flow with Closing Outcome `Resolved - Replacement Shipped`; SOQL confirmed Status Closed and `Resolution_Summary__c` saved. UAT-133 is Not run - requires verified Org-Wide Email Address. UAT-135 fault path was not part of this pass
- Added live Developer Edition screenshots `26` and `27` for the Resolve Retailer Case Flow modal and Case `00001031` after close
- Known follow-up: `Resolution_Summary__c` is not yet visible on the Case record page or FreshPath Retailer Support Layout. The Flow saves the value correctly

## [0.10.0] - 2026-12-29

### Added

- Classic email template folder `FreshPath_Support_Templates` (`FreshPath Support Templates`) with Public / ReadOnly access
- Text email template `FreshPath_Case_Escalation_Notice` with merge fields `Case.CaseNumber`, `Case.Subject`, `Case.Priority`, and `Case.Issue_Category__c`
- Text email template `FreshPath_Case_Received_Acknowledgment` for a new fictional FreshPath Foods retailer support Case
- Active Case escalation rule `FreshPath Retailer Case Escalation`. Entry 1 escalates open High Priority Cold Chain Issue Retailer Support Cases after 2 business hours on Default business hours, starting at Case creation, and reassigns them to `Cold_Chain_Support_Queue` with the escalation notice template. Entry 2 escalates other open High Priority Retailer Support Cases after 8 hours on Default business hours and reassigns them to `Retailer_Orders_Support_Queue`
- Case list view `High_Priority_Open_Retailer_Cases` filtered to Priority High and Closed equals 0, using the same `CASES.CLOSED` token as `Cold_Chain_Open_Cases`
- Read-only `IsEscalated` field on `FreshPath Retailer Support Layout`
- Day 17 UAT cases UAT-125 through UAT-130 for the active rule, both rule entries, template merge fields, the High Priority Open Retailer Cases list view, and Escalated field visibility

### Changed

- Confirmed the repository had no existing Case escalation rule before adding the single active rule `FreshPath Retailer Case Escalation`
- Left notify-to usernames, notify emails, and other user-specific escalation fields out of the rule metadata
- Updated README, skills matrix, architecture notes, security model, UAT plan, and the build plan for the v0.10.0 Case Escalation Rules and Support Email Templates release
- Documented the verified v0.10.0 live deploy (**178/178 components**, 0 errors, Deploy ID `0Afg800000SFcb8CAD`, Dec 29, 2026)
- Recorded Day 17 live UAT: UAT-125, UAT-126, UAT-127, UAT-128, and UAT-129 PASS. Escalation rule `FreshPath Retailer Case Escalation` is Active with both entries. Both Classic email templates are available. List view `High Priority Open Retailer Cases` (`00Bg800000cXuojEAC`) shows 1 Case (`00001026` Harbor & Vine Cold Chain Temp Excursion - Dairy Pallet, New, High, Cold Chain Issue). UAT-130 timer pass was not run
- Added live Developer Edition screenshots `24` and `25` for the FreshPath Retailer Case Escalation rule and the High Priority Open Retailer Cases list view
- Removed unresolved list view column `CASES.ESCALATED` from `Escalated_Retailer_Cases` after live deploy failed with `Could not resolve list view column: CASES.ESCALATED`. The Escalated filter stays on the view
- Replaced `Escalated_Retailer_Cases` with `High_Priority_Open_Retailer_Cases` after redeploy failed because filter field `CASES.ESCALATED` also could not be resolved. The new view filters `CASES.PRIORITY` equals High and `CASES.CLOSED` equals 0

## [0.9.0] - 2026-12-28

### Added

- Public report folder `FreshPath_Service_Reports` (`FreshPath Service Reports`) with Read/Write public folder access, matching `FreshPath_Field_Reports`
- Summary report `Open_Retailer_Cases_by_Issue_Category` on standard report type `CaseList`, filtered to open Cases (`CLOSED` equals False), grouped by `Case.Issue_Category__c`
- Summary report `Cold_Chain_Cases_by_Priority` on `CaseList`, filtered to Issue Category Cold Chain Issue, grouped by Priority, with `Case.Cold_Chain_Temp_F__c` and an Average aggregate
- Summary report `Leads_by_Retailer_Segment` on standard report type `LeadList`, grouped by `Lead.Retailer_Segment__c`, with Sum of `Lead.Estimated_Weekly_Cases__c`
- Summary report `High_Volume_Leads_by_Status` on `LeadList`, filtered to Estimated Weekly Cases 200 or more, grouped by Status, with Sum of Estimated Weekly Cases
- Dashboard `FreshPath_Dashboards/FreshPath_Service_Intake_Dashboard` titled FreshPath Service & Intake Dashboard, `dashboardType` `LoggedInUser`, with Donut, Column, Bar, and Metric components sourced from the four service and intake reports
- Day 16 UAT cases UAT-120 through UAT-124 for the four reports, the dashboard components, and public folder sharing visible to admin

### Changed

- Left existing permission sets unchanged because Reports and Dashboards access already comes from the assigned profile and the FreshPath Distribution CRM app tabs
- Updated README, skills matrix, architecture notes, security model, UAT plan, and the build plan for the v0.9.0 Service and Lead Intake Reporting release
- Set LeadList report scope to `org` because Metadata API rejects `organization` for Lead reports
- Added Metric indicator colors and breakpoints on `FreshPath_Service_Intake_Dashboard` so the High Volume Leads component deploys
- Documented the verified v0.9.0 live deploy (**172/172 components**, 0 errors, Deploy ID `0Afg800000S5u6JCAR`, Dec 28, 2026)
- Recorded Day 16 live report UAT: UAT-120, UAT-121, UAT-122, and UAT-123 PASS via Analytics API. Open Retailer Cases by Issue Category returned 2 open Cases (Cold Chain Issue 1, Short Shipment 1). Cold Chain Cases by Priority returned 1 Case (High, average temperature 46.5 F). Leads by Retailer Segment returned 10 Leads and 1,705 total weekly cases (Regional Chain 730, Foodservice 240, Independent Grocer 230, Specialty Market 105, Convenience 90, blank 310). High Volume Leads by Status returned 4 Leads and 1,230 weekly cases (Open - Not Contacted 990, Working - Contacted 240). UAT-124 PASS. Live dashboard `FreshPath_Service_Intake_Dashboard` (`01Zg8000005l7pZEAQ`) renders all 4 components, and Leads by Retailer Segment report `00Og800000CE0XXEA1` renders 10 Leads totaling 1,705 estimated weekly cases
- Added live Developer Edition screenshots `22` and `23` for the FreshPath Service & Intake Dashboard and the Leads by Retailer Segment report

## [0.8.0] - 2026-12-27

### Added

- Lead custom fields `Retailer_Segment__c`, `Estimated_Weekly_Cases__c`, `Store_Count__c`, `Cold_Chain_Required__c`, and `Preferred_Distributor_Tier__c` (Gold/Silver/Bronze, matching `Account.Distributor_Tier__c`)
- Lead field history tracking on Status, `Retailer_Segment__c`, and `Estimated_Weekly_Cases__c`
- Queue `New_Retailer_Leads_Queue` and active Lead assignment rule `FreshPath Lead Routing` for Estimated Weekly Cases 200 or more, Store Count 5 or more, with a fallback entry to the same queue
- Lead validation rule `Require_Weekly_Cases_When_Qualified` that requires Estimated Weekly Cases when Status is Working - Contacted or Closed - Converted
- Record-triggered Flow `Lead_High_Volume_Intake_Task` that creates a High-priority Task `High-Volume Retailer Lead — call within 1 business day` on Lead create when Estimated Weekly Cases is 200 or more
- Lead page layout `FreshPath Retailer Lead Layout`, compact layout `FreshPath_Lead_Compact_Layout`, list views `High_Volume_Retailer_Leads` and `FreshPath_New_Retailer_Leads`, and Lightning record page `FreshPath_Lead_Record_Page`
- Leads tab on `FreshPath_Distribution_CRM`
- Fictional `data/sample_leads.csv` with 8 FreshPath Foods retailer Leads and `data/lead_dataloader_mapping.sdl`
- Day 15 UAT cases UAT-112 through UAT-119 for assignment, weekly-cases validation, high-volume intake Task, list views, record page, and Lead FLS

### Changed

- Granted Lead object permissions and the five new Lead custom field permissions on `Distribution_CRM_Admin`, `Field_Sales_Rep_Access`, `FreshPath_Field_Rep`, `FreshPath_Operations_Admin`, and `FreshPath_Executive_Read_Only` (read-only for Executive, read/edit for the others)
- Set the Lead View override to `FreshPath_Lead_Record_Page` for Large form factor and assigned `FreshPath_Lead_Compact_Layout` as the Lead default
- Left Lead conversion field mapping as a manual Setup step because `Account.Distributor_Tier__c` is a restricted picklist and LeadConvertSettings can replace org-wide conversion options
- Updated README, skills matrix, architecture notes, security model, sample data notes, and the build plan for the v0.8.0 Lead Management and New Retailer Intake release
- Documented the verified v0.8.0 live deploy (**166/166 components**, 0 errors, Deploy ID `0Afg800000RxWFdCAN`, Dec 27, 2026)
- Recorded Day 15 live UAT: UAT-112, UAT-113, UAT-114, UAT-115, UAT-116, UAT-117, and UAT-119 PASS. `data/sample_leads.csv` loaded 8 Leads with 0 failed via `sf data import bulk`. Bulk load does not apply assignment rules, so those records stay with the loading user. A Lead inserted via Apex with the default assignment rule header, 260 weekly cases, and 3 stores was owned by New Retailer Leads Queue. `Require_Weekly_Cases_When_Qualified` blocked Working - Contacted with blank Estimated Weekly Cases and allowed the same status with 50 cases. Flow `Lead_High_Volume_Intake_Task` created 4 High-priority High-Volume Retailer Lead Tasks: 1 for the Apex 260-case Lead and 3 for sample Leads at or above 200 weekly cases. A 50-case Lead created 0 tasks. UAT-118 FLS review was not part of this pass
- Added live Developer Edition screenshots `20` and `21` for the Priya Shah / Redcedar Regional Grocers Lead record page and the `FreshPath New Retailer Leads` list view

## [0.7.0] - 2026-12-26

### Added

- Case support process `FreshPath_Retailer_Support` using New (default), Working, Escalated, and Closed
- Case record type `Retailer_Support_Case` bound to that support process, with Issue Category values Cold Chain Issue, Delivery Delay, Short Shipment, Damaged Goods, Billing Discrepancy, and Merchandising Request
- Case custom fields `Issue_Category__c`, `Affected_Order_Request__c` (lookup to Product Order Request), `Cold_Chain_Temp_F__c`, and `Resolution_Summary__c`
- Queues `Cold_Chain_Support_Queue` and `Retailer_Orders_Support_Queue`, plus active Case assignment rule `FreshPath Retailer Case Routing`
- Case validation rules `Require_Temp_For_Cold_Chain_Case` and `Require_Resolution_Summary_On_Close`
- Record-triggered Flow `Case_Cold_Chain_Urgent_Escalation` that sets Priority to High and creates an Urgent Cold-Chain Quality Review Task due the next day
- Case page layout `FreshPath Retailer Support Layout`, compact layout `FreshPath_Case_Compact_Layout`, list views `Cold_Chain_Open_Cases` and `FreshPath_Retailer_Support_Cases`, and Lightning record page `FreshPath_Case_Record_Page`
- Cases tab on `FreshPath_Distribution_CRM`
- Fictional `data/sample_cases.csv` with 6 FreshPath Foods retailer support Cases and `data/case_dataloader_mapping.sdl`
- Day 14 UAT cases UAT-106 through UAT-111 for the support process and record type, queues and assignment rule, Cold Chain Temp validation, Resolution Summary on Close validation, Cold-Chain Urgent Escalation Flow, and Case record page / list views

### Changed

- Granted Case object permissions, `Case.Retailer_Support_Case` record type visibility, and the four new Case custom field permissions on `Distribution_CRM_Admin`, `Field_Sales_Rep_Access`, `FreshPath_Field_Rep`, `FreshPath_Operations_Admin`, and `FreshPath_Executive_Read_Only` (read-only for Executive, read/edit for the others)
- Set the Case View override to `FreshPath_Case_Record_Page` for Large form factor
- Updated README, skills matrix, architecture notes, security model, sample data notes, and the build plan for the v0.7.0 Service Cloud retailer support Case release
- Documented the verified v0.7.0 live deploy (**149/149 components**, 0 errors, Deploy ID `0Afg800000RsF5lCAF`, Dec 26, 2026)
- Recorded Day 14 live UAT: UAT-106 through UAT-111 PASS. Queues `Cold_Chain_Support_Queue` (`00Gg800000Eabx3EAB`) and `Retailer_Orders_Support_Queue` (`00Gg800000Eabx4EAB`) are live. Record type `Retailer_Support_Case` (`012g8000006eUaDAAU`) is Active. Flow `Case_Cold_Chain_Urgent_Escalation` v1 is Active. Cold Chain Case `00001026` (`500g800002oRbs6AAC`) auto-upgraded from Priority Medium to High, routed to Cold Chain Support Queue, and created High-priority Task `00Tg8000009lTpNEAU` due `2026-12-27`. Both Case validation rules blocked invalid saves with `FIELD_CUSTOM_VALIDATION_EXCEPTION`
- Added live Developer Edition screenshots `18` and `19` for the Harbor & Vine cold-chain Case record page and the `FreshPath Retailer Support Cases` list view

## [0.6.0] - 2026-12-25

### Added

- Account Flow Quick Action `Account.Log_Store_Visit` that launches Screen Flow `Log_Retail_Store_Visit` with label Log Store Visit
- Account Flow Quick Action `Account.New_Product_Order_Request` that launches Screen Flow `Create_Product_Order_Request` with label New Order Request
- Conditional Gold Tier Priority Banner on `FreshPath_Retailer_Account_Page`, visible only when `Distributor_Tier__c` equals Gold, with FreshPath Foods 14-day visit cadence, 2-day follow-up SLA, and 250-unit large-order escalation guidance
- Conditional Visit Follow-Up Alert Banner, visible only when `Visit_Engagement_Status__c` is not Active (&lt;30d), directing the rep to Log Store Visit
- Day 13 UAT cases UAT-101 through UAT-105 for Dynamic Forms sections, Gold Tier banner positive and negative checks, Visit Follow-Up Alert visibility, and both Account Flow Quick Actions

### Changed

- Upgraded `FreshPath_Retailer_Account_Page` to Dynamic Forms, Conditional Component Visibility, and Dynamic Actions on API 61.0
- Replaced the legacy record detail panel with field sections Retailer Account Profile, Distribution & Tier Details, and Store Visit & Assortment Engagement
- Enabled Dynamic Actions on the highlights panel with Log Store Visit, New Order Request, Edit, Change Owner, and Delete
- Updated README, skills matrix, architecture notes, and the build plan for the v0.6.0 Account Dynamic Forms, Conditional Visibility, and Flow Quick Actions release
- Documented the verified v0.6.0 live deploy (**130/130 components**, 0 errors, Deploy ID `0Afg800000RnimjCAB`, Dec 25, 2026) on Harbor & Vine Markets (`001g800001SbiB8AAJ`, Gold) and Copper Kettle Grocers (`001g800001SbiBDAAZ`, Bronze)
- Recorded Day 13 read-only UAT: UAT-101 through UAT-103 PASS; UAT-104 PASS for Follow-Up Due banner visibility on both accounts, with the Active (&lt;30d) hidden-state check not run; UAT-105 PASS for Dynamic Actions and Flow Quick Action launch, with both modals closed without submit and Account starting at `--None--`. No test records were created, edited, or deleted
- Added live Developer Edition screenshots `15`, `15b`, `16`, and `17` for the Gold Account Dynamic Forms page, Gold field sections, Bronze conditional visibility, and the Log Store Visit Quick Action modal

## [0.5.0] - 2026-12-24

### Added

- Custom Metadata Type `Retailer_Tier_SLA__mdt` with Distributor Tier, Max Days Between Visits, Follow Up Task Days, Large Order Threshold Qty, Cold Chain Priority, and SLA Summary
- Custom Metadata records `Gold_Tier`, `Silver_Tier`, and `Bronze_Tier` with fictional FreshPath Foods visit cadence, follow-up SLA, large-order threshold, and cold-chain priority values
- Page layout `Retailer Tier SLA Layout` for the Custom Metadata Type
- Record-triggered Flow `Order_Request_Tier_SLA_Escalation` that reads the Account distributor tier, loads the matching Retailer Tier SLA record, and creates a high-priority Tier SLA Escalation Review Task when a Submitted Product Order Request meets or exceeds the tier threshold
- Day 12 UAT cases UAT-96 through UAT-100 for the Custom Metadata Type, tier records, permission set access, and positive and negative live escalation checks on Bronze and Gold accounts

### Changed

- Granted `customMetadataTypeAccesses` for `Retailer_Tier_SLA__mdt` on `Distribution_CRM_Admin`, `Field_Sales_Rep_Access`, `FreshPath_Field_Rep`, `FreshPath_Operations_Admin`, and `FreshPath_Executive_Read_Only`
- Updated README, skills matrix, architecture notes, security model, and the build plan for the v0.5.0 Custom Metadata Type and tier-driven SLA release
- Documented the verified v0.5.0 live deploy (**128/128 components**, Deploy ID `0Afg800000RiW6HCAV`), Active Flow `Order_Request_Tier_SLA_Escalation`, and Custom Metadata Type `Retailer_Tier_SLA__mdt` (`01Ig8000007G5nh`)
- Recorded live UAT: Bronze Submitted 120 units created a High Task due in 7 days; Gold Submitted 120 units created no escalation Task; Gold Submitted 300 units created a High Task due in 2 days
- Added live Developer Edition screenshots `13`, `13b`, and `14` for the Retailer Tier SLA records, Gold Tier detail, and `Order Request Tier SLA Escalation` Flow Builder canvas

## [0.4.0] - 2026-12-23

### Added

- Opportunity sales process `FreshPath_Distribution_Program` using standard stages Prospecting through Closed Lost
- Opportunity record type `Distribution_Program` bound to that sales process, with Program Type values New Store Setup, Seasonal Program, and Restock Agreement
- Path Assistant setting enabled, plus Path `FreshPath_Distribution_Program_Path` with key fields and Guidance for Success on the open and Closed Won stages
- Lightning record page `FreshPath_Opportunity_Record_Page` with highlights, Path, details, related lists, and activity timeline
- Opportunity compact layout `FreshPath_Opportunity_Compact_Layout` and list view `FreshPath_Distribution_Pipeline`
- Fictional `data/sample_opportunities.csv` with 8 FreshPath Foods distribution opportunities and `data/opportunity_dataloader_mapping.sdl`
- Day 11 UAT cases for the sales process, record type, Path, Opportunity record page, and Closed Won onboarding Task

### Changed

- Granted `Opportunity.Distribution_Program` record type visibility on `Distribution_CRM_Admin`, `Field_Sales_Rep_Access`, `FreshPath_Field_Rep`, `FreshPath_Operations_Admin`, and `FreshPath_Executive_Read_Only`
- Set the Opportunity View override to `FreshPath_Opportunity_Record_Page` for Large form factor
- Updated README, skills matrix, architecture notes, sample data notes, and the build plan for the v0.4.0 Path and sales process release
- Documented the verified v0.4.0 live deploy (**116/116 components**, Deploy ID `0Afg800000RW1xWCAT`) and 8/8 imported Opportunities (jobId `750g800000ZrU0dAAF`)
- Added live Developer Edition screenshots `11` and `12` for the Opportunity Path and `FreshPath Distribution Pipeline` list view

## [0.3.0] - 2026-12-23

### Added

- Custom object `Product_Line__c` with External Id, Category, Wholesale Base Price, Active, Cold Chain Required, tab, layout, compact layout, and list views
- Many-to-many junction `Store_Product_Assortment__c` between Account and Product Line, including Monthly Est Revenue formula, tab, layout, compact layout, and list views
- Account roll-up summaries `Total_Store_Visits__c`, `Last_Store_Visit_Date__c`, and `Active_Assorted_Products__c`, plus formula `Visit_Engagement_Status__c`
- Product Order Request formula `Days_Until_Delivery__c`
- Validation rules `Require_Notes_For_Shelf_Issue`, `Require_Positive_Quantity`, and `Active_Assortment_Price_Facings`
- Record-triggered Flows `Product_Order_Request_Status_Automation` and `Opportunity_Closed_Won_Onboarding_Task`
- Scheduled Flow `Weekly_Overdue_Store_Visit_Reminder` and Screen Flow `Create_Product_Order_Request`
- Role hierarchy, sharing rules, permission sets `FreshPath_Field_Rep`, `FreshPath_Operations_Admin`, and `FreshPath_Executive_Read_Only`, plus permission set group `FreshPath_Field_Operations_PSG`
- Approval process `Large_Order_Request_Approval` with field updates and an ad-hoc approver
- Account matching rule and duplicate rule for Name plus Billing City
- Public reports, `FreshPath_Field_Snapshot` dashboard, updated Lightning app tabs, and `FreshPath_Retailer_Account_Page`
- Fictional `data/product_lines.csv` and `data/store_product_assortments.csv` with Data Loader mappings
- `docs/SECURITY_MODEL.md`, `docs/UAT_TEST_PLAN.md`, and `docs/ADMIN_SKILLS_MATRIX.md`

### Changed

- Updated existing permission sets `Distribution_CRM_Admin` and `Field_Sales_Rep_Access` for the new objects, fields, and tabs
- Updated README, architecture notes, sample data notes, and the build plan for the v0.3.0 Admin release
- Fixed Metadata API v61.0 deploy errors for role description length, validation rule fullName length, duplicate rule securityOption placement, report column/date/filter values, assortment report type, and dashboard chartAxisRange
- Removed same-object duplicate rule field mapping, added dashboard chart summaries, and added custom report type `Retailer_Product_Assortments` for the junction object report
- Added dashboard `textColor` and pointed the assortment report at `Retailer_Product_Assortments__c`
- Updated `data/store_product_assortments.csv` headers to `Account__r.External_Id__c` and `Product_Line__r.External_Id__c` for Bulk API 2.0 upserts
- Added live Developer Edition screenshots `04` through `10` and embedded the full `01`–`10` gallery in the README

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
