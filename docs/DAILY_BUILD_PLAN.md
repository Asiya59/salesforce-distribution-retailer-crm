# Build plan

This plan started as a 14-day Developer Edition checklist. v0.3.0 completed the remaining Admin milestones in one portfolio release instead of waiting one day at a time. After each org change, retrieve metadata and commit it.

Suggested retrieve command:

```bash
sf project retrieve start --source-dir force-app --target-org freshpath-dev
git add force-app docs data README.md CHANGELOG.md
git commit -m "Short description of the change"
git push
```

Keep screenshots in `docs/screenshots/` and add a line to `CHANGELOG.md` when a milestone is finished.

## Day 1 — Deploy starter metadata and load sample data

Status: **Completed** in v0.1.0 / v0.1.1

- Authorize the Developer Edition org.
- Deploy `force-app`.
- Assign the Distribution CRM Admin permission set.
- Activate the follow-up flow if it is inactive.
- Import the sample Account CSV, then the sample store visit CSV.
- Confirm 15 Accounts and 15 visits are in the org.

## Day 2 — Opportunity stage validation

Status: **Completed** in v0.2.0

- Validation rule `Require_Target_Shelf_Date_At_Proposal`.

## Day 3 — Screen Flow for logging store visits

Status: **Completed** in v0.2.0

- Screen Flow `Log_Retail_Store_Visit`.

## Day 4 — Reports and executive dashboard

Status: **Completed** in v0.3.0

- Public report folder `FreshPath_Field_Reports` with Store Visits by Account, Product Order Requests by Status, Open Opportunities by Stage, and Retailer Product Assortment.
- Dashboard folder `FreshPath_Dashboards` and `FreshPath_Field_Snapshot` using `LoggedInUser`.

## Day 5 — Role hierarchy and sharing

Status: **Completed** in v0.3.0

- Roles `FreshPath_VP_Field_Sales`, `FreshPath_Regional_Sales_Manager`, and `FreshPath_Field_Sales_Rep`.
- Account sharing rules for Southeast managers and Gold accounts.
- Security model documented in `docs/SECURITY_MODEL.md`.

## Day 6 — Account Lightning record page

Status: **Completed** in v0.3.0

- `FreshPath_Retailer_Account_Page` with highlights, details, related lists, and activity timeline.
- Org default View override for Large form factor.

## Day 7 — Product Order Request layout and validation

Status: **Completed** in v0.2.0 / v0.3.0

- Delivery date validation from v0.2.0.
- Product Order Request page layout, compact layout, list views, positive quantity validation, and `Days_Until_Delivery__c` in v0.3.0.

## Day 8 — Duplicate management

Status: **Completed** in v0.3.0

- Matching rule `Account.FreshPath_Retailer_Matching_Rule` on Name and Billing City.
- Duplicate rule `Account.FreshPath_Retailer_Duplicate_Rule` with Allow, Alert, and Report.

## Day 9 — Email alert or Task reminder

Status: **Completed** in v0.3.0

- Scheduled Flow `Weekly_Overdue_Store_Visit_Reminder` runs Mondays and creates a Weekly Store Visit Check-In Task for Accounts with no visits.

## Day 10 — List views and compact layouts

Status: **Completed** in v0.3.0

- Compact layouts and list views for Product Line, Store Product Assortment, Retail Store Visit, and Product Order Request.

## Day 11 — Path and sales process

Status: **Completed** in v0.4.0

- Sales process `FreshPath_Distribution_Program` with standard stages Prospecting, Qualification, Needs Analysis, Value Proposition, Proposal/Price Quote, Negotiation/Review, Closed Won, and Closed Lost.
- Opportunity record type `Distribution_Program` bound to that sales process, with Program Type values New Store Setup, Seasonal Program, and Restock Agreement.
- Path Assistant enabled, plus `FreshPath_Distribution_Program_Path` with key fields and Guidance for Success on the open and Closed Won stages.
- `FreshPath_Opportunity_Record_Page` with highlights, Path, details, related lists, and activity timeline, plus Opportunity compact layout and `FreshPath_Distribution_Pipeline` list view.
- Fictional `data/sample_opportunities.csv` and `data/opportunity_dataloader_mapping.sdl`.

## Day 12 — Custom Metadata Types and tier-driven SLA automation

Status: **Completed** in v0.5.0. Duplicate management and validation from the original Day 12 checklist remain completed in v0.3.0.

- Custom Metadata Type `Retailer_Tier_SLA__mdt` with Distributor Tier, Max Days Between Visits, Follow Up Task Days, Large Order Threshold Qty, Cold Chain Priority, and SLA Summary.
- Gold, Silver, and Bronze records matching `Account.Distributor_Tier__c`.
- Record-triggered Flow `Order_Request_Tier_SLA_Escalation` that creates a Tier SLA Escalation Review Task when a Submitted Product Order Request meets the Account tier large-order threshold.
- Custom Metadata Type access on the five FreshPath permission sets.
- Day 12 UAT cases UAT-96 through UAT-100.

## Day 13 — Account Dynamic Forms, Conditional Visibility, and Flow Quick Actions

Status: **Completed** in v0.6.0

- Account Flow Quick Actions `Log_Store_Visit` and `New_Product_Order_Request` that launch the existing Screen Flows.
- `FreshPath_Retailer_Account_Page` upgraded to Dynamic Forms with sections Retailer Account Profile, Distribution & Tier Details, and Store Visit & Assortment Engagement.
- Conditional Gold Tier Priority Banner and Visit Follow-Up Alert Banner on the Account record page.
- Dynamic Actions on the highlights panel: Log Store Visit, New Order Request, Edit, Change Owner, and Delete.
- Day 13 UAT cases UAT-101 through UAT-105.
- Live deploy ID `0Afg800000RnimjCAB` (**130/130 components**, 0 errors, Dec 25, 2026) and screenshots `15`, `15b`, `16`, and `17`.

## Day 14 — Service Cloud retailer support Case management

Status: **Completed** in v0.7.0. Earlier Day 14 release-notes polish from v0.3.0 remains in place, and later releases through v0.6.0 stay documented.

- Case support process `FreshPath_Retailer_Support` with New (default), Working, Escalated, and Closed.
- Case record type `Retailer_Support_Case` with Issue Category values for cold chain, delivery, shipment, damage, billing, and merchandising.
- Case fields `Issue_Category__c`, `Affected_Order_Request__c`, `Cold_Chain_Temp_F__c`, and `Resolution_Summary__c`.
- Queues `Cold_Chain_Support_Queue` and `Retailer_Orders_Support_Queue`, plus active assignment rule `FreshPath Retailer Case Routing`.
- Validation rules `Require_Temp_For_Cold_Chain_Case` and `Require_Resolution_Summary_On_Close`.
- Record-triggered Flow `Case_Cold_Chain_Urgent_Escalation`.
- Case layout, compact layout, list views, Lightning record page, and Cases tab on FreshPath Distribution CRM.
- Case object, record type, and field access on the five FreshPath permission sets.
- Fictional `data/sample_cases.csv` and `data/case_dataloader_mapping.sdl`.
- Day 14 UAT cases UAT-106 through UAT-111.
- Live deploy ID `0Afg800000RsF5lCAF` (**149/149 components**, 0 errors, Dec 26, 2026) and screenshots `18` and `19`.

## Day 15 — Lead Management and New Retailer Intake

Status: **Completed** in v0.8.0. Live deploy ID `0Afg800000RxWFdCAN` (**166/166 components**, 0 errors, Dec 27, 2026) and screenshots `20` and `21`.

- Lead custom fields `Retailer_Segment__c`, `Estimated_Weekly_Cases__c`, `Store_Count__c`, `Cold_Chain_Required__c`, and `Preferred_Distributor_Tier__c`.
- Field history tracking on Lead Status, Retailer Segment, and Estimated Weekly Cases.
- Queue `New_Retailer_Leads_Queue` and active assignment rule `FreshPath Lead Routing`.
- Validation rule `Require_Weekly_Cases_When_Qualified`.
- Record-triggered Flow `Lead_High_Volume_Intake_Task`.
- Lead layout, compact layout, list views, Lightning record page, and Leads tab on FreshPath Distribution CRM.
- Lead object and field access on the five FreshPath permission sets.
- Fictional `data/sample_leads.csv` and `data/lead_dataloader_mapping.sdl`.
- Lead conversion field mapping documented as a manual Setup step.
- Day 15 UAT cases UAT-112 through UAT-119.
- Live deploy ID `0Afg800000RxWFdCAN` (**166/166 components**, 0 errors, Dec 27, 2026) and screenshots `20` and `21`.

## Day 16 — Service and Lead Intake Reporting

Status: **Completed in v0.9.0**. Live deploy ID `0Afg800000S5u6JCAR` (**172/172 components**, 0 errors, Dec 28, 2026).

- Public report folder `FreshPath_Service_Reports` with the same Public / ReadWrite pattern as `FreshPath_Field_Reports`.
- Summary report `Open_Retailer_Cases_by_Issue_Category` (`CaseList`, open Cases, grouped by Issue Category).
- Summary report `Cold_Chain_Cases_by_Priority` (`CaseList`, Cold Chain Issue, grouped by Priority, Cold Chain Temp F column).
- Summary report `Leads_by_Retailer_Segment` (`LeadList`, grouped by Retailer Segment, Sum of Estimated Weekly Cases).
- Summary report `High_Volume_Leads_by_Status` (`LeadList`, Estimated Weekly Cases 200 or more, grouped by Status).
- Dashboard `FreshPath_Service_Intake_Dashboard` in `FreshPath_Dashboards`, `LoggedInUser`, title FreshPath Service & Intake Dashboard, with four components.
- Existing report and dashboard access is unchanged; no new permission set metadata.
- Day 16 UAT cases UAT-120 through UAT-124.
- Live deploy ID `0Afg800000S5u6JCAR` (**172/172 components**, 0 errors, Dec 28, 2026). UAT-120 through UAT-124 PASS. Screenshots `22` and `23` verify the dashboard and the Leads by Retailer Segment report.

## Day 17 — Case Escalation Rules and Support Email Templates

Status: **Completed in v0.10.0**. Live deploy ID `0Afg800000SFcb8CAD` (**178/178 components**, 0 errors, Dec 29, 2026).

- Classic email template folder `FreshPath_Support_Templates` with Public / ReadOnly access.
- Text templates `FreshPath_Case_Escalation_Notice` and `FreshPath_Case_Received_Acknowledgment`, both available for use.
- Active Case escalation rule `FreshPath Retailer Case Escalation`. No earlier escalation rule was present in this repository.
- Entry 1: open High Priority Cold Chain Issue Retailer Support Cases escalate after 2 business hours on Default business hours, start at Case creation, and reassign to `Cold_Chain_Support_Queue` with the escalation notice template.
- Entry 2: other open High Priority Retailer Support Cases escalate after 8 hours on Default business hours and reassign to `Retailer_Orders_Support_Queue`.
- Escalation metadata does not use notify-to usernames or other user-specific fields.
- Case list view `High Priority Open Retailer Cases` filtered to Priority High and open Cases (`CASES.CLOSED` equals 0), plus read-only Escalated on the Case layout.
- Day 17 UAT cases UAT-125 through UAT-130.
- Live deploy ID `0Afg800000SFcb8CAD` (**178/178 components**, 0 errors, Dec 29, 2026). UAT-125 through UAT-129 PASS. UAT-130 timer pass was not run. Screenshots `24` and `25` verify the escalation rule and the High Priority Open Retailer Cases list view.

## Day 18 — Retailer Case Resolution Screen Flow and Quick Action

Status: **Completed in v0.11.0**. Live deploy ID `0Afg800000SQakTCAT` (**180/180 components**, 0 errors, Dec 30, 2026).

- Active Screen Flow `Resolve_Retailer_Case` with input `recordId`. Screens collect required Closing Outcome and Resolution Summary, then set Status Closed and write `Resolution_Summary__c`.
- Fault path and Case Not Found path show a friendly Case Resolution Error screen.
- Case Flow Quick Action `Case.Resolve_Retailer_Case` labeled Resolve Retailer Case.
- Dynamic Actions on `FreshPath_Case_Record_Page` and matching actions on `FreshPath Retailer Support Layout`.
- Flow access for `Resolve_Retailer_Case` on the admin, operations, and field-rep permission sets. Executive read-only stays without close access.
- Day 18 UAT cases UAT-131 through UAT-135.
- Live deploy ID `0Afg800000SQakTCAT` (**180/180 components**, 0 errors, Dec 30, 2026). Flow `Resolve_Retailer_Case` is Active (version 2). Quick Action `Resolve Retailer Case` is on FreshPath Case Record Page and FreshPath Retailer Support Layout.
- UAT-131, UAT-132, and UAT-134 PASS. Case `00001031` Maple Row Market Damaged Yogurt Case Pack closed through the Flow. Close without Resolution Summary is blocked. UAT-133 is Not run - requires verified Org-Wide Email Address. UAT-135 fault path was not part of this pass.
- Screenshots `26` and `27` verify the Flow modal and the Closed Case.
- Known follow-up: `Resolution_Summary__c` is not yet visible on the Case record page or layout. The Flow saves the value correctly.

### Manual Setup follow-up — Case auto-response rule

Case auto-response rule metadata is not in this repository. Metadata API requires `senderEmail`, fictional From addresses are rejected, and the Developer Edition org has no verified Organization-Wide Email Address. Do not commit a personal email.

After a verified Organization-Wide Email Address exists:

1. Open Setup > Organization-Wide Addresses and confirm a verified address.
2. Open Setup > Auto-Response Rules and create Case rule `FreshPath Retailer Case Acknowledgment`.
3. Add an entry for Case Record Type equals Retailer Support Case.
4. Set the email template to FreshPath Case Received Acknowledgment.
5. Set the From address to the verified Organization-Wide Email Address. Sender name can be FreshPath Foods Support.
6. Activate the rule. Only one Case auto-response rule can be Active.

UAT-133 stays **Not run - requires verified Org-Wide Email Address** until that Setup step is complete.

## Next verification

- Day 18 live deploy ID `0Afg800000SQakTCAT` is recorded. UAT-131, UAT-132, and UAT-134 PASS. Screenshots `26` and `27` are in `docs/screenshots/`. UAT-133 is Not run - requires verified Org-Wide Email Address. UAT-135 fault path was not part of this pass. Known follow-up: add `Resolution_Summary__c` to the Case record page and FreshPath Retailer Support Layout.

- Day 17 live deploy ID `0Afg800000SFcb8CAD` is recorded. UAT-125 through UAT-129 PASS. Screenshots `24` and `25` are in `docs/screenshots/`. UAT-130 timer pass was not run.
- Day 16 live deploy ID `0Afg800000S5u6JCAR` is recorded. UAT-120 through UAT-124 PASS. Screenshots `22` and `23` are in `docs/screenshots/`.
- Day 15 live deploy ID `0Afg800000RxWFdCAN` is recorded. UAT-112, UAT-113, UAT-114, UAT-115, UAT-116, UAT-117, and UAT-119 PASS. Screenshots `20` and `21` are in `docs/screenshots/`. UAT-118 FLS review is still pending.
- Sample Lead bulk load does not apply assignment rules; imported Leads stay with the loading user.
- Day 14 live UAT UAT-106 through UAT-111 is recorded as PASS in `docs/UAT_TEST_CASES.md`.
- Day 13 live read-only UAT is recorded in `docs/UAT_TEST_CASES.md`. Remaining optional checks: hide the Visit Follow-Up Alert banner after a visit in the last 30 days, and submit the Flow Quick Actions if a later pass is allowed to create records.
- Earlier cases in `docs/UAT_TEST_CASES.md` and `docs/UAT_TEST_PLAN.md` remain available for a full regression pass.
- Log defects under `docs/` if a later live org pass finds any.
