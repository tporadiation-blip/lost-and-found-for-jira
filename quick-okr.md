# Quick OKR for Jira

Objectives and key results measured live from JQL, with progress against the time that has passed.

- [User guide](#user-guide)
- [Privacy policy](#privacy-policy)
- [Support](#support)

---

## User guide

### 1. Add the gadget
Open a Jira dashboard and choose **Edit** (or **Add gadget**). Search for **OKR** and add it. It works on both the classic dashboards and the new Jira dashboards.

### 2. Set up your objectives
The gadget opens in edit mode.

- **Title** (optional) and the **start and end dates** of the period. With both dates, each objective shows whether it keeps pace with the time that has passed.
- Up to **3 objectives**, each with up to **4 key results**. Use **Add objective**, **Add key result**, **Move up**, **Move down** and **Remove**.
- For each key result, write a **JQL query** and choose how it is **measured**:
  - **Share of issues done:** issues of the query in a Done status ÷ all issues of the query.
  - **Count goes up to a target:** number of issues of the query ÷ the target (for example 200 sign-ups).
  - **Count comes down to a target:** how far the number has come down from the starting value towards the target (for example open bugs from 40 to 10).
- To start quickly, choose a project and press **Put into empty queries**: every key result without a query gets `project = KEY`.
- **Refresh automatically:** every 15 minutes, 30 minutes or hour, or only when the page loads.

**Check queries** (and saving) checks the numbers and dates, asks Jira to read every query, and counts each one once, so mistakes and queries that are too broad are shown next to the key result before anything is saved. Key results left completely empty are dropped when saving.

On the classic dashboard press **Save** in the gadget. On the new dashboard the gadget updates as you type; press Jira's **Save** to keep it.

### 3. Read the gadget
- Each key result shows its progress, its numbers (for example "15 of 24 done") and a bar. Click it to open the issues of its query in Jira's issue search.
- An objective's progress is the average of its key results; **Overall** is the average of the objectives. Key results that cannot be measured (for example a query with no issues) are left out of the averages, and a note says so.
- With dates set, the label compares progress with the share of the period that has passed: **On track** (no more than 10 points behind), **At risk** (up to 25 points behind) or **Behind**. **Achieved** means 100%. Percentages are rounded down, so 100% is only shown when it is really reached.

### 4. Good to know
- **Each person sees their own numbers.** Counts are made as the person looking at the dashboard, so they only include issues that person may see.
- **Queries must be bounded.** Add a restriction such as `project = KEY`.
- Counts come from Jira's approximate count service. They are estimates and can briefly lag behind very recent changes.
- The period uses your Jira time zone to decide what "today" is.
- **What others can see.** The title, objectives, key results and queries are saved on the dashboard, so everyone who can see the dashboard can see them, and everyone who can edit it can change them. Keep confidential details out of them.
- **License.** If the app's license is not active, the gadget shows a notice instead of the objectives.
- The gadget follows your Jira language (English or Japanese) and your light or dark theme.

---

## Privacy policy

_Last updated: 2026-12-15_

**Quick OKR for Jira** ("the app") runs entirely on Atlassian Forge and has no servers of its own.

### What the app stores
Nothing of its own: the app has no database and no storage. What you enter (title, dates, objectives, key results with their queries, targets and starting values, and the refresh choice) is saved by Jira as the gadget's configuration on your dashboard, inside your Atlassian site. It is deleted when the gadget or the dashboard is deleted.

Whatever people type is saved as entered (only spaces and line breaks are tidied and very long text is shortened). If a query names a person (for example `assignee = <account ID>`) or a name is typed into an objective, that text is part of the dashboard's configuration and is visible to everyone who can see the dashboard. Please keep confidential or personal details out of it.

### What the app reads
When the dashboard is shown, the app asks Jira how many issues match each key result's query (and, for "share of issues done", how many of them are done). When you edit, it asks Jira to check the queries and to list projects. This happens in the viewer's browser, as that viewer, through Atlassian's own interfaces, so Jira's permissions apply. The app reads only numbers of matching issues, never their contents, and it does not read or store profile data such as names or email addresses.

### What is not collected
No analytics, no tracking, no cookies, no data sent to any server outside Atlassian.

### Permissions the app asks for
- `read:jira-work`: count the issues of each key result's query, check the queries, and list projects. The app never creates or changes issues; the only thing saved is the gadget's own settings on the dashboard, when someone edits it.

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
