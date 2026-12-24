# Screenshots

Live Salesforce Developer Edition screenshots from the verified FreshPath Foods deploys (`freshpath-dev`). Captures `01` through `10` are from v0.3.0 (Deploy ID `0Afg800000RPCBJCA5`). Captures `11` and `12` are from v0.4.0 (Deploy ID `0Afg800000RW1xWCAT`). Captures `13`, `13b`, and `14` are from v0.5.0 (Deploy ID `0Afg800000RiW6HCAV`, **128/128** components). All records shown are fictional FreshPath Foods sample data.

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

Use fictional sample data only. Do not upload screenshots that contain real customer, employer, or personal information.
