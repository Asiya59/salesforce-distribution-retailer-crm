# Sample data

All records in this folder are fictional. They were created for Data Loader practice in a Salesforce Developer Edition org.

## Files

- `sample_retail_accounts.csv` — 15 fictional grocery and retail distributor accounts
- `sample_store_visits.csv` — 15 fictional store visits linked by Account External Id
- `account_dataloader_mapping.sdl` — Data Loader field mapping for the account file
- `store_visit_dataloader_mapping.sdl` — Data Loader field mapping for the visit file

`sample_retail_accounts.csv` uses full US state names and `BillingCountry=United States` so it loads on orgs with State and Country/Territory Picklists enabled. The file uses LF line endings so `sf data upsert bulk` can read it without conversion.

## Import order

1. Deploy the Salesforce metadata first so the custom fields and objects exist.
2. Insert `sample_retail_accounts.csv` into Account.
3. Insert `sample_store_visits.csv` into Retail Store Visit.

The visit file uses `Account_External_Id__c` so Data Loader can find the parent Account without Salesforce record Ids.
