# UAT test cases

Use these checks after deploying the starter metadata to a Developer Edition org. Record Pass or Fail, the date, and a short note. All test data should stay fictional.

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

## Sign-off

| Role | Name | Date | Notes |
| --- | --- | --- | --- |
| Tester | | | |
| Reviewer | | | |
