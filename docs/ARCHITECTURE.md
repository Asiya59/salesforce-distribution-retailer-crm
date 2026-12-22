# Architecture

FreshPath Foods is a fictional regional food distributor. This Salesforce org model supports the sales team that manages grocery and retail accounts, logs store visits, and tracks product order requests.

No real customer, employer, or confidential data is used in this project.

## Data model

Standard Sales Cloud objects hold the core commercial relationship. Custom objects hold field activity that does not belong on Account or Opportunity.

```mermaid
erDiagram
    ACCOUNT ||--o{ OPPORTUNITY : "has"
    ACCOUNT ||--o{ RETAIL_STORE_VISIT : "master-detail"
    ACCOUNT ||--o{ PRODUCT_ORDER_REQUEST : "lookup"
    ACCOUNT ||--o{ TASK : "follow-up"

    ACCOUNT {
        string Name
        picklist Distributor_Tier__c
        picklist Distribution_Region__c
        number Active_Retail_Locations__c
        currency Credit_Limit__c
        string External_Id__c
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
    }
```

### Account

Account is the distributor or retail customer. Custom fields capture:

- `Distributor_Tier__c` — Gold, Silver, or Bronze
- `Distribution_Region__c` — Southeast, Northeast, Midwest, or West
- `Active_Retail_Locations__c` — number of stores currently served
- `Credit_Limit__c` — approved credit amount
- `External_Id__c` — stable key for Data Loader upserts

Validation rule `Require_Region_For_Active_Distributor` requires a region when a distributor tier is selected.

### Opportunity

Opportunity tracks a sales program with a retail account. Custom fields capture program type, estimated weekly volume, and target shelf date. Validation rule `Require_Target_Shelf_Date_At_Proposal` requires Target Shelf Date when Stage is Proposal/Price Quote, Negotiation/Review, or Closed Won.

### Retail Store Visit

`Retail_Store_Visit__c` is a child of Account through a master-detail relationship. Sharing is controlled by the parent Account. Each visit stores the visit date, status, display compliance score, and notes.

Validation rule `Require_Notes_For_Follow_Up` requires notes when status is Follow-Up Needed.

### Product Order Request

`Product_Order_Request__c` uses a lookup to Account so a request can be tracked without being locked to the Account lifecycle in the same way as a master-detail child. This object is included so the data model shows both relationship types.

Validation rule `Require_Delivery_Date_When_Submitted` requires `Requested_Delivery_Date__c` when `Request_Status__c` is Submitted or Approved.

## Security model

This project uses permission sets for access instead of cloning profiles.

| Permission set | Intended user | Access pattern |
| --- | --- | --- |
| Distribution CRM Admin | Salesforce Admin | Create, read, edit, delete, view all, and modify all on the CRM objects. Can edit credit limit and distributor tier. |
| Field Sales Rep Access | Field sales | Create, read, and edit accounts, opportunities, visits, and order requests. Cannot delete records. Can view credit limit and distributor tier, but cannot edit those fields. |

Profiles still control login, license, and baseline app access. Permission sets add the FreshPath-specific object, field, and tab access on top of that baseline. That split keeps least-privilege changes easier to review than editing a full profile.

Required fields and the master-detail Account field are omitted from permission set field permissions because Salesforce does not allow field-level security on those fields.

## Automation

`Retail_Store_Visit_Follow_Up_Task` is a record-triggered flow. It runs after a Retail Store Visit is created or updated, and only when Visit Status changes to Follow-Up Needed.

The flow creates a high-priority Task:

- Assigned to the Account owner
- Related to the Account
- Due two days after the visit is saved
- Description copied from the visit notes

The start condition uses "only when a record is updated to meet the condition requirements," so later edits to the same follow-up visit do not create duplicate tasks.

`Log_Retail_Store_Visit` is a Screen Flow. The first screen lets the user pick a FreshPath Account, then enter visit date, status, optional compliance score, and notes. The flow creates a `Retail_Store_Visit__c` record and shows a confirmation screen. If the new visit is marked Follow-Up Needed, the record-triggered follow-up flow still creates the Task.

The Lightning app `FreshPath Distribution CRM` groups Home, Accounts, Opportunities, Retail Store Visits, Product Order Requests, Tasks, Reports, and Dashboards. Both permission sets grant visibility to that app.

## Deployment notes

Metadata lives in `force-app/main/default` and deploys with Salesforce CLI. After deploy, assign the admin permission set, activate the flow if the org left it inactive, then import the sample CSV files with Data Loader.
