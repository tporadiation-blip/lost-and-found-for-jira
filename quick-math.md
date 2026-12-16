# Quick Math for Confluence

## User guide

1. Edit a Confluence Cloud page. Type `/Quick Math` and select the macro.
2. Choose a template or enter one equation, such as `E=mc^2`. Omit dollar signs. Selecting a template replaces the input. Use **Undo template** to restore it.
3. Review the preview. Select **Insert / update**, then save the page according to your usual workflow.
4. To revise the equation, edit the page and reopen the macro configuration.

Quick Math supports a subset of KaTeX expressions up to 1,500 characters. If insertion is unavailable, check braces and commands. External images, links and custom definitions are restricted.

The equation is stored in the page's macro configuration and may appear in page history. Anyone who can read the page may see the formula. Do not enter personal information, credentials or secrets. The macro does not send formulas to a separate rendering service.

## Privacy policy

Quick Math uses Atlassian Forge. The browser renders your formula using KaTeX, including locally bundled fonts. When you insert or update the macro, Confluence stores the formula as part of the page's macro settings. A saved formula is visible to readers of the page and may be retained in its history. Use your organization's Confluence controls to manage access, revisions and deletion. Ask your Confluence administrator about retention of earlier versions.

The app reads its configuration and checks the environment and license status provided by Forge. It does not request permission to read other pages or user directories. It has no separate operator database, external rendering service, analytics service or tracking cookies. Template undo history is held in memory while editing. Quick Math does not send formula text to HoP.

Atlassian handles Marketplace accounts, trials and billing. Marketplace reports may make customer contact details available to HoP. If you contact support, your email address and the information you send are available to the support team. For questions about that information, email support@hop-apps.com.

## Support

For help, email support@hop-apps.com. Include the steps you took and a short example using invented values. Keep private formulas, personal information, credentials and internal screenshots out of support messages.

Send security reports privately to security@hop-apps.com.
