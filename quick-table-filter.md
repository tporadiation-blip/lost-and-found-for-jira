# Quick Table Filter for Confluence

## User guide

Turn a pasted spreadsheet range into a searchable table on a Confluence Cloud page. The macro keeps its own snapshot. Changes to the original spreadsheet or another Confluence table do not update it.

1. Edit a page, type `/Quick Table Filter` and select the macro.
2. Try **Use example** in an empty editor or paste cells from a spreadsheet, including the header. You can also paste comma-separated text like this example.

```csv
Project,Stage,Points\nSearch,Ready,8\nDashboard,In review,13
```

3. Check the preview. **Reset** restores the data from when you opened the editor. **Insert / update** adds it to your draft. Publish the page when ready.
4. Search across all columns, choose a column and a value to filter, or click a heading to sort. **Reset filters** restores the full list. Numeric columns show sum and average across all matching rows, ignoring blanks. The summary uses plain decimal numbers up to 1 trillion in magnitude, rounded to six decimal places for display. Ready, Done, Complete, In progress, In review, Blocked and Overdue are examples of highlighted values.
5. To revise the data, edit the page and select the macro’s edit action. Replace the text and check the result before updating.

Use 2–12 columns. **Export CSV** downloads all matching rows in the current order, including rows on other result pages. Browser policies may restrict file downloads. For spreadsheet safety, values starting with formula characters, including negative numbers, are prefixed with an apostrophe. Import as text and review untrusted data before opening it in a spreadsheet. Keep exported files private.

Each macro accepts up to 200 data rows and 24,000 bytes of encoded configuration, whichever comes first. Use unique headers of up to 64 characters and cells of up to 1,500 characters. Each row must have the same number of columns. Blank rows are ignored and surrounding spaces trimmed. Enclose CSV cells containing commas in double quotes. Split larger lists across macros.

## Privacy policy

The app processes pasted content in the browser. It saves only the source text in the macro configuration on the customer's Confluence page through Atlassian Forge. Search terms and filters are temporary. The app does not copy page content to HoP, call external services, set tracking cookies, store user identifiers or operate a separate database. It checks environment and license status from Atlassian. CSV export creates a local file on the reader’s device.

Anyone with access to the page may be able to read all entries. Filtering does not restrict access. Do not enter personal information, credentials or sensitive data. To remove current content, remove the macro and update the page. Prior versions may remain in Confluence history under your organization’s retention settings.

Atlassian manages accounts, trials and billing. Marketplace reports may make customer contact information available to HoP. If you contact support, HoP receives your email address and what you send. For privacy questions or requests about support correspondence, contact support@hop-apps.com.

## Support

Contact support@hop-apps.com with reproduction steps and invented examples only. Do not include internal screenshots or real page data. Report security issues privately to security@hop-apps.com.
