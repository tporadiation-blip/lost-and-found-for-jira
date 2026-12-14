# Quick Trend Chart for Jira

See whether work piles up or gets done: created vs resolved issues for any JQL query, by day, week or month.

- [User guide](#user-guide)
- [Privacy policy](#privacy-policy)
- [Support](#support)

---

## User guide

### 1. Add the gadget
Open a Jira dashboard and choose **Edit** (or **Add gadget**). Search for **Trend Chart** and add it. It works on both the classic dashboards and the new Jira dashboards.

### 2. Choose what to chart
The gadget opens in edit mode.

- **JQL query:** which issues to chart, for example `project = KEY AND issuetype = Bug`. To start quickly, search for and choose a project, then press **Use this project**. Any ORDER BY part of the query is ignored.
- **Group by:** day, week (weeks start on Monday) or month, and **How many** periods to show.
- **Cumulative totals:** show running totals from the first period instead of the number for each period.
- **Refresh automatically:** every 15 minutes, 30 minutes or hour, or only when the page loads.
- **Title:** optional, shown above the chart.

**Check query** (and saving) asks Jira to read the query and to count it once, so mistakes and queries that are too broad are shown before anything is saved.

On the classic dashboard press **Save** in the gadget. On the new dashboard the chart updates as you type; press Jira's **Save** to keep it.

### 3. Read the chart
- **Created** is the red dashed line with square points; **Resolved** is the green solid line with round points.
- Above the chart are the totals for the whole time range and the **net change** (created minus resolved): red when more issues were created than resolved, green when more were resolved.
- The last period is the current one, still in progress ("so far").
- Point at a period to see its numbers. Click a square or a round point to open exactly those issues in Jira's issue search.
- **Show as table** lists the same numbers. Each number is a link to its issues, which also works with the keyboard and screen readers.

### 4. Good to know
- **Each person sees their own numbers.** Counts are made as the person looking at the dashboard, so they only include issues that person may see.
- **Dates follow your Jira time zone,** shown under the chart. A period such as a week runs from its first day at midnight to the next period's first day.
- **Queries must be bounded.** Jira does not count queries that search everything. Add a restriction such as `project = KEY`.
- Counts come from Jira's approximate count service. They are estimates and can briefly lag behind very recent changes.
- If a period cannot be counted, the line is broken there, running totals stop, and the affected total is marked with "+" because the real number may be higher.
- **What others can see.** The title and query are saved on the dashboard, so everyone who can see the dashboard can see them, and everyone who can edit it can change them. Keep confidential details out of them.
- **License.** If the app's license is not active, the gadget shows a notice instead of the chart.
- The gadget follows your Jira language (English or Japanese) and your light or dark theme.

---

## Privacy policy

_Last updated: 2026-12-01_

**Quick Trend Chart for Jira** ("the app") runs entirely on Atlassian Forge and has no servers of its own.

### What the app stores
Nothing of its own: the app has no database and no storage. The settings you choose (title, JQL query, grouping, number of periods, cumulative and refresh choices) are saved by Jira as the gadget's configuration on your dashboard, inside your Atlassian site. They are deleted when the gadget or the dashboard is deleted.

Whatever people type into the title or query is saved as entered (only spaces and line breaks are tidied and very long text is shortened). If a query names a person (for example `assignee = <account ID>`) or the title contains a name, that text is part of the dashboard's configuration and is visible to everyone who can see the dashboard. Please keep confidential or personal details out of the title and query.

### What the app reads
When the dashboard is shown, the app asks Jira how many issues of the query were created and resolved in each period, and when you edit, it asks Jira to check the query and to list projects. This happens in the viewer's browser, as that viewer, through Atlassian's own interfaces, so Jira's permissions apply. The app reads only numbers of matching issues, never their contents, and it does not read or store profile data such as names or email addresses. The viewer's Jira time zone, provided by Atlassian, is used only to decide where each day, week or month begins.

### What is not collected
No analytics, no tracking, no cookies, no data sent to any server outside Atlassian.

### Permissions the app asks for
- `read:jira-work`: count the issues of the query in each period, check the query, and list projects. The app never creates or changes issues; the only thing saved is the gadget's own settings on the dashboard, when someone edits it.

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
