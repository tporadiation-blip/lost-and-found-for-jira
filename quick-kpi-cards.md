# Quick KPI Cards for Jira

Big numbers for your Jira dashboard. One card per JQL query, coloured green, amber or red against your target.

- [User guide](#user-guide)
- [Privacy policy](#privacy-policy)
- [Support](#support)

---

## User guide

### 1. Add the gadget
Open a Jira dashboard and choose **Edit** (or **Add gadget**). Search for **KPI Cards** and add it. It works on both the classic dashboards and the new Jira dashboards.

### 2. Make your cards
The gadget opens in edit mode.

- **Starting points:** search for and choose a project, then click a starting point to add a ready-made card: Open issues, Open bugs, Overdue, Unassigned, Created in the last 7 days, Resolved in the last 7 days, Not updated for 14 days, My open issues. The "last 7 days" cards count a rolling 7-day window up to now; "Resolved" uses the issue's resolution date.
- **Your own cards:** give each card a title and a JQL query. A gadget holds up to 8 cards.
- **Colour:** choose *Lower is better* (for example open bugs) or *Higher is better* (for example issues resolved in the last 7 days), then the whole number where amber and red start. Choose *No colour* to show just the number.
- **Refresh automatically:** every 15 minutes, 30 minutes or hour, or only when the page loads.
- **Large numbers:** bigger cards for a TV or wall screen.

**Check queries** (and saving) asks Jira to read each query and to count it once, so mistakes and queries that are too broad are shown next to the card before anything is saved.

On the classic dashboard press **Save** in the gadget. On the new dashboard the cards update as you type; press Jira's **Save** to keep them.

### 3. Read the dashboard
- Each card shows how many issues match its query, with **On target**, **Watch** or **Off target** next to the number.
- Click a card to open those issues in Jira's issue search.
- **Refresh** under the cards updates the numbers at once.

### 4. Good to know
- **Each person sees their own numbers.** Cards are counted as the person looking at the dashboard, so they only include issues that person may see. Two people can see different numbers on the same dashboard.
- **Queries must be bounded.** Jira does not count queries that search everything, such as `statusCategory != Done` on its own. Add a restriction such as `project = KEY`.
- Counts come from Jira's approximate count service. They are estimates and can briefly lag behind very recent changes.
- **What others can see.** Card titles and queries are saved on the dashboard, so everyone who can see the dashboard can see them (the query appears when pointing at a card), and everyone who can edit it can change them. Keep confidential details out of titles and queries. A query that names a person, such as `assignee = 5b10…`, stores that person's Atlassian account ID in the dashboard.
- **Refresh.** On classic dashboards Jira itself reloads the gadget at the chosen interval. On the new dashboards the gadget refreshes while the page is open. If Jira is busy, the gadget waits as Jira asks and tries once more.
- **License.** If the app's license is not active, the gadget shows a notice instead of numbers.
- The gadget follows your Jira language (English or Japanese) and your light or dark theme.

---

## Privacy policy

_Last updated: 2026-12-01_

**Quick KPI Cards for Jira** ("the app") runs entirely on Atlassian Forge and has no servers of its own.

### What the app stores
Nothing of its own: the app has no database and no storage. The cards you set up (titles, JQL queries, colour settings, refresh choice) are saved by Jira as the gadget's configuration on your dashboard, inside your Atlassian site. They are deleted when the gadget or the dashboard is deleted.

Whatever people type into a title or query is saved as entered (only spaces and line breaks are tidied and very long text is shortened). If a query names a person (for example `assignee = <account ID>`) or a title contains a name, that text is part of the dashboard's configuration and is visible to everyone who can see the dashboard. Please keep confidential or personal details out of titles and queries.

### What the app reads
When the dashboard is shown, the app asks Jira how many issues match each card's query, and when you edit, it asks Jira to check the queries and to list projects for the starting points. This happens in the viewer's browser, as that viewer, through Atlassian's own interfaces, so Jira's permissions apply. The app reads only the number of matching issues, never their contents, and it does not read or store profile data such as names or email addresses.

### What is not collected
No analytics, no tracking, no cookies, no data sent to any server outside Atlassian.

### Permissions the app asks for
- `read:jira-work`: count the issues that match a card's query, check queries, and list projects for the starting points. The app never creates or changes issues; the only thing saved is the gadget's own settings on the dashboard, when someone edits it.

### Contact
Questions about privacy: **support@hop-apps.com**

---

## Support

Email **support@hop-apps.com**. Replies are sent in English or Japanese, usually within two business days (48 hours).

Please include your Jira site address, what you did, and what you expected to happen. If a query is involved, send a shortened example with project keys, names, account IDs and other confidential values replaced. Do not send passwords, API tokens or screenshots of confidential issues.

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
