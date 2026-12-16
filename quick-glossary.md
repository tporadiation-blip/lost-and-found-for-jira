# Quick Glossary for Confluence

## User guide

Build a searchable glossary on a Confluence Cloud page. Readers can browse initials, search definitions and narrow the list to one category. Each glossary is independent.

1. Edit a page, type `/Quick Glossary` and select the macro.
2. Try **Use example** in an empty editor or paste cells from a spreadsheet, including the header. You can also paste comma-separated text like this example.

```csv
Term,Definition,Category\nAPI,A contract for requests and responses,Engineering\nBacklog,Work waiting for prioritization,Product
```

3. Check the preview. **Reset** restores the data from when you opened the editor. **Insert / update** adds it to your draft. Publish the page when ready.
4. Search across terms, definitions and categories. Combine an initial with a category, or use **Reset filters** to return to the full list.
5. To revise the data, edit the page and select the macro’s edit action. Replace the text and check the result before updating.

Enter a term, its definition and optionally a category, in that order. Term names must be unique after trimming, case conversion and Unicode normalization.

Each macro accepts up to 200 data rows and 24,000 bytes of encoded configuration, whichever comes first. Use unique headers of up to 64 characters and cells of up to 1,500 characters. Each row must have the same number of columns. Blank rows are ignored and surrounding spaces trimmed. Enclose CSV cells containing commas in double quotes. Split larger lists across macros.

## Privacy policy

The app processes pasted content in the browser. It saves only the source text in the macro configuration on the customer's Confluence page through Atlassian Forge. Search terms and filters are temporary. The app does not copy page content to HoP, call external services, set tracking cookies, store user identifiers or operate a separate database. It checks environment and license status from Atlassian. 

Anyone with access to the page may be able to read all entries. Filtering does not restrict access. Do not enter personal information, credentials or sensitive data. To remove current content, remove the macro and update the page. Prior versions may remain in Confluence history under your organization’s retention settings.

Atlassian manages accounts, trials and billing. Marketplace reports may make customer contact information available to HoP. If you contact support, HoP receives your email address and what you send. For privacy questions or requests about support correspondence, contact support@hop-apps.com.

## Support

Contact support@hop-apps.com with reproduction steps and invented examples only. Do not include internal screenshots or real page data. Report security issues privately to security@hop-apps.com.
