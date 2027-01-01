# Architecture

FreshPath Foods is a fictional regional food distributor. This Salesforce org model supports the sales team that intakes new retailer Leads, manages retailer Contacts, manages grocery and retail accounts, logs store visits, tracks product order requests, and handles retailer support cases.

No real customer, employer, or confidential data is used in this project.

## Data model

Standard Sales Cloud objects hold the core commercial relationship. Custom objects hold field activity that does not belong on Account or Opportunity.

```mermaid
erDiagram
    LEAD ||--o{ TASK : "high-volume intake"
    LEAD }o--o| ACCOUNT : "converts to"
    ACCOUNT ||--o{ CONTACT : "has"
    CONTACT ||--o{ TASK : "cert renewal"
    ACCOUNT ||--o{ OPPORTUNITY : "has"
    ACCOUNT ||--o{ RETAIL_STORE_VISIT : "master-detail"
    ACCOUNT ||--o{ PRODUCT_ORDER_REQUEST : "lookup"
    ACCOUNT ||--o{ STORE_PRODUCT_ASSORTMENT : "master-detail"
    PRODUCT_LINE ||--o{ STORE_PRODUCT_ASSORTMENT : "master-detail"
    ACCOUNT ||--o{ TASK : "follow-up"
    ACCOUNT ||--o{ CASE : "support"
    PRODUCT_ORDER_REQUEST ||--o{ CASE : "Affected_Order_Request__c"
    CASE ||--o{ TASK : "cold-chain review"
    ACCOUNT }o--o| RETAILER_TIER_SLA : "Distributor_Tier__c"

    LEAD {
        string Company
        picklist Status
        picklist Retailer_Segment__c
        number Estimated_Weekly_Cases__c
        number Store_Count__c
        boolean Cold_Chain_Required__c
        picklist Preferred_Distributor_Tier__c
    }

    CONTACT {
        string LastName
        picklist Retailer_Contact_Role__c
        picklist Preferred_Contact_Method__c
        boolean Primary_Store_Contact__c
        boolean Cold_Chain_Receiving_Certified__c
        date Certification_Expiration_Date__c
    }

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
        boolean Active__c
        number Shelf_Facings__c
        currency Wholesale_Unit_Price__c
        currency Monthly_Est_Revenue__c
    }

    OPPORTUNITY {
        string Name
        picklist StageName
        picklist Program_Type__c
        number Estimated_Weekly_Volume__c
        date Target_Shelf_Date__c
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

    RETAILER_TIER_SLA {
        string Distributor_Tier__c
        number Max_Days_Between_Visits__c
        number Follow_Up_Task_Days__c
        number Large_Order_Threshold_Qty__c
        boolean Cold_Chain_Priority__c
        textarea SLA_Summary__c
    }

    CASE {
        string CaseNumber
        picklist Status
        picklist Issue_Category__c
        lookup Affected_Order_Request__c
        number Cold_Chain_Temp_F__c
        textarea Resolution_Summary__c
    }
```

### Lead

Lead captures fictional FreshPath Foods new-retailer intake. Custom fields store Retailer Segment, Estimated Weekly Cases, Store Count, Cold Chain Required, and Preferred Distributor Tier. Preferred Distributor Tier uses Gold, Silver, and Bronze to match `Account.Distributor_Tier__c`. Field history tracks Status, `Retailer_Segment__c`, and `Estimated_Weekly_Cases__c`.

Validation rule `Require_Weekly_Cases_When_Qualified` requires Estimated Weekly Cases when Status is Working - Contacted or Closed - Converted. Assignment rule `FreshPath Lead Routing` sends Leads with Estimated Weekly Cases 200 or more or Store Count 5 or more to `New_Retailer_Leads_Queue`, with a fallback entry to the same queue. Lightning record page `FreshPath_Lead_Record_Page` shows highlights, details, related lists, and the activity timeline.

Lead conversion field mapping is a manual Setup step. Restricted picklist `Account.Distributor_Tier__c` cannot receive `Preferred_Distributor_Tier__c` until that Account field is unrestricted. `Store_Count__c` can map to `Account.Active_Retail_Locations__c` after both Number fields share precision and scale.

### Contact

Contact stores fictional FreshPath Foods retailer people related to Account. Custom fields capture Retailer Contact Role, Preferred Contact Method, Primary Store Contact, Cold Chain Receiving Certified, and Certification Expiration Date. Field history tracks Role, Primary Store Contact, and the certification fields.

Validation rule `Require_Email_When_Preferred_Email` requires Email when Preferred Contact Method is Email. Validation rule `Require_Cert_Expiration_When_Certified` requires Certification Expiration Date when Cold Chain Receiving Certified is checked. Validation rule `Receiving_Lead_Requires_Phone` requires Phone or Mobile when Retailer Contact Role is Receiving Lead.

Page layout `FreshPath Retailer Contact Layout` includes a Retailer Contact Details section. Compact layout `FreshPath_Contact_Compact` is the Contact default. List views `FreshPath_Primary_Store_Contacts` and `FreshPath_Cold_Chain_Certified_Contacts` support store and cold-chain review. Contact page layout assignment is a manual Setup follow-up because profiles are excluded from this repository.

### Account

Account is the distributor or retail customer. Custom fields capture:

- `Distributor_Tier__c` — Gold, Silver, or Bronze
- `Distribution_Region__c` — Southeast, Northeast, Midwest, or West
- `Active_Retail_Locations__c` — number of stores currently served
- `Credit_Limit__c` — approved credit amount
- `External_Id__c` — stable key for Data Loader upserts

Validation rule `Require_Region_For_Active_Distributor` requires a region when a distributor tier is selected.

Lightning record page `FreshPath_Retailer_Account_Page` uses Dynamic Forms on the Details tab. Field sections are Retailer Account Profile, Distribution & Tier Details, and Store Visit & Assortment Engagement. The highlights panel uses Dynamic Actions: Log Store Visit, New Order Request, Edit, Change Owner, and Delete. Two rich-text banners sit above the tabset. The Gold Tier Priority Banner appears only when `Distributor_Tier__c` equals Gold and states the 14-day visit cadence, 2-day follow-up SLA, and 250-unit large-order escalation threshold. The Visit Follow-Up Alert Banner appears only when `Visit_Engagement_Status__c` is not Active (<30d) and directs the rep to Log Store Visit.

### Opportunity

Opportunity tracks a sales program with a retail account. Custom fields capture program type, estimated weekly volume, and target shelf date. Validation rule `Require_Target_Shelf_Date_At_Proposal` requires Target Shelf Date when Stage is Proposal/Price Quote, Negotiation/Review, or Closed Won.

Sales process `FreshPath_Distribution_Program` uses the standard stages Prospecting, Qualification, Needs Analysis, Value Proposition, Proposal/Price Quote, Negotiation/Review, Closed Won, and Closed Lost. Record type `Distribution_Program` binds that sales process and exposes Program Type values New Store Setup, Seasonal Program, and Restock Agreement. Path `FreshPath_Distribution_Program_Path` shows key fields and Guidance for Success on the open and Closed Won stages. Lightning record page `FreshPath_Opportunity_Record_Page` places the Path under the highlights panel.

### Retail Store Visit

`Retail_Store_Visit__c` is a child of Account through a master-detail relationship. Sharing is controlled by the parent Account. Each visit stores the visit date, status, display compliance score, and notes.

Validation rule `Require_Notes_For_Follow_Up` requires notes when status is Follow-Up Needed.

### Product Order Request

`Product_Order_Request__c` uses a lookup to Account so a request can be tracked without being locked to the Account lifecycle in the same way as a master-detail child. This object is included so the data model shows both relationship types.

Validation rule `Require_Delivery_Date_When_Submitted` requires `Requested_Delivery_Date__c` when `Request_Status__c` is Submitted or Approved. Validation rule `Require_Positive_Quantity` requires Requested Quantity greater than 0. Formula field `Days_Until_Delivery__c` shows days from today until the requested delivery date. Lightning record page `FreshPath_Product_Order_Request_Record_Page` is the Large form-factor View override and shows highlights, details, related lists, Product Order Request History, and the activity timeline.

### Product Line

`Product_Line__c` stores FreshPath product categories such as Dairy & Cheese, Fresh Produce, Deli & Prepared, Beverages, Bakery, and Plant-Based. `External_Id__c` supports Data Loader upserts.

### Store Product Assortment

`Store_Product_Assortment__c` is the many-to-many junction between Account and Product Line. Both relationships are master-detail. Sharing is Controlled by Parent. Formula field `Monthly_Est_Revenue__c` equals Weekly Units Estimate × Wholesale Unit Price × 4. Validation rule `Active_Assortment_Price_Facings` requires a positive price and at least one facing when the row is active.

Account roll-up summaries count visits, store the latest `Visit_Date__c`, and count active assortment rows. Formula field `Visit_Engagement_Status__c` labels accounts as Needs First Visit, Active (<30d), or Follow-Up Due.

### Retailer Tier SLA

`Retailer_Tier_SLA__mdt` is a Public Custom Metadata Type. Each record is keyed by `Distributor_Tier__c` so it matches Account picklist values Gold, Silver, and Bronze. The records store max days between visits, follow-up Task days, large-order threshold quantity, cold-chain priority, and an SLA summary. Because the values are custom metadata, they deploy with the project and Flow can read them without hardcoded tier numbers.

Gold uses a 14-day visit cadence, 2-day follow-up, threshold 250, and cold-chain priority. Silver uses 30 days, 4-day follow-up, threshold 150, and cold-chain priority. Bronze uses 60 days, 7-day follow-up, threshold 100, and standard fulfillment.

### Case

Case tracks fictional FreshPath Foods retailer support work. Support process `FreshPath_Retailer_Support` uses New, Working, Escalated, and Closed. Record type `Retailer_Support_Case` binds that process and exposes Issue Category values Cold Chain Issue, Delivery Delay, Short Shipment, Damaged Goods, Billing Discrepancy, and Merchandising Request.

Custom fields capture Issue Category, Affected Order Request, Cold Chain Temp F, and Resolution Summary. Validation rule `Require_Temp_For_Cold_Chain_Case` requires Cold Chain Temp F when Issue Category is Cold Chain Issue. Validation rule `Require_Resolution_Summary_On_Close` requires Resolution Summary when Status is Closed. Field history tracking is enabled on Case Status, Priority, Issue Category, Cold Chain Temp F, Affected Order Request, and Resolution Summary.

Assignment rule `FreshPath Retailer Case Routing` sends Cold Chain Issue and Damaged Goods Cases to `Cold_Chain_Support_Queue`, and Delivery Delay, Short Shipment, and Billing Discrepancy Cases to `Retailer_Orders_Support_Queue`. Active escalation rule `FreshPath Retailer Case Escalation` reassigns open High Priority Cold Chain Issue Retailer Support Cases to `Cold_Chain_Support_Queue` after 2 Default business hours, and other open High Priority Retailer Support Cases to `Retailer_Orders_Support_Queue` after 8 Default business hours. Both timers start at Case creation. Classic text templates `FreshPath_Case_Escalation_Notice` and `FreshPath_Case_Received_Acknowledgment` live in Public Read Only folder `FreshPath_Support_Templates`. Case auto-response rule `FreshPath Retailer Case Acknowledgment` is a manual Setup follow-up after a verified Organization-Wide Email Address exists. Lightning record page `FreshPath_Case_Record_Page` shows highlights, Dynamic Forms details, related lists, and the activity timeline. Dynamic Forms sections are Case Information, Retailer Support Details, and Description and Resolution, including Resolution Summary. Dynamic Actions on the highlights panel include Resolve Retailer Case. List view `High_Priority_Open_Retailer_Cases` shows open Cases with Priority High.

## Security model

This project uses permission sets for access instead of cloning profiles.

| Permission set | Intended user | Access pattern |
| --- | --- | --- |
| Distribution CRM Admin | Salesforce Admin | Create, read, edit, delete, view all, and modify all on the CRM objects, including Lead, Contact, and Case. Can edit credit limit and distributor tier. |
| FreshPath Operations Admin | Operations admin | Same administration pattern, including Product Line, Store Product Assortment, Lead, Contact, and Case. |
| Field Sales Rep Access | Field sales | Create, read, and edit accounts, Contacts, Leads, opportunities, visits, order requests, and Cases. Cannot delete records. Can view credit limit and distributor tier, but cannot edit those fields. |
| FreshPath Field Rep | Field sales | Least-privilege field access, including product lines, assortments, Leads, Contacts, and Cases. Included in `FreshPath_Field_Operations_PSG`. |
| FreshPath Executive Read Only | Executives | Read-only access across FreshPath objects, fields, and tabs, including Lead, Contact, and Case. |

Role hierarchy, sharing rules, OWD, and FLS details are in [Security model](SECURITY_MODEL.md).

Profiles still control login, license, and baseline app access. Permission sets add the FreshPath-specific object, field, and tab access on top of that baseline. That split keeps least-privilege changes easier to review than editing a full profile.

Required fields and the master-detail Account field are omitted from permission set field permissions because Salesforce does not allow field-level security on those fields.

Each FreshPath permission set grants `customMetadataTypeAccesses` for `Retailer_Tier_SLA__mdt` so admins, field reps, operations, and executives can read the tier SLA records.

## Automation

`Retail_Store_Visit_Follow_Up_Task` is a record-triggered flow. It runs after a Retail Store Visit is created or updated, and only when Visit Status changes to Follow-Up Needed.

The flow creates a high-priority Task:

- Assigned to the Account owner
- Related to the Account
- Due two days after the visit is saved
- Description copied from the visit notes

The start condition uses "only when a record is updated to meet the condition requirements," so later edits to the same follow-up visit do not create duplicate tasks.

`Log_Retail_Store_Visit` is a Screen Flow. The first screen lets the user pick a FreshPath Account, then enter visit date, status, optional compliance score, and notes. The flow creates a `Retail_Store_Visit__c` record and shows a confirmation screen. If the new visit is marked Follow-Up Needed, the record-triggered follow-up flow still creates the Task. Account Quick Action `Log_Store_Visit` launches this Flow from the retailer Account page.

`Product_Order_Request_Status_Automation` creates a Fulfillment Review Task when an order request is Submitted or Approved. `Opportunity_Closed_Won_Onboarding_Task` creates a Retailer Onboarding Task due 7 days after Closed Won. `Weekly_Overdue_Store_Visit_Reminder` runs Mondays and creates a check-in Task for FreshPath Accounts with no visits. `Create_Product_Order_Request` is a Screen Flow for field reps. Account Quick Action `New_Product_Order_Request` launches this Flow from the retailer Account page.

`Order_Request_Tier_SLA_Escalation` is a record-triggered after-save Flow on `Product_Order_Request__c`. It runs when Request Status becomes Submitted. The Flow gets the related Account, reads `Distributor_Tier__c`, and loads the matching `Retailer_Tier_SLA__mdt` record. When Requested Quantity is greater than or equal to `Large_Order_Threshold_Qty__c`, it creates a high-priority Tier SLA Escalation Review Task for the Account owner. The Task due date is today plus the tier `Follow_Up_Task_Days__c` value. The start condition uses "only when a record is updated to meet the condition requirements," so later edits to the same Submitted request do not create duplicate escalation Tasks.

`Case_Cold_Chain_Urgent_Escalation` is a record-triggered after-save Flow on Case. It runs when Issue Category is Cold Chain Issue and Status is not Closed. The Flow updates the triggering Case to Priority High and creates a high-priority Task with subject `Urgent Cold-Chain Quality Review`, related to the Case, due one day after today. The Task description includes the Case Subject and Cold Chain Temp F. The start condition uses "only when a record is updated to meet the condition requirements," so later edits to the same open cold-chain Case do not create duplicate Tasks.

`Resolve_Retailer_Case` is a Screen Flow launched from Case Quick Action `Resolve_Retailer_Case` with input `recordId`. The Flow loads the Case, collects a required Closing Outcome and Resolution Summary, then updates Status to Closed and writes `Resolution_Summary__c`. Get Case and Update Case fault connectors, plus a Case Not Found path, show a friendly Case Resolution Error screen.

Escalation rule `FreshPath Retailer Case Escalation` is the only Active Case escalation rule in this project. It reassigns matching open High Priority Cases to the Cold Chain or Retailer Orders queue and can send Classic template `FreshPath_Case_Escalation_Notice` to the new queue owner. The rule does not store a notify-to username.

Case auto-response rule `FreshPath Retailer Case Acknowledgment` is a manual Setup follow-up. Create it after a verified Organization-Wide Email Address exists. The Retailer Support Case entry should use Classic template `FreshPath_Case_Received_Acknowledgment`. The rule is not stored in metadata because Metadata API requires a verified From address, and this repository does not store a personal email.

`Lead_High_Volume_Intake_Task` is a record-triggered after-save Flow on Lead. It runs on create when Estimated Weekly Cases is 200 or more. The Flow creates a high-priority Task with subject `High-Volume Retailer Lead — call within 1 business day`, related to the Lead through WhoId, due one day after today. The Task owner is left as the running user so queue-owned Leads do not fail Task create.

`Contact_Cold_Chain_Cert_Expiry_Task` is a record-triggered after-save Flow on Contact. It runs on create and update when Cold Chain Receiving Certified is true and Certification Expiration Date is within the next 30 days, and only when the Contact newly meets those conditions. The Flow creates a high-priority Task with subject `Renew cold-chain receiving certification` for the Contact owner, related to the Contact through WhoId and to the Account through WhatId. The due date is 7 days before expiration, or today if that date is sooner. The Task create fault path captures `$Flow.FaultMessage`.

Approval process `Large_Order_Request_Approval` routes Submitted requests with quantity 50 or more. The submitter picks the approver, so no username is stored in metadata.

The Lightning app `FreshPath Distribution CRM` groups Home, Accounts, Contacts, Leads, Opportunities, Cases, Retail Store Visits, Product Order Requests, Product Lines, Store Product Assortments, Tasks, Reports, and Dashboards. Permission sets grant visibility to that app.

## Reports and dashboards

Public folder `FreshPath_Field_Reports` holds the v0.3.0 field reports. Public folder `FreshPath_Service_Reports` holds four summary reports for retailer support and new-retailer intake:

- `Open_Retailer_Cases_by_Issue_Category` — open Cases grouped by Issue Category
- `Cold_Chain_Cases_by_Priority` — Cold Chain Issue Cases grouped by Priority, with Cold Chain Temp F
- `Leads_by_Retailer_Segment` — Leads grouped by Retailer Segment, summing Estimated Weekly Cases
- `High_Volume_Leads_by_Status` — Leads with Estimated Weekly Cases 200 or more, grouped by Status

Dashboard `FreshPath_Field_Snapshot` and dashboard `FreshPath_Service_Intake_Dashboard` both live in `FreshPath_Dashboards` and use `LoggedInUser`. The service and intake dashboard charts the four Day 16 reports with Donut, Column, Bar, and Metric components.

## Field history tracking

Account history tracking covers `Distributor_Tier__c`, `Distribution_Region__c`, `Credit_Limit__c`, and `Active_Retail_Locations__c`. Case history tracking covers Status, Priority, `Issue_Category__c`, `Cold_Chain_Temp_F__c`, `Affected_Order_Request__c`, and `Resolution_Summary__c`. Product Order Request history tracking covers `Request_Status__c`, `Requested_Quantity__c`, `Product_Category__c`, and `Requested_Delivery_Date__c`. Lead history tracking from v0.8.0 remains on Status, `Retailer_Segment__c`, and `Estimated_Weekly_Cases__c`. Contact history tracking covers `Retailer_Contact_Role__c`, `Primary_Store_Contact__c`, `Cold_Chain_Receiving_Certified__c`, and `Certification_Expiration_Date__c`. History related lists sit on the FreshPath Account, Case, Contact, and Product Order Request layouts. `FreshPath_Product_Order_Request_Record_Page` includes the related lists component and a Product Order Request History related list. A Case History report on standard report type `CaseAuditHistory` is a manual Setup follow-up.

## Deployment notes

Metadata lives in `force-app/main/default` and deploys with Salesforce CLI. After deploy, assign the admin permission set, activate the flow if the org left it inactive, then import the sample CSV files with Data Loader.
