# Security model

FreshPath Foods is a fictional regional food distributor. This document describes how the Salesforce Admin portfolio grants access without cloning profiles and without hardcoding usernames.

## Profiles vs permission sets vs permission set groups

| Layer | What it controls in this project | Files |
| --- | --- | --- |
| Profile | Login, license, and baseline app access. Profiles are org-specific and are excluded by `.forceignore`. | Not stored in this repo |
| Permission set | FreshPath object, field, tab, and app access added on top of the profile | `force-app/main/default/permissionsets/` |
| Permission set group | One assignment package for field operations | `permissionsetgroups/FreshPath_Field_Operations_PSG.permissionsetgroup-meta.xml` |

Least privilege stays easier to review when profile clones are avoided. A recruiter or hiring manager can read the permission set XML and see exactly which fields a field rep can edit.

### Permission sets

| Permission set | Intended user | Access pattern |
| --- | --- | --- |
| `Distribution_CRM_Admin` | Salesforce Admin | Create, read, edit, delete, view all, and modify all on CRM objects, including Lead and Contact. Can edit credit limit and distributor tier. |
| `FreshPath_Operations_Admin` | Operations admin | Same administration pattern as Distribution CRM Admin, including Product Line, Store Product Assortment, Lead, and Contact. |
| `Field_Sales_Rep_Access` | Field sales | Create, read, and edit. Cannot delete. Credit Limit, Distributor Tier, and External Id stay read-only. |
| `FreshPath_Field_Rep` | Field sales | Same least-privilege pattern as Field Sales Rep Access, including the v0.3.0 objects, Lead, and Contact. Included in the permission set group. |
| `FreshPath_Executive_Read_Only` | Executives and reviewers | Read-only across FreshPath objects, fields, and tabs, including Lead and Contact. View All on CRM objects so leadership can review pipeline, Leads, Contacts, and visits. |

Required fields and master-detail relationship fields are omitted from field permissions because Salesforce does not allow field-level security on those fields. Roll-up summary and formula fields are readable and not editable.

Each FreshPath permission set grants `recordTypeVisibilities` for `Opportunity.Distribution_Program` and `Case.Retailer_Support_Case`. Permission sets can make the record type visible. Default record type assignment remains a profile setting and is not stored in this repository.

Case object permissions follow the same pattern as the other CRM objects: admins and operations admins receive create, read, edit, delete, view all, and modify all; field reps receive create, read, and edit; executives receive read-only access with View All. The four Case custom fields, including `Resolution_Summary__c`, are editable for admins, operations, and field reps, and read-only for executives.

Lead object permissions follow that same pattern. The five Lead custom fields `Retailer_Segment__c`, `Estimated_Weekly_Cases__c`, `Store_Count__c`, `Cold_Chain_Required__c`, and `Preferred_Distributor_Tier__c` are editable for admins, operations, and field reps, and read-only for executives. Required Lead fields such as Last Name, Company, and Status are omitted from field permissions because Salesforce does not allow field-level security on those fields.

Contact object permissions follow that same pattern. The five Contact custom fields `Retailer_Contact_Role__c`, `Preferred_Contact_Method__c`, `Primary_Store_Contact__c`, `Cold_Chain_Receiving_Certified__c`, and `Certification_Expiration_Date__c` are editable for admins, operations, and field reps, and read-only for executives. Required Contact fields such as Last Name are omitted from field permissions because Salesforce does not allow field-level security on those fields.

Each FreshPath permission set also grants `customMetadataTypeAccesses` for `Retailer_Tier_SLA__mdt`. That access lets assigned users read the Gold, Silver, and Bronze SLA records used by `Order_Request_Tier_SLA_Escalation`.

`Distribution_CRM_Admin`, `FreshPath_Operations_Admin`, `FreshPath_Field_Rep`, and `Field_Sales_Rep_Access` grant `flowAccesses` for Screen Flow `Resolve_Retailer_Case`. `FreshPath_Executive_Read_Only` does not receive that Flow access because executives cannot edit or close Cases.

## Role hierarchy

```
VP of Field Sales
└── Regional Sales Manager
    └── Field Sales Rep
```

| Role API name | Parent role | File |
| --- | --- | --- |
| `FreshPath_VP_Field_Sales` | none | `roles/FreshPath_VP_Field_Sales.role-meta.xml` |
| `FreshPath_Regional_Sales_Manager` | `FreshPath_VP_Field_Sales` | `roles/FreshPath_Regional_Sales_Manager.role-meta.xml` |
| `FreshPath_Field_Sales_Rep` | `FreshPath_Regional_Sales_Manager` | `roles/FreshPath_Field_Sales_Rep.role-meta.xml` |

Users higher in the hierarchy inherit access to records owned by users below them when Grant Access Using Hierarchies is enabled.

## Organization-wide defaults and sharing

| Object | Internal OWD | External OWD | Why |
| --- | --- | --- | --- |
| Account | Org default (typically Public Read/Write in Developer Edition) | Org default | Standard Sales Cloud account |
| Opportunity | Controlled by parent Account or org default | Org default | Follows Account ownership |
| Lead | Org default | Org default | Standard Sales Cloud Lead; assignment rules route new retailer Leads to `New_Retailer_Leads_Queue` |
| Contact | Controlled by Parent or org default | Org default | Standard Sales Cloud Contact related to the retailer Account |
| Case | Org default | Org default | Standard Service Cloud Case; assignment rules route retailer Cases to queues, and the escalation rule reassigns overdue High Priority Cases to those queues |
| `Retail_Store_Visit__c` | Controlled by Parent | Controlled by Parent | Master-detail to Account |
| `Product_Order_Request__c` | Public Read/Write | Private | Lookup to Account so requests can be tracked independently |
| `Product_Line__c` | Public Read/Write | Private | Catalog data used by many stores |
| `Store_Product_Assortment__c` | Controlled by Parent | Controlled by Parent | Junction with master-detail to Account and Product Line |

### Sharing rules

| Rule | Criteria | Shared to | Access |
| --- | --- | --- | --- |
| Share Southeast Accounts With Managers | `Distribution_Region__c` equals Southeast | Role `FreshPath_Regional_Sales_Manager` | Edit Account, Contact, and Opportunity |
| Share Gold Accounts With VP | `Distributor_Tier__c` equals Gold | Role `FreshPath_VP_Field_Sales` | Read Account, Contact, and Opportunity |

Sharing rule metadata lives in `sharingRules/Account.sharingRules-meta.xml`. No usernames are used.

## Field-level security governance

- Field reps can view Credit Limit and Distributor Tier and cannot edit them.
- External Id stays read-only for field reps so Data Loader keys are not changed in the field.
- Executives receive read-only field access.
- Admins can edit every FreshPath custom field that supports field-level security.
- Formula fields `Visit_Engagement_Status__c`, `Days_Until_Delivery__c`, and `Monthly_Est_Revenue__c` are never editable.
- Roll-up fields `Total_Store_Visits__c`, `Last_Store_Visit_Date__c`, and `Active_Assorted_Products__c` are never editable.

## Approval, duplicates, and dashboards

- Approval process `Product_Order_Request__c.Large_Order_Request_Approval` uses an ad-hoc approver. The submitter picks the reviewer, so no username is stored in metadata.
- Duplicate rule `Account.FreshPath_Retailer_Duplicate_Rule` allows save with alert and report.
- Dashboard `FreshPath_Field_Snapshot` uses `LoggedInUser` so each viewer sees data through their own sharing.
- Dashboard `FreshPath_Service_Intake_Dashboard` uses the same `LoggedInUser` pattern for Case and Lead intake reports in public folder `FreshPath_Service_Reports`.
- Escalation rule `FreshPath Retailer Case Escalation` reassigns Cases to queues and uses Classic template `FreshPath_Case_Escalation_Notice`. The rule does not store a notify-to username or notify email.
- Case auto-response rule `FreshPath Retailer Case Acknowledgment` is a manual Setup follow-up. It uses Classic template `FreshPath_Case_Received_Acknowledgment`. The rule does not store a username or a personal email. Create it only after a verified Organization-Wide Email Address exists.
- Field history tracking records who changed tracked Account, Case, Contact, Lead, and Product Order Request fields. History rows are visible on the History related lists after the FreshPath page layouts are assigned.
- Contact page layout assignment for `FreshPath Retailer Contact Layout` is a manual Setup follow-up because profiles are excluded from this repository.

## Assignment after deploy

```bash
sf org assign permset --name Distribution_CRM_Admin --target-org freshpath-dev
sf org assign permset --name FreshPath_Operations_Admin --target-org freshpath-dev
sf org assign permsetgroup --name FreshPath_Field_Operations_PSG --target-org freshpath-dev
```

Assign roles in Setup after the role metadata deploys. Keep every test user and screenshot free of real employer or customer data.
