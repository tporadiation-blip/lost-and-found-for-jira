# Quick Time in Status for Jira

How long issues wait in each status, with lead time and cycle time, for any JQL query.

- [User guide](#user-guide)
- [Privacy policy](#privacy-policy)
- [Support](#support)

---

## User guide

### 1. Add the gadget
Open a Jira dashboard and choose **Edit** (or **Add gadget**). Search for **Time in Status** and add it. It works on both the classic dashboards and the new Jira dashboards.

### 2. Choose what to measure
The gadget opens in edit mode.

- **JQL query:** which issues to measure, for example `project = KEY AND issuetype = Story`. To start quickly, search for and choose a project, then press **Use this project**. Any ORDER BY part of the query is ignored.
- **Issues:** issues resolved in the last 14, 30, 90 or 180 days, or **Open now** (issues not yet done, with the time they have spent so far).
- **Show:** the median (the typical issue, not pulled by a few extreme ones) or the average.
- **Count:** calendar days, or weekdays only (Saturdays and Sundays in your Jira time zone are not counted).
- **Order:** workflow order (To Do first, then In Progress statuses in the order issues usually pass through them) or longest first.
- **Refresh automatically:** every 15 minutes, 30 minutes or hour, or only when the page loads.
- **Title:** optional, shown above the chart.

**Check query** (and saving) asks Jira to read the query and to run it once, so mistakes and queries that are too broad are shown before anything is saved.

On the classic dashboard press **Save** in the gadget. On the new dashboard the chart updates as you type; press Jira's **Save** to keep it.

### 3. Read the chart
- **Lead time:** from creation to resolution. **Cycle time:** from the first time an issue entered an In Progress status to its resolution (issues that never were in progress are left out of it). For **Open now**, the gadget shows the **age** instead: from creation to now.
- Each bar is one status: how long issues spent in it in total (all visits added up), as the median or average over the issues that were ever in it, and how many issues that is.
- Time in statuses of the Done category is not counted, and time after an issue was resolved is not counted.
- Click a bar to open the issues that were ever in that status in Jira's issue search. The bars are buttons, so this also works with the keyboard and screen readers.

### 4. Good to know
- **Each person sees their own numbers.** Issues and their history are read as the person looking at the dashboard, so the numbers only include issues that person may see.
- **Queries must be bounded.** Add a restriction such as `project = KEY`.
- At most the **500** most recently resolved (or most recently updated, for Open now) issues are measured; a note says so when there are more.
- Durations are shown in minutes below one hour, hours below one day, and days from one day.
- If the history cannot be read, the gadget says so and keeps the last numbers. Press **Refresh** to try again.
- New or renamed statuses are picked up when you press **Refresh**, and at the latest after 10 minutes.
- **What others can see.** The title and query are saved on the dashboard, so everyone who can see the dashboard can see them, and everyone who can edit it can change them. Keep confidential details out of them.
- **License.** If the app's license is not active, the gadget shows a notice instead of the chart.
- The gadget follows your Jira language (English or Japanese) and your light or dark theme.

---

## Privacy policy

_Last updated: 2026-12-15_

**Quick Time in Status for Jira** ("the app") runs entirely on Atlassian Forge and has no servers of its own.

### What the app stores
Nothing of its own: the app has no database and no storage. The settings you choose (title, JQL query, which issues, median or average, calendar days or weekdays, order and refresh choices) are saved by Jira as the gadget's configuration on your dashboard, inside your Atlassian site. They are deleted when the gadget or the dashboard is deleted.

Whatever people type into the title or query is saved as entered (only spaces and line breaks are tidied and very long text is shortened). If a query names a person (for example `assignee = <account ID>`) or the title contains a name, that text is part of the dashboard's configuration and is visible to everyone who can see the dashboard. Please keep confidential or personal details out of the title and query.

### What the app reads
When the dashboard is shown, the app reads, for the issues of the query, their creation date, resolution date and current status, and the history of their status changes. It also reads Jira's list of statuses (names and categories). When you edit, it asks Jira to check the query and to list projects. This happens in the viewer's browser, as that viewer, through Atlassian's own interfaces, so Jira's permissions apply. Jira's history answer also says who made each change; the app does not use or keep that information. Everything is used only to draw the chart on the screen and is gone when the page is closed.

### What is not collected
No analytics, no tracking, no cookies, no data sent to any server outside Atlassian.

### Permissions the app asks for
- `read:jira-work`: read the issues of the query (dates and status), their status history and the list of statuses, check the query, and list projects. The app never creates or changes issues; the only thing saved is the gadget's own settings on the dashboard, when someone edits it.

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
