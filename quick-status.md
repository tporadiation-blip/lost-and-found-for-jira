# Quick Status for Confluence

Status labels that anyone who can edit the page can change with one click, right on the published page.

- [User guide](#user-guide)
- [Privacy policy](#privacy-policy)
- [Support](#support)

---

## User guide

### 1. Add a status label
Edit a Confluence page or blog post, type **/Quick Status** and choose **Quick Status**. You can put it anywhere text goes: in a sentence, in a table cell, in a heading.

### 2. Choose the options
The settings open when the label is inserted (later: select the label in the editor and choose the edit button).

- **Start from:** a ready-made set (To do / In progress / Done; Draft / In review / Approved / Rejected; Not started / On track / At risk / Off track / Complete; Open / Decided / Parked). Press **Use these** to replace the current options with the set.
- **Options:** up to 8, each with a name (up to 30 characters) and a colour. Move them up or down, add or remove them.
- **Default:** the option shown until someone picks a status.
- The preview shows the labels as they will look. Press **Save**, then publish the page.

### 3. Change the status
On the published page, click the label and choose a status. It is saved at once, without opening the editor and without creating a new page version. The keyboard works too: Tab to the label, Enter to open, the arrow keys to move, Enter to choose, Escape to close.

Hover over the label to see when it was last changed.

### 4. Good to know
- **Who can change it.** Everyone who can view the page sees the status. Only people who can edit the page can change it; Confluence decides this. If someone else tries, the label goes back and a short notice explains why.
- **Each label is separate.** A page can have many labels (for example one per table row); each keeps its own status.
- **Renaming is safe.** Renaming an option or changing its colour keeps every status that uses it. If an option is removed, labels that used it show the default.
- **Two people at once.** If someone else changed the same label a moment before you, your change is not saved; the label shows their choice with a notice, and you can choose again.
- **Drafts.** The status can be changed once the page has been published.
- **What others can see.** The option names are saved in the page, so everyone who can see the page can see them. Keep confidential details out of them.
- **License.** If the app's license is not active, the label is shown but cannot be changed, with a notice.
- The label follows your Confluence language (English or Japanese) and your light or dark theme.

---

## Privacy policy

_Last updated: 2026-12-16_

**Quick Status for Confluence** ("the app") runs entirely on Atlassian Forge and has no servers of its own.

### What the app stores
Nothing in storage of its own: the app has no database and no Forge storage.

- **The options** (names and colours) and the default are saved by Confluence as the macro's settings, inside the page.
- **The chosen status** of each label is saved by Confluence as a content property of the page (a small piece of data attached to the page), named after the label. It holds only which option was chosen and when. Confluence itself also records which account made each change to a content property, as it does for any change; the app does not read, show or keep that information.

Both stay in your Atlassian site and are deleted with the page. If a label is removed from a page, its small saved status stays attached to the page until the page is deleted.

Whatever people type as option names is saved as entered (control characters are removed and names are limited to 30 characters). Please keep confidential or personal details out of them.

### What the app reads
When a page is shown, the app reads the saved status of each label on it. When someone chooses a status, it saves it. This happens in the viewer's browser, as that viewer, through Atlassian's own interfaces, so Confluence's permissions apply: only people who can see the page can read the status, and only people who can edit the page can change it.

### What is not collected
No analytics, no tracking, no cookies, no data sent to any server outside Atlassian.

### Permissions the app asks for
- `read:page:confluence`, `read:blogpost:confluence`: read the saved statuses of the labels on a page or blog post.
- `write:page:confluence`, `write:blogpost:confluence`: save a status that the viewer chose. The app writes only its own content properties (named `quick-status-…`); it never changes the page's text, title or other content.

### Contact
Questions about privacy: **support@hop-apps.com**

---

## Support

Email **support@hop-apps.com**. Replies are sent in English or Japanese, usually within two business days (48 hours).

Please include your Confluence site address, what you did, and what you expected to happen. Do not send passwords, API tokens or screenshots of confidential pages.

### Service level agreement

| | |
|---|---|
| Support email | **support@hop-apps.com** |
| Security issues | **security@hop-apps.com** (we acknowledge security reports within 48 hours) |
| Support hours | Monday to Friday, 10:00–18:00 Japan time (JST, UTC+9), excluding Japanese public holidays and December 29 – January 3 |
| Target first response | Within 48 hours (2 business days) |
| Languages | English and Japanese |

The app runs on Atlassian Forge, so its availability follows the Atlassian Cloud platform. There is no separate uptime guarantee.

Provided by HoP, remix Nihonbashi 6F, 2-16-4 Nihonbashi, Chuo-ku, Tokyo 103-0027, Japan.
