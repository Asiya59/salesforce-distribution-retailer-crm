# Screenshots

Live Salesforce Developer Edition screenshots from the verified FreshPath Foods deploys (`freshpath-dev`). Captures `01` through `10` are from v0.3.0 (Deploy ID `0Afg800000RPCBJCA5`). Captures `11` and `12` are from v0.4.0 (Deploy ID `0Afg800000RW1xWCAT`). Captures `13`, `13b`, and `14` are from v0.5.0 (Deploy ID `0Afg800000RiW6HCAV`, **128/128** components). Captures `15`, `15b`, `16`, and `17` are from v0.6.0 (Deploy ID `0Afg800000RnimjCAB`, **130/130** components, Dec 25, 2026). Captures `18` and `19` are from v0.7.0 (Deploy ID `0Afg800000RsF5lCAF`, **149/149** components, Dec 26, 2026). Captures `20` and `21` are from v0.8.0 (Deploy ID `0Afg800000RxWFdCAN`, **166/166** components, Dec 27, 2026). Captures `22` and `23` are from v0.9.0 (Deploy ID `0Afg800000S5u6JCAR`, **172/172** components, Dec 28, 2026). Captures `24` and `25` are from v0.10.0 (Deploy ID `0Afg800000SFcb8CAD`, **178/178** components, Dec 29, 2026). Captures `26` and `27` are from v0.11.0 (Deploy ID `0Afg800000SQakTCAT`, **180/180** components, Dec 30, 2026). Captures `28` and `29` are from v0.12.0 (Deploy ID `0Afg800000SYprBCAT`, **184/184** components, Dec 31, 2026). Captures `30` and `31` are from v0.13.0 (Deploy ID `0Afg800000Sbk8bCAB`, **198/198** components, Jan 1, 2027). All records shown are fictional FreshPath Foods sample data.

| File | What it proves for a Salesforce Administrator |
| --- | --- |
| `01-retail-store-visits-list.png` | Custom object list view loaded with 15 Retail Store Visits, including Follow-Up Needed rows |
| `02-store-visit-record.png` | Record page for visit `RSV-00013` at Eastgate Corner Market, with Follow-Up Needed status and required notes |
| `03-flow-builder-followup-task.png` | Active record-triggered Flow `Retail Store Visit Follow Up Task` that creates the follow-up Task |
| `04-freshpath-crm-app-order-requests.png` | Lightning app `FreshPath Distribution CRM` with Product Order Requests, Reports, and Dashboards tabs |
| `05-screen-flow-log-store-visit.png` | Active Screen Flow `Log Retail Store Visit`: collect details, create the visit, show confirmation |
| `06-freshpath-field-snapshot-dashboard.png` | Dashboard `FreshPath Field Snapshot` running as the logged-in user, sourced from the four field reports |
| `07-flows-six-active-flows.png` | Setup Flows list with all six FreshPath Flows Active: 2 Screen, 3 record-triggered, 1 scheduled |
| `08-account-rollups-fields.png` | Account Object Manager showing roll-up summaries `Total_Store_Visits__c` and `Last_Store_Visit_Date__c`, plus formula `Visit_Engagement_Status__c` |
| `09-store-product-assortments-junction.png` | Many-to-many junction `Store_Product_Assortment__c` All list view with 26 live retailer-to-product rows |
| `10-security-permission-set-groups.png` | Setup Permission Set Groups showing `FreshPath_Field_Operations_PSG` |
| `11-opportunity-path-sales-process.png` | Opportunity `Willow Creek Grocery Summer Produce` at `Proposal/Price Quote` with highlights, Path checkmarks, and Guidance for Success |
| `12-opportunity-distribution-pipeline-list.png` | `FreshPath Distribution Pipeline` list view with 8 fictional Opportunities from `Prospecting` through `Negotiation/Review` |
| `13-retailer-tier-sla-mdt-records.png` | Setup Custom Metadata Types `Retailer Tier SLAs` list with `Bronze Tier` (`Bronze_Tier`), `Gold Tier` (`Gold_Tier`), and `Silver Tier` (`Silver_Tier`) |
| `13b-retailer-tier-sla-gold-detail.png` | `Gold Tier` detail: Distributor Tier `Gold`, Max Days Between Visits `14`, Follow Up Task Days `2`, Large Order Threshold Qty `250`, Cold Chain Priority checked, Protected Component unchecked, and SLA Summary |
| `14-tier-sla-escalation-flow-builder.png` | Active Flow Builder canvas for `Order Request Tier SLA Escalation - V1` (`Order_Request_Tier_SLA_Escalation`, version `301g800001U6a2FAAR`) |
| `15-account-gold-dynamic-forms-banners.png` | Harbor & Vine Markets (Gold) with Dynamic Actions, Gold Tier Priority banner, Visit Follow-Up Alert banner, Details tab start, and activity timeline |
| `15b-account-gold-dynamic-forms-sections.png` | Harbor & Vine Markets Details tab with Dynamic Forms sections Retailer Account Profile, Distribution & Tier Details, and Store Visit & Assortment Engagement |
| `16-account-bronze-conditional-visibility.png` | Copper Kettle Grocers (Bronze) with Visit Follow-Up Alert shown, Gold Tier Priority banner hidden, Dynamic Actions visible, and an overdue follow-up Task |
| `17-account-log-store-visit-quick-action.png` | `Log Store Visit` Flow Quick Action modal launched from Harbor & Vine Markets (`Log_Retail_Store_Visit`) |
| `18-case-cold-chain-record-page.png` | Case `00001026` Harbor & Vine cold-chain Case on FreshPath Case Record Page: Status New, Priority High, Cold Chain Temp F `46.5`, Owner Cold Chain Support Queue, and Task `Urgent Cold-Chain Quality Review` |
| `19-cases-freshpath-support-list.png` | `FreshPath Retailer Support Cases` list view with Cases `00001026`, `00001027`, and `00001028` |
| `20-lead-high-volume-record-page.png` | Lead Priya Shah / Redcedar Regional Grocers on FreshPath Lead Record Page: Open - Not Contacted, Regional Chain, 320 weekly cases, 12 stores, Gold, and Task `High-Volume Retailer Lead — call within 1 business day` |
| `21-leads-freshpath-new-retailer-list.png` | `FreshPath New Retailer Leads` list view with 9 fictional Open - Not Contacted and Working - Contacted rows |
| `22-service-intake-dashboard.png` | Dashboard `FreshPath Service & Intake Dashboard` with four live components: open Cases donut, Cold Chain priority chart, Leads by Retailer Segment bar chart totaling 1,705 weekly cases, and High Volume Leads metric of 4 |
| `23-leads-by-retailer-segment-report.png` | `Leads by Retailer Segment` summary report with 10 fictional Leads totaling 1,705 Estimated Weekly Cases |
| `24-case-escalation-rule.png` | Setup Case Escalation Rule `FreshPath Retailer Case Escalation` Active with 2 rule entries |
| `25-cases-high-priority-open-list.png` | `High Priority Open Retailer Cases` list view with Case `00001026` Harbor & Vine Markets New / High / Cold Chain Issue |
| `26-resolve-retailer-case-flow.png` | Resolve Retailer Case Flow modal on Case `00001031` with Closing Outcome `Resolved - Replacement Shipped` and Resolution Summary filled |
| `27-case-closed-via-flow.png` | Case `00001031` Maple Row Market Damaged Yogurt Case Pack Closed on FreshPath Case Record Page with Resolve Retailer Case highlights action |
| `28-case-field-history.png` | Case `00001027` Case History showing Priority Medium to Low |
| `29-por-field-history.png` | POR-00000 Product Order Request History showing Requested Quantity 48 to 53 |
| `30-contact-cold-chain-list-view.png` | `FreshPath Cold Chain Certified Contacts` list view with 7 fictional certified Contacts |
| `31-contact-record-cert-task.png` | Lila Brennan Contact record with Retailer Contact Details and renewal Task due Jan 11 |

## 01 — Retail Store Visits list

![All 15 loaded Retail Store Visits in Salesforce Lightning](01-retail-store-visits-list.png)

Proves custom object deployment, list view configuration, and a successful sample-data load of 15 fictional store visits.

## 02 — Store Visit record

![Retail Store Visit RSV-00013 for Eastgate Corner Market marked Follow-Up Needed](02-store-visit-record.png)

Proves the visit page layout, master-detail Account relationship, Display Compliance Score, and the validation pattern that requires notes when a visit needs follow-up.

## 03 — Follow-up Task Flow

![Active Record-Triggered Flow Retail Store Visit Follow Up Task in Flow Builder](03-flow-builder-followup-task.png)

Proves declarative automation: an active record-triggered Flow that creates a Follow-Up Task when Visit Status is Follow-Up Needed.

## 04 — FreshPath Distribution CRM app and Product Order Requests

![FreshPath Distribution CRM Lightning app showing Product Order Requests](04-freshpath-crm-app-order-requests.png)

Proves Lightning app navigation for a field-sales org, including Product Order Requests with Submitted, Approved, and Draft statuses, plus Reports and Dashboards tabs.

## 05 — Screen Flow: Log Retail Store Visit

![Guided Screen Flow Log Retail Store Visit in Flow Builder](05-screen-flow-log-store-visit.png)

Proves a guided user Flow: Enter Store Visit Details, Create Retail Store Visit, then Visit Logged Confirmation. The Flow is Active.

## 06 — FreshPath Field Snapshot dashboard

![Live Lightning Dashboard FreshPath Field Snapshot](06-freshpath-field-snapshot-dashboard.png)

Proves reports and dashboards. The dashboard description states it uses the logged-in user security context. Visible components are Store Visits by Account, Order Requests by Status, Open Opportunities by Stage, and Retailer Product Assortment.

## 07 — Six Active Flows

![Setup Flows list showing all six Active FreshPath Flows](07-flows-six-active-flows.png)

Proves Flow administration across types:

- Screen Flows: `Log Retail Store Visit`, `Create Product Order Request`
- Record-triggered Flows: `Retail Store Visit Follow Up Task`, `Opportunity Closed Won Onboarding Task`, `Product Order Request Status Automation`
- Scheduled Flow: `Weekly Overdue Store Visit Reminder`

## 08 — Account roll-up and formula fields

![Account Object Manager showing roll-up summary and formula fields](08-account-rollups-fields.png)

Proves Object Manager field design: `Last_Store_Visit_Date__c` as Roll-Up Summary (MAX), `Total_Store_Visits__c` as Roll-Up Summary (COUNT), and `Visit_Engagement_Status__c` as Formula (Text).

## 09 — Store Product Assortments junction

![Store Product Assortments All list view with 26 records](09-store-product-assortments-junction.png)

Proves many-to-many modeling. The All list view shows 26 junction records linking fictional Accounts to FreshPath product lines, with Active, Shelf Facings, and Wholesale Unit Price.

## 10 — Permission Set Group

![Setup Permission Set Groups showing FreshPath_Field_Operations_PSG](10-security-permission-set-groups.png)

Proves security administration with Permission Set Groups. `FreshPath_Field_Operations_PSG` groups FreshPath field operations access, including FreshPath Field Rep.

## 11 — Opportunity Path and sales process

![Opportunity Willow Creek Grocery Summer Produce at Proposal/Price Quote with Path and Guidance for Success](11-opportunity-path-sales-process.png)

Proves Path Assistant and the Opportunity Lightning record page. `Willow Creek Grocery Summer Produce` is at `Proposal/Price Quote`, with the custom highlights panel (`Program Type`, `Target Shelf Date`, `$47,500.00`), Path stages with completed checkmarks, and Guidance for Success.

## 12 — FreshPath Distribution Pipeline list view

![FreshPath Distribution Pipeline list view with 8 fictional Opportunities](12-opportunity-distribution-pipeline-list.png)

Proves the Opportunity list view and sample-data load. `FreshPath Distribution Pipeline` shows 8 fictional Opportunities spanning `Prospecting` through `Negotiation/Review`.

## 13 — Retailer Tier SLA Custom Metadata records

![Setup Custom Metadata Types Retailer Tier SLAs list with Bronze, Gold, and Silver records](13-retailer-tier-sla-mdt-records.png)

Proves Custom Metadata Type deployment from v0.5.0 (Deploy ID `0Afg800000RiW6HCAV`, 128/128 components). Setup → Custom Metadata Types → `Retailer Tier SLAs` lists `Bronze Tier` (`Bronze_Tier`), `Gold Tier` (`Gold_Tier`), and `Silver Tier` (`Silver_Tier`).

## 13b — Gold Tier SLA detail

![Gold Tier Retailer Tier SLA detail with visit cadence, follow-up days, threshold, and cold-chain priority](13b-retailer-tier-sla-gold-detail.png)

Proves the Gold custom metadata record values. The `Gold Tier` detail page shows Distributor Tier `Gold`, Max Days Between Visits `14`, Follow Up Task Days `2`, Large Order Threshold Qty `250`, Cold Chain Priority checked, Protected Component unchecked, and the SLA Summary text.

## 14 — Order Request Tier SLA Escalation Flow

![Active Flow Builder canvas for Order Request Tier SLA Escalation](14-tier-sla-escalation-flow-builder.png)

Proves metadata-driven record-triggered automation. Flow Builder shows `Order Request Tier SLA Escalation - V1` (`Order_Request_Tier_SLA_Escalation`, Active version `301g800001U6a2FAAR`) in Auto-Layout with `Get Account` → `Check Account Has Tier` → `Get Tier SLA` → `Check Exceeds Threshold` → `Create Tier SLA Escalation Task`.

## 15 — Gold Account Dynamic Forms and banners

![Harbor & Vine Markets Gold Account page with Dynamic Actions, Gold Tier Priority banner, and Visit Follow-Up Alert banner](15-account-gold-dynamic-forms-banners.png)

Proves v0.6.0 Dynamic Actions and conditional banners from Deploy ID `0Afg800000RnimjCAB` (130/130 components). Harbor & Vine Markets (Gold) shows `Log Store Visit`, `New Order Request`, `Edit`, `Change Owner`, and `Delete`, the Gold Tier Priority banner, the Visit Follow-Up Alert banner, the start of the Details tab, and the activity timeline.

## 15b — Gold Account Dynamic Forms sections

![Harbor & Vine Markets Details tab with Dynamic Forms sections for profile, tier, and visit engagement](15b-account-gold-dynamic-forms-sections.png)

Proves Dynamic Forms field sections on Harbor & Vine Markets. The scrolled Details tab shows the end of Retailer Account Profile (`FPF-1001`), Distribution & Tier Details (Gold, Southeast, 18 locations, `$250,000.00`), and Store Visit & Assortment Engagement (1 visit, last visit `11/3/2026`, 3 active products, `Follow-Up Due`).

## 16 — Bronze Account conditional visibility

![Copper Kettle Grocers Bronze Account page with Visit Follow-Up Alert banner and Gold banner hidden](16-account-bronze-conditional-visibility.png)

Proves Conditional Component Visibility. Copper Kettle Grocers (Bronze) shows the Visit Follow-Up Alert banner, hides the Gold Tier Priority banner, keeps Dynamic Actions visible, and lists an overdue follow-up Task in the activity timeline.

## 17 — Log Store Visit Flow Quick Action

![Log Store Visit Flow Quick Action modal launched from Harbor & Vine Markets](17-account-log-store-visit-quick-action.png)

Proves the Account Flow Quick Action. `Log Store Visit` launches Screen Flow `Log_Retail_Store_Visit` from Harbor & Vine Markets. The Account input starts at `--None--`.

## 18 — Cold-chain Case record page

![Harbor & Vine Cold Chain Case 00001026 on FreshPath Case Record Page with High priority and Urgent Cold-Chain Quality Review task](18-case-cold-chain-record-page.png)

Proves v0.7.0 Service Cloud Case management from Deploy ID `0Afg800000RsF5lCAF` (149/149 components). FreshPath Distribution CRM Cases tab shows Case `00001026` `Harbor & Vine Cold Chain Temp Excursion - Dairy Pallet` for Harbor & Vine Markets: Status New, Priority High, Issue Category Cold Chain Issue, Cold Chain Temp F `46.5`, Owner Cold Chain Support Queue, and activity timeline Task `Urgent Cold-Chain Quality Review`.

## 19 — FreshPath Retailer Support Cases list view

![FreshPath Retailer Support Cases list view with 3 fictional Cases](19-cases-freshpath-support-list.png)

Proves the Case list view. `FreshPath Retailer Support Cases` shows 3 fictional FreshPath Cases: `00001026` Harbor & Vine Markets High / Cold Chain Issue, `00001027` Cedar Hollow Market Medium / Short Shipment, and `00001028` Copper Kettle Grocers Low / Delivery Delay.

## 20 — High-volume Lead record page

![Priya Shah / Redcedar Regional Grocers Lead on FreshPath Lead Record Page with high-volume intake Task](20-lead-high-volume-record-page.png)

Proves v0.8.0 Lead Management from Deploy ID `0Afg800000RxWFdCAN` (166/166 components). FreshPath Distribution CRM Leads tab shows Lead Priya Shah for Redcedar Regional Grocers on `FreshPath_Lead_Record_Page`: Company Redcedar Regional Grocers, Lead Status Open - Not Contacted, Retailer Segment Regional Chain, Estimated Weekly Cases `320`, Store Count `12`, Preferred Distributor Tier Gold, Details tab, and activity timeline Task `High-Volume Retailer Lead — call within 1 business day`.

## 21 — FreshPath New Retailer Leads list view

![FreshPath New Retailer Leads list view with 9 fictional Lead rows](21-leads-freshpath-new-retailer-list.png)

Proves the Lead list view. `FreshPath New Retailer Leads` shows 9 fictional Open - Not Contacted and Working - Contacted rows with Retailer Segment, Estimated Weekly Cases, Store Count, Cold Chain Required, and Preferred Distributor Tier.

## 22 — FreshPath Service and Intake Dashboard

![FreshPath Service and Intake Dashboard with four live components](22-service-intake-dashboard.png)

Proves v0.9.0 reports and dashboards from Deploy ID `0Afg800000S5u6JCAR` (172/172 components). `FreshPath Service & Intake Dashboard` runs as the logged-in user and shows Open Retailer Cases by Issue Category (donut, 2 cases), Cold Chain Cases by Priority (1 High), Leads by Retailer Segment (bar chart totaling 1,705 weekly cases across 6 groups), and High Volume Leads by Status (metric of 4).

## 23 — Leads by Retailer Segment report

![Leads by Retailer Segment summary report with 10 leads and 1,705 estimated weekly cases](23-leads-by-retailer-segment-report.png)

Proves the Lead intake summary report. `Leads by Retailer Segment` (`00Og800000CE0XXEA1`) groups 10 fictional FreshPath Leads and totals Estimated Weekly Cases at `1,705`.

## 24 — FreshPath Retailer Case Escalation rule

![Setup Case Escalation Rule FreshPath Retailer Case Escalation Active with two rule entries](24-case-escalation-rule.png)

Proves v0.10.0 Case escalation from Deploy ID `0Afg800000SFcb8CAD` (178/178 components). Setup shows `FreshPath Retailer Case Escalation` Active with 2 rule entries: Case Record Type equals Retailer Support Case, Priority equals High, Closed equals False, with Issue Category Cold Chain Issue on entry 1 and not equal to Cold Chain Issue on entry 2.

## 25 — High Priority Open Retailer Cases list view

![High Priority Open Retailer Cases list view with Case 00001026](25-cases-high-priority-open-list.png)

Proves the High Priority open Case list view. `High Priority Open Retailer Cases` (`00Bg800000cXuojEAC`) shows 1 Case: `00001026` Harbor & Vine Cold Chain Temp Excursion - Dairy Pallet, Harbor & Vine Markets, New, High, Cold Chain Issue.

## 26 — Resolve Retailer Case Flow

![Resolve Retailer Case Flow modal on Case 00001031 with Closing Outcome and Resolution Summary](26-resolve-retailer-case-flow.png)

Proves v0.11.0 Case resolution from Deploy ID `0Afg800000SQakTCAT` (180/180 components). Resolve Retailer Case launches on Case `00001031` Maple Row Market Damaged Yogurt Case Pack. Closing Outcome is `Resolved - Replacement Shipped` and Resolution Summary is filled.

## 27 — Case closed through Resolve Retailer Case

![Case 00001031 Closed on FreshPath Case Record Page with Resolve Retailer Case action](27-case-closed-via-flow.png)

Proves the Case close path. Case `00001031` Maple Row Market Damaged Yogurt Case Pack shows Status Closed, Date/Time Closed `12/30/2026, 8:05 AM`, and highlights actions Resolve Retailer Case, Edit, Change Owner, Delete, and Clone. Day 18 live UAT confirmed `Resolution_Summary__c` saved. v0.12.0 adds Resolution Summary to FreshPath Case Record Page Dynamic Forms; capture a new screenshot after the Day 19 deploy.

## 28 — Case field history

![Case 00001027 Case History showing Priority Medium to Low](28-case-field-history.png)

Proves v0.12.0 Case field history from Deploy ID `0Afg800000SYkujCAD` (183/183 components). Case `00001027` Cedar Hollow Short Shipment - Organic Produce Crate shows Case History with Priority changed from Medium to Low on `12/31/2026`.

## 29 — Product Order Request field history

![POR-00000 Product Order Request History showing Requested Quantity 48 to 53](29-por-field-history.png)

Proves v0.12.0 Product Order Request field history from Deploy ID `0Afg800000SYprBCAT` (184/184 components). POR-00000 Product Order Request History shows Requested Quantity changed from 48 to 53 on `12/31/2026`.

## 30 — FreshPath Cold Chain Certified Contacts list view

![FreshPath Cold Chain Certified Contacts list view with 7 fictional Contacts](30-contact-cold-chain-list-view.png)

Proves v0.13.0 Contact list views from Deploy ID `0Afg800000Sbk8bCAB` (198/198 components). `FreshPath Cold Chain Certified Contacts` shows 7 fictional certified Contacts with Account Name, Retailer Contact Role, Phone, Email, Cold Chain Receiving Certified, and Certification Expiration Date.

## 31 — Contact record and cert-expiry Task

![Lila Brennan Contact record with Retailer Contact Details and Renew cold-chain receiving certification Task due Jan 11](31-contact-record-cert-task.png)

Proves v0.13.0 Contact layout, compact layout, and Flow `Contact_Cold_Chain_Cert_Expiry_Task`. Lila Brennan at Harbor & Vine Markets shows Retailer Contact Details, Certification Expiration Date `1/18/2027`, and activity Task `Renew cold-chain receiving certification` due Jan 11.

Use fictional sample data only. Do not upload screenshots that contain real customer, employer, or personal information.
