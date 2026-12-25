# Salesforce Admin skills matrix

This matrix maps core Salesforce Administrator job requirements to the metadata and docs in this fictional FreshPath Foods portfolio.

| Admin job requirement | How this repo demonstrates it | Exact files |
| --- | --- | --- |
| Configure Sales Cloud | Custom fields, validation, sales process, and record type on Account and Opportunity | `objects/Account/fields/`, `objects/Opportunity/fields/`, `objects/Account/validationRules/`, `objects/Opportunity/validationRules/`, `objects/Opportunity/businessProcesses/FreshPath_Distribution_Program.businessProcess-meta.xml`, `objects/Opportunity/recordTypes/Distribution_Program.recordType-meta.xml` |
| Create custom objects | Retail Store Visit, Product Order Request, Product Line, Store Product Assortment | `objects/Retail_Store_Visit__c/`, `objects/Product_Order_Request__c/`, `objects/Product_Line__c/`, `objects/Store_Product_Assortment__c/` |
| Create Custom Metadata Types | Retailer Tier SLA type, fields, layout, and Gold/Silver/Bronze records | `objects/Retailer_Tier_SLA__mdt/`, `layouts/Retailer_Tier_SLA__mdt-Retailer Tier SLA Layout.layout-meta.xml`, `customMetadata/` |
| Model lookup relationships | Product Order Request lookup to Account | `objects/Product_Order_Request__c/fields/Account__c.field-meta.xml` |
| Model master-detail relationships | Retail Store Visit master-detail to Account | `objects/Retail_Store_Visit__c/fields/Account__c.field-meta.xml` |
| Model many-to-many relationships | Junction object with two master-detail fields | `objects/Store_Product_Assortment__c/fields/Account__c.field-meta.xml`, `objects/Store_Product_Assortment__c/fields/Product_Line__c.field-meta.xml` |
| Build formula fields | Monthly estimated revenue, visit engagement status, days until delivery | `Store_Product_Assortment__c/fields/Monthly_Est_Revenue__c.field-meta.xml`, `Account/fields/Visit_Engagement_Status__c.field-meta.xml`, `Product_Order_Request__c/fields/Days_Until_Delivery__c.field-meta.xml` |
| Build roll-up summary fields | Visit counts, last visit date, active assortment count | `Account/fields/Total_Store_Visits__c.field-meta.xml`, `Account/fields/Last_Store_Visit_Date__c.field-meta.xml`, `Account/fields/Active_Assorted_Products__c.field-meta.xml` |
| Write validation rules | Follow-up notes, shelf-issue notes, delivery date, positive quantity, active assortment price and facings | `validationRules/` folders on Account, Opportunity, Retail Store Visit, Product Order Request, and Store Product Assortment |
| Create record-triggered Flow | Follow-up Task, fulfillment review Task, Closed Won onboarding Task, tier SLA escalation Task | `flows/Retail_Store_Visit_Follow_Up_Task.flow-meta.xml`, `flows/Product_Order_Request_Status_Automation.flow-meta.xml`, `flows/Opportunity_Closed_Won_Onboarding_Task.flow-meta.xml`, `flows/Order_Request_Tier_SLA_Escalation.flow-meta.xml` |
| Create Screen Flow | Log store visit and create product order request | `flows/Log_Retail_Store_Visit.flow-meta.xml`, `flows/Create_Product_Order_Request.flow-meta.xml` |
| Create Flow Quick Actions | Account actions Log Store Visit and New Order Request launch the Screen Flows | `quickActions/Account.Log_Store_Visit.quickAction-meta.xml`, `quickActions/Account.New_Product_Order_Request.quickAction-meta.xml` |
| Create scheduled Flow | Weekly reminder for Accounts with no visits | `flows/Weekly_Overdue_Store_Visit_Reminder.flow-meta.xml` |
| Build approval processes | Large order request approval with field updates and no hardcoded username | `approvalProcesses/Product_Order_Request__c.Large_Order_Request_Approval.approvalProcess-meta.xml`, `workflows/Product_Order_Request__c.workflow-meta.xml` |
| Manage duplicates | Matching rule on Name + Billing City and Allow/Alert/Report duplicate rule | `matchingRules/Account.matchingRule-meta.xml`, `duplicateRules/Account.FreshPath_Retailer_Duplicate_Rule.duplicateRule-meta.xml` |
| Design role hierarchy | VP, regional manager, field sales rep | `roles/FreshPath_VP_Field_Sales.role-meta.xml`, `roles/FreshPath_Regional_Sales_Manager.role-meta.xml`, `roles/FreshPath_Field_Sales_Rep.role-meta.xml` |
| Configure sharing | Controlled by Parent sharing plus Account sharing rules | Custom object sharing models, `sharingRules/Account.sharingRules-meta.xml`, `docs/SECURITY_MODEL.md` |
| Create permission sets | Admin, operations, field rep, and executive read-only access, including Retailer Tier SLA Custom Metadata Type access | `permissionsets/` |
| Create permission set groups | Field operations group | `permissionsetgroups/FreshPath_Field_Operations_PSG.permissionsetgroup-meta.xml` |
| Apply field-level security | Credit Limit and Distributor Tier read-only for reps; formula and roll-up fields read-only | Permission set `<fieldPermissions>` |
| Build page layouts | Product Line, Store Product Assortment, Retail Store Visit, Product Order Request, Retailer Tier SLA | `layouts/` |
| Build compact layouts | Highlight panels for Opportunity and the four custom objects | `objects/Opportunity/compactLayouts/FreshPath_Opportunity_Compact_Layout.compactLayout-meta.xml`, `objects/*/compactLayouts/` |
| Build list views | All, Follow-Up Needed, Active Product Lines, Active Assortments, Submitted and Approved requests, FreshPath Distribution Pipeline | `objects/*/listViews/`, `objects/Opportunity/listViews/FreshPath_Distribution_Pipeline.listView-meta.xml` |
| Create custom tabs and apps | Custom tabs plus FreshPath Distribution CRM | `tabs/`, `applications/FreshPath_Distribution_CRM.app-meta.xml` |
| Build Lightning record pages | Account page with Dynamic Forms, Conditional Visibility, Dynamic Actions, and Flow Quick Actions; Opportunity page with highlights, Path, details, related lists, and activity timeline | `flexipages/FreshPath_Retailer_Account_Page.flexipage-meta.xml`, `objects/Account/Account.object-meta.xml`, `flexipages/FreshPath_Opportunity_Record_Page.flexipage-meta.xml`, `objects/Opportunity/Opportunity.object-meta.xml` |
| Configure Dynamic Forms | Account field sections for profile, distribution tier, and visit engagement | `flexipages/FreshPath_Retailer_Account_Page.flexipage-meta.xml` |
| Configure Conditional Component Visibility | Gold Tier Priority Banner and Visit Follow-Up Alert Banner | `flexipages/FreshPath_Retailer_Account_Page.flexipage-meta.xml` |
| Configure Dynamic Actions | Highlights panel actions Log Store Visit, New Order Request, Edit, Change Owner, and Delete | `flexipages/FreshPath_Retailer_Account_Page.flexipage-meta.xml`, `quickActions/` |
| Configure Path and sales process | Opportunity sales process, Distribution Program record type, Path key fields, and Guidance for Success | `objects/Opportunity/businessProcesses/FreshPath_Distribution_Program.businessProcess-meta.xml`, `objects/Opportunity/recordTypes/Distribution_Program.recordType-meta.xml`, `pathAssistants/FreshPath_Distribution_Program_Path.pathAssistant-meta.xml`, `settings/PathAssistant.settings-meta.xml` |
| Create reports | Public FreshPath Field Reports folder with four reports | `reports/FreshPath_Field_Reports.reportFolder-meta.xml`, `reports/FreshPath_Field_Reports/` |
| Create dashboards | Logged-in user dashboard with no hardcoded running user | `dashboards/FreshPath_Dashboards/FreshPath_Field_Snapshot.dashboard-meta.xml` |
| Import data with External Ids | Fictional CSV files and Data Loader mappings | `data/` |
| Support UAT and release | Test cases, changelog, architecture, security model, Day 12 Custom Metadata Type checks, Day 13 Dynamic Forms checks | `docs/UAT_TEST_CASES.md`, `docs/UAT_TEST_PLAN.md`, `CHANGELOG.md`, `docs/ARCHITECTURE.md` |
| Protect data privacy | Fictional FreshPath Foods records only | `README.md`, `data/README.md` |
