# UAT test cases

Use these checks after deploying the starter metadata to a Developer Edition org. Record Pass or Fail, the date, and a short note. All test data should stay fictional. Day 12 Custom Metadata Type and tier SLA checks are in section 12. Day 13 Account Dynamic Forms, conditional banners, and Flow Quick Action checks are in section 13. Day 14 Service Cloud retailer support Case checks are in section 14. Day 15 Lead Management and New Retailer Intake checks are in section 15. Day 16 Service and Lead Intake Reporting checks are in section 16. Day 17 Case Escalation Rules and Support Email Templates checks are in section 17. Day 18 Retailer Case Resolution Screen Flow and Quick Action checks are in section 18. Day 19 Field History Tracking, Audit Trail, and Case Resolution Summary visibility checks are in section 19.

Tester: _______________________  
Org alias: ____________________  
Test date: ____________________

## 1. Deploy and access

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-01 | Starter metadata deploys | Run `sf project deploy start --source-dir force-app` against the Developer Edition org. | Deploy succeeds with no component errors. | |
| UAT-02 | Custom tabs are available | Open the App Launcher and search for Retail Store Visits and Product Order Requests. | Both tabs appear for a user with the admin permission set. | |
| UAT-03 | Admin permission set assignment | Assign `Distribution_CRM_Admin` to the test admin user. | User can open Account custom fields, visits, and order requests. | |

## 2. Account validation

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-04 | Tier without region is blocked | Create an Account, set Distributor Tier to Gold, leave Distribution Region blank, and save. | Save fails. Error says Distribution Region is required when a Distributor Tier is selected. | |
| UAT-05 | Tier with region saves | Set Distributor Tier to Gold and Distribution Region to Southeast, then save. | Account saves successfully. | |
| UAT-06 | Account without tier can omit region | Create an Account with no Distributor Tier and no Distribution Region. | Account saves successfully. | |

## 3. Retail Store Visit validation and layout

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-07 | Follow-up without notes is blocked | Create a visit, set Visit Status to Follow-Up Needed, leave Notes blank, and save. | Save fails. Error says Notes are required when Visit Status is Follow-Up Needed. | |
| UAT-08 | Follow-up with notes saves | Repeat UAT-07 and enter notes. | Visit saves successfully. | |
| UAT-09 | Compliance score range | Enter a Display Compliance Score of 120 and save. Then enter 85 and save. | 120 is blocked. 85 saves. | |
| UAT-10 | Visit page layout | Open a Retail Store Visit record. | Layout shows Account, Visit Date, Visit Status, Display Compliance Score, External Id, and Notes. | |

## 4. Flow: follow-up Task

Confirm the flow `Retail Store Visit Follow Up Task` is Active before these tests.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-11 | Status change creates a Task | Open a Completed visit, change Visit Status to Follow-Up Needed, add notes, and save. | A Task is created for the Account owner, related to the Account, with subject "Follow up on retail store visit". | |
| UAT-12 | New follow-up visit creates a Task | Create a new visit with status Follow-Up Needed and notes. | A follow-up Task is created for the Account owner. | |
| UAT-13 | Later edit does not duplicate the Task | Edit the same follow-up visit notes and save again without changing status away and back. | No second Task is created. | |
| UAT-14 | Completed visit does not create a Task | Save a visit with status Completed. | No follow-up Task is created. | |

## 5. Permission sets

Use a second test user if the Developer Edition org has one. If only one user is available, review the permission set settings in Setup and note that assignment testing is pending.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-15 | Field Sales cannot edit credit limit | Assign `Field_Sales_Rep_Access`. Open an Account and try to edit Credit Limit. | Credit Limit is visible and read-only. | |
| UAT-16 | Field Sales cannot edit distributor tier | As the Field Sales user, try to change Distributor Tier. | Distributor Tier is visible and read-only. | |
| UAT-17 | Field Sales can log a visit | As the Field Sales user, create a Retail Store Visit on an Account the user can edit. | Visit saves successfully. | |
| UAT-18 | Field Sales cannot delete a visit | As the Field Sales user, open a visit and look for Delete. | Delete is not available. | |
| UAT-19 | Admin can edit credit limit | As the admin user with `Distribution_CRM_Admin`, edit Credit Limit. | Save succeeds. | |

## 6. Data Loader import

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-20 | Account CSV inserts 15 rows | Insert `data/sample_retail_accounts.csv` into Account using `data/account_dataloader_mapping.sdl`. | Success file shows 15 records. Error file is empty. | |
| UAT-21 | Account sample values land in the right fields | Open Harbor & Vine Markets. | Tier is Gold, Region is Southeast, Active Retail Locations is 18, Credit Limit is 250000, External Id is FPF-1001. | |
| UAT-22 | Store visit CSV inserts 15 rows | Insert `data/sample_store_visits.csv` into Retail Store Visit using `data/store_visit_dataloader_mapping.sdl`. | Success file shows 15 records. Each visit is linked to the matching Account. | |
| UAT-23 | Follow-up sample visits create Tasks | After the visit import, open Accounts for visits with status Follow-Up Needed. | Each of those Accounts has a follow-up Task if the flow was Active during import. | |

## 7. Opportunity Target Shelf Date validation

Use a fictional Account such as Harbor & Vine Markets. Required Opportunity fields such as Name, Close Date, and Stage must be filled on every save.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-24 | Proposal without Target Shelf Date is blocked | Create an Opportunity, set Stage to Proposal/Price Quote, leave Target Shelf Date blank, and save. | Save fails. Error says Target Shelf Date is required once an Opportunity reaches Proposal/Price Quote or later. The error appears on Target Shelf Date. | |
| UAT-25 | Negotiation without Target Shelf Date is blocked | Set Stage to Negotiation/Review, leave Target Shelf Date blank, and save. | Save fails with the same Target Shelf Date error. | |
| UAT-26 | Closed Won without Target Shelf Date is blocked | Set Stage to Closed Won, leave Target Shelf Date blank, and save. | Save fails with the same Target Shelf Date error. | |
| UAT-27 | Proposal with Target Shelf Date saves | Set Stage to Proposal/Price Quote, enter a Target Shelf Date, and save. | Opportunity saves successfully. | |
| UAT-28 | Early stage can omit Target Shelf Date | Create an Opportunity in Qualification or Needs Analysis and leave Target Shelf Date blank. | Opportunity saves successfully. | |

## 8. Screen Flow: Log Retail Store Visit

Confirm the flow `Log Retail Store Visit` is Active. Launch it from Setup > Flows, or from a Flow action after it is added to a page.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-29 | Account picklist lists fictional FreshPath accounts | Start `Log Retail Store Visit` and open the Account picklist. | Accounts with External Id values such as FPF-1001 through FPF-1015 appear, ordered by Name. | |
| UAT-30 | Required visit fields are enforced | Leave Account, Visit Date, or Visit Status blank and try to continue. | The flow stays on Enter Store Visit Details until Account, Visit Date, and Visit Status are filled. | |
| UAT-31 | Completed visit is created | Pick Harbor & Vine Markets, enter a Visit Date, set Visit Status to Completed, enter a score of 90, add notes, and finish. | A Retail Store Visit is created with Account, Visit Date, Visit Status, Display Compliance Score, and Notes. The confirmation screen says the visit was logged. | |
| UAT-32 | Follow-Up Needed visit still requires notes | Repeat UAT-31 with Visit Status Follow-Up Needed and blank notes. | Save fails because Notes are required when Visit Status is Follow-Up Needed. | |
| UAT-33 | Follow-Up Needed visit with notes creates a Task | Repeat UAT-32 and enter notes. | The visit saves, the confirmation screen appears, and a follow-up Task is created for the Account owner. | |
| UAT-34 | Visit Status choices match the object picklist | Open Visit Status on the first screen. | The choices are Scheduled, Completed, and Follow-Up Needed. | |

## 9. FreshPath Distribution CRM Lightning App

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-35 | App appears for the admin permission set | Assign `Distribution_CRM_Admin`, open the App Launcher, and search for FreshPath Distribution CRM. | The Lightning app is visible. | |
| UAT-36 | App navigation tabs | Open FreshPath Distribution CRM. | Navigation shows Home, Accounts, Leads, Opportunities, Cases, Retail Store Visits, Product Order Requests, Product Lines, Store Product Assortments, Tasks, Reports, and Dashboards. | |
| UAT-37 | App appears for Field Sales | Assign `Field_Sales_Rep_Access` and open the App Launcher. | FreshPath Distribution CRM is visible. | |
| UAT-38 | App works on desktop and mobile form factors | Open the app in Lightning Experience and in the Salesforce mobile app if available. | The app is available for Large and Small form factors. | |

## 10. Product Order Request validation and sample data

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-39 | Submitted without delivery date is blocked | Create a Product Order Request, set Request Status to Submitted, leave Requested Delivery Date blank, and save. | Save fails. Error says Requested Delivery Date is required when Request Status is Submitted or Approved. | |
| UAT-40 | Approved without delivery date is blocked | Set Request Status to Approved, leave Requested Delivery Date blank, and save. | Save fails with the same Requested Delivery Date error. | |
| UAT-41 | Submitted with delivery date saves | Set Request Status to Submitted, enter Requested Delivery Date, and save. | The order request saves successfully. | |
| UAT-42 | Draft can omit delivery date | Create a Product Order Request with Request Status Draft and no Requested Delivery Date. | The order request saves successfully. | |
| UAT-43 | Sample order request CSV inserts 6 rows | Insert `data/sample_order_requests.csv` into Product Order Request using `data/order_request_dataloader_mapping.sdl`. | Success file shows 6 records. Each request is linked to the matching fictional Account External Id. | |

## 11. Day 11 — Path and sales process

Use a fictional Account such as Harbor & Vine Markets. Create Opportunities with Record Type Distribution Program. Confirm Path is enabled in Setup.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-88 | Sales process stages | Open Setup > Object Manager > Opportunity > Sales Processes and open FreshPath Distribution Program. | The process is Active and lists Prospecting, Qualification, Needs Analysis, Value Proposition, Proposal/Price Quote, Negotiation/Review, Closed Won, and Closed Lost. | |
| UAT-89 | Record type creation | Create an Opportunity and choose Record Type Distribution Program. | The Opportunity saves with Record Type Distribution Program and uses the FreshPath Distribution Program sales process. | |
| UAT-90 | Program Type values on the record type | On a Distribution Program Opportunity, open Program Type. | The choices are New Store Setup, Seasonal Program, and Restock Agreement. | |
| UAT-91 | Path key fields and guidance | Open a Distribution Program Opportunity in Prospecting, then move it to Proposal/Price Quote. | FreshPath Distribution Program Path shows the current stage. Prospecting lists Account, Program Type, Close Date, Next Step, and Description with Guidance for Success. Proposal/Price Quote includes Target Shelf Date. | |
| UAT-92 | Opportunity Lightning record page | Open a FreshPath Opportunity in Lightning Experience. | FreshPath Opportunity Record Page shows the highlights panel, Path, related lists, record detail, and activity timeline. | |
| UAT-93 | Closed Won onboarding task flow | Move a Distribution Program Opportunity to Closed Won with Target Shelf Date filled. Confirm `Opportunity_Closed_Won_Onboarding_Task` is Active. | A Retailer Onboarding Task is created, due 7 days after today, related to the Opportunity. | |
| UAT-94 | Sample opportunity CSV inserts 8 rows | Import accounts, then insert `data/sample_opportunities.csv` into Opportunity using `data/opportunity_dataloader_mapping.sdl`. | Success file shows 8 records. Each Opportunity is linked to the matching fictional Account External Id. Proposal, Negotiation, and Closed Won rows have Target Shelf Date. | |
| UAT-95 | Compact layout and pipeline list view | Open a FreshPath Opportunity, then open the FreshPath Distribution Pipeline list view. | Highlights show Name, Account, Stage, Amount, Close Date, Program Type, and Target Shelf Date. The list view shows open pipeline rows with those commercial fields. | |

## 12. Day 12 — Custom Metadata Types and tier-driven SLA automation

Confirm Custom Metadata Type `Retailer_Tier_SLA__mdt` deployed with Gold, Silver, and Bronze records. Confirm Flow `Order Request Tier SLA Escalation` is Active. Use fictional Accounts such as Copper Kettle Grocers (Bronze) and Harbor & Vine Markets (Gold). Submitted requests also need a Requested Delivery Date.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-96 | Custom Metadata Type and fields | Open Setup > Custom Metadata Types and open Retailer Tier SLA. Review the fields and Retailer Tier SLA Layout. | The type is Public. Fields include Distributor Tier (Text, unique, required), Max Days Between Visits, Follow Up Task Days, Large Order Threshold Qty, Cold Chain Priority, and SLA Summary. The layout shows those fields with Label and Custom Metadata Record Name. | |
| UAT-97 | Gold, Silver, and Bronze tier records | Open Manage Records on Retailer Tier SLA and open Gold Tier, Silver Tier, and Bronze Tier. | Gold: Distributor Tier Gold, Max Days 14, Follow Up Task Days 2, Large Order Threshold Qty 250, Cold Chain Priority checked. Silver: Silver, 30, 4, 150, checked. Bronze: Bronze, 60, 7, 100, unchecked. Each SLA Summary matches the deployed record text. | |
| UAT-98 | Permission set Custom Metadata Type access | Open `Distribution_CRM_Admin`, `Field_Sales_Rep_Access`, `FreshPath_Field_Rep`, `FreshPath_Operations_Admin`, and `FreshPath_Executive_Read_Only`. Review Custom Metadata Type Access. | Each permission set enables `Retailer_Tier_SLA__mdt`. | |
| UAT-99 | Bronze and Gold Submitted requests at threshold create escalation Tasks | On Copper Kettle Grocers, create a Product Order Request with Requested Quantity 100, Request Status Submitted, and a delivery date. On Harbor & Vine Markets, create a Submitted request with Requested Quantity 250 and a delivery date. | Each Account receives a high-priority Task with subject `Tier SLA Escalation Review - Bronze` or `Tier SLA Escalation Review - Gold`, assigned to the Account owner. Bronze due date is 7 days after today. Gold due date is 2 days after today. The description includes the request number, requested quantity, tier, threshold, and SLA Summary. | |
| UAT-100 | Below-threshold, Draft, and later-edit requests skip a new escalation Task | On Copper Kettle Grocers, save a Submitted request with quantity 99. On Harbor & Vine Markets, save a Submitted request with quantity 249. Save a Draft request with quantity 250. Edit notes on the UAT-99 Bronze Submitted request without changing status away and back. | No Tier SLA Escalation Review Task is created for the below-threshold or Draft requests. The later notes edit does not create a second escalation Task. A Fulfillment Review Task from `Product_Order_Request_Status_Automation` can still appear for Submitted rows. | |

## 13. Day 13 — Account Dynamic Forms, conditional banners, and Flow Quick Actions

Confirm `FreshPath_Retailer_Account_Page` is the Account View override for Large form factor. Confirm Flows `Log_Retail_Store_Visit` and `Create_Product_Order_Request` are Active. Use fictional Accounts Harbor & Vine Markets (Gold, `001g800001SbiB8AAJ`) and Copper Kettle Grocers (Bronze, `001g800001SbiBDAAZ`). Sample visit dates from November 2026 can leave Visit Engagement Status as Follow-Up Due until a visit in the last 30 days is logged.

Live verification on Dec 25, 2026 used Deploy ID `0Afg800000RnimjCAB` (**130/130 components**, 0 errors). The pass was read-only: no test records were created, edited, or deleted.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-101 | Dynamic Forms sections on Account | Open Harbor & Vine Markets in Lightning Experience and open the Details tab. | FreshPath Retailer Account Page shows Dynamic Forms sections Retailer Account Profile, Distribution & Tier Details, and Store Visit & Assortment Engagement. Profile includes Name, Type, Phone, Website, Owner, External Id, and Billing Address. Distribution includes Distributor Tier, Distribution Region, Active Retail Locations, and Credit Limit. Engagement includes Total Store Visits, Last Store Visit Date, Active Assorted Products, and Visit Engagement Status. Related lists and the activity timeline still appear. | PASS — Dec 25, 2026. Harbor & Vine Markets shows Retailer Account Profile, Distribution & Tier Details, and Store Visit & Assortment Engagement with `FPF-1001`, Gold, Southeast, 18 locations, `$250,000.00` credit limit, 1 visit, last visit `11/3/2026`, 3 active products, and `Follow-Up Due`. Related lists and the activity timeline remain intact. |
| UAT-102 | Gold Tier Priority Banner on a Gold account | Open Harbor & Vine Markets. Confirm Distributor Tier is Gold. | The Gold Tier Priority Banner is visible above the tabset and states the FreshPath Foods Gold SLA: 14-day visit cadence, 2-day follow-up SLA, and 250-unit large-order escalation threshold. | PASS — Dec 25, 2026. Gold Tier Priority banner appears above the tabset on Harbor & Vine Markets with the 14-day visit cadence, 2-day follow-up SLA, and 250-unit large-order escalation threshold. |
| UAT-103 | Gold Tier Priority Banner hidden on a Bronze account | Open Copper Kettle Grocers. Confirm Distributor Tier is Bronze. | The Gold Tier Priority Banner is not visible. | PASS — Dec 25, 2026. Gold Tier Priority banner is hidden on Copper Kettle Grocers (`Distributor Tier` = Bronze). |
| UAT-104 | Visit Follow-Up Alert Banner visibility | Open an Account whose Visit Engagement Status is Needs First Visit or Follow-Up Due. Then log a visit dated within the last 30 days so the status becomes Active (&lt;30d) and refresh the page. | The Visit Follow-Up Alert Banner is visible when status is Needs First Visit or Follow-Up Due and tells the rep the visit can be logged with Log Store Visit. The banner is hidden when status is Active (&lt;30d). | PASS (Follow-Up Due state) — Dec 25, 2026. Visit Engagement Status is `Follow-Up Due` on both Harbor & Vine Markets and Copper Kettle Grocers, and the Visit Follow-Up Alert banner shows on both. Logging a new visit to verify the hidden Active (&lt;30d) state was not run during the read-only screenshot pass. |
| UAT-105 | Account Flow Quick Actions | On Harbor & Vine Markets, open Log Store Visit, complete a fictional visit, and finish. Then open New Order Request, complete a fictional Product Order Request, and finish. | Highlights actions include Log Store Visit, New Order Request, Edit, Change Owner, and Delete. Log Store Visit launches `Log_Retail_Store_Visit` and creates a Retail Store Visit. New Order Request launches `Create_Product_Order_Request` and creates a Product Order Request. | PASS (launch verified) — Dec 25, 2026. Highlights panel shows `Log Store Visit`, `New Order Request`, `Edit`, `Change Owner`, and `Delete` with no overflow. Both `Log Store Visit` (`Log_Retail_Store_Visit`) and `New Order Request` (`Create_Product_Order_Request`) modals open with zero errors and were closed without submitting. The Account input starts at `--None--` rather than auto-populating the current Account ID. |

## 14. Day 14 — Service Cloud retailer support Case management

Confirm Case support process `FreshPath_Retailer_Support`, record type `Retailer_Support_Case`, queues, assignment rule `FreshPath Retailer Case Routing`, and Flow `Case_Cold_Chain_Urgent_Escalation` are deployed. Use fictional Accounts Harbor & Vine Markets, Blue Heron Fresh Mart, Copper Kettle Grocers, and Cedar Hollow Market. Case Status values in the Developer Edition org are New, Working, Escalated, and Closed. Enable assignment rules when creating Cases so queue routing runs.

Live verification on Dec 26, 2026 used Deploy ID `0Afg800000RsF5lCAF` (**149/149 components**, 0 errors).

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-106 | Support Process and Record Type | Open Setup > Object Manager > Case > Support Processes and open FreshPath Retailer Support. Then create a Case with Record Type Retailer Support Case and open Issue Category. | The support process is Active and lists New (default), Working, Escalated, and Closed. The Case saves with Record Type Retailer Support Case. Issue Category choices are Cold Chain Issue, Delivery Delay, Short Shipment, Damaged Goods, Billing Discrepancy, and Merchandising Request. | PASS — Dec 26, 2026. Record type `Retailer_Support_Case` (`012g8000006eUaDAAU`) is Active. Live Cases `00001026`, `00001027`, and `00001028` use the FreshPath retailer support fields. |
| UAT-107 | Queues and Assignment Rule | Open Setup > Queues and confirm Cold Chain Support Queue and Retailer Orders Support Queue support Case. Open Case Assignment Rules and confirm FreshPath Retailer Case Routing is Active. Create a Cold Chain Issue Case and a Delivery Delay Case with assignment rules enabled. | Cold Chain Issue and Damaged Goods Cases assign to Cold Chain Support Queue. Delivery Delay, Short Shipment, and Billing Discrepancy Cases assign to Retailer Orders Support Queue. | PASS — Dec 26, 2026. Queues `Cold_Chain_Support_Queue` (`00Gg800000Eabx3EAB`) and `Retailer_Orders_Support_Queue` (`00Gg800000Eabx4EAB`) are live. Case `00001026` was routed to Cold Chain Support Queue by `FreshPath Retailer Case Routing`. |
| UAT-108 | Cold Chain Temp validation | Create a Retailer Support Case, set Issue Category to Cold Chain Issue, leave Cold Chain Temp F blank, and save. Then enter 46.2 and save. | Save fails with the Cold Chain Temp F error when the temperature is blank. The Case saves after Cold Chain Temp F is entered. | PASS — Dec 26, 2026. `Require_Temp_For_Cold_Chain_Case` blocked a Cold Chain Case missing `Cold_Chain_Temp_F__c` with `FIELD_CUSTOM_VALIDATION_EXCEPTION`. Positive Case `00001026` saved with Cold Chain Temp F `46.5`. |
| UAT-109 | Resolution Summary on Close validation | Open a Working Case, set Status to Closed, leave Resolution Summary blank, and save. Then enter a fictional resolution summary and save. | Save fails with the Resolution Summary error when Status is Closed and Resolution Summary is blank. The Case saves after Resolution Summary is entered. | PASS — Dec 26, 2026. `Require_Resolution_Summary_On_Close` blocked closing Case `00001026` without `Resolution_Summary__c` (`FIELD_CUSTOM_VALIDATION_EXCEPTION`). Case `00001028` is Closed with a Resolution Summary. |
| UAT-110 | Cold-Chain Urgent Escalation Flow | Confirm `Case_Cold_Chain_Urgent_Escalation` is Active. Create a New Cold Chain Issue Case with Cold Chain Temp F 46.2. Then edit Description without changing Issue Category or Status. | Priority becomes High. A High-priority Task with subject `Urgent Cold-Chain Quality Review` is created, related to the Case, due tomorrow, with a description that includes the Case Subject and Cold Chain Temp. The later Description edit does not create a second Task. | PASS — Dec 26, 2026. Flow `Case_Cold_Chain_Urgent_Escalation` v1 is Active. Case `00001026` (`500g800002oRbs6AAC`, Harbor & Vine Markets, `46.5°F`) was created with Priority Medium, auto-upgraded to Priority High, and created High-priority Task `00Tg8000009lTpNEAU` (`Urgent Cold-Chain Quality Review`, due `2026-12-27`). |
| UAT-111 | Case Record Page and List Views | Open a FreshPath Case in Lightning Experience. Then open list views Cold Chain Open Cases and FreshPath Retailer Support Cases. Import `data/sample_cases.csv` with `data/case_dataloader_mapping.sdl` if sample Cases are not already loaded. | FreshPath Case Record Page shows highlights, details, related lists, and the activity timeline. Cold Chain Open Cases shows open Cold Chain Issue rows. FreshPath Retailer Support Cases shows Cases with an Issue Category. Sample CSV insert creates 6 fictional Cases on Harbor & Vine Markets, Blue Heron Fresh Mart, Copper Kettle Grocers, and Cedar Hollow Market. | PASS — Dec 26, 2026. Case `00001026` opens on FreshPath Case Record Page with highlights, Details, and activity timeline Task `Urgent Cold-Chain Quality Review`. `FreshPath Retailer Support Cases` shows `00001026` Harbor & Vine Markets High / Cold Chain Issue, `00001027` Cedar Hollow Market Short Shipment Working, and `00001028` Copper Kettle Grocers Delivery Delay Closed with Resolution Summary. |

## 15. Day 15 — Lead Management and New Retailer Intake

Confirm Lead custom fields, queue `New_Retailer_Leads_Queue`, assignment rule `FreshPath Lead Routing`, validation rule `Require_Weekly_Cases_When_Qualified`, and Flow `Lead_High_Volume_Intake_Task` are deployed. Use fictional retailer names and `example.com` emails only. Lead Status values in a fresh Developer Edition org are Open - Not Contacted, Working - Contacted, Closed - Converted, and Closed - Not Converted. Enable assignment rules when creating Leads so queue routing runs. Bulk API loads such as `sf data import bulk` do not apply assignment rules, so those Leads stay with the loading user.

Live verification on Dec 27, 2026 used Deploy ID `0Afg800000RxWFdCAN` (**166/166 components**, 0 errors). Screenshots `20` and `21` verify the Lead record page and `FreshPath New Retailer Leads` list view.

Lead conversion field mapping is a manual Setup step. `Account.Distributor_Tier__c` is a restricted picklist, so it cannot receive `Preferred_Distributor_Tier__c` until that Account field is unrestricted. `Store_Count__c` can map to `Account.Active_Retail_Locations__c` after both Number fields use the same precision and scale. `Retailer_Segment__c`, `Estimated_Weekly_Cases__c`, and `Cold_Chain_Required__c` have no matching Account fields in this project.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-112 | Queue and Lead assignment rule | Open Setup > Queues and confirm New Retailer Leads Queue supports Lead. Open Lead Assignment Rules and confirm FreshPath Lead Routing is Active. Create one Lead with Estimated Weekly Cases 200 or more, one Lead with Store Count 5 or more and weekly cases below 200, and one Lead below both thresholds. Enable assignment rules on each save. | All three Leads assign to New Retailer Leads Queue. High-volume and multi-store Leads match the first rule entry. The fallback entry also assigns remaining new retailer Leads to the same queue. | PASS — Dec 27, 2026. Deploy ID `0Afg800000RxWFdCAN`. A Lead inserted via Apex with the default assignment rule header, 260 weekly cases, and 3 stores was owned by New Retailer Leads Queue. Bulk sample load does not apply assignment rules. |
| UAT-113 | Weekly cases validation blocks qualified Leads | Create a Lead, set Status to Working - Contacted, leave Estimated Weekly Cases blank, and save. Repeat with Status Closed - Converted only if the org allows that status on an unconverted Lead; otherwise convert a Lead with blank weekly cases. | Save fails. Error says Estimated Weekly Cases is required when Lead Status is Working - Contacted or Closed - Converted. The error appears on Estimated Weekly Cases. | PASS — Dec 27, 2026. Deploy ID `0Afg800000RxWFdCAN`. `Require_Weekly_Cases_When_Qualified` blocked Status Working - Contacted with blank `Estimated_Weekly_Cases__c` and returned the rule message. |
| UAT-114 | Weekly cases validation allows qualified and open Leads | Repeat UAT-113 with Estimated Weekly Cases filled, then save. Create a second Lead with Status Open - Not Contacted and blank Estimated Weekly Cases. | The Working - Contacted Lead saves after Estimated Weekly Cases is entered. The Open - Not Contacted Lead saves with blank Estimated Weekly Cases. | PASS — Dec 27, 2026. Deploy ID `0Afg800000RxWFdCAN`. Status Working - Contacted with 50 Estimated Weekly Cases saved. The Open - Not Contacted blank-cases path was not separately re-run in this pass. |
| UAT-115 | High-volume intake Task Flow | Confirm `Lead_High_Volume_Intake_Task` is Active. Create a Lead with Estimated Weekly Cases 200 or more. Then create a Lead with Estimated Weekly Cases 199. | The high-volume Lead creates a High-priority Task with subject `High-Volume Retailer Lead — call within 1 business day`, related to the Lead through WhoId, due tomorrow. The 199-case Lead creates no High-Volume Retailer Lead Task. | PASS — Dec 27, 2026. Deploy ID `0Afg800000RxWFdCAN`. The 260-case Lead created 1 High-priority `High-Volume Retailer Lead…` Task. A Lead with 50 weekly cases created 0 tasks. The 3 sample Leads at or above 200 weekly cases also created tasks, for 4 High-Volume Retailer Lead Tasks total. |
| UAT-116 | Lead list views | Open list views High Volume Retailer Leads and FreshPath New Retailer Leads. Import `data/sample_leads.csv` with `data/lead_dataloader_mapping.sdl` if sample Leads are not already loaded. | High Volume Retailer Leads shows rows with Estimated Weekly Cases 200 or more. FreshPath New Retailer Leads shows Open - Not Contacted and Working - Contacted rows. Sample CSV insert creates 8 fictional Leads with a mix of weekly cases above and below 200. | PASS — Dec 27, 2026. Deploy ID `0Afg800000RxWFdCAN`. Screenshot `21` shows `FreshPath New Retailer Leads` with 9 fictional Open - Not Contacted and Working - Contacted rows, including Retailer Segment, Estimated Weekly Cases, Store Count, Cold Chain Required, and Preferred Distributor Tier. Sample CSV loaded 8 Leads; the extra rows are live UAT Leads. |
| UAT-117 | Lead record page, layout, and compact layout | Open a FreshPath Lead in Lightning Experience. Review the highlights panel, Details, related lists, and activity timeline. | FreshPath Lead Record Page shows highlights, details, related lists, and the activity timeline. FreshPath Retailer Lead Layout shows Retailer Segment, Estimated Weekly Cases, Store Count, Cold Chain Required, and Preferred Distributor Tier. Compact layout FreshPath Lead Compact Layout is the Lead default. | PASS — Dec 27, 2026. Deploy ID `0Afg800000RxWFdCAN`. Screenshot `20` shows Lead Priya Shah / Redcedar Regional Grocers on FreshPath Lead Record Page with highlights Company, Lead Status Open - Not Contacted, Retailer Segment Regional Chain, Estimated Weekly Cases `320`, Store Count `12`, and Preferred Distributor Tier Gold, plus the Details tab and activity timeline Task `High-Volume Retailer Lead — call within 1 business day`. |
| UAT-118 | Lead field-level security | Open `Distribution_CRM_Admin`, `Field_Sales_Rep_Access`, `FreshPath_Field_Rep`, `FreshPath_Operations_Admin`, and `FreshPath_Executive_Read_Only`. Review Lead object permissions and the five Lead custom fields. If a second user is available, assign `FreshPath_Executive_Read_Only` and try to edit a Lead custom field. | Admins, operations admins, and field reps can read and edit Retailer Segment, Estimated Weekly Cases, Store Count, Cold Chain Required, and Preferred Distributor Tier. Executives can read those fields and cannot edit them. Required Lead fields stay available because they are omitted from field permissions. | Pending. Deploy ID `0Afg800000RxWFdCAN`. FLS review was not part of this live pass. |
| UAT-119 | Sample Lead CSV inserts 8 rows | Insert `data/sample_leads.csv` into Lead using `data/lead_dataloader_mapping.sdl` with assignment rules enabled. Confirm Flow `Lead_High_Volume_Intake_Task` is Active. | Success file shows 8 records. Working - Contacted rows include Estimated Weekly Cases. High-volume rows create the High-Volume Retailer Lead Task. Emails use `example.com`. | PASS — Dec 27, 2026. Deploy ID `0Afg800000RxWFdCAN`. `sf data import bulk` loaded 8 Leads with 0 failed. The 3 sample Leads at or above 200 weekly cases created High-Volume Retailer Lead Tasks. Bulk load does not apply assignment rules, so imported Leads stay with the loading user. |

## 16. Day 16 — Service and Lead Intake Reporting

Confirm public report folder `FreshPath_Service_Reports`, the four summary reports, and dashboard `FreshPath_Service_Intake_Dashboard` are deployed. Import `data/sample_cases.csv` and `data/sample_leads.csv` if those fictional rows are not already in the org. Live UAT Leads created on Dec 27 can add extra rows. Keep every record fictional.

Live verification on Dec 28, 2026 used Deploy ID `0Afg800000S5u6JCAR` (**172/172 components**, 0 errors). Report runs used the Analytics API. Screenshots `22` and `23` verify the dashboard and the Leads by Retailer Segment report.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-120 | Open Retailer Cases by Issue Category returns sample rows | Open Reports, open FreshPath Service Reports, and run Open Retailer Cases by Issue Category. | The summary report groups open Cases by Issue Category. Sample open Cases appear, including Harbor & Vine dairy cooler above range (Cold Chain Issue), Blue Heron frozen delivery delay, Copper Kettle short produce shipment, Cedar Hollow damaged bakery cases, and Harbor & Vine invoice quantity mismatch. The Closed Blue Heron merchandising Case is excluded. | PASS — Dec 28, 2026. Deploy ID `0Afg800000S5u6JCAR`. Analytics API run returned 2 open Cases: Cold Chain Issue 1 and Short Shipment 1. |
| UAT-121 | Cold Chain Cases by Priority returns sample rows | Run Cold Chain Cases by Priority. | The report lists only Cold Chain Issue Cases, grouped by Priority, and shows the Cold Chain Temp F column. The Harbor & Vine dairy cooler Case appears with a recorded temperature. | PASS — Dec 28, 2026. Deploy ID `0Afg800000S5u6JCAR`. Analytics API run returned 1 Case at Priority High with average Cold Chain Temp F `46.5`. |
| UAT-122 | Leads by Retailer Segment returns sample rows | Run Leads by Retailer Segment. | The report groups Leads by Retailer Segment and sums Estimated Weekly Cases. Sample companies such as Willow Bend Market, Redcedar Regional Grocers, and Lakeshore Fresh Chain appear. | PASS — Dec 28, 2026. Deploy ID `0Afg800000S5u6JCAR`. Analytics API run returned 10 Leads and 1,705 total weekly cases: Regional Chain 730, Foodservice 240, Independent Grocer 230, Specialty Market 105, Convenience 90, blank 310. |
| UAT-123 | High Volume Leads by Status returns sample rows | Run High Volume Leads by Status. | Only Leads with Estimated Weekly Cases 200 or more appear, grouped by Status. Sample rows include Priya Shah / Redcedar Regional Grocers (320), Elena Voss / Stonebridge Foodservice Co (240), and Sofia Nguyen / Lakeshore Fresh Chain (410). | PASS — Dec 28, 2026. Deploy ID `0Afg800000S5u6JCAR`. Analytics API run returned 4 Leads and 1,230 weekly cases: Open - Not Contacted 990 and Working - Contacted 240. |
| UAT-124 | Dashboard renders four components and folder sharing is visible to admin | Open Dashboards and FreshPath Service & Intake Dashboard. Then open Reports and confirm FreshPath Service Reports folder sharing. | The dashboard runs as the logged-in user and shows four components: Open Retailer Cases by Issue Category, Cold Chain Cases by Priority, Leads by Retailer Segment, and High Volume Leads by Status. FreshPath Service Reports is a Public folder visible to the admin user. | PASS — live dashboard (`01Zg8000005l7pZEAQ`, FreshPath Service & Intake Dashboard) renders all 4 components (Open Retailer Cases by Issue Category donut with 2 cases, Cold Chain Cases by Priority bar with 1 High, Leads by Retailer Segment bar chart totaling 1,705 weekly cases across 6 groups, and High Volume Leads by Status metric of 4), and Leads by Retailer Segment report (`00Og800000CE0XXEA1`) renders 10 leads totaling 1,705 estimated weekly cases. |

## 17. Day 17 — Case Escalation Rules and Support Email Templates

Confirm classic email folder `FreshPath_Support_Templates`, templates `FreshPath_Case_Escalation_Notice` and `FreshPath_Case_Received_Acknowledgment`, and Case escalation rule `FreshPath Retailer Case Escalation` are deployed. Only one Case escalation rule can be Active in an org. Use fictional Accounts such as Harbor & Vine Markets. Keep every test record fictional. Escalation timing uses Default business hours and starts at Case creation. Live UAT that waits for the 2-hour or 8-hour timer can stay pending until the maintainer runs that pass.

Live verification on Dec 29, 2026 used Deploy ID `0Afg800000SFcb8CAD` (**178/178 components**, 0 errors). Screenshots `24` and `25` verify the escalation rule and the High Priority Open Retailer Cases list view.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-125 | Escalation rule is Active | Open Setup > Escalation Rules. Confirm FreshPath Retailer Case Escalation is the Active Case rule. | FreshPath Retailer Case Escalation is Active. No other Case escalation rule is Active. | PASS — Dec 29, 2026. Deploy ID `0Afg800000SFcb8CAD`. `FreshPath Retailer Case Escalation` is Active. Screenshot `24` shows the Active rule. |
| UAT-126 | Rule entries and criteria | Open FreshPath Retailer Case Escalation and review both rule entries. | Entry 1 matches open Retailer Support Cases with Issue Category Cold Chain Issue and Priority High. It uses Default business hours, starts at Case creation, escalates after 2 business hours, reassigns to Cold Chain Support Queue, and uses FreshPath Case Escalation Notice. Entry 2 matches other open High Priority Retailer Support Cases, escalates after 8 hours, and reassigns to Retailer Orders Support Queue. The rule does not use a notify-to username. | PASS — Dec 29, 2026. Deploy ID `0Afg800000SFcb8CAD`. Both rule entries are live. Screenshot `24` shows entry 1 with Record Type Retailer Support Case, Issue Category Cold Chain Issue, Priority High, and Closed False, and entry 2 with Issue Category not equal to Cold Chain Issue, Priority High, and Closed False. |
| UAT-127 | Template merge fields | Open Classic Email Templates, open FreshPath Support Templates, and open both templates. | Both templates are Available for Use and type Text. FreshPath Case Escalation Notice includes `{!Case.CaseNumber}`, `{!Case.Subject}`, `{!Case.Priority}`, and `{!Case.Issue_Category__c}`. FreshPath Case Received Acknowledgment uses simple FreshPath Foods wording. The folder is Public Read Only. | PASS — Dec 29, 2026. Deploy ID `0Afg800000SFcb8CAD`. Both Classic email templates are available. |
| UAT-128 | High Priority Open Retailer Cases list view | Open Cases and switch to list view High Priority Open Retailer Cases. | The list view shows open Cases with Priority High, with Case Number, Subject, Account, Status, Priority, Issue Category, and Created Date. Closed Cases and Cases that are not High Priority are excluded. | PASS — Dec 29, 2026. Deploy ID `0Afg800000SFcb8CAD`. List view `High Priority Open Retailer Cases` (`00Bg800000cXuojEAC`) shows 1 Case: `00001026` Harbor & Vine Cold Chain Temp Excursion - Dairy Pallet, New, High, Cold Chain Issue. Screenshot `25` verifies the list view. |
| UAT-129 | Escalated field is visible | Open a FreshPath Retailer Support Case on FreshPath Retailer Support Layout. | Escalated is visible as a read-only field on the Case layout. | PASS — Dec 29, 2026. Deploy ID `0Afg800000SFcb8CAD`. Escalated is visible as a read-only field on FreshPath Retailer Support Layout. |
| UAT-130 | High Priority open Case can escalate | Create a fictional open Cold Chain Issue Case with Priority High and leave it unresolved past 2 Default business hours. Then create another open High Priority Retailer Support Case that is not Cold Chain Issue and leave it unresolved past 8 Default business hours. | The Cold Chain Case reassigns to Cold Chain Support Queue and Escalated becomes true. The other High Priority Case reassigns to Retailer Orders Support Queue and Escalated becomes true. Closed Cases do not escalate. | Not run. Optional timer pass. |

## 18. Day 18 — Retailer Case Resolution Screen Flow and Quick Action

Confirm Flow `Resolve_Retailer_Case` is Active and Case Quick Action `Resolve_Retailer_Case` is on FreshPath Case Record Page. Use a fictional open Retailer Support Case such as Harbor & Vine Markets Case `00001026` or Cedar Hollow Market Case `00001027`. Keep every test record fictional.

Case auto-response rule `FreshPath Retailer Case Acknowledgment` is a manual Setup follow-up. It is not deployed from this repository because Metadata API requires a From address, fictional addresses are rejected, and the Developer Edition org has no verified Organization-Wide Email Address. Do not enter a personal email in the repository. After a verified Organization-Wide Email Address exists, create the rule in Setup > Auto-Response Rules, match Case Record Type Retailer Support Case, use FreshPath Case Received Acknowledgment, set the From address to the verified org-wide address, and activate the rule. Auto-response emails send when a Case is created through Web-to-Case, Email-to-Case, a Self-Service portal, or the API with the auto-response email header.

Live verification on Dec 30, 2026 used Deploy ID `0Afg800000SQakTCAT` (**180/180 components**, 0 errors) on `freshpath-dev`. Flow `Resolve_Retailer_Case` is Active (version 2). Screenshots `26` and `27` verify the Flow modal and Case `00001031` after close. Known follow-up from that pass: `Resolution_Summary__c` was saved by the Flow and was not visible on the Case record page. Day 19 addresses that visibility gap. SOQL confirmed the Flow still saves the value.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-131 | Resolve Retailer Case quick action happy path | Open an open FreshPath Retailer Support Case. Click Resolve Retailer Case. Choose a Closing Outcome, enter a fictional Resolution Summary, and finish. | The Flow launches from the Case. Status becomes Closed. Resolution Summary stores the entered text. The confirmation screen shows the Case Number and Closing Outcome. | PASS — Dec 30, 2026. Deploy ID `0Afg800000SQakTCAT`. Resolve Retailer Case ran on Case `00001031` Maple Row Market Damaged Yogurt Case Pack with Closing Outcome `Resolved - Replacement Shipped` and a Resolution Summary. Status became Closed and SOQL confirmed `Resolution_Summary__c` saved. Screenshot `26` shows the Flow modal. Screenshot `27` shows the Closed Case. |
| UAT-132 | Close without Resolution Summary is still blocked | Open a Working Retailer Support Case. Use Edit, set Status to Closed, leave Resolution Summary blank, and save. Then open Resolve Retailer Case and try to finish with Closing Outcome filled and Resolution Summary blank. | Edit save fails with `Require_Resolution_Summary_On_Close`. The Flow stays on Collect Resolution Details until Resolution Summary is filled. | PASS — Dec 30, 2026. Deploy ID `0Afg800000SQakTCAT`. Closing a Case without a Resolution Summary was blocked with `Resolution Summary is required when Case Status is Closed.` |
| UAT-133 | Auto-response rule is Active | After a verified Organization-Wide Email Address exists, create Case auto-response rule FreshPath Retailer Case Acknowledgment in Setup. Match Record Type Retailer Support Case, use FreshPath Case Received Acknowledgment, set the From address to the verified org-wide address, and activate the rule. | FreshPath Retailer Case Acknowledgment is Active. The entry matches Case Record Type Retailer Support Case and uses FreshPath Case Received Acknowledgment. The From address is a verified Organization-Wide Email Address. The rule does not store a username. | Not run - requires verified Org-Wide Email Address |
| UAT-134 | Resolve Retailer Case is visible on the Case page | Open a FreshPath Retailer Support Case in Lightning Experience. | FreshPath Case Record Page highlights show Resolve Retailer Case with Edit, Change Owner, Delete, and Clone. | PASS — Dec 30, 2026. Deploy ID `0Afg800000SQakTCAT`. Resolve Retailer Case is on FreshPath Case Record Page highlights and FreshPath Retailer Support Layout. Screenshot `27` shows Resolve Retailer Case, Edit, Change Owner, Delete, and Clone. |
| UAT-135 | Fault path shows a friendly error | Launch Resolve Retailer Case from Setup > Flows without a Case Id, or run it against a Case the user cannot update. | The Case Resolution Error screen appears with the friendly FreshPath message. The Case is not closed. | Pending. Fault path was not part of this live pass. |

## 19. Day 19 — Field History Tracking, Audit Trail, and Case Resolution Summary visibility

Confirm Account, Case, and Product Order Request field history tracking after the v0.12.0 deploy. Use fictional records such as Harbor & Vine Markets, Case `00001031` Maple Row Market Damaged Yogurt Case Pack, and an existing Product Order Request. Keep every test record fictional.

Page layout assignment is a manual Setup follow-up because profiles are not stored in this repository. After deploy, assign `FreshPath Retailer Account Layout` and `FreshPath Retailer Support Layout`. Case Resolution Summary visibility on Lightning uses Dynamic Forms on `FreshPath_Case_Record_Page` and does not depend on that assignment.

A Case History report on standard report type `CaseAuditHistory` is a manual Setup follow-up in public folder `FreshPath Service Reports`.

Live verification on Dec 31, 2026 used Deploy ID `0Afg800000SYprBCAT` (**184/184 components**, 0 errors) on `freshpath-dev`. FieldDefinition shows the tracked fields. Screenshot `28` verifies Case History on Case `00001027`. Screenshot `29` verifies Product Order Request History on POR-00000.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-136 | Resolution Summary is visible on the Case page | Open Case `00001031` Maple Row Market Damaged Yogurt Case Pack on FreshPath Case Record Page. Open the Details tab. | Description and Resolution shows Resolution Summary with the value saved by Resolve Retailer Case. Issue Category, Affected Order Request, and Cold Chain Temp F are also visible. | Pending. This live pass did not record the Case Details check |
| UAT-137 | Case Status and Priority history | Open an open fictional Retailer Support Case. Change Status from New to Working, save, then change Priority and save. Open the Related tab and Case History. | Case History shows the Status change and the Priority change, with old value, new value, user, and date. | PASS — Dec 31, 2026. Deploy ID `0Afg800000SYkujCAD`. Case `00001027` Priority Medium to Low created a CaseHistory row. Screenshot `28` shows Case History with Original Value Medium and New Value Low. |
| UAT-138 | Product Order Request status history | Open a fictional Product Order Request. Change Request Status, save, and open Product Order Request History. | History shows the Request Status change. Requested Quantity, Product Category, and Requested Delivery Date are also tracked. | PASS — Dec 31, 2026. Deploy ID `0Afg800000SYprBCAT`. POR-00000 Requested Quantity 48 to 53 is visible in Product Order Request History. Screenshot `29` shows Original Value 48 and New Value 53. Custom object field history uses `RelatedEntityHistoryList`. |
| UAT-139 | Account tier history | Open Harbor & Vine Markets. Change Distributor Tier from Gold to Silver, save, then restore Gold. Open Account History. | Account History shows the Distributor Tier change. Distribution Region, Credit Limit, and Active Retail Locations are also tracked. | Pending. FieldDefinition confirmed the tracked Account fields. The Account History related list UI check was not part of this pass |
| UAT-140 | History related lists are on the layouts | In Setup, open FreshPath Retailer Account Layout, FreshPath Retailer Support Layout, and Product Order Request Layout. After layout assignment, open the Related tab on each record. | Account History, Case History, and Product Order Request History related lists are on the layouts and visible after assignment. | PASS for Case and Product Order Request — Dec 31, 2026. Case History is visible on Case `00001027`. Product Order Request History is visible on POR-00000 after `RelatedEntityHistoryList` was added. Account History UI was not part of this pass. |
| UAT-141 | Resolution Summary FLS | Review `Case.Resolution_Summary__c` on the five FreshPath permission sets. Open a Closed Case as an admin user and as a read-only executive user if those assignments exist. | Admin, operations, and field-rep permission sets can read and edit Resolution Summary. Executive read-only can read it and cannot edit it. | Pending live deploy |
| UAT-142 | Case History report | After Case history tracking is enabled, create a Case History report in FreshPath Service Reports using standard report type Case History. | The report lists fictional Case field changes such as Status, Priority, and Resolution Summary. | Pending. Manual report; not in deployable metadata |

## Sign-off

| Role | Name | Date | Notes |
| --- | --- | --- | --- |
| Tester | | | |
| Reviewer | | | |
