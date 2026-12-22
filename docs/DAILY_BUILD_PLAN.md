# 14-day build plan

This plan is for a free Salesforce Developer Edition org. Each day is a small Admin change. After the change works, retrieve it with Salesforce CLI and commit it to GitHub.

Suggested retrieve command after each day:

```bash
sf project retrieve start --source-dir force-app --target-org freshpath-dev
git add force-app docs
git commit -m "Day N: short description of the change"
git push
```

Keep screenshots in `docs/screenshots/` and add a line to `CHANGELOG.md` when a day is finished.

## Day 1 — Deploy starter metadata and load sample data

- Authorize the Developer Edition org.
- Deploy `force-app`.
- Assign the Distribution CRM Admin permission set.
- Activate the follow-up flow if it is inactive.
- Import the sample Account CSV, then the sample store visit CSV.
- Confirm 15 Accounts and 15 visits are in the org.

## Day 2 — Opportunity stage validation

- Add a validation rule on Opportunity that requires Target Shelf Date when Stage is Proposal/Price Quote or later.
- Test a blocked save and a successful save.
- Retrieve and commit the new validation rule.

## Day 3 — Screen Flow for logging store visits

- Build a Screen Flow that lets a Field Sales user pick an Account, enter visit date, status, score, and notes, then create a Retail Store Visit.
- Add the flow to the Retail Store Visit tab or a Lightning record page.
- Retrieve and commit the flow.

## Day 4 — Reports and executive dashboard

- Create reports for Accounts by region and tier, visits by status, and open follow-up Tasks.
- Build a dashboard named FreshPath Field Snapshot.
- Retrieve the reports, report types if needed, and dashboard.

## Day 5 — Role hierarchy and sharing

- Create roles for Sales Director, Southeast Manager, and Field Sales Rep.
- Set Account organization-wide default to Private if it is not already.
- Add a sharing rule that gives regional managers read access to Accounts in their region.
- Document the sharing model in `docs/ARCHITECTURE.md`.

## Day 6 — Account Lightning record page

- Create a Lightning record page for Account with the distributor fields, related visits, and related order requests.
- Activate the page for the Sales app.
- Retrieve the FlexiPage metadata.

## Day 7 — Product Order Request layout and validation

- Build a clean page layout for Product Order Request.
- Add a validation rule that requires Requested Delivery Date when status is Submitted or Approved.
- Retrieve the layout and validation rule.

## Day 8 — Duplicate management

- Create a matching rule and duplicate rule for Account Name plus Billing City.
- Test with a duplicate of a sample fictional account.
- Retrieve the duplicate and matching rules.

## Day 9 — Email alert or Task reminder

- Add a simple reminder process for follow-up Tasks due today. A scheduled flow is a good fit.
- Test with one Task due today.
- Retrieve the flow.

## Day 10 — List views and compact layouts

- Add Account list views for Gold accounts and each distribution region.
- Create a compact layout for Retail Store Visit that shows Account, Visit Date, and Visit Status.
- Retrieve the list views and compact layout.

## Day 11 — Path and sales process

- Create an Opportunity sales process for distribution programs.
- Add a Path on Opportunity using the standard stages.
- Retrieve the Path Assistant and sales process metadata if available in the org.

## Day 12 — Data quality cleanup

- Add a report for Accounts missing Distribution Region or External Id.
- Fix any sample records that fail the new checks.
- Save the report in a FreshPath Admin folder.

## Day 13 — UAT pass and defect log

- Run every case in `docs/UAT_TEST_CASES.md`.
- Log any defects in a short markdown file under `docs/`.
- Fix the defects, retest, and commit the results.

## Day 14 — Release notes and portfolio polish

- Update `README.md` with screenshots from the org.
- Update `CHANGELOG.md` with the two-week changes.
- Confirm a recruiter can follow the README, deploy steps, and UAT notes without extra explanation.
