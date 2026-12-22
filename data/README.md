# Sample data

All records in this folder are fictional. They were created for Data Loader practice in a Salesforce Developer Edition org.

## Files

- `sample_retail_accounts.csv` — 15 fictional grocery and retail distributor accounts
- `sample_store_visits.csv` — 15 fictional store visits linked by Account External Id
- `sample_order_requests.csv` — 6 fictional FreshPath Foods product order requests linked by Account External Id (`FPF-1001` through `FPF-1015`)
- `account_dataloader_mapping.sdl` — Data Loader field mapping for the account file
- `store_visit_dataloader_mapping.sdl` — Data Loader field mapping for the visit file
- `order_request_dataloader_mapping.sdl` — Data Loader field mapping for the order request file

`sample_retail_accounts.csv` uses full US state names and `BillingCountry=United States` so it loads on orgs with State and Country/Territory Picklists enabled. The CSV files use LF line endings so `sf data upsert bulk` can read them without conversion.

`sample_order_requests.csv` uses the Product Order Request field API names `Product_Category__c`, `Requested_Quantity__c`, `Requested_Delivery_Date__c`, `Request_Status__c`, and `Notes__c`. Submitted and Approved rows include a Requested Delivery Date so they pass `Require_Delivery_Date_When_Submitted`. Draft rows can leave that date blank.

## Import order

1. Deploy the Salesforce metadata first so the custom fields and objects exist.
2. Insert `sample_retail_accounts.csv` into Account.
3. Insert `sample_store_visits.csv` into Retail Store Visit.
4. Insert `sample_order_requests.csv` into Product Order Request.

The visit and order request files use `Account_External_Id__c` so Data Loader can find the parent Account without Salesforce record Ids.
