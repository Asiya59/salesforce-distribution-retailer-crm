# FreshPath Foods Distribution & Retailer CRM

This repository is a Salesforce Administrator portfolio project for a fictional company, **FreshPath Foods**. FreshPath is a regional food distributor that sells to grocery and retail accounts. The org model tracks new retailer Leads, retailer Contacts, distributor accounts, sales opportunities, store visits, product order requests, product lines, store assortments, and retailer support cases.

All names, accounts, and sample records are fictional. This project does not contain real employer, customer, or confidential data.

## Executive summary

v0.13.0 adds Retailer Contact Management: Contact custom fields for role, preferred method, primary store contact, and cold-chain receiving certification; Contact validation rules; record-triggered Flow `Contact_Cold_Chain_Cert_Expiry_Task`; FreshPath Retailer Contact Layout; compact layout `FreshPath_Contact_Compact`; and Contact list views. v0.12.0 adds Field History Tracking, Audit Trail, and Case Resolution Summary visibility: Account, Case, and Product Order Request history tracking, History related lists, and Resolution Summary on FreshPath Case Record Page Dynamic Forms. v0.11.0 adds Retailer Case Resolution Screen Flow and Quick Action: Screen Flow `Resolve_Retailer_Case` and Case Quick Action `Resolve_Retailer_Case`. Case auto-response rule `FreshPath Retailer Case Acknowledgment` is a manual Setup follow-up after a verified Organization-Wide Email Address exists. v0.10.0 adds Case Escalation Rules and Support Email Templates: Classic folder `FreshPath_Support_Templates`, text templates `FreshPath_Case_Escalation_Notice` and `FreshPath_Case_Received_Acknowledgment`, and active escalation rule `FreshPath Retailer Case Escalation`. v0.9.0 adds Service and Lead Intake Reporting: public folder `FreshPath_Service_Reports`, four summary Case and Lead reports, and logged-in user dashboard `FreshPath_Service_Intake_Dashboard`. v0.8.0 adds Lead Management and New Retailer Intake: Lead custom fields, field history, queue `New_Retailer_Leads_Queue`, assignment rule `FreshPath Lead Routing`, weekly-cases validation, and record-triggered Flow `Lead_High_Volume_Intake_Task`. v0.7.0 adds Service Cloud retailer support Case management: support process `FreshPath_Retailer_Support`, record type `Retailer_Support_Case`, Case queues and assignment rule `FreshPath Retailer Case Routing`, cold-chain and close validation, and record-triggered Flow `Case_Cold_Chain_Urgent_Escalation`. v0.6.0 upgrades `FreshPath_Retailer_Account_Page` to Dynamic Forms, Conditional Component Visibility, Dynamic Actions, and Account Flow Quick Actions on top of the v0.5.0 Custom Metadata Type release. v0.5.0 added `Retailer_Tier_SLA__mdt`, Gold/Silver/Bronze SLA records, and record-triggered Flow `Order_Request_Tier_SLA_Escalation`. v0.4.0 added the FreshPath Foods Opportunity sales process, Distribution Program record type, Path Assistant, and Opportunity Lightning record page. v0.3.0 added many-to-many assortment modeling, roll-up summaries, expanded validation, four new Flows, role hierarchy, permission set groups, approval, duplicate management, reports, a logged-in user dashboard, and a custom Account Lightning record page.

A hiring manager can review the metadata, sample data, security model, UAT plan, and skills matrix in this repository without org access.

## Live Salesforce Developer Edition Org

This project was first deployed and verified in a Salesforce Developer Edition org:

`https://orgfarm-2a64b882bb-dev-ed.develop.my.salesforce.com`

Verified deployment summary from the live Developer Edition org (`freshpath-dev`):

- 34/34 starter metadata components deployed via Salesforce CLI (`@salesforce/cli`, API v61.0)
- v0.3.0 deploy completed cleanly: **108/108 components** (Deploy ID `0Afg800000RPCBJCA5`)
- v0.4.0 deploy completed cleanly: **116/116 components** (Deploy ID `0Afg800000RW1xWCAT`)
- v0.5.0 deploy completed cleanly: **128/128 components** (Deploy ID `0Afg800000RiW6HCAV`)
- v0.6.0 deploy completed cleanly: **130/130 components**, 0 errors (Deploy ID `0Afg800000RnimjCAB`, Dec 25, 2026)
- v0.7.0 deploy completed cleanly: **149/149 components**, 0 errors (Deploy ID `0Afg800000RsF5lCAF`, Dec 26, 2026)
- v0.8.0 deploy completed cleanly: **166/166 components**, 0 errors (Deploy ID `0Afg800000RxWFdCAN`, Dec 27, 2026)
- v0.9.0 deploy completed cleanly: **172/172 components**, 0 errors (Deploy ID `0Afg800000S5u6JCAR`, Dec 28, 2026)
- v0.10.0 deploy completed cleanly: **178/178 components**, 0 errors (Deploy ID `0Afg800000SFcb8CAD`, Dec 29, 2026)
- v0.11.0 deploy completed cleanly: **180/180 components**, 0 errors (Deploy ID `0Afg800000SQakTCAT`, Dec 30, 2026)
- v0.12.0 deploy completed cleanly: **184/184 components**, 0 errors (Deploy ID `0Afg800000SYprBCAT`, Dec 31, 2026). First Day 19 deploy `0Afg800000SYkQ5CAL` failed because Account layout required `ParentId`. Redeploy `0Afg800000SYkujCAD` succeeded at 183/183. Follow-up deploy `0Afg800000SYnKjCAL` failed on invalid `maxRecordsToDisplay`; the final deploy succeeded after that property and the duplicate History component were removed and `RelatedEntityHistoryList` was added to the Product Order Request layout
- v0.13.0 deploy completed cleanly: **198/198 components**, 0 errors (Deploy ID `0Afg800000Sbk8bCAB`, Jan 1, 2027). First Day 20 deploy `0Afg800000Sbk3lCAB` failed because Contact list view checkbox filters used `True`; the filters now use `1`
- Day 20 live UAT: 12/12 fictional Contacts loaded. All 3 Contact validation rules blocked bad saves and allowed good ones. Flow `Contact_Cold_Chain_Cert_Expiry_Task` created 4 High-priority `Renew cold-chain receiving certification` Tasks with the correct due dates. Lila Brennan’s Task is due Jan 11 for certification expiration `2027-01-18`. Screenshots `30` and `31` verify the FreshPath Cold Chain Certified Contacts list view and Lila Brennan’s Contact record with the renewal Task. After deploy, assign `FreshPath Retailer Contact Layout` to the System Administrator profile. Profiles stay out of this repository
- Day 19 live UAT: FieldDefinition shows the tracked Account, Case, and Product Order Request fields. Case `00001027` Priority Medium to Low created a CaseHistory row. Screenshot `28` shows Case History on Case `00001027`. POR-00000 Requested Quantity 48 to 53 is visible in Product Order Request History. Screenshot `29` shows that history list. Custom object field history uses `RelatedEntityHistoryList`; `RelatedHistoryList` is Activity History
- Day 18 live UAT: UAT-131, UAT-132, and UAT-134 PASS. Flow `Resolve_Retailer_Case` is Active (version 2). Quick Action `Resolve Retailer Case` is on FreshPath Case Record Page and FreshPath Retailer Support Layout. Closing a Case without Resolution Summary is blocked with `Resolution Summary is required when Case Status is Closed.` Case `00001031` Maple Row Market Damaged Yogurt Case Pack closed through the Flow with Closing Outcome `Resolved - Replacement Shipped`; SOQL confirmed Status Closed and `Resolution_Summary__c` saved. Screenshots `26` and `27` verify the Flow modal and the Closed Case. UAT-133 is Not run - requires verified Org-Wide Email Address. Day 18 known follow-up: `Resolution_Summary__c` was saved by the Flow but not visible on the Case record page. v0.12.0 puts Resolution Summary on FreshPath Case Record Page Dynamic Forms and FreshPath Retailer Support Layout
- Day 17 live UAT: UAT-125, UAT-126, UAT-127, UAT-128, and UAT-129 PASS. Escalation rule `FreshPath Retailer Case Escalation` is Active with both entries. Both Classic email templates are available. List view `High Priority Open Retailer Cases` (`00Bg800000cXuojEAC`) shows 1 Case: `00001026` Harbor & Vine Cold Chain Temp Excursion - Dairy Pallet, New, High, Cold Chain Issue. Screenshots `24` and `25` verify the escalation rule and the list view. UAT-130 timer pass was not run
- Day 16 live report UAT: UAT-120, UAT-121, UAT-122, UAT-123, and UAT-124 PASS. Open Retailer Cases by Issue Category returned 2 open Cases. Cold Chain Cases by Priority returned 1 High Case with average temperature 46.5 F. Leads by Retailer Segment returned 10 Leads and 1,705 weekly cases. High Volume Leads by Status returned 4 Leads and 1,230 weekly cases. Dashboard `FreshPath_Service_Intake_Dashboard` (`01Zg8000005l7pZEAQ`) renders all 4 components. Screenshots `22` and `23` verify the dashboard and the Leads by Retailer Segment report
- 8/8 fictional FreshPath Foods Leads loaded from `data/sample_leads.csv` via `sf data import bulk`. Bulk load does not apply assignment rules, so those Leads stay with the loading user
- Day 15 live UAT: UAT-112, UAT-113, UAT-114, UAT-115, UAT-116, UAT-117, and UAT-119 PASS. Apex Lead insert with the default assignment rule header, 260 weekly cases, and 3 stores assigned Owner to New Retailer Leads Queue. `Require_Weekly_Cases_When_Qualified` blocked Working - Contacted with blank Estimated Weekly Cases and allowed 50 cases. Flow `Lead_High_Volume_Intake_Task` created 4 High-priority High-Volume Retailer Lead Tasks. Screenshots `20` and `21` verify the Lead record page and `FreshPath New Retailer Leads` list view. UAT-118 FLS review was not part of this pass
- Case record type `Retailer_Support_Case` (`012g8000006eUaDAAU`) Active
- Queues live: `Cold_Chain_Support_Queue` (`00Gg800000Eabx3EAB`) and `Retailer_Orders_Support_Queue` (`00Gg800000Eabx4EAB`)
- Flow `Case_Cold_Chain_Urgent_Escalation` Active (v1)
- Day 14 live UAT UAT-106 through UAT-111 all PASS. Cold Chain Case `00001026` (`500g800002oRbs6AAC`, Harbor & Vine Markets, `46.5°F`, created with Priority Medium) auto-upgraded to Priority High, routed to Cold Chain Support Queue, and created High-priority Task `00Tg8000009lTpNEAU` (`Urgent Cold-Chain Quality Review`, due `2026-12-27`). `Require_Temp_For_Cold_Chain_Case` and `Require_Resolution_Summary_On_Close` both blocked invalid saves with `FIELD_CUSTOM_VALIDATION_EXCEPTION`.
- Custom Metadata Type `Retailer_Tier_SLA__mdt` (`01Ig8000007G5nh`) deployed with Gold, Silver, and Bronze records
- Flow `Order_Request_Tier_SLA_Escalation` Active
- Live UAT: Bronze Submitted 120 units created a High Task due in 7 days; Gold Submitted 120 units created no escalation Task; Gold Submitted 300 units created a High Task due in 2 days
- Day 13 read-only screenshot pass on Harbor & Vine Markets (`001g800001SbiB8AAJ`, Gold) and Copper Kettle Grocers (`001g800001SbiBDAAZ`, Bronze): UAT-101 through UAT-105 passed for Dynamic Forms, Gold banner visibility, Follow-Up Due alert visibility, and Flow Quick Action launch. No test records were created, edited, or deleted. The Active (&lt;30d) banner-hidden check was not run. Quick Action Account inputs start at `--None--`.
- `Distribution_CRM_Admin` permission set assigned
- 15/15 fictional `FreshPath Foods` retail Accounts upserted via Bulk API 2.0 (`External_Id__c`)
- 15/15 `Retail_Store_Visit__c` records upserted via Bulk API 2.0 (`External_Id__c`)
- 10/10 Product Lines and 26/26 Store Product Assortments imported
- 8/8 fictional Opportunities imported with Record Type `Distribution_Program` (`012g8000006bc4TAAQ`, jobId `750g800000ZrU0dAAF`)
- 4 high-priority Follow-Up Tasks (`"Follow up on retail store visit"`) automatically created by the active Record-Triggered Flow `Retail_Store_Visit_Follow_Up_Task` for the 4 visits marked `Follow-Up Needed` (Pinecrest Family Foods, Copper Kettle Grocers, Cedar Hollow Market, Eastgate Corner Market)
- All 6 Flows, Account roll-up summary fields, and the 3-tier role hierarchy verified live

Salesforce Developer Edition orgs require org login, so the live records are not publicly viewable.

## Live Salesforce Dev Org Screenshots

These captures are from the verified Developer Edition org. Each one maps to a Salesforce Administrator skill.

![All 15 loaded Retail Store Visits in Salesforce Lightning](docs/screenshots/01-retail-store-visits-list.png)

*01 — Custom object list view. All 15 loaded Retail Store Visits, including Follow-Up Needed rows, proving the visit object, list view, and sample-data load.*

![Retail Store Visit RSV-00013 for Eastgate Corner Market marked Follow-Up Needed](docs/screenshots/02-store-visit-record.png)

*02 — Record page and data quality. Visit `RSV-00013` for Eastgate Corner Market is `Follow-Up Needed`, with notes required by validation.*

![Active Record-Triggered Flow Retail Store Visit Follow Up Task in Flow Builder](docs/screenshots/03-flow-builder-followup-task.png)

*03 — Record-triggered automation. Active Flow `Retail Store Visit Follow Up Task` creates the Follow-Up Task when a visit needs follow-up.*

![FreshPath Distribution CRM Lightning app showing Product Order Requests](docs/screenshots/04-freshpath-crm-app-order-requests.png)

*04 — Lightning app administration. `FreshPath Distribution CRM` shows Product Order Requests plus Reports and Dashboards tabs for field operations.*

![Guided Screen Flow Log Retail Store Visit in Flow Builder](docs/screenshots/05-screen-flow-log-store-visit.png)

*05 — Screen Flow design. Active Flow `Log Retail Store Visit` collects visit details, creates the record, and shows a confirmation screen.*

![Live Lightning Dashboard FreshPath Field Snapshot](docs/screenshots/06-freshpath-field-snapshot-dashboard.png)

*06 — Reports and dashboards. `FreshPath Field Snapshot` runs as the logged-in user and charts Store Visits by Account, Order Requests by Status, Open Opportunities by Stage, and Retailer Product Assortment.*

![Setup Flows list showing all six Active FreshPath Flows](docs/screenshots/07-flows-six-active-flows.png)

*07 — Flow administration. Setup shows all six FreshPath Flows Active: two Screen Flows, three record-triggered Flows, and one scheduled Flow.*

![Account Object Manager showing roll-up summary and formula fields](docs/screenshots/08-account-rollups-fields.png)

*08 — Formula and roll-up summary fields. Account Object Manager shows `Total_Store_Visits__c` (COUNT), `Last_Store_Visit_Date__c` (MAX), and formula `Visit_Engagement_Status__c`.*

![Store Product Assortments All list view with 26 records](docs/screenshots/09-store-product-assortments-junction.png)

*09 — Many-to-many junction modeling. Store Product Assortments All list view shows 26 live retailer-to-product rows with Active, Shelf Facings, and Wholesale Unit Price.*

![Setup Permission Set Groups showing FreshPath_Field_Operations_PSG](docs/screenshots/10-security-permission-set-groups.png)

*10 — Security administration. Setup Permission Set Groups shows `FreshPath_Field_Operations_PSG`, which groups FreshPath field operations access.*

![Opportunity Willow Creek Grocery Summer Produce at Proposal/Price Quote with Path and Guidance for Success](docs/screenshots/11-opportunity-path-sales-process.png)

*11 — Path and sales process. Opportunity `Willow Creek Grocery Summer Produce` is at `Proposal/Price Quote`, with the custom highlights panel (`Program Type`, `Target Shelf Date`, `$47,500.00`), Path stages with completed checkmarks, and Guidance for Success.*

![FreshPath Distribution Pipeline list view with 8 fictional Opportunities](docs/screenshots/12-opportunity-distribution-pipeline-list.png)

*12 — Opportunity pipeline list view. `FreshPath Distribution Pipeline` shows 8 fictional Opportunities spanning `Prospecting` through `Negotiation/Review`.*

![Setup Custom Metadata Types Retailer Tier SLAs list with Bronze, Gold, and Silver records](docs/screenshots/13-retailer-tier-sla-mdt-records.png)

*13 — Custom Metadata Type records. Setup Custom Metadata Types `Retailer Tier SLAs` lists `Bronze Tier` (`Bronze_Tier`), `Gold Tier` (`Gold_Tier`), and `Silver Tier` (`Silver_Tier`).*

![Gold Tier Retailer Tier SLA detail with visit cadence, follow-up days, threshold, and cold-chain priority](docs/screenshots/13b-retailer-tier-sla-gold-detail.png)

*13b — Custom Metadata Type detail. `Gold Tier` shows Distributor Tier `Gold`, Max Days Between Visits `14`, Follow Up Task Days `2`, Large Order Threshold Qty `250`, Cold Chain Priority checked, Protected Component unchecked, and the SLA Summary text.*

![Active Flow Builder canvas for Order Request Tier SLA Escalation](docs/screenshots/14-tier-sla-escalation-flow-builder.png)

*14 — Metadata-driven Flow. Flow Builder shows `Order Request Tier SLA Escalation - V1` (`Order_Request_Tier_SLA_Escalation`, Active version `301g800001U6a2FAAR`) in Auto-Layout: `Get Account` → `Check Account Has Tier` → `Get Tier SLA` → `Check Exceeds Threshold` → `Create Tier SLA Escalation Task`.*

![Harbor & Vine Markets Gold Account page with Dynamic Actions, Gold Tier Priority banner, and Visit Follow-Up Alert banner](docs/screenshots/15-account-gold-dynamic-forms-banners.png)

*15 — Dynamic Actions and conditional banners. Harbor & Vine Markets (Gold) shows `Log Store Visit`, `New Order Request`, `Edit`, `Change Owner`, and `Delete`, plus the Gold Tier Priority banner, Visit Follow-Up Alert banner, Details tab start, and activity timeline.*

![Harbor & Vine Markets Details tab with Dynamic Forms sections for profile, tier, and visit engagement](docs/screenshots/15b-account-gold-dynamic-forms-sections.png)

*15b — Dynamic Forms sections. Harbor & Vine Markets Details shows the end of Retailer Account Profile (`FPF-1001`), Distribution & Tier Details (Gold, Southeast, 18 locations, `$250,000.00`), and Store Visit & Assortment Engagement (1 visit, last visit `11/3/2026`, 3 active products, `Follow-Up Due`).*

![Copper Kettle Grocers Bronze Account page with Visit Follow-Up Alert banner and Gold banner hidden](docs/screenshots/16-account-bronze-conditional-visibility.png)

*16 — Conditional visibility on Bronze. Copper Kettle Grocers shows the Visit Follow-Up Alert banner, hides the Gold Tier Priority banner, keeps Dynamic Actions visible, and lists an overdue follow-up Task in the activity timeline.*

![Log Store Visit Flow Quick Action modal launched from Harbor & Vine Markets](docs/screenshots/17-account-log-store-visit-quick-action.png)

*17 — Flow Quick Action. `Log Store Visit` launches Screen Flow `Log_Retail_Store_Visit` from Harbor & Vine Markets. The Account input starts at `--None--`.*

![Harbor & Vine Cold Chain Case 00001026 on FreshPath Case Record Page with High priority and Urgent Cold-Chain Quality Review task](docs/screenshots/18-case-cold-chain-record-page.png)

*18 — Service Cloud Case record page. FreshPath Distribution CRM Cases tab shows Case `00001026` `Harbor & Vine Cold Chain Temp Excursion - Dairy Pallet` for Harbor & Vine Markets: Status New, Priority High, Issue Category Cold Chain Issue, Cold Chain Temp F `46.5`, Owner Cold Chain Support Queue, and activity timeline Task `Urgent Cold-Chain Quality Review`.*

![FreshPath Retailer Support Cases list view with 3 fictional Cases](docs/screenshots/19-cases-freshpath-support-list.png)

*19 — Case list view. `FreshPath Retailer Support Cases` shows 3 fictional FreshPath Cases: `00001026` Harbor & Vine Markets High / Cold Chain Issue, `00001027` Cedar Hollow Market Medium / Short Shipment, and `00001028` Copper Kettle Grocers Low / Delivery Delay.*

![Priya Shah / Redcedar Regional Grocers Lead on FreshPath Lead Record Page with high-volume intake Task](docs/screenshots/20-lead-high-volume-record-page.png)

*20 — Lead record page. FreshPath Distribution CRM Leads tab shows Lead Priya Shah for Redcedar Regional Grocers on `FreshPath_Lead_Record_Page`: Company Redcedar Regional Grocers, Lead Status Open - Not Contacted, Retailer Segment Regional Chain, Estimated Weekly Cases `320`, Store Count `12`, Preferred Distributor Tier Gold, Details tab, and activity timeline Task `High-Volume Retailer Lead — call within 1 business day`.*

![FreshPath New Retailer Leads list view with 9 fictional Lead rows](docs/screenshots/21-leads-freshpath-new-retailer-list.png)

*21 — Lead list view. `FreshPath New Retailer Leads` shows 9 fictional Open - Not Contacted and Working - Contacted rows with Retailer Segment, Estimated Weekly Cases, Store Count, Cold Chain Required, and Preferred Distributor Tier.*

![FreshPath Service and Intake Dashboard with four live components](docs/screenshots/22-service-intake-dashboard.png)

*22 — Service and intake dashboard. `FreshPath Service & Intake Dashboard` runs as the logged-in user and shows Open Retailer Cases by Issue Category (donut, 2 cases), Cold Chain Cases by Priority (1 High), Leads by Retailer Segment (bar chart totaling 1,705 weekly cases across 6 groups), and High Volume Leads by Status (metric of 4).*

![Leads by Retailer Segment summary report with 10 leads and 1,705 estimated weekly cases](docs/screenshots/23-leads-by-retailer-segment-report.png)

*23 — Lead intake report. `Leads by Retailer Segment` groups 10 fictional FreshPath Leads and totals Estimated Weekly Cases at `1,705`, including Regional Chain `730`, blank segment `310`, Foodservice `240`, Independent Grocer `230`, Specialty Market `105`, and Convenience `90`.*

![Setup Case Escalation Rule FreshPath Retailer Case Escalation Active with two rule entries](docs/screenshots/24-case-escalation-rule.png)

*24 — Case escalation rule. Setup shows `FreshPath Retailer Case Escalation` Active with 2 rule entries: open High Priority Cold Chain Issue Retailer Support Cases, and other open High Priority Retailer Support Cases.*

![High Priority Open Retailer Cases list view with Case 00001026](docs/screenshots/25-cases-high-priority-open-list.png)

*25 — High Priority open Case list view. `High Priority Open Retailer Cases` shows 1 Case: `00001026` Harbor & Vine Cold Chain Temp Excursion - Dairy Pallet, Harbor & Vine Markets, New, High, Cold Chain Issue.*

![Resolve Retailer Case Flow modal on Case 00001031 with Closing Outcome and Resolution Summary](docs/screenshots/26-resolve-retailer-case-flow.png)

*26 — Case resolution Screen Flow. Resolve Retailer Case launches on Case `00001031` Maple Row Market Damaged Yogurt Case Pack. Closing Outcome is `Resolved - Replacement Shipped` and Resolution Summary is filled before Next.*

![Case 00001031 Closed on FreshPath Case Record Page with Resolve Retailer Case action](docs/screenshots/27-case-closed-via-flow.png)

*27 — Closed Case after the Flow. Case `00001031` Maple Row Market Damaged Yogurt Case Pack shows Status Closed, Date/Time Closed `12/30/2026, 8:05 AM`, and highlights actions Resolve Retailer Case, Edit, Change Owner, Delete, and Clone.*

![Case 00001027 Case History showing Priority Medium to Low](docs/screenshots/28-case-field-history.png)

*28 — Case field history. Case `00001027` Cedar Hollow Short Shipment - Organic Produce Crate shows Case History with Priority changed from Medium to Low on `12/31/2026`, plus Created and Owner Assignment rows.*

![POR-00000 Product Order Request History showing Requested Quantity 48 to 53](docs/screenshots/29-por-field-history.png)

*29 — Product Order Request field history. POR-00000 Product Order Request History shows Requested Quantity changed from 48 to 53 on `12/31/2026`.*

![FreshPath Cold Chain Certified Contacts list view with 7 fictional Contacts](docs/screenshots/30-contact-cold-chain-list-view.png)

*30 — Contact list view. `FreshPath Cold Chain Certified Contacts` shows 7 fictional certified Contacts with Account Name, Retailer Contact Role, Phone, Email, Cold Chain Receiving Certified, and Certification Expiration Date.*

![Lila Brennan Contact record with Retailer Contact Details and Renew cold-chain receiving certification Task due Jan 11](docs/screenshots/31-contact-record-cert-task.png)

*31 — Contact record and cert-expiry Task. Lila Brennan at Harbor & Vine Markets shows FreshPath Contact Compact highlights, Retailer Contact Details, Cold Chain Receiving Certified, Certification Expiration Date `1/18/2027`, and activity Task `Renew cold-chain receiving certification` due Jan 11.*

## Data model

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
    OPPORTUNITY ||--o{ TASK : "onboarding"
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
        string External_Id__c
        boolean Active__c
        number Shelf_Facings__c
        number Weekly_Units_Estimate__c
        currency Wholesale_Unit_Price__c
        picklist Shelf_Placement__c
        currency Monthly_Est_Revenue__c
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

`Store_Product_Assortment__c` is the many-to-many junction between Account and Product Line. `Retailer_Tier_SLA__mdt` stores Gold, Silver, and Bronze SLA values that Flow reads by `Account.Distributor_Tier__c`. Case uses standard Account lookup plus `Affected_Order_Request__c` to the related Product Order Request. Lead captures new retailer intake and can convert to Account, Contact, and Opportunity. Contact stores retailer store roles, preferred outreach, primary store contacts, and cold-chain receiving certification.

## Salesforce Admin skills matrix

| Skill | Evidence in this repo |
| --- | --- |
| Custom objects and relationships | Lookup, master-detail, and many-to-many junction |
| Formula and roll-up summary fields | Account visit metrics, assortment revenue, days until delivery |
| Validation rules | Visit notes, order quantity, delivery date, active assortment price and facings, cold-chain temperature, Case resolution summary, Contact email, certification expiration, and Receiving Lead phone |
| Flow automation | 11 active Flows: record-triggered, screen, and scheduled |
| Lead management | New retailer Lead fields, history tracking, queue, assignment rule, validation, intake Flow, Lead record page |
| Contact management | Retailer Contact role, preferred method, primary store flag, cold-chain certification, validation, cert-expiry Flow, layout, compact layout, and list views |
| Field history tracking | Account, Case, Contact, Lead, and Product Order Request history tracking with History related lists |
| Service Cloud Case management | Support process, Retailer Support Case record type, queues, assignment rule, escalation rule, Classic email templates, Case resolution Screen Flow, Case record page, Resolution Summary visibility |
| Custom Metadata Types | Retailer Tier SLA records drive visit cadence, follow-up days, and large-order thresholds |
| Security and governance | Roles, permission sets, permission set group, sharing rules, FLS, custom metadata access |
| Approval and duplicates | Large order approval and Account matching/duplicate rules |
| Reports and dashboards | Public field and service report folders, 8 summary reports, two logged-in user dashboards |
| Lightning UX | Custom app, tabs, layouts, compact layouts, list views, Account Dynamic Forms page, Opportunity record page, Case Dynamic Forms record page, Lead record page, Product Order Request record page, Contact layout and compact layout |
| Dynamic Forms and visibility | Account field sections, Case field sections including Resolution Summary, Gold Tier and Visit Follow-Up banners, Dynamic Actions, Flow Quick Actions on Account and Case |
| Sales process and Path | Opportunity sales process, Distribution Program record type, Path key fields, and Guidance for Success |
| Data management | Fictional CSVs with External Id upserts |
| UAT and documentation | Test plans, architecture, security model, changelog |

The full mapping from Admin job requirements to file paths is in [`docs/ADMIN_SKILLS_MATRIX.md`](docs/ADMIN_SKILLS_MATRIX.md).

## Flows and automation catalog

| Flow | Type | Purpose |
| --- | --- | --- |
| `Retail_Store_Visit_Follow_Up_Task` | Record-triggered after save | Creates a follow-up Task when Visit Status becomes Follow-Up Needed |
| `Log_Retail_Store_Visit` | Screen Flow | Lets a field rep log a store visit and shows a confirmation screen |
| `Product_Order_Request_Status_Automation` | Record-triggered after save | Creates a Fulfillment Review Task when an order request is Submitted or Approved |
| `Opportunity_Closed_Won_Onboarding_Task` | Record-triggered after save | Creates a Retailer Onboarding Task due 7 days after Closed Won |
| `Weekly_Overdue_Store_Visit_Reminder` | Scheduled, Mondays 8:00 | Creates a Weekly Store Visit Check-In Task for FreshPath Accounts with no visits |
| `Create_Product_Order_Request` | Screen Flow | Lets a field rep create a Product Order Request and shows a confirmation screen |
| `Order_Request_Tier_SLA_Escalation` | Record-triggered after save | Creates a Tier SLA Escalation Review Task when a Submitted request meets the Account tier large-order threshold |
| `Case_Cold_Chain_Urgent_Escalation` | Record-triggered after save | Sets Case Priority to High and creates an Urgent Cold-Chain Quality Review Task when Issue Category is Cold Chain Issue and Status is not Closed |
| `Lead_High_Volume_Intake_Task` | Record-triggered after save, create | Creates a High-Volume Retailer Lead call Task due the next day when Estimated Weekly Cases is 200 or more |
| `Resolve_Retailer_Case` | Screen Flow | Closes a retailer support Case after collecting Closing Outcome and required Resolution Summary |
| `Contact_Cold_Chain_Cert_Expiry_Task` | Record-triggered after save | Creates a Renew cold-chain receiving certification Task when a certified Contact has an expiration date within the next 30 days |

## Account Dynamic Forms, banners, and Quick Actions

- Lightning record page `FreshPath_Retailer_Account_Page` uses Dynamic Forms sections Retailer Account Profile, Distribution & Tier Details, and Store Visit & Assortment Engagement.
- Dynamic Actions on the highlights panel include Log Store Visit, New Order Request, Edit, Change Owner, and Delete.
- Account Flow Quick Action `Log_Store_Visit` launches Screen Flow `Log_Retail_Store_Visit`. Account Flow Quick Action `New_Product_Order_Request` launches Screen Flow `Create_Product_Order_Request`.
- Gold Tier Priority Banner appears only when Distributor Tier is Gold and states the 14-day visit cadence, 2-day follow-up SLA, and 250-unit large-order escalation threshold.
- Visit Follow-Up Alert Banner appears only when Visit Engagement Status is not Active (&lt;30d) and directs the rep to Log Store Visit.
- Related lists and the activity timeline remain on the Account page. Live captures `15`, `15b`, `16`, and `17` are in the screenshot gallery.

## Sales process, Path, and Opportunity page

- Sales process `FreshPath_Distribution_Program` uses Prospecting, Qualification, Needs Analysis, Value Proposition, Proposal/Price Quote, Negotiation/Review, Closed Won, and Closed Lost.
- Record type `Distribution_Program` binds that sales process and exposes Program Type values New Store Setup, Seasonal Program, and Restock Agreement.
- Path `FreshPath_Distribution_Program_Path` shows up to five key fields and Guidance for Success on each open stage and Closed Won.
- Lightning record page `FreshPath_Opportunity_Record_Page` includes the highlights panel, Path, record detail, related lists, and activity timeline.
- Compact layout `FreshPath_Opportunity_Compact_Layout` and list view `FreshPath_Distribution_Pipeline` support the Opportunity highlights panel and open pipeline review.

## Retailer Contact Management

- Contact custom fields capture Retailer Contact Role, Preferred Contact Method, Primary Store Contact, Cold Chain Receiving Certified, and Certification Expiration Date.
- Field history tracks Retailer Contact Role, Primary Store Contact, Cold Chain Receiving Certified, and Certification Expiration Date.
- Validation rule `Require_Email_When_Preferred_Email` requires Email when Preferred Contact Method is Email.
- Validation rule `Require_Cert_Expiration_When_Certified` requires Certification Expiration Date when Cold Chain Receiving Certified is checked.
- Validation rule `Receiving_Lead_Requires_Phone` requires Phone or Mobile when Retailer Contact Role is Receiving Lead.
- Flow `Contact_Cold_Chain_Cert_Expiry_Task` creates Task `Renew cold-chain receiving certification` for the Contact owner when a certified Contact has an expiration date within the next 30 days and newly meets those conditions. The Task uses WhoId for the Contact and WhatId for the Account, and is due 7 days before expiration or today if sooner.
- Page layout `FreshPath Retailer Contact Layout` includes a Retailer Contact Details section. Compact layout `FreshPath_Contact_Compact` is the Contact default. List views `FreshPath_Primary_Store_Contacts` and `FreshPath_Cold_Chain_Certified_Contacts` support store and cold-chain review. The FreshPath Distribution CRM app includes the Contacts tab.
- Contact page layout assignment is a manual Setup follow-up because profiles are excluded from this repository. After deploy, assign `FreshPath Retailer Contact Layout` to the System Administrator profile. Live captures `30` and `31` are in the screenshot gallery.

## Lead Management and New Retailer Intake

- Lead custom fields capture Retailer Segment, Estimated Weekly Cases, Store Count, Cold Chain Required, and Preferred Distributor Tier (Gold, Silver, Bronze).
- Field history tracks Status, Retailer Segment, and Estimated Weekly Cases.
- Assignment rule `FreshPath Lead Routing` sends Leads with Estimated Weekly Cases 200 or more or Store Count 5 or more to `New_Retailer_Leads_Queue`, with a fallback entry to the same queue.
- Validation rule `Require_Weekly_Cases_When_Qualified` requires Estimated Weekly Cases when Status is Working - Contacted or Closed - Converted.
- Flow `Lead_High_Volume_Intake_Task` creates Task `High-Volume Retailer Lead — call within 1 business day` on Lead create when Estimated Weekly Cases is 200 or more.
- Lightning record page `FreshPath_Lead_Record_Page` includes highlights, details, related lists, and the activity timeline. List views `High_Volume_Retailer_Leads` and `FreshPath_New_Retailer_Leads` support intake review. The FreshPath Distribution CRM app includes the Leads tab.
- Lead conversion field mapping remains a manual Setup step. `Account.Distributor_Tier__c` is restricted, so Preferred Distributor Tier cannot map to it until that Account field is unrestricted.

## Service Cloud retailer support Cases

- Support process `FreshPath_Retailer_Support` uses New (default), Working, Escalated, and Closed.
- Record type `Retailer_Support_Case` binds that support process and exposes Issue Category values Cold Chain Issue, Delivery Delay, Short Shipment, Damaged Goods, Billing Discrepancy, and Merchandising Request.
- Assignment rule `FreshPath Retailer Case Routing` sends Cold Chain Issue and Damaged Goods Cases to `Cold_Chain_Support_Queue`, and Delivery Delay, Short Shipment, and Billing Discrepancy Cases to `Retailer_Orders_Support_Queue`.
- Validation requires Cold Chain Temp F on Cold Chain Issue Cases and Resolution Summary when Status is Closed.
- Flow `Case_Cold_Chain_Urgent_Escalation` sets Priority to High and creates an Urgent Cold-Chain Quality Review Task due the next day.
- Lightning record page `FreshPath_Case_Record_Page` includes highlights, Dynamic Forms details, related lists, and the activity timeline. Dynamic Forms sections are Case Information, Retailer Support Details, and Description and Resolution. Resolution Summary is visible in Description and Resolution. Dynamic Actions on the highlights panel include Resolve Retailer Case, Edit, Change Owner, Delete, and Clone. List views `Cold_Chain_Open_Cases`, `FreshPath_Retailer_Support_Cases`, and `High_Priority_Open_Retailer_Cases` support queue review. The FreshPath Distribution CRM app includes the Cases tab.
- Case Flow Quick Action `Resolve_Retailer_Case` launches Screen Flow `Resolve_Retailer_Case`. The Flow collects Closing Outcome and required Resolution Summary, then sets Status to Closed. Closing Outcome is a Flow input and is not stored as a Case field.
- `FreshPath Retailer Support Layout` includes Resolution Summary in Resolution Information, plus Case History related lists.
- Field history tracking is enabled on Case Status, Priority, Issue Category, Cold Chain Temp F, Affected Order Request, and Resolution Summary.
- Classic email folder `FreshPath_Support_Templates` is Public Read Only. Text templates `FreshPath_Case_Escalation_Notice` and `FreshPath_Case_Received_Acknowledgment` are available for use.
- Active escalation rule `FreshPath Retailer Case Escalation` reassigns open High Priority Cold Chain Issue Retailer Support Cases to `Cold_Chain_Support_Queue` after 2 Default business hours, and other open High Priority Retailer Support Cases to `Retailer_Orders_Support_Queue` after 8 Default business hours. Both timers start at Case creation. The rule uses the escalation notice template and does not store a notify-to username.
- Case auto-response rule `FreshPath Retailer Case Acknowledgment` is a manual Setup follow-up. Create it after a verified Organization-Wide Email Address exists, match Retailer Support Case, and use `FreshPath_Case_Received_Acknowledgment`. The rule is not in deployable metadata because Metadata API requires a verified From address.

## Field history tracking and audit trail

- Account history tracks Distributor Tier, Distribution Region, Credit Limit, and Active Retail Locations.
- Case history tracks Status, Priority, Issue Category, Cold Chain Temp F, Affected Order Request, and Resolution Summary.
- Product Order Request history tracks Request Status, Requested Quantity, Product Category, and Requested Delivery Date.
- Lead history tracking from v0.8.0 remains on Status, Retailer Segment, and Estimated Weekly Cases.
- Contact history tracks Retailer Contact Role, Primary Store Contact, Cold Chain Receiving Certified, and Certification Expiration Date.
- History related lists are on `FreshPath Retailer Account Layout`, `FreshPath Retailer Support Layout`, `Product Order Request Layout`, and `FreshPath Retailer Contact Layout`.
- Custom object field history uses `RelatedEntityHistoryList`. On those layouts, `RelatedHistoryList` is Activity History.
- Lightning record page `FreshPath_Product_Order_Request_Record_Page` is the Product Order Request Large View override and includes the related lists component.
- Page layout assignment for Account, Case, and Contact is a manual Setup follow-up because profiles are excluded from this repository.
- A Case History report on standard report type Case History is a manual Setup follow-up in `FreshPath_Service_Reports`.

## Security and governance

- Role hierarchy: VP Field Sales → Regional Sales Manager → Field Sales Rep
- Permission sets: `Distribution_CRM_Admin`, `Field_Sales_Rep_Access`, `FreshPath_Operations_Admin`, `FreshPath_Field_Rep`, `FreshPath_Executive_Read_Only`
- Lead object and custom field access on those five permission sets (read/edit except Executive read-only)
- Contact object and custom field access on those five permission sets (read/edit except Executive read-only)
- Custom Metadata Type access: each FreshPath permission set grants read access to `Retailer_Tier_SLA__mdt`
- Permission set group: `FreshPath_Field_Operations_PSG`
- Approval process: `Large_Order_Request_Approval` for Submitted requests with quantity 50 or more, using an ad-hoc approver
- Duplicate management: Account matching on Name + Billing City, Allow with Alert and Report
- Sharing: Controlled by Parent on visits and assortments, plus Account sharing rules

Details are in [`docs/SECURITY_MODEL.md`](docs/SECURITY_MODEL.md). No metadata file stores a username.

## Reports and dashboards

Public folder `FreshPath_Field_Reports`:

- `Store_Visits_by_Account` — `AccountCustomEntity$Retail_Store_Visit__c`
- `Product_Order_Requests_by_Status` — `CustomEntity$Product_Order_Request__c`
- `Open_Opportunities_by_Stage` — `Opportunity`
- `Retailer_Product_Assortment` — custom report type `Retailer_Product_Assortments__c`

Public folder `FreshPath_Service_Reports`:

- `Open_Retailer_Cases_by_Issue_Category` — `CaseList`, open Cases grouped by Issue Category
- `Cold_Chain_Cases_by_Priority` — `CaseList`, Cold Chain Issue Cases grouped by Priority, with Cold Chain Temp F
- `Leads_by_Retailer_Segment` — `LeadList`, grouped by Retailer Segment, Sum of Estimated Weekly Cases
- `High_Volume_Leads_by_Status` — `LeadList`, Estimated Weekly Cases 200 or more, grouped by Status

Dashboards `FreshPath_Field_Snapshot` and `FreshPath_Service_Intake_Dashboard` live in `FreshPath_Dashboards` and use `dashboardType` `LoggedInUser`. The service and intake dashboard title is FreshPath Service & Intake Dashboard.

## UAT verification summary

Run [`docs/UAT_TEST_CASES.md`](docs/UAT_TEST_CASES.md) for the starter release, Day 11 Path checks, Day 12 Custom Metadata Type checks, Day 13 Account Dynamic Forms checks, Day 14 Service Cloud Case checks, Day 15 Lead Management checks, Day 16 Service and Lead Intake Reporting checks, Day 17 Case Escalation Rules and Support Email Templates checks, Day 18 Retailer Case Resolution Screen Flow and Quick Action checks, Day 19 Field History Tracking, Audit Trail, and Case Resolution Summary visibility checks, and Day 20 Retailer Contact Management checks, and [`docs/UAT_TEST_PLAN.md`](docs/UAT_TEST_PLAN.md) for v0.3.0. The v0.3.0 plan covers validation, Flows, approval, roll-ups, duplicate management, security, reports, and the Account record page. Day 11 cases cover the sales process, Distribution Program record type, Path key fields and guidance, the Opportunity Lightning record page, and the Closed Won onboarding Task. Day 12 cases cover `Retailer_Tier_SLA__mdt`, the three tier records, permission set access, and positive and negative live escalation Flow checks on Bronze and Gold accounts. Day 13 cases UAT-101 through UAT-105 cover Dynamic Forms sections, the Gold Tier banner on Harbor & Vine Markets and Copper Kettle Grocers, the Visit Follow-Up Alert banner, and both Account Flow Quick Actions. The Dec 25, 2026 read-only live pass recorded PASS for UAT-101, UAT-102, UAT-103, UAT-104 Follow-Up Due visibility, and UAT-105 launch verification. The Active (&lt;30d) banner-hidden check and Flow submit path were not run, and no test records were created, edited, or deleted. Day 14 cases UAT-106 through UAT-111 cover the Case support process and record type, queues and assignment rule, Cold Chain Temp validation, Resolution Summary on Close validation, Cold-Chain Urgent Escalation Flow, and Case record page / list views. The Dec 26, 2026 live pass on Deploy ID `0Afg800000RsF5lCAF` recorded PASS for UAT-106 through UAT-111. Day 15 cases UAT-112 through UAT-119 cover Lead assignment, weekly-cases validation, high-volume intake Task, list views, record page, and Lead FLS. The Dec 27, 2026 live pass on Deploy ID `0Afg800000RxWFdCAN` recorded PASS for UAT-112, UAT-113, UAT-114, UAT-115, UAT-116, UAT-117, and UAT-119. Screenshots `20` and `21` verify the Lead record page and list view. UAT-118 FLS review was not part of this pass. Day 16 cases UAT-120 through UAT-124 cover the four service and intake reports, the four dashboard components, and public folder sharing. The Dec 28, 2026 live pass on Deploy ID `0Afg800000S5u6JCAR` recorded PASS for UAT-120, UAT-121, UAT-122, UAT-123, and UAT-124. Screenshots `22` and `23` verify the FreshPath Service & Intake Dashboard and the Leads by Retailer Segment report. Day 17 cases UAT-125 through UAT-130 cover the active escalation rule, both rule entries, template merge fields, the High Priority Open Retailer Cases list view, and Escalated field visibility. The Dec 29, 2026 live pass on Deploy ID `0Afg800000SFcb8CAD` recorded PASS for UAT-125, UAT-126, UAT-127, UAT-128, and UAT-129. Screenshots `24` and `25` verify the escalation rule and the High Priority Open Retailer Cases list view. UAT-130 timer pass was not run. Day 18 cases UAT-131 through UAT-135 cover the Resolve Retailer Case quick action happy path, Resolution Summary close validation, the manual auto-response Setup follow-up, Case page action visibility, and the fault path. The Dec 30, 2026 live pass on Deploy ID `0Afg800000SQakTCAT` recorded PASS for UAT-131, UAT-132, and UAT-134. Screenshots `26` and `27` verify the Resolve Retailer Case Flow modal and Case `00001031` after close. UAT-133 is Not run - requires verified Org-Wide Email Address. Day 19 cases UAT-136 through UAT-142 cover Resolution Summary visibility, Case History, Product Order Request History, Account History, History related lists, Resolution Summary FLS, and the manual Case History report. The Dec 31, 2026 live pass on Deploy ID `0Afg800000SYprBCAT` confirmed tracked fields in FieldDefinition, a CaseHistory row for Case `00001027` Priority Medium to Low, and Product Order Request History for POR-00000 Requested Quantity 48 to 53. Screenshots `28` and `29` verify Case History and Product Order Request History. Day 20 cases UAT-143 through UAT-155 cover Contact validation, cert-expiry Flow Task creation, list views, compact layout, FLS, sample Contact load, and Contact field history. The Jan 1, 2027 live pass on Deploy ID `0Afg800000Sbk8bCAB` loaded 12/12 fictional Contacts, confirmed all 3 Contact validation rules blocked bad saves and allowed good ones, and confirmed Flow `Contact_Cold_Chain_Cert_Expiry_Task` created 4 High-priority renewal Tasks with the correct due dates, including Lila Brennan due Jan 11 for certification expiration `2027-01-18`. Screenshots `30` and `31` verify the Cold Chain Certified Contacts list view and Lila Brennan’s Contact record.

Existing sample CSV rows still pass the expanded validation rules: follow-up and low-score visits already have notes, and every sample order request has a positive quantity.

## Project layout

```
force-app/main/default/   Salesforce metadata, including Classic email templates under `email/`
data/                     Fictional CSV files and Data Loader mappings
docs/                     Architecture, security, UAT, skills matrix, screenshots
sfdx-project.json         Salesforce DX project file
```

## Deploy to a Developer Edition org

1. Sign up for a free Salesforce Developer Edition org if you do not already have one.
2. Install Salesforce CLI.
3. Authorize the org:

```bash
sf org login web --alias freshpath-dev --set-default
```

4. Deploy the metadata:

```bash
sf project deploy start --source-dir force-app --target-org freshpath-dev
```

5. Assign admin access:

```bash
sf org assign permset --name Distribution_CRM_Admin --target-org freshpath-dev
```

6. In Setup, confirm all eleven Flows are Active. If a Flow is inactive after deploy, activate it. After a verified Organization-Wide Email Address exists, create Case auto-response rule FreshPath Retailer Case Acknowledgment in Setup as a manual follow-up. Assign FreshPath Retailer Account Layout, FreshPath Retailer Support Layout, and FreshPath Retailer Contact Layout in Page Layout Assignment so History related lists appear. For Contact, assign `FreshPath Retailer Contact Layout` to the System Administrator profile. Profiles stay out of this repository.
7. Open the App Launcher and switch to **FreshPath Distribution CRM**.
8. Import sample data with Data Loader in this order:
   - `data/sample_retail_accounts.csv` → Account
   - `data/sample_store_visits.csv` → Retail Store Visit
   - `data/sample_order_requests.csv` → Product Order Request
   - `data/product_lines.csv` → Product Line
   - `data/store_product_assortments.csv` → Store Product Assortment
   - `data/sample_opportunities.csv` → Opportunity
   - `data/sample_cases.csv` → Case
   - `data/sample_leads.csv` → Lead
   - `data/sample_contacts.csv` → Contact

After each later change in the org, retrieve the metadata and commit it:

```bash
sf project retrieve start --source-dir force-app --target-org freshpath-dev
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md) — data model, security, and automation
- [Security model](docs/SECURITY_MODEL.md) — profiles, permission sets, roles, OWD, and FLS
- [Admin skills matrix](docs/ADMIN_SKILLS_MATRIX.md) — job requirements mapped to metadata files
- [UAT test cases](docs/UAT_TEST_CASES.md) — starter validation, Flow, permission, Data Loader, Day 11 Path checks, Day 12 Custom Metadata Type checks, Day 13 Dynamic Forms checks, Day 14 Service Cloud Case checks, Day 15 Lead Management checks, Day 16 Service and Lead Intake Reporting checks, Day 17 Case Escalation Rules and Support Email Templates checks, Day 18 Retailer Case Resolution Screen Flow and Quick Action checks, Day 19 Field History Tracking, Audit Trail, and Case Resolution Summary visibility checks, and Day 20 Retailer Contact Management checks
- [UAT test plan](docs/UAT_TEST_PLAN.md) — v0.3.0 end-to-end checks
- [Build plan](docs/DAILY_BUILD_PLAN.md) — completed milestones, including Day 11 Path and sales process, Day 12 tier SLA automation, Day 13 Account Dynamic Forms, Day 14 Service Cloud Case management, Day 15 Lead Management, Day 16 Service and Lead Intake Reporting, Day 17 Case Escalation Rules and Support Email Templates, Day 18 Retailer Case Resolution Screen Flow and Quick Action, Day 19 Field History Tracking, Audit Trail, and Case Resolution Summary visibility, and Day 20 Retailer Contact Management
- [Changelog](CHANGELOG.md)

## Screenshots

The full live-org gallery (`01` through `31`) is in [Live Salesforce Dev Org Screenshots](#live-salesforce-dev-org-screenshots) and in [`docs/screenshots/`](docs/screenshots/).

## License and data note

This is a personal learning and portfolio repository. Keep every record fictional when adding screenshots, CSV files, or org notes.
