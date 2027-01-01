# Sample data

All records in this folder are fictional. They were created for Data Loader practice in a Salesforce Developer Edition org.

## Files

- `sample_retail_accounts.csv` — 15 fictional grocery and retail distributor accounts
- `sample_store_visits.csv` — 15 fictional store visits linked by Account External Id
- `sample_order_requests.csv` — 6 fictional FreshPath Foods product order requests linked by Account External Id (`FPF-1001` through `FPF-1015`)
- `product_lines.csv` — 10 fictional FreshPath Foods product lines
- `store_product_assortments.csv` — 26 fictional junction rows. CSV headers use `Account__r.External_Id__c` and `Product_Line__r.External_Id__c` so `sf data upsert bulk` can resolve parent Accounts (`FPF-1001` through `FPF-1015`) and Product Lines (`FPF-PL-3001` through `FPF-PL-3010`)
- `sample_opportunities.csv` — 8 fictional FreshPath Foods distribution opportunities linked by `Account.External_Id__c` (`FPF-1001` through `FPF-1015`)
- `sample_cases.csv` — 6 fictional FreshPath Foods retailer support Cases linked by `Account.External_Id__c` for Harbor & Vine Markets, Blue Heron Fresh Mart, Copper Kettle Grocers, and Cedar Hollow Market
- `sample_leads.csv` — 8 fictional FreshPath Foods new-retailer Leads with `example.com` emails and a mix of Estimated Weekly Cases above and below 200
- `sample_contacts.csv` — 12 fictional FreshPath Foods retailer Contacts linked by `Account.External_Id__c` (`FPF-1001` through `FPF-1014`) with `example.com` emails
- `account_dataloader_mapping.sdl` — Data Loader field mapping for the account file
- `store_visit_dataloader_mapping.sdl` — Data Loader field mapping for the visit file
- `order_request_dataloader_mapping.sdl` — Data Loader field mapping for the order request file
- `product_line_dataloader_mapping.sdl` — Data Loader field mapping for the product line file
- `store_product_assortment_dataloader_mapping.sdl` — Data Loader field mapping for the assortment file, using CSV headers `Account__r.External_Id__c` and `Product_Line__r.External_Id__c`
- `opportunity_dataloader_mapping.sdl` — Data Loader field mapping for the opportunity file, using CSV header `Account.External_Id__c`
- `case_dataloader_mapping.sdl` — Data Loader field mapping for the Case file, using CSV header `Account.External_Id__c`
- `lead_dataloader_mapping.sdl` — Data Loader field mapping for the Lead file
- `contact_dataloader_mapping.sdl` — Data Loader field mapping for the Contact file, using CSV header `Account.External_Id__c`

`sample_retail_accounts.csv` uses full US state names and `BillingCountry=United States` so it loads on orgs with State and Country/Territory Picklists enabled. The CSV files use LF line endings so `sf data upsert bulk` can read them without conversion.

`sample_order_requests.csv` uses the Product Order Request field API names `Product_Category__c`, `Requested_Quantity__c`, `Requested_Delivery_Date__c`, `Request_Status__c`, and `Notes__c`. Submitted and Approved rows include a Requested Delivery Date so they pass `Require_Delivery_Date_When_Submitted`. Draft rows can leave that date blank. Every sample order request has a Requested Quantity greater than 0 so the rows also pass `Require_Positive_Quantity`.

`product_lines.csv` uses Category values Dairy & Cheese, Fresh Produce, Deli & Prepared, Beverages, Bakery, and Plant-Based. `store_product_assortments.csv` keeps Active rows at Wholesale Unit Price greater than 0 and Shelf Facings of at least 1 so they pass `Active_Assortment_Price_Facings`.

`sample_opportunities.csv` uses Opportunity field API names `StageName`, `CloseDate`, `Amount`, `Program_Type__c`, `Estimated_Weekly_Volume__c`, and `Target_Shelf_Date__c`. Program Type values are New Store Setup, Seasonal Program, and Restock Agreement. Close Dates are in 2027. Rows in Proposal/Price Quote, Negotiation/Review, and Closed Won include a Target Shelf Date so they pass `Require_Target_Shelf_Date_At_Proposal`. After import, set Record Type to Distribution Program so the FreshPath Distribution Program Path appears on those records.

`sample_cases.csv` uses Case field API names `Status`, `Origin`, `Priority`, `Issue_Category__c`, `Cold_Chain_Temp_F__c`, `Description`, `Resolution_Summary__c`, and `RecordType.DeveloperName`. Status values are New, Working, Escalated, and Closed. The Cold Chain Issue row includes Cold Chain Temp F so it passes `Require_Temp_For_Cold_Chain_Case`. The Closed row includes Resolution Summary so it passes `Require_Resolution_Summary_On_Close`. Enable assignment rules on insert so `FreshPath Retailer Case Routing` can assign queue-owned Cases.

`sample_leads.csv` uses Lead field API names `Retailer_Segment__c`, `Estimated_Weekly_Cases__c`, `Store_Count__c`, `Cold_Chain_Required__c`, and `Preferred_Distributor_Tier__c`. Status values are Open - Not Contacted, Working - Contacted, and Closed - Not Converted. Working - Contacted rows include Estimated Weekly Cases so they pass `Require_Weekly_Cases_When_Qualified`. Closed - Converted is omitted because Data Loader insert cannot create converted Leads. Enable assignment rules on insert so `FreshPath Lead Routing` can assign queue-owned Leads. The Dec 27, 2026 live load used `sf data import bulk` and inserted 8 Leads with 0 failed. Bulk load does not apply assignment rules, so those records stay with the loading user.

`sample_contacts.csv` uses Contact field API names `Retailer_Contact_Role__c`, `Preferred_Contact_Method__c`, `Primary_Store_Contact__c`, `Cold_Chain_Receiving_Certified__c`, and `Certification_Expiration_Date__c`. Role values are Store Manager, Category Buyer, Receiving Lead, Accounts Payable, and Owner/Executive. Preferred Contact Method values are Email, Phone, and Mobile. Email-preferred rows include Email so they pass `Require_Email_When_Preferred_Email`. Certified rows include Certification Expiration Date so they pass `Require_Cert_Expiration_When_Certified`. Receiving Lead rows include Phone or MobilePhone so they pass `Receiving_Lead_Requires_Phone`. Certified rows with expiration dates in January 2027 can create `Renew cold-chain receiving certification` Tasks when Flow `Contact_Cold_Chain_Cert_Expiry_Task` is Active and the load date is within 30 days of those expiration dates.

## Import order

1. Deploy the Salesforce metadata first so the custom fields and objects exist.
2. Insert `sample_retail_accounts.csv` into Account.
3. Insert `sample_store_visits.csv` into Retail Store Visit.
4. Insert `sample_order_requests.csv` into Product Order Request.
5. Insert `product_lines.csv` into Product Line.
6. Insert `store_product_assortments.csv` into Store Product Assortment.
7. Insert `sample_opportunities.csv` into Opportunity.
8. Insert `sample_cases.csv` into Case.
9. Insert `sample_leads.csv` into Lead.
10. Insert `sample_contacts.csv` into Contact.

The visit and order request files use `Account_External_Id__c` so Data Loader can find the parent Account without Salesforce record Ids. The assortment file uses Bulk API relationship headers `Account__r.External_Id__c` and `Product_Line__r.External_Id__c`. The opportunity, Case, and Contact files use `Account.External_Id__c` for the same parent lookup.
