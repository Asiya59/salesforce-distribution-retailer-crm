# UAT test plan — v0.3.0

Use these end-to-end checks after deploying the v0.3.0 metadata to a Salesforce Developer Edition org. Record Pass or Fail, the date, and a short note. Keep every test record fictional.

Tester: _______________________  
Org alias: ____________________  
Test date: ____________________

Starter UAT cases from earlier releases remain in [`UAT_TEST_CASES.md`](UAT_TEST_CASES.md). Day 11 Path and sales process checks are UAT-88 through UAT-95 in that file. Day 12 Custom Metadata Type and tier SLA checks are UAT-96 through UAT-100. Day 13 Account Dynamic Forms, conditional banner, and Flow Quick Action checks are UAT-101 through UAT-105. Day 14 Service Cloud retailer support Case checks are UAT-106 through UAT-111. Day 15 Lead Management and New Retailer Intake checks are UAT-112 through UAT-119. Day 16 Service and Lead Intake Reporting checks are UAT-120 through UAT-124. Day 17 Case Escalation Rules and Support Email Templates checks are UAT-125 through UAT-130. Day 18 Retailer Case Resolution Screen Flow and Quick Action checks are UAT-131 through UAT-135. Day 19 Field History Tracking, Audit Trail, and Case Resolution Summary visibility checks are UAT-136 through UAT-142. Day 20 Retailer Contact Management checks are UAT-143 through UAT-155.

## 1. Deploy and data load

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-50 | v0.3.0 metadata deploys | Run `sf project deploy start --source-dir force-app`. | Deploy succeeds with no component errors and no username prompts. | |
| UAT-51 | Product Line CSV loads | Import `data/product_lines.csv` with `data/product_line_dataloader_mapping.sdl`. | 10 Product Line rows insert. Categories match Dairy & Cheese, Fresh Produce, Deli & Prepared, Beverages, Bakery, and Plant-Based. | |
| UAT-52 | Assortment CSV loads | Import accounts, then product lines, then `data/store_product_assortments.csv`. | 26 junction rows insert and link through `Account__r.External_Id__c` and `Product_Line__r.External_Id__c`. | |
| UAT-53 | Existing sample CSVs still pass | Re-save or re-import the 15 visits and 6 order requests. | Existing rows still pass validation, including Follow-Up Needed notes and Submitted delivery dates. | |

## 2. Validation rules

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-54 | Follow-up visit still requires notes | Set Visit Status to Follow-Up Needed and leave Notes blank. | Save fails because of `Require_Notes_For_Follow_Up`. | |
| UAT-55 | Low compliance score requires notes | Enter Display Compliance Score 60 and leave Notes blank. | Save fails because of `Require_Notes_For_Shelf_Issue`. | |
| UAT-56 | Score 85 without notes can save | Enter Display Compliance Score 85, Visit Status Completed, and blank Notes. | Visit saves. | |
| UAT-57 | Zero quantity is blocked | Create a Product Order Request with Requested Quantity 0. | Save fails because of `Require_Positive_Quantity`. | |
| UAT-58 | Submitted quantity must be positive | Set Request Status to Submitted, Requested Delivery Date filled, Requested Quantity 0. | Save fails. | |
| UAT-59 | Active assortment needs price and facings | Create an active Store Product Assortment with Wholesale Unit Price 0 or Shelf Facings 0. | Save fails because of `Active_Assortment_Price_Facings`. | |
| UAT-60 | Active assortment with price and facings saves | Enter Wholesale Unit Price 3.45 and Shelf Facings 2 on an active row. | Record saves. Monthly Est Revenue calculates as Weekly Units Estimate × Wholesale Unit Price × 4. | |

## 3. Roll-up summary and formula fields

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-61 | Total Store Visits counts children | Open Harbor & Vine Markets after the visit import. | `Total_Store_Visits__c` equals the number of related Retail Store Visits. | |
| UAT-62 | Last Store Visit Date is the latest visit | Compare Account Last Store Visit Date to the related visits. | The Account shows the MAX of `Visit_Date__c`. | |
| UAT-63 | Active Assorted Products counts active rows | Open an Account with assortment rows. | `Active_Assorted_Products__c` counts only rows where `Active__c` is true. | |
| UAT-64 | Visit Engagement Status formula | Open an Account with no visits, then an Account visited in the last 30 days, then an older visit. | Status shows Needs First Visit, Active (&lt;30d), or Follow-Up Due. | |
| UAT-65 | Days Until Delivery formula | Open a Submitted order request with a Requested Delivery Date. | `Days_Until_Delivery__c` equals Requested Delivery Date minus today. Draft rows with a blank date stay blank. | |

## 4. Flows

Confirm all six v0.3.0 flows are Active: `Retail_Store_Visit_Follow_Up_Task`, `Log_Retail_Store_Visit`, `Product_Order_Request_Status_Automation`, `Opportunity_Closed_Won_Onboarding_Task`, `Weekly_Overdue_Store_Visit_Reminder`, and `Create_Product_Order_Request`. v0.5.0 adds `Order_Request_Tier_SLA_Escalation`; Day 12 cases UAT-96 through UAT-100 cover that Flow.

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-66 | Submitted order creates Fulfillment Review Task | Create or update a Product Order Request to Submitted. | A Task with subject Fulfillment Review is created on the related Account. | |
| UAT-67 | Approved order creates Fulfillment Review Task | Change a Draft request to Approved with a delivery date. | A Fulfillment Review Task is created. | |
| UAT-68 | Later edit does not duplicate the Task | Edit notes on the same Submitted request without changing status away and back. | No second Fulfillment Review Task is created. | |
| UAT-69 | Closed Won creates onboarding Task | Move an Opportunity to Closed Won with Target Shelf Date filled. | A Retailer Onboarding Task is created, due 7 days after today, related to the Opportunity. | |
| UAT-70 | Screen Flow creates an order request | Run `Create_Product_Order_Request`, pick Harbor & Vine Markets, enter quantity, date, status, and notes. | A Product Order Request is created and the confirmation screen appears. | |
| UAT-71 | Scheduled visit reminder | Create a fictional Account with External Id and no visits. Run or wait for `Weekly_Overdue_Store_Visit_Reminder`. | A Weekly Store Visit Check-In Task is created for the Account owner. The flow schedule is weekly on Monday at 8:00. | |

## 5. Approval process

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-72 | Large Submitted order can be submitted for approval | Create a Submitted request with Requested Quantity 50 or more and a delivery date. Submit for approval and pick an approver. | The record enters `Large_Order_Request_Approval`. No username is stored in the approval metadata. | |
| UAT-73 | Approval sets status to Approved | Approve the request. | `Request_Status__c` becomes Approved through field update `Set_Order_Request_Approved`. | |
| UAT-74 | Rejection returns status to Draft | Submit another large request and reject it. | `Request_Status__c` becomes Draft through field update `Set_Order_Request_Draft`. | |
| UAT-75 | Small Submitted order skips the process | Submit a request with quantity 18. | The large-order approval process entry criteria are not met. | |

## 6. Duplicate rule

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-76 | Matching name and city alerts | Create an Account named Harbor & Vine Markets in Atlanta. | Duplicate rule allows save with an alert and writes a duplicate report entry. | |
| UAT-77 | Different city does not match | Create Harbor & Vine Markets in a different Billing City. | No duplicate alert from `FreshPath_Retailer_Matching_Rule`. | |

## 7. Security

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-78 | Field rep cannot edit credit limit | Assign `FreshPath_Field_Rep` or `Field_Sales_Rep_Access`. | Credit Limit is visible and read-only. | |
| UAT-79 | Executive permission set is read-only | Assign `FreshPath_Executive_Read_Only`. | User can open Product Lines, Assortments, visits, and order requests, and cannot edit them. | |
| UAT-80 | Permission set group assignment | Assign `FreshPath_Field_Operations_PSG`. | The group grants FreshPath Field Rep access, including Product Line and Store Product Assortment tabs. | |
| UAT-81 | Role hierarchy inheritance | Place a manager in `FreshPath_Regional_Sales_Manager` and a rep in `FreshPath_Field_Sales_Rep`. | The manager can see records owned by the rep through the role hierarchy. | |
| UAT-82 | Sharing rule for Southeast | Create a Southeast Account owned by a user outside the manager role. | Regional managers receive the access defined by `Share_Southeast_Accounts_With_Managers`. | |

## 8. Reports, dashboard, and Lightning UX

| ID | Test case | Steps | Expected result | Result |
| --- | --- | --- | --- | --- |
| UAT-83 | Report folder is public | Open Reports and find FreshPath Field Reports. | Folder access is Public. Reports include Store Visits by Account, Product Order Requests by Status, Open Opportunities by Stage, and Retailer Product Assortment. | |
| UAT-84 | Dashboard runs as logged-in user | Open FreshPath Field Snapshot. | Dashboard type is Logged In User. Components visualize the four reports. | |
| UAT-85 | Lightning app tabs | Open FreshPath Distribution CRM. | Navigation includes Product Lines, Store Product Assortments, Reports, and Dashboards. | |
| UAT-86 | Account Lightning record page | Open a FreshPath Account. | FreshPath Retailer Account Page shows highlights, Dynamic Forms details, related lists, and the activity timeline. Day 13 cases UAT-101 through UAT-105 cover the field sections, banners, and Flow Quick Actions. | |
| UAT-87 | Compact layouts | Open Product Line, Store Product Assortment, Retail Store Visit, and Product Order Request records. | Compact layouts show the configured highlight fields. | |

## Sign-off

| Role | Name | Date | Notes |
| --- | --- | --- | --- |
| Tester | | | |
| Reviewer | | | |
